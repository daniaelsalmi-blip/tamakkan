# 360 Space: daniaelsalmi-blip

## 0. What my PRD adds

Every feature in my Day 3 PRD that the brief does not ask for, and where it lives in this design.

| Feature from my PRD | Where it lives (table, column, server rule, page) |
|---|---|
| Four plans from the client's contract: Pro 500, Advanced 750, Ultimate 900 LYD/month, Daily 50 LYD | `plans` table (price, quotas, locker flag), written by the manager on `/admin/plans`; never hard-coded. `subscriptions.planId` + price and quota snapshots, so a later price change never rewrites a paid month. The same four plans are the services annex the subscriber signs |
| Meeting-room hours per plan (Pro 0, Advanced 5 h, Ultimate 20 h), no rollover | `usage_ledger` rows (`grant`, `consume`, `refund`, `expire`). Server rule: hours are consumed when the room booking is confirmed, refunded if cancelled 2 h or more before the start, granted on `subscriptions.startsOn` (renewal date, not the 1st). The system counts them, never a person |
| Printing quota (15 / 45 / 80 pages) | Same `usage_ledger`, `resource = print_pages`; reception records pages on `/reception/print` |
| Meeting rooms booked by the hour | `bookings.startTime` / `endTime`; PostgreSQL exclusion constraint: no two active bookings of the same room overlap |
| Exit tracking ("who came each day" and when they left) | `check_ins.checkedOutAt`, `checkoutMethod`; nightly job closes open visits at closing time (`autoCheckedOut = true`) |
| No-show release | Scheduled job: desk or seat booking not checked in 1 h after opening, or room booking 15 min after start → `bookings.status = no_show`, space freed |
| Rotating QR check-in for subscribers (the check-in method) | `user.qrSecret` (encrypted TOTP seed, sent once to the subscriber's phone). `/my-bookings` draws a QR that changes every 15 s and is computed on the phone, so it works on weak internet. Server rule: accepts the current 15-second step ±1, and each code once (`qr_nonces`, key `userId` + `step`). Reception scans it with the laptop webcam on `/reception`. Fallback: search by name or phone |
| ID number, and who sees it | `user.idNumber` encrypted (AES-256-GCM, key outside the DB), `user.idLast4` for display, `user.idNumberHash` to catch duplicates. Server rule: subscriber sees own; reception sees last 4 digits only; floor supervisor never; manager sees full, and each reveal writes `audit_log` |
| Contract and services annex signed before activation | `contract_versions.kind` (`main_contract`, `services_annex`, exact text frozen). `contracts`: one row per signed document, with the drawn signature (`signatureKey`), typed name, `idLast4`, `acceptedAt`, IP; the manager countersigns for 360 Space (`countersignedBy`, `countersignedAt`) on `/admin/contracts`. Server rule: the subscription becomes `active` only when both are signed and countersigned and full payment is recorded; booking is refused until then |
| Renewal ends 3 working days after expiry | Daily job: a subscription still unpaid 3 working days after `paidUntil` → `status = ended`, `endReason = unpaid_renewal`. Working days and public holidays come from `settings`. Until it is paid, booking and check-in are refused (fees are paid in advance) |
| Outage and force-majeure extension | `outages` (dates, `workingDays`, `cause`, `action`), recorded by the manager on `/admin/outages`. Server rule: an outage caused by 360 Space over 5 consecutive working days → the manager picks extend (`paidUntil` + `workingDays`) or a pro-rated refund (`payments` type `refund`, `outageId`); force majeure over 7 working days → extend by the same period only. Fees are otherwise non-refundable. Every change is written to `audit_log` |
| Refundable deposit for locker and cards (Advanced, Ultimate) | `deposits` (amount from `settings.depositAmount`, `paidAt`, `clearedBy`, `refundedAt`). Server rule: the locker and cards are handed over only after the deposit is paid; it is refunded (`payments` type `refund`) only after reception records clearance |
| Lockers for Advanced and Ultimate | `lockers` (one per person, ends with the subscription); server rule refuses Pro and Daily |
| Locker items after the contract ends: notice, 7 days, 30 days | `lockers.noticeSentAt`, `removeBy`, `abandonedAt`. Daily job: notice on day 0 (the contract ends), last day to remove items on day 7, items recorded as abandoned on day 30; each step writes a `notifications` row |
| Minors sign with a guardian | `user.dateOfBirth`. Server rule: under 18 → `contracts.guardianName` and `guardianSignatureKey` are required on both documents, or activation is refused. The guardian signs as guarantor |
| Visitor log | `visitors` (host, visitor name, `arrivedAt`, `recordedBy`) on `/reception/visitors`; the host is notified and is responsible for the visitor |
| Payments recorded at reception, with receipts | `payments` (`method` cash or card_pos, sequential `receiptNumber`, `recordedBy`); only the manager can void |
| Floor supervisor: warnings, suspension, ban, one appeal | `incidents` (action, approvedBy, appeal fields); role `floor_supervisor` in `user.role`; only the manager approves a suspension or ban |
| Immediate termination for serious violations | `incidents.action = termination`, categories `assault`, `damage`, `safety`, `illegal_network`, `false_data`; manager only. Server rule: ends the subscription at once (`endReason = terminated`), cancels future bookings, no refund |
| Staff clock-in on the existing face device | `staff_attendance` (`method` `face_device` or `pin`, `deviceEventId` unique). `POST /api/staff-attendance/device` receives clock events from 360 Space's own face-recognition device, which matches faces itself; we store no face data. Device down → PIN at reception (`user.staffPinHash`). The manager sees hours on `/admin/attendance` |
| Admin control over spaces | `spaces.active` (deactivate, never delete); server rule: deactivating a space with future bookings forces the manager to move or cancel each one; capacity can't drop below a future booking's attendees |
| In-app and email notifications, Arabic and English | `notifications` table + Resend email; `user.language`. Contract notices count as given when sent, so `notifications.emailSentAt` is the record |
| Opening hours and other settings the manager can change | `settings` (key/value): opening hours, working days, public holidays, deposit amount, device secret hash; never constants in code |

## 1. Diagram

```mermaid
flowchart TB
    subgraph SITE["360 Space, Benghazi: people and the device already on site"]
        direction LR
        SUB["Subscriber · phone<br/>books a seat, desk or room<br/>signs the contract and annex<br/>shows a QR that changes every 15 s"]
        REC["Receptionist · front-desk laptop<br/>scans the QR with the webcam<br/>records payment, deposit, visitors"]
        FS["Floor supervisor · phone<br/>logs an incident<br/>gives a warning"]
        MGR["Manager · laptop<br/>adds spaces, plans, subscribers<br/>countersigns contracts · approves bans"]
        FACE["Face-recognition attendance device<br/>already owned by 360 Space<br/>matches staff faces on the device<br/>no face data leaves it"]
    end

    subgraph DO["DigitalOcean droplet · Basic 2 GB · Frankfurt"]
        direction TB
        CADDY["Caddy<br/>HTTPS certificate for 360space.ly"]
        subgraph APP["One Node.js app · TypeScript"]
            direction LR
            UI["Pages · Arabic RTL and English<br/>/book · /my-bookings · /contract<br/>/reception · /admin"]
            API["REST API + Zod checks<br/>bookings · check-ins · contracts<br/>payments · staff-attendance"]
            AUTH["Better Auth<br/>phone + password<br/>roles: subscriber, reception,<br/>floor_supervisor, admin"]
            JOBS["Scheduled jobs<br/>no-show release · auto check-out<br/>quota reset · renewal cut-off<br/>locker notices day 0, 7, 30<br/>nightly backup"]
        end
        FILES["Private folder<br/>signatures and contract scans"]
        subgraph DB["PostgreSQL"]
            direction LR
            D1["people<br/>user · session · account<br/>staff_attendance"]
            D2["money and plans<br/>plans · subscriptions · payments<br/>usage_ledger · deposits · outages"]
            D3["spaces and bookings<br/>spaces · bookings<br/>check_ins · qr_nonces · visitors"]
            D4["records<br/>contract_versions · contracts<br/>lockers · incidents · audit_log<br/>notifications · settings"]
        end
    end

    B2["Backblaze B2<br/>encrypted nightly copy<br/>first 10 GB free"]
    MAIL["Resend<br/>booking, receipt and notice emails<br/>free up to 3,000 a month"]

    SUB -- "HTTPS" --> CADDY
    REC -- "HTTPS" --> CADDY
    FS -- "HTTPS" --> CADDY
    MGR -- "HTTPS" --> CADDY
    FACE -- "clock events only: staff id + time<br/>POST /api/staff-attendance/device<br/>HTTPS + shared secret" --> CADDY
    CADDY -- "forwards" --> UI
    CADDY -- "forwards" --> API
    UI -- "calls" --> API
    API -- "who is this, what role?" --> AUTH
    AUTH -- "sessions" --> D1
    API -- "one transaction: lock the space,<br/>check capacity and overlap, insert<br/>taken → 409" --> D3
    API -- "QR code: step ±1, used once" --> D3
    API -- "active only when signed,<br/>countersigned and paid" --> D2
    API -- "staff_attendance rows,<br/>deviceEventId unique" --> D1
    API -- "ID reveal is logged" --> D4
    API -- "upload, 5-minute signed link" --> FILES
    JOBS -- "every 5 min and each night" --> D2
    JOBS -- "every 5 min and at closing" --> D3
    JOBS -- "pg_dump every night" --> B2
    API -- "send email" --> MAIL
```

### How people check in, and why it fits this desk

**Subscribers: a QR code that changes every 15 seconds.** When the subscription becomes active, the phone receives a secret (`user.qrSecret`) once. From then on, `/my-bookings` computes a new code every 15 seconds from that secret and the time (TOTP), so it keeps working on weak internet. The receptionist points the laptop's webcam at the phone. The server checks the code against the current 15-second step, plus one step either side for a slow phone clock, and records it in `qr_nonces`, so each code works only once. A screenshot is useless within 15 seconds, and a code already scanned is refused. The card on screen shows the booking, plan, remaining room hours and payment status. If the phone is dead, the receptionist searches by name or phone, and `check_ins.method` records which way was used. If a phone is lost, the manager issues a new `qrSecret` and the old codes stop working.

**Staff: the face-recognition device 360 Space already owns.** The two receptionists, the manager and the floor supervisor clock in and out on that device. The device matches faces itself; our system only receives "staff member X, at time T" and stores it in `staff_attendance` with `method = face_device`. No face image or template is stored in our database. We connect it in the simplest way the device supports, in this order:

1. **The device pushes.** It sends each event to `POST /api/staff-attendance/device` over HTTPS with a shared secret, whose hash is kept in `settings`.
2. **Events are pulled.** The droplet in Frankfurt can't reach a device on 360 Space's office network. So a small script on the reception laptop reads the device over the local network every 5 minutes and forwards the events to the same endpoint.
3. **The manager uploads a CSV.** The manager exports a CSV from the device and uploads it on `/admin/attendance`.

Each event carries the device's own id, saved in `deviceEventId` (unique), so a retry, a second pull or the same CSV uploaded twice never creates a second row. The device's user number is mapped to the staff account through `user.deviceUserId`. If the device is down, staff clock in with a PIN at reception (`method = pin`, `recordedBy`).

**Why both fit.** Each group gets the method that costs nothing and suits how they arrive:
- **Staff:** 4 people enrolled once on hardware the client already paid for. The device is built for exactly this, and our system stores no face data.
- **Subscribers:** about 120 people, many of them daily. Enrolling their faces would mean collecting biometric data for every customer. Most have no reason to be on the staff device, and buying a second device would cost more than the whole build budget. The phone they already carry, the laptop at the desk and a code that can't be copied are enough. A manual list alone is how the double-booking happened.

**Open question for the client:** the face device's brand and model, and whether it can push events over HTTPS or export a CSV. This decides which of the three methods we use. Method 2, the laptop script, works with most devices that have a local network API.

## 2. Stack

| Part | Runs on | Why |
|---|---|---|
| Web server | Caddy, on the droplet | Gets and renews the HTTPS certificate on its own |
| App (pages + REST API + jobs) | One Node.js process, TypeScript, on the droplet | One deploy, one log; about 120 users don't need more |
| Validation | Zod, inside the API | The same rules check every request, whoever sends it |
| State in the browser | TanStack Query, nuqs, TanStack Form, Jotai | Server data cached, date in the link, field errors beside inputs, theme kept after reload |
| Login and roles | Better Auth (phoneNumber + admin plugins) | Phone and password with no SMS cost; roles and bans built in |
| Database | PostgreSQL with `btree_gist`, on the droplet | Exclusion constraints stop overlapping room bookings in the database itself, not only in the UI |
| File storage | Private folder on the droplet, never served directly | Signatures and contract scans hold names and ID digits |
| Backups | Nightly encrypted `pg_dump` to Backblaze B2 | The only copy must not live on the same disk |
| Email | Resend free plan | About 60 bookings a day stays under the 100-a-day limit; no SMS |
| QR check-in | TOTP codes (15-second step) drawn on the phone, read by the browser camera API with an open-source QR library | No hardware to buy; works on weak internet; a code can't be reused |
| Staff attendance | 360 Space's existing face-recognition device | Already owned, matches faces on the device, we store no face data |
| Server | DigitalOcean Basic droplet, 1 vCPU, 2 GB, 50 GB SSD | Fixed monthly price in dollars, fits the 200 LYD limit |

## 3. Data

The trainer's 7 tables are kept with their columns; every other table or column comes from my PRD or the client's contract. Spaces, capacities, plans, subscribers and opening hours are rows the admin enters, never values in the code. The first spaces come from the client's floor list as seed data: 28 individual seats (`kind = seat`, capacity 1 each) and the 2 meeting rooms. The admin adds desks and changes any of them on `/admin/spaces`.

```mermaid
erDiagram
    user ||--o{ session : "logs in"
    user ||--o{ account : "password lives in"
    user ||--o{ subscriptions : "pays for"
    user |o--o{ subscriptions : "recorded by"
    user ||--o{ bookings : "makes"
    spaces ||--o{ bookings : "is booked in"
    bookings ||--o| check_ins : "checked in once"
    user ||--o{ check_ins : "staff who checked in"

    plans ||--o{ subscriptions : "is sold as"
    subscriptions |o--o| subscriptions : "renews"
    subscriptions ||--o{ bookings : "entitles"
    subscriptions ||--o{ usage_ledger : "counts quota in"
    bookings |o--o{ usage_ledger : "uses room hours"
    payments |o--o{ usage_ledger : "pays for extra"
    user |o--o| lockers : "holds"
    subscriptions |o--o| lockers : "includes"
    user ||--o{ contracts : "signs"
    contract_versions ||--o{ contracts : "is signed as"
    subscriptions |o--o{ contracts : "is signed for"
    user |o--o{ contracts : "countersigns"
    user ||--o{ contract_versions : "publishes"
    user ||--o{ payments : "pays"
    subscriptions |o--o{ payments : "is paid by"
    bookings |o--o{ payments : "is paid by"
    user ||--o{ deposits : "leaves"
    subscriptions |o--o{ deposits : "requires"
    payments |o--o| deposits : "pays or refunds"
    user ||--o{ outages : "records"
    outages |o--o{ payments : "is refunded by"
    user ||--o{ visitors : "hosts"
    user ||--o{ staff_attendance : "clocks in"
    user ||--o{ incidents : "is reported in"
    user ||--o{ incidents : "reports"
    user ||--o{ audit_log : "acted"
    user ||--o{ notifications : "receives"
    user ||--o{ qr_nonces : "used code"
    user ||--o{ settings : "last changed"

    user {
        text id PK "Better Auth id"
        text name "full name as on the ID"
        text phoneNumber UK "Better Auth phoneNumber plugin"
        text role "subscriber reception floor_supervisor admin"
        boolean banned "admin plugin, true only when a ban is final"
        timestamp createdAt
        boolean phoneNumberVerified "NEW set by reception at first visit"
        text email UK "NEW Better Auth core, notifications"
        boolean emailVerified "NEW Better Auth core"
        text image "NEW Better Auth core, always null"
        text banReason "NEW admin plugin"
        timestamp banExpires "NEW admin plugin, null means permanent"
        text idType "NEW national_number or passport"
        text idNumber "NEW encrypted, manager only"
        text idNumberHash UK "NEW HMAC, find duplicates without decrypting"
        text idLast4 "NEW masked display"
        date dateOfBirth "NEW under 18 needs a guardian"
        text qrSecret "NEW encrypted TOTP seed for the rotating QR"
        text deviceUserId UK "NEW staff number on the face device"
        text staffPinHash "NEW staff PIN when the device is down"
        text language "NEW ar or en"
        timestamp updatedAt "NEW Better Auth core"
    }
    session {
        text id PK
        text userId FK "who is logged in"
        text token UK "session cookie, HttpOnly"
        timestamp expiresAt "subscribers 30 days, staff 12 h"
        text ipAddress "NEW"
        text userAgent "NEW"
        text impersonatedBy FK "NEW admin plugin, unused"
        timestamp createdAt "NEW"
        timestamp updatedAt "NEW"
    }
    account {
        text id PK
        text userId FK
        text providerId "credential, phone plus password"
        text password "hash, never the password"
        text accountId "NEW equals userId for credential"
        timestamp createdAt "NEW"
        timestamp updatedAt "NEW"
    }
    subscriptions {
        uuid id PK
        text userId FK "the subscriber"
        text plan "snapshot of plans.code"
        date paidUntil "last covered day"
        text recordedBy FK "receptionist who took the cash, null if online"
        timestamp createdAt
        uuid planId FK "NEW source of truth"
        date startsOn "NEW cycle start, quota reset"
        text status "NEW awaiting_contract awaiting_payment active ended"
        timestamp activatedAt "NEW signed, countersigned and paid"
        text endReason "NEW unpaid_renewal terminated cancelled"
        integer price "NEW snapshot in dirhams"
        integer printPagesQuota "NEW snapshot"
        integer roomHoursQuota "NEW snapshot"
        boolean lockerIncluded "NEW snapshot"
        text changeType "NEW new renewal upgrade downgrade"
        uuid previousId FK "NEW the subscription it renews"
    }
    spaces {
        uuid id PK
        text name UK "set by the admin, unique"
        text kind "seat, desk or meeting_room"
        integer capacity "set by the admin, above 0, seat and desk 1"
        boolean active "hide without deleting"
        text zone "NEW area label"
        boolean monthlyBookable "NEW desk can be booked monthly"
        integer mapX "NEW optional floor map"
        integer mapY "NEW optional floor map"
        timestamp createdAt "NEW"
        timestamp updatedAt "NEW"
    }
    bookings {
        uuid id PK
        uuid spaceId FK "which seat, desk or room"
        text userId FK "who the booking is for"
        date date "unique per seat or desk per day"
        timestamp createdAt
        text kind "NEW copy of spaces.kind for constraints"
        timestamp startTime "NEW rooms only"
        timestamp endTime "NEW rooms only, no overlap per room"
        text status "NEW booked checked_in cancelled no_show"
        integer attendees "NEW rooms, not above capacity"
        uuid seriesId "NEW monthly desk series"
        uuid subscriptionId FK "NEW entitlement, must be active"
        text createdBy FK "NEW subscriber, reception or admin"
        text cancelledBy FK "NEW null when system cancels"
        text cancelReason "NEW required when admin cancels"
        integer amountDue "NEW paid room hours in dirhams"
        timestamp updatedAt "NEW"
    }
    check_ins {
        uuid id PK
        uuid bookingId FK, UK "unique: one check-in per booking"
        text staffId FK "staff who checked in"
        text method "qr or manual_search"
        timestamp checkedInAt
        timestamp checkedOutAt "NEW exit tracking"
        text checkoutMethod "NEW qr reception auto"
        boolean autoCheckedOut "NEW closed at closing time"
        text checkedOutBy FK "NEW staff who recorded the exit"
    }
    verification {
        text id PK "NEW Better Auth table"
        text identifier "email or purpose"
        text value "token"
        timestamp expiresAt "email link expiry"
        timestamp createdAt
        timestamp updatedAt
    }
    plans {
        uuid id PK "NEW table"
        text code UK "PRO ADVANCED ULTIMATE DAILY"
        text nameAr
        text nameEn
        integer price "dirhams, 500 LYD is 500000"
        text period "calendar month or one working day"
        integer internetMbps "display only"
        integer wifiDevices "display only, null means unlimited"
        integer printPagesQuota "15 45 80 0"
        integer roomHoursQuota "0 5 20 0"
        boolean lockerIncluded "Advanced and Ultimate"
        boolean active "hidden from sale, never deleted"
        timestamp createdAt
        timestamp updatedAt
    }
    usage_ledger {
        uuid id PK "NEW table, append-only"
        uuid subscriptionId FK "cycle the row belongs to"
        text userId FK
        text resource "room_minutes or print_pages"
        text entryType "grant consume refund expire adjust"
        integer quantity "signed, balance is the sum"
        integer paidQuantity "part beyond the free quota"
        uuid bookingId FK "room rows"
        uuid paymentId FK "when the extra is paid"
        text reason "required for adjust"
        text createdBy FK "null means system"
        timestamp createdAt
    }
    lockers {
        uuid id PK "NEW table"
        text code UK "for example L-07"
        text zone
        boolean active "false when out of order"
        text userId FK, UK "one locker per person"
        uuid subscriptionId FK "locker ends with it"
        timestamp assignedAt
        timestamp rulesAcceptedAt "locker rules accepted"
        text assignedBy FK "receptionist"
        timestamp noticeSentAt "day 0, the contract ended"
        date removeBy "day 7, last day to remove items"
        timestamp abandonedAt "day 30, items abandoned"
    }
    contract_versions {
        uuid id PK "NEW table"
        text kind "main_contract or services_annex"
        text version "for example 2026-12, unique per kind"
        text bodyAr
        text bodyEn
        date effectiveFrom
        text createdBy FK "manager"
        timestamp createdAt
    }
    contracts {
        uuid id PK "NEW table, one row per signed document"
        text userId FK "who signed"
        uuid contractVersionId FK "exact text and kind signed"
        uuid subscriptionId FK
        text signatureKey "drawn signature image, private folder"
        text typedName "name typed beside the signature"
        text idLast4 "ID number last 4 digits"
        timestamp acceptedAt
        text acceptedIp
        text guardianName "required when the subscriber is under 18"
        text guardianSignatureKey "guardian signs as guarantor"
        text countersignedBy FK "manager, for 360 Space"
        timestamp countersignedAt
        text scanFileKey "optional scan of the paper originals"
        timestamp filesErasedAt "erased 12 months after leaving"
    }
    payments {
        uuid id PK "NEW table"
        text userId FK "payer"
        uuid subscriptionId FK
        uuid bookingId FK "paid room hours or daily pass"
        uuid outageId FK "outage refund"
        text type "payment or refund"
        text purpose "subscription daily_pass room_hours print_pages upgrade deposit outage_refund"
        integer amount "dirhams, above 0"
        text method "cash card_pos online"
        text status "pending paid failed expired void"
        text receiptNumber UK "sequential"
        text posReference
        text gatewayReference
        text idempotencyKey UK "online callback applied once"
        text recordedBy FK "receptionist, null if online"
        text approvedBy FK "manager, if below list price"
        text voidReason
        text voidedBy FK "manager only"
        timestamp paidAt
        timestamp createdAt
    }
    deposits {
        uuid id PK "NEW table"
        text userId FK
        uuid subscriptionId FK "Advanced or Ultimate"
        integer amount "dirhams, from settings"
        uuid paymentId FK "the payment that paid it"
        timestamp paidAt
        text clearedBy FK "receptionist, locker and cards returned"
        timestamp clearedAt
        uuid refundPaymentId FK "the refund"
        timestamp refundedAt "only after clearance"
    }
    outages {
        uuid id PK "NEW table"
        date startsOn
        date endsOn
        integer workingDays "consecutive working days lost"
        text cause "360_space or force_majeure"
        text action "extend or refund, refund only for 360_space"
        text note
        text recordedBy FK "manager"
        timestamp appliedAt "extensions or refunds done"
        timestamp createdAt
    }
    visitors {
        uuid id PK "NEW table"
        text hostUserId FK "subscriber responsible"
        text name "visitor's name"
        timestamp arrivedAt
        text recordedBy FK "receptionist"
        timestamp createdAt
    }
    staff_attendance {
        uuid id PK "NEW table"
        text staffId FK "receptionist, manager or supervisor"
        timestamp clockInAt
        timestamp clockOutAt
        text method "face_device or pin"
        text deviceEventId UK "clock-in event, never saved twice"
        text clockOutEventId UK "clock-out event, never saved twice"
        text recordedBy FK "receptionist for pin, manager for CSV"
        timestamp createdAt
    }
    incidents {
        uuid id PK "NEW table"
        text userId FK "person concerned"
        text reportedBy FK "floor supervisor or manager"
        text category "noise phone_call food assault damage safety illegal_network false_data other"
        text note
        timestamp occurredAt
        text action "none warning suspension ban termination"
        text actionStatus "requested active rejected lifted expired"
        timestamp startsAt
        timestamp endsAt "null for a permanent ban"
        text approvedBy FK "manager approves suspension ban termination"
        timestamp approvedAt
        text appealText "one appeal within 7 days"
        timestamp appealAt
        text appealDecision "upheld overturned reduced"
        text appealDecidedBy FK "manager"
        timestamp appealDecidedAt
        timestamp createdAt
    }
    audit_log {
        bigint id PK "NEW table, append-only"
        text actorId FK "null means system job"
        text actorRole
        text action "space.deactivate, booking.move, id.reveal, outage.apply"
        text entity "table name"
        text entityId
        jsonb before "never holds the ID number"
        jsonb after
        text reason "required for admin changes"
        text ip
        timestamp createdAt
    }
    notifications {
        uuid id PK "NEW table"
        text userId FK
        text type "N-01 to N-26, contract notices, locker day 0 7 30"
        text title "in the user language"
        text body
        jsonb data
        timestamp readAt
        timestamp emailSentAt "a contract notice counts from here"
        integer emailAttempts "max 3"
        timestamp createdAt
    }
    settings {
        text key PK "NEW table, for example openingHours"
        jsonb value "working days, holidays, deposit amount"
        text updatedBy FK "manager"
        timestamp updatedAt
    }
    qr_nonces {
        text userId PK, FK "NEW table, whose code"
        bigint step PK "15-second step the code was made in"
        timestamp usedAt "a code works once"
    }
```

| Table | Who writes it | The rule it holds |
|---|---|---|
| `user` | Better Auth; manager (role, ban, device number, PIN); subscriber (own profile) | One account per phone number (`phoneNumber` UK) and per ID number (`idNumberHash` UK); ID number and `qrSecret` only stored encrypted; no face data, ever |
| `session` | Better Auth | Staff sessions last 12 h, subscribers 30 days |
| `account` | Better Auth | Password stored only as a hash |
| `verification` | Better Auth | Email links expire |
| `plans` | Manager | Price and quotas come from here; a plan is hidden, never deleted |
| `subscriptions` | Receptionist (cash) or manager | Copies the plan's price and quotas when sold; `active` only when signed, countersigned and fully paid; ends 3 working days after `paidUntil` if unpaid |
| `spaces` | Manager (first rows from the client's floor list: 28 seats, 2 meeting rooms) | `capacity` above 0 (seat and desk = 1); deactivate, never delete; can't drop capacity below a future booking |
| `bookings` | Subscriber, receptionist or manager | Seat or desk: one active booking per day (`unique(spaceId, date)`), and bookings that day ≤ capacity in a transaction that locks the space row; room: no overlapping times (exclusion constraint); refused unless the subscription is `active` |
| `check_ins` | Receptionist (or the closing job for check-out) | One check-in per booking (`bookingId` UK); only on the booking's own day |
| `qr_nonces` | API | Key `userId` + `step`: a code is accepted for its own 15-second step ±1, and only once; rows older than a day are deleted |
| `usage_ledger` | API and jobs; manager for adjustments (reason required) | Append-only; balance = sum of rows; can't consume past zero without a paid row |
| `payments` | Receptionist; manager voids | Sequential receipt number; amount above 0; no delete, only void with a reason; refunds only for an outage or a cleared deposit |
| `deposits` | Receptionist | Advanced and Ultimate only; locker and cards given only after it is paid; refunded only after clearance |
| `outages` | Manager | 360 Space cause over 5 working days → extend or refund; force majeure over 7 → extend only; applied once (`appliedAt`) |
| `contract_versions` | Manager | Two kinds, main contract and services annex; text is frozen once published |
| `contracts` | Subscriber (signs); guardian (if under 18); manager (countersigns); receptionist (uploads scan) | One row per signed document; both kinds of the current version must be signed and countersigned before activation |
| `lockers` | Receptionist; jobs (notices) | One locker per person; only Advanced and Ultimate; notice on day 0, items to be removed by day 7, abandoned on day 30 |
| `visitors` | Receptionist | Every visitor has a host subscriber who is responsible |
| `staff_attendance` | API from the face device; receptionist (PIN); manager (CSV upload) | `deviceEventId` and `clockOutEventId` unique, so the same device event is never saved twice |
| `incidents` | Floor supervisor; manager approves | Suspension, ban and termination need manager approval; one appeal within 7 days |
| `audit_log` | API | Append-only; every ID reveal and admin change is recorded |
| `notifications` | API | One row per message; email retried up to 3 times |
| `settings` | Manager | Opening hours, working days, holidays, deposit amount and no-show times live here, not in code |

**When a subscription becomes active.** It starts as `awaiting_contract`. It becomes `active` only when all four are true:
- (a) the subscriber has signed the main contract;
- (b) the subscriber has signed the services annex, both in their current version, with a guardian's signature if under 18;
- (c) the manager has countersigned both for 360 Space;
- (d) full payment is recorded.

The API checks this in the same transaction as each of those four events, and stamps `activatedAt`. Every booking and check-in request checks `status = active` and is refused before then. A renewal reuses the signed documents unless the manager has published a new version. Fees are paid in advance, so `paidUntil` moves only when the renewal payment is recorded.

## 4. Cost

| Item | Quantity | Build (LYD) | Per month (LYD) | Price source |
|---|---|---|---|---|
| DigitalOcean Basic droplet, 1 vCPU, 2 GB, 50 GB SSD ($12/month) | 1 | 135.60 (first month) | 135.60 | https://www.digitalocean.com/pricing/droplets |
| Domain 360space.ly (40 LYD a year) | 1 | 40.00 | 3.33 | Local registrar price from brief.md |
| Backblaze B2 backups (first 10 GB free; a nightly dump is a few MB) | under 10 GB | 0 | 0 | https://www.backblaze.com/cloud-storage/pricing |
| Resend email, free plan (3,000 a month, 100 a day) | about 60 a day | 0 | 0 | https://resend.com/pricing |
| Face-recognition attendance device (already owned by 360 Space) | 1 | 0 | 0 | Client's existing hardware |
| Caddy, Node.js, PostgreSQL, Better Auth, Zod, QR and TOTP libraries | open source | 0 | 0 | Free software |
| **Total** | | **175.60** | **138.93** | |

Budgets: 5,000 LYD to build, 200 LYD a month. 1 USD = 11.3 LYD. Both totals are inside, with 61 LYD a month to spare. The face device, the reception laptop and its webcam are already owned, so check-in adds nothing. If the month's emails ever pass 3,000, Resend's next plan would need to be priced against that margin first. Development is quoted separately, as the brief says.

## 5. When it fails

The one failure I planned for, and what the user sees:

Two subscribers tap "Book" on the same desk for the same day within the same second, which is exactly what happened twice this month. The API runs the booking in one transaction that locks the space row and inserts; the database's `unique(spaceId, date)` rule (or, for rooms, the time-overlap rule) lets only one insert succeed. The second subscriber sees: **"This desk was just booked by someone else. Here are the free desks for that day."** The list refreshes in place, nothing is charged, and no room hours are consumed. Nobody arrives to find their desk taken.

## 6. Not built

One thing I chose not to build or buy, and why:

The online payment gateway. My PRD wanted online payment next to cash at reception, but a Libyan gateway's fee of about 1% on roughly 84,000 LYD of subscriptions a month would be about 840 LYD a month, four times the whole 200 LYD running budget, and it would take most of the build time. At launch, reception records cash and card-terminal payments in `payments` with a receipt number. The table already has `method` and `gatewayReference`, so a gateway can be added later if the client decides who pays the fees.

## 7. Overruled

One thing my agent proposed that I changed, and why:

My agent proposed moving the floor supervisor role and exit tracking to Phase 2, because the client only named subscribers, two receptionists and the manager, and the budget is tight. I kept both. The client's contract sells a quiet workspace, and someone has to enforce it with a fair process (warning, then a suspension the manager approves) instead of arbitrary bans. And "I want to see who came each day" means more when the daily report shows when people left, not just when they arrived. Both cost only one role value, one table and two columns, and no extra service.
