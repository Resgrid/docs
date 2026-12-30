---
sidebar_position: 10
title: Delivery, Transit & Field Service
---

# Empty-to-Live Guide: Delivery, Transit & Field-Service Fleet

This step-by-step guide takes an empty Resgrid department and configures it for a **courier/delivery company, shuttle or paratransit operator, utility/HVAC/field-service fleet, or towing operation** — turning vehicles into tracked Units, jobs into Calls, multi-stop deliveries into geofenced Routes, and pre-trip inspections into automated maintenance workflows.

Every relevant core module and optional **Paid Add-On** (Readiness Pro for DOT out-of-service lockouts & mileage PMs, Business Ops for customer invoicing & route profitability, Workforce Pro, Private Inbound Dispatch Number, PTT/Relay, and LMS) has its own section explaining **why it adds value to a fleet**, **how to configure it**, and where to read the full setup & usage guide.

---

## How Resgrid Maps to Fleet & Field-Service Operations

| Your Fleet / Service Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Depot / Yard / Service Region** | **Station & Organizational Groups** (`Groups`) | Holds yard street addresses, service-area geofences, and regional dispatch permissions. |
| **Delivery Van / Bus / Service Truck** | **Unit** (`Units`) | Tracks every vehicle with VIN/plate fields, required Driver seat, live GPS/telematics, and cab **Unit** app. |
| **Customer Job / Service Call / Breakdown** | **Call** (`Calls`) | Dispatches one-off pickups, urgent repairs, or roadside breakdowns with customer site notes and proof-of-delivery photos. |
| **Multi-Stop Delivery / Shuttle Loop** | **Route** (`Mapping → Routes`) | Optimizes stop order, links stops to customer calls, and records geofenced arrival/departure times in the **Unit** app. |
| **DOT Pre-Trip & Meter Maintenance** | **Checklists + Work Orders** | Flags unsafe brakes/tires out of service immediately and triggers preventive maintenance by odometer mileage or engine hours. |
| **Customer Billing & Route Margin** | **Business Ops** (`Invoicing`, `Contracts`, `Field Costing`) | Bills flat jobs, hourly labor, mileage, and parts with Stripe online payment links and per-vehicle operating cost reports. |

---

## Step 1 — Core Department Foundation, Fleet Terminology & Dispatch Automation

### 1.1 Configure Department Settings
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Metro Fleet Logistics dashboard showing Grace Park, active jobs, Setup Wizard, and status controls](/img/setup-guides/metro-fleet-dashboard.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Fleet |
|---|---|---|
| **Organization Type** | *Delivery Services*, *Bus and Shuttle*, or *Repair Services* | Tailors Admin Assist recommendations to fleet/dispatch workflows. |
| **Time Zone & Time Format** | Depot local zone (12h or 24h) | Keeps customer arrival promises, route logs, and driver shifts accurate. |
| **Disable Auto-Available** | **On** | Prevents long multi-hour delivery routes or field repairs from automatically marking a vehicle *Available* mid-job. |
| **Use Branding in Emails** | **On** (`Department → Profile`) | Places your company logo on customer proof-of-delivery emails and invoices. |
| **Unit Location TTL** | `30` minutes (`Mapping Settings`) | Keeps active fleet markers visible during brief rural dead zones. |

### 1.2 Rename Terms to Speak Your Fleet's Language & Set Permissions
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)** and **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- **Terminology:** Rename *Calls* → **Jobs** (or **Work Requests**), *Units* → **Vehicles**, *Stations* → **Depots**, *Contacts* → **Customers**, and *Personnel* → **Drivers / Technicians** so drivers never see fire/EMS jargon in the cab.
- **Modules:** Turn **On** Dispatch, Mapping, Routes, Units, Personnel, Shifts, Checklists, Inventory, Records, Contacts, Reports, Maintenance (Readiness Pro), and Business Ops.
- **Permissions:** Limit **Create / Close / Delete Jobs** to *Admins, Dispatchers & Depot Supervisors*; set **Dispatch App Login** to *Dispatcher & Supervisor roles*; enable **2FA** for admins and dispatchers.

### 1.3 Configure Dispatch Automation
Open **Department Menu → Dispatch Settings** (see **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**):
- **Default Call Statuses:** Dispatched → *En Route*; Released → *Available*.
- **Close Call When Last Unit Clears:** **On** (optional) to keep the active dispatch board uncluttered as deliveries finish. An out-of-service status on the last vehicle working the job also closes it ([conditions](../web-app/dispatch-calls#closing-a-call-automatically)).
- **Rest Period:** `5` minutes so closest-unit auto-dispatch gives drivers a brief buffer between jobs.
- **Order by Driving ETA:** **On** so run cards pick the fastest-arriving truck, not just straight-line distance.

---

## Step 2 — Depots, Roles, Fleet Types, Job Priorities & Statuses

### 2.1 Build Depots (Station Groups), Territories (Org Groups) & Roles
Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)** and **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**:
1. Create **Organizational Groups** for operating territories or major dedicated client accounts (*Metro East Territory*, *Dedicated Fleet — Acme*).
2. Create one **Station Group** per physical **Depot / Yard** with its street address, service-area **Geofence**, and Depot Supervisor as **Group Admin**.
3. **Subcontracted drivers and rentals:** Put them in a separate group and tick **External resources**. Dispatchers see your own fleet first and turn on **Show external** when they need extra capacity. See [External & Mutual-Aid Resources](../how-tos/external-resources).
3. Create capability **Roles**: *Dispatcher*, *Depot Supervisor*, *CDL Driver*, *Delivery Driver*, *Helper*, *Field Technician*, *Fleet Mechanic*.

### 2.2 Configure Types, Priorities, Templates & Custom Job/Vehicle Fields
Follow **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**:
- **Unit Types:** *Delivery Van*, *Box Truck*, *Service Truck*, *Paratransit Van*, *Shuttle Bus*, *Tow Truck*.
- **Call Types:** *Delivery*, *Pickup*, *Field Service*, *Roadside Breakdown*, *Accident*, *Customer Escalation*.
- **Call Priorities:** *Emergency* (accident/safety — loud alert), *Urgent* (same-hour/breakdown), *Same-Day*, *Scheduled* (quiet — default).
- **Call Templates & UDFs:** Create 1-click job templates (*Delivery*, *Pickup*, *Service Call*) and add [User Defined Fields](../web-app/user-defined-fields) on Calls (*Order #*, *PO #*, *Liftgate Required*, *Pallet Count*) and on Units (*Plate*, *VIN*, *Payload Capacity*, *Wheelchair Lift*).

### 2.3 Configure Fleet Custom Statuses with Base Types
Follow **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**. Assign every vehicle status its **Meaning (Base Type)**:
- *Available* (`Available`) · *Loading* (`Delayed`) · *En Route* (`Responding`, Destination: *Calls*) · *On Site / Delivering* (`On Scene`) · *Returning* (`Returning`) · *Breakdown* (`Unavailable`, Note **Required**) · *Out of Service* (`Maintenance`, Note **Required** — **never** cleared automatically when a job closes!).

### 2.4 Add Fleet Vehicles, Hardware Trackers & Roll Out Apps
Follow **[Adding Units & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Create each vehicle with a required *Driver* seat (plus *Helper* if applicable) and bind fleet **Hardware GPS Trackers** (Teltonika, Digital Matter, Traccar) under **Units → Tracking** ([Hardware GPS Tracking](../web-app/unit-tracking)) with priority above mobile GPS so dispatch tracks every vehicle continuously.
- Invite drivers/technicians, verify contacts, and roll out:
  - **Every Vehicle Cab → [Unit App](../apps/unit):** Drivers run DOT pre-trip checks, launch multi-stop **Routes** with automatic geofence stop check-ins, snap delivery/repair photos, and tap *En Route → On Site → Available*.
  - **Dispatch Desk → [Dispatch App](../apps/dispatch):** Live fleet positions, active route progress (**Routes → Running**), pending customer requests, and closest-truck recommendations.
  - **Drivers & Field Techs → [Responder App](../apps/responder):** Shift schedules, timecards, training refreshers, and standalone job updates for technicians without a mounted tablet.
  - **Depot Wall Screen → [Big Board](../apps/big-board):** Live fleet status, overdue route/stop alerts, and yard departure map.
    - *Let the fleet stand out:* leave depots on and switch off customer sites under **Configure Dashboard → Map**. On **Mapping → Layers**, set service zones to **Show** on call maps. See [Clear a crowded map](../how-tos/map-layer-visibility).

![Metro Fleet Logistics Units page showing Van 14 (En Route) and Service Truck 3 (Available) organized under Central Depot and East Distribution Yard](/img/setup-guides/metro-fleet-units.png)

---

## Step 3 — Core Operational Features for Fleet & Field Service (Included Free)

### 3.1 Multi-Stop Routes, Geofenced Check-Ins & Customer Site Notes
**Why it matters for Fleet & Field Service:** Stop-by-stop proof of arrival/departure prevents customer late-delivery disputes and cuts dispatch "where is my truck?" calls dramatically.

**How to configure it:**
1. **Planned Routes (`Left Menu → Mapping → Routes`):** Build reusable **Route Plans** with ordered customer stops, planned dwell times, depot start/end, and stop-order optimization. Attach routes directly to scheduled jobs (calls) or launch them from the **Unit** app — geofences automatically check stops in and out and show live progress on **Active Routes**.
2. **Customer Directory & Pre-Plans (`Left Menu → Contacts`):** Import customer accounts with receiving dock hours, gate codes, and liftgate notes as **Alert Notes** so drivers see them automatically when dispatched.

![Metro Fleet Logistics Calls Dashboard showing live dispatch board and fleet unit locations](/img/setup-guides/metro-fleet-calls.png)

*Full setup & usage guide:* [Routes](../web-app/routes) · [Contacts](../web-app/contacts)

### 3.2 Ad-Hoc Dispatch, Breakdown Run Cards & Dispatcher Desk
**Why it matters for Fleet & Field Service:** When an urgent same-hour repair, customer escalation, or roadside breakdown hits, dispatch needs the fastest-arriving qualified truck immediately — while routine email/web job orders queue cleanly without interrupting phone calls.

**How to configure it:**
1. **Breakdown & Urgent Run Cards (`Left Menu → Calls → Run Cards`):** Create a Closest-Unit Driving-ETA card for *Roadside Breakdown* (`1 nearest available Service / Tow Truck`) and *Urgent Repair* (`1 nearest Field Technician`).
2. **Dispatcher Desk & Intake Channels (Free):** Route incoming customer job emails or web requests via [Intake Channels](../web-app/intake-channels/overview) into the free [Dispatcher Desk](../web-app/dispatcher-desk) so on-duty dispatchers claim and schedule jobs cleanly with balanced workloads and planned breaks.

*Full setup & usage guide:* [Run Cards](../web-app/run-cards) · [Dispatcher Desk](../web-app/dispatcher-desk) · [Intake Channels](../web-app/intake-channels/overview)

### 3.3 Driver Shifts, DOT Pre-Trip Checklists, Parts Inventory & CDL Enforcement
**Why it matters for Fleet & Field Service:** One DOT roadside audit finding an expired CDL/medical card or undocumented pre-trip defect can pull a truck off the road and trigger steep fines.

**How to configure it:**
1. **Depot Shifts (`Left Menu → Shifts`):** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)** to build assigned driver/technician shifts plus weekend signup shifts.
2. **DOT Pre-Trip Checklists (`Left Menu → Checklists`):** Schedule *Vehicle Pre-Trip Inspection* (Unit, Each Shift, GPS required; critical items: brakes, tires, lights, liftgate/wheelchair lift).
3. **Parts & Tools Inventory (`Left Menu → Inventory`):** Track filters, bulbs, wipers, refrigerant/consumables at each depot and serialized diagnostic tools/handheld scanners issued to trucks.
4. **DOT Certification Enforcement (Free — `Business Ops → Certifications`):** Enforce *CDL Class A/B*, *DOT Medical Card*, *Annual MVR*, and *Hazmat Endorsement* on the *Driver* role and *DOT Annual Inspection*, *Registration*, and *IFTA* on vehicles so expired drivers or uninspected trucks are blocked before dispatch.

*Full setup & usage guide:* [Shifts](../web-app/shifts) · [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Certifications](../web-app/business-ops/certifications)

### 3.4 Proof of Delivery (POD), Service Completion Records & Automated Customer Emails
**Why it matters for Fleet & Field Service:** Capturing a customer's signature and photo at drop-off or repair completion and emailing them a branded PDF receipt automatically eliminates payment delays and "never received" disputes.

**How to configure it:**
1. Open **Left Menu → Records** and from the **Operational Report Templates** pack, enable *Delivery Run Report*, *Bus/Route End-of-Day Summary*, or *Job / Service Completion* (including customer signature & photo capture offline in Unit/Responder).
2. Under **Department Menu → Workflows** ([Workflows](../web-app/workflows)), add an automated workflow on *Call Closed* to email the customer's billing/receiving contact a proof-of-delivery summary automatically.

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [External Signatures](../web-app/signatures/external) · [Workflows](../web-app/workflows)

### 3.5 Announcements for Drivers & Technicians
**Why it matters:** Drivers are on the road before the office opens and do not read long messages.

- **[Announcements](../web-app/announcements):** Publish *Snow chains required on the mountain routes* for the drivers, starting before the first departure and ending in the evening. A driver has to tap it away before they see their jobs.
- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Use it for a breakdown van that is not always staffed: *Technician at the depot* `300`, *Technician on call at home* `1800`. The nearest-units board then shows the real time.

---

## Step 4 — Optional Paid Add-Ons Valuable for Delivery, Transit & Field Service

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Readiness Pro (DOT Out-of-Service Lockouts & Meter-Based Fleet Maintenance)
- **Value for Fleet & Field Service:** Keeps your fleet DOT-compliant and prevents costly roadside breakdowns. When a driver fails brakes, tires, steering, or liftgate on their morning **Pre-Trip Checklist**, **Readiness Pro** immediately places the vehicle **Out of Service** (preventing dispatch) and creates a tracked mechanic **Work Order**. Also automates odometer/engine-hour preventive maintenance (oil every 5,000 miles, brakes every 20,000 miles, annual DOT inspections) directly from vehicle readings.
- **How to configure it:** Activate Readiness Pro under **Subscription & Billing**, enable *Create a work order on failure* and *Place unit out of service* on Pre-Trip checklists, and set mileage/hour service schedules under **Work Orders** & **Equipment Service**.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

### Paid Add-On: Business Ops (Customer Quotes, Job Invoicing, Stripe Payments & Route Margin)
- **Value for Fleet & Field Service:** Connects completed deliveries, field repairs, and dedicated shuttle contracts directly to revenue without re-keying tickets into separate billing software:
  - **Rate Cards & Standing Contracts:** Bill flat job rates, hourly technician labor, mileage tiers, wait time, and parts with per-customer Net 30/45 Billing Profiles and tax rules.
  - **Quotes (Bids) & Stripe Online Payments:** Send branded PDF service quotes, invoice completed jobs with **Stripe** one-click payment links, and monitor AR Aging automatically.
  - **Field Costing & Route Profitability:** Track driver compensation and per-mile fuel/maintenance costs against revenue so you know which routes and commercial contracts actually make money.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Invoicing](../web-app/business-ops/invoicing) · [Online Payments](../web-app/business-ops/online-payments) · [Bids & Deployment Wizard](../web-app/business-ops/bids-and-deployment-wizard) · [Field Costing](../web-app/business-ops/field-costing)

### Paid Add-On: Workforce Pro (Depot Shift Logs, Supervisor Review, Tasks & Driver Injury Logs)
- **Value for Fleet & Field Service:** Runs signed day/night **Shift Logs** between depot dispatchers (tracking delayed trucks, dock closures, and red-tagged vehicles), routes failed pre-trip checks to fleet managers via **Supervisor Review**, assigns follow-up customer **Tasks**, and logs OSHA driver injuries under **Wellness & Exposures**.
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Shift Logs](../web-app/workforce-pro/shift-logs) · [Supervisor Review](../web-app/workforce-pro/supervisor-review)

### Paid Add-On: Private Inbound Dispatch Number & Enhanced AI (Customer Job & Breakdown Line)
- **Value for Fleet & Field Service:** Gives commercial accounts and stranded drivers a dedicated SMS/phone dispatch line whose texts become pending jobs on the **Dispatcher Desk**, with AI job classification from **Enhanced AI** (guided voice intake also needs Enhanced AI). Multi-depot keypad routing and multilingual support are part of the planned hosted [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake) preview; availability depends on your number, region, and approved capabilities.
- **Full setup & usage guide:** [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) · [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake)

### Paid Add-On: Push-to-Talk (PTT) & Resgrid Relay, plus LMS Add-On
- **Push-to-Talk (PTT) & Resgrid Relay:** Hands-free in-cab voice channels with Bluetooth PTT buttons (no expensive radio towers) and LTE radio bridging for Rapid Radios / Diga-Talk+. *Guide:* [Voice & Audio](../web-app/voice-audio) · [Relay for Fleet & Delivery](../apps/relay/use-cases.md#delivery-transit-and-field-service).
- **LMS Add-On:** Runs annual defensive driving, hazmat handling, wheelchair securement, and liftgate safety courses with automated overdue alerts and verifiable compliance certificates. *Guide:* [LMS Add-On Overview](../web-app/trainings/lms/index.md).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and valid depot geofences.
- [ ] Every vehicle is created as a Unit with required Driver seat and optional GPS tracker binding.
- [ ] One multi-stop **Route** runs end-to-end in the **Unit** app with geofence stop check-ins verified.
- [ ] A simulated brake failure on the **Pre-Trip Checklist** places the vehicle *Out of Service* and opens a maintenance work order (if Readiness Pro active).
- [ ] CDL and DOT Medical certifications are enforced on the *Driver* role.
- [ ] One customer **Job/Service Completion** record and test invoice PDF are generated end-to-end.

Troubleshooting GPS drift, geofence check-ins, or tablet sync? See the [Troubleshooting Hub](../troubleshooting/overview).
