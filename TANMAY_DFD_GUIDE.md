# TANMAY'S TECHNICAL DFD & FILE RESPONSIBILITY GUIDE
### 1:N Identification, Camera Gateways (`X-API-Key`), Public Gates, Student Portal & Officer Portal
#### Centre of Excellence in Artificial Intelligence (COE-AI), National Informatics Centre (NIC), Kolkata

---

## Scope Overview
This guide covers **only your exact presentation modules** (no 1:1):
1. **Admin Portal — 1:N Face Identification** (`/frbas/identify-1n`)
2. **Admin Portal — Camera Gateways & `X-API-Key`** (`/admin/devices` + Raspberry Pi / IP Camera API)
3. **Public Portal — 1:N Kiosk & Gate-In / Gate-Out** (`/attendance/1n`, `/gate/in`, `/gate/out`)
4. **Student / Intern Portal** (`/password/force-reset`, `/trainee/my-attendance`, `/trainee/leave/apply`)
5. **Officer Portal & Student–Officer Connectivity** (`/officer/intern-approvals`, Direct Intern Registration, `/officer/interns`, `/officer/leave`, Officer 1:N)

---

## 1. Admin 1:N Face Identification (`/frbas/identify-1n`)

### What Happens in This Flow
Inside the Admin Portal, the camera captures a face without typing any ID. The system verifies single-face count and liveness, searches the cloud 1:N service (with automatic fallback to 512-dimensional embedding matching), confirms role authorization, and records attendance in PostgreSQL.

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph S1["1. Browser & Route Guard"]
        V1["identify-1n.blade.php<br>Captures webcam frame"]
        R1["routes/web.php (L47)<br>POST /frbas/identify-1n"]
        MW1["HasFrbasAccess.php (L26)<br>Checks User::hasFrbasAccess()"]
    end

    subgraph S2["2. Biometric 1:N Pipeline"]
        C1["Attendance1NController.php (L46)<br>Converts image to hex"]
        B1["BiometricApiService.php (L331)<br>/face_count -> /face_antispoof -> /face_identification"]
        B2["BiometricApiService.php (L404)<br>Fallback: /face_encoding + /face_similarity"]
        FailV["HTTP 422 / 503<br>Plain error message"]
    end

    subgraph S3["3. Authorization & Database"]
        Auth["Controller.php (L15)<br>authorizeAttendanceTarget()"]
        FailA["HTTP 403<br>Unauthorized target"]
        DB["PostgreSQL<br>attendance_records + attendance_events"]
    end

    V1 --> R1 --> MW1 --> C1 --> B1
    B1 -->|External miss| B2
    B1 -->|Match found| Auth
    B2 -->|Match found| Auth
    B2 -->|No match or spoof| FailV
    Auth -->|Blocked| FailA
    Auth -->|Allowed| DB
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`resources/views/frbas/identify-1n.blade.php`** *(Blade View)*
   - **What it does:** Renders the authenticated 1:N camera interface, captures the webcam image as base64 (`image_base64`), and sends an AJAX `POST` with the Laravel CSRF token.

2. **`routes/web.php`** *(Routing)*
   - **Important Line:** **Line 47** (`POST /frbas/identify-1n` -> `Attendance1NController@identify`).
   - **What it does:** Wraps the endpoint inside `auth`, `forcePasswordReset`, and `hasFrbasAccess` middleware so unauthenticated or unauthorized users cannot reach the controller.

3. **`app/Http/Middleware/HasFrbasAccess.php` & `app/Models/User.php`** *(Middleware & Model)*
   - **Important Lines:** `HasFrbasAccess.php` **Line 26**; `User.php` **Lines 92–101** (`hasFrbasAccess()`).
   - **What it does:** Reads `role` and `frbas_access` from the **`users`** table. Admin always returns `true`; Interns always return `false`; Officers and Developers require `frbas_access === true`.

4. **`app/Http/Controllers/Attendance1NController.php`** *(Controller)*
   - **Important Lines:**
     - **Line 30** (`index()`): Loads the 1:N page.
     - **Line 46** (`identify()`): Validates the request, calls `extractHex()` (**Line 279**) to convert base64 JPEG to raw hex bytes, and passes it to `BiometricApiService::identify1N()`.
   - **What it does:** Orchestrates the 1:N identification request, checks authorization, logs the attendance result, and returns clean JSON without exposing raw backend errors.

5. **`app/Services/BiometricApiService.php`** *(Biometric Service)*
   - **Important Lines:**
     - **Line 72** (`checkSingleFace()`): Calls NIC `/face_count` (must equal `1`).
     - **Line 105** (`checkLiveness()`): Calls NIC `/face_antispoof` (rejects printed photos and mobile screens).
     - **Line 331** (`identify1N()`): Calls the external NIC `/face_identification` endpoint.
     - **Lines 404–420** (Fallback): If external 1:N does not match, calls `getEmbedding()` (**Line 129**) for a 512-dim vector, queries **`attendance_students`** (`is_identifiable_1n = true`), compares via `/face_similarity` (**Line 174**), and enforces both the similarity threshold and top-1 vs top-2 margin.

6. **`app/Http/Controllers/Controller.php`** *(Base Authorization)*
   - **Important Line:** **Line 15** (`authorizeAttendanceTarget()`).
   - **What it does:** Verifies whether the logged-in user is allowed to mark the matched person. Inside Admin, all roles (Admin, Officer, Developer, Intern) are permitted.

7. **Database Tables Updated:**
   - **`attendance_records`** (`AttendanceRecord.php`): Inserts daily check-in/check-out timestamp and IP.
   - **`attendance_events`** (`AttendanceEvent.php`): Logs the 1:N match event, similarity score, and status.

---

## 2. Admin Camera Gateways & `X-API-Key` (`/admin/devices` + Raspberry Pi / IP Camera)

### How It Works in a Real Physical System vs Current Setup
- **In Admin Portal (`/admin/devices`):** Admin registers a physical camera or turnstile, assigns a fixed `direction` (`in` or `out`), and generates a secret `X-API-Key` (`dev_` + 40 random characters). Only the **SHA-256 hash** (`api_key_hash`) is saved in PostgreSQL. The plain key is shown once.
- **On a Raspberry Pi / IP Camera:** A lightweight script on a Raspberry Pi (with USB/Pi Camera) or RTSP camera bridge captures a frame and sends a stateless `POST /api/device/attendance/capture` with header `X-API-Key: dev_...`. There is no browser login or CSRF token needed. If the vision server is temporarily busy, the API returns HTTP `503` with `retry_after_seconds: 2` so the edge device retries cleanly.

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph A1["1. Admin Device Provisioning (/admin/devices)"]
        AC["AdminDeviceController.php (L12, L26, L64)<br>Create, toggle, or regenerate device key"]
        DM["Device.php (L44)<br>generateApiKey(): dev_ + 40 chars + SHA-256"]
        DB1["PostgreSQL: devices<br>Stores api_key_hash & fixed direction"]
    end

    subgraph A2["2. Hardware Ingress (Raspberry Pi / CCTV)"]
        HW["Raspberry Pi / IP Camera<br>POST /api/device/attendance/capture + X-API-Key"]
        AR["routes/api.php (L16)<br>verifyDeviceApiKey middleware"]
        VK["VerifyDeviceApiKey.php (L13)<br>Device::verifyApiKey() (L58) via hash_equals()"]
        F401["HTTP 401<br>Invalid or revoked key"]
    end

    subgraph A3["3. Frame Processing & Logging"]
        DC["DeviceCaptureController.php (L31)<br>Uses server-owned device->direction (L43)"]
        F503["HTTP 503 (retry_after_seconds: 2)<br>Logs service_error in attendance_events"]
        DB2["PostgreSQL<br>attendance_events + attendance_records + devices.last_ping_at"]
    end

    AC --> DM --> DB1
    HW --> AR --> VK
    VK -->|Invalid or inactive| F401
    VK -->|Valid device| DC
    DC -->|Vision timeout| F503
    DC -->|Verified match| DB2
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`app/Http/Controllers/Admin/AdminDeviceController.php`** *(Controller)*
   - **Important Lines:**
     - **Line 12** (`index()`): Lists all registered camera gateways and their last heartbeat (`last_ping_at`).
     - **Line 26** (`store()`): Creates a new gateway device with `device_code`, `name`, `location`, and fixed `direction` (`in`/`out`).
     - **Line 56** (`toggleStatus()`): Instantly enables or disables a camera without deleting it.
     - **Line 64** (`regenerateKey()`): Immediately replaces the old `api_key_hash` with a fresh key if a device is compromised.

2. **`app/Models/Device.php`** *(Model)*
   - **Important Lines:**
     - **Line 44** (`generateApiKey()`): Generates `'dev_' . Str::random(40)` (**Line 46**) and its SHA-256 hash (`hash('sha256', $plainKey)` at **Line 47**).
     - **Line 58** (`verifyApiKey()`): Compares hashes using timing-safe `hash_equals()`.

3. **`routes/api.php`** *(Stateless API Route)*
   - **Important Line:** **Line 16** (`POST /api/device/attendance/capture` -> `DeviceCaptureController@capture` with `verifyDeviceApiKey` middleware).

4. **`app/Http/Middleware/VerifyDeviceApiKey.php`** *(Middleware)*
   - **Important Line:** **Line 13** (`handle()`).
   - **What it does:** Reads the `X-API-Key` header, checks active rows in **`devices`**, verifies the hash, attaches `authenticated_device` to the request, or returns HTTP `401`.

5. **`app/Http/Controllers/DeviceCaptureController.php`** *(Controller)*
   - **Important Lines:** **Line 31** (`capture()`), **Line 43** (`$direction = $device->direction`), **Lines 56–81** (503 retry handling).
   - **What it does:** Reads `direction` strictly from the database (so a tampered camera cannot fake `in` as `out`), calls `BiometricApiService::identify1N()`, logs every outcome to **`attendance_events`**, inserts valid punches into **`attendance_records`**, and updates **`devices.last_ping_at`**.

---

## 3. Public 1:N Kiosk & Gate-In / Gate-Out (`/attendance/1n`, `/gate/in`, `/gate/out`)

### What Happens in This Flow
These terminals sit outside login and are **strictly reserved for Students / Interns**. Staff (Officers and Developers) are blocked with HTTP `403`. Physical gate terminals also enforce a **60-second anti-spam cooldown** so standing in front of a camera does not log duplicate attendance punches.

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph P1["1. Public Ingress (No Login)"]
        K1N["/attendance/1n<br>Attendance1NController::identify() (L46)"]
        Gate["/gate/in & /gate/out<br>GateTerminalController::capture() (L67)"]
    end

    subgraph P2["2. Vision, Staff Block & 60s Debounce"]
        Bio["BiometricApiService.php<br>checkSingleFace (L72) -> checkLiveness (L105) -> identify1N (L331)"]
        Staff["Controller.php (L15) & GateTerminalController (L165-L201)<br>Is matched person an Intern?"]
        F403["HTTP 403 Forbidden<br>Logs rejected_staff in attendance_events"]
        Deb["GateTerminalController.php (L204-L238)<br>getDebounceRemainingSeconds() (60s cooldown)"]
        F200["HTTP 200 Cooldown Notice<br>Logs rate_limited without duplicate record"]
    end

    subgraph P3["3. Valid Student Punch"]
        DB["PostgreSQL<br>attendance_events (verified) + attendance_records"]
    end

    K1N --> Bio
    Gate --> Bio
    Bio --> Staff
    Staff -->|Officer or Developer| F403
    Staff -->|Student Intern| Deb
    Deb -->|Scanned < 60s ago| F200
    Deb -->|Fresh scan| DB
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`app/Http/Controllers/Attendance1NController.php`** *(Public 1:N Kiosk)*
   - **Important Lines:** **Line 38** (`publicIndex()`), **Line 46** (`identify()`).
   - **What it does:** Renders the public 1:N kiosk and calls `Controller::authorizeAttendanceTarget($student, true)` to block Officers and Developers.

2. **`app/Http/Controllers/GateTerminalController.php`** *(Gate-In / Gate-Out)*
   - **Important Lines:**
     - **Lines 31 & 49** (`showIn()`, `showOut()`): Render Gate-In and Gate-Out views.
     - **Line 67** (`capture()`): Processes live gate camera frames.
     - **Lines 165–201** (Student-Only Policy): Detects staff (`frbasRegistration->type !== 'intern'` or `stake_level_id`), logs `rejected_staff` in **`attendance_events`**, and returns HTTP `403`.
     - **Lines 204–238** (60-Second Debounce): Calls `AttendanceCalculationService::getDebounceRemainingSeconds()`. If scanned within 60 seconds, logs `rate_limited` in **`attendance_events`** and skips inserting a duplicate row in **`attendance_records`**.

3. **`app/Http/Controllers/Controller.php`** *(Authorization Guard)*
   - **Important Line:** **Line 15** (`authorizeAttendanceTarget($student, $isPublicKiosk)`).
   - **What it does:** When `$isPublicKiosk === true`, only `intern` targets are allowed.

---

## 4. Student / Intern Portal (`/password/force-reset`, `/trainee/my-attendance`, `/trainee/leave/apply`)

### What Happens in This Flow
When an Intern logs in for the first time with their generated 10-character Quick Password (`Str::random(10)`), middleware forces them to set a personal password. After that, they see their monthly attendance calendar (synced with Public 1:N & Gate-In/Out), apply for leave, and see any Officer rejection reason directly on the calendar.

### Data Flow Diagram

```mermaid
flowchart TD
    L1["Intern First Login<br>LoginController::login() (L28)"] --> MW["bootstrap/app.php (L22)<br>forcePasswordReset middleware"]
    MW --> PR["PasswordChangeController.php (L12, L25, L58)<br>Updates users.password via Hash::make()"]
    PR --> Cal["TraineeAttendanceController::myAttendance() (L29)<br>Reads attendance_records, attendance_events, leaves"]
    Cal --> Lv["TraineeAttendanceController::applyLeave() (L238)<br>Inserts/Updates leaves table"]
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`bootstrap/app.php`** *(Middleware Registration)*
   - **Important Line:** **Line 22** (`'forcePasswordReset' => ForcePasswordReset::class`).
   - **What it does:** Blocks access to `/trainee/my-attendance` until the Intern replaces their temporary Quick Password.

2. **`app/Http/Controllers/Auth/PasswordChangeController.php`** *(Force Password Reset)*
   - **Important Lines:** **Line 12** (`showForceResetForm()`), **Line 25** (`forceReset()`), **Line 58** (`Hash::make($request->password)`).
   - **What it does:** Validates the new password, hashes it securely, and updates **`users`**.

3. **`app/Http/Controllers/TraineeAttendanceController.php`** *(Student Calendar & Leave)*
   - **Important Lines:**
     - **Line 29** (`myAttendance()`): Reads **`attendance_records`**, **`attendance_events`**, and **`leaves`** to render the monthly calendar, including any Officer `rejection_reason` under rejected leave dates.
     - **Line 238** (`applyLeave()`) & **Line 315**: Inserts or updates leave requests in **`leaves`**, automatically linked to the Intern's supervising Officer (`under_officer_id`).

---

## 5. Officer Portal & Student–Officer Connectivity

### What Happens in This Flow
The Officer Portal connects directly to both the Developer-submitted Intern queue and the Student Portal:
1. **Approve Developer-Submitted Interns (`/officer/intern-approvals`):** Reviews pending Interns, views their photo securely, and approves (generating their `Str::random(10)` Quick Password and activating 1:N) or rejects (releasing the concurrency lock).
2. **Direct Intern Registration:** Officer can register an Intern directly under themselves without waiting for approval.
3. **Supervised Interns & Export (`/officer/interns`):** Views attendance and exports CSV only for Interns where `under_officer_id = officer->id`.
4. **Leave Inbox (`/officer/leave`):** Approves or rejects Intern leave requests with a mandatory typed `rejection_reason` that appears immediately on the Student's calendar.
5. **Officer 1:N (`/frbas/identify-1n`):** Officer can mark attendance for **Self** and **Own Supervised Interns**; other Officers' interns are blocked (`403`).

### Student <-> Officer Connectivity Diagram

```mermaid
flowchart LR
    subgraph STU["Student Portal (/trainee/my-attendance)"]
        S_Gate["Public 1:N / Gate-In / Gate-Out"]
        S_Cal["Student Calendar<br>TraineeAttendanceController (L29)"]
        S_Lv["Apply Leave<br>TraineeAttendanceController (L238)"]
    end

    subgraph DB["Shared PostgreSQL Bridge"]
        T1["frbas_registrations<br>(under_officer_id links Student to Officer)"]
        T2["attendance_records & attendance_events"]
        T3["leaves<br>(status + rejection_reason)"]
        T4["pending_intern_registrations"]
    end

    subgraph OFF["Officer Portal (/officer/*)"]
        O_App["Intern Approvals<br>OfficerInternApprovalController (L20, L58, L201)"]
        O_Int["Supervised Interns & CSV<br>OfficerInternController (L13, L81)"]
        O_Lv["Leave Inbox<br>OfficerLeaveController (L14, L51, L66)"]
        O_1N["Officer 1:N<br>Controller.php (L15)"]
    end

    S_Gate --> T2
    T2 --> S_Cal
    T2 --> O_Int
    S_Lv --> T3
    T1 --> O_Lv
    T3 --> O_Lv
    O_Lv -->|Saves status & rejection_reason| T3
    T3 --> S_Cal
    O_App -->|Approves & sets under_officer_id| T1
    O_App -->|Updates status| T4
    O_1N --> T2
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`app/Http/Controllers/OfficerInternApprovalController.php`** *(Pending Intern Approvals)*
   - **Important Lines:**
     - **Line 20** (`index()`): Lists pending Interns from **`pending_intern_registrations`** assigned to this Officer.
     - **Line 42** (`photo()`): Streams the pending Intern's photo through authenticated authorization.
     - **Line 58** (`approve()`): Runs a transaction that generates `$generatedPassword = Str::random(10)` (**Line 95**), creates **`users`** + **`frbas_registrations`** + **`attendance_students`** (`is_identifiable_1n = true` at **Line 183**), and marks **`pending_intern_registrations`** `approved` (**Line 134**).
     - **Line 201** (`reject()`): Marks **`pending_intern_registrations`** `rejected` (**Line 228**), releasing the lock.

2. **`app/Http/Controllers/AttendanceController.php`** *(Direct Intern Registration)*
   - **Important Lines:** **Line 34** (`register()`), **Line 598** (`$generatedPassword = Str::random(10)`).
   - **What it does:** Allows an Officer to directly enroll an Intern under themselves (after `BiometricApiService::findDuplicateFace()` at **Line 223** confirms no duplicate face exists).

3. **`app/Http/Controllers/Officer/OfficerInternController.php`** *(Supervised Interns & Export)*
   - **Important Lines:** **Line 13** (`index()`), **Line 42** (`show()`), **Line 66** (`photo()`), **Line 81** (`exportAttendance()`).
   - **What it does:** Reads **`frbas_registrations`**, **`attendance_students`**, and **`attendance_records`** filtered strictly by `under_officer_id = auth()->id()`.

4. **`app/Http/Controllers/OfficerLeaveController.php`** *(Leave Inbox)*
   - **Important Lines:** **Line 14** (`inbox()`), **Line 51** (`approve()` — updates **`leaves`** at **Line 57**), **Line 66** (`reject()` — saves **`leaves.rejection_reason`** at **Line 78**).

5. **`app/Http/Controllers/Controller.php`** *(Officer 1:N Scope Guard)*
   - **Important Line:** **Line 15** (`authorizeAttendanceTarget()`).
   - **What it does:** Allows Officer 1:N for **Self** (`$user->id === $student->user_id`) or **Own Supervised Interns** (`under_officer_id === $user->id`); blocks all other targets with HTTP `403`.

---

## 6. Likely Scientist Questions & Exact Technical Answers

1. **"How does `X-API-Key` work on a Raspberry Pi or IP camera, and how do you revoke a stolen device?"**
   - `Device::generateApiKey()` (`Device.php` L44) issues `'dev_' . Str::random(40)` and stores only its SHA-256 hash (`devices.api_key_hash`). `VerifyDeviceApiKey::handle()` (`VerifyDeviceApiKey.php` L13) verifies incoming requests with timing-safe `hash_equals()` (`Device.php` L58). Admin can revoke or rotate a key in one click via `AdminDeviceController::regenerateKey()` (L64) or `toggleStatus()` (L56).

2. **"Can a hacked camera fake its direction (`in` vs `out`) in the API payload?"**
   - No. `DeviceCaptureController::capture()` (`DeviceCaptureController.php` L43) reads `$device->direction` strictly from the server-side `devices` record, ignoring client-supplied direction.

3. **"What happens if the NIC Vision Server temporarily times out during a Raspberry Pi gate capture?"**
   - `DeviceCaptureController::capture()` (L56–L81) logs `service_error` into `attendance_events` so no attempt is silently dropped, and returns HTTP `503` with `retry: true, retry_after_seconds: 2` so edge hardware retries automatically.

4. **"How do you prevent photo/phone-screen spoofing and false positives in 1:N?"**
   - `BiometricApiService::identify1N()` (`BiometricApiService.php` L331) runs `/face_count == 1` (L72) and `/face_antispoof` (L105) before `/face_identification`, and its fallback (L404–L420) enforces both a similarity threshold and a top-1 vs top-2 margin.

5. **"How do you stop rapid duplicate punches at Gate-In / Gate-Out?"**
   - `GateTerminalController::capture()` (L204–L238) checks `getDebounceRemainingSeconds()` (60-second cooldown per student and gate direction) and logs `rate_limited` in `attendance_events` without duplicating `attendance_records`.

6. **"How do you block Officers/Developers on Public Kiosks or prevent an Officer from marking another Officer's intern?"**
   - `Controller::authorizeAttendanceTarget()` (`Controller.php` L15) enforces server-side session and `under_officer_id` checks on every POST—returning HTTP `403` even if someone tampers with the request in Chrome DevTools.
