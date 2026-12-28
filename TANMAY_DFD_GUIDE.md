# TANMAY'S COMPLETE NON-TECH + TECH DFD GUIDE
### 100% NIC AI Cloud Biometrics | 1:N, Camera Gateways (`X-API-Key`), Public Kiosks/Gates, Student Portal & Officer Portal
#### Centre of Excellence in Artificial Intelligence (COE-AI), National Informatics Centre (NIC), Kolkata

---

## How to Read This Guide
Every section is written in two layers so you can understand it easily **and** answer any Scientist question:
1. **Simple Non-Tech Explanation:** Plain English of what happens on screen and why.
2. **Technical Code & Database Breakdown:** Exact **Mermaid DFD**, **Blade views**, **Routes**, **Middleware**, **Controllers**, **Services**, **Models**, **Line Numbers**, and **PostgreSQL Tables**.

---

## 1. Admin 1:N Face Identification (`/frbas/identify-1n`)

### Simple Non-Tech Explanation
Inside the Admin Portal, nobody has to type a Roll No or Face ID. You just look at the camera. The system sends the photo to the **NIC AI Cloud**, which checks: (1) is there only 1 face, (2) is it a real live human and not a photo/phone screen, and (3) who is this person among all registered Officers, Developers, and Interns? Once the NIC AI Cloud identifies the person, Laravel saves the attendance in PostgreSQL.

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph S1["1. Browser Capture & Security Guard"]
        V1["resources/views/frbas/identify-1n.blade.php<br>Captures webcam photo and sends it to server"]
        R1["routes/web.php (Line 47)<br>POST /frbas/identify-1n"]
        MW1["HasFrbasAccess.php (L26) & User.php (L92)<br>Verifies user has FRBAS permission in users table"]
    end

    subgraph S2["2. 100% NIC AI Cloud Pipeline (Zero Local AI)"]
        C1["Attendance1NController.php (L46, L279)<br>Converts captured photo into binary hex stream"]
        B1["BiometricApiService.php (L72, L105, L331)<br>Sends photo to NIC Cloud: /face_count -> /face_antispoof -> /face_identification"]
        B2["BiometricApiService.php (L129, L174, L404)<br>If no 1:N match: NIC /face_encoding + NIC /face_similarity against cloud vectors in DB"]
        FailV["HTTP 422 / 503 Response<br>Shows plain user-friendly message (never raw JSON)"]
    end

    subgraph S3["3. Role Check & Saving Attendance"]
        Auth["Controller.php (L15)<br>authorizeAttendanceTarget(): Admin allowed for Officer, Developer & Intern"]
        FailA["HTTP 403 Forbidden<br>Blocks unauthorized target"]
        DB["PostgreSQL: AttendanceRecord.php + AttendanceEvent.php<br>Saves attendance_records + attendance_events"]
    end

    V1 --> R1 --> MW1 --> C1 --> B1
    B1 -->|If /face_identification has no match| B2
    B1 -->|Person matched| Auth
    B2 -->|Person matched| Auth
    B2 -->|Spoof, crowd, or no match| FailV
    Auth -->|Not allowed| FailA
    Auth -->|Allowed| DB
```

### Detailed File-by-File Breakdown
1. **`resources/views/frbas/identify-1n.blade.php`** *(Blade View)*: Captures webcam photo as base64 (`image_base64`) and sends an AJAX `POST` with the CSRF token.
2. **`routes/web.php` (Line 47)**: Routes `POST /frbas/identify-1n` through `auth`, `forcePasswordReset`, and `hasFrbasAccess`.
3. **`app/Http/Middleware/HasFrbasAccess.php` (Lines 13–38)** & **`app/Models/User.php` (Lines 92–101)**: Checks `users.role` and `users.frbas_access`. Admin always passes; Interns are always blocked; Officers/Developers need `frbas_access === true` and `auth_area === 'user'`.
4. **`app/Http/Controllers/Attendance1NController.php` (Lines 46–235, 279)**:
   - `identify()` converts base64 to hex (`extractHex()` **L279**), calls `identify1N()`, logs `service_error` if NIC Cloud is down (**L68–L83**), and blocks non-1:N students (`is_identifiable_1n === false`, **L110–L133**).
   - **Auto Check-In / Check-Out Heuristic (L170–L175):** When `direction = 'auto'`, first scan of the day sets `check_in_at` (`in`), and subsequent scans automatically switch to `out` (`check_out_at`).
   - **60-Second Debounce (L178–L210):** Calls `AttendanceCalculationService::getDebounceRemainingSeconds()` and logs `rate_limited` in `attendance_events` if scanned again within 60 seconds.
5. **`app/Services/BiometricApiService.php` (Lines 72, 105, 129, 174, 331–420)**:
   - `checkSingleFace()` (**L72**) -> NIC `/face_count == 1`.
   - `checkLiveness()` (**L105**) -> NIC `/face_antispoof`.
   - `identify1N()` (**L331**) -> NIC `/face_identification` (`similarity >= 0.65`).
   - Secondary Cloud Pipeline (**L404–L420**): If `/face_identification` has no match, gets live vector from NIC `/face_encoding` (**L129**), reads cloud-issued vectors from `attendance_students` (`is_identifiable_1n = true`), and sends **both** to NIC `/face_similarity` (**L174**), enforcing `score >= 0.65` AND `(top1 - top2) >= 0.08` margin.
6. **`app/Http/Controllers/Controller.php` (Line 15)**: `authorizeAttendanceTarget()` allows Admin to mark all three roles (Officer, Developer, Intern).
7. **Database Tables Updated:** `attendance_records` (`AttendanceRecord.php`) and `attendance_events` (`AttendanceEvent.php`).

---

## 2. Admin Camera Gateways & `X-API-Key` (`/admin/devices` + Raspberry Pi / IP Camera)

### Simple Non-Tech Explanation
In `/admin/devices`, Admin registers physical gate cameras (e.g., `GATE_IN_01`) and gets a secret `X-API-Key` (like `dev_...`). We put that key inside a Raspberry Pi or IP Camera script at the gate. Whenever a student walks past the camera, the Raspberry Pi sends the photo + `X-API-Key` to our server. Our server checks the key, asks the **NIC AI Cloud** who it is, logs the punch, and sends back `HTTP 200`, which tells the Raspberry Pi to open the turnstile gate for 3–5 seconds!

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph A1["1. Admin Creates Gateway & X-API-Key (/admin/devices)"]
        AC["AdminDeviceController.php (L12, L26, L56, L64)<br>Create device, toggle status, or regenerate compromised key"]
        DM["Device.php (L44)<br>Generates dev_ + 40 chars and hashes with SHA-256"]
        DB1["PostgreSQL: devices table<br>Saves api_key_hash and fixed direction (in or out)"]
    end

    subgraph A2["2. Raspberry Pi / IP Camera Connects via X-API-Key"]
        HW["Raspberry Pi Python Script<br>Captures JPEG -> POST /api/device/attendance/capture + Header X-API-Key"]
        AR["routes/api.php (Line 16)<br>Routes hardware request through verifyDeviceApiKey middleware"]
        VK["VerifyDeviceApiKey.php (L13) & Device.php (L58)<br>Verifies key using constant-time hash_equals() & updates last_ping_at"]
        F401["HTTP 401 Unauthorized<br>Invalid, missing, or disabled device key"]
    end

    subgraph A3["3. NIC Cloud Matching, Policy Checks & Gate Relay"]
        DC1["DeviceCaptureController.php (L31, L43, L249)<br>extractHex() reads JPEG/base64; reads DB direction (in or out)"]
        DC2["BiometricApiService::identify1N() (L331)<br>Sends photo to NIC AI Cloud (/face_count, /face_antispoof, 1:N)"]
        DC3["DeviceCaptureController.php (L108, L129, L162)<br>1:N enrolled check -> Staff 403 block -> 60s Debounce (L28)"]
        F503["HTTP 503 (retry_after_seconds: 2)<br>Logs service_error; Raspberry Pi retries after 2s"]
        DB2["PostgreSQL: AttendanceEvent.php + AttendanceRecord.php<br>Saves event, updates check_in_at/check_out_at, runs calculateDailySummary()"]
        GPIO["HTTP 200 -> Raspberry Pi GPIO Relay<br>Unlatches physical turnstile for 3-5 seconds"]
    end

    AC --> DM --> DB1
    HW --> AR --> VK
    VK -->|Invalid or disabled| F401
    VK -->|Valid active device| DC1 --> DC2
    DC2 -->|NIC Cloud busy| F503
    DC2 -->|Face matched| DC3 --> DB2 --> GPIO
```

### Detailed File-by-File Breakdown
1. **`app/Http/Controllers/Admin/AdminDeviceController.php` (Lines 12, 26, 56, 64, 77)**: Manages `/admin/devices` (`index`, `store`, `toggleStatus`, `regenerateKey`, `destroy`).
2. **`app/Models/Device.php` (Lines 44, 58)**: `generateApiKey()` creates `'dev_' . Str::random(40)` (**L46**) and stores only `hash('sha256', $plainKey)` (**L47**). `verifyApiKey()` (**L58**) uses `hash_equals()`.
3. **`routes/api.php` (Line 16)**: Stateless endpoint `POST /api/device/attendance/capture` guarded by `verifyDeviceApiKey`.
4. **`app/Http/Middleware/VerifyDeviceApiKey.php` (Line 13)**: Validates `X-API-Key` against active `devices`, updates `last_ping_at`, or returns `401`.
5. **`app/Http/Controllers/DeviceCaptureController.php` (Lines 31–272)**:
   - **Line 43:** Reads `$device->direction` strictly from DB (camera cannot fake `in` vs `out`).
   - **Line 249 (`extractHex`):** Accepts both multipart `image` file (`$request->file('image')`) and `image_base64`.
   - **Lines 56–81:** Logs `service_error` in `attendance_events` and returns `503` with `retry_after_seconds: 2` on NIC Cloud timeout.
   - **Lines 108, 129–159, 162–187:** Enforces `is_identifiable_1n`, blocks staff (`403`), and runs 60s debounce (`AttendanceCalculationService::getDebounceRemainingSeconds()`).
   - **Lines 190–225:** Inserts `verified` into `attendance_events`, syncs `attendance_records`, and calls `calculateDailySummary()`.

---

## 3. Public 1:N Kiosk & Gate-In / Gate-Out (`/attendance/1n`, `/gate/in`, `/gate/out`)

### Simple Non-Tech Explanation
Public kiosks and Gate-In / Gate-Out screens work without login, so **only Students / Interns** are allowed to mark attendance here. If an Officer or Developer tries to scan here, the system politely blocks them (`403`) and tells them to use their own portal. Also, if a student stands in front of the gate camera for 10 seconds, the **60-second cooldown** stops duplicate punches from flooding the database.

### Data Flow Diagram

```mermaid
flowchart TD
    subgraph P1["1. Public Camera Capture (No Login)"]
        K1N["public-identify-1n.blade.php -> Attendance1NController::identify() (L46)<br>Routes via routes/web.php (L249)"]
        Gate["terminal.blade.php -> GateTerminalController::capture() (L67)<br>Routes via routes/web.php (L252-L254)"]
    end

    subgraph P2["2. NIC AI Cloud, Student-Only Guard & 60s Cooldown"]
        Bio["BiometricApiService.php (L72, L105, L331, L404)<br>Sends photo to NIC Cloud: 1 face -> liveness -> 1:N / /face_similarity"]
        Staff["Controller::authorizeAttendanceTarget(student, true) (L15)<br>& GateTerminalController Staff Check (L165-L201)"]
        F403["HTTP 403 Forbidden<br>Logs rejected_staff in attendance_events (Officers/Devs blocked)"]
        Deb["AttendanceCalculationService::getDebounceRemainingSeconds() (L28)<br>GateTerminalController (L204-L238)"]
        F200["HTTP 200 Cooldown Notice<br>Logs rate_limited without duplicate attendance_records"]
    end

    subgraph P3["3. Verified Punch & Shift Summary"]
        DB["PostgreSQL: attendance_events + attendance_records<br>Runs calculateDailySummary() (L58) and shows green confirmation"]
    end

    K1N --> Bio
    Gate --> Bio
    Bio --> Staff
    Staff -->|Officer or Developer| F403
    Staff -->|Student Intern| Deb
    Deb -->|Scanned within 60s| F200
    Deb -->|Fresh scan| DB
```

### Detailed File-by-File Breakdown
1. **`routes/web.php` (Lines 248–254)**: Exposes `/attendance/1n` (`Attendance1NController::publicIndex()` L38, `identify()` L46) and `/gate/in`, `/gate/out`, `POST /gate/capture` (`GateTerminalController`).
2. **`app/Http/Controllers/Controller.php` (Line 15)**: `authorizeAttendanceTarget($student, true)` sets `$isPublicKiosk = true` so only `intern` targets are allowed.
3. **`app/Http/Controllers/GateTerminalController.php` (Lines 31, 49, 67, 165–296, 299)**:
   - **Lines 165–201 (3-Way Staff Block):** Checks `frbasRegistration->type !== 'intern'`, `stakeLevel->name`, and `department`. Blocks staff as `rejected_staff` (`403`).
   - **Lines 204–238 (60s Debounce):** Calls `getDebounceRemainingSeconds()` and logs `rate_limited` in `attendance_events` if scanned again within 60 seconds (returning `cooldown_remaining` + `daily_summary` without duplicating punches).
   - **Lines 254–275 (Smart IN/OUT Sync):** On `in`, sets `check_in_at` **only if not already set** (`!$record->check_in_at`) so re-entering after lunch never erases the morning arrival time; on `out`, updates `check_out_at` to the latest exit time.
   - **Lines 278–296 (Live Shift Summary):** Calls `AttendanceCalculationService::calculateDailySummary()` (**L278**) in real time and returns `"Welcome, <Name>! Punch recorded."` / `"Goodbye, <Name>! Punch recorded."` with `daily_summary`.

---

## 4. Student / Intern Portal (`/password/force-reset`, `/user/home`, `/my-attendance`, `/leave/apply`)

### Simple Non-Tech Explanation
When an Intern is registered, the system creates a temporary 10-character Quick Password. On their first login, the portal **forces** them to set their own private password. Inside their portal (`/user/home` or `/my-attendance`), they see a monthly calendar showing every Gate-In / Gate-Out / 1:N punch, their total daily hours, and a form to apply for leave. If an Officer rejects their leave, the Officer's typed **rejection reason** appears in the **Leave Request Update** banner and on the calendar—and the Intern can click **Re-appeal Leave** (or click the rejected date) to update their reason and re-submit for Officer review.

### Data Flow Diagram

```mermaid
flowchart TD
    L1["1. LoginController.php (L28) & User.php<br>Intern logs in with Quick Password Str::random(10)"] --> MW["2. bootstrap/app.php (L22) -> ForcePasswordReset.php (L20)<br>Blocks dashboard until password_changed is true"]
    MW --> PR["3. force-reset.blade.php -> PasswordChangeController.php (L12, L25, L58)<br>Hashes new password via Hash::make() and updates users table"]
    PR --> Cal["4. HomeController::userHome() (L128) & TraineeAttendanceController::myAttendance() (L29)<br>user/home.blade.php & trainee/my-attendance.blade.php show calendar + rejection_reason"]
    Cal --> Lv["5. openLeaveModalFromCell(this) -> TraineeAttendanceController::applyLeave() (L238, L315)<br>Apply or Re-appeal rejected leave -> resets leaves.status='pending' & clears rejection_reason"]
```

### Detailed File-by-File Breakdown
1. **`resources/views/auth/passwords/force-reset.blade.php`**, **`bootstrap/app.php` (Line 22)** & **`app/Http/Middleware/ForcePasswordReset.php` (Line 20)**: Intercepts first-time logins (`!$user->password_changed`) before `/user/home` or `/my-attendance` can open.
2. **`app/Http/Controllers/Auth/PasswordChangeController.php` (Lines 12, 25, 58)**: `showForceResetForm()` (L12) and `forceReset()` (L25) hash the new password with `Hash::make()` (L58) and update **`users`**.
3. **`resources/views/user/home.blade.php`**, **`resources/views/trainee/my-attendance.blade.php`**, **`app/Http/Controllers/HomeController.php` (Line 128)** & **`app/Http/Controllers/TraineeAttendanceController.php` (Lines 29, 238, 315–328)**:
   - `userHome()` (**L128**) and `myAttendance()` (**L29**) read **`attendance_records`**, **`attendance_events`**, and **`leaves`** (including `rejection_reason`).
   - Both views pass leave/rejection data via safe `data-*` attributes into `openLeaveModalFromCell(this)` (preventing multi-line rejection reasons from breaking JS) and provide a **Re-appeal Leave** button in the top **Leave Request Update** banner.
   - `applyLeave()` (**L238, L315–L328**) saves new leaves or **re-appeals rejected leaves** by resetting `status = 'pending'`, `rejection_reason = null`, `reviewed_by = null`, `reviewed_at = null`, and routing back to `under_officer_id`.

---

## 5. Officer Portal: Dashboard, Attendance Calculation, Export, Approvals & Leave

### Simple Non-Tech Explanation
The Officer Portal is the supervisor hub. An Officer can:
1. **View their Supervised Interns Dashboard** (`/officer/interns`) — sees **only** the interns assigned under them, along with each student's punch-in, punch-out, and total shift duration.
2. **Calculate Total Shift Time & Multiple Punches:** Every verified `in` and `out` event in `attendance_events` is paired chronologically in `Asia/Kolkata` timezone to compute total minutes and hours (and flags missing `OUT` punches!).
3. **Export Attendance CSV** (`/officer/interns/export`) — downloads a clean Excel-ready CSV for any date range (`from_date` to `to_date`) showing Check-in, Check-out, Session, and Similarity %.
4. **Approve/Reject Developer-Submitted Interns** (`/officer/intern-approvals`) — reviews the photo and details, and on approval generates the Intern's Quick Password and activates 1:N.
5. **Direct Intern Registration** — enrolls an Intern directly under themselves without waiting for approval.
6. **Leave Inbox** (`/officer/leave`) — approves or rejects Intern leave requests with a mandatory typed rejection reason.
7. **Officer 1:N** (`/frbas/identify-1n`) — marks attendance for **Self** and **Own Supervised Interns** only.

### How Punch-In, Punch-Out, Total Time & CSV Export Work (`AttendanceCalculationService` & `OfficerInternController`)

```mermaid
flowchart TD
    E1["attendance_events table<br>All verified IN and OUT punches for student today (Asia/Kolkata)"] --> Calc["AttendanceCalculationService::calculateDailySummary() (L58-L125)"]
    Calc --> Pair["Pairs each IN with next OUT (Line 111: diffInMinutes)<br>Sums totalMinutes across multiple sessions; flags Missing OUT (Line 98)"]
    Pair --> Sum["Returns total_minutes, formatted_duration, first_in_at, last_out_at"]

    Rec["attendance_records + frbas_registrations<br>Filtered by under_officer_id = auth()->id() (Line 89)"] --> Exp["OfficerInternController::exportAttendance() (L81-L120)"]
    Exp --> CSV["Streams CSV: Name, Email, Phone, Dept, Domain, Date, Check-in, Check-out, Session, Similarity %"]
```

### Detailed File-by-File Breakdown
1. **`app/Services/AttendanceCalculationService.php` (Lines 20, 28, 58–125)**:
   - `isDebounced()` (**L20**) & `getDebounceRemainingSeconds()` (**L28**): Enforces the 60-second cooldown per student and gate direction.
   - `calculateDailySummary()` (**L58–L125**): Queries `attendance_events` (`status = 'verified'`, ordered `captured_at ASC`) in `'Asia/Kolkata'` timezone, pairs `in` -> `out` intervals (**L111** `$currentIn->diffInMinutes($time)`), sums `$totalMinutes`, and flags incomplete punches (**L98–L105** `'Missing OUT punch'`).
2. **`resources/views/officer/interns/index.blade.php`**, **`show.blade.php`** & **`app/Http/Controllers/Officer/OfficerInternController.php` (Lines 13, 42, 66, 81–120)**:
   - `index()` (**L13**), `show()` (**L42**), `photo()` (**L66**): Scope all queries to `under_officer_id = auth()->id()` (IDOR protection).
   - `exportAttendance()` (**L81–L120**): Queries `FrbasRegistration::where('type', 'intern')->where('under_officer_id', $officerId)` (**L88–L91**) and `attendanceRecords` between `from_date` and `to_date` (**L98–L101**), returning a `text/csv` download (**L116–L119**).
3. **`resources/views/officer/intern-approvals.blade.php`** & **`app/Http/Controllers/OfficerInternApprovalController.php` (Lines 20, 42, 58, 95, 134, 183, 201, 228)**:
   - `index()` (**L20**) & `photo()` (**L42**): Show pending interns and stream photos securely.
   - `approve()` (**L58**): Runs inside a DB transaction—generates `$generatedPassword = Str::random(10)` (**L95**), creates `users` + `frbas_registrations` + `attendance_students` (`is_identifiable_1n = true` at **L183**), and updates `pending_intern_registrations` (`approved` at **L134**).
   - `reject()` (**L201**): Updates `pending_intern_registrations` (`rejected` at **L228**), releasing the lock.
4. **`app/Http/Controllers/AttendanceController.php` (Lines 34, 598)**: Allows Officer direct intern registration (`$generatedPassword = Str::random(10)` at **L598**) after `BiometricApiService::findDuplicateFace()` (**L223**).
5. **`resources/views/officer/leave-inbox.blade.php`** & **`app/Http/Controllers/OfficerLeaveController.php` (Lines 14, 51, 57, 66, 78)**: Updates `leaves.status` and saves `leaves.rejection_reason`.
6. **`app/Http/Controllers/Controller.php` (Line 15)**: `authorizeAttendanceTarget()` allows Officer 1:N (`Attendance1NController.php` **L46**) for **Self** or **Own Supervised Interns** only.

---

## 6. Combined Student <-> Officer Connectivity DFD

```mermaid
flowchart LR
    subgraph STU["Student Portal (user/home.blade.php & trainee/my-attendance.blade.php)"]
        S_Gate["1. Attendance1NController / GateTerminalController / DeviceCaptureController<br>Student scans -> NIC AI Cloud verifies -> logs attendance_events & attendance_records"]
        S_Cal["2. HomeController (L128) & TraineeAttendanceController (L29)<br>Shows punch-in/out calendar, daily hours, rejection_reason & Re-appeal Leave button"]
        S_Lv["3. TraineeAttendanceController::applyLeave() (L238, L315)<br>Applies or re-appeals rejected leave routed to Supervising Officer"]
    end

    subgraph DB["Shared PostgreSQL Bridge (app/Models/*)"]
        T1["FrbasRegistration.php -> frbas_registrations<br>Links Student to Officer via under_officer_id"]
        T2["AttendanceRecord.php & AttendanceEvent.php<br>attendance_records & attendance_events"]
        T3["Leave.php -> leaves<br>Stores status & Officer rejection_reason"]
        T4["PendingInternRegistration.php -> pending_intern_registrations<br>Holds Developer-submitted intern + NIC cloud encoding"]
    end

    subgraph OFF["Officer Portal (resources/views/officer/*)"]
        O_App["4. OfficerInternApprovalController.php (L58, L95, L183)<br>Approves intern, saves cloud encoding, generates Quick Password"]
        O_Int["5. OfficerInternController.php (L13, L81) & AttendanceCalculationService (L58)<br>Calculates daily hours, views interns & exports CSV"]
        O_Lv["6. OfficerLeaveController.php (L14, L51, L66)<br>Approves or rejects leave with typed reason"]
        O_1N["7. Attendance1NController.php (L46) & Controller.php (L15)<br>Officer 1:N marks Self + Own Supervised Interns only"]
    end

    S_Gate -->|Saves punch| T2
    T2 -->|Displays| S_Cal
    T2 -->|Calculates & exports| O_Int
    S_Lv -->|Inserts| T3
    T1 -->|Routes by under_officer_id| O_Lv
    T3 -->|Reads| O_Lv
    O_Lv -->|Saves status & rejection_reason| T3
    T3 -->|Shows on calendar| S_Cal
    O_App -->|Activates & sets under_officer_id| T1
    O_App -->|Marks approved| T4
    O_1N -->|Saves punch| T2
```

---

## 7. NIC AI Cloud vs PostgreSQL Reset Query (`TRUNCATE`) — How Re-Registration Works

### What Happens During Normal Registration vs When We Run `TRUNCATE`
During normal registration (`AttendanceController::register()`):
1. Laravel sends the image hex to **NIC AI Cloud `/face_encoding`**, which returns the 512-dimensional vector embedding.
2. Laravel stores that cloud vector in PostgreSQL (`attendance_students.embedding`) linked to `user_id` and `frbas_registration_id`, **and** registers `job_id = $student->id` in the NIC AI Cloud 1:N container via `BiometricApiService::registerFace1N()` (**Line 201**).

During development/testing, we sometimes run this reset command:
```sql
TRUNCATE TABLE attendance_records CASCADE;
TRUNCATE TABLE attendance_students RESTART IDENTITY CASCADE;
```

### Scientist Question: *"Wait—that `TRUNCATE` only clears your local PostgreSQL table, NOT the NIC Cloud! If the face is STILL in the NIC Cloud, how can you register the exact same face again when your code blocks duplicate faces?"*

**Exact Code Answer (`BiometricApiService::findDuplicateFace()`, Lines 223–310):**
1. When you register a face, `findDuplicateFace()` first asks **NIC Cloud `/face_identification`** (**Line 228**). Even if the NIC Cloud still has the old `job_id` (say, old ID `5`) and returns `matched_top1_applicant_id = 5`, **Lines 236–243** immediately look up ID `5` in PostgreSQL:
   ```php
   $matchedStudent = AttendanceStudent::with('frbasRegistration')
       ->where('id', $applicantId)->...->first();
   ```
2. Because `TRUNCATE TABLE attendance_students` wiped ID `5` from PostgreSQL, `$matchedStudent` is `null`—so **Line 243 (`if ($matchedStudent ...)`) evaluates to `false`**, and Laravel ignores the stale NIC Cloud ID.
3. Next, `findDuplicateFace()` checks all active rows in PostgreSQL **`attendance_students`** (**Line 267**) and **`pending_intern_registrations`** (**Line 295**) via NIC `/face_similarity`. Since PostgreSQL was cleared, registration succeeds.
4. **Why it is safe in production:** *"This `TRUNCATE ... RESTART IDENTITY` command is strictly a dev/test reset script and is **never** run in production. Once a user is registered in PostgreSQL, `findDuplicateFace()` blocks duplicate registration across all roles (Student, Developer, Officer) and pending approvals."*

---

## 8. Tricky Scientist Questions: DevTools Attacks, Local PostgreSQL & Architecture

### A. Chrome DevTools Live Attack Tests
1. **"Open DevTools -> Network -> Copy `POST /gate/capture` or `POST /api/device/attendance/capture`, change `direction` from `in` to `out`, and replay it!"**
   - On hardware gateway (`DeviceCaptureController.php` **L43**): `$direction = $device->direction` reads strictly from PostgreSQL `devices`—client `direction` is ignored. On web Gate-In/Out (`GateTerminalController.php` **L67**), `VerifyCsrfToken` + 60s debounce (**L204–L238**) block abuse.
2. **"Run a JS `for` loop in DevTools Console firing 10 `POST /gate/capture` requests in 2 seconds!"**
   - `AttendanceCalculationService::getDebounceRemainingSeconds()` (**L28**) allows only the first punch into `attendance_records`; the rest are suppressed as `rate_limited` in `attendance_events`.
3. **"Check DevTools -> Application -> `localStorage` / `Cookies` for embeddings or session tampering!"**
   - Zero embeddings exist in `localStorage`/`sessionStorage`; Laravel session cookies are AES-256-CBC encrypted and HMAC-signed (`HttpOnly`).
4. **"Log in as an Officer and POST `/frbas/identify-1n` with an Intern from a DIFFERENT Officer!"**
   - `Controller::authorizeAttendanceTarget()` (**L15**) checks `under_officer_id === auth()->id()` and returns **HTTP 403**.

### B. Local PostgreSQL (`psql` / pgAdmin) Tricky Questions & Live Queries
5. **"Why is `devices.api_key_hash` SHA-256 instead of AES encrypted?"**
   - SHA-256 is one-way (`Device.php` **L47**); even a database dump cannot recover plain `dev_...` keys. Verified via constant-time `hash_equals()` (**L58**).
6. **"Why have BOTH `attendance_events` and `attendance_records`?"**
   - `attendance_events` is the forensic append-only stream of every attempt (`verified`, `rejected_staff`, `rate_limited`, `service_error`), used by `calculateDailySummary()` (**L58**) to pair multiple IN/OUT punches. `attendance_records` is the fast daily summary table for calendars and CSV exports.
7. **"Why is `pending_intern_registrations` a separate table instead of a status column on `frbas_registrations`?"**
   - Keeps production biometric tables clean of unapproved records and acts as an atomic concurrency lock (`status = 'pending'`) against duplicate registration.
8. **Ready-to-run PostgreSQL Queries:**
   ```sql
   -- (a) Interns under a specific Officer + 1:N status
   SELECT s.roll_id, s.name, s.is_identifiable_1n, f.under_officer_id
   FROM attendance_students s
   JOIN frbas_registrations f ON f.id = s.frbas_registration_id
   WHERE f.type = 'intern' ORDER BY s.id DESC LIMIT 20;

   -- (b) Latest camera/gate events (including staff blocks & 60s debounces)
   SELECT id, direction, status, similarity_score, failure_reason, captured_at
   FROM attendance_events ORDER BY captured_at DESC LIMIT 20;

   -- (c) Rejected leaves showing Officer's rejection reason
   SELECT id, user_id, start_date, end_date, status, rejection_reason
   FROM leaves WHERE status = 'rejected' ORDER BY updated_at DESC LIMIT 10;
   ```

### C. Deep Architecture Questions
9. **"Why check `top1 - top2 >= 0.08` margin in 1:N?"**
   - Prevents false positives between lookalike faces or identical twins (`BiometricApiService.php` **L404–L420**); rejects as `ambiguous` instead of marking the wrong person.
10. **"Why handle `419` in `bootstrap/app.php` (L27–L53) instead of disabling CSRF on `/logout`?"**
    - Disabling CSRF on `/logout` enables Logout CSRF attacks. `bootstrap/app.php` only redirects `419` to `/login` when `!$request->user()` (session genuinely expired due to inactivity).
