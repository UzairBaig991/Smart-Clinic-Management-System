# Smart Clinic Management System (`wellnest.`)

A complete Smart Clinic Management System built in **Java** with a modern 12-screen web frontend (`wellnest.`), powered by an embedded `java.net.ServerSocket` HTTP server with zero external dependencies.

## Features
- **Role-Based Portals**: Administrator (`admin` / `admin123`, 3-attempt lockout + lockout reset), Doctor (Doctor ID login), and Receptionist desk.
- **System Statistics & Analytics**: Live KPIs, dynamic weekday appointment bar chart, daily status breakdown, revenue collection progress, unpaid balance alert banner, doctor workload cards, and clickable upcoming visits.
- **Doctor Management**: Full CRUD (Add, View, Edit, Delete with orphan-appointment cleanup), specialty filter, live search, schedule jump, and CSV export.
- **Patient Management**: Register patients with inline validation, edit/delete profiles, live search by ID/name/phone/email/address, CSV export, and unified **Patient Profile & Clinical Timeline** (billing balance, appointments, medical records, prescriptions, and invoices).
- **Appointment Scheduling**: Dynamic calendar (with Today jump & booked-day indicators), 30-minute time slot grid with doctor & patient double-booking prevention, quick reason chips, check-in/complete status tracking, reschedule modal, search & CSV export, cancellation with history log, and clear cancelled history.
- **Clinical Workspace**: Doctor schedule with date filter & quick billing shortcut, Medical Record CRUD with clinical templates, vitals capture, search, and text export; Prescription CRUD with dosage presets, live `Rx` preview, patient/clinic-wide search, print, and download.
- **Billing & Invoices**: Full CRUD (Generate, View, Edit fees with live total recalculation, Delete), fee presets, Paid/Unpaid toggle & filtering, search, print, receipt download, and CSV export.
- **Persistence, Backup & Restore**: Automatic disk persistence (`clinic_data.txt`) synchronized between Web UI and `--cli` mode, one-click backup download, backup file restore, clinic report export, and admin data reset.
- **Quick Search (`Ctrl+K`)**: Instant command palette searching screens, patients, doctors, appointments, and invoices.
- **Dual Mode**: Modern web UI by default (starts completely empty with no pre-loaded sample data), plus original console CLI mode via `--cli`.

## Architecture
The project preserves the 8 core Java classes in `SmartClinicManagement.java` without extra classes or external libraries:
- `SmartClinicManagement`
- `User` (abstract)
- `Doctor`
- `Patient`
- `Appointment`
- `MedicalRecord`
- `Prescription`
- `Bill`

## How to Run
```powershell
javac SmartClinicManagement.java
java SmartClinicManagement
```
Then open **http://localhost:8080** in your browser.

### Optional Flags
- Custom port: `java SmartClinicManagement --port 9090`
- Original console interface: `java SmartClinicManagement --cli`

## Keyboard Shortcuts
- `Ctrl+K` (or `Cmd+K`): Open Quick Search & Jump palette
- `Alt+1` – `Alt+7`: Switch between Overview, Patients, Appointments, Doctors, Medical Records, Prescriptions, and Billing
- `Esc`: Close any open modal or dialog

## REST API Endpoints
| Endpoint | Methods | Description |
|---|---|---|
| `/api/health` | `GET` | Server health status |
| `/api/stats` | `GET` | Live clinic statistics & revenue summary |
| `/api/state` | `GET` | Full clinic state snapshot |
| `/api/login/admin`, `/api/login/reset`, `/api/login/doctor` | `POST` | Role authentication & lockout reset |
| `/api/doctors`, `/api/doctors/{id}` | `GET`, `POST`, `PUT`, `DELETE` | Doctor CRUD with orphan-appointment cleanup |
| `/api/patients`, `/api/patients/{id}` | `GET`, `POST`, `PUT`, `DELETE` | Patient CRUD with email uniqueness validation |
| `/api/appointments`, `/api/appointments/{id}` | `GET`, `POST`, `PUT`, `DELETE` | Appointment scheduling, rescheduling & cancellation |
| `/api/appointments/status`, `/api/appointments/clear-cancelled` | `POST` | Visit status updates & cancelled history cleanup |
| `/api/records`, `/api/records/{id}` | `GET`, `POST`, `PUT`, `DELETE` | Medical records CRUD |
| `/api/prescriptions`, `/api/prescriptions/{id}` | `GET`, `POST`, `PUT`, `DELETE` | Prescriptions CRUD |
| `/api/bills`, `/api/bills/{id}`, `/api/bills/pay` | `GET`, `POST`, `PUT`, `DELETE` | Billing CRUD & payment status toggle |
| `/api/backup`, `/api/backup/restore`, `/api/data/reset` | `GET`, `POST` | Data backup, restore, and full admin reset |
