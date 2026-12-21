# FemiPhysi Clinic Management System — Architecture & Requirements Blueprint (Screenshot-Verified)

> [!IMPORTANT]
> **100% Verified Against Full Site References**: This blueprint has been updated after inspecting **all 36 full-site screenshots** and the Gujarati WhatsApp prescription template inside your [Google Doc](https://docs.google.com/document/d/1m3EfgiI2Vc6j6inChWQ5Rc3__8nVAJX8h6yfpDQ_ou0/edit?tab=t.0), combined with the HTML snapshots in `c:\Users\uttam\Desktop\hostify\New folder\` ([1.txt](file:///c:/Users/uttam/Desktop/hostify/New%20folder/1.txt), [2.txt](file:///c:/Users/uttam/Desktop/hostify/New%20folder/2.txt), [3.txt](file:///c:/Users/uttam/Desktop/hostify/New%20folder/3.txt), [5.txt](file:///c:/Users/uttam/Desktop/hostify/New%20folder/5.txt)).

---

## 1. Visual Design System & Brand Tokens (From Screenshots)

| Token / Element | Exact Observed Design |
| :--- | :--- |
| **Hero Header Banner** | Deep royal/indigo blue (`#2E3E91` → `#3B4EA3`) with subtle world-map/dot overlay texture, white uppercase page title on left, primary/secondary action buttons (`+ New`, `Groups ▾`, `← Back`) on right |
| **Top Utility Bar** | FemiPhysi logo + global `Search Patient...` input on left; quick search icon, calendar shortcut, notification bell, and `Welcome Dr Ayu ▾` profile dropdown on right |
| **Sidebar Navigation** | Floating compact white rounded icon rail (`64px` wide) with **hover flyout submenus** (e.g., `Medicine/Inventory` expanding to 6 sub-items) and mobile/tablet drawer collapse |
| **Page Canvas & Cards** | Cool light gray canvas (`#F4F5FA`), crisp white rounded cards (`border-radius: 10–12px`, subtle shadow), Dark Mode persisted in `localStorage` |
| **Semantic Button Palette** | Primary Cobalt `#3E60E8` (`Save`, `Update Checkup`, `New`), Success Emerald `#34C38F` (`Save and Start Checkup`, `Save & New`, `Print ▾`, `Groups ▾`), Warning Amber `#F1B44C` (`Send To Whatsapp ▾`), Danger Red `#F46A6A` (Delete / floating FAB), Slate Gray `#74788D` (`Cancel`, `Back`) |
| **Shared DataTable Pattern** | Top bar: `Show [10] entries` + `Search:` + **Column Toggle (`⇅`)** + **Created Range Filter (`▽`)**; **Per-column footer search inputs**; bottom pagination (`Previous | 1 | 2 | Next`) + query timing badge |
| **Language / Script Support** | Full UTF-8 **English + Gujarati (`ગુજરાતી`)** across Medicine Advices, Special Remarks, WhatsApp Message Templates, and Prescription dosage rendering |

---

## 2. High-Level System Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend SPA (React + Vite)"]
        UI["UI Layer (Material UI + Tailwind CSS)"]
        Charts["Analytics (ApexCharts)"]
        Cal["Calendar (FullCalendar)"]
        State["Server State (TanStack Query)"]
        Axios["API Client (Axios + JWT Interceptors)"]
        Print["Print Preview (Rx & Bill)"]
        PublicRx["Public Share View (/s/:code/:token)"]
    end

    subgraph Backend["Backend API (Django 5 + DRF)"]
        Auth["Auth & Security (JWT + Lock Screen)"]
        Views["DRF ViewSets & Analytics Views"]
        Services["Domain Services (Billing, Stock, Followup Validity)"]
        WA["WhatsApp & Template Engine (EN/GU + Dosage Converter)"]
        PDF["PDF / Print Layout Renderer"]
        Filters["Global & Per-Column Filters + Range Filters"]
    end

    subgraph Data["Storage & Persistence"]
        PG[("PostgreSQL 16 (UTF-8)")]
        Media["Media Storage (Before/After Photos & Docs)"]
        Cache["Optional Redis (Celery / Reminders)"]
    end

    subgraph External["External Integrations"]
        WAApi["WhatsApp Web (wa.me) / Optional Meta Cloud API"]
        Printer["A4/A5 & Compact Bill Printer"]
    end

    UI --> Charts
    UI --> Cal
    UI --> State
    UI --> Print
    PublicRx --> Axios
    State --> Axios
    Axios -- "REST JSON (HTTPS / JWT)" --> Auth
    Auth --> Views
    Views --> Filters
    Views --> Services
    Views --> WA
    Views --> PDF
    Services --> PG
    Filters --> PG
    Views --> Media
    WA --> WAApi
    PDF --> Print
    Print --> Printer
    Backend -. "Optional scheduled alerts" .-> Cache
```

---

## 3. Technology Stack, Languages & Key Libraries

| Layer | Language / Runtime | Primary Framework | Supporting Packages & Notes |
| :--- | :--- | :--- | :--- |
| **Frontend Core** | JavaScript (ES2023+), HTML5, CSS3 | **React 18/19** (Vite) | `react-router-dom`, `axios`, `@tanstack/react-query`, `dayjs` |
| **UI & Styling** | CSS3 + JS | **Material UI (MUI v6)** + **Tailwind CSS** | Configure Tailwind `preflight: false` + MUI `StyledEngineProvider injectFirst` so both coexist cleanly |
| **Tables & Forms** | JavaScript | **TanStack Table** + **React Hook Form + Zod** | Supports per-column footer filters, column toggle popover, date-range filter, tag/chip inputs (`Enter` to add), dynamic prescription rows |
| **Charts & Calendar** | JavaScript | **ApexCharts** + **FullCalendar** | `react-apexcharts` (matches reference sparklines, donut, smooth area, YTD bar, dual-month comparison), `@fullcalendar/react` (Month / Day / List) |
| **Backend Core** | **Python 3.12+** | **Django 5.x + DRF** | `djangorestframework-simplejwt`, `django-cors-headers`, `django-filter`, `drf-spectacular` (`/api/docs/`) |
| **Database** | **SQL (PL/pgSQL)** | **PostgreSQL 16 (UTF-8)** | `psycopg[binary]` v3, `JSONField` for checklists/vitals/settings/templates, GIN trigram index for instant patient search |
| **Files & PDF** | Python / HTML / CSS | **Pillow** + **WeasyPrint** (or print-styled React views) | Configurable print margins, bill width, font size, logo/address/header/signature visibility toggles |
| **WhatsApp API** | Python / HTTPS | **Dual-Mode Adapter** | Mode A (default): `wa.me` / `api.whatsapp.com/send` pre-filled URL with Gujarati formatting + public digital Rx link. Mode B (optional): Meta WhatsApp Business Cloud API |

---

## 4. Complete Module, Screen & Field Specification (All 36 Screenshots)

### 4.1 Dashboard (`/dashboard`)
- **Today's Reminder Card**: Empty state (`No today's reminder found`) + **`+ Add Reminder`** modal button (`View All` link to `/reminders?type=listDay`).
- **KPI Sparkline Cards**: `Today's New Checkup` (count + `% ↓/↑` badge + mini sparkline) and `Today's New Patients`.
- **Patients Centre Analysis**: Donut chart with `Total` count inside the ring and centre breakdown (`Unknown`, `Rajkot`, etc.).
- **Latest Checkups Table**: Quick eye preview action, Column Toggle popover, pagination.
- **Fees Collection Card**: Date range caption (`21 Nov - 21 Dec, 2026`), Total Collection (`₹`), This Month vs Last Month (`%` pill), Today vs Yesterday (`%` pill), and **`Last 12 Months Collection`** smooth area chart.
- **Fees Analysis Chart**: Range selector (`Last 7 Days`, `Last 15 Days`, `Last 30 Days`, `Last 90 Days`).
- **YTD Chart (Apr–Mar)**: Financial Year dropdown (`22-23`–`26-27`) + `Total: ₹ ...` summary + monthly bar chart.
- **Fees Comparison by Month**: Two month pickers (`Month 1`, `Month 2`) + `Compare` button + day-of-month (`1..31`) dual area chart + both monthly totals.
- **Patients & Checkups Count History**: Range selector (`Last 7/30/90 Days`, `Last 6 Months`, `This Month`, `This Financial Year`).

### 4.2 Patients (`/patients`)
- **Row Actions**: Start Checkup (stethoscope icon), View, Edit, Delete.
- **Table Columns**: `Patient No` (`AC00000015` auto-increment format), `Ref Patient No`, `Govt Patient No`, `Name`, `Gender`, `Centre`, `Treatment Types`, `DOB`, `Age`, `Weight`, `Allergy`, `BG`, `Sugar`, `Due Amount`, `Mobile`, `Diagnosis`, `History`, `Past History`, `Address`, `District`, `Created`, `Updated`.
- **New/Edit Patient Modal**:
  - `Name*`, `Mobile for Whatsapp` (`+91` prefix), `Gender*`, `Date of Birth`, **`Age` (`YY.MM` format — entering age auto-sets DOB to 1st of that month)**
  - `Weight` (`kg` suffix), `Blood Group`, `Sugar Level`, `Occupation`
  - `Address`, `Present Complaints / History`, `Ref. Name`, `Ref. Mobile` (`+91`)
  - Optional/extended fields in Edit: `Ref Patient No`, `Govt Patient No`, `Centre`, `Allergy`, `District`, `Past History`, `Diagnosis`, `Treatment Types`
  - Buttons: **`Save`**, **`Save and Start Checkup`** (green), **`Cancel`**

### 4.3 Checkup History & Examination (`/checkups`, `/checkups/new`, `/checkups/:id/edit`)
- **History Row Actions**: Note/Rx view, Print, WhatsApp (blue = Prescription, green = Bill/Follow-up), Eye/View, Edit, Delete.
- **Examination Form Sections**:
  1. **Complaint / Disease**: Searchable multi-select (`+ Add` quick-create) + linked **Complaint/Disease Check List** rendered dynamically from selected diseases.
  2. **Past Report**: Free-text area.
  3. **After-Before Photo Upload**: `Treatment Type` dropdown, `Before Photo` file input (`+ Add more before photos`), `After Photo` file input (`+ Add more after photos`).
  4. **Personal History & Vitals**: `Weight (Kg)`, `Height` (`<Ft>.<In>`), auto-calculated **`BMI`**, `Pulse`, `BP` (`Systolic` / `Diastolic`), `Temp°`, **`Mala`**, **`Mootra`**, **`Bala`**, **`Aartav`**, **`Agni`**, `Investigation`, `Nidan Seven`.
  5. **Add Document**: Document Title + File Picker + green `Add New Document` button + per-row delete.
  6. **Medicine Details**:
     - `Investigation(Ix)` (with print icon + `+ Add`)
     - `Add/Search Medicine` (`+ Add New`), `Medicine Group` selector (auto-loads items, days & linked **Special Remark**!), `Medicine Days` (`+`/`-` stepper)
     - Dynamic Line-Item Table: **`Pres` checkbox** (controls whether printed/shared on Rx), `Medicine Name`, `Advice*` (Gujarati + expand/edit button), **`Dosage`** (`1-0-1`, `1-1-1`, info tooltip), **`Qty*`** (`+`/`-` stepper), delete.
  7. **Notes**: `Notes` (with calendar icon), `Remarks - (For Dr.)`, `Next Followup Date`, `Special Remark` (with print icon + `+ Add`).
  8. **Fees**: `Consultant Fees*` (auto-populated using `New Checkup Charges` vs `Old Checkup Charges` based on `Follow-up Validity` days!), `Medicine Fees`, `Discount` (hidden when `Hide discount box = Yes`), auto-calculated `Sub Total*`, `Paid Amount`.
  9. **Bottom Action Bar**:
     - Green **`Print ▾`**: `Print Presc.` | `Print Bill`
     - Amber **`Send To Whatsapp ▾`**: `Share Presc. to Whatsapp` | `Share Bill to Whatsapp`
     - Blue **`Save & Open Whatsapp`**
     - Cobalt **`Update Checkup`** / **`Save Checkup`**
     - Gray **`Cancel`**
     - Floating Red **FAB** shortcut (bottom-right)
  10. **Embedded Patient Checkup History Table** below the form (shows all prior visits for this patient with medicine summary and quick actions).

### 4.4 Public Digital Prescription Share Page (`/s/:clinic_code/:token`)
- Discovered from your Google Doc's WhatsApp message sample:
  ```text
  *My clinic*
  _Medical Prescription_
  *De famiphysi*
  -----------------------------
  *Patient Name:* Manjuben A S
  *Reg. No:* AC00000015
  *Mobile:* 6355683819
  *Address:* upleta
  *Date:* 20/12/2026
  -----------------------------
  *Medicines List*
  _1)_ Tablet. Saptamrut Loha
  ૧ સવારે - ૧ સાંજે
  જમ્યા પછી લેવી  (1)
  _2)_ Capsule. Amalaki Rasayan
  ૧ સવારે - ૧ બપોરે - ૧ સાંજે
  જમ્યા પછી તરત જ  (1)
  -----------------------------
  Next Followup Date:  *23/12/2026*
  📄 View Digital Prescription 👇
  https://your-domain/s/<code>/<token>
  _Generated by_ *femiphysi.com* 💊
  ```
- Requires an unauthenticated **read-only** tokenized endpoint (`GET /api/v1/public/rx/{code}/{token}/`) returning only non-sensitive prescription details (no doctor notes or billing dues).
- **Dosage-to-Gujarati Converter**: Automatically converts `1-0-1` → `૧ સવારે - ૧ સાંજે` and `1-1-1` → `૧ સવારે - ૧ બપોરે - ૧ સાંજે` when formatting Gujarati WhatsApp prescriptions.

### 4.5 Medicine & Inventory Sub-Modules (6 Sidebar Items)
1. **Medicine List (`/medicines`)**:
   - Table cols: `Medical Name`, `Company`, `Contains`, `Applicable Diseases`, `Qty` (negative stock **allowed**, e.g. `-11`, `-7`), `Sell Price`, `Is Trust`, `Price/Profit`, `Type` (colored pill badge), `Created`, `Updated`.
   - Row actions: Quick Add Stock, Edit, Delete.
   - **New Medicine Modal**: `Medicine Name*`, `Medicine Company*`, `Contains`, `Medicine Type*`, `Qty` (Initial Stock), `Applicable/Related Disease` (multi-select), `Sell Price`, `Cost Price`, `Is Trust`. Buttons: `Save`, **`Save & New`**, `Cancel`.
   - **Confirmed Medicine Types (15)**: `Vati`, `Kwath`, `Tablet`, `Capsule`, `Paniya`, `Oil`, `Ghrita`, `Churna`, `Granules`, `External`, `Avleha`, `Malhar`, `Arisht`, `Aasav`, `Lepa`.
2. **Medicine Inventory (`/inventory`)**:
   - Table cols: `Medical Name`, `Company`, `Contains`, `Qty`, `Price`, `MR`, `Invoice Date`, `Invoice Ref` (shows `Initial Stock` for opening entries), `Created`, `Updated`.
   - **New Inventory Modal**: Live `Search Medicine By Name, Company or Contains` (auto-fills read-only Contains, Medicine Name, Medicine Company), `Qty*`, `Price`, `Invoice Date`, `Invoice Ref#`, `M/R Detail`.
3. **Medicine Advices (`/medicine-advices`)**:
   - Keyed by **Medicine Type**! Modal: `Type*` dropdown + `Advice*` text (Gujarati/English).
4. **Ix Report List (`/reports`)**:
   - Hero header includes green **`Groups ▾`** button + blue **`+ New`**.
   - Table cols: `Report Name`, `Group Name`, `Sort Order`, `Created`, `Updated`.
   - Modal: `Report*`, **`Select or Create Group`** (creatable combobox), `Sort Order`.
5. **Medicine Used Report (`/medicine-used-report`)**:
   - Table cols: `#`, `Medicine Name`, `Qty Used`, `Last Used Date` (with date-range filter).
6. **Medicine Groups (`/medicine-groups`)**:
   - Table cols: `Group Name`, `Medicine Days`, `Medicines` (multiline list), `Sort`, `Created`, `Updated`.
   - Modal: `Group Name*`, `Sorting` (`Sort Num`), `Special Remark` dropdown (auto-selects when chosen during a checkup! + `+ Add`), `Add/Search Medicine`, `Medicine Days` (+/- stepper), dynamic table with `Pres` checkbox, `Advice*`, `Dosage`, `Qty*`.

### 4.6 Clinical Masters & Research
- **Special Remarks (`/remarks`)**: `Title*`, `Description*` (rich multiline Gujarati/English Pathya-Apathya instructions).
- **Diseases (`/diseases`)**: `Disease*` + `Check List` **tag/chip input** ("Press Enter Key to add new checklist item").
- **Treatments Research (`/treatments`)**: `Disease/Research Name`, `Treatment/Notes`, `Created`, `Updated`.

### 4.7 Calendar: Reminders, Advance Follow-ups & Appointments
- **All Reminders (`/reminders`)**: FullCalendar (`Month`, `Day`, `List`) + left color-coded filter checkboxes with live counts: `Birthday` (green), `Festival` (purple — optional seeded festival calendar), `Followup` (teal), `Others` (blue). Add modal: `Title*`, `Notes/Message`, `Date*`, `Time`.
- **Advance Follow-Up Reminders (`/advance-reminders`)**: **"Follow Up Reminders Before 3 Days"** table listing upcoming checkups due in 3 days. Cols: `Patient No`, `Name`, `Mobile`, `Next Checkup Date`, `Message`, `Status`.
- **Appointments (`/appointments`)**: FullCalendar (`Month`, `Day`, `List`) + Search box + color-coded status filter checkboxes: `Pending` (orange), `Present` (teal), `Completed` (green), `Absent` (red), `Reject` (blue).
  - **Add New Appointment Modal**: `Search Existing Patient` (auto-fills Name, Mobile, Address), `Name*`, `Mobile Number` (`+91`), `Address`, `Date*` (`Today` quick link), `Time` (`Update` quick link), `Patient WhatsApp Template`, `Status`, `Remarks/Notes`. Buttons: `Save`, **`Save & Send to Whatsapp`**, `Cancel`.

### 4.8 System Settings (`/settings`) — Two Tabs
- **Tab 1: General**
  - **Charges Settings**: `New Checkup Charges` (₹300), `Old Checkup Charges` (₹0), `Follow-up Validity` (days)
  - **Clinic Settings**: `Doctor Name`, `Clinic Name`, `Clinic Open Time*` (`08:00`), `Clinic Close Time*` (`20:00`), **`Clinic Break Time Start*` (`13:00`)**, **`Clinic Break Time End*` (`16:00`)** (used in calendar!)
  - **Bill & Prescription Settings**: `Prescription Notes`, `Prescription Print Top Margin`, `Bill Print Top Margin`, `Prescription header visible?`, `Bill header visible?`, `Compact Bill?` (affects rows > 2 in bill only), `Display Logo?`, `Hide Address?`, `Hide Sign?`, `Bill Width`, `Font Size`, `Prescription Header Text`, `Bill/Slip Header Text`
  - **Fees Settings**: `Hide discount box` (Yes/No)
  - **Treatment Type Tags**: Creatable chip list (e.g., `Hair`, `Skin` — `Enter` to add)
- **Tab 2: Message Templates** (full Gujarati/English Unicode support)
  - `Birthday template` — placeholder `[name]`
  - `Followup template` — placeholder `[name]`
  - `Advance Followup template` — placeholders `[name]`, `[date]`
  - `Appointment template` — placeholders `[name]`, `[time]`

---

## 5. Relational Database Schema (PostgreSQL 16)

```mermaid
erDiagram
    USERS ||--o{ CHECKUPS : conducts
    CENTRES ||--o{ PATIENTS : registers
    PATIENTS ||--o{ CHECKUPS : has
    PATIENTS ||--o{ APPOINTMENTS_REMINDERS : scheduled_for

    CHECKUPS ||--o{ PRESCRIPTION_ITEMS : contains
    CHECKUPS ||--o{ CHECKUP_ATTACHMENTS : stores
    CHECKUPS ||--o{ CHECKUP_INVESTIGATIONS : records
    CHECKUPS ||--o{ INVENTORY_TRANSACTIONS : deducts
    CHECKUPS ||--o{ CHECKUP_DISEASES : diagnoses

    MEDICINES ||--o{ INVENTORY_TRANSACTIONS : tracks
    MEDICINES ||--o{ PRESCRIPTION_ITEMS : prescribed_in
    MEDICINES ||--o{ MEDICINE_GROUP_ITEMS : bundled_in

    MEDICINE_ADVICES ||--o{ PRESCRIPTION_ITEMS : guides
    MEDICINE_GROUPS ||--o{ MEDICINE_GROUP_ITEMS : defines
    SPECIAL_REMARKS ||--o{ MEDICINE_GROUPS : auto_selects
    SPECIAL_REMARKS ||--o{ CHECKUPS : referenced_by

    IX_REPORTS ||--o{ CHECKUP_INVESTIGATIONS : templated_by
    DISEASES ||--o{ CHECKUP_DISEASES : tagged_in

    PATIENTS {
        int id PK
        string case_no UK "AC00000015"
        string ref_case_number
        string govt_case_number
        int centre_id FK
        string name
        string mobile
        string gender
        date dob
        decimal age_display "YY.MM"
        decimal weight
        string blood_group
        string sugar_level
        string allergy
        decimal due_amount
        string occupation
        text address
        string district
        text diagnosis
        text present_complaints
        text history
        text past_history
        string ref_name
        string ref_mobile
        json treatment_types
    }
    CHECKUPS {
        int id PK
        int patient_id FK
        int doctor_id FK
        int special_remark_id FK
        string share_token UK "Public Rx URL"
        datetime checkup_date
        text complaint
        text past_report
        json treatment_types
        json vitals "wt/ht/bmi/pulse/bp/temp/mala/mootra/bala/aartav/agni"
        text investigation_details
        text nidan_seven
        text notes
        text doctor_remarks
        date next_followup_date
        decimal consultant_fees
        decimal medicine_fees
        decimal discount
        decimal total_amount
        decimal paid_amount
        decimal due_amount
    }
    CHECKUP_ATTACHMENTS {
        int id PK
        int checkup_id FK
        string category "before_photo | after_photo | document"
        string treatment_type
        string title
        string file_path
    }
    MEDICINES {
        int id PK
        string name
        string company
        text alias_contains
        string medicine_type "15 types"
        int initial_stock
        int current_stock "Allows negative"
        decimal cost_price
        decimal sell_price
        boolean is_trust
        json applicable_diseases
    }
    INVENTORY_TRANSACTIONS {
        int id PK
        int medicine_id FK
        int checkup_id FK
        string tx_type "Stock_In | Prescribed_Out"
        int qty
        decimal unit_price
        date invoice_date
        string invoice_ref
        string mr_detail
    }
    PRESCRIPTION_ITEMS {
        int id PK
        int checkup_id FK
        int medicine_id FK
        boolean include_in_rx "Pres checkbox"
        text advice_text
        string dosage "e.g. 1-0-1"
        int qty
        int days
    }
    MEDICINE_ADVICES {
        int id PK
        string medicine_type
        text advice_text
    }
    MEDICINE_GROUPS {
        int id PK
        string group_name
        int sort_order
        int medicine_days
        int special_remark_id FK
    }
    MEDICINE_GROUP_ITEMS {
        int id PK
        int group_id FK
        int medicine_id FK
        boolean include_in_rx
        text advice_text
        string dosage
        int qty
    }
    IX_REPORTS {
        int id PK
        string name
        string group_name
        int sort_order
    }
    CHECKUP_INVESTIGATIONS {
        int id PK
        int checkup_id FK
        int ix_report_id FK
        string result_value
    }
    SPECIAL_REMARKS {
        int id PK
        string title
        text description
    }
    DISEASES {
        int id PK
        string name
        json checklist_json
    }
    CHECKUP_DISEASES {
        int id PK
        int checkup_id FK
        int disease_id FK
        json checked_items
    }
    TREATMENTS_RESEARCH {
        int id PK
        string title
        text notes
    }
    APPOINTMENTS_REMINDERS {
        int id PK
        int patient_id FK
        string patient_name
        string mobile
        string address
        string title
        text notes
        date scheduled_date
        time scheduled_time
        string item_type "Appointment|Reminder|Followup|Birthday|Festival|Others"
        string status "Pending|Present|Completed|Absent|Reject"
        text whatsapp_message
    }
    CLINIC_SETTINGS {
        int id PK
        string clinic_code UK
        string clinic_name
        string doctor_name
        decimal new_checkup_charge
        decimal old_checkup_charge
        int followup_validity_days
        time open_time
        time close_time
        time break_start_time
        time break_end_time
        json bill_print_config
        boolean hide_discount_box
        json treatment_types
        json message_templates
    }
```

### Confirmed Business Rules
- **Negative Stock Permitted**: Prescribing decrements `current_stock` even below `0` (verified in reference screenshots showing `-11`, `-9`, `-7`, `-5`, `-1`), while still returning a non-blocking `low_stock_warning` flag in the API response.
- **Follow-Up Charge Rule**: On new checkup creation, if `days_since_last_checkup <= clinic_settings.followup_validity_days` (when `> 0`), pre-fill `old_checkup_charge`; otherwise pre-fill `new_checkup_charge`.
- **Age `YY.MM` Rule**: If DOB is blank and `Age` is entered as `YY.MM`, backend computes DOB as the 1st day of that calculated birth month.
- **Atomic Billing & Due Recalculation**: `total_amount = max(consultant_fees + medicine_fees - discount, 0)`; patient's `due_amount` is always recomputed atomically as `SUM(total_amount - paid_amount)`.
- **Auto Follow-Up & Advance Reminder**: Saving a checkup with `next_followup_date` automatically creates/updates its linked `Followup` reminder (and feeds the **3-day Advance Follow-up** query automatically!).

---

## 6. REST API Contract (`/api/v1/`)

| Area | Endpoints |
| :--- | :--- |
| **Auth** | `POST /auth/token/`, `POST /auth/token/refresh/`, `GET/PATCH /auth/profile/`, `POST /auth/verify-lock/` |
| **Dashboard** | `GET /dashboard/summary/`, `GET /dashboard/fees-summary/`, `GET /dashboard/fees-analysis/?range=15d`, `GET /dashboard/ytd-chart/?fy=26-27`, `GET /dashboard/month-comparison/?m1=2025-12&m2=2026-12`, `GET /dashboard/centre-analysis/`, `GET /dashboard/activity-history/?range=30d` |
| **Patients** | `CRUD /patients/`, `GET /patients/search/?q=`, `GET /patients/{id}/history/` |
| **Checkups** | `CRUD /checkups/`, `POST /checkups/{id}/attachments/`, `DELETE /checkups/{id}/attachments/{att_id}/`, `GET /checkups/{id}/pdf/?doc=bill\|rx`, `GET /checkups/{id}/whatsapp-url/?doc=rx\|bill` |
| **Public Rx** | `GET /public/rx/{clinic_code}/{share_token}/` *(read-only, no auth required)* |
| **Inventory** | `CRUD /medicines/`, `GET/POST/PATCH/DELETE /inventory-transactions/`, `CRUD /medicine-advices/`, `CRUD /medicine-groups/`, `GET /reports/medicine-used/?from=&to=` |
| **Masters** | `CRUD /ix-reports/`, `GET /ix-reports/groups/`, `CRUD /special-remarks/`, `CRUD /diseases/`, `CRUD /treatments/`, `CRUD /centres/` |
| **Calendar** | `CRUD /reminders/`, `GET /reminders/advance-followups/?days_ahead=3`, `PATCH /reminders/{id}/status/`, `POST /reminders/{id}/whatsapp-url/` |
| **Settings** | `GET/PATCH /settings/` |

---

## 7. Checkup Save, Stock, Digital Rx & WhatsApp Flow

```mermaid
sequenceDiagram
    actor Doctor
    participant UI as CheckupForm (React)
    participant API as DRF CheckupViewSet
    participant Svc as CheckupService
    participant DB as PostgreSQL
    participant WA as WhatsApp Service

    Doctor->>UI: Select Patient (auto-applies New/Old Checkup Fee)
    Doctor->>UI: Pick Medicine Group (auto-loads items, days & Special Remark)
    Doctor->>UI: Upload Before/After Photos & Documents
    Doctor->>UI: Click "Save & Open Whatsapp"
    UI->>API: POST /api/v1/checkups/ (with files)
    API->>Svc: save_checkup_atomic(payload)
    Svc->>DB: BEGIN TRANSACTION
    Svc->>DB: Save Checkup + share_token + Diseases + Investigations
    loop Each PrescriptionItem
        Svc->>DB: Decrement Medicine.current_stock (allows negative)
        Svc->>DB: Create/Sync InventoryTransaction (Prescribed_Out)
    end
    Svc->>DB: Upsert Followup Reminder (if next_followup_date set)
    Svc->>DB: Recompute Patient.due_amount
    Svc->>DB: COMMIT
    API-->>UI: 201 Created + share_url + whatsapp_url
    UI->>WA: Open wa.me link (EN/GU Rx with 1-0-1 -> Gujarati dosage + /s/code/token)
```

---

## 8. Frontend Component Tree & Folder Layout

```mermaid
flowchart TD
    App["App (QueryClient + MUI Theme + Tailwind + Auth)"]
    App --> Public["PublicRxPage (/s/:code/:token)"]
    App --> Layout["AppLayout (Blue Hero Header + Icon Flyout Sidebar + TopBar + DarkMode)"]
    Layout --> Dash["DashboardPage (Sparklines, Donut, Fees Collection, 15d, YTD, Compare, Latest)"]
    Layout --> SharedDT["Shared DataTable (Column Toggle, Footer Search, Range Filter, Pagination)"]
    Layout --> Patients["PatientsPage + PatientModal (YY.MM Age, Save & Start Checkup)"]
    Layout --> Checkups["CheckupsPage + CheckupFormPage (Photos, Docs, Vitals/BMI, Rx Group Loader, Fees)"]
    Layout --> Pharmacy["Medicines / Inventory / Advices / IxReports / UsedReport / Groups"]
    Layout --> Masters["SpecialRemarks / Diseases (Chip Checklist) / TreatmentsResearch"]
    Layout --> Calendar["RemindersCalendar (FullCalendar) / AdvanceFollowups / AppointmentsCalendar"]
    Layout --> Settings["SettingsPage (General Tab + Message Templates Tab)"]
    Layout --> Print["PrintPreviewModal (Rx & Bill honoring margins/logo/compact/font settings)"]
```

```text
c:\Users\uttam\Desktop\hostify\
├── backend/
│   ├── config/                  # settings (base/dev/prod), urls.py, wsgi.py
│   ├── apps/
│   │   ├── accounts/            # User, JWT, Lock screen, Profile
│   │   ├── clinics/             # Centre, ClinicSettings (General + Templates)
│   │   ├── patients/            # Patient CRUD, AC000000xx generator, YY.MM age, search
│   │   ├── clinical_masters/    # Disease, SpecialRemark, IxReport, TreatmentResearch
│   │   ├── inventory/           # Medicine (15 types), MedicineAdvice, MedicineGroup, InventoryTx
│   │   ├── checkups/            # Checkup, PrescriptionItem, Attachments, PublicRx, PDF
│   │   ├── calendar_app/        # Reminders, AdvanceFollowups (3d), Appointments
│   │   ├── analytics/           # Fees summary, 15d, YTD FY, Month compare, Centre donut
│   │   └── whatsapp/            # Gujarati dosage converter, template renderer, wa.me & Cloud API
│   ├── media/
│   ├── manage.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/                 # Axios client + module API hooks
│   │   ├── components/
│   │   │   ├── layout/          # HeroHeader, FlyoutSidebar, TopBar, AppLayout, LockModal
│   │   │   ├── common/          # DataTable, ColumnToggle, DateRangeFilter, ChipInput, FileDropzone
│   │   │   ├── charts/          # ApexCharts wrappers
│   │   │   └── print/           # BillPrintView, PrescriptionPrintView
│   │   ├── features/            # dashboard, patients, checkups, inventory, masters, calendar, settings, publicRx
│   │   ├── theme/               # MUI light/dark theme + Tailwind config
│   │   ├── utils/               # gujaratiDosage.js, whatsapp.js, bmi.js, age.js, currency.js
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
├── docker-compose.yml           # PostgreSQL 16 (UTF-8)
└── .env.example
```

---

## 9. Implementation Roadmap

```mermaid
flowchart LR
    P1["Phase 1: Docker PG + Django Auth + React Layout & Hero Theme"]
    P2["Phase 2: Settings (General + Templates) + Clinical Masters + Patients"]
    P3["Phase 3: Medicines + Inventory Ledger + Advices + Groups + Ix Reports"]
    P4["Phase 4: Checkup Exam Form + Photos/Docs + Atomic Stock/Due + Public Rx + Print"]
    P5["Phase 5: Reminders + 3-Day Advance + Appointments Calendar + WhatsApp"]
    P6["Phase 6: Dashboard Analytics Charts + Medicine Used Report + QA"]

    P1 --> P2 --> P3 --> P4 --> P5 --> P6
```

---

## 10. Quick Confirmation Before Phase 1 Scaffolding

Everything from the 36 screenshots (design tokens, fields, negative stock, Gujarati templates, public Rx URL, break hours, print config, medicine types) is now locked in! Just confirm these 3 choices and we'll start building:
1. **WhatsApp mode**: Start with **`wa.me` pre-filled links** (exact match to the reference site) — add Meta Cloud API hooks as optional config?
2. **Database setup**: Run **PostgreSQL via Docker Compose** locally, or do you already have a local PostgreSQL instance installed on Windows?
3. **Seed data**: Include sample Gujarati/Ayurvedic seed data (the 15 medicine types, sample advices, Special Remarks, diseases, clinic settings, and demo patient/checkup) so every screen looks rich immediately?
