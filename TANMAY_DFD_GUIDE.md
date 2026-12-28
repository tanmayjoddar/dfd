# EXACT CODEBASE DATA FLOW & FILE RESPONSIBILITY GUIDE (TANMAY'S MODULE)
### 1:N Identification, Camera Gateways (`X-API-Key`), Public Kiosks/Gates, Student Portal & Officer Portal Connectivity
#### Centre of Excellence in Artificial Intelligence (COE-AI), National Informatics Centre (NIC), Kolkata

---

## 1. Flow 1: Admin 1:1 & 1:N Biometric Verification (`/frbas/mark-attendance` & `/frbas/identify-1n`)

### What this Mode is:
Inside the **Admin Portal**, Admin can run **1:1 Face Verification** (enter 6-digit Face ID or 10-digit mobile + live camera frame) and **1:N Face Identification** (camera-only, no ID typed) across **all roles** (Admin, Officer, Developer, and Intern). Every frame is checked live against the NIC Central Vision Server with zero local embeddings stored on disk or browser.

### Quick File Responsibility Summary (Read this first):
- `mark-attendance.blade.php` & `identify-1n.blade.php` **(Blade Views)**: `resources/views/frbas/mark-attendance.blade.php` and `resources/views/frbas/identify-1n.blade.php` capture live webcam frames (`image_base64`) and submit `POST` requests with CSRF tokens.
- `routes/web.php` **(Route)**: Lines `43–47` route `POST /frbas/mark-attendance` and `POST /frbas/identify-1n` inside `hasFrbasAccess` middleware.
- `HasFrbasAccess.php` **(Middleware)**: `app/Http/Middleware/HasFrbasAccess.php` (Line `26`) verifies `$user->hasFrbasAccess()` (`app/Models/User.php` Line `92`) server-side.
- `AttendanceController.php` **(Controller)**: `app/Http/Controllers/AttendanceController.php` (`mark()` Line `825`) handles 1:1 matching against `attendance_students`.
- `Attendance1NController.php` **(Controller)**: `app/Http/Controllers/Attendance1NController.php` (`index()` Line `30`, `identify()` Line `46`, `extractHex()` Line `279`) handles 1:N identification.
- `Controller.php` **(Base Authorization)**: `app/Http/Controllers/Controller.php` (`authorizeAttendanceTarget()` Line `15`) enforces role-based target permissions (`Admin` = all roles; `Officer` = self + supervised interns; `Developer` = self only).
- `BiometricApiService.php` **(Service)**: `app/Services/BiometricApiService.php` runs `checkSingleFace()` (Line `72`), `checkLiveness()` (Line `105`), `getEmbedding()` (Line `129`), `getSimilarity()` (Line `174`), and `identify1N()` (Lines `331–420`).
- `AttendanceRecord.php`, `AttendanceEvent.php` & `FrbasAuditLog.php` **(Models)**: Persist verified attendance (`attendance_records`), 1:N match events (`attendance_events`), and audit logs (`frbas_audit_logs`).

### Admin 1:1 & 1:N: Data Flow Diagram

```mermaid
flowchart TD
    subgraph INGRESS["1. Authenticated FRBAS Request & Role Guard"]
        V1["mark-attendance.blade.php / identify-1n.blade.php (Blade View)<br>resources/views/frbas/<br>Captures webcam frame (image_base64) + optional roll_id"]
        R1["routes/web.php (Route)<br>Lines 44 & 47: POST /frbas/mark-attendance & /frbas/identify-1n<br>Protected by auth + forcePasswordReset + hasFrbasAccess"]
        MW1["HasFrbasAccess.php (Middleware) & User.php (Model)<br>app/Http/Middleware/HasFrbasAccess.php (Line 26) -> User::hasFrbasAccess() (Line 92)<br>Admin: always true | Officer/Dev: requires frbas_access=true | Intern: always false"]
    end

    subgraph VISION["2. Live NIC Central Vision Pipeline (Zero Local Embeddings)"]
        Ctrl1["AttendanceController::mark() (L825) / Attendance1NController::identify() (L46)<br>app/Http/Controllers/<br>Extracts hex stream and resolves target or runs 1:N search"]
        Bio1["BiometricApiService.php (Service)<br>Line 72: checkSingleFace() -> NIC /face_count (must equal 1)<br>Line 105: checkLiveness() -> NIC /face_antispoof (blocks photos/screens)"]
        Bio2["BiometricApiService.php (Service)<br>Line 331: identify1N() tries NIC /face_identification<br>Line 404: Fallback extracts 512-dim /face_encoding + /face_similarity"]
        Fail_Vis["Plain User-Friendly Error (HTTP 422 / 503)<br>Logs technical detail via Log::error; never leaks raw JSON to UI"]
    end

    subgraph AUTHZ["3. Target Scoping & PostgreSQL Persistence"]
        AuthT["Controller::authorizeAttendanceTarget() (Base Controller)<br>app/Http/Controllers/Controller.php (Line 15)<br>Admin: All roles allowed | Dev: Self only | Officer: Self + Own Interns"]
        Fail_403["HTTP 403 Forbidden<br>Blocks unauthorized target without writing attendance"]
        DB_Save["AttendanceRecord.php & AttendanceEvent.php & FrbasAuditLog.php (Models)<br>Inserts into attendance_records, attendance_events, frbas_audit_logs"]
    end

    V1 --> R1 --> MW1 --> Ctrl1 --> Bio1 --> Bio2
    Bio2 -->|Spoof, Multi-Face, or Low Score| Fail_Vis
    Bio2 -->|Verified Match| AuthT
    AuthT -->|Unauthorized Target| Fail_403
    AuthT -->|Authorized| DB_Save
```

---

## 2. Flow 2: Admin Camera Gateways & `X-API-Key` Hardware Ingress (`/admin/devices` + Raspberry Pi / IP Camera)

### How it Works in a Real Physical System vs Current Setup:
- **Current Admin Provisioning (`/admin/devices`):** Admin registers a physical camera or turnstile in `AdminDeviceController.php`, selects its fixed `direction` (`in` or `out`), and generates a cryptographic `X-API-Key` (`dev_` + 40 random chars). Only the **SHA-256 hash** (`api_key_hash`) is stored in PostgreSQL (`devices`), while the plain key is displayed once to the Admin.
- **Real Physical System (Raspberry Pi / IP CCTV Camera):**
  1. A Raspberry Pi (USB/Pi Camera) or RTSP IP camera bridge detects a person and grabs a frame.
  2. The edge script sends a stateless `POST /api/device/attendance/capture` with HTTP header `X-API-Key: dev_...` and `image_base64`.
  3. `VerifyDeviceApiKey.php` authenticates the key using timing-safe `hash_equals()`.
  4. `DeviceCaptureController.php` reads `$device->direction` strictly from the server-side `devices` table (preventing client-side direction spoofing), runs `identify1N()`, updates `devices.last_ping_at`, logs `attendance_events` + `attendance_records`, and returns HTTP `200` (or `503` with `retry: true, retry_after_seconds: 2` if the vision server is temporarily busy).

### Quick File Responsibility Summary (Read this first):
- `AdminDeviceController.php` **(Controller)**: `app/Http/Controllers/Admin/AdminDeviceController.php` (`index` L12, `store` L26, `toggleStatus` L56, `regenerateKey` L64, `destroy` L77) manages hardware devices and instant key rotation.
- `Device.php` **(Model)**: `app/Models/Device.php` (`generateApiKey()` L44 creates `'dev_' . Str::random(40)` + SHA-256 hash; `verifyApiKey()` L58 validates with `hash_equals()`).
- `routes/api.php` **(API Route)**: Line `16` exposes `POST /api/device/attendance/capture` behind `verifyDeviceApiKey` middleware.
- `VerifyDeviceApiKey.php` **(Middleware)**: `app/Http/Middleware/VerifyDeviceApiKey.php` (`handle()` L13) checks `X-API-Key` against active `devices` rows and rejects invalid/revoked keys with HTTP `401`.
- `DeviceCaptureController.php` **(Controller)**: `app/Http/Controllers/DeviceCaptureController.php` (`capture()` L31) ingests camera frames, enforces server-owned `direction`, handles 503 retry responses, and updates `attendance_events`, `attendance_records`, and `devices.last_ping_at`.

### Camera Gateways & `X-API-Key`: Data Flow Diagram

```mermaid
flowchart TD
    subgraph ADMIN_DEV["1. Admin Provisioning & Key Generation (/admin/devices)"]
        Dev_UI["Admin Devices UI -> AdminDeviceController.php (Controller)<br>app/Http/Controllers/Admin/AdminDeviceController.php (L12, L26, L56, L64)<br>Creates device, toggles active status, or regenerates X-API-Key"]
        Dev_Model["Device.php (Model)<br>app/Models/Device.php (generateApiKey Line 44)<br>Creates plainKey = 'dev_' + Str::random(40) and hash('sha256', plainKey)"]
        DB_Dev["PostgreSQL: devices table<br>Stores device_code, direction (in/out), api_key_hash, is_active, last_ping_at<br>(Plain key shown once to Admin, never stored in plain text)"]
    end

    subgraph HW_INGRESS["2. Raspberry Pi / IP Camera Stateless Ingress"]
        RPi["Raspberry Pi / IP Camera Edge Script<br>Sends POST /api/device/attendance/capture with Header: X-API-Key: dev_..."]
        API_Route["routes/api.php (API Route)<br>Line 16: Route::post('/attendance/capture')->middleware('verifyDeviceApiKey')"]
        MW_Key["VerifyDeviceApiKey.php (Middleware)<br>app/Http/Middleware/VerifyDeviceApiKey.php (handle Line 13)<br>Calls Device::verifyApiKey() (Line 58) using constant-time hash_equals()"]
        Fail_401["HTTP 401 Unauthorized<br>Invalid, missing, or deactivated device key rejected immediately"]
    end

    subgraph HW_PROCESS["3. Biometric 1:N & Resilient Logging"]
        Cap_Ctrl["DeviceCaptureController.php (Controller)<br>app/Http/Controllers/DeviceCaptureController.php (capture Line 31)<br>Reads server-owned device->direction (L43), extracts hex, calls identify1N()"]
        Fail_503["AttendanceEvent.php -> attendance_events (service_error)<br>Returns HTTP 503 with retry=true, retry_after_seconds=2 for edge retry"]
        DB_HW["PostgreSQL: attendance_events + attendance_records + devices.last_ping_at<br>Logs verified punch, updates daily record, and records device heartbeat"]
    end

    Dev_UI --> Dev_Model --> DB_Dev
    RPi --> API_Route --> MW_Key
    MW_Key -->|Invalid or Revoked Key| Fail_401
    MW_Key -->|Valid Active Device| Cap_Ctrl
    Cap_Ctrl -->|Vision Server Timeout| Fail_503
    Cap_Ctrl -->|Verified Match| DB_HW
```

---

## 3. Flow 3: Public Kiosks (`1:1`, `1:N`) & Gate-In / Gate-Out (`/attendance/public`, `/attendance/1n`, `/gate/in`, `/gate/out`)

### What this Mode is:
Unauthenticated entrance terminals strictly reserved for **Students / Interns only**. If an Officer or Developer attempts to scan at a public kiosk or gate terminal, the system blocks them with HTTP `403`. Physical gate terminals also enforce a **60-second anti-spam debounce** so rapid re-scans do not create duplicate punches.

### Quick File Responsibility Summary (Read this first):
- `FrbasController.php` & `Attendance1NController.php` **(Public Kiosks)**: `publicMarkAttendance()` (L163) and `publicIndex()` (L38) render standalone public kiosks.
- `GateTerminalController.php` **(Gate Terminals)**: `app/Http/Controllers/GateTerminalController.php` (`showIn` L31, `showOut` L49, `capture` L67) handles `/gate/in`, `/gate/out`, and `POST /gate/capture`.
- `Controller.php` **(Public Guard)**: `authorizeAttendanceTarget($student, true)` (L15) rejects non-intern targets with HTTP `403` on public kiosks.
- `GateTerminalController.php` **(Lines 165–238)**: Enforces **Student-Only Policy** (logs `rejected_staff` + returns `403`) and **60-second Debounce Suppression** (`getDebounceRemainingSeconds()`, logs `rate_limited`).

### Public Kiosks & Gate Terminals: Data Flow Diagram

```mermaid
flowchart TD
    subgraph PUB_IN["1. Public Kiosks & Gate Terminals (Unauthenticated)"]
        K1["/attendance/public -> AttendanceController::mark() (L825)<br>/attendance/1n -> Attendance1NController::identify() (L46)"]
        G1["/gate/in & /gate/out -> GateTerminalController::capture() (L67)<br>app/Http/Controllers/GateTerminalController.php"]
    end

    subgraph PUB_GUARD["2. Student-Only Policy & 60s Anti-Spam Debounce"]
        Bio_Pub["BiometricApiService.php -> NIC Vision API<br>checkSingleFace (L72) -> checkLiveness (L105) -> 1:1 or 1:N Match"]
        Policy["Controller::authorizeAttendanceTarget(student, true) (L15)<br>& GateTerminalController Staff Check (L165-L201)"]
        Fail_Staff["AttendanceEvent.php -> attendance_events (rejected_staff)<br>Returns HTTP 403: Reserved for Students/Interns only"]
        Debounce["AttendanceCalculationService::getDebounceRemainingSeconds() (L204)<br>Has student scanned at same gate within last 60 seconds?"]
        Fail_Deb["AttendanceEvent.php -> attendance_events (rate_limited)<br>Returns HTTP 200 cooldown notice without duplicate attendance_records"]
    end

    subgraph PUB_DB["3. Verified Student Attendance"]
        DB_Pub["AttendanceEvent.php + AttendanceRecord.php (Models)<br>Inserts into attendance_events (verified) & attendance_records"]
    end

    K1 --> Bio_Pub
    G1 --> Bio_Pub
    Bio_Pub --> Policy
    Policy -->|Officer or Developer Detected| Fail_Staff
    Policy -->|Verified Intern| Debounce
    Debounce -->|Within 60s Cooldown| Fail_Deb
    Debounce -->|Fresh Punch > 60s| DB_Pub
```

---

## 4. Flow 4: Student / Intern Portal (`/password/force-reset`, `/trainee/my-attendance`, `/trainee/leave/apply`)

### What this Mode is:
When an Intern is registered/approved, a 10-character Quick Password (`Str::random(10)`) is generated. On their first login, `forcePasswordReset` middleware forces them to set a personal password before accessing `/trainee/my-attendance`, where they view their monthly attendance calendar (updated live from Public Kiosks/Gates), apply for leave, and see any Officer rejection reason directly on the calendar.

### Student Portal: Data Flow Diagram

```mermaid
flowchart TD
    S_Log["1. Intern First Login (Quick Password Str::random(10))<br>LoginController::login() (L28)"] --> S_MW["2. bootstrap/app.php (L22)<br>forcePasswordReset middleware intercepts unverified password"]
    S_MW --> S_PR["3. PasswordChangeController.php (L12, L25, L58)<br>showForceResetForm() -> forceReset() -> Hash::make() updates users"]
    S_PR --> S_Cal["4. TraineeAttendanceController::myAttendance() (L29)<br>app/Http/Controllers/TraineeAttendanceController.php<br>Reads attendance_records, attendance_events, leaves (w/ rejection_reason)"]
    S_Cal --> S_Lv["5. TraineeAttendanceController::applyLeave() (L238)<br>POST /trainee/leave/apply -> Inserts/Updates leaves table"]
```

---

## 5. Flow 5: Officer Portal (`/officer/intern-approvals`, `/officer/interns`, `/officer/leave`, Direct Registration & Officer FRBAS)

### What this Mode is:
The Officer Portal is the supervisory hub:
1. **Intern Face Approvals (`/officer/intern-approvals`):** Reviews pending Interns submitted by Developers, streams their photo securely (`photo()` L42), and either **Approves** (`approve()` L58 — creates `users` + `frbas_registrations` + `attendance_students` + `Str::random(10)` Quick Password at L95) or **Rejects** (`reject()` L201).
2. **Direct Intern Registration:** Officer can directly enroll an Intern under themselves via `AttendanceController::register()` (L34) without a pending step.
3. **Supervised Interns (`/officer/interns`):** `OfficerInternController.php` (`index` L13, `show` L42, `photo` L66, `exportAttendance` L81) scopes views to `under_officer_id = officer->id`.
4. **Leave Inbox (`/officer/leave`):** `OfficerLeaveController.php` (`inbox` L14, `approve` L51, `reject` L66) approves or rejects leave with a mandatory `rejection_reason`.
5. **Officer FRBAS (1:1 & 1:N):** Officer can mark **Self** and **Own Supervised Interns** (`Controller::authorizeAttendanceTarget()` L15); other Officers' interns are blocked with HTTP `403`.

### Officer Portal: Data Flow Diagram

```mermaid
flowchart TD
    subgraph OFF_APP["1. Developer-Submitted Intern Approval Flow"]
        O_Inb["OfficerInternApprovalController::index() (L20) & photo() (L42)<br>Reads pending_intern_registrations (where under_officer_id = officer.id)"]
        O_App["OfficerInternApprovalController::approve() (L58)<br>Generates Quick Password Str::random(10) (L95), sets is_identifiable_1n=true (L183)"]
        O_Rej["OfficerInternApprovalController::reject() (L201)<br>Marks pending_intern_registrations status=rejected (frees race lock)"]
        DB_App["PostgreSQL: users + frbas_registrations + attendance_students + pending_intern_registrations"]
    end

    subgraph OFF_SUP["2. Direct Registration, Leave Inbox & Officer FRBAS"]
        O_Dir["AttendanceController::register() (L34, L598)<br>Officer directly enrolls intern (no pending step)"]
        O_Lv["OfficerLeaveController.php (L14, L51, L66)<br>Approves or rejects leave -> updates leaves.status & leaves.rejection_reason"]
        O_FRBAS["Officer FRBAS (1:1 & 1:N) -> Controller::authorizeAttendanceTarget() (L15)<br>Allows Self + Own Interns (under_officer_id == officer.id); blocks others (403)"]
    end

    O_Inb --> O_App --> DB_App
    O_Inb --> O_Rej
```

---

## 6. Connectivity Between Student Portal & Officer Portal (End-to-End Bridge)

```mermaid
flowchart LR
    subgraph STUDENT["Student Portal (/trainee/my-attendance)"]
        ST_Gate["1. Student scans at Public Kiosk / Gate-In / Gate-Out"]
        ST_Cal["2. Attendance appears live on Student Calendar<br>(attendance_records + attendance_events)"]
        ST_Lv["3. Student applies for Leave<br>(TraineeAttendanceController::applyLeave L238 -> leaves)"]
        ST_View["6. Student sees Approved or Rejected + Officer's exact rejection_reason on Calendar"]
    end

    subgraph DB_BRIDGE["Shared PostgreSQL Bridge"]
        T_Reg["frbas_registrations (under_officer_id)"]
        T_Att["attendance_records & attendance_events"]
        T_Lv["leaves (status, rejection_reason)"]
    end

    subgraph OFFICER["Officer Portal (/officer/*)"]
        OF_Int["4. Officer views Supervised Interns & Exports CSV<br>(OfficerInternController.php L13, L81)"]
        OF_Lv["5. Officer opens Leave Inbox<br>(OfficerLeaveController::inbox L14 -> approve L51 / reject L66)"]
        OF_Mark["Officer FRBAS 1:1 / 1:N marks Own Intern<br>(authorizeAttendanceTarget L15)"]
    end

    ST_Gate --> T_Att
    T_Att --> ST_Cal
    T_Att --> OF_Int
    ST_Lv --> T_Lv
    T_Reg --> OF_Lv
    T_Lv --> OF_Lv
    OF_Lv -->|Updates status + rejection_reason| T_Lv
    T_Lv --> ST_View
    OF_Mark --> T_Att
```

### How the Connectivity Works in Plain English:
1. **Linkage Key (`frbas_registrations.under_officer_id`):** Every Intern is bound to a specific Supervising Officer via `under_officer_id` in `frbas_registrations` (set either during Officer's direct registration or upon `OfficerInternApprovalController::approve()`).
2. **Attendance Sync:** When an Intern scans at `/gate/in`, `/gate/out`, `/attendance/public`, or `/attendance/1n`, rows are written to `attendance_events` and `attendance_records`. Both the **Student's Calendar** (`TraineeAttendanceController::myAttendance()` L29) and the **Officer's Supervised Interns & CSV Export** (`OfficerInternController::index()` L13, `exportAttendance()` L81) read from those exact same tables immediately.
3. **Leave Sync:** When the Intern submits a leave (`TraineeAttendanceController::applyLeave()` L238), it inserts into `leaves` routed to their `under_officer_id`. The Officer sees it in `OfficerLeaveController::inbox()` (L14). If the Officer rejects it (`reject()` L66), `leaves.rejection_reason` is saved and immediately rendered on the Student's calendar.

---

## 7. Technical Talking Points & Likely Scientist Questions (With Exact Code References)

1. **"How does `X-API-Key` work for Raspberry Pi / CCTV cameras, and can a compromised camera be revoked?"**
   - **Code:** `Device.php` (`generateApiKey()` L44, `verifyApiKey()` L58), `AdminDeviceController.php` (`regenerateKey()` L64, `toggleStatus()` L56), `VerifyDeviceApiKey.php` (L13), `DeviceCaptureController.php` (L31).
   - **Answer:** *"Each device gets `'dev_' . Str::random(40)` whose SHA-256 hash is stored in `devices.api_key_hash`. `VerifyDeviceApiKey` validates incoming `X-API-Key` headers using timing-safe `hash_equals()`. A stolen Raspberry Pi or camera can be revoked in one click via `regenerateKey()` or `toggleStatus()`. Moreover, `DeviceCaptureController` reads `direction` from the DB, never from the camera payload, and returns HTTP `503` with `retry_after_seconds: 2` on transient vision outages."*
2. **"How do you prevent photo/phone-screen spoofing and false positives in 1:N?"**
   - **Code:** `BiometricApiService.php` (`checkSingleFace()` L72, `checkLiveness()` L105, `identify1N()` L331–L420).
   - **Answer:** *"Every frame passes `/face_count == 1` and `/face_antispoof` before encoding or identification. `identify1N()` checks both the minimum similarity threshold and a top-1 vs top-2 margin to reject ambiguous matches."*
3. **"What if someone tampers with `roll_id` or `direction` in Chrome DevTools or Postman?"**
   - **Code:** `Controller.php` (`authorizeAttendanceTarget()` L15), `HasFrbasAccess.php` (L26).
   - **Answer:** *"`authorizeAttendanceTarget()` reads `auth()->user()` from the server-side session and `under_officer_id` from PostgreSQL—never trusting client role flags. Public kiosks force `$isPublicKiosk = true` (Intern-only), Developer FRBAS allows self only, and Officer FRBAS allows self + own supervised interns."*
4. **"How do you stop rapid-fire duplicate punches at a physical Gate-In / Gate-Out?"**
   - **Code:** `GateTerminalController.php` (Lines 204–238).
   - **Answer:** *"`AttendanceCalculationService::getDebounceRemainingSeconds()` enforces a 60-second cooldown per student and gate direction, logging `rate_limited` in `attendance_events` without duplicating `attendance_records`."*
5. **"Are any face embeddings stored locally on disk or in browser `localStorage`?"**
   - **Code:** `BiometricApiService.php` (`getEmbedding()` L129).
   - **Answer:** *"Zero local embeddings. Every live capture is encoded via the NIC Central Vision API (`/face_encoding`) and compared against PostgreSQL (`attendance_students.embedding`), keeping all kiosks and campuses synchronized."*
6. **"What happens if a user leaves the browser idle for hours and clicks Logout?"**
   - **Code:** `bootstrap/app.php` (Lines 27–53).
   - **Answer:** *"Expired-session `POST /logout` requests (`!$request->user()`) are caught cleanly and redirected to `/login` instead of showing `419 Page Expired`, while active sessions still enforce CSRF protection."*
