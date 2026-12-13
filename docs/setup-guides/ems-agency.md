---
sidebar_position: 5
title: 911 EMS Agency
---

# Empty-to-Live Guide: 911 EMS Agency

This step-by-step guide takes an empty Resgrid department and builds a complete operational configuration for a **municipal 911 EMS agency, county third-service ambulance district, or fire-based EMS division** — focusing on high-tempo closest-unit dispatch, hospital diversion & capability routing, narcotics/medication compliance, crew accountability, and patient-data protection.

*(Operating a private interfacility transport, dialysis, or wheelchair company? Use [Private EMS & Interfacility Transport](private-ems-transport) instead.)*

:::caution Patient Care Records (ePCR) & HIPAA
Resgrid is a CAD, resource status, logistics, and operational compliance platform — **not** an ePCR. Keep patient clinical charts in your ePCR system. If dispatch notes, contacts, or operational records will include patient identifiers, enroll in [Advanced Data Protection](../web-app/data-protection) as part of your HIPAA compliance program.
:::

---

## How Resgrid Maps to a 911 EMS Agency

| Your EMS Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Station / Posting Hub** | **Station Group** (`Groups`) | Stores base/post street address and response geofence for closest-unit selection and coverage metrics. |
| **Medic / Ambulance / Supervisor** | **Unit** (`Units`) | Tracks ALS/BLS ambulances, quick-response vehicles, and shift supervisors with required crew seats and live GPS/AVL. |
| **911 Dispatch / MPDS Determinant** | **Call** + **Call Priorities** (`Calls`, `Types`) | Routes Echo/Delta/Charlie/Bravo/Alpha dispatches with priority-specific alert tones and Critical Alerts. |
| **Receiving Hospital / Trauma Center** | **Destination POI** (`Mapping → Destinations`) | Tracks *Trauma Center*, *Cath Lab*, *Stroke Center*, *Burn Center*, and live *Open / Limited / Diversion* status. |
| **Shift Rig Check & Narcotics Count** | **Checklists** + **Inventory** | Enforces start-of-shift vehicle checks, two-person witnessed controlled-substance counts, and expiring medication alerts. |
| **Cab MDC / Dispatch Console** | **Unit App** + **Dispatch App** | Gives crews one-tap transport statuses with automatic hospital suggestions, and gives dispatchers live chute/wall-time alerts. |

---

## Step 1 — Core Department Foundation & Automation

### 1.1 Configure Department Settings

Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Department Settings showing Time Zone, 24-Hour Time, Disable Auto-Available, and Staffing/Status Reset controls](/img/web-app/department/settings.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Agency |
|---|---|---|
| **Organization Type** | *EMS / Ambulance* | Sets EMS-tailored suggestions in Admin Assist and workflow templates. |
| **Time Zone & 24-Hour Time** | Local zone + **24-Hour On** | Aligns ePCR times, dispatch timestamps, and QA reviews with military time. |
| **Disable Auto-Available** | **On** | Prevents long rural transports or hospital wall-times from flipping a busy crew back to *Available* after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Shift schedules govern crew staffing so 12-hour/24-hour night shifts are never overwritten. |
| **Require Password Resets by Email** | **On** | Ensures administrators never view or type member passwords (HIPAA audit best practice). |
| **Default Map Center** | Center of primary service area | Centers Dispatch, Unit MDCs, Responder, and Big Board maps automatically. |

### 1.2 Configure Call & Dispatch Automation

Open **Department Menu → Dispatch Settings**:

| Setting | Recommended Value | Operational Impact |
|---|---|---|
| **Use Shift for Group Dispatch** | **On** | Pages only the on-shift crew at a station rather than waking off-duty medics. |
| **Default Call Statuses** | Dispatched → *Responding*; Released → *Available* | Automatically puts cleared units back in service while leaving *Out of Service* units untouched. |
| **Close Call When Last Unit Clears** | **On** | Automatically closes completed 911 calls once the final ambulance marks *Available* or *In Quarters*. |
| **Unit Status Timers** | *Responding* warn 2 min / alert 4 min; *At Hospital* warn 20 min / alert 30 min | Flags overdue chute times and hospital turnaround delays in amber/red on **Dispatch** and **Big Board**. |
| **Rest Period** | `10` minutes | Prevents closest-unit auto-dispatch from hitting an ambulance the second it clears before crew finishes decon/restock. |
| **Transport Destination Checks** | **On** | Prompts crews for a brief reason if they divert to a different hospital than assigned. |

---

## Step 2 — Types, Priorities, Capability Roles & Transport Statuses

### 2.1 Configure EMS Types & Priorities

Open **Department Menu → Types** ([Types Configuration](../web-app/types-configuration)):
- **Unit Types:** *ALS Ambulance*, *BLS Ambulance*, *Quick Response / Fly Car*, *Field Supervisor*, *Bariatric*, *Community Paramedic*. Set the **Class** on each type so run cards and analytics categorize units cleanly.
- **Call Types:** *Cardiac Arrest*, *Chest Pain / STEMI*, *Stroke*, *Respiratory*, *Trauma*, *Overdose*, *OB / Childbirth*, *Behavioral*, *Fall / Lift Assist*, *MVC*, *Standby / Event*, *Mutual Aid*.
- **Call Priorities:** Configure MPDS tiers (*Echo*, *Delta*, *Charlie*, *Bravo*, *Alpha*, *Omega*) or *Emergency / Urgent / Priority / Routine*, assigning loud Critical Alert sounds to Echo/Delta (Emergency/Urgent).
- **Certification Types:** *State Paramedic License*, *State EMT License*, *NREMT*, *BLS/CPR*, *ACLS*, *PALS*, *PHTLS*, *EVOC*, plus unit *State Ambulance Permit* and *DOT Inspection*.

### 2.2 Configure Transport Custom Statuses with Base Types

Open **Department Menu → Custom Statuses** ([Custom Statuses](../web-app/custom-statuses)), load the **EMS** template, and verify every option has its exact **Meaning (Base Type)** and **Next Statuses** flow:

| Button Label | Meaning (Base Type) | Destination | System Impact |
|---|---|---|---|
| **In Quarters** | **In Quarters** | None | Available at base; closest-unit ETA adds in-quarters turnout seconds. |
| **Available** | **Available** | None | Available on the road / posting; closest-unit ETA uses live GPS + mobile turnout seconds. |
| **Responding** | **Responding** | Calls | Marks active response; stops chute-time alert timer. |
| **On Scene** | **On Scene** | Calls | Stamps arrival time; Next Statuses offer *Transporting* and *Available*. |
| **Transporting** | **Transporting** | **POIs** | Opens ranked hospital list with capabilities (*Cath Lab*, *Stroke Center*) and Diversion warnings! |
| **At Hospital** | **At Hospital** | **POIs** | Starts hospital wall-time timer on Dispatch & Big Board. |
| **Returning** | **Returning** | None | Keeps unit busy while returning/restocking (excluded from closest-unit dispatch). |
| **Out of Service** | **Maintenance** | Note Required | Never overwritten to Available when calls close. |

---

## Step 3 — Stations, Receiving Hospitals, Fleet & Apps

### 3.1 Build Stations & Destination Hospitals with Live Capabilities

1. **Stations & Posts (`Groups`):** Add each base/post with exact street address and first-due geofence.
2. **Receiving Hospitals (`Mapping → Manage POIs`):** Create a **Hospitals** POI type with **Is Destination** enabled, add capabilities (*Trauma Center*, *Cath Lab*, *Stroke Center*, *Burn Center*, *Helipad*), and map each area hospital.
3. **Destination Rules (`Mapping → Manage POIs → Destination Rules`):** Map *Chest Pain / STEMI* → requires **Cath Lab**; *Stroke* → requires **Stroke Center**; *Major Trauma* → requires **Trauma Center**. Set Suggestions to **Suggest destinations** (or **Suggest and fill in**).

![Resgrid Dispatch Destinations screen showing hospital availability badges, Cath Lab diversion warning, and capability filters](/img/apps/dispatch/destinations.png)

### 3.2 Configure Ambulances, Crew Seats & App Rollout

- **Units (`Units → New Unit`):** Add every ambulance with two required roles (**Driver/EMT** and **Attendant/Paramedic**). Bind vehicle telematics under [Hardware GPS Tracking](../web-app/unit-tracking) if installed.
- **Roll Out the Resgrid Apps:**
  - **Every Ambulance Cab → [Unit App](../apps/unit):** Bound to that ambulance with **Shared Device** and **Keep Alive** enabled. Crews assign their shift seats, tap through transport statuses with automatic hospital suggestions, and run start-of-shift narcotics/rig checks.
  - **Dispatch Center → [Dispatch App](../apps/dispatch):** Multi-panel dispatch console with Closest-Unit Run Cards, hospital availability controls, Unit Status Timers, and Dispatcher Desk.
  - **Every Clinician → [Responder App](../apps/responder):** Shift schedules, shift trades, open-shift signups, critical alerts, protocols, and training courses.
  - **Supervisor / MCI Command → [Incident Command (IC)](../apps/ic):** Triage/Treatment/Transport lanes, PAR timers, and live hospital diversion updates directly from POI details.
  - **Operations Wall → [Big Board](../apps/big-board):** Live unit posting map and Unit Alerts widget showing chute-time and wall-time warnings.

![Resgrid Unit app map screen showing live district map, ambulance status sidebar, active call, and Check-In timer](/img/apps/unit/map.png)

---

## Step 4 — Closest-Unit Run Cards, CAD Import & Dispatcher Desk

- **Run Cards (`Calls → Run Cards`):** Create Closest-Unit cards with **Order by Driving ETA**, **Minimum Staffing: Fully Staffed**, **In-Quarters Turnout: 120s**, and **Mobile Turnout: 30s** (*ALS Emergency* = 1 ALS Ambulance; *MCI Level 2* = +2 ALS + 1 Field Supervisor).
- **CAD & Relay Integration:** Forward county/regional CAD emails via [Call Import](../web-app/call-import) or use [Resgrid Relay](../apps/relay/use-cases.md#ems-agencies) for SMTP dispatch, radio PTT recording, and voice tone-out.
- **Dispatcher Desk (Free):** If your agency dispatches in-house, enable [Dispatcher Desk](../web-app/dispatcher-desk) on dispatch-only shifts with minimum desk staffing and staggered break plans ([Career Fire / EMS Walkthrough](dispatcher-desk-scenarios#career-fire-ems)).

![Resgrid Dispatch Console displaying live Active Calls, Units, District Map, Activity Log, and Personnel](/img/apps/dispatch/console.png)

---

## Step 5 — Controlled Substances, Expiring Meds, QA & Compliance

- **Start-of-Shift & Narcotics Checklists (`Checklists`):** Schedule *Ambulance Start-of-Shift* (Unit, Each Shift — critical failures on O2, stretcher lock, cardiac monitor self-test) and *Controlled Substance Count* (**Witness Required**, photo on seal mismatch, *Create work order on failure* Off).
- **Expiring Meds & Serialized Monitors (`Inventory`):** Track medications and IV fluids with **Lot Numbers + Expiration Dates** and weekly expiration alerts; flag narcotics as **Controlled Substances** (enforcing two-person witness logs); track cardiac monitors, ventilators, and powered stretchers as **Serialized Assets**.
- **License Enforcement (Free — `Business Ops → Certifications`):** Require *State Paramedic License*, *NREMT*, *BLS*, *ACLS*, and *PALS* on the Paramedic role and *Ambulance State Permit* on units. Enable **Enforce (0-day grace)** on licenses so an expired clinician cannot be dispatched.
- **Operational QA & Records (`Records`):** Activate Records with **Review Required**, configure a monthly *Run Report QA* rubric under [Quality Review](../web-app/records/quality-review), and track turnout/travel response percentiles in [Analytics](../web-app/records/analytics).
- **Workforce Pro & Business Ops (Optional):** Add [Supervisor Review](../web-app/workforce-pro/supervisor-review) for narcotics/rig checks, [Wellness & Exposures](/web-app/personnel/my-exposures) for bloodborne exposure follow-up, [Shift Logs](../web-app/workforce-pro/shift-logs) for crew handovers, and [Invoicing](../web-app/business-ops/invoicing) for standby/facility billing.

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
