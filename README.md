# BioMedGest

**Clinical engineering platform for hospitals: medical equipment inventory, maintenance, incident reporting and technovigilance in one secure web app.**

> 🇪🇸 Versión en español: [README.es.md](README.es.md)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8)

---

## The problem

Hospital clinical engineering teams track hundreds of devices (ventilators, monitors, infusion pumps, imaging) across spreadsheets, paper work orders and phone calls. Failures get reported late, preventive maintenance slips, and there is no reliable audit trail when a device is involved in an adverse event.

## What BioMedGest does

| Area | Capabilities |
|---|---|
| **Inventory** | Equipment catalog with manufacturers, models, locations and risk assessments. QR labels for every device and camera-based QR lookup from the phone. |
| **Incident reporting** | Clinical staff report a failure in seconds. A database transaction **automatically opens a corrective work order** and marks the device out of service. |
| **Work orders** | Biomedical engineers claim orders with transactional locking (two people can never take the same order). Service records, evidence photos and signed PDF documents. |
| **Preventive maintenance** | Per-device maintenance programs, imported schedules, role-based calendars and automatic reminders. |
| **Technovigilance** | Review of reports that may involve adverse events, with generated regulatory documents. |
| **Hospital alerts** | Real-time hospital code alerts with sound and acknowledgement tracking. |
| **Operations** | Equipment use requests and loan vouchers, training sessions, quotes and purchase requisitions. |
| **Governance** | Three roles, row-level security on every table, full audit log, user provisioning and presence. |

---

## Architecture

```mermaid
flowchart LR
    subgraph CLIENT["Browser / installable PWA"]
        UI["React 19 + TypeScript<br/>Tailwind CSS 4"]
        SW["Service worker<br/>offline shell"]
        QR["QR scanner<br/>jsQR + camera"]
        PDF["PDF generation<br/>jsPDF"]
    end
    subgraph SUPA["Supabase"]
        AUTH["Auth<br/>institutional IDs"]
        API["PostgREST API<br/>+ RPC functions"]
        DB[("PostgreSQL<br/>46 tables · RLS")]
        EDGE["Edge Functions<br/>admin-users · storage-admin"]
        ST["Storage<br/>avatars · private documents"]
    end
    UI --> AUTH
    UI --> API --> DB
    UI --> EDGE
    EDGE --> AUTH
    EDGE --> ST
    UI --> ST
    QR --> UI
    UI --> PDF
    SW -.-> UI
```

**Security model:** the browser only holds the public `anon` key. Every read and write passes through **PostgreSQL row-level security** (46 tables with RLS, 92 policies), and sensitive operations run as audited database functions or Edge Functions that hold the service key server-side.

### Roles and access

```mermaid
flowchart TB
    subgraph ROLES["Roles (prefix of the 8-digit institutional ID)"]
        J["00 · Head of Clinical Engineering<br/>(jefe)"]
        T["01 · Biomedical Engineer<br/>(tecnico)"]
        U["02 · Nursing / Physician<br/>(usuario)"]
    end
    U --> R1["Report failures · request equipment<br/>my reports · alerts"]
    T --> R2["Claim and complete work orders<br/>preventive maintenance · my day"]
    J --> R3["Assign orders · inventory admin<br/>users and permissions · technovigilance<br/>quotes and purchasing · summary dashboards"]
```

### Core workflow: from failure report to closed work order

```mermaid
sequenceDiagram
    autonumber
    actor N as Nurse
    participant APP as BioMedGest
    participant DB as PostgreSQL (Supabase)
    actor E as Biomedical engineer
    actor H as Head of engineering
    N->>APP: Scan device QR, report failure
    APP->>DB: insert report
    Note over DB: Single transaction:<br/>report + corrective order (MC)<br/>+ device set out of service
    DB-->>APP: report and order created
    APP-->>N: PDF receipt (preview, download, print)
    DB-->>E: Order appears in help desk queue
    E->>APP: Take order
    APP->>DB: claim with row lock (no double assignment)
    E->>APP: Service record, evidence, signature
    APP->>DB: close order, device back in service
    DB-->>H: Order, PDF and audit trail available
    opt Possible adverse event
        H->>APP: Technovigilance review
    end
```

### Work order lifecycle

```mermaid
stateDiagram-v2
    [*] --> Scheduled: failure report or preventive plan
    Scheduled --> Scheduled: engineer takes it / head assigns it
    Scheduled --> InProgress: service started
    InProgress --> Completed: record and evidence saved
    Scheduled --> Cancelled
    Completed --> [*]: device back in service
```

---

## Data model (Supabase / PostgreSQL)

Core entities and relationships (simplified from 46 tables):

```mermaid
erDiagram
    PROFILES ||--o{ REPORTS : files
    PROFILES ||--o{ MAINTENANCES : "assigned to"
    PROFILES ||--o{ AUDIT_LOG : acts
    PROFILES ||--o{ NOTIFICATIONS : receives

    MANUFACTURERS ||--o{ EQUIPMENT_MODELS : makes
    EQUIPMENT_TYPES ||--o{ EQUIPMENT_MODELS : classifies
    EQUIPMENT_MODELS ||--o{ EQUIPMENT_ASSETS : "instance of"
    HOSPITAL_AREAS ||--o{ EQUIPMENT_LOCATIONS : contains
    EQUIPMENT_LOCATIONS ||--o{ EQUIPMENT_ASSETS : houses

    EQUIPMENT_ASSETS ||--o{ REPORTS : "reported on"
    EQUIPMENT_ASSETS ||--o{ MAINTENANCES : serviced
    EQUIPMENT_ASSETS ||--o{ RISK_ASSESSMENTS : "rated by"
    EQUIPMENT_ASSETS ||--o{ EQUIPMENT_MAINTENANCE_PROGRAMS : follows
    MAINTENANCE_PROGRAMS ||--o{ EQUIPMENT_MAINTENANCE_PROGRAMS : defines
    EQUIPMENT_ASSETS ||--o{ EQUIPMENT_DOCUMENT_LINKS : has
    EQUIPMENT_DOCUMENTS ||--o{ EQUIPMENT_DOCUMENT_LINKS : "linked by"

    REPORTS ||--o| MAINTENANCES : "opens corrective order"
    MAINTENANCES ||--o{ MAINTENANCE_RECORDS : logs
    MAINTENANCES ||--o{ MAINTENANCE_EVIDENCE : "proven by"
    MAINTENANCES ||--o{ SERVICE_ORDER_DOCUMENTS : issues
    REPORTS ||--o{ TECHNOVIGILANCE_REVIEWS : "reviewed in"

    TRAININGS ||--o{ TRAINING_PARTICIPANTS : enrolls
    QUOTES ||--o{ QUOTE_ITEMS : contains
    QUOTES ||--o{ PURCHASE_REQUISITIONS : "becomes"
    HOSPITAL_CODES ||--o{ HOSPITAL_ALERTS : triggers
```

| Domain | Tables |
|---|---|
| Identity and governance | `profiles`, `user_departments`, `user_access_requests`, `user_presence`, `profile_change_history`, `audit_log`, `institution_settings` |
| Inventory | `equipment_assets`, `equipment_models`, `equipment_types`, `manufacturers`, `hospital_areas`, `equipment_locations`, `risk_assessments`, `equipment_documents`, `equipment_document_links` |
| Inventory import and quality | `inventory_import_batches`, `inventory_import_issues`, `inventory_issue_reviews`, `inventory_enrichment_batches`, `inventory_enrichment_versions`, `equipment_inventory_extensions` |
| Maintenance | `maintenances`, `maintenance_catalog`, `maintenance_programs`, `equipment_maintenance_programs`, `maintenance_records`, `maintenance_activities`, `maintenance_evidence`, `service_order_documents` |
| Reporting and safety | `reports`, `equipment_incident_options`, `technovigilance_reviews`, `technovigilance_holidays`, `hospital_alerts`, `hospital_codes`, `notifications` |
| Operations | `calendar_bookings`, `organized_events`, `trainings`, `training_participants`, `quotes`, `quote_items`, `quote_status_history`, `purchase_requisitions`, `file_attachments` |

**Database engineering highlights**

- **45 versioned SQL migrations**, each paired with read-only preflight and postflight validation scripts.
- **55 triggers** and audited RPC functions for business rules (automatic corrective orders, preventive scheduling, order claiming).
- **Transactional integrity:** a report never exists without its corrective order, and order claiming is safe under concurrency (verified with two parallel connections).
- **Reproducible data pipeline:** Python scripts extract the hospital's Excel inventory, flag issues for human review and generate import SQL. Nothing is imported without approval.

---

## Quality

- **55 automated test files** (Vitest + Testing Library) covering components, PDF generation, QR parsing, role flows and Supabase data access.
- SQL validation suites for security hardening, workflows and final integration.
- End-to-end demo verification script against a seeded synthetic dataset.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19 · TypeScript 5 · Tailwind CSS 4 · Vite 8 · lucide-react |
| Backend | Supabase: PostgreSQL, Auth, Storage, Edge Functions (Deno) |
| Documents | jsPDF (reports, service orders, loan vouchers, technovigilance) |
| Devices | jsQR + qrcode for QR labels and camera lookup · PWA with service worker |
| Data tooling | Python (inventory extraction and validation) · SQL migrations |
| Testing | Vitest · Testing Library · jsdom |

---

## Getting started

Requires Node.js 22+ and pnpm 10.

```bash
corepack enable
pnpm install
cp .env.example .env.local   # set VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
pnpm dev
```

```bash
pnpm test        # run the test suite
pnpm build       # production build
pnpm dev:demo    # run against the synthetic demo dataset
```

**Database setup:** create a Supabase project and run the scripts in [`supabase/`](supabase) in the order defined by [`schema.sql`](supabase/schema.sql). Create accounts in Supabase Auth as `<8-digit-ID>@biomedgest.local`; the ID prefix sets the role (`00` head, `01` engineer, `02` clinical staff). Only the public `anon` key ever goes in the frontend. Full setup details (Spanish): [README.es.md](README.es.md) and [`docs/`](docs).

## Repository structure

```
├── src/
│   ├── components/   UI modules (inventory, work orders, calendar, alerts, ...)
│   └── lib/          Domain logic, Supabase client, PDF generators, QR, i18n
├── supabase/         45 SQL migrations, Edge Functions, config
├── scripts/          Inventory pipeline (Python) and SQL validation suites
├── data/inventory/   Generated import files and maintenance schedules
├── docs/             Feature and deployment documentation
└── public/           PWA manifest, service worker, equipment reference images
```

## Team

Built by **Angel García** ([@angel-gsr](https://github.com/angel-gsr)) and **Víctor Hugo De la Calleja Mojica** ([@CrazzyCoderHacker](https://github.com/CrazzyCoderHacker)). Original repository: [angel-gsr/biomedsys](https://github.com/angel-gsr/biomedsys).
