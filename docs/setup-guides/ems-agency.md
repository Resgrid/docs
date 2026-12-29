---
sidebar_position: 5
title: 911 EMS Agency
---

# Empty-to-Live Guide: 911 EMS Agency

This step-by-step guide takes an empty Resgrid department and builds a complete operational configuration for a **municipal 911 EMS agency, county third-service ambulance district, community paramedicine program, or fire-based EMS division** — focusing on high-tempo closest-unit dispatch, hospital diversion & specialty capability routing, narcotics/medication compliance, clinical QA, crew accountability, and patient-data protection.

Every relevant core module and optional **Paid Add-On** has its own section explaining **why it matters for a 911 EMS agency**, **how to configure it**, and where to read the full setup and usage guide.

*(Operating a private interfacility transport, dialysis, or wheelchair company? Use [Private EMS & Interfacility Transport](private-ems-transport) instead.)*

:::caution Patient Care Records (ePCR) & HIPAA
Resgrid is a CAD, resource status, logistics, and operational compliance platform — **not** an ePCR. Keep patient clinical charts in your ePCR system. If dispatch notes, contacts, or operational records will include patient identifiers, enroll in [Advanced Data Protection](../web-app/data-protection) as part of your HIPAA compliance program.
:::

---

## How Resgrid Maps to a 911 EMS Agency

| Your EMS Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Station / Posting Hub** | **Station Group** (`Groups`) | Stores base/post street address and response geofence for closest-unit selection and System Status Management (SSM) coverage. |
| **Medic / Ambulance / Supervisor** | **Unit** (`Units`) | Tracks ALS/BLS ambulances, quick-response vehicles, and shift supervisors with required crew seats and live GPS/AVL. |
| **911 Dispatch / MPDS Determinant** | **Call** + **Call Priorities** (`Calls`, `Types`) | Routes Echo/Delta/Charlie/Bravo/Alpha dispatches with priority-specific alert tones and Critical Alerts. |
| **Receiving Hospital / Trauma Center** | **Destination POI** (`Mapping → Destinations`) | Tracks *Trauma Center*, *Cath Lab*, *Stroke Center*, *Burn Center*, and live *Open / Limited / Diversion* status. |
| **Shift Rig Check & Narcotics Count** | **Checklists** + **Inventory** | Enforces start-of-shift vehicle checks, two-person witnessed controlled-substance counts, and expiring medication alerts. |
| **Cab MDC / Dispatch Console** | **Unit App** + **Dispatch App** | Gives crews one-tap transport statuses with automatic hospital suggestions, and gives dispatchers live chute/wall-time alerts. |

---

## Step 1 — Core Department Foundation & Dispatch Automation

### 1.1 Configure Department Settings
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Department Settings showing Time Zone, 24-Hour Time, Disable Auto-Available, and Staffing/Status Reset controls](/img/web-app/department/settings.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Agency |
|---|---|---|
| **Organization Type** | *EMS* (or *Community Paramedicine and Mobile Integrated Health*) | Sets EMS-tailored suggestions in Admin Assist and workflow templates. |
| **Time Zone & 24-Hour Time** | Local zone + **24-Hour On** | Aligns ePCR times, dispatch timestamps, and QA reviews with military time. |
| **Disable Auto-Available** | **On** | Prevents long rural transports or hospital wall-times from flipping a busy crew back to *Available* after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Shift schedules govern crew staffing so 12-hour/24-hour night shifts are never overwritten. |
| **Require Password Resets by Email** | **On** | Ensures administrators never view or type member passwords (HIPAA audit best practice). |
| **Default Map Center** | Center of primary service area | Centers Dispatch, Unit MDCs, Responder, and Big Board maps automatically. |

### 1.2 Configure Call & Dispatch Automation
Open **Department Menu → Dispatch Settings** (see **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**):

| Setting | Recommended Value | Operational Impact |
|---|---|---|
| **Use Shift for Group Dispatch** | **On** | Pages only the on-shift crew at a station rather than waking off-duty medics. |
| **Default Call Statuses** | Dispatched → *Responding*; Released → *Available* | Automatically puts cleared units back in service while leaving *Out of Service* units untouched. |
| **Close Call When Last Unit Clears** | **On** | Automatically closes a 911 call once the last ambulance working it reports a back-in-service status (*Available*, *In Quarters*) **or an out-of-service status** (*Unavailable*, *Maintenance*); never while an incident command is active ([conditions](../web-app/dispatch-calls#closing-a-call-automatically)). Leave **Off** if taking the last ambulance out of service should keep the call open. |
| **Unit Status Timers** | *Responding* warn 2 min / alert 4 min; *At Hospital* warn 20 min / alert 30 min | Flags overdue chute times and hospital turnaround delays in amber/red on **Dispatch** and **Big Board**. |
| **Rest Period** | `10` minutes | Prevents closest-unit auto-dispatch from hitting an ambulance the second it clears before crew finishes decon/restock. |
| **Transport Destination Checks** | **On** | Prompts crews for a brief reason if they divert to a different hospital than assigned. |

### 1.3 Modules & Role-Based Security
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)** and **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- Keep Dispatch, Personnel, Units, Mapping, Shifts, Checklists, Inventory, Protocols, Trainings, Records, and Reports **On**.
- Set **Create/Close Calls** to *Admins, Dispatchers & Supervisors*; **Delete Calls** to *Department Admins only*; **View Personal Info** to *Admins & Supervisors*; **Dispatch App Login** to *Dispatcher & Supervisor roles*; require **2FA** under **Security Policy**.

---

## Step 2 — Stations, Roles, Types, Transport Statuses & Fleet

### 2.1 Build Stations, Divisions & Clinical Capability Roles
Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)** and **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**:
1. Create **Organizational Groups** for operational districts (*North District*, *South District*, *Community Paramedicine*).
2. Create **Station Groups** for every ambulance station and dynamic SSM posting hub with physical street addresses and response geofences.
   - **Private contractors or neighboring services in your system?** Give them their own group and tick **External resources**. Dispatch and Big Board then count only your own ambulances, while run cards can still propose theirs. Leave **Use own resources first** off where the closest ambulance goes by agreement, and turn it on where the contractor bills per call. See [External & Mutual-Aid Resources](../how-tos/external-resources).
3. Create clinical **Roles** (*Medical Director*, *Field Supervisor*, *Paramedic*, *AEMT*, *EMT-Basic*, *FTO*, *Community Paramedic*, *Dispatcher*), set icon display order, and upload role map icons so Supervisors and Paramedics stand out immediately.

### 2.2 Configure EMS Types, MPDS Priorities & Templates
Follow **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**:
- **Unit Types:** *ALS Ambulance*, *BLS Ambulance*, *Quick Response / Fly Car*, *Field Supervisor*, *Bariatric*, *Community Paramedic* (set **Unit Class** on each).
- **Call Types:** *Cardiac Arrest*, *Chest Pain / STEMI*, *Stroke*, *Respiratory*, *Trauma*, *Overdose*, *OB / Childbirth*, *Behavioral*, *Assault*, *Fall / Lift Assist*, *MVC*, *Standby / Event*, *Mutual Aid*.
- **Call Priorities:** Configure MPDS tiers (*Echo*, *Delta*, *Charlie*, *Bravo*, *Alpha*, *Omega*) or *Emergency / Urgent / Priority / Routine*, assigning loud Critical Alert tones to Echo/Delta.
- **Call Note Templates:** Add 1-click clinical milestone notes (*Patient contact*, *12-lead ECG acquired*, *STEMI alert called*, *ROSC achieved*, *Transfer of care complete*).

### 2.3 Configure Transport Custom Statuses with Base Types
Follow **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**. Load the **EMS** template and verify every option's **Meaning (Base Type)** and **Next Statuses** flow:

| Button Label | Meaning (Base Type) | Destination | System Impact |
|---|---|---|---|
| **In Quarters** | **In Quarters** | None | Available at base; closest-unit ETA adds in-quarters turnout seconds. |
| **Available** | **Available** | None | Available on the road / posting; closest-unit ETA uses live GPS + mobile turnout seconds. |
| **Responding** | **Responding** | Calls | Marks active response; stops chute-time alert timer. |
| **On Scene** | **On Scene** | Calls | Stamps arrival time; Next Statuses offer *Transporting* and *Available*. |
| **Transporting** | **Transporting** | **POIs** | Opens ranked hospital list with capabilities (*Cath Lab*, *Stroke Center*) and Diversion warnings! |
| **At Hospital** | **At Hospital** | **POIs** | Starts hospital wall-time timer on Dispatch & Big Board. |
| **Returning** | **Returning** | None | Keeps unit busy while returning/restocking (excluded from closest-unit dispatch). |
| **Out of Service** | **Maintenance** | Note **Required** | Never overwritten to Available when calls close. |

### 2.4 Add Ambulances, Crew Seats, Trackers & Roll Out All Five Apps
Follow **[Adding Units, Unit Types & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Create every ambulance with two required roles (**Driver/EMT** and **Attendant/Paramedic**); bind hardware AVL trackers under **Units → Tracking** ([Hardware GPS Tracking](../web-app/unit-tracking)) if installed.
- Invite staff, verify email & phone contacts, and roll out:
  - **Every Ambulance Cab → [Unit App](../apps/unit):** Bound to that ambulance (**Shared Device** + **Keep Alive**). Crews assign shift seats, tap through transport statuses with hospital suggestions, and submit narcotics/rig checks.
  - **Dispatch Center → [Dispatch App](../apps/dispatch):** Multi-panel dispatch console with Closest-Unit Run Cards, hospital availability controls, Unit Status Timers, and Dispatcher Desk.
  - **Every Clinician → [Responder App](../apps/responder):** Shift schedules, shift trades, open-shift signups, critical alerts, protocols, and training courses.
  - **Field Supervisor / MCI Command → [Incident Command (IC)](../apps/ic):** Triage/Treatment/Transport divisions, PAR timers, and live hospital diversion updates directly from POI details.
  - **Operations Wall → [Big Board](../apps/big-board):** Live unit posting map and Unit Alerts widget highlighting chute-time and wall-time warnings.
    - *Keep the posting map clear:* under **Configure Dashboard → Map**, leave **Hospitals** on and switch off point-of-interest types your supervisors do not post by, such as nursing homes. See [Clear a crowded map](../how-tos/map-layer-visibility).

![Resgrid Unit app map screen showing live district map, ambulance status sidebar, active call, and Check-In timer](/img/apps/unit/map.png)

---

## Step 3 — Core Operational Features for 911 EMS (Included Free)

### 3.1 Receiving Hospitals, Specialty Capabilities & Diversion Routing
**Why it matters for 911 EMS:** Routing a STEMI, acute stroke, or Level-1 trauma patient to the wrong ER costs golden-hour survival minutes. Centralizing hospital capabilities and live diversion alerts ensures dispatchers and medics share one real-time truth.

**How to configure it:**
1. Under **Mapping → Manage POIs → Capabilities**, add *Trauma Center*, *Cath Lab*, *Stroke Center*, *Burn Center*, *Pediatric ED*, and *Helipad*.
2. Create a **Hospitals** POI type with **Is Destination** enabled and map every regional receiving facility with its capabilities.
3. Under **Destination Rules**, map *Chest Pain / STEMI* → requires **Cath Lab**; *Stroke* → requires **Stroke Center**; *Trauma* → requires **Trauma Center** (**Suggest destinations** or **Suggest and fill in**).

![Resgrid Dispatch Destinations screen showing hospital availability badges, Cath Lab diversion warning, and capability filters](/img/apps/dispatch/destinations.png)

*Full setup & usage guide:* [Destinations](../web-app/destinations)

### 3.2 Closest-Unit Run Cards, CAD Import, Check-In Timers & Dispatcher Desk
**Why it matters for 911 EMS:** High-volume 911 systems live on seconds saved. Driving-ETA run cards pick the fastest-arriving staffed unit (accounting for highway access and posting zones), while scene-safety check-in timers protect medics on behavioral/assault calls.

**How to configure it:**
1. **Closest-Unit Run Cards (`Calls → Run Cards`):** Enable **Order by Driving ETA**, **Minimum Staffing: Fully Staffed**, **In-Quarters Turnout: 120s**, and **Mobile Turnout: 30s** (*ALS Emergency* = 1 ALS Ambulance; *MCI Level 2* = +2 ALS + 1 Field Supervisor).
2. **Scene-Safety Check-In Timers (`Department Menu → Call Settings → Check-In Timers`):** Auto-enable a **10-minute welfare check-in timer** on *Behavioral*, *Overdose*, and *Assault* calls so dispatch checks on crews automatically.
3. **CAD Import & Relay:** Connect county 911 CAD emails via [Call Import](../web-app/call-import) or bridge radio/tone-out/SMTP with [Resgrid Relay](../apps/relay/use-cases.md#ems-agencies).
4. **Dispatcher Desk (Free):** If dispatching in-house, run [Dispatcher Desk](../web-app/dispatcher-desk) on 24/7 dispatch-only shifts with minimum coverage and staggered breaks ([Career Fire / EMS Walkthrough](dispatcher-desk-scenarios#career-fire-ems)).

![Resgrid Dispatch Console displaying live Active Calls, Units, District Map, Activity Log, and Personnel](/img/apps/dispatch/console.png)

*Full setup & usage guide:* [Run Cards](../web-app/run-cards) · [Check-In Timers](../web-app/call-checkin-timers) · [Dispatcher Desk](../web-app/dispatcher-desk)

### 3.3 12h/24h Shifts, Peak-Demand Coverage & Callbacks
**Why it matters for 911 EMS:** Aligning ambulance staffing with daytime call peaks while managing 12h/24h rotations, sick calls, and trades prevents uncovered zones and late shift reliefs.

**How to configure it:** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)**:
- Build 12-hour or 24-hour **Assigned Shifts** plus **Peak-Demand Swing Shifts** (e.g., `10:00–22:00`), turn on **Staffing automation**, and configure [Callbacks & Emergency Recall](callbacks-and-emergency-recall) for sudden sick calls or MCI surge recall.

*Full setup & usage guide:* [Shifts](../web-app/shifts) · [Rotation Guides](../web-app/shifts-rotation-guides) · [Time Off](../web-app/time-off)

### 3.4 Controlled-Substance Witness Checks, Expiring Meds, Protocols & Licenses
**Why it matters for 911 EMS:** DEA compliance, state ambulance inspections, and medical director oversight depend on airtight narcotics chain-of-custody, zero expired drugs on rigs, up-to-date field protocols, and zero lapsed paramedic licenses.

**How to configure it:**
1. **Checklists (`Left Menu → Checklists`):** Schedule *Ambulance Start-of-Shift* (O2, cardiac monitor self-test, stretcher lock, suction) and *Controlled Substance Count* (**Witness Required**, photo on seal mismatch).
2. **Inventory (`Left Menu → Inventory`):** Track medications/IVs with **Lot Numbers + Expiration Dates** and weekly expiry alerts; flag narcotics as **Controlled Substances** (enforcing two-person witness logs); track cardiac monitors, ventilators, and powered stretchers as **Serialized Assets**.
3. **Clinical Protocols (`Left Menu → Protocols`):** Publish standing orders (*STEMI*, *Stroke*, *Pediatric Resuscitation*, *Opioid Overdose*) linked by Call Type so medics open them offline in Responder and Unit.
4. **License Enforcement (Free — `Business Ops → Certifications`):** Require *State Paramedic License*, *NREMT*, *BLS*, *ACLS*, and *PALS* on the *Paramedic* role and *Ambulance State Permit* on units with **Enforce (0-day grace)**.

*Full setup & usage guide:* [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Protocols](../web-app/protocols/) · [Certifications](../web-app/business-ops/certifications)

### 3.5 Operational QA, Records & Response-Time Analytics
**Why it matters for 911 EMS:** Medical directors and county contract monitors demand 90th-percentile response-time compliance (turnout, travel, total response) and documented clinical QA reviews.

**How to configure it:**
1. Activate **Records** (`Left Menu → Records`) with the **Review Required** preset for operational incident & supervisor reports.
2. Build a monthly *Run Report QA* scoring rubric under [Quality Review](../web-app/records/quality-review).
3. Configure 90th-percentile chute and travel benchmarks under [Records Analytics](../web-app/records/analytics) and manage subpoena/FOIA compliance with [Legal Holds & Disclosures](../web-app/records/legal-holds-and-disclosures).

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [Quality Review](../web-app/records/quality-review) · [Analytics](../web-app/records/analytics)

### 3.6 Announcements, Station Screens & Posting Turnout Times
**Why it matters:** A unit at a street post rolls at once, a crew asleep in quarters does not, and a crew that misses a hospital diversion drives to the wrong door.

- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** The department has one time for units in quarters and one for units on the road. Override it only for exceptions, for example *Station, night crew* `120` or *Posting, engine running* `15`.
- **[Announcements](../web-app/announcements):** Publish *Lakeside ED: new ambulance entrance from Monday* for your ambulance unit types. Record the diversion itself on the hospital under **Destinations**, because crews are warned there while transporting.
- **[New calls full screen](../apps/big-board#call-alerts):** In stations, pick the station on the display. In the communications center leave it on **No station**, so that every new call comes up.

---

## Step 4 — Optional Paid Add-Ons Valuable for 911 EMS Agencies

Manage these optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Advanced Data Protection (ADP) — *Strongly Recommended for HIPAA*
- **Value for 911 EMS:** Encrypts a defined set of fields with your department's own keys — call names, natures, notes and addresses, call attachments, contacts, Records narratives and restricted fields, and wellness and health record details — reveals them only after step-up verification, and audits every read of a protected value. Call numbers, priorities, statuses, timestamps and unit names stay plaintext, so never put patient identifiers in those. Review the [protection scope](../web-app/data-protection#what-is-protected--and-what-is-not) before entering patient identifiers; ADP supports, but does not replace, your agency's own HIPAA compliance program.
- **How to configure it:** The managing member purchases ADP under **Subscription & Billing** and completes the **Enrollment Wizard** (acknowledgements, preflight checks, and an overnight migration window). Once active, the fields above are protected automatically.
- **Full setup & usage guide:** [Advanced Data Protection](../web-app/data-protection) · [Protected Workflows](../web-app/protected-workflows)

### Paid Add-On: Readiness Pro (Fleet Work Orders & Biomed Equipment Service)
- **Value for 911 EMS:** Converts failed start-of-shift ambulance checks into tracked mechanic **Work Orders**, automatically pulls unsafe rigs **Out of Service**, and schedules recurring preventive maintenance for cardiac monitors, ventilators, powered stretchers, and ambulance mileage intervals.
- **How to configure it:** Enable Readiness Pro under **Subscription & Billing**, turn on *Create a work order on failure* on rig checklists, and set annual/mileage service schedules under **Equipment Service**.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

### Paid Add-On: Workforce Pro (Supervisor Review, Shift Logs, Hiring Assistant, Shift Bids & Bloodborne Exposures)
- **Value for 911 EMS:** Gives Field Supervisors a signed **Supervisor Review** workflow for narcotics counts and rig checks, replaces paper station pass-downs with **Shift Logs**, automates fair overtime callbacks (**Hiring Assistant**) and annual **Shift Bids**, and maintains confidential OSHA needlestick/bloodborne pathogen exposure cases and medical clearance under **Wellness & Exposures**.
- **How to configure it:** Purchase Workforce Pro seat packs under **Subscription & Billing → Workforce Pro** and assign seats to supervisors and all field clinicians.
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Supervisor Review](../web-app/workforce-pro/supervisor-review) · [Shift Logs](../web-app/workforce-pro/shift-logs) · [Hiring Assistant](../web-app/workforce-pro/hiring-assistant) · [Wellness & Exposures](/web-app/personnel/my-exposures)

### Paid Add-On: LMS Add-On (NREMT NCCP Compliance, Clinical Courses & FTO Task Books)
- **Value for 911 EMS:** Tracks **NREMT NCCP** National, Local, and Individual continuing education hours automatically, rolls out new medical director protocol updates with mandatory graded quizzes, and digitizes new-hire **FTO Skill Sheets & Task Books** with QR class check-in.
- **How to configure it:** Purchase LMS seat packs under **Subscription & Billing → LMS**, link CE courses to certification credit mappings, and publish FTO evaluation sheets under **Trainings → Skills**.
- **Full setup & usage guide:** [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Skills & Task Books](../web-app/trainings/skills-and-task-books) · [NREMT NCCP Reports](/web-app/trainings/hours-report)

### Paid Add-On: Business Ops (Special Event Standby Billing & Mutual-Aid Cost Recovery)
- **Value for 911 EMS:** Even tax-funded 911 EMS districts regularly provide dedicated ambulances for high-school football games, concerts, marathons, and state disaster strike teams. **Business Ops** quotes standbys via **Bids**, staffs them with license-checked crews via the **Deployment Wizard**, invoices promoters/municipalities with Stripe online payments, and tracks true overtime/unit cost under **Field Costing**.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Bids & Deployment Wizard](../web-app/business-ops/bids-and-deployment-wizard) · [Invoicing](../web-app/business-ops/invoicing)

### Paid Add-On: Push-to-Talk (PTT), Enhanced AI & Enterprise SSO/SCIM
- **Push-to-Talk (PTT):** Encrypted supervisor/command/tactical voice channels over LTE/Wi-Fi plus VHF/UHF/P25 radio bridging via [Resgrid Relay](../apps/relay/radio-bridge). *Guide:* [Voice & Audio](../web-app/voice-audio).
- **Enhanced AI:** Lets paramedics query medical protocols in plain English (**Knowledge Answers**), study medication dosages with **AI Flashcards**, and use AI intake triage on non-emergency/community paramedicine lines. *Guide:* [Knowledge Answers](../web-app/protocols/knowledge-answers) · [Protocol Flashcards](../web-app/protocols/flashcards-and-practice).
- **Enterprise Plan (SSO & SCIM):** Connects county/city Microsoft Entra ID or Okta for automatic user provisioning and single sign-on. *Guide:* [Enterprise SSO & SCIM](../enterprise/sso-overview).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and valid map coordinates.
- [ ] **Disable Auto-Available** is **On** and every ambulance has two required crew roles.
- [ ] All receiving hospitals are entered as Destination POIs with accurate capabilities and rules.
- [ ] A test *Chest Pain* call recommends the closest available ALS unit and suggests an open Cath Lab hospital on the Unit tablet.
- [ ] Putting one hospital on **Diversion** immediately removes it from top suggestions and displays the Diversion badge in **Unit** and **Dispatch**.
- [ ] One **Controlled Substance Count** is completed with two-person witness attestation.
- [ ] State license enforcement is verified on Paramedic/EMT roles, and [Advanced Data Protection](../web-app/data-protection) decision is documented.

Need help diagnosing alert sounds, wall-time timers, or GPS pins? Visit the [Troubleshooting Hub](../troubleshooting/overview).
