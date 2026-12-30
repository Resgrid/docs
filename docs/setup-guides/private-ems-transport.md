---
sidebar_position: 4
title: Private EMS & Interfacility Transport
---

# Empty-to-Live Guide: Private EMS & Interfacility Transport (IFT)

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **private ambulance service, interfacility transport (IFT) company, dialysis/wheelchair transport operator, or event medical provider**.

Every useful Resgrid capability — from core free modules (destinations, recurring dialysis schedules, multi-stop routes, Dispatcher Desk, narcotics witness counts, license enforcement) to high-ROI **Paid Add-Ons** (ADP for HIPAA, Business Ops for facility invoicing & standby contracts, Readiness Pro for high-mileage fleet maintenance, Workforce Pro, LMS, Private Inbound Dispatch Number, and PTT) — has its own dedicated section explaining **why it matters for a private EMS business**, **how to configure it**, and where to read the full setup & usage guide.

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
Open **Department Menu → Dispatch Settings** (see **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**):

| Setting | Recommended Value | What It Does & How It Impacts Your Fleet |
|---|---|---|
| **Use Shift for Group Dispatch** | **On** | Ensures station/post pages only notify crews currently working today's shift — never off-duty medics. |
| **Default Call Statuses** | Dispatched → *En Route to Pickup*; Released → *Available / Posting* | Automatically updates vehicle status on dispatch and release while leaving *Out of Service* ambulances untouched. |
| **Close Call When Last Unit Clears** | **On** | Closes the transport automatically once the last ambulance working it reports a back-in-service status (*Available / Posting*, *In Quarters*) **or an out-of-service status** (*Unavailable*, *Maintenance*) — keeping the active dispatch board spotless. Never closes a call with an active incident command ([conditions](../web-app/dispatch-calls#closing-a-call-automatically)). |
| **Transport Destination Checks** | **On** | Prompts the crew for a brief reason if they select a different receiving hospital than the one assigned on the transfer call, logging the diversion/change directly in the call timeline. |
| **Unit Status Timers** | Warn 3 min / Alert 5 min (dispatched without en route); Warn 20 min / Alert 30 min (*At Facility* wall-time) | Highlights overdue chute times and excessive hospital drop-off delays in amber/red on **Dispatch** and **Big Board** so supervisors intervene early. |
| **Rest Period** | `10` minutes | Prevents closest-unit run cards from immediately re-assigning an ambulance that just cleared before it finishes restocking/cleaning. |

### 1.3 Modules, Terminology & Role-Based Permissions
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)** and **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- **Modules:** Turn **On** Dispatch, Units, Mapping, Routes, Shifts, Checklists, Inventory, Records, Reports, Business Ops, and Maintenance (Readiness Pro).
- **Terminology (Optional):** Rename *Calls* to *Transports* or *Transfers* and *Stations* to *Bases* if preferred.
- **Permissions:** Restrict **Create / Close / Delete Calls** to *Admins & Dispatcher role*; restrict **View Personal Info** to *Admins & Field Supervisors*; grant **Dispatch App Login** only to *Dispatchers & Supervisors*; require **2FA** under **Security Policy**.

---

## Step 2 — Bases, Roles, Types, Transport Statuses & Fleet

### 2.1 Build Bases, Divisions & Capability Roles
Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)** and **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**:
1. Create an **Organizational Group** for each operating region or division (e.g., *North Metro Division*, *South Division*) if you run multiple markets.
2. Create a **Station Group** for every ambulance base or posting hub with its physical street address and coverage geofence.
   - **Public ambulance service at your events?** Put its units under one group and tick **External resources**, then turn on **Use own resources first** in **Dispatch Settings**. Your control room and wall display count only your own crews, and a run card proposes the public service only when you run out. See [External & Mutual-Aid Resources](../how-tos/external-resources).
3. Create capability **Roles** (*Paramedic*, *Critical Care RN/Paramedic*, *EMT-Basic*, *Wheelchair Driver*, *FTO*, *Field Supervisor*, *Dispatcher*, *Billing Coordinator*) and set map icon priority order.

### 2.2 Configure Fleet Types, Priorities, Templates & Custom Fields
Follow **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**:
- **Unit Types:** *ALS Ambulance*, *BLS Ambulance*, *Critical Care (CCT)*, *Bariatric Ambulance*, *Wheelchair Van*, *Supervisor*.
- **Call Types:** *ALS Interfacility Transfer*, *BLS Hospital Discharge*, *Dialysis Transport*, *Critical Care STAT*, *Bariatric Transport*, *Event Medical Standby*, *Mutual Aid*.
- **Call Priorities:** *Critical Care STAT* (Emergency critical tone, red), *Urgent Transfer* (High tone, orange), *Same-Day Discharge* (Medium, amber), *Scheduled* (Routine/quiet, blue — default).
- **User Defined Fields (UDFs):** Add structured call fields for *Sending Unit / Room*, *Oxygen LPM / Vent*, *Bariatric Weight*, *PCS / Authorization #*, and *Facility Billing PO* ([User Defined Fields](../web-app/user-defined-fields)).

### 2.3 Build Custom Transport Statuses with Exact Base Types
Follow **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**. Configure a **Transport Fleet Statuses** set bound to all ambulance/van Unit Types:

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

Configure **Next Statuses** (*En Route* → *At Pickup* → *Transporting* → *At Facility* → *Clearing* → *Available / In Quarters*) so crews tap cleanly through every transport leg without hunting.

### 2.4 Add Fleet Vehicles, Hardware Trackers & Onboard Crews
Follow **[Adding Units, Unit Types & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Add every ambulance with required roles (**Driver/EMT** and **Attendant/Paramedic** or **Attendant/EMT**); wheelchair vans with **Driver**.
- Bind **Hardware GPS Trackers** (Teltonika, Digital Matter, Traccar) under **Units → Tracking** ([Unit Tracking](../web-app/unit-tracking)) with priority above mobile GPS so dispatch sees live fleet positions continuously.
- Invite staff, verify email/mobile contacts, and roll out the Resgrid Apps:
  - **Every Ambulance / Van Cab → [Unit App](../apps/unit):** Shared Device mode — crew signs into seats, executes transfers & multi-stop routes, confirms destinations, and submits start-of-shift vehicle & narcotics checks.
  - **Transfer Coordinators → [Dispatch App](../apps/dispatch):** Multi-panel workstation with Pending/Scheduled/Recurring queues, Destination Availability, Unit Status Timer alerts, and Dispatcher Desk.
  - **Clinicians & Drivers → [Responder App](../apps/responder):** Shift schedules, open-shift pickups, shift trades, trainings, and certifications.
  - **Operations Wall → [Big Board](../apps/big-board):** Live posting map, active transfers, and amber/red chute-time & wall-time alerts.
    - *Keep the posting map clear:* under **Configure Dashboard → Map**, leave **Hospitals** on and switch off clinics and dialysis centers. On **Mapping → Layers**, set contract zones to **Show** on call maps. See [Clear a crowded map](../how-tos/map-layer-visibility).

![Summit Medical Transport fleet list showing ALS-11 At Pickup, BLS-22 Available / Posting, and WCV-04 Wheelchair Van across North Post and South Post](/img/setup-guides/summit-ems-units.png)

---

## Step 3 — Core Operational Features for Private EMS & IFT (Included Free)

### 3.1 Receiving Hospitals, SNFs & Live Diversion Tracking (Destinations)
**Why it matters for Private EMS & IFT:** Sending a cardiac or bariatric patient to a hospital whose Cath Lab is down or whose ICU is on diversion wastes an hour of ambulance uptime and damages hospital relationships.

**How to configure it:**
1. Open **Left Menu → Mapping → Manage POIs → Capabilities** and create *Cath Lab*, *Stroke Center*, *ICU Bed*, *Burn Center*, *Dialysis*, *Bariatric Ramp*, and *Helipad*.
2. Create POI Types **Receiving Hospitals** and **Skilled Nursing & Clinics**, ticking **Is Destination** on both, then enter (or CSV-import) each facility with its capabilities.
3. Under **Destination Rules**, map *ALS Cardiac Transfer* → requires *Cath Lab* and set Suggestions to **Suggest and fill in**. Whenever a hospital goes on **Diversion**, dispatchers update its availability in 2 clicks and every Unit tablet shows the diversion badge immediately.

![Resgrid Dispatch Destinations screen showing hospital Open/Diversion badges, capability filters (Cath Lab, Stroke Center, Helipad), and live Set availability controls](/img/apps/dispatch/destinations.png)

*Full setup & usage guide:* [Destinations](../web-app/destinations)

### 3.2 Dispatcher Desk, Email/Web Intake & Scheduled/Recurring Dialysis Runs
**Why it matters for Private EMS & IFT:** Hospital case managers and nursing homes fax, email, or call in dozens of discharge requests daily, while standing dialysis patients run on strict M/W/F or T/Th/Sa schedules. Automating intake and recurring calls eliminates missed pickups and whiteboard transcription mistakes.

**How to configure it:**
1. **Dispatcher Desk (`Shifts → Dispatcher Desk → Settings`):** Enable **Route work to on-duty dispatchers**, route Pending Calls, Scheduled Calls (for pre-pickup review), Texts, and Emailed Calls, and put dispatchers on dedicated shifts with staggered break plans ([Dispatcher Desk Walkthrough](dispatcher-desk-scenarios#career-fire-ems)).
2. **Email & Webhook Intake Channels (`Department Menu → Call Settings → Intake Channels`):** Create an email channel with the address `transfers` (only the part before the @); hospitals then send requests to `transfers@` your installation's dispatch domain. If hospitals already use a company address such as `transfers@yourcompany.com`, also forward that mailbox to the channel's address. Or connect a hospital web portal form through a **Signed webhook** channel, so incoming discharge requests create Pending Calls offered on the Dispatcher Desk. Intake channels are being turned on for departments in stages; until yours is on, you can set channels up but they do not create calls yet ([Intake Channels](../web-app/intake-channels/overview)).
3. **Scheduled & Recurring Calls (`Left Menu → Calls → Scheduled / Recurring`):** Build standing M/W/F and T/Th/Sa dialysis templates with pickup address, receiving clinic POI, and required unit level — Resgrid queues each run automatically ahead of pickup time.

![Summit Medical Transport Calls Dashboard showing live transport queue and unit locations](/img/setup-guides/summit-ems-calls.png)

*Full setup & usage guide:* [Dispatcher Desk](../web-app/dispatcher-desk) · [Intake Channels](../web-app/intake-channels/overview) · [Scheduled & Recurring Calls](../web-app/scheduled-calls)

### 3.3 Multi-Stop Wheelchair/Shuttle Routes & STAT Run Cards
**Why it matters for Private EMS & IFT:** Multi-patient wheelchair vans and hospital-campus shuttles run repeatable stop loops, while STAT ICU transfers need the fastest-arriving ALS/CCT ambulance immediately.

**How to configure it:**
1. **Multi-Stop Routes (`Left Menu → Mapping → Routes`):** Build reusable **Route Plans** with ordered patient/clinic stops, planned dwell times, and base start/end. Attach a route to a scheduled call so when the driver sets the call active in **Unit**, turn-by-turn guidance and geofenced stop check-ins run automatically.
2. **Closest-Unit Run Cards (`Left Menu → Calls → Run Cards`):** Create Closest-Unit cards with **Order by Driving ETA**, **Minimum Staffing: Fully Staffed**, **In-Quarters Turnout: 120s**, and **Mobile Turnout: 30s** so a posted crew on the street outranks an in-quarters crew.

*Full setup & usage guide:* [Routes](../web-app/routes) · [Run Cards](../web-app/run-cards)

### 3.4 Crew Shifts, Checklists, Controlled-Substance Inventory & License Enforcement
**Why it matters for Private EMS & IFT:** State EMS inspections and DEA audits will fine or shut down an ambulance company over an unverified narcotics count, expired epinephrine, or a paramedic working with a lapsed license.

**How to configure it:**
1. **Shifts (`Left Menu → Shifts`):** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)** to set up 12h/24h Assigned Shifts plus open-shift **Signup Shifts** for overtime/event standbys.
2. **Start-of-Shift & Narcotics Checklists (`Left Menu → Checklists`):** Schedule *Ambulance Start-of-Shift Check* (O2, cardiac monitor self-test, stretcher lock, brakes/lights) and *Controlled Substance Narcotics Count* (**Witness Required**, photo on seal mismatch).
3. **Expiring Meds & Controlled Inventory (`Left Menu → Inventory`):** Track medications/IVs by **Lot Number & Expiration Date** with weekly expiry alerts; flag narcotics as **Controlled Substances** (enforcing two-person witness attestation); track cardiac monitors, ventilators, and powered stretchers as **Serialized Assets**.
4. **Enforced Certifications (Free — `Business Ops → Certifications`):** Require *State Paramedic License*, *ACLS*, and *CPR* on *Paramedic*; *State EMT* + *CPR* on *EMT*; *Ambulance State Permit* + *DOT Inspection* on ambulances. Set enforcement to **Enforce (0-day grace)** so expired staff or unpermitted trucks are blocked before dispatch or standby seating.

*Full setup & usage guide:* [Shifts](../web-app/shifts) · [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Certifications](../web-app/business-ops/certifications)

### 3.5 Announcements & Crew Turnout Times
**Why it matters:** Crews start at different bases and different hours, and a car that is on call from home cannot promise the pickup time of a car at the base.

- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Add *On call, crew at home* with the real time to leave, for example `900`. STAT run cards then propose the staffed car first, and arrival estimates become times you can give to a hospital.
- **[Announcements](../web-app/announcements):** Publish facility changes such as *Oak Manor: use the rear entrance after 20:00* for the drivers and attendants, with an end date.
- **[Contact Method Verification](../web-app/contact-verification):** Crews who do not verify their contact details miss schedule changes sent by email or text.

---

## Step 4 — Optional Paid Add-Ons Valuable for Private EMS & IFT

Private ambulance operators typically get rapid payback from the add-ons below (managed under **Department Menu → Subscription & Billing** — [Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Advanced Data Protection (ADP) — *Strongly Recommended for HIPAA*
- **Value for Private EMS & IFT:** Interfacility dispatch requests routinely include patient names, dates of birth, room numbers, oxygen requirements, and clinical transfer summaries. **ADP** encrypts a defined set of fields with your department's own keys — call names, natures, notes and addresses, call attachments, contacts, and Records narratives and restricted fields — enforces step-up verification before they are revealed, and audits every read of a protected value. Call numbers, priorities, statuses, timestamps and unit names stay plaintext, so keep patient identifiers out of those. Review the [protection scope](../web-app/data-protection#what-is-protected--and-what-is-not) before entering patient identifiers; ADP supports, but does not replace, your own HIPAA compliance program.
- **How to configure it:** The managing member purchases ADP under **Subscription & Billing** and completes the **Enrollment Wizard** (acknowledgements, preflight checks, and an overnight migration window). Once active, the fields above are protected automatically.
- **Full setup & usage guide:** [Advanced Data Protection](../web-app/data-protection) · [Protected Workflows](../web-app/protected-workflows)

### Paid Add-On: Business Ops (Facility Contracts, Event Standby Bids, Invoicing, Stripe & Route Margin)
- **Value for Private EMS & IFT:** Turns your dispatch & scheduling data directly into cash flow without double-entry into QuickBooks:
  - **Facility Billing & Rate Cards:** Maintain per-hospital and per-SNF **Billing Profiles** (Net 30, tax-exempt, PO rules) with ALS/BLS/CCT base rates, loaded mileage, wait time, and wheelchair tiers — and connect **Stripe** so facilities and event clients pay straight from emailed PDF invoice links.
  - **Event Medical Standby Bids → Deployment Wizard:** Quote concerts, races, and stadium standbys as branded PDF **Bids**. When the promoter accepts, the **Deployment Wizard** checks every medic's licenses, builds the scheduled call & deployment roster, captures field DTR hours in Responder/Unit, and generates the final invoice + signed backup packet in one click.
  - **Field Costing & Margin:** Compare crew payroll and ambulance per-mile operating costs against revenue to see which hospital contracts and standbys are actually profitable.
- **How to configure it:** Activate Business Ops under **Subscription & Billing**, enter company billing details and Stripe Connect under **Business Ops → Invoicing → Settings**, build your **Rate Schedules** & **Contracts**, and set up Billing Profiles on each facility Contact.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Invoicing](../web-app/business-ops/invoicing) · [Online Payments](../web-app/business-ops/online-payments) · [Bids & Deployment Wizard](../web-app/business-ops/bids-and-deployment-wizard) · [Field Costing](../web-app/business-ops/field-costing)

![Invoicing Settings screen showing company billing details, tax rules, and Stripe online payment options](/img/web-app/business-ops/online-payments.png)

### Paid Add-On: Readiness Pro (High-Mileage Fleet Work Orders & Biomed PM)
- **Value for Private EMS & IFT:** Private IFT ambulances rack up 60,000+ miles a year. **Readiness Pro** links odometer readings directly to automatic 5,000-mile oil changes, brake inspections, Stryker stretcher PMs, and Zoll/Lifepak biomed calibration schedules — and automatically places any ambulance with a failed start-of-shift safety check **Out of Service** with a mechanic **Work Order**.
- **How to configure it:** Activate Readiness Pro under **Subscription & Billing**, turn on *Create a work order on failure* and *Place unit out of service* on critical checklist items, and configure mileage/calendar intervals under **Equipment Service**.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

### Paid Add-On: Workforce Pro (Supervisor Review, Shift Logs, Hiring Assistant, Shift Bids & Bloodborne Exposures)
- **Value for Private EMS & IFT:** Enforces mandatory supervisor countersignature on every shift's **Narcotics & Rig Check** (**Supervisor Review**), replaces verbal crew pass-downs on shared 24-hour ambulances with signed **Shift Logs**, automates fair overtime shift filling (**Hiring Assistant**), runs quarterly **Shift Bids**, and documents OSHA needlestick/bloodborne pathogen exposures (**Wellness & Exposures**).
- **How to configure it:** Purchase Workforce Pro seat packs under **Subscription & Billing → Workforce Pro** and assign seats to field supervisors, dispatch leads, and tracked clinicians.
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Supervisor Review](../web-app/workforce-pro/supervisor-review) · [Shift Logs](../web-app/workforce-pro/shift-logs) · [Wellness & Exposures](/web-app/personnel/my-exposures)

### Paid Add-On: Private Inbound Dispatch Number & Enhanced AI (24/7 Facility Intake & Multilingual Support)
- **Value for Private EMS & IFT:** Gives hospital charge nurses, case managers, and SNFs one dedicated direct phone/SMS transfer line whose texts become pending calls on your **Dispatcher Desk**, with AI-assisted overflow triage during peak discharge rushes. Guided voice intake needs **Enhanced AI**. Multi-site keypad routing and multilingual translation are part of the planned hosted [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake) preview; availability depends on your number, region, and approved capabilities.
- **How to configure it:** Provision your number under **Department Menu → Call Settings → Private Inbound Dispatch Number**, turn on **Enhanced AI** for voice/SMS triage and spam screening, and connect it to your Dispatcher Desk.
- **Full setup & usage guide:** [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) · [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake)

### Paid Add-On: LMS Add-On & Push-to-Talk (PTT) Voice
- **LMS Add-On:** Delivers annual HIPAA, BBP, EVOC, and protocol-update courses with quizzes, digitizes new-hire **FTO Skill Sheets & Task Books**, and generates **NREMT NCCP** continuing education reports. *Guide:* [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Skills & Task Books](../web-app/trainings/skills-and-task-books).
- **Push-to-Talk (PTT):** Replaces expensive leased commercial radio repeaters with nationwide cellular/Wi-Fi PTT voice channels built straight into ambulance Unit tablets and supervisor Responder phones. *Guide:* [Voice & Audio](../web-app/voice-audio).

---

## Go-Live Verification Checklist

- [ ] Open **Help → Setup Report** — confirm all transport unit statuses have Meanings (*In Quarters*, *Available*, *Transporting*, *At Hospital*, *Maintenance*) and zero warnings remain.
- [ ] Verify **Disable Auto-Available** is **On** so long transfers never reset after 1 hour.
- [ ] Create one test transfer call with a receiving hospital POI, dispatch *ALS-11*, and walk through *En Route → At Pickup → Transporting (verify hospital pre-selected!) → At Facility → Available* in the **Unit app**, confirming the call auto-closes cleanly.
- [ ] Mark one hospital on **Diversion** in **Dispatch → Destinations** and confirm the Diversion badge shows immediately on the Unit app's destination list.
- [ ] Complete one start-of-shift **Narcotics Check** with a second crew member witnessing.
- [ ] Generate and preview one test facility invoice PDF from a completed call (if using Business Ops).

Having trouble with wall-time alerts, run-card skips, or missing GPS pins? See the [Troubleshooting Hub](../troubleshooting/overview).
