---
sidebar_position: 3
title: Career & Combination Fire Department
---

# Empty-to-Live Guide: Career & Combination Fire Department

This step-by-step guide takes a brand-new, empty Resgrid department and builds a complete operational setup for a **career or combination fire department** — covering 24/48, 48/96, or Kelly platoon rotations, multi-station battalions, automatic run-card dispatch, apparatus tablets, Incident Command boards, daily readiness checks, NERIS reporting, and optional Workforce Pro & Business Ops modules.

*(Running an all-volunteer or paid-on-call company without career platoons? Use [Volunteer Fire Department](volunteer-fire-department) instead.)*

---

## How Resgrid Maps to a Career / Combination Fire Department

| Your Fire Department Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Fire Station / Battalion** | **Station & Organizational Groups** (`Groups`) | Holds each station's physical address, first-due geofence, parent battalion, and station captain (Group Admin). |
| **Qualification / Seat Skill** | **Personnel Roles** (`Personnel → Manage Roles`) | Capability-based tags (*Interior Firefighter*, *Driver/Operator*, *Paramedic*, *Company Officer*, *Chief Officer*) used by run cards and dispatch-by-role. |
| **Apparatus** | **Units** (`Units`) | Engines, Ladders, Rescues, Battalions, Tenders, and Medics with crew seat roles and apparatus-mounted **Unit** tablets. |
| **A / B / C Platoons** | **Shifts & Shift Rotations** (`Shifts`) | Manages assigned platoon calendars, shift trades, overtime callbacks, and *Use shift for group dispatch* paging. |
| **Box Alarms / Run Cards** | **Run Cards** (`Calls → Run Cards`) | Recommends or auto-dispatches units by station geofence or closest driving ETA, with multi-alarm escalation and move-up coverage. |
| **Fireground Command Board** | **Incident Command (IC) App** | Organizes assigned apparatus into ICS Divisions/Groups, monitors PAR check-in timers, tracks tactical objectives, and logs command transfers. |

---

## Step 1 — Core Department Foundation & Security

### 1.1 Configure Department Settings

Open **Cedar Valley Fire & Rescue (top-right department menu) → Department Settings** ([Department Settings](../web-app/department-settings)).

![Department Settings showing Organization Type, Time Zone, 24-Hour Time, Disable Auto-Available, and Staffing/Status Reset controls](/img/web-app/department/settings.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Department |
|---|---|---|
| **Organization Type** | *Career Fire* or *Combination Fire* | Tailors Admin Assist module suggestions and workflow templates without locking out any feature. |
| **Time Zone & 24-Hour Time** | Local time zone + **24-Hour On** | Ensures platoon transitions, shift logs, call timestamps, and NERIS exports match CAD time. |
| **Disable Auto-Available** | **On** | Keeps on-scene crews and apparatus from being automatically flipped back to *Available* after 1 hour during extended working fires. |
| **Personnel Staffing Reset** | **Off** (Career) — or use **Shift Staffing Automation** | Career crews transition automatically via shift schedules instead of a fixed daily reset. (Combination departments can leave a morning reset *only* if volunteers don't use shift automation.) |
| **Require Password Resets by Email** | **On** | Prevents admins from manually setting or seeing member passwords; sends secure one-time reset links instead. |
| **Default Map Center** | Center of your jurisdiction | Centers Web Mapping, Dispatch, Unit tablets, IC, and Big Board displays on your district. |

### 1.2 Enable Your Modules & Run the Setup Wizard

Open **Department Menu → Admin Assist → Setup Wizard** ([Setup Wizard & Report](../web-app/help-setup)) to walk through module selection and track readiness checks from **Setup Report**.

![Admin Assist Setup Wizard guiding administrators through Department Profile, Modules, People, Dispatch Essentials, and Verification](/img/web-app/help/setup-wizard.png)

### 1.3 Configure Role-Based Security & Permissions

Open **Department Menu → Security & Permissions** ([Security & Permissions](../web-app/security-permissions)):

| Permission | Career / Combination Recommendation | Operational Impact |
|---|---|---|
| **Create / Close Calls** | *Department Admins, Dispatchers, & Chief/Company Officers* | Keeps dispatch authoritative while letting officers open field self-dispatches. |
| **Delete Calls** | *Department Admins only* | Preserves complete incident history for NERIS/NFIRS and public records requests. |
| **View Personal Info** | *Department Admins & Officers* | Protects home addresses and personal phone numbers on large rosters. |
| **Manage Checklists & Work Orders** | *Admins + Apparatus Officer / Fleet Mechanics* | Delegates daily truck-check review and repair tracking without granting full admin access. |
| **Two-Factor Authentication (2FA)** | Required for all Admins & Dispatchers | Enforced under **Security → Security Policy** to protect personnel and incident records. |

---

## Step 2 — Stations, Battalions, Types, Roles & Custom Statuses

### 2.1 Build Battalions & Stations with First-Due Geofences

Open **Department Menu → Stations & Groups → New Group** ([Groups & Stations](../web-app/groups-stations)):
1. For multi-battalion agencies, create **Organizational** groups for each Battalion first.
2. Create one **Station** group per firehouse (e.g., *Station 1 - Headquarters*, *Station 2 - Westside*), enter the street address, assign its parent Battalion, and designate each Station Captain as **Group Admin**.
3. Open **Geofence** on every station and draw its first-due box polygon — this drives station-based run cards and district analytics.

### 2.2 Configure Types, Priorities & Capability Roles

1. Open **Department Menu → Types** ([Types Configuration](../web-app/types-configuration)):
   - **Unit Types:** *Engine*, *Ladder / Truck*, *Rescue*, *Medic / Ambulance*, *Tender / Tanker*, *Brush*, *Command / Battalion*, *Utility*. Assign each unit type a **Class** (Engine, Ladder, Ambulance, etc.) so run cards and NERIS exports categorize apparatus cleanly.
   - **Call Types:** *Structure Fire*, *Vehicle Fire*, *Brush / Wildland Fire*, *Fire Alarm*, *Medical Emergency*, *Vehicle Accident*, *Hazardous Materials*, *Technical Rescue*, *Mutual Aid*, *Public Service*.
   - **Call Priorities:** Configure *Emergency* (Critical Alert / bypasses Do Not Disturb), *Urgent*, *Priority*, and *Routine* (quiet tone).
   - **Certification Types:** *Firefighter I/II*, *Driver/Operator - Pumper & Aerial*, *Fire Officer I/II*, *Hazmat Ops*, *EMT / Paramedic*, *CPR/ACLS*, plus apparatus *NFPA 1911 Annual Pump & Aerial Tests*.
2. Open **Personnel → Manage Roles** ([Personnel & Roles](../web-app/personnel)):
   - Create capability roles (*Chief Officer*, *Company Officer*, *Driver/Operator*, *Interior Firefighter*, *Paramedic*, *EMT*, *Dispatcher*). Drag them into display order and upload role map icons so Battalion Chiefs stand out immediately on the district map.

### 2.3 Configure Custom Statuses with Base Types & Next Statuses

Open **Department Menu → Custom Statuses** ([Custom Statuses](../web-app/custom-statuses)) and load the **Fire** template. Verify every single option has an explicit **Meaning (Base Type)** and optional **Next Statuses** sequence:

- **Personnel Statuses:** *Available* (`Available`), *Responding to Station* (`Responding`), *Responding to Scene* (`Responding`), *On Scene* (`On Scene`), *Returning* (`Returning`), *Not Responding* (`Not Responding`).
- **Personnel Staffing:** *On Shift* (`On Shift`), *Available* (`Available`), *On Call* (`On Call`), *Delayed* (`Delayed`), *Committed* (`Committed`), *Off Duty* (`Unavailable`).
- **Apparatus / Unit Statuses:**
  - *In Quarters* (**Meaning: `In Quarters`** — closest-unit run cards measure from the station address and add in-quarters turnout time)
  - *Available* (**Meaning: `Available`** — available while mobile on the road)
  - *Responding* (**Meaning: `Responding`**, Destination: *Calls*)
  - *On Scene* (**Meaning: `On Scene`**, Next Statuses: *Returning*, *Available*)
  - *Transporting* / *At Hospital* (for cross-staffed Medics — enables hospital destination suggestions!)
  - *Returning* (**Meaning: `Returning`**)
  - *Out of Service* (**Meaning: `Maintenance`** or **`Unavailable`** — closing a call will **never** overwrite an out-of-service apparatus back to Available)

![Custom Statuses page showing personnel, staffing, and apparatus status sets configured with base meanings](/img/web-app/custom-statuses/index.png)

---

## Step 3 — Apparatus, Roster & Five-App Rollout

### 3.1 Create Apparatus with Required Crew Seats

Open **Units → New Unit** ([Units](../web-app/units)) for every frontline and reserve apparatus:
- Assign Unit Type, Station, and Status Set.
- Add **Unit Roles** (e.g., *Officer*, *Driver/Operator*, *Firefighter 1*, *Firefighter 2* on Engines; *Paramedic*, *EMT* on Medics) and mark *Officer* and *Driver/Operator* **Required** so shift supervisors immediately spot understaffed trucks.
- Optionally bind vehicle telematics under **Units → Tracking** ([Hardware GPS Tracking](../web-app/unit-tracking)) if your fleet uses hardware GPS devices.

### 3.2 Onboard Personnel & Roll Out the Five Resgrid Apps

Invite staff via **Department Menu → Invites** or bulk-import via [Import & Migration](../web-app/import-and-migration/overview), then deploy the right app to every role:

1. **Every Firefighter & Paramedic → [Responder](../apps/responder)** on personal phones for status/staffing, shift calendars, shift bids, personal checklists, and critical push pages.
2. **Every Frontline Apparatus Cab → [Unit](../apps/unit)** on a mounted iPad/Android/Windows tablet with **Active Unit** bound to that truck, **Keep Alive** enabled, and **Shared Device** turned on for clean platoon handoffs.
3. **Battalion Chiefs & Command Buggies → [Incident Command (IC)](../apps/ic)** on command tablets for drag-and-drop ICS divisions, live PAR accountability timers, incident objectives, tactical command maps, and command transfer.
4. **Dispatchers / Duty Officers → [Dispatch](../apps/dispatch)** on desktop/tablet workstations for multi-panel dispatching, Pending/Scheduled call queues, Run Card recommendations, and hospital availability updates.
5. **Every Station Bay & Day Room → [Big Board](../apps/big-board)** on a wall TV displaying live Calls, Units (with status timer alerts), Personnel, Shift Roster, and District Map.

![Resgrid Unit cab tablet showing Engine 1 On Scene with 3 of 3 Roles, active Structure Fire call, Check-In timer, and Next Statuses buttons](/img/apps/unit/console.png)

![Resgrid Incident Command board running Oakridge Command with Division Alpha, Ventilation Group, Medical Group, PAR accountability, and Objectives](/img/apps/ic/command-board.png)

---

## Step 4 — Dispatch, Run Cards, Shifts & Tactical Operations

### 4.1 Dispatch Settings & CAD Integration

Open **Department Menu → Call Settings** and **Department Menu → Dispatch Settings**:
- **Use Shift for Group Dispatch:** Turn **On** for career stations so paging *Station 1* alerts only the platoon currently on shift (preventing off-duty firefighters from being woken at 03:00). For combination departments, keep volunteer-only stations in a separate group or use role-based paging for callback/all-call tones.
- **Default Call Statuses:** Dispatched → *Responding*, Released → *Available*.
- **Unit Status Timers:** Set warning/alert thresholds (e.g., *Responding* > 8 min, *At Hospital* > 30 min) so overdue apparatus automatically highlight on **Big Board** and the **Dispatch** console.
- **Check-In Timers:** Configure **20-minute PAR timers** on *Structure Fire* calls and **45-minute Rehab timers**.
- **CAD Import & Relay:** Connect your county CAD email under [Call Import](../web-app/call-import) or bridge radio/tone-out/SMTP with [Resgrid Relay](../apps/relay/use-cases.md#fire-departments).

![Calls Dashboard showing live Apparatus Statuses, MapLibre street map with district pins, and Pending Calls queue](/img/web-app/dispatch/calls-dashboard.png)

### 4.2 Build Multi-Alarm Run Cards

Open **Calls → Run Cards → New** ([Run Cards](../web-app/run-cards)):
- **Structure Fire (Emergency):** Level 1 = 2 Engines, 1 Ladder, 1 Medic/Rescue, 1 Battalion Chief. Level 2 = +1 Engine, +1 Tender/Truck, +Move-up coverage for vacated stations.
- **Closest-Unit vs. Station-Based:** Use **Closest Unit** with *Order by Driving ETA* and *In-Quarters Turnout Time* (e.g., 90s) vs. *Mobile Turnout Time* (30s) when apparatus roam the district; use **Station-Based** when strict first-due box order is required.
- Test every card using **Preview / Simulate** before enabling **Auto-Dispatch**.

### 4.3 Platoon Shifts, Callbacks & Dispatcher Desk

- **Platoon Rotations:** Configure A/B/C (24/48 or 48/96) schedules under [Shifts](../web-app/shifts) and [Rotation Guides](../web-app/shifts-rotation-guides), assign crew rosters to apparatus, and enable shift trades and time-off approvals.
- **Dispatcher Desk (Included Free):** If your agency answers non-emergency calls, facility alarm tests, or dedicated inbound text/phone lines in-house, enable [Dispatcher Desk](../web-app/dispatcher-desk) with dispatch-only shifts, minimum desk coverage, and staggered break plans ([Career Fire / EMS Walkthrough](dispatcher-desk-scenarios#career-fire-ems)).

![Resgrid Dispatch Console on a workstation showing Active Calls, Units, district Map, Activity Log, Personnel, Notes, and live stats](/img/apps/dispatch/console.png)

---

## Step 5 — Readiness, Prevention, Records, Business Ops & Workforce Pro

- **Checklists & Apparatus Maintenance:** Schedule *Daily Apparatus Check* (each shift, critical failures on brakes/pump/SCBA), *SCBA Weekly* (witness required), and *Station Monthly* under [Checklists](../web-app/checklists). With **Readiness Pro**, link critical failures directly to [Work Orders](../web-app/work-orders) and set preventive maintenance meters (oil every 250 engine hours, annual NFPA 1911 pump/ladder testing) plus serialized asset tracking for SCBA packs, TICs, and radios under [Inventory](../web-app/inventory).
- **Records, NERIS & Fire Prevention:** Activate [Records](../web-app/records/overview) with the **Review Required** preset so company officers review run reports before finalization. Configure [NERIS Incident Reports](../web-app/records/incident-reports), import hydrants under [Hydrants](../web-app/records/hydrants), build target-hazard pre-plans under [Occupancies](../web-app/records/occupancies), and set NFPA 1710 turnout (80s) and travel (240s) benchmarks in [Analytics](../web-app/records/analytics).
- **Business Ops (Certifications, Mutual Aid & Cost Recovery):** Track member certifications and apparatus tests free under [Certifications](../web-app/business-ops/certifications) (start in *Warn Only*, move to *Enforce* once populated). Track mutual-aid/strike-team orders and daily time reports free under [Deployment Finance](../web-app/business-ops/deployment-finance) (plus [Cal OES MARS](../web-app/business-ops/cal-oes-mars) for California agencies and [Invoicing](../web-app/business-ops/invoicing) for hazmat/standby cost recovery).
- **Workforce Pro (Tasks, Reviews, Shift Logs, Bids & Wellness):** Assign officer seats for [Supervisor Review](../web-app/workforce-pro/supervisor-review) of daily rig checks, per-station [Shift Logs](../web-app/workforce-pro/shift-logs) with signed shift-change handovers, [Hiring Assistant](../web-app/workforce-pro/hiring-assistant) overtime callback lists, [Shift & Vacation Bids](../web-app/workforce-pro/shift-bids), and carcinogen/bloodborne [Wellness & Exposures](/web-app/personnel/my-exposures) tracking.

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
