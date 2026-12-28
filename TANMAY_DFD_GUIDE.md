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
    subgraph S1["1. Browser Capture & Role Guard"]
        V1["identify-1n.blade.php<br>Captures webcam photo and sends it to server"]
        R1["routes/web.php (L47)<br>Receives POST /frbas/identify-1n request"]
        MW1["HasFrbasAccess.php (L26) & User.php (L92)<br>Verifies user has FRBAS permission in users table"]
    end

    subgraph S2["2. Sending to NIC Cloud & Comparing Encodings"]
        C1["Attendance1NController.php (L46, L279)<br>Converts captured photo into binary hex stream"]
        B1["BiometricApiService.php (L72, L105, L331)<br>Sends photo to NIC Cloud: checks 1 face, checks liveness, searches NIC 1:N"]
        B2["BiometricApiService.php (L129, L174, L404)<br>Sends live photo to NIC /face_encoding, then sends live + DB encodings to NIC /face_similarity"]
        FailV["HTTP 422 / 503 Response<br>Shows clear plain message: Face not matching / Please try again"]
    end

    subgraph S3["3. Role Check & Saving Attendance"]
        Auth["Controller.php (L15)<br>Checks if logged-in role is allowed to mark matched person"]
        FailA["HTTP 403 Forbidden<br>Shows clear message: You are not authorized for this person"]
        DB["PostgreSQL (attendance_records + attendance_events)<br>Saves check-in/out time, similarity score, and verified status"]
    end

    V1 --> R1 --> MW1 --> C1 --> B1
    B1 -->|No 1:N match yet| B2
    B1 -->|Person matched| Auth
    B2 -->|Person matched| Auth
    B2 -->|Spoof, crowd, or no match| FailV
    Auth -->|Not allowed| FailA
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
     - **Line 331** (`identify1N()`): Calls the NIC Cloud `/face_identification` endpoint (zero local embedding computation or local file/browser storage).
     - **Lines 404–420** (Secondary Cloud Pipeline): If `/face_identification` returns no match or is busy, it still stays **100% on the NIC Cloud Vision Server**—calling NIC `/face_encoding` (**Line 129**) to get the live 512-dim vector, reading saved cloud-generated encodings from **`attendance_students`** (`is_identifiable_1n = true`), and sending **both** to NIC `/face_similarity` (**Line 174**) on the NIC Cloud to compute the similarity score, enforcing both the threshold and top-1 vs top-2 margin.

6. **`app/Http/Controllers/Controller.php`** *(Base Authorization)*
   - **Important Line:** **Line 15** (`authorizeAttendanceTarget()`).
   - **What it does:** Verifies whether the logged-in user is allowed to mark the matched person. Inside Admin, all roles (Admin, Officer, Developer, Intern) are permitted.

7. **Database Tables Updated:**
   - **`attendance_records`** (`AttendanceRecord.php`): Inserts daily check-in/check-out timestamp and IP.
   - **`attendance_events`** (`AttendanceEvent.php`): Logs the 1:N match event, similarity score, and status.

### Code Logic & Probable Scientist Questions (Segment 1)
- **Why the code is structured this way:** Middleware (`HasFrbasAccess`) runs *before* `BiometricApiService` so unauthorized users fail fast without wasting NIC Cloud GPU/CPU calls. Inside `identify1N()`, the dual cloud pipeline guarantees uptime even if `/face_identification` is out of sync.
- **Q1: "What if two people look similar (e.g., scores 0.72 and 0.69)?"**
  - **Logic (`BiometricApiService.php` L404–L420):** Passing the `0.65` threshold alone is not enough—we also require `(top1 - top2) >= 0.08` margin. Since `0.72 - 0.69 = 0.03 < 0.08`, the system rejects it as `ambiguous` instead of marking the wrong person.
- **Q2: "What if NIC `/face_identification` returns an applicant ID not found locally?"**
  - **Logic (`BiometricApiService.php` L356–L392):** It logs a warning and automatically proceeds to the secondary NIC Cloud pipeline (`/face_encoding` + `/face_similarity`) against `attendance_students` (`is_identifiable_1n = true`).

---

## 2. Admin Camera Gateways & `X-API-Key` (`/admin/devices` + Raspberry Pi / IP Camera)

### How a Raspberry Pi / IP Camera Actually Connects & Works Step-by-Step
1. **Admin Provisioning (`/admin/devices`):** Admin creates a device (e.g., `GATE_IN_01`, `direction = 'in'`). `Device::generateApiKey()` creates a plain key `dev_<40 chars>` and stores **only its SHA-256 hash** in `devices.api_key_hash`. You copy that plain key once and put it into the Raspberry Pi's `.env` or Python config.
2. **Physical Hardware Setup on Raspberry Pi:**
   - A Raspberry Pi (with Pi Camera / USB Webcam / RTSP IP Camera) + optional IR/ultrasonic proximity sensor sits at the entrance/exit turnstile.
   - A small Python script (`cv2` + `requests`) captures a JPEG frame when a person approaches.
   - It sends a stateless HTTPS `POST` to `https://<your-server>/api/device/attendance/capture` with HTTP header `X-API-Key: dev_...` and **either** a raw JPEG file (`files={'image': frame_bytes}`) **or** a base64 string (`json={'image_base64': '...'}`). No browser login or CSRF token is needed.
3. **Server Frame Processing & Gate Relay Trigger:**
   - `VerifyDeviceApiKey` authenticates the `X-API-Key` against `devices.api_key_hash` and updates `last_ping_at`.
   - `DeviceCaptureController::capture()` converts the frame to hex (`extractHex()` L249), runs `BiometricApiService::identify1N()`, checks `is_identifiable_1n` (L108), blocks staff (L129–L159), checks 60s debounce (`AttendanceCalculationService::getDebounceRemainingSeconds()` L28), logs `attendance_events` (L190), syncs `attendance_records` (L203–L222), and returns HTTP `200` (`status: "verified"`).
   - **Raspberry Pi Relay Action:** When Python receives HTTP `200` with `status == "verified"`, it pulses a GPIO pin (e.g., `GPIO.output(18, HIGH)` for 3–5 seconds) to unlatch the physical turnstile. If it receives HTTP `503` (`retry: true, retry_after_seconds: 2`), it waits 2 seconds and retries automatically.

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph A1["1. Admin Creates Gateway & X-API-Key (/admin/devices)"]
        AC["AdminDeviceController.php (L12, L26, L64)<br>Admin creates camera device or regenerates compromised key"]
        DM["Device.php (L44)<br>Generates plain key dev_... and hashes it with SHA-256"]
        DB1["PostgreSQL: devices table<br>Saves SHA-256 api_key_hash and fixed direction (IN or OUT)"]
    end

    subgraph A2["2. Raspberry Pi Sends Photo with X-API-Key"]
        HW["Raspberry Pi / IP Camera Python Script<br>Captures JPEG and sends POST /api/device/attendance/capture with X-API-Key"]
        AR["routes/api.php (L16)<br>Routes hardware request through verifyDeviceApiKey guard"]
        VK["VerifyDeviceApiKey.php (L13) & Device.php (L58)<br>Compares X-API-Key hash safely using hash_equals() and updates last_ping_at"]
        F401["HTTP 401 Unauthorized<br>Clear message: Invalid or disabled device key"]
    end

    subgraph A3["3. NIC Cloud Matching, Policy Checks & Gate Relay"]
        DC1["DeviceCaptureController.php (L31, L43, L249)<br>Converts JPEG/base64 to hex and reads server-side direction (IN or OUT)"]
        DC2["BiometricApiService.php (L331)<br>Sends photo to NIC Cloud: checks 1 face, live person, and compares encodings"]
        DC3["DeviceCaptureController.php (L108, L129, L162)<br>Checks 1:N enrolled -> blocks staff (403) -> enforces 60s cooldown"]
        F503["HTTP 503 Retry Response<br>Logs service_error; tells Raspberry Pi to retry after 2 seconds"]
        DB2["PostgreSQL (L190-L225)<br>Saves verified punch in attendance_events + attendance_records"]
        GPIO["HTTP 200 -> Raspberry Pi GPIO Relay<br>Receives status=verified and opens turnstile gate for 3-5 seconds"]
    end

    AC --> DM --> DB1
    HW --> AR --> VK
    VK -->|Key invalid or revoked| F401
    VK -->|Key verified| DC1 --> DC2
    DC2 -->|Vision server busy| F503
    DC2 -->|Face matched| DC3 --> DB2 --> GPIO
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`app/Http/Controllers/Admin/AdminDeviceController.php`** *(Admin Device Manager)*
   - **Important Lines:** **Line 12** (`index()` lists gateways + `last_ping_at`), **Line 26** (`store()` creates device + calls `Device::generateApiKey()`), **Line 56** (`toggleStatus()` enables/disables device), **Line 64** (`regenerateKey()` rotates compromised key).

2. **`app/Models/Device.php`** *(Device & Crypto Key Model)*
   - **Important Lines:** **Line 44** (`generateApiKey()` creates `'dev_' . Str::random(40)` at **L46** and `hash('sha256', $plainKey)` at **L47**), **Line 58** (`verifyApiKey()` uses timing-safe `hash_equals()`).

3. **`routes/api.php`** *(Stateless Hardware Endpoint)*
   - **Important Line:** **Line 16** (`Route::post('/attendance/capture', [DeviceCaptureController::class, 'capture'])->middleware('verifyDeviceApiKey')`).

4. **`app/Http/Middleware/VerifyDeviceApiKey.php`** *(API Key Guard)*
   - **Important Line:** **Line 13** (`handle()`). Reads `X-API-Key` header, checks active `devices` rows via `verifyApiKey()`, updates `last_ping_at`, attaches `authenticated_device`, or returns HTTP `401`.

5. **`app/Http/Controllers/DeviceCaptureController.php`** *(Frame Ingestion & Gate Logic)*
   - **Important Lines:**
     - **Line 31 & Line 43** (`capture()`): Reads `$device->direction` strictly from DB (never from client payload).
     - **Line 249** (`extractHex()`): Accepts **both** multipart file `image` (`$request->file('image')`) and `image_base64` from Raspberry Pi/CCTV and converts binary bytes to hex.
     - **Lines 56–81**: Catches vision server timeouts, logs `service_error` in `attendance_events`, and returns HTTP `503` with `retry_after_seconds: 2`.
     - **Line 108**: Blocks students not enrolled for 1:N (`rejected_unregistered_1n`, HTTP `403`).
     - **Lines 129–159**: Blocks Officers/Developers (`rejected_staff`, HTTP `403`).
     - **Lines 162–187**: Enforces 60-second cooldown via `AttendanceCalculationService::getDebounceRemainingSeconds()`.
     - **Lines 190–225**: Logs `verified` in **`attendance_events`**, creates/updates today's **`attendance_records`** (`check_in_at` / `check_out_at` with `session_name = 'Device:' . $device->name`), and calculates daily summary.

6. **`app/Services/AttendanceCalculationService.php`** *(Cooldown & Shift Hours)*
   - **Important Lines:** **Line 20** (`isDebounced()`), **Line 28** (`getDebounceRemainingSeconds()` — 60s window), **Line 58** (`calculateDailySummary()` — computes total daily hours).

### Code Logic & Probable Scientist Questions (Segment 2)
- **Why the code is structured this way:** Hardware devices cannot use browser cookies or CSRF tokens, so `VerifyDeviceApiKey` authenticates a per-device `X-API-Key` header, while `DeviceCaptureController` trusts **only** the server-side `devices.direction` column.
- **Q1: "Why use `hash_equals()` in `Device::verifyApiKey()` (L58) instead of `===`?"**
  - **Logic:** Standard string comparison (`===`) exits early on the first mismatched byte, leaking timing side-channel clues. `hash_equals()` runs in constant time.
- **Q2: "If a student scans IN at 9:00 AM and scans OUT at 5:30 PM, how does `attendance_records` update without overwriting `check_in_at`?"**
  - **Logic (`DeviceCaptureController.php` L203–L222):** When `direction === 'in'` and `check_in_at` is empty, it sets `check_in_at`; when `direction === 'out'`, it preserves `check_in_at` and updates `check_out_at`, then `calculateDailySummary()` (L225) computes total shift hours.
- **Q3: "Why return HTTP `503` with `retry_after_seconds: 2` on vision timeout?"**
  - **Logic (`DeviceCaptureController.php` L56–L81):** So the Raspberry Pi distinguishes a transient vision server outage (`503` retryable) from a bad key (`401`) or unrecognized face (`422`), while `attendance_events` logs `service_error`.

---

## 3. Public 1:N Kiosk & Gate-In / Gate-Out (`/attendance/1n`, `/gate/in`, `/gate/out`)

### What Happens When a Frame Is Processed Here
Unauthenticated entrance terminals strictly for **Students / Interns**. Every 2.5 seconds, the browser webcam captures a frame and sends it to the controller, which converts it to hex, runs NIC 1:N (`BiometricApiService`), blocks staff (`403`), enforces 60-second debounce (`rate_limited`), and updates `attendance_events` + `attendance_records`.

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph P1["1. Public Kiosk & Gate Camera Capture (No Login)"]
        K1N["public-identify-1n.blade.php -> Attendance1NController::identify() (L46)<br>Captures webcam photo every 2.5s and converts it to hex"]
        Gate["terminal.blade.php -> GateTerminalController::capture() (L67)<br>Captures Gate-IN or Gate-OUT photo and converts it to hex"]
    end

    subgraph P2["2. NIC Cloud Comparison, Staff Block & 60s Cooldown"]
        Bio["BiometricApiService.php (L72, L105, L331, L404)<br>Sends photo to NIC Cloud: checks 1 face, liveness, searches 1:N / compares via NIC /face_similarity"]
        Staff["Controller.php (L15) & GateTerminalController (L165-L201)<br>Checks if matched person is a Student/Intern"]
        F403["HTTP 403 Forbidden<br>Logs rejected_staff; shows clear message: Reserved for Students only"]
        Deb["AttendanceCalculationService (L28) & GateTerminalController (L204-L238)<br>Checks if student already scanned at this gate within last 60 seconds"]
        F200["HTTP 200 Cooldown Notice<br>Logs rate_limited; shows clear cooldown message without duplicate punch"]
    end

    subgraph P3["3. Saving Verified Student Attendance"]
        DB["PostgreSQL (attendance_events + attendance_records)<br>Saves verified punch, updates check_in_at / check_out_at, returns green success card"]
    end

    K1N --> Bio
    Gate --> Bio
    Bio --> Staff
    Staff -->|Officer or Developer| F403
    Staff -->|Student Intern| Deb
    Deb -->|Scanned within 60s| F200
    Deb -->|Fresh scan| DB
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`app/Http/Controllers/Attendance1NController.php`** *(Public 1:N Kiosk)*
   - **Important Lines:** **Line 38** (`publicIndex()`), **Line 46** (`identify()`), **Line 279** (`extractHex()`).
   - **What it does:** Strips base64 prefix, converts image to hex, calls `identify1N()`, and passes `$isPublicKiosk = true` to `Controller::authorizeAttendanceTarget()` so staff are blocked with HTTP `403`.

2. **`app/Http/Controllers/GateTerminalController.php`** *(Gate-In / Gate-Out)*
   - **Important Lines:** **Lines 31 & 49** (`showIn()`, `showOut()`), **Line 67** (`capture()`), **Line 299** (`extractHex()`), **Lines 165–201** (Staff block -> `rejected_staff`), **Lines 204–238** (60s debounce -> `rate_limited`), **Line 218** (`calculateDailySummary()`).
   - **What it does:** Handles web gate kiosks (`/gate/in`, `/gate/out`), enforces student-only policy, suppresses rapid duplicate swipes for 60 seconds, and logs every event to **`attendance_events`** and **`attendance_records`**.

3. **`app/Http/Controllers/Controller.php`** *(Shared Authorization Guard)*
   - **Important Line:** **Line 15** (`authorizeAttendanceTarget($student, $isPublicKiosk)`).

### Code Logic & Probable Scientist Questions (Segment 3)
- **Why the code is structured this way:** Public kiosks and gates require zero login, so every guard (`isStaff`, `is_identifiable_1n`, and 60s debounce) must run server-side after biometric identification.
- **Q1: "Why does `GateTerminalController.php` (L165–L175) check three things (`frbasRegistration->type`, `stakeLevel->name`, and `department`) to detect staff?"**
  - **Logic:** Defense in depth. Even if an account is missing a `stake_level_id` or `frbasRegistration` link, any of the three checks catches staff, logs `rejected_staff` in `attendance_events`, and returns HTTP `403`.
- **Q2: "What happens if a student stands in front of the webcam kiosk for 10 seconds (4 frames at 2.5s intervals)?"**
  - **Logic (`GateTerminalController.php` L204–L238):** Frame 1 records attendance; Frames 2–4 hit the 60-second cooldown (`getDebounceRemainingSeconds()`), log `rate_limited` in `attendance_events`, and skip writing duplicate `attendance_records`.

---

## 4. Student / Intern Portal (`/password/force-reset`, `/trainee/my-attendance`, `/trainee/leave/apply`)

### What Happens in This Flow
1. **First Login & Forced Password Reset:** When a newly approved/registered Intern logs in with their 10-character Quick Password (`Str::random(10)`), `ForcePasswordReset` middleware blocks access to `/trainee/my-attendance` and redirects them to `/password/force-reset`. `PasswordChangeController::forceReset()` validates and hashes the new password (`Hash::make()`), updates `users`, and unlocks the portal.
2. **Attendance Calendar Sync:** `TraineeAttendanceController::myAttendance()` reads **`attendance_records`**, **`attendance_events`**, and **`leaves`** to display daily check-in/check-out times (recorded from Public 1:N / Gate-In / Gate-Out / Hardware Gateways) and displays any Officer `rejection_reason` directly under rejected leave dates.
3. **Applying for Leave:** `TraineeAttendanceController::applyLeave()` validates dates, links the request to the Intern's supervising Officer (`frbas_registrations.under_officer_id`), and inserts/updates **`leaves`**.

### Data Flow Diagram

```mermaid
flowchart TD
    L1["1. LoginController.php (L28) & User.php<br>Intern logs in with Quick Password Str::random(10)"] --> MW["2. bootstrap/app.php (L22) -> ForcePasswordReset.php<br>Blocks dashboard until password is changed"]
    MW --> PR["3. force-reset.blade.php -> PasswordChangeController.php (L12, L25, L58)<br>Hashes new password via Hash::make() and updates users table"]
    PR --> Cal["4. TraineeAttendanceController.php (L29) -> my-attendance.blade.php<br>Loads attendance_records, attendance_events, leaves + rejection_reason"]
    Cal --> Lv["5. my-attendance.blade.php -> TraineeAttendanceController.php (L238, L315)<br>Saves leave request via Leave.php into leaves table"]
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`resources/views/auth/passwords/force-reset.blade.php`** *(Blade View)*: Renders the mandatory first-time password reset form.
2. **`bootstrap/app.php`** (**Line 22**) & **`app/Http/Middleware/ForcePasswordReset.php`**: Intercepts unverified first-time logins and blocks access to `/trainee/my-attendance` until the temporary Quick Password is replaced.
3. **`app/Http/Controllers/Auth/PasswordChangeController.php`** (**Lines 12, 25, 58**): Renders reset form (`showForceResetForm`), validates and hashes new password (`Hash::make()` at **L58**), and updates **`users`** (`app/Models/User.php`).
4. **`resources/views/trainee/my-attendance.blade.php`** *(Blade View)*: Displays the Student monthly attendance calendar, leave application modal, and Officer `rejection_reason` under rejected dates.
5. **`app/Http/Controllers/TraineeAttendanceController.php`** (**Lines 29, 238, 315**): `myAttendance()` (**L29**) reads **`attendance_records`** (`AttendanceRecord.php`), **`attendance_events`** (`AttendanceEvent.php`), and **`leaves`** (`Leave.php`); `applyLeave()` (**L238, L315**) writes leave requests to **`leaves`** routed to `frbas_registrations.under_officer_id`.

### Code Logic & Probable Scientist Questions (Segment 4)
- **Why the code is structured this way:** First-time Interns receive a random 10-character Quick Password (`Str::random(10)`), so `ForcePasswordReset` ensures they cannot use the portal until they set a private `Hash::make()` password.
- **Q1: "If a new Intern hasn't logged in or reset their password yet, can they still mark attendance at Gate-In / Public 1:N?"**
  - **Logic:** Yes. Gate attendance depends on `attendance_students` (`is_identifiable_1n = true`), not portal login. Once they log in and reset their password, all prior gate punches are already waiting on their calendar (`myAttendance()` L29).
- **Q2: "Can an Intern assign themselves to a different Officer in DevTools during `applyLeave()`?"**
  - **Logic (`TraineeAttendanceController.php` L238):** No—the supervising Officer is resolved server-side from `frbas_registrations.under_officer_id`, never trusted from client input.

---

## 5. Officer Portal & Student–Officer Connectivity

### How Every Officer Feature & Student Connection Works
1. **Approving Developer-Submitted Interns (`/officer/intern-approvals`):**
   - `OfficerInternApprovalController::index()` (**L20**) loads **`pending_intern_registrations`** where `under_officer_id = auth()->id()` and `status = 'pending'`.
   - `photo()` (**L42**) streams the pending Intern's photo securely (authenticated route).
   - `approve()` (**L58**) runs inside a transaction: generates `$generatedPassword = Str::random(10)` (**L95**), creates **`users`** + **`frbas_registrations`** (`under_officer_id = officer->id`) + **`attendance_students`** (`is_identifiable_1n = true` at **L183**), and updates **`pending_intern_registrations`** (**L134**) to `approved`.
   - `reject()` (**L201**) updates **`pending_intern_registrations`** (**L228**) to `rejected`, releasing the concurrency lock.
2. **Direct Intern Registration:** Officer enrolls an Intern directly via `AttendanceController::register()` (**L34**, Quick Password at **L598**) with duplicate-face check (`BiometricApiService::findDuplicateFace()` **L223**).
3. **Supervised Interns & Export (`/officer/interns`):** `OfficerInternController.php` (`index` **L13**, `show` **L42**, `photo` **L66**, `exportAttendance` **L81**) scopes queries strictly to `under_officer_id = auth()->id()`.
4. **Leave Inbox (`/officer/leave`):** `OfficerLeaveController.php` (`inbox` **L14**, `approve` **L51** -> **L57**, `reject` **L66** -> **L78**) reads **`leaves`** for supervised interns and saves `leaves.rejection_reason`, which immediately displays on the Student's calendar.
5. **Officer 1:N (`/frbas/identify-1n`):** `Controller::authorizeAttendanceTarget()` (**L15**) permits **Self** and **Own Supervised Interns** (`under_officer_id === officer->id`), blocking other Officers' interns with HTTP `403`.

### Student <-> Officer Connectivity Diagram

```mermaid
flowchart LR
    subgraph STU["Student Portal (resources/views/trainee/my-attendance.blade.php)"]
        S_Gate["1. Attendance1NController.php / GateTerminalController.php / DeviceCaptureController.php<br>Student scans -> NIC Cloud verifies & compares encodings"]
        S_Cal["2. TraineeAttendanceController.php (L29) -> my-attendance.blade.php<br>Shows live attendance and Officer rejection reason"]
        S_Lv["3. TraineeAttendanceController.php (L238) -> Leave.php<br>Submits leave request to Supervising Officer"]
    end

    subgraph DB["Shared PostgreSQL Bridge (app/Models/*)"]
        T1["FrbasRegistration.php -> frbas_registrations<br>Links Student to Officer via under_officer_id"]
        T2["AttendanceRecord.php & AttendanceEvent.php<br>attendance_records & attendance_events"]
        T3["Leave.php -> leaves<br>Stores status & Officer rejection_reason"]
        T4["PendingInternRegistration.php -> pending_intern_registrations<br>Holds Developer-submitted intern + cloud encoding"]
    end

    subgraph OFF["Officer Portal (resources/views/officer/*)"]
        O_App["4. OfficerInternApprovalController.php (L20, L42, L58, L95, L183, L201)<br>intern-approvals.blade.php -> Creates User, saves encoding, generates Quick Password"]
        O_Int["5. OfficerInternController.php (L13, L42, L66, L81)<br>officer/interns/index.blade.php & show.blade.php -> Views & exports CSV"]
        O_Lv["6. OfficerLeaveController.php (L14, L51, L66)<br>leave-inbox.blade.php -> Approves or rejects with typed reason"]
        O_1N["7. Attendance1NController.php (L46) & Controller.php (L15)<br>Officer 1:N marks Self + Own Supervised Interns only"]
    end

    S_Gate -->|Saves punch| T2
    T2 -->|Displays| S_Cal
    T2 -->|Exports| O_Int
    S_Lv -->|Inserts| T3
    T1 -->|Routes to Officer| O_Lv
    T3 -->|Reads| O_Lv
    O_Lv -->|Saves status & reason| T3
    T3 -->|Shows on calendar| S_Cal
    O_App -->|Activates & saves encoding| T1
    O_App -->|Marks approved| T4
    O_1N -->|Saves punch| T2
```

### File-by-File Breakdown (What Each File Does & Important Lines)

1. **`resources/views/officer/intern-approvals.blade.php` & `app/Http/Controllers/OfficerInternApprovalController.php`** *(Pending Intern Approvals)*
   - **Important Lines:**
     - **Line 20** (`index()`): Lists pending Interns from **`pending_intern_registrations`** (`PendingInternRegistration.php`) assigned to this Officer.
     - **Line 42** (`photo()`): Streams the pending Intern's photo through authenticated authorization.
     - **Line 58** (`approve()`): Runs a transaction that generates `$generatedPassword = Str::random(10)` (**Line 95**), creates **`users`** (`User.php`) + **`frbas_registrations`** (`FrbasRegistration.php`) + **`attendance_students`** (`AttendanceStudent.php`, `is_identifiable_1n = true` at **Line 183**), and marks **`pending_intern_registrations`** `approved` (**Line 134**).
     - **Line 201** (`reject()`): Marks **`pending_intern_registrations`** `rejected` (**Line 228**), releasing the lock.

2. **`app/Http/Controllers/AttendanceController.php`** *(Direct Intern Registration)*
   - **Important Lines:** **Line 34** (`register()`), **Line 598** (`$generatedPassword = Str::random(10)`).
   - **What it does:** Allows an Officer to directly enroll an Intern under themselves (after `BiometricApiService::findDuplicateFace()` at **Line 223** confirms no duplicate face exists).

3. **`resources/views/officer/interns/index.blade.php`, `show.blade.php` & `app/Http/Controllers/Officer/OfficerInternController.php`** *(Supervised Interns & Export)*
   - **Important Lines:** **Line 13** (`index()`), **Line 42** (`show()`), **Line 66** (`photo()`), **Line 81** (`exportAttendance()`).
   - **What it does:** Reads **`frbas_registrations`**, **`attendance_students`**, and **`attendance_records`** filtered strictly by `under_officer_id = auth()->id()`, and streams CSV exports.

4. **`resources/views/officer/leave-inbox.blade.php` & `app/Http/Controllers/OfficerLeaveController.php`** *(Leave Inbox)*
   - **Important Lines:** **Line 14** (`inbox()`), **Line 51** (`approve()` — updates **`leaves`** via `Leave.php` at **Line 57**), **Line 66** (`reject()` — saves **`leaves.rejection_reason`** at **Line 78**).

5. **`app/Http/Controllers/Controller.php`** *(Officer 1:N Scope Guard)*
   - **Important Line:** **Line 15** (`authorizeAttendanceTarget()`).
   - **What it does:** Allows Officer 1:N (`Attendance1NController.php` **L46**) for **Self** (`$user->id === $student->user_id`) or **Own Supervised Interns** (`under_officer_id === $user->id`); blocks all other targets with HTTP `403`.

### Code Logic & Probable Scientist Questions (Segment 5)
- **Why the code is structured this way:** Every Officer query (`OfficerInternController`, `OfficerInternApprovalController`, `OfficerLeaveController`, `Controller::authorizeAttendanceTarget`) filters strictly by `under_officer_id === auth()->id()`, isolating each Officer's interns and approvals.
- **Q1: "What happens if the database crashes halfway through `OfficerInternApprovalController::approve()` (L58) after creating the `users` row but before saving `attendance_students`?"**
  - **Logic:** All inserts and updates inside `approve()` are wrapped in a database transaction, so a failure at any step rolls back the entire approval—leaving zero orphan users without biometric records.
- **Q2: "What if Officer A changes the ID in `/officer/interns/5` or `/officer/interns/5/photo` to view Officer B's intern?"**
  - **Logic (`OfficerInternController.php` L42, L66):** Queries scope strictly to `under_officer_id = auth()->id()`, blocking unauthorized cross-officer access (IDOR protection).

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
    - **Answer:** **Both stages compute 100% on the NIC Cloud Vision Server**—we never compute or store embeddings locally on the laptop or browser. Calling NIC Cloud `/face_identification` is fast for large galleries; if that container has no match or is temporarily out of sync, the secondary cloud pipeline (**Lines 404–420**) gets the live vector from NIC `/face_encoding`, reads the saved cloud encodings from PostgreSQL (`attendance_students`), and sends both to NIC `/face_similarity` so the NIC Cloud computes the match score.

12. **"What if two identical twins or very similar faces are in `attendance_students` during 1:N?"**
    - **Code:** `BiometricApiService.php` **Lines 369 & 404–420**.
    - **Answer:** A high similarity score alone is not enough. In the 1:N comparison, we enforce **both** `top1_score >= similarityThreshold (0.65)` **and** `(top1_score - top2_score) >= margin (0.08)`. If two candidates score too close together, the system rejects it as `ambiguous` instead of marking the wrong person.

13. **"Why does `DeviceCaptureController` return HTTP `503` with `retry_after_seconds: 2` when the vision server fails, instead of `500`?"**
    - **Code:** `DeviceCaptureController.php` **Lines 56–81**.
    - **Answer:** An unattended Raspberry Pi / edge camera must know the difference between a permanent error (`401` bad `X-API-Key`, `422` missing image) and a transient vision server timeout (`503`). Returning `503` with `retry: true` lets the edge script back off 2 seconds and retry cleanly while `attendance_events` records `service_error` for monitoring.

14. **"Why did you add a custom `419` handler in `bootstrap/app.php` instead of disabling CSRF on `/logout`?"**
    - **Code:** `bootstrap/app.php` **Lines 27–53**.
    - **Answer:** Disabling CSRF on `/logout` would expose users to **Logout CSRF attacks** (any external site could force-log out a user). Instead, `bootstrap/app.php` only redirects `419` to `/login` when `!$request->user()` (meaning the session genuinely expired due to inactivity), while still blocking forged `POST /logout` requests on active sessions.
