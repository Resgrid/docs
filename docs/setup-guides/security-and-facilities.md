---
sidebar_position: 9
title: Security & Facilities
---

# Empty-to-Live Guide: Security Company, Campus Security & Facilities Team

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **contract security company managing multiple client sites, a hospital/university/corporate campus security department, or an enterprise facilities response team**.

Every relevant core module and optional **Paid Add-On** (Business Ops for client contracts & billing, Private Inbound Dispatch Number & Enhanced AI for 24/7 tenant reporting, Workforce Pro for signed post pass-downs, Readiness Pro for facility work orders & fire watches, PTT, ADP, LMS, and Enterprise SSO) has its own dedicated section explaining **why it adds value to security operations**, **how to configure it**, and where to read the full detailed setup and usage guide.

---

## How Resgrid Maps to Security & Facilities Operations

| Your Security / Facilities Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Client Account / Campus** | **Organizational Group** (`Groups`) | Groups multiple buildings or sites under one client so reports, chat, and permissions stay cleanly separated. |
| **Client Site / Building** | **Station Group** (`Groups`) | Holds the physical address, alarm-response geofence, assigned site supervisor (Group Admin), and post roster. |
| **Patrol Vehicle / Fixed Post** | **Unit** (`Units`) | Represents each roving patrol car, bike unit, K9, or fixed lobby post with live status and GPS/AVL tracking. |
| **Alarm / Escort / Maintenance Ticket** | **Call** (`Calls`) | Tracks alarm responses, trespass incidents, safety escorts, and urgent facility maintenance from dispatch through disposition. |
| **Guard Tour / Checkpoint Loop** | **Route** (`Mapping → Routes`) | Ordered patrol checkpoints with geofenced stop check-ins run directly from the **Unit** app. |
| **Daily Activity Report (DAR) / Incident Report** | **Records + Shift Logs** | Replaces paper clipboards with searchable patrol logs, incident statements, photo attachments, and nightly client PDF exports. |
| **Client Contracts & Event Quotes** | **Business Ops** (`Contracts`, `Bids`, `Invoicing`) | Tracks client contracts, rate cards (regular/OT/night/holiday), COI/bond compliance, standby quotes, and Stripe online invoicing. |

---

## Step 1 — Core Department Foundation, Terminology & Client Isolation

### 1.1 Configure General Department Settings
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Apex Patrol & Security dashboard showing Victor Grant, active calls, Setup Wizard, and live status controls](/img/setup-guides/apex-security-dashboard.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Operations |
|---|---|---|
| **Organization Type** | *Security* (or *Event and Venue Operations*) | Tailors Admin Assist suggestions and workflow templates to security/facilities operations. |
| **Time Zone & 24-Hour Time** | Local zone + **24-Hour On** | Eliminates AM/PM errors across overnight guard shifts and incident timelines. |
| **Disable Auto-Available** | **On** | Prevents officers standing a multi-hour post or extended alarm response from reverting automatically after 1 hour. |
| **Personnel Staffing Reset** | **Off** (use Shifts **Staffing automation** instead) | Keeps 3rd-shift overnight guards from being flipped off duty mid-shift. |
| **Suppress Notifications For** | Tick **Off Duty** | Stops off-shift officers from getting paged for routine alarms or escorts. |
| **Use Branding in Emails** | **On** (`Department → Profile`) | Ensures client patrol reports, bids, and invoices display your company logo and contact info. |
| **Personnel Location TTL** | `15` minutes (`Mapping Settings`) | Keeps roving patrol pins fresh on the operations center map without stale ghosts. |

### 1.2 Customize Terminology & Modules for Security Staff
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)**:
- Rename *Calls* → **Incidents** (or **Dispatches**), *Units* → **Patrols / Posts**, *Stations* → **Sites**, and *Personnel* → **Officers** so security guards see familiar language across web and mobile apps.
- Turn **On** Dispatch, Mapping, Indoor Maps, Routes, Personnel, Units, Shifts, Checklists, Inventory, Records, Reports, Contacts, and Business Ops; hide fire-specific modules you don't use.

### 1.3 Enforce Client Site Isolation & Role-Based Security
Follow **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- **Multi-Client Isolation:** Set **View Users**, **View Units**, and the personnel and unit location permissions to **Group Only** when managing multiple external clients so guards at *Horizon Tech Campus* cannot see the officers or posts at *Lakeside Medical Plaza*. These options do not filter calls: sign in as a site officer and as a SOC dispatcher to check what each can see, and use a separate department for any client whose incident records must be kept apart.
- **Call & Record Protection:** Restrict **Create / Close Calls** to *Admins, Dispatchers, & Site Supervisors* and **Delete Calls** to *Department Admins only* so incident evidence remains auditable.
- **2FA & Dispatch Login:** Set **Dispatch App Login** to *Admins + SOC Dispatcher / Supervisor Roles* and enforce **2FA** under **Security → Security Policy**.

---

## Step 2 — Client Hierarchy, Roles, Types, Patrol Statuses & Fleet

### 2.1 Structure Clients (Organizational Groups) & Properties (Station Groups)
Need help understanding Resgrid's two group types? Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create an **Organizational Group** for each **Client Account** or regional portfolio (e.g., *Client: Horizon Tech*, *Client: Riverfront Retail*).
2. Under each client, create a **Station Group** for every physical **Site / Building** with its street address, Site Supervisor as **Group Admin**, and a drawn **Geofence** outlining the property boundary.
3. **Subcontracted guard firms:** Put their patrol cars in a separate group and tick **External resources**, then turn on **Use own resources first**. Alarm run cards send your own guards first, and the SOC screens count only your own patrols. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Create Roles, Types, Priorities & Templates
Follow **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)** and **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**:
- **Personnel Roles:** *Operations Manager*, *Site Supervisor*, *SOC Dispatcher*, *Mobile Patrol Officer*, *Armed Officer*, *Unarmed Officer*, *Fire Warden*, *Facilities Tech*.
- **Unit Types:** *Patrol Vehicle*, *Fixed Post*, *Foot Patrol*, *Bike Patrol*, *Mobile Supervisor*, *K9*.
- **Call Types:** *Alarm Response*, *Suspicious Activity*, *Trespass*, *Safety Escort*, *Medical Assist*, *Fire Alarm*, *Access Control / Lockout*, *Facilities Maintenance*, *Welfare Check*.
- **Call Priorities & Templates:** *Emergency* (Critical Alert), *Urgent* (High tone), *Routine* (quiet tone for lock-ups and maintenance); create 1-click Call Templates for *Burglar Alarm*, *Trespass / Removal*, and *Late-Night Escort*.

### 2.3 Configure Patrol Custom Statuses with Base Types
Follow **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**. Load the **Security** template and verify every option has its exact **Meaning (Base Type)**:
- **Personnel:** *On Patrol* (`Available`), *At Post* (`Available`), *Responding* (`Responding`, Destination: *Calls*), *On Site* (`On Scene`), *On Break* (`Unavailable`), *Off Duty* (`Unavailable`).
- **Units:** *Available / On Patrol* (`Available`), *Responding* (`Responding`, Destination: *Calls*), *On Site* (`On Scene`), *Out of Service* (`Maintenance`, Note **Required** — never overwritten when a call closes!).

### 2.4 Create Patrol Vehicles, Fixed Posts & Roll Out Apps
Follow **[Adding Units & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Add one **Unit** per patrol vehicle (Role: *Officer*) and one per fixed lobby/gate post so the SOC monitors post coverage across every contract at a glance; bind fleet **Hardware GPS Trackers** under **Units → Tracking** ([Hardware GPS Tracking](../web-app/unit-tracking)).
- Invite officers, verify email/mobile contacts, and deploy:
  - **Patrol Cars & Fixed Post Tablets → [Unit App](../apps/unit):** Execute geofenced checkpoint **Routes**, update status (*Responding → On Site → On Patrol*), view indoor floorplans & gate codes, and submit vehicle/post-order checks.
  - **Foot Officers & Supervisors → [Responder App](../apps/responder):** Shift schedules, open overtime pickups, critical alarm alerts, personal checklists, and DAR/Incident field records.
  - **SOC / On-Call Lead → [Dispatch App](../apps/dispatch):** Multi-panel dispatch console with alarm run cards, client intake queues, and **Dispatcher Desk**.
  - **SOC Video Wall → [Big Board](../apps/big-board):** Live multi-site map, post status, and overdue response timer alerts.
    - *Keep the site map readable:* switch off cameras and patrol checkpoints under **Configure Dashboard → Map**. On **Mapping → Layers**, set buildings and gates to **Show** on call maps. See [Clear a crowded map](../how-tos/map-layer-visibility).

![Apex Patrol & Security Units screen showing Patrol 1 (On Site) and Post - Lobby Desk (On Patrol) organized by client site](/img/setup-guides/apex-security-units.png)

---

## Step 3 — Core Operational Features for Security & Facilities (Included Free)

### 3.1 Alarm Import, Dispatcher Desk, Run Cards & Lone-Worker Safety Timers
**Why it matters for Security & Facilities:** Clients pay for rapid, verifiable alarm response and 24/7 accountability — and overnight guards patrolling vacant properties need automated welfare check-ins.

**How to configure it:** Follow **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**:
1. **Alarm & Ticket Intake (`Call Import` & `Intake Channels`):** Forward central-station alarm emails via [Call Import](../web-app/call-import) and connect Microsoft Teams, Slack, or facility email tickets through [Intake Channels](../web-app/intake-channels/overview).
2. **Dispatcher Desk (Free):** If mobile supervisors rotate carrying the after-hours dispatch phone, turn on [Dispatcher Desk](../web-app/dispatcher-desk) with *Dispatchers must be on a shift* cleared so whoever signs in handles incoming alarms, tenant texts, and scheduled lock-ups ([Security & Facilities Walkthrough](dispatcher-desk-scenarios#security-facilities)).
3. **Run Cards & Lone-Worker Check-In Timers:** Build a Closest-Unit **Run Card** for *Alarm Response* (`1 Patrol Vehicle`) and *Medical Assist* (`+1 First Aid/CPR role`), and enable a **15-minute lone-worker Check-In Timer** on *Trespass* and *Alarm Response* calls ([Check-In Timers](../web-app/call-checkin-timers)).

![Apex Patrol & Security Calls Dashboard showing live alarm responses, patrol unit statuses, and map pins](/img/setup-guides/apex-security-calls.png)

*Full setup & usage guide:* [Dispatcher Desk](../web-app/dispatcher-desk) · [Intake Channels](../web-app/intake-channels/overview) · [Run Cards](../web-app/run-cards)

### 3.2 Guard Tour Patrol Routes, Indoor Building Maps & Site Pre-Plans
**Why it matters for Security & Facilities:** Clients routinely ask for proof that patrol cars actually checked every gate and loading dock at 02:00 — and new officers covering an unfamiliar hospital or office tower need door/shutoff maps immediately.

**How to configure it:**
1. **Patrol Routes (`Left Menu → Mapping → Routes`):** Build ordered checkpoint routes per client property with geofence radii; officers start routes in the **Unit** app so every checkpoint arrival and dwell time is logged automatically with GPS verification.
2. **Indoor Building Maps (`Left Menu → Mapping → Custom Maps`):** Upload multi-floor building diagrams marking access doors, alarm panels, AEDs, fire risers, and muster points ([Indoor Maps](../web-app/indoor-maps)).
3. **Site Pre-Plans (`Left Menu → Contacts`):** Store key-holders, dogs/hazards, gate codes, and special client instructions as **Alert Notes** so guards see them automatically when dispatched to that property.

*Full setup & usage guide:* [Routes](../web-app/routes) · [Indoor Maps](../web-app/indoor-maps) · [Contacts & Pre-Plans](../web-app/contacts)

### 3.3 Post Schedules, Shift Coverage & Open-Shift Callbacks
**Why it matters for Security & Facilities:** An unstaffed lobby post or late guard relief puts a client contract in breach immediately.

**How to configure it:** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)**:
- Create per-site **Assigned Shifts** (8-hour or 12-hour post coverage) with **Staffing automation** on, plus **Signup Shifts** for concert/event extra-duty details, and use [Callbacks & Emergency Recall](callbacks-and-emergency-recall) to fill sudden no-shows fast.

*Full setup & usage guide:* [Shifts](../web-app/shifts) · [Callbacks & Emergency Recall](callbacks-and-emergency-recall)

### 3.4 Daily Activity Reports (DARs), Nightly Client PDF Exports, Checklists & Guard Cards
**Why it matters for Security & Facilities:** Automated nightly client reports, digital vehicle/post inspections, and zero expired state guard cards win renewals and protect you from liability.

**How to configure it:**
1. **DAR & Incident Records (`Left Menu → Records`):** From the **Operational Report Templates** pack, publish *Security Patrol Log* (Quick Entry, group-scoped per site) and *Security Incident Report* (Review Required, involved persons restricted). Pair [Reports & Exports](../web-app/records/reports-and-exports) with [Workflows](../web-app/workflows) to email property managers a branded nightly DAR PDF automatically every morning.
2. **Checklists & Gear Inventory (`Checklists` & `Inventory`):** Schedule *Patrol Vehicle Start-of-Shift* (Unit), *Post Orders Acknowledgement* (Group), and *Weekly Lighting & Camera Audit*; track serialized radios, body cameras, keys/fobs, and uniforms issued to officers.
3. **Guard Card Enforcement (Free — `Business Ops → Certifications`):** Enforce *State Guard Card* (0-day grace) on *Mobile Patrol Officer*, *Unarmed Officer*, and *Armed Officer*, plus *Armed Endorsement / Firearm Qualification* on *Armed Officer*, so an expired guard is blocked before shift assignment or deployment.

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [Workflows](../web-app/workflows) · [Checklists](../web-app/checklists) · [Certifications](../web-app/business-ops/certifications)

### 3.5 Announcements & Control-Room Alert Screens
**Why it matters:** Guards work alone, at sites of different clients, and see their supervisor once a week.

- **[Announcements](../web-app/announcements):** Publish *Visitor gate B closed, send visitors to gate A* only for the group of that client site. Officers at other clients do not see it.
- **[New calls full screen](../apps/big-board#call-alerts):** In the control room leave the station on **No station**. At a large site with its own screen, pick that property and keep **Only calls that dispatch this station** on.
- **[Contact Method Verification](../web-app/contact-verification):** New hires often register with a private address. An unverified address receives no emails.

---

## Step 4 — Optional Paid Add-Ons Valuable for Security & Facilities

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Business Ops — *High-ROI Engine for Contract Security Companies*
- **Value for Security & Facilities:** Eliminates billing leakage and manual spreadsheet invoicing across dozens of client contracts and special-event details:
  - **Client Rate Schedules & Contracts:** Store one standing **Contract** per client site with COI/bond compliance docs (30-day renewal alerts) and explicit **Rate Schedules** (regular, OT, night/holiday premiums, supervisor adders, 4-hour cancellation minimums).
  - **Event Security Quotes (Bids) → Deployment Wizard:** Quote festivals, corporate meetings, and VIP details as PDF **Bids**; when accepted, the **Deployment Wizard** checks every officer's guard card/armed permit, creates the scheduled calls & deployment roster, captures field hours in Responder, and generates the invoice + signed backup packet in one click.
  - **Invoicing, Stripe Payments & Site Margin:** Bill clients with online **Stripe** payment links, track AR Aging, and measure per-site profit margin under **Labor & Field Costing**.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Contracts & Compliance](../web-app/business-ops/contracts-and-compliance) · [Rate Schedules](../web-app/business-ops/rate-schedules) · [Bids & Deployment Wizard](../web-app/business-ops/bids-and-deployment-wizard) · [Invoicing](../web-app/business-ops/invoicing) · [Field Costing](../web-app/business-ops/field-costing)

### Paid Add-On: Private Inbound Dispatch Number & Enhanced AI (24/7 Tenant/Student Text & Voice Line)
- **Value for Security & Facilities:** Gives tenants, students, hospital staff, and property managers one dedicated SMS/phone security number whose texts become pending calls on your SOC **Dispatcher Desk**, with AI spam screening and overflow triage from **Enhanced AI**. Guided voice intake needs Enhanced AI. **Multi-site keypad routing** (press 1 for Tower A, press 2 for Campus B) and **multilingual translation** are part of the planned hosted [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake) preview; availability depends on your number, region, and approved capabilities.
- **Full setup & usage guide:** [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) · [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake)

### Paid Add-On: Readiness Pro (Facility Maintenance Work Orders & NFPA Fire Watch)
- **Value for Security & Facilities:** Converts burnt-out parking lot lights, broken door latches, offline cameras, and failed patrol-vehicle checks straight into tracked facility **Work Orders** — and runs NFPA-compliant **Fire Watch** patrols with printed QR/NFC checkpoint labels whenever a client building's fire alarm or sprinkler system is impaired!
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Fire Protection & Fire Watch](../web-app/fire-protection)

### Paid Add-On: Workforce Pro (Signed Post Handover Logs, Supervisor Reviews, Tasks & Injury Logs)
- **Value for Security & Facilities:** Replaces paper post binders with signed guard-to-guard **Shift Logs**, enforces **Supervisor Review** on failed facility audits and shift checks, assigns verifiable corrective **Tasks**, automates overtime coverage via **Hiring Assistant**, and documents workplace injuries under **Wellness & Exposures**.
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Shift Logs](../web-app/workforce-pro/shift-logs) · [Supervisor Review](../web-app/workforce-pro/supervisor-review)

### Paid Add-On: Push-to-Talk (PTT) & Resgrid Relay, LMS, ADP & Enterprise SSO
- **Push-to-Talk (PTT) & Resgrid Relay:** Replaces multi-site UHF radio rentals with encrypted cellular PTT channels per client property (plus LTE radio bridging for Rapid Radios / Diga-Talk+). *Guide:* [Voice & Audio](../web-app/voice-audio) · [Relay for Security](../apps/relay/use-cases.md#security-and-facilities).
- **LMS Add-On:** Delivers site-specific post orders, de-escalation courses, and annual guard-card refreshers with signed completion quizzes and verifiable certificates. *Guide:* [LMS Add-On Overview](../web-app/trainings/lms/index.md).
- **Advanced Data Protection (ADP) & Enterprise SSO:** Encrypts sensitive HR/trespass/hospital incident records and integrates Entra ID/Okta SSO & SCIM for enterprise campuses. *Guide:* [Advanced Data Protection](../web-app/data-protection) · [Enterprise SSO](../enterprise/sso-overview).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and valid site geofences.
- [ ] **Group Only** isolation tested with two officer logins from different client sites.
- [ ] Every patrol vehicle and fixed post exists as a Unit with active shift staffing.
- [ ] One test alarm call dispatches the closest patrol unit and logs disposition notes.
- [ ] One patrol checkpoint **Route** is completed end-to-end in the **Unit** app.
- [ ] Guard Card certification enforcement is active on the *Mobile Patrol Officer*, *Unarmed Officer*, and *Armed Officer* roles.
- [ ] One nightly *Security Patrol Log* record is finalized and exported.

Need to troubleshoot missing alerts, offline patrol sync, or GPS drift? Visit the [Troubleshooting Hub](../troubleshooting/overview).
