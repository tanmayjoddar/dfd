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

## 6. Tricky Scientist Questions: DevTools Attacks, Local PostgreSQL & Architecture

### A. Chrome DevTools Live Attack Tests (If They Say "Open DevTools and Try This")

1. **"Open DevTools -> Network -> Copy `POST /gate/capture` or `POST /api/device/attendance/capture` as `fetch`, change `direction` from `in` to `out`, and replay it!"**
   - **What happens & why:**
     - On **hardware gateway** (`DeviceCaptureController.php` **Line 43**): `$direction = $device->direction;` reads the direction strictly from the PostgreSQL `devices` table—any `direction` field injected in DevTools/cURL is completely ignored.
     - On **web Gate-In / Gate-Out** (`GateTerminalController.php` **Line 67**): CSRF (`VerifyCsrfToken`) blocks forged cross-site requests, and if an Intern replays their own token within 60 seconds for the same gate, **Lines 204–238** suppress it as `rate_limited`.

2. **"Open DevTools -> Console and run a `for` loop firing 10 `POST /gate/capture` requests in 2 seconds for the same student. Won't that insert 10 attendance rows?"**
   - **What happens & why:** No. `GateTerminalController.php` **Lines 204–238** call `AttendanceCalculationService::getDebounceRemainingSeconds()`. Only the first punch writes to `attendance_records`; the remaining 9 are logged as `status = 'rate_limited'` in `attendance_events` (`Line 206–216`) and return HTTP `200` with the remaining cooldown seconds without touching `attendance_records`.

3. **"Open DevTools -> Application -> `localStorage`, `sessionStorage`, and `Cookies`. Where is the 512-dim face embedding? Can I read or modify the session cookie?"**
   - **What happens & why:**
     - `localStorage` and `sessionStorage` contain **zero face embeddings**—embeddings are extracted live by NIC `/face_encoding` (`BiometricApiService.php` **Line 129**) and stored only server-side in PostgreSQL (`attendance_students.embedding`).
     - Laravel's session cookie is **AES-256-CBC encrypted and HMAC-signed** (`APP_KEY`) and `HttpOnly`, so editing even 1 byte in DevTools invalidates the MAC and destroys the session.

4. **"Log in as an Intern, open DevTools, unhide a button or paste `/officer/intern-approvals` or `/frbas/identify-1n` into the URL bar!"**
   - **What happens & why:** UI hiding (`navbar-user.blade.php` **Line 278**) is only cosmetic. Every route is protected server-side by `isOfficer` (`OfficerInternApprovalController`) and `HasFrbasAccess` (`HasFrbasAccess.php` **Line 26** -> `User::hasFrbasAccess()` **Line 92**), which always returns `false` for Interns and rejects the request before any controller executes.

5. **"What if I log in as an Officer, open DevTools, and POST `/frbas/identify-1n` with a frame of an Intern who belongs to a DIFFERENT Officer?"**
   - **What happens & why:** Even though `identify1N()` matches the face, `Controller::authorizeAttendanceTarget()` (`Controller.php` **Line 15**) checks `$student->frbasRegistration->under_officer_id === auth()->id()`. Since `under_officer_id` does not match, it aborts with **HTTP 403** and writes zero rows to `attendance_records`.

---

### B. Local PostgreSQL (`psql` / pgAdmin) Tricky Questions & Live Queries

6. **"Open PostgreSQL `devices` table. Why doesn't `api_key_hash` match the `X-API-Key`, and why did you use SHA-256 instead of AES encryption?"**
   - **Answer:** AES is two-way (anyone with the key or DB dump + app key can decrypt all camera keys). `Device::generateApiKey()` (`Device.php` **Line 47**) uses **one-way SHA-256** (`hash('sha256', $plainKey)`), and `Device::verifyApiKey()` (**Line 58**) verifies using constant-time `hash_equals()` to prevent timing attacks. Even if PostgreSQL is compromised, no plain `dev_...` key can be recovered.

7. **"Why do you have BOTH `attendance_events` and `attendance_records` in PostgreSQL? Isn't that redundant?"**
   - **Answer:** They serve two completely different purposes:
     - `attendance_events` is an **append-only forensic audit stream** of *every* camera/kiosk attempt (`verified`, `rejected_staff`, `rate_limited`, `service_error`, `unidentified`).
     - `attendance_records` is the **daily consolidated attendance table** (`check_in_at`, `check_out_at`, shift hours) used for calendars and CSV exports. Keeping them separate keeps reporting fast while never losing security/audit events.

8. **"Why did you create a separate `pending_intern_registrations` table instead of just adding `status = 'pending'` to `frbas_registrations`?"**
   - **Answer:**
     1. It keeps production biometric tables (`users`, `frbas_registrations`, `attendance_students`) 100% free of unapproved or rejected entries.
     2. Active `status = 'pending'` rows in `pending_intern_registrations` act as an **atomic concurrency lock**, preventing an Admin or another Developer from duplicate-registering that same Intern while the Officer's approval is pending.

9. **"Why is `under_officer_id` stored on `frbas_registrations` instead of `users`?"**
   - **Answer:** Biometric identity (`frbas_registrations`) is created during face enrollment (and queued in `pending_intern_registrations` before a `users` row even exists during Developer submission). Storing `under_officer_id` on `frbas_registrations` makes `Controller::authorizeAttendanceTarget()` (**Line 15**) and `OfficerInternController` work uniformly across pending approvals, direct Officer registration, and 1:N attendance.

10. **"Run a live SQL query in PostgreSQL right now to prove: (a) which Interns belong to an Officer, (b) their latest gate events, and (c) rejected leaves with Officer reasons."**
    - **Ready-to-run PostgreSQL queries (`psql` / pgAdmin):**
      ```sql
      -- (a) Interns under a specific Officer + their 1:N status
      SELECT s.roll_id, s.name, s.is_identifiable_1n, f.under_officer_id
      FROM attendance_students s
      JOIN frbas_registrations f ON f.id = s.frbas_registration_id
      WHERE f.type = 'intern'
      ORDER BY s.id DESC LIMIT 20;

      -- (b) Latest camera/gate events (including blocked staff & debounced punches)
      SELECT e.id, e.direction, e.status, e.similarity_score, e.failure_reason, e.captured_at
      FROM attendance_events e
      ORDER BY e.captured_at DESC LIMIT 20;

      -- (c) Rejected leaves showing the Officer's rejection reason
      SELECT id, user_id, start_date, end_date, status, rejection_reason
      FROM leaves
      WHERE status = 'rejected'
      ORDER BY updated_at DESC LIMIT 10;
      ```

---

### C. "Why Did You Design It This Way?" (Deep Architecture Grilling)

11. **"Why does `BiometricApiService::identify1N()` call `/face_identification` first and then fall back to `/face_encoding` + `/face_similarity`?"**
    - **Code:** `BiometricApiService.php` **Lines 331–420**.
    - **Answer:** Calling the external `/face_identification` microservice is fast for large galleries. However, if that container is temporarily out of sync or unreachable, the fallback (**Lines 404–420**) extracts the 512-dim vector via `/face_encoding` and compares against `attendance_students` (`is_identifiable_1n = true`) via `/face_similarity`, guaranteeing zero downtime.

12. **"What if two identical twins or very similar faces are in `attendance_students` during 1:N?"**
    - **Code:** `BiometricApiService.php` **Lines 369 & 404–420**.
    - **Answer:** A high similarity score alone is not enough. In the 1:N comparison, we enforce **both** `top1_score >= similarityThreshold (0.65)` **and** `(top1_score - top2_score) >= margin (0.08)`. If two candidates score too close together, the system rejects it as `ambiguous` instead of marking the wrong person.

13. **"Why does `DeviceCaptureController` return HTTP `503` with `retry_after_seconds: 2` when the vision server fails, instead of `500`?"**
    - **Code:** `DeviceCaptureController.php` **Lines 56–81**.
    - **Answer:** An unattended Raspberry Pi / edge camera must know the difference between a permanent error (`401` bad `X-API-Key`, `422` missing image) and a transient vision server timeout (`503`). Returning `503` with `retry: true` lets the edge script back off 2 seconds and retry cleanly while `attendance_events` records `service_error` for monitoring.

14. **"Why did you add a custom `419` handler in `bootstrap/app.php` instead of disabling CSRF on `/logout`?"**
    - **Code:** `bootstrap/app.php` **Lines 27–53**.
    - **Answer:** Disabling CSRF on `/logout` would expose users to **Logout CSRF attacks** (any external site could force-log out a user). Instead, `bootstrap/app.php` only redirects `419` to `/login` when `!$request->user()` (meaning the session genuinely expired due to inactivity), while still blocking forged `POST /logout` requests on active sessions.
