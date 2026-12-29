---
sidebar_position: 3
title: Career & Combination Fire Department
---

# Empty-to-Live Guide: Career & Combination Fire Department

This step-by-step guide takes a brand-new, empty Resgrid department and builds a complete operational setup for a **career or combination fire department** — covering 24/48, 48/96, or Kelly platoon rotations, multi-station battalions, automatic run-card dispatch, apparatus tablets, Incident Command boards, daily readiness checks, Fire Prevention, NERIS reporting, and optional Paid Add-Ons (Readiness Pro, Workforce Pro, LMS, Incident Back Office, Business Ops, PTT, Enhanced AI, and ADP).

Every relevant feature and add-on has its own section explaining **why it adds operational value to a career/combination fire agency**, **how to configure it**, and where to read the full setup and usage guide.

*(Running an all-volunteer or paid-on-call company without career platoons? Use [Volunteer Fire Department](volunteer-fire-department) instead.)*

---

## How Resgrid Maps to a Career / Combination Fire Department

| Your Fire Department Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Fire Station / Battalion** | **Station & Organizational Groups** (`Groups`) | Holds each station's physical address, first-due geofence, parent battalion, and station captain (Group Admin). |
| **Qualification / Seat Skill** | **Personnel Roles** (`Personnel → Manage Roles`) | Capability-based tags (*Interior Firefighter*, *Driver/Operator*, *Paramedic*, *Company Officer*, *Chief Officer*) used by run cards, permissions, and dispatch-by-role. |
| **Apparatus** | **Units** (`Units`) | Engines, Ladders, Rescues, Battalions, Tenders, and Medics with crew seat roles and apparatus-mounted **Unit** tablets. |
| **A / B / C Platoons** | **Shifts & Shift Rotations** (`Shifts`) | Manages assigned platoon calendars, shift trades, overtime callbacks, and *Use shift for group dispatch* paging. |
| **Box Alarms / Run Cards** | **Run Cards** (`Calls → Run Cards`) | Recommends or auto-dispatches units by station geofence or closest driving ETA, with multi-alarm escalation and move-up coverage. |
| **Fireground Command Board** | **Incident Command (IC) App** | Organizes assigned apparatus into ICS Divisions/Groups, monitors PAR check-in timers, tracks tactical objectives, and logs command transfers. |

---

## Step 1 — Core Department Foundation & Security

### 1.1 Configure Department Settings
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Department Settings showing Organization Type, Time Zone, 24-Hour Time, Disable Auto-Available, and Staffing/Status Reset controls](/img/web-app/department/settings.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Department |
|---|---|---|
| **Organization Type** | *Career Fire* or *Combination Fire* | Tailors Admin Assist module suggestions and workflow templates without locking out any feature. |
| **Time Zone & 24-Hour Time** | Local time zone + **24-Hour On** | Ensures platoon transitions, shift logs, call timestamps, and NERIS exports match CAD time. |
| **Disable Auto-Available** | **On** | Keeps on-scene crews and apparatus from being automatically flipped back to *Available* after 1 hour during extended working fires. |
| **Personnel Staffing Reset** | **Off** (Career) — use Shifts **Staffing automation** instead | Career crews transition automatically via shift schedules instead of a fixed daily reset. *(Combination departments can use Shift Staffing for career crews and a morning reset for volunteer-only stations.)* |
| **Require Password Resets by Email** | **On** | Prevents admins from manually setting or seeing member passwords; sends secure one-time reset links instead. |
| **Default Map Center** | Center of your jurisdiction | Centers Web Mapping, Dispatch, Unit tablets, IC, and Big Board displays on your district. |

### 1.2 Modules, Branding & Admin Assist Setup Wizard
Follow our step-by-step guide: **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)**.
- Open **Department Menu → Admin Assist → Setup Wizard** ([Setup Wizard & Report](../web-app/help-setup)) to track readiness checks from **Setup Report**.
- Turn on your core modules under **Module Settings** (Dispatch, Personnel, Units, Mapping, Shifts, Checklists, Inventory, Protocols, Trainings, Records, Reports) and upload your department logo under **Department Profile**.

![Admin Assist Setup Wizard guiding administrators through Department Profile, Modules, People, Dispatch Essentials, and Verification](/img/web-app/help/setup-wizard.png)

### 1.3 Configure Role-Based Security & Permissions
Follow our step-by-step guide: **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**.

| Permission | Career / Combination Recommendation | Operational Impact |
|---|---|---|
| **Create / Close Calls** | *Department Admins, Dispatchers, & Chief/Company Officers* | Keeps dispatch authoritative while letting officers open field self-dispatches. |
| **Delete Calls** | *Department Admins only* | Preserves complete incident history for NERIS/NFIRS and public records requests. |
| **View Personal Info** | *Department Admins & Officers* | Protects home addresses and personal phone numbers on large rosters. |
| **Dispatch App Login / IC App Login** | *Admins + Dispatcher / Officer Roles* | Keeps your Dispatcher Desk roster limited to actual dispatchers and restricts Command Board edits to officers. |
| **Manage Checklists & Work Orders** | *Admins + Apparatus Officer / Fleet Mechanics* | Delegates daily truck-check review and repair tracking without granting full admin access. |
| **Two-Factor Authentication (2FA)** | Required for all Admins & Dispatchers | Enforced under **Security → Security Policy** to protect personnel and incident records. |

---

## Step 2 — Stations, Battalions, Types, Roles & Custom Statuses

### 2.1 Build Battalions (Organizational Groups) & Firehouses (Station Groups)
Need help with the difference between Resgrid's two group types? Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**.
1. Create **Organizational Groups** for each Battalion or Division first (e.g., *Battalion 1*, *Battalion 2*, *Fire Prevention Bureau*).
2. Create one **Station Group** per firehouse (e.g., *Station 1 - Headquarters*, *Station 2 - Westside*), enter the physical street address, assign its Parent Battalion, and designate each Station Captain as **Group Admin**.
   - **Mutual-aid engines:** Put neighboring districts' stations under one group, for example *Mutual Aid*, and tick **External resources**. They stay off the Dispatch and Big Board overviews but remain available to your run cards. For automatic aid, leave **Use own resources first** off so the closest engine goes; for mutual aid on request, turn it on. See [External & Mutual-Aid Resources](../how-tos/external-resources).
3. Open **Geofence** on every station and draw its first-due box polygon — this drives station-based Run Cards, move-up coverage, and district response analytics.

### 2.2 Configure Types, Priorities, Templates & Capability Roles
Follow **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)** and **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**:
- **Unit Types:** *Engine*, *Ladder / Truck*, *Rescue*, *Medic / Ambulance*, *Tender / Tanker*, *Brush*, *Command / Battalion*, *Utility* (assign a **Unit Class** on each for Run Cards and NERIS).
- **Call Types:** *Structure Fire*, *Vehicle Fire*, *Brush / Wildland Fire*, *Fire Alarm*, *Medical Emergency*, *Vehicle Accident*, *Hazardous Materials*, *Technical Rescue*, *Mutual Aid*, *Public Service*.
- **Call Priorities & Templates:** Set *Emergency* and *Urgent* to Critical Alert tones and *Routine* to quiet tones; create 1-click Call Templates for *Residential Structure Fire*, *Commercial Alarm*, and *Cardiac Arrest*.
- **Personnel Roles vs. Ranks:** Create capability roles (*Chief Officer*, *Company Officer*, *Driver/Operator*, *Interior Firefighter*, *Paramedic*, *EMT*, *Hazmat Tech*, *Tech Rescue*, *Dispatcher*) under **Personnel → Manage Roles**, set display priority order, and upload custom map icons. Put formal ranks (*Fire Chief*, *Battalion Chief*, *Captain*, *Lieutenant*) under **Department Menu → Types → Ranks**.

### 2.3 Configure Custom Statuses with Base Types & Next Statuses
Follow **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**.
Open **Department Menu → Custom Statuses**, load the **Fire** template, and verify every option has an explicit **Meaning (Base Type)** and **Next Statuses** sequence:
- **Personnel Statuses:** *Available* (`Available`), *Responding to Station* (`Responding`), *Responding to Scene* (`Responding`), *On Scene* (`On Scene`), *Returning* (`Returning`), *Not Responding* (`Not Responding`).
- **Personnel Staffing:** *On Shift* (`On Shift`), *Available* (`Available`), *On Call* (`On Call`), *Delayed* (`Delayed`), *Committed* (`Committed`), *Off Duty* (`Unavailable`).
- **Apparatus / Unit Statuses:**
  - *In Quarters* (`In Quarters` — Run Cards measure from station address + in-quarters turnout seconds)
  - *Available* (`Available` — available mobile on the road using live GPS)
  - *Responding* (`Responding`, Destination: *Calls*)
  - *Staging* (`Staging`, Note Optional)
  - *On Scene* (`On Scene`, Next Statuses: *Returning*, *Available*)
  - *Transporting* / *At Hospital* (for cross-staffed Medics — enables hospital destination suggestions & diversion alerts!)
  - *Returning* (`Returning`)
  - *Out of Service* (`Maintenance` or `Unavailable`, Note **Required** — **never** overwritten when a call closes!)

![Custom Statuses page showing personnel, staffing, and apparatus status sets configured with base meanings](/img/web-app/custom-statuses/index.png)

---

## Step 3 — Apparatus, Roster & Five-App Rollout

### 3.1 Create Apparatus with Required Crew Seats & Telematics
Follow **[Adding Units, Unit Types & Crew Roles](../how-tos/units-and-crew-roles)**:
- Create every frontline and reserve apparatus with its Unit Type, Station, and Status Set.
- Add **Unit Roles** (e.g., *Officer*, *Driver/Operator*, *Firefighter 1*, *Firefighter 2* on Engines; *Paramedic*, *EMT* on Medics) and mark *Officer* and *Driver/Operator* **Required** so battalion chiefs immediately spot understaffed trucks.
- Bind fleet **Hardware GPS Trackers** under **Units → Tracking** ([Hardware GPS Tracking](../web-app/unit-tracking)) if your trucks carry OBD/hardwired AVL modems.

### 3.2 Onboard Personnel & Deploy All Five Resgrid Apps
Follow **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)** to invite staff (or bulk-import via [Import & Migration](../web-app/import-and-migration/overview)) and ensure every member verifies their email & mobile contact, then deploy:

1. **Every Firefighter & Paramedic → [Responder](../apps/responder):** Personal phone app for critical alerts, status/staffing, shift calendars, shift trades, shift bids, tasks, checklists, and training.
2. **Every Frontline Apparatus Cab → [Unit](../apps/unit):** Mounted iPad/Android/Windows MDT bound to that truck (**Active Unit**), with **Keep Alive** and **Shared Device** enabled for clean platoon handoffs.
3. **Battalion Chiefs & Command Vehicles → [Incident Command (IC)](../apps/ic):** Drag-and-drop ICS divisions, live PAR accountability timers, incident objectives, tactical command maps, and formal command transfer.
4. **Dispatchers / Duty Officers → [Dispatch](../apps/dispatch):** Multi-panel workstation console for dispatching, Pending/Scheduled queues, Run Cards, hospital availability, and Dispatcher Desk.
5. **Every Station Bay & Day Room → [Big Board](../apps/big-board):** Wall TV showing live Calls, Units (with status timer alerts), Personnel, Shift Roster, and District Map.

![Resgrid Unit cab tablet showing Engine 1 On Scene with 3 of 3 Roles, active Structure Fire call, Check-In timer, and Next Statuses buttons](/img/apps/unit/console.png)

![Resgrid Incident Command board running Oakridge Command with Division Alpha, Ventilation Group, Medical Group, PAR accountability, and Objectives](/img/apps/ic/command-board.png)

---

## Step 4 — Core Operational Features for Career & Combination Fire (Included Free)

### 4.1 Platoon Shifts, Rotations, Time Off, Trades & Shift-Based Dispatch
**Why it matters for Career & Combination Fire:** Waking off-duty platoons at 03:00 burns out career crews fast, while managing shift trades, Kelly days, and station vacancies on spreadsheets leads to overtime errors. Resgrid ties your platoon calendar directly into staffing and dispatch so only the on-duty shift gets paged.

**How to configure it:** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)**:
1. Create A / B / C (or A / B / C / D) **Assigned Shifts** using built-in **24/48**, **48/96**, **Kelly**, or custom rotation patterns ([Rotation Guides](../web-app/shifts-rotation-guides) and [Shift Packs](../web-app/shift-packs)).
2. Turn on **Staffing automation** (**Shifts → Settings → Staffing automation**) so crews transition to *On Shift* at shift change and *Off Duty* at relief while honoring approved [Time Off](../web-app/time-off) and **Trade Ledger** swaps.
3. Under **Department Menu → Dispatch Settings**, turn **Use Shift for Group Dispatch = On** for career stations. *(For combination agencies, keep volunteer-only stations in separate Station Groups or use Signup Shifts for volunteer duty crews.)*
4. Configure [Callbacks & Emergency Recall](callbacks-and-emergency-recall) for all-hands recalls and minimum-staffing callbacks.

*Full setup & usage guide:* [Shifts](../web-app/shifts) · [Rotation Guides](../web-app/shifts-rotation-guides) · [Time Off](../web-app/time-off)

### 4.2 Multi-Alarm Run Cards, Closest-Unit ETA, CAD Import & Dispatcher Desk
**Why it matters for Career & Combination Fire:** Consistent box-alarm and closest-unit recommendations shave seconds off turnout and travel times while automatically recommending move-up cover when stations empty out on working fires.

**How to configure it:** Follow **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**:
1. **Multi-Alarm Run Cards (`Calls → Run Cards → New`):** Build *Structure Fire (Emergency)* Level 1 (`2 Engines, 1 Ladder, 1 Medic/Rescue, 1 Battalion Chief`) and Level 2 (`+1 Engine, +1 Tender/Truck, +Move-up coverage`). Enable **Order by Driving ETA** with *In-Quarters Turnout: 90s* vs. *Mobile Turnout: 30s*, and verify with **Preview / Simulate** before turning on Auto-Dispatch.
2. **Unit Status Timers & PAR Check-In Timers:** Flag *Responding > 8 min* or *At Hospital > 30 min* on Big Board and Dispatch; auto-enable **20-minute PAR** and **45-minute Rehab** timers on *Structure Fire* calls.
3. **CAD Integration & Relay:** Connect county CAD paging via [Call Import](../web-app/call-import) or bridge local CAD/tone-out/VHF radio with [Resgrid Relay](../apps/relay/use-cases.md#fire-departments).
4. **Dispatcher Desk (Free):** If your department staffs an in-house communications desk or answers non-emergency lines, enable [Dispatcher Desk](../web-app/dispatcher-desk) with dispatch-only shifts, minimum coverage rules, and staggered break planning ([Career Fire / EMS Walkthrough](dispatcher-desk-scenarios#career-fire-ems)).

![Calls Dashboard showing live Apparatus Statuses, MapLibre street map with district pins, and Pending Calls queue](/img/web-app/dispatch/calls-dashboard.png)

![Resgrid Dispatch Console on a workstation showing Active Calls, Units, district Map, Activity Log, Personnel, Notes, and live stats](/img/apps/dispatch/console.png)

*Full setup & usage guide:* [Run Cards](../web-app/run-cards) · [Dispatch & Calls](../web-app/dispatch-calls) · [Dispatcher Desk](../web-app/dispatcher-desk)

### 4.3 Mapping, Hydrants, Pre-Plans, Indoor Maps & Destination Hospitals
**Why it matters for Career & Combination Fire:** Knowing the exact hydrant flow class, Knox Box location, standpipe risers, hazmat storage, and whether the closest trauma center is on diversion before arriving on scene improves crew safety and NFPA 1710 outcomes.

**How to configure it:**
1. **Hydrants (`Records → Hydrants` & `Mapping → Manage POIs`):** Import municipal hydrants with NFPA 291 flow classes and track out-of-service hydrants directly on cab maps.
2. **Target-Hazard Pre-Plans & Indoor Maps (`Records → Occupancies` & `Mapping → Custom Maps`):** Build commercial occupancy profiles with hazardous materials flags, sprinkler/FDC locations, and uploaded building floorplans ([Custom & Indoor Maps](../web-app/custom-maps)).
3. **Hospital Destinations (`Mapping → Destinations`):** For fire-based EMS agencies, mark area hospitals as Destination POIs with *Trauma Center*, *Cath Lab*, and *Stroke Center* capabilities so Medics see live diversion badges when tapping *Transporting*.
4. **What each map shows (`Mapping → Layers`):** Under **Layers on call maps**, set **Hydrants** and water mains to **Hide** and first-due areas to **Show**, so a call's pin is easy to place. Keep hydrants on in the cab and off on the day-room display. See [Clear a crowded map](../how-tos/map-layer-visibility).

*Full setup & usage guide:* [Mapping](../web-app/mapping) · [Custom Maps](../web-app/custom-maps) · [Destinations](../web-app/destinations)

### 4.4 Records (RMS), NERIS Reporting, Fire Prevention & NFPA 1710 Analytics
**Why it matters for Career & Combination Fire:** Replaces disconnected spreadsheets and legacy NFIRS software with one unified, officer-reviewed RMS covering incident reports, NERIS federal reporting, fire marshal inspections, permits, investigations, public records requests, and response-time percentile dashboards.

**How to configure it:**
1. Open **Left Menu → Records → Activate** and choose the **Review Required** preset so Company Officers and Battalion Chiefs review and approve run reports before finalization.
2. Configure **NERIS Incident Reports** (`Records → Incident Reports → Settings`) with your FDID and Call Type crosswalk.
3. Enable **Fire Prevention** modules as needed: [Occupancies](../web-app/records/occupancies), [Inspections](../web-app/records/inspections), [Permits & Plan Review](../web-app/records/permits), [Investigations](../web-app/records/investigations), [Hydrants](../web-app/records/hydrants), and [Community Risk Reduction](../web-app/records/community-risk-reduction).
4. Set NFPA 1710 turnout (`80s` fire / `60s` EMS) and travel (`240s`) benchmarks under [Records Analytics](../web-app/records/analytics), and use [Legal Holds & Disclosures](../web-app/records/legal-holds-and-disclosures) for FOIA / public records compliance.

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [NERIS Incident Reports](../web-app/records/incident-reports) · [Records Analytics](../web-app/records/analytics)

### 4.5 Daily Apparatus Checklists, Station Inventory, Certifications & Deployment Finance
**Why it matters for Career & Combination Fire:** Guarantees every shift starts with documented truck, SCBA, and narcotics inspections, tracks expiring EMS meds and serialized gear, enforces state licenses and NFPA tests, and records mutual-aid strike-team hours cleanly.

**How to configure it:**
1. **Checklists (`Left Menu → Checklists`):** Schedule *Daily Apparatus Check* (each shift, critical failures on brakes/pump/SCBA), *SCBA Weekly* (witness required), and *Station Monthly*.
2. **Inventory (`Left Menu → Inventory`):** Track EMS supplies with lot/expiry dates, narcotics with two-person witness custody, and serialized SCBA packs, TICs, hoses, and radios issued to units/members.
3. **Certifications (Free — `Business Ops → Certifications`):** Enforce *FF1/FF2*, *Driver/Operator*, *Paramedic/EMT*, and *NFPA 1911 Annual Pump & Aerial Tests* (start in *Warn Only*, then move to *Enforce*).
4. **Deployment Finance (Free — `Business Ops → Deployments`):** Track mutual-aid strike teams, daily crew time reports, mileage/fuel usage, and external resource orders directly from Responder and Unit apps.

*Full setup & usage guide:* [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Certifications](../web-app/business-ops/certifications) · [Deployment Finance](../web-app/business-ops/deployment-finance)

### 4.6 Announcements, Bay Alert Screens & Turnout Times
**Why it matters:** Three platoons never stand in the same room, and a cross-staffed or call-back unit has a different turnout time from an engine with four people in quarters.

- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Give a cross-staffed ladder or a call-back tanker its own **In Quarters** status with a longer time, for example *Cross-staffed* `150`. Leave the option empty on normal statuses, so that they keep the department's in-quarters time.
- **[New calls full screen](../apps/big-board#call-alerts):** On each bay display pick **that** station and leave **Only calls that dispatch this station** on, so that Station 3 is not woken for a call of Station 1.
- **[Announcements](../web-app/announcements):** Publish *Hydrants on Elm Street out of service* for the groups whose first-due area it is. The lists **Closed** and **Not closed yet** show the battalion chief which crews have seen it at shift change.

---

## Step 5 — Optional Paid Add-Ons Valuable for Career & Combination Fire

Every add-on below is optional and managed by your Managing Member under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Readiness Pro (Fleet Work Orders, Meter PM & Fire Protection)
- **Value for Career & Combination Fire:** Eliminates missed apparatus defects between shifts. Critical failures on daily truck checks automatically generate tracked fleet **Work Orders**, alert mechanics, and place defective rigs **Out of Service**. Also runs automated odometer/engine-hour preventive maintenance (oil every 250 engine hours, annual NFPA 1911 pump/aerial tests) and equips your Fire Prevention Bureau with **Fire Protection** impairment tracking and NFPA 51B hot-work fire watches.
- **How to configure it:** Enable Readiness Pro under **Subscription & Billing**, link checklist failure policies to **Work Orders**, enter meter-based PM intervals under **Equipment Service**, and configure **Fire Protection** watch types if your prevention bureau oversees commercial impairments.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service) · [Fire Protection](../web-app/fire-protection)

### Paid Add-On: Workforce Pro (Hiring Assistant, Shift Bids, Shift Logs, Supervisor Review, Tasks & Wellness)
- **Value for Career & Combination Fire:** Built directly for unionized and multi-shift career fire departments:
  - **Hiring Assistant:** Automates fair overtime callback ranking lists (low-hours, seniority, rotation, forced-hire tracking) with full audit trails — eliminating hours of phone-tree disputes.
  - **Shift & Vacation Bids:** Runs annual shift, station, and vacation selection rounds by seniority right inside Responder.
  - **Supervisor Review:** Gives Battalion Chiefs and Captains a dedicated **My Reviews** inbox to sign off on daily apparatus and narcotics checks (with correction runs).
  - **Shift Logs:** Replaces station paper pass-down binders with structured per-station daily logs and signed shift-change handovers.
  - **Tasks & Labor Analytics:** Assigns verifiable station/bureau follow-up tasks and charts overtime/staffing metrics.
  - **Wellness & Exposures:** Tracks firefighter carcinogen, smoke, hazmat, and bloodborne exposure records, duty-status injuries, medical clearance, and OSHA logs (critical for presumptive cancer documentation!).
- **How to configure it:** Purchase 25-seat packs under **Subscription & Billing → Workforce Pro** and assign seats under **Personnel → Manage Workforce Pro Seats** (assign to officers/supervisors managing reviews/logs/tasks and to all firefighters whose exposures you track).
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Hiring Assistant](../web-app/workforce-pro/hiring-assistant) · [Shift Bids](../web-app/workforce-pro/shift-bids) · [Shift Logs](../web-app/workforce-pro/shift-logs) · [Supervisor Review](../web-app/workforce-pro/supervisor-review) · [Wellness & Exposures](/web-app/personnel/my-exposures)

![Workforce Pro Hiring Assistant ranking lists showing automated overtime callback rotations](/img/web-app/workforce-pro/hiring-lists.png)

### Paid Add-On: LMS Add-On (ISO FSRS, NREMT NCCP, Classes & Task Books)
- **Value for Career & Combination Fire:** Proves **ISO FSRS** annual training compliance (company drills, facility drills, driver/operator, officer, hazmat) and **NREMT NCCP** EMS recertification hours in one click. Lets training officers run multi-company drill **Classes** with QR attendance check-in, host internal training videos, manage probationary firefighter/driver/officer **Skill Sheets & Task Books**, and import SCORM/cmi5 courses.
- **How to configure it:** Purchase LMS seat packs under **Subscription & Billing → LMS**, assign seats to members, set up annual **Programs & Requirements**, and map training hours to certification renewals.
- **Full setup & usage guide:** [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Classes](../web-app/trainings/classes) · [Skills & Task Books](../web-app/trainings/skills-and-task-books) · [ISO & NCCP Reports](/web-app/trainings/hours-report)

### Paid Add-On: Incident Back Office (Extended Multi-Period Command, Logistics & Finance)
- **Value for Career & Combination Fire:** When a major warehouse fire, urban-interface wildfire, or severe storm stretches beyond a single shift into a multi-day incident with mutual-aid strike teams, **Incident Back Office** adds full NIMS/ICS **Planning, Logistics, and Finance/Admin** desks (ICS 211 check-in, operational periods, lodging/feeding, resource requests, procurement, FEMA cost tracking, and demobilization) without cluttering everyday 911 dispatch.
- **How to configure it:** Activate Incident Back Office under **Subscription & Billing**, seed standard NIMS positions under **Incident Back Office → Positions**, and open an incident linked directly to your active Dispatch Call when a major incident escalates.
- **Full setup & usage guide:** [Incident Back Office Overview](../web-app/incident-back-office/overview)

### Paid Add-On: Business Ops (Cal OES MARS, Mutual-Aid Cost Recovery, Standby Bids & Invoicing)
- **Value for Career & Combination Fire:** Recovers tens of thousands of dollars per season on state/federal wildland deployments (**Cal OES MARS** F-42 filings for California agencies, EMAC/state reimbursement packets elsewhere), bills commercial event standbys and fire-marshal permit fees with Stripe online payments, and calculates true apparatus/overtime cost per incident under **Field Costing**.
- **How to configure it:** Activate Business Ops under **Subscription & Billing**, enter agency billing details under **Invoicing → Settings**, configure your **Cal OES MARS** agency/equipment rates (or standard **Rate Schedules**), and generate invoices directly from approved deployment time reports.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Cal OES MARS](../web-app/business-ops/cal-oes-mars) · [Invoicing](../web-app/business-ops/invoicing) · [Field Costing](../web-app/business-ops/field-costing)

### Paid Add-On: Push-to-Talk (PTT), Enhanced AI, Advanced Data Protection (ADP) & Enterprise SSO
- **Push-to-Talk (PTT):** Encrypted cellular/Wi-Fi voice channels for administrative, battalion, or mutual-aid talkgroups — plus VHF/UHF/P25 radio bridging via [Resgrid Relay](../apps/relay/radio-bridge). *Guide:* [Voice & Audio](../web-app/voice-audio).
- **Enhanced AI:** Plain-English **Assistant** for officers, AI **Protocol Knowledge Answers & Flashcards**, AI training course drafting, and AI CAD/intake triage. *Guide:* [Chat & Assistant](../web-app/chat) · [Knowledge Answers](../web-app/protocols/knowledge-answers).
- **Advanced Data Protection (ADP):** Encrypts a [defined set of fields](../web-app/data-protection#what-is-protected--and-what-is-not) with department-owned keys — call details and notes, Records narratives and restricted fields, member sensitive data, and wellness and health record details — with step-up verification and an audit of every protected read; operational metadata stays plaintext. It supports, but does not replace, a HIPAA compliance program for fire-based EMS. *Guide:* [Advanced Data Protection](../web-app/data-protection).
- **Enterprise Plan (SSO & SCIM):** Connects your municipal **Microsoft Entra ID** or **Okta** directory so new hires and retirees sync automatically into Resgrid. *Guide:* [Enterprise SSO & SCIM](../enterprise/sso-overview).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero failing checks (valid map center, all status meanings set, 2FA enforced for admins).
- [ ] Every frontline truck has required crew roles and a mounted **Unit** tablet bound to that apparatus.
- [ ] **Big Board** is running in every station bay with **Keep Alive** enabled.
- [ ] A test Structure Fire call triggers the expected **Run Card**, alerts only on-shift career personnel (plus volunteer groups if combination), and opens cleanly on the Chief's **Incident Command (IC)** tablet.
- [ ] Closing a test call while a reserve truck is *Out of Service* leaves that truck *Out of Service*.
- [ ] Daily apparatus checklist runs end-to-end and generates a work order (or corrective task) on a simulated failure.
- [ ] One **NERIS / Run Record** is drafted, reviewed by an officer, and finalized.

Hit a snag during rollout? See the [Troubleshooting Hub](../troubleshooting/overview).
