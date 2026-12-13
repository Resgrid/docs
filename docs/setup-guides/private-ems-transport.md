---
sidebar_position: 4
title: Private EMS & Interfacility Transport
---

# Empty-to-Live Guide: Private EMS & Interfacility Transport (IFT)

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **private ambulance service, interfacility transport (IFT) company, dialysis/wheelchair transport operator, or event medical provider**.

*(Running a municipal 911 EMS agency or fire-based EMS division? See [911 EMS Agency](ems-agency).)*

:::caution Patient Care Records (ePCR) & HIPAA
Resgrid is a CAD, fleet logistics, scheduling, and billing platform — **not** an ePCR. Keep clinical patient care charts in your ePCR system. If dispatch notes, call contacts, or operational records will contain patient identifiers, enroll in [Advanced Data Protection](../web-app/data-protection) as part of your HIPAA compliance program.
:::

---

## How Resgrid Maps to Private EMS & IFT Operations

| Your Private EMS Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Base / Posting Location** | **Station Group** (`Groups`) | Represents each ambulance base or dynamic posting hub with address and geofence. |
| **Ambulance / Wheelchair Van** | **Unit** (`Units`) | Each ALS, BLS, Critical Care, Bariatric, or Wheelchair vehicle with required crew seats and live GPS/AVL. |
| **Transfer Request / Transport** | **Call** + **Scheduled / Recurring Calls** | One-off hospital discharges, STAT ICU transfers, or recurring M/W/F dialysis runs. |
| **Receiving Hospital / Clinic / SNF** | **Destination POI** (`Mapping → Destinations`) | Stores hospital addresses, capabilities (*Cath Lab*, *Stroke*, *Bariatric Ramp*, *ICU*), and live *Open / Limited / Diversion* status. |
| **Multi-Stop Dialysis / Shuttle Loop** | **Route** (`Mapping → Routes`) | Planned sequence of pickup/drop-off stops crews execute directly in the Unit app. |
| **Intake Queue & Dispatchers** | **Dispatcher Desk + Intake Channels** | Holds incoming transfer requests (email/phone/text) as Pending Calls and offers them to on-duty dispatchers in the Dispatch app. |
| **Facility Billing & Standby Quotes** | **Business Ops** (`Invoicing`, `Contracts`, `Bids`) | Per-facility billing profiles, loaded mileage/ALS/BLS rate cards, Stripe online payment links, and event standby quotes. |

---

## Before You Start (10-Minute Prep)

Collect:
- Base/post street addresses and coverage area center coordinates.
- Fleet list by level of care (*ALS*, *BLS*, *CCT*, *Bariatric*, *Wheelchair Van*).
- List of frequent sending/receiving facilities (hospitals, dialysis clinics, skilled nursing facilities) and their capabilities.
- Standard rate sheet (ALS base rate, BLS base rate, loaded mileage, wheelchair rate, event standby hourly rate).

---

## Step 1 — Core Department Foundation

### 1.1 Configure General Department Settings
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Summit Medical Transport Resgrid Dashboard showing Rebecca Shaw, active transfers, Setup Wizard, and live status controls](/img/setup-guides/summit-ems-dashboard.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Fleet |
|---|---|---|
| **Organization Type** | *Private Ambulance and Interfacility Transport* | Tags your agency for setup suggestions and workflow templates. |
| **Time Zone & 24-Hour Time** | Local zone; **24-Hour Time On** | Eliminates AM/PM mistakes on scheduled hospital discharges and dialysis pickup times. |
| **Disable Auto-Available** | **On** | **Critical for IFT:** Prevents long interfacility transports or hospital wall-times from automatically resetting a crew's status to *Available* after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Use shift schedules instead of a daily blanket reset (daily resets overwrite 12-hour/24-hour night-shift crews). |
| **Require Password Resets by Email** | **On** | Prevents admins from viewing or manually typing passwords (best practice for HIPAA/security audits). |
| **Use Branding in Emails** | **On** (under **Department → Profile**) | Sends facility invoices, standby bids, and confirmation emails with your company name and logo. |

### 1.2 Configure Call & Dispatch Automation
Open **Department → Settings → Call & Dispatch Settings**:

| Setting | Recommended Value | What It Does & How It Impacts Your Fleet |
|---|---|---|
| **Use Shift for Group Dispatch** | **On** | Ensures station/post pages only notify crews currently working today's shift — never off-duty medics. |
| **Default Call Statuses** | Dispatched → *En Route to Pickup*; Released → *Available / Posting* | Automatically updates vehicle status on dispatch and release while leaving *Out of Service* ambulances untouched. |
| **Close Call When Last Unit Clears** | **On** | Closes the transport automatically once the assigned ambulance marks *Available / Posting* or *In Quarters* — keeping the active dispatch board spotless. |
| **Transport Destination Checks** | **On** | Prompts the crew for a brief reason if they select a different receiving hospital than the one assigned on the transfer call, logging the diversion/change directly in the call timeline. |
| **Unit Status Timers** | Warn 3 min / Alert 5 min (dispatched without en route); Warn 20 min / Alert 30 min (*At Facility* wall-time) | Highlights overdue chute times and excessive hospital drop-off delays in amber/red on **Dispatch** and **Big Board** so supervisors intervene early. |
| **Rest Period** | `10` minutes | Prevents closest-unit run cards from immediately re-assigning an ambulance that just cleared before it finishes restocking/cleaning. |

### 1.3 Enable Required Modules & Permissions
- **Department → Settings → Department Modules:** Turn **On** Dispatch, Units, Mapping, Routes, Shifts, Checklists, Inventory, Records, Reports, Business Ops, and Maintenance (Readiness Pro).
- **Department → Security → Permissions:**
  - Restrict **Create / Close / Delete Calls** to *Admins & Dispatcher role*.
  - Restrict **View Personal Info** to *Admins & Field Supervisors*.
  - Grant **Dispatch App Login** to *Dispatchers & Supervisors*.

---

## Step 2 — Fleet Types, Transfer Priorities & Transport Statuses

### 2.1 Configure Types & Priorities
Open **Department → Types** ([Types Configuration](../web-app/types-configuration)):
- **Unit Types:** *ALS Ambulance*, *BLS Ambulance*, *Critical Care (CCT)*, *Bariatric Ambulance*, *Wheelchair Van*, *Supervisor*.
- **Call Types:** *ALS Interfacility Transfer*, *BLS Hospital Discharge*, *Dialysis Transport*, *Critical Care STAT*, *Bariatric Transport*, *Event Medical Standby*, *Mutual Aid*.
- **Call Priorities:**
  - *Critical Care STAT* (Emergency sound, red)
  - *Urgent Transfer* (High sound, orange)
  - *Same-Day Discharge* (Medium, amber)
  - *Scheduled* (Routine/quiet, blue — default)
- **Certification Types:** *State Paramedic License*, *State EMT License*, *NREMT*, *CPR/BLS*, *ACLS*, *PALS*, *EVOC / Clean MVR*, *Ambulance State Permit*, *DOT Annual Inspection*.

### 2.2 Build Custom Transport Statuses with Exact Base Types
Open **Department → Custom Statuses** ([Custom Statuses](../web-app/custom-statuses)) and configure a **Transport Fleet Statuses** set assigned to your ambulance/van unit types. **Every option MUST carry the right Meaning (Base Type):**

| Button Label | Meaning (Base Type) | Destination / Options | System Impact |
|---|---|---|---|
| **In Quarters** | **In Quarters** | None | Available; closest-unit ETA measured from station address + in-quarters turnout seconds. |
| **Available / Posting** | **Available** | None | Available on the road; ETA measured from live GPS + faster mobile turnout seconds. |
| **En Route to Pickup** | **Responding** | Calls | Marks call active; stops chute-time alert timer. |
| **At Pickup** | **On Scene** | Calls | Marks arrival at sending facility; Next Statuses offer *Transporting*. |
| **Transporting** | **Transporting** | **POIs** (GPS On) | **Pre-selects the call's assigned receiving hospital POI** and enforces Destination Checks! |
| **At Facility** | **At Hospital** | **POIs** | Starts hospital turnaround / wall-time monitoring timer. |
| **Clearing / Restock** | **Returning** | None | Keeps ambulance marked **busy** while crew cleans/restocks (won't be auto-dispatched yet). |
| **Out of Service** | **Maintenance** | Note **Required** | **Protected from call-close automation**; logs mechanical/supply reason. |

Configure **Next Statuses** on each button (*En Route* → *At Pickup* → *Transporting* → *At Facility* → *Clearing* → *Available / In Quarters*) so crews tap cleanly through each leg of a transport without hunting through a long list.

---

## Step 3 — Stations, Destinations, Fleet & Crews

### 3.1 Create Base/Posting Stations & Receiving Facility Destinations
1. **Groups → New Group:** Add each base or posting hub as a **Station** group with exact street address and response geofence.
2. **Mapping → Manage POIs → Capabilities** ([Destinations](../web-app/destinations)):
   - Create capabilities your transfer coordinators match against: *Cath Lab*, *Stroke Center*, *ICU Bed*, *Burn Center*, *Dialysis*, *Bariatric Ramp*, *Helipad*.
3. **Mapping → Manage POIs → Add POI Type:** Create **Receiving Hospitals** and **Skilled Nursing & Clinics**, ticking **Is Destination** on both. Add your area's hospitals and facilities (or bulk import CSV) and tick each facility's capabilities.
4. **Destination Rules:** Under **Mapping → Manage POIs → Destination Rules**, add rules (e.g., *ALS Cardiac Transfer* → requires *Cath Lab*) and set Suggestions to **Suggest and fill in the destination**. When a hospital goes on **Diversion** or marks a capability **Limited / Unavailable**, dispatchers and Unit app crews see the badge immediately.

### 3.2 Add Fleet Vehicles, Trackers & Crew Roles
Open **Units → New Unit** ([Units](../web-app/units)):
- Create every ambulance with required unit roles (**Driver/EMT** and **Attendant/Paramedic** or **Attendant/EMT**); wheelchair vans with **Driver**.
- Bind fleet **Hardware GPS Trackers** under **Units → Tracking** ([Unit Tracking](../web-app/unit-tracking)) with source priority above the tablet app so dispatch always sees real-time fleet positions even if a tablet sleeps.
- Add **User Defined Fields** on Units for License Plate, VIN, Stretcher Capacity, and Oxygen Capacity ([User Defined Fields](../web-app/user-defined-fields)).

![Summit Medical Transport fleet list showing ALS-11 At Pickup, BLS-22 Available / Posting, and WCV-04 Wheelchair Van across North Post and South Post](/img/setup-guides/summit-ems-units.png)

### 3.3 Onboard Crews & Roll Out Apps
- Invite staff under **Department → Invites** (or bulk import), assign roles (*Paramedic*, *EMT*, *Wheelchair Driver*, *Dispatcher*, *Field Supervisor*), and have all staff verify email/phone.
- **Unit App ([Unit Guide](../apps/unit)):** Mounted in every ambulance/van cab (Shared Device mode) — crews set their shift seats on the Crew card, receive transfers, run multi-stop routes, confirm destinations, and complete start-of-shift vehicle & narcotics checks.
- **Dispatch App ([Dispatch Guide](../apps/dispatch)):** Used by your transfer coordinators on desktop monitors — multi-panel console with Pending/Scheduled/Recurring transfer queues, Destination Availability, Unit Status Timer alerts, and Dispatcher Desk.
- **Responder App ([Responder Guide](../apps/responder)):** Used by staff on personal phones for shift schedules, open-shift pickups, trades, timecards, trainings, and certifications.
- **Big Board ([Big Board Guide](../apps/big-board)):** Wall monitor in dispatch/operations showing live fleet posting map, Unit Status Alerts (chute/wall-time warnings), and active transfers.

---

## Step 4 — Transfer Intake, Scheduled/Recurring Calls & Routes

### 4.1 Turn On Dispatcher Desk & Intake Channels
- Enable **Dispatcher Desk** ([Dispatcher Desk](../web-app/dispatcher-desk)) so transfer requests emailed by hospital case managers through an [Email Intake Channel](../web-app/intake-channels/overview) or phoned into a [Dedicated Inbound Number](../web-app/intake-channels/dedicated-number) land as **Pending Calls** and are offered automatically to on-duty dispatchers.
- Put dispatchers on dedicated dispatch shifts with **This shift takes dispatchers** ticked and **Minimum on desk** configured.

![Resgrid Dispatch Destinations screen showing hospital Open/Diversion badges, capability filters (Cath Lab, Stroke Center, Helipad), and live Set availability controls](/img/apps/dispatch/destinations.png)

![Summit Medical Transport Calls Dashboard showing live transport queue and unit locations](/img/setup-guides/summit-ems-calls.png)

### 4.2 Set Up Recurring Dialysis & Multi-Stop Routes
- **Scheduled & Recurring Calls ([Scheduled Calls](../web-app/scheduled-calls)):** Create M/W/F or T/Th/Sa recurring transfer templates with pickup address, receiving clinic POI, and assigned unit/priority — they queue automatically before pickup time so dispatchers never miss a standing order.
- **Routes ([Routes](../web-app/routes)):** For multi-patient wheelchair shuttles or inter-campus runs, build a **Route Plan** with ordered stops, dwell times, and depot start/end, and attach it directly to the call. When the driver sets the call active in the **Unit app**, the route starts automatically with geofence stop check-ins.

### 4.3 Run Cards for STAT & Urgent Transfers
Under **Department → Run Cards** ([Run Cards](../web-app/run-cards)):
- Create **Closest-Unit** run cards with **Order by Driving ETA** on, **Minimum Staffing: Fully Staffed**, **In-quarters turnout: 120 s**, and **Mobile turnout: 30 s** so a posted BLS/ALS crew already on the road outranks a nearer unit still inside quarters.

---

## Step 5 — Compliance, Narcotics, Fleet Maintenance & Billing

### 5.1 Start-of-Shift Rig Checks, Controlled Substances & Expiring Meds
- **Shifts & Workshifts:** Create 12-hour or 24-hour assigned shifts plus matching **Workshifts** so shift-based checklists fire automatically ([Shifts](../web-app/shifts)).
- **Checklists ([Checklists](../web-app/checklists)):**
  - *Ambulance Start-of-Shift Check* (Unit, Each Shift — critical items: O2 pressure, monitor self-test, stretcher lock, brakes/lights; turn on *Create a work order on failure* with Readiness Pro).
  - *Controlled Substance Narcotics Count* (Unit, Each Shift — **Witness Required**, photo on seal mismatch, *Create work order on failure* Off).
- **Inventory ([Inventory](../web-app/inventory)):**
  - Track medications, IV fluids, and airway consumables with **Lot Numbers + Expiration Dates** and weekly expiration alerts.
  - Flag narcotics as **Controlled Substances** (enforces two-person witness attestation on every transfer/count and produces monthly audit logs).
  - Track cardiac monitors, ventilators, powered stretchers, and tablets as **Serialized Assets**.
- **Preventive Maintenance (Readiness Pro):** Under **Readiness → Work Orders** ([Work Orders](../web-app/work-orders)), schedule oil changes, brake inspections, and stretcher PMs by vehicle mileage/hours.

### 5.2 Certifications & Licensing Enforcement (Free)
Under **Business Ops → Certifications** ([Certifications](../web-app/business-ops/certifications)):
- Require *State Paramedic License* + *ACLS* + *CPR* on the *Paramedic* role; *State EMT* + *CPR* on *EMT*; *Ambulance State Permit* + *DOT Inspection* on ambulance units.
- Set enforcement to **Enforce (0-day grace)** on state licenses and ambulance permits so an expired clinician or unpermitted ambulance cannot be dispatched to a transfer.

### 5.3 Facility Invoicing, Standby Bids & Workforce Pro
- **Invoicing & Online Payments (Business Ops — [Invoicing](../web-app/business-ops/invoicing)):**
  - Build a rate card (*ALS Base Rate*, *BLS Base Rate*, *Loaded Mileage*, *Wheelchair One-Way*, *Event Standby Hourly*).
  - Create **Billing Profiles** per hospital, SNF, and event client (Net 30, PO numbers, tax-exempt status) and connect your company **Stripe** account so facilities pay directly from emailed PDF invoice links.
- **Event Standby Bids → Deployments ([Bids & Deployment Wizard](../web-app/business-ops/bids-and-deployment-wizard)):** Quote concert/sports medical standbys as Bids; once accepted, the wizard creates the scheduled deployment and call, crews log hours in Responder, and you generate the final invoice in one click.
- **Workforce Pro ([Workforce Pro](../web-app/workforce-pro/index.md)):** Use **Supervisor Review** for shift-start narcotics/rig checks, **Shift Logs** for clean crew-to-crew handovers, **Time & Pay** for payroll export, and **Wellness & Exposures** for OSHA/bloodborne exposure tracking.

---

## Go-Live Verification Checklist

- [ ] Open **Help → Setup Report** — confirm all transport unit statuses have Meanings (*In Quarters*, *Available*, *Transporting*, *At Hospital*, *Maintenance*) and zero warnings remain.
- [ ] Verify **Disable Auto-Available** is **On** so long transfers never reset after 1 hour.
- [ ] Create one test transfer call with a receiving hospital POI, dispatch *ALS-11*, and walk through *En Route → At Pickup → Transporting (verify hospital pre-selected!) → At Facility → Available* in the **Unit app**, confirming the call auto-closes cleanly.
- [ ] Mark one hospital on **Diversion** in **Dispatch → Destinations** and confirm the Diversion badge shows immediately on the Unit app's destination list.
- [ ] Complete one start-of-shift **Narcotics Check** with a second crew member witnessing.
- [ ] Generate and preview one test facility invoice PDF from a completed call.

Having trouble with wall-time alerts, run-card skips, or missing GPS pins? See the [Troubleshooting Hub](../troubleshooting/overview).
