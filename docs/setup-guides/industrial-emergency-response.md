---
sidebar_position: 11
title: Industrial Emergency Response (ERT)
---

# Empty-to-Live Guide: Industrial Emergency Response Team (ERT)

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **refinery, chemical plant, manufacturing campus, mining site, or utility Emergency Response Team (ERT) and industrial fire brigade** operating under OSHA / NFPA 1081 / process-safety regulations — centering on control-room dispatch, plant hazard mapping, safety-critical maintenance, fire-protection impairments & fire watches, gas-detector calibration, hazmat/confined-space response, and EHS compliance.

Every relevant core module and optional **Paid Add-On** (especially **Readiness Pro**, **Workforce Pro**, **Advanced Data Protection**, **LMS**, **Incident Back Office**, **Push-to-Talk**, and **Enterprise SSO/SCIM**) has its own dedicated section explaining **why it matters for an industrial plant ERT**, **how to configure it**, and where to read the full setup & usage guide.

---

## How Resgrid Maps to an Industrial Plant ERT

| Your Industrial ERT Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Process Area / Tank Farm / Main Station** | **Station Groups + Indoor Maps** | Maps plant units, hazard zones, isolation shutoffs, and muster points with drawn geofences. |
| **Plant Shift Crews (Day / Night ERT)** | **Organizational Groups + Shifts** | Matches rotating industrial plant shifts so control-room pages reach the on-site brigade. |
| **Brigade Engine, Hazmat Trailer, Rescue** | **Units** (`Units`) | Tracks plant apparatus and enforces minimum on-site station coverage during mutual aid. |
| **Alarm / Spill / Confined-Space / Hot-Work Standby** | **Call** (`Calls`) | Dispatches plant emergencies with SDS/isolation protocols, PAR/hazmat exposure timers, and control-room intake. |
| **Sprinkler Red Tags & Fire Watch** | **Fire Protection (Readiness Pro)** | Tracks valve impairments (10-hour alerts), red-tag numbers, insurer notices, and scanned fire-watch checkpoint routes. |
| **Gas Monitors, SCBAs, Extinguishers & Safety Holds** | **Equipment Service + Work Orders + Inventory** | Enforces bump tests, calibration expiry, monthly extinguisher routes, and independent-reviewer safety holds. |

---

## Step 1 — Enterprise Security, Department Settings & Operating Profile

### 1.1 Configure Department Settings & Corporate Security Policy
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)) and follow **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**.

![Department Settings showing Time Zone, 24-Hour Time, Disable Auto-Available, and Reset controls](/img/web-app/department/settings.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Plant |
|---|---|---|
| **Organization Type** | *Industrial Emergency Response* (or *Oil and Gas*, *Chemical*, *Power*, *Nuclear*) | Tailors Admin Assist module suggestions and EHS templates. |
| **Time Zone & 24-Hour Time** | Plant local zone + **24-Hour On** | Aligns shift handovers, permit timestamps, and OSHA logs with DCS/control-room clocks. |
| **Disable Auto-Available** | **On** | Ensures ERT members on a multi-hour hazmat standby or fire watch never revert to *Available* after 1 hour. |
| **Security Policy** | *Enterprise* preset + **2FA/MFA for all** + *Confidential* classification | Meets corporate IT, SOC 2, and process-safety audit standards. |
| **Unit Status Timers** | Warn 3 min / Alert 5 min (`Dispatch Settings`) | Alerts control room immediately if a dispatched brigade unit has not marked en route. |

### 1.2 Modules & Plant Terminology
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)**:
- Turn **On** Dispatch, Mapping, Indoor Maps, Shifts, Checklists, Work Orders, Fire Protection, Equipment Service, Inventory, Records, Protocols, Trainings, Certifications, Weather Alerts, and Workforce Pro.
- Optionally rename *Stations* → **Process Areas / Zones** and *Calls* → **Plant Incidents** under **Terminology**.

---

## Step 2 — Plant Areas, Rotating ERT Groups, Roles, Types & Statuses

### 2.1 Map Plant Zones (Station Groups) & Shift Brigades (Organizational Groups)
Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create **Station Groups** for physical plant locations: *Main Plant Fire Station*, *Tank Farm*, *Process Unit A*, and *Warehouse*, drawing precise **Geofences** around each process zone.
2. Create **Organizational Groups** for rotating plant brigades (*A Crew ERT*, *B Crew ERT*, *C Crew ERT*, *D Crew ERT* or *Day ERT* / *Night ERT*), designating each ERT Captain as **Group Admin**.
3. **Municipal brigade or mutual-aid plants:** If you keep their engines or a spill contractor's trucks in Resgrid, put them in a separate group with **External resources** ticked and turn on **Use own resources first** in **Dispatch Settings**. The control room sees only what is inside the fence, and a run card calls on them only when your own brigade cannot fill it. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Configure Hazard Types, Priorities, Capability Roles & Statuses
Follow **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**, **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**, and **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**:
- **Unit Types:** *Fire Brigade Engine*, *Hazmat Trailer*, *Rescue Truck*, *Medical Unit*, *Foam Unit*, *Utility*.
- **Call Types:** *Fire*, *Chemical Spill / Release*, *Gas Detection Alarm*, *Confined-Space Rescue*, *Medical Emergency*, *Evacuation / Muster*, *Hot-Work / Confined-Space Standby*, *Drill*, *Mutual Aid*.
- **Call Priorities:** *Level 3 — Off-Site / Mutual Aid* (Emergency Critical Alert), *Level 2 — Site-Wide*, *Level 1 — Local Process Area*.
- **Personnel Roles:** *Brigade Member*, *Hazmat Technician*, *Rescue Technician*, *Medical Responder*, *Incident Commander*, *Safety Officer*, *Control-Room Operator*.
- **Custom Statuses (with Exact Base Types):**
  - **Personnel:** *Available (On Site)* (`Available`), *Responding* (`Responding`, Destination: *Calls*), *On Scene* (`On Scene`), *Staging* (`Delayed`), *Off Site* (`Unavailable`).
  - **Units:** *In Service* (`Available`), *Responding* (`Responding`, Destination: *Calls*), *On Scene* (`On Scene`), *Decon* (`Returning`), *Out of Service* (`Maintenance`, Note **Required**).

### 2.3 Add Brigade Apparatus, Onboard Shift Personnel & Roll Out Apps
Follow **[Adding Units & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Add every brigade engine, foam trailer, hazmat truck, and rescue unit with required crew seats (*Driver/Pump*, *Hazmat Tech*, *Rescue Tech*).
- Invite ERT members and control-room operators (or sync automatically via **Enterprise SSO & SCIM**), verify contacts, and roll out:
  - **Control Room → [Dispatch App](../apps/dispatch) + [Big Board](../apps/big-board)**
    - *Keep the plant map readable:* on **Mapping → Layers**, set process units and gates to **Show** on call maps and fire water mains to **Hide**. Keep fire water on in the brigade's **Unit** app. See [Clear a crowded map](../how-tos/map-layer-visibility).
  - **Brigade Apparatus → [Unit App](../apps/unit)**
  - **ERT Lead / Incident Commander → [Incident Command (IC) App](../apps/ic)**
  - **Every Brigade Member → [Responder App](../apps/responder)**

![Resgrid Dispatch Console used in the plant control room to monitor active calls, brigade apparatus, district map, and personnel](/img/apps/dispatch/console.png)

---

## Step 3 — Core Operational Features for Industrial ERTs (Included Free)

### 3.1 Control-Room Alarm Integration, Dispatcher Desk & Minimum Plant Coverage Run Cards
**Why it matters for Industrial ERTs:** Plant fire alarms and gas-detection panels require instantaneous paging to the on-site shift brigade, while minimum-coverage rules guarantee you never strip the plant of fire protection during a mutual-aid call.

**How to configure it:** Follow **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**:
1. **Alarm Panel & DCS Integration:** Connect plant fire-alarm or DCS email/webhook outputs via [Call Import](../web-app/call-import) or [Resgrid Relay](../apps/relay/use-cases.md#industrial-emergency-response). Keep **Emailed Calls → Dispatch Immediately** for live life-safety alarms.
2. **Dispatcher Desk (Free):** Enable [Dispatcher Desk](../web-app/dispatcher-desk) on plant control-room shifts (**This shift takes dispatchers** ticked) so hot-work standbys and non-emergency safety requests route cleanly to on-duty control-room operators ([Industrial ERT Walkthrough](dispatcher-desk-scenarios#industrial)).
3. **Run Cards with Minimum Plant Coverage (`Calls → Run Cards`):** Build cards for *Spill / Release* (`Hazmat Trailer + 2 Hazmat Techs + Safety Officer + Brigade Engine`) and *Confined-Space Rescue* (`Rescue Truck + 3 Rescue Techs + Medical`), turning on **Station Coverage Minimum** so at least one crew remains inside the fence line if a truck assists municipal mutual aid.

*Full setup & usage guide:* [Call Import](../web-app/call-import) · [Run Cards](../web-app/run-cards) · [Dispatcher Desk](../web-app/dispatcher-desk)

### 3.2 Indoor Plant Maps, Chemical Pre-Plans, Protocols & Hazmat Check-In Timers
**Why it matters for Industrial ERTs:** During a chemical release or confined-space rescue, every responder needs instant access to process-unit floorplans, valve shutoffs, eyewash stations, Safety Data Sheets (SDS), and strict air/exposure accountability timers.

**How to configure it:**
1. **Indoor Maps & Occupancies (`Mapping → Custom Maps` & `Records → Occupancies`):** Upload plant plot plans and multi-level process-building diagrams showing hazard zones, shutoffs, eyewash/shower stations, and muster points; record chemical inventories and hazards on each occupancy.
2. **Protocols & SDS (`Protocols` & `Documents`):** Attach SDS binders, lock-out/isolation procedures, and confined-space rescue plans triggered by Call Type so they load offline in Responder and Unit.
3. **PAR & Hazmat Timers (`Department Menu → Call Settings → Check-In Timers`):** Set **15-minute PAR** and **20-minute Hazmat Exposure / Air Management** timers automatically on *Spill* and *Confined-Space* calls.

*Full setup & usage guide:* [Indoor Maps](../web-app/indoor-maps) · [Protocols](../web-app/protocols/) · [Check-In Timers](../web-app/call-checkin-timers)

### 3.3 Plant Shift Rotations, Low-Coverage Alerts & Emergency Recall
**Why it matters for Industrial ERTs:** Industrial plants run complex 12-hour DuPont, Pitman, or 4-crew rotating schedules. If two HAZWOPER techs call in sick on Night Shift, the Safety Manager needs to know immediately before hot work or confined-space entry starts.

**How to configure it:** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)**:
- Build A/B/C/D **Assigned Shifts** matching your plant's DuPont/Pitman rotation ([Rotation Guides](../web-app/shifts-rotation-guides)) with **Staffing automation** turned on.
- Add **Low-Readiness Threshold Notifications** under **Department Menu → Notifications** (e.g., *Hazmat Technician available < 2* or *Rescue Technician available < 3* → alert *Safety Officer* and *ERT Lead*), plus [Callbacks & Emergency Recall](callbacks-and-emergency-recall) for Level 3 off-shift recall.

*Full setup & usage guide:* [Shifts](../web-app/shifts) · [Rotation Guides](../web-app/shifts-rotation-guides) · [Notifications](../web-app/notifications)

### 3.4 Daily Safety Checklists, Process-Safety Records, Inventory & OSHA Certifications
**Why it matters for Industrial ERTs:** OSHA 1910.120 (HAZWOPER), OSHA 1910.156 (Fire Brigades), and NFPA 1081 auditors require verifiable proof of daily gas-monitor bump tests, annual respirator fit tests, serialized SCBA/PPE inspections, and near-miss investigations.

**How to configure it:**
1. **Checklists & Inventory (`Checklists` & `Inventory`):** Schedule daily *Gas Monitor Bump Test* (numeric pass/fail ranges), weekly witnessed *SCBA Check*, weekly *Rescue Equipment*, and monthly *Foam Unit / Safety Audit*; track serialized gas detectors, SCBAs, suits, and extinguishers with calibration/hydrostatic expiry dates.
2. **Process-Safety Records (`Records`):** From the **Industrial Operations & Process Safety Pack**, publish *Operator / Control-Room Shift Handover* (Quick Entry), *Incident / Near Miss* (Approval preset, HSE manager approves, restricted fields), *HAZMAT Release / Response*, and *Exercise / AAR*. Track formal root-cause events under [Investigations](../web-app/records/investigations) and plant permits-to-work under [Permits](../web-app/records/permits).
3. **OSHA Certification Enforcement (Free — `Business Ops → Certifications`):** Enforce *NFPA 1081*, *HAZWOPER 40 + 8-Hr Refresher*, *Confined-Space Rescue*, *LOTO*, and *Annual Respirator Fit Test* on the *Brigade Member* role (**Enforce** mode) and schedule the monthly compliance report to EHS.

*Full setup & usage guide:* [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Records Overview](../web-app/records/overview) · [Certifications](../web-app/business-ops/certifications)

### 3.5 Announcements, Control-Room Screens & Turnout Times
**Why it matters:** Brigade members have a normal job in the plant, so they leave from their workplace, and isolated fire systems have to be known before the alarm.

- **[Announcements](../web-app/announcements):** Publish *Hot work in unit 3 until 17:00, sprinkler zone 7 isolated* for the shift and the control room, and let it end with the permit.
- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Use one status for day shift, for example *Brigade on site* `180`, and one for nights with a small crew, for example *Reduced crew* `360`.
- **[New calls full screen](../apps/big-board#call-alerts):** In the gatehouse and the brigade garage, pick the plant zone where the screen hangs. New calls then show the route from that spot.

---

## Step 4 — Optional Paid Add-Ons Valuable for Industrial ERTs

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Readiness Pro — *Essential for OSHA/NFPA Plant Compliance*
- **Value for Industrial ERTs:** Purpose-built for safety-critical plant reliability and insurer audits (FM Global / NFPA 25 / NFPA 51B):
  - **Fire Protection Impairments & Hot-Work Fire Watch:** Logs every sprinkler, standpipe, fire pump, or alarm panel shutdown with red-tag numbers and insurer/fire-dept notices (auto-alerting past 10 hours in 24 without a fire watch). Prints QR/NFC **Checkpoint Labels** for roving fire-watch patrols and enforces that a hot-work operator can **never** serve as their own post-work fire watcher!
  - **Safety-Critical & Hazardous Work Orders:** Links failed gas-monitor, SCBA, and fire-pump checks directly to tracked **Work Orders** with mandatory LOTO/permit references and **Safety Hold** locks that require an independent EHS reviewer to clear.
  - **Equipment Service Routes & ERT Management Report:** Walks monthly extinguisher, hose-cabinet, eyewash, emergency-lighting, and AED inspection routes and emails the ERT Lead the executive [ERT Management Report](../web-app/reports#ert-management-report).
- **Full setup & usage guide:** [Fire Protection](../web-app/fire-protection) · [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

![Fire Protection Impairments board showing active red-tag impairments, duration tracking, and fire-watch controls](/img/web-app/fire-protection/impairments.png)

### Paid Add-On: Workforce Pro (Chemical Exposure Logs, Step-Up Sign-Offs, Shift Handovers & Tasks)
- **Value for Industrial ERTs:** Documents employee chemical, smoke, and respirator exposures, duty-status injuries, medical clearance, and OSHA 300 logs under **Wellness & Exposures**; enforces **Level-2 Step-Up Approval Signatures** (**Supervisor Review**) on fire pump and SCBA checks; tracks active impairments and hot work across signed control-room **Shift Logs**; and assigns verifiable corrective-action **Tasks** from safety audits.
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Wellness & Exposures](/web-app/personnel/my-exposures) · [Supervisor Review](../web-app/workforce-pro/supervisor-review) · [Shift Logs](../web-app/workforce-pro/shift-logs)

### Paid Add-On: Advanced Data Protection (ADP) & Enterprise Plan (SSO & SCIM)
- **Advanced Data Protection (ADP):** Envelope-encrypts employee medical/exposure records, proprietary process hazards, and root-cause investigation files with step-up MFA and full audit logs. *Guide:* [Advanced Data Protection](../web-app/data-protection).
- **Enterprise Plan (SSO & SCIM):** Integrates your corporate **Microsoft Entra ID** or **Okta** tenant so plant employees sign in with corporate SSO and terminated contractors/employees lose access automatically within minutes. *Guide:* [Enterprise SSO & SCIM](../enterprise/sso-overview).

### Paid Add-On: LMS Add-On (Annual HAZWOPER/NFPA Training, Skill Sheets & Contractor Orientation)
- **Value for Industrial ERTs:** Automates mandatory annual **HAZWOPER 8-hr refreshers**, LOTO, and NFPA 1081 drills with verifiable certificates and QR class check-ins, digitizes confined-space/rope **Skill Sheets & Task Books**, and even lets outside plant turnaround contractors complete site safety orientations via the **External Learners** portal!
- **Full setup & usage guide:** [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Skills & Task Books](../web-app/trainings/skills-and-task-books) · [External Learners](../web-app/trainings/external-learners)

### Paid Add-On: Incident Back Office, Business Ops & Push-to-Talk (PTT) / Relay
- **Incident Back Office:** Runs formal multi-shift Command, Planning, Logistics, and Finance desks during major plant turnarounds or multi-day hazmat releases. *Guide:* [Incident Back Office Overview](../web-app/incident-back-office/overview).
- **Business Ops:** Tracks internal plant turnaround chargebacks and contractor standby costs under [Labor & Costing](../web-app/business-ops/workforce) and [Field Costing](../web-app/business-ops/field-costing).
- **Push-to-Talk (PTT) & Resgrid Relay:** Bridges intrinsically safe plant UHF/VHF radio nets into Resgrid PTT channels and archives control-room audio. *Guide:* [Voice & Audio](../web-app/voice-audio) · [Relay for Industrial ERT](../apps/relay/use-cases.md#industrial-emergency-response).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero failing checks; corporate SSO and MFA are verified.
- [ ] All ERT members have HAZWOPER and Respirator Fit Test dates entered and enforced on roles.
- [ ] Gas monitors, SCBAs, and fire extinguishers are tracked with calibration/service schedules and empty **Failure Review**.
- [ ] One test **Hazardous Work** order passes through safety hold → independent reviewer release (with Readiness Pro).
- [ ] One **Fire-Protection Impairment** and fire-watch checkpoint route are verified end-to-end.
- [ ] *Control-Room Shift Handover* and *Incident / Near Miss* record definitions are published and tested.

Need help with work-order holds, checklists, or plant radio bridges? Visit the [Troubleshooting Hub](../troubleshooting/overview).
