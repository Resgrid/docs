---
sidebar_position: 11
title: Industrial Emergency Response (ERT)
---

# Empty-to-Live Guide: Industrial Emergency Response Team (ERT)

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **refinery, chemical plant, manufacturing campus, mining site, or utility Emergency Response Team (ERT) and industrial fire brigade** operating under OSHA / NFPA 1081 / process-safety regulations — centering on safety-critical maintenance, fire-protection impairments & fire watches, gas-detector calibration, hazmat/confined-space response, and EHS compliance.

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

Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)) and **Security → Security Policy** ([Security & Permissions](../web-app/security-permissions)).

![Department Settings showing Time Zone, 24-Hour Time, Disable Auto-Available, and Reset controls](/img/web-app/department/settings.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Plant |
|---|---|---|
| **Organization Type** | *Industrial Emergency Response* | Tailors Admin Assist module suggestions and EHS templates. |
| **Time Zone & 24-Hour Time** | Plant local zone + **24-Hour On** | Aligns shift handovers, permit timestamps, and OSHA logs with DCS/control-room clocks. |
| **Disable Auto-Available** | **On** | Ensures ERT members on a multi-hour hazmat standby or fire watch never revert to *Available* after 1 hour. |
| **Security Policy** | *Enterprise* preset + **Corporate SSO** + **MFA for all** + *Confidential* classification | Meets corporate IT, SOC 2, and process-safety audit standards. |
| **Unit Status Timers** | Warn 3 min / Alert 5 min (`Dispatch Settings`) | Alerts control room immediately if a dispatched brigade unit has not marked en route. |
| **Modules** | Turn **On** Dispatch, Mapping, Indoor Maps, Shifts, Checklists, Work Orders, Fire Protection, Equipment Service, Inventory, Records, Certifications, Weather Alerts, and Workforce Pro. | Unlocks the complete industrial readiness and compliance suite. |

---

## Step 2 — Hazard Types, Plant Areas, Roles & ERT Statuses

1. **Types (`Department Menu → Types`):**
   - **Unit Types:** *Fire Brigade Engine*, *Hazmat Trailer*, *Rescue Truck*, *Medical Unit*, *Foam Unit*, *Utility*.
   - **Call Types:** *Fire*, *Chemical Spill / Release*, *Gas Detection Alarm*, *Confined-Space Rescue*, *Medical Emergency*, *Evacuation / Muster*, *Hot-Work / Confined-Space Standby*, *Drill*, *Mutual Aid*.
   - **Call Priorities:** *Level 3 — Off-Site / Mutual Aid* (Emergency Critical Alert), *Level 2 — Site-Wide*, *Level 1 — Local Process Area*.
   - **Certification Types:** *NFPA 1081 Brigade Member*, *HAZWOPER 40 + 8-Hr Refresher*, *Confined-Space Rescue*, *Rope Rescue*, *Lockout/Tagout*, *Respirator Fit Test* (annual expiry!), *EMR / EMT*, *Incident Commander*, *CPR/AED*.
2. **Groups (`Groups`):** Station groups for *Main Plant Fire Station*, *Tank Farm*, and *Warehouse* (with process-area geofences); Organizational groups for *Day ERT* and *Night ERT*.
3. **Roles (`Personnel → Manage Roles`):** *Brigade Member*, *Hazmat Technician*, *Rescue Technician*, *Medical Responder*, *Incident Commander*, *Safety Officer*, *Control-Room Operator*.
4. **Custom Statuses (`Department Menu → Custom Statuses`):** Assign exact **Meanings (Base Types)**:
   - **Personnel:** *Available (On Site)* (`Available`), *Responding* (`Responding`), *On Scene* (`On Scene`), *Staging* (`Delayed`), *Off Site* (`Unavailable`).
   - **Units:** *In Service* (`Available`), *Responding* (`Responding`), *On Scene* (`On Scene`), *Decon* (`Returning`), *Out of Service* (`Maintenance`).

---

## Step 3 — Control Room Dispatch, Indoor Maps, Protocols & App Rollout

- **Control-Room Dispatch & Alarm Integration:** Connect plant fire-alarm and gas-detection panels via [Call Import](../web-app/call-import) or [Resgrid Relay](../apps/relay/use-cases.md#industrial-emergency-response). Enable [Dispatcher Desk](../web-app/dispatcher-desk) on existing plant shift crews (**This shift takes dispatchers** ticked; keep **Emailed Calls → Dispatch Immediately** for live plant alarms) so hot-work standbys and webhook permit requests route cleanly to control-room operators ([Industrial ERT Walkthrough](dispatcher-desk-scenarios#industrial)).
- **Run Cards with Minimum Plant Coverage:** Configure [Run Cards](../web-app/run-cards) for *Spill/Release* (Hazmat Trailer + 2 Hazmat Techs + Safety Officer + Brigade Engine) and *Confined-Space Rescue* (Rescue Truck + 3 Rescue Techs + Medical), enabling **Station Coverage Minimum** so at least one crew stays inside the fence line if a truck responds to municipal mutual aid.
- **Indoor Maps, Occupancies & Protocols:** Upload process-building floor plans with hazard zones and muster points under [Indoor Maps](../web-app/indoor-maps), record utility shutoffs and chemical inventories under [Occupancies](../web-app/records/occupancies), attach SDS & isolation procedures under [Protocols](../web-app/protocols/), and set 15-min PAR + 20-min Hazmat Exposure [Check-In Timers](../web-app/call-checkin-timers).
- **Roll Out the Resgrid Apps:**
  - **Control Room → [Dispatch App](../apps/dispatch) + [Big Board](../apps/big-board)**
  - **Brigade Apparatus → [Unit App](../apps/unit)**
  - **ERT Lead / Incident Commander → [Incident Command (IC) App](../apps/ic)**
  - **Every Brigade Member → [Responder App](../apps/responder)**

![Resgrid Dispatch Console used in the plant control room to monitor active calls, brigade apparatus, district map, and personnel](/img/apps/dispatch/console.png)

---

## Step 4 — Safety-Critical Readiness (Checklists, Work Orders, Fire Protection & Equipment Service)

This is the heart of an OSHA/NFPA-compliant industrial ERT program:

- **Daily & Weekly Checklists (`Checklists`):** Schedule *Gas Monitor Bump Test* (Serialized, daily with numeric pass/fail range), *SCBA Weekly* (witnessed), *Rescue Equipment Weekly*, *Foam Unit Monthly*, and *Safety Audit Monthly* — with **Create a work order on failure** and **Place equipment out for repair** enabled.
- **Safety-Critical & Hazardous Work Orders (Readiness Pro — `Work Orders`):** Use **Safety-Critical** and **Hazardous Work** flags on [Work Orders](../web-app/work-orders) so LOTO/isolation references, permit numbers, and qualified technician checks are mandatory, and safety holds require an independent reviewer to clear. Run [Failure Review](../web-app/work-orders#failure-review) immediately after activating Readiness Pro.
- **Fire-Protection Impairments & Fire Watch (Readiness Pro — `Fire Protection`):** Log every sprinkler, standpipe, fire pump, or alarm panel shutdown as an [Impairment](../web-app/fire-protection#impairments) with red-tag number and fire-department/insurer notifications (Resgrid alerts automatically past 10 hours in 24 without a fire watch). Print [checkpoint labels](../web-app/fire-protection#checkpoint-labels) for fire-watch routes and link hot-work permits to automatic post-work fire watches.
- **Equipment Service & Serialized Calibration (`Equipment Service` + `Inventory`):** Create [Equipment Classes](../web-app/equipment-service) from presets (extinguishers, hose cabinets, emergency lighting, eyewash stations, AEDs, spill kits, gas detectors), walk monthly inspections as routes, track calibration/retirement expiry dates in [Inventory](../web-app/inventory), and subscribe the ERT Lead to the [ERT Management Report](../web-app/reports#ert-management-report).

---

## Step 5 — Process-Safety Records, OSHA Enforcement & Workforce Pro

- **Industrial Records (`Records`):** From the **Industrial Operations & Process Safety Pack**, publish *Operator / Control-Room Shift Handover* (Quick Entry) and *Incident / Near Miss* (Approval preset, HSE manager approves, restricted fields), plus *HAZMAT Release / Response* and *Exercise / AAR*. Track major events with chain-of-custody under [Investigations](../web-app/records/investigations).
- **OSHA Certification Enforcement (Free — `Business Ops → Certifications`):** Enforce *HAZWOPER* + *Respirator Fit Test* + *First Aid/CPR* on the *Brigade Member* role (**Enforce** mode) and schedule the monthly compliance report to EHS. Use [Labor & Costing](../web-app/business-ops/workforce) / [Deployment Finance](../web-app/business-ops/deployment-finance) for plant turnaround chargebacks.
- **Workforce Pro:** Configure [Supervisor Review](../web-app/workforce-pro/supervisor-review) with *Step-Up (L2)* approval signatures on fire pump and SCBA checks, per-shift [Shift Logs](../web-app/workforce-pro/shift-logs) tracking active impairments and hot work with signed handovers, and [Wellness & Exposures](/web-app/personnel/my-exposures) for chemical/respirator exposure logging.

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero failing checks; corporate SSO and MFA are verified.
- [ ] All ERT members have HAZWOPER and Respirator Fit Test dates entered and enforced on roles.
- [ ] Gas monitors, SCBAs, and fire extinguishers are tracked with calibration/service schedules and empty **Failure Review**.
- [ ] One test **Hazardous Work** order passes through safety hold → independent reviewer release.
- [ ] One **Fire-Protection Impairment** and fire-watch checkpoint route are verified end-to-end.
- [ ] *Control-Room Shift Handover* and *Incident / Near Miss* record definitions are published and tested.

Need help with work-order holds, checklists, or plant radio bridges? Visit the [Troubleshooting Hub](../troubleshooting/overview).
