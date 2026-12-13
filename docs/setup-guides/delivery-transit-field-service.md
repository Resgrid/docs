---
sidebar_position: 10
title: Delivery, Transit & Field Service
---

# Empty-to-Live Guide: Delivery, Transit & Field-Service Fleet

This step-by-step guide takes an empty Resgrid department and configures it for a **courier/delivery company, shuttle or paratransit operator, utility/HVAC/field-service fleet, or towing operation** — turning vehicles into tracked Units, jobs into Calls, multi-stop deliveries into geofenced Routes, and pre-trip inspections into automated maintenance workflows.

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

## Step 1 — Core Department Foundation & Dispatch Automation

### 1.1 Configure Department Settings

Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Metro Fleet Logistics dashboard showing Grace Park, active jobs, Setup Wizard, and status controls](/img/setup-guides/metro-fleet-dashboard.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Fleet |
|---|---|---|
| **Organization Type** | *Delivery / Transit / Field Service* | Tailors Admin Assist recommendations to fleet/dispatch workflows. |
| **Time Zone & Time Format** | Depot local zone (12h or 24h) | Keeps customer arrival promises, route logs, and driver shifts accurate. |
| **Disable Auto-Available** | **On** | Prevents long multi-hour delivery routes or field repairs from automatically marking a vehicle *Available* mid-job. |
| **Use Branding in Emails** | **On** (`Department → Profile`) | Places your company logo on customer proof-of-delivery emails and invoices. |
| **Unit Location TTL** | `30` minutes (`Mapping Settings`) | Keeps active fleet markers visible during brief rural dead zones. |

### 1.2 Configure Dispatch Settings

Open **Department Menu → Dispatch Settings**:
- **Default Call Statuses:** Dispatched → *En Route*; Released → *Available*.
- **Close Call When Last Unit Clears:** **On** (optional) to keep the active dispatch board uncluttered as jobs finish.
- **Rest Period:** `5` minutes so closest-unit auto-dispatch gives drivers a brief window between jobs.
- **Order by Driving ETA:** **On** so run cards pick the fastest-arriving truck, not just straight-line distance.

---

## Step 2 — Fleet Types, Job Priorities, Roles & Custom Statuses

### 2.1 Configure Types & Priorities

Open **Department Menu → Types** ([Types Configuration](../web-app/types-configuration)):
- **Unit Types:** *Delivery Van*, *Box Truck*, *Service Truck*, *Paratransit Van*, *Shuttle Bus*, *Tow Truck*.
- **Call Types:** *Delivery*, *Pickup*, *Field Service*, *Roadside Breakdown*, *Accident*, *Customer Escalation*.
- **Call Priorities:** *Emergency* (accident/safety — loud alert), *Urgent* (same-hour/breakdown), *Same-Day*, *Scheduled* (quiet).
- **Certification Types:** *CDL Class A/B*, *DOT Medical Card*, *Annual MVR*, *Forklift*, *Hazmat Endorsement*, plus vehicle *DOT Annual Inspection*, *Registration*, and *IFTA*.

### 2.2 Build Depots, Roles & Custom Fleet Statuses

1. **Depots (`Groups → New Group`):** Create one **Station** group per yard/depot with its address and service-area geofence; use **Organizational** groups for territories or major client contracts.
2. **Roles (`Personnel → Manage Roles`):** *Driver*, *Helper*, *Field Technician*, *Dispatcher*, *Depot Supervisor*, *Fleet Mechanic*.
3. **Custom Statuses (`Department Menu → Custom Statuses`):** Assign every vehicle status its **Meaning (Base Type)**:
   - *Available* (`Available`) · *Loading* (`Delayed`) · *En Route* (`Responding`) · *On Site / Delivering* (`On Scene`) · *Returning* (`Returning`) · *Breakdown* (`Unavailable`) · *Out of Service* (`Maintenance` — **never** cleared automatically when a job closes!).

---

## Step 3 — Vehicles, Hardware Trackers & App Rollout

### 3.1 Add Fleet Vehicles & Telematics

Open **Units → New Unit** ([Units](../web-app/units)):
- Create each vehicle with a required *Driver* role (plus *Helper* if applicable) and add [User Defined Fields](../web-app/user-defined-fields) for Plate, VIN, Payload Capacity, and Liftgate/Wheelchair Lift.
- Bind fleet **Hardware GPS Trackers** (Teltonika, Digital Matter, Traccar) under **Units → Tracking** ([Hardware GPS Tracking](../web-app/unit-tracking)) with priority above mobile GPS so dispatch tracks every vehicle even when tablets are docked.

![Metro Fleet Logistics Units page showing Van 14 (En Route) and Service Truck 3 (Available) organized under Central Depot and East Distribution Yard](/img/setup-guides/metro-fleet-units.png)

### 3.2 Deploy the Resgrid Apps

- **Every Vehicle Cab → [Unit App](../apps/unit):** Drivers run pre-trip checklists, launch multi-stop **Routes** with automatic geofence stop check-ins, snap delivery/repair photos, and tap *En Route → On Site → Available*.
- **Dispatch Desk → [Dispatch App](../apps/dispatch):** Dispatchers monitor live vehicle positions, active route progress (**Routes → Running**), pending service requests, and closest-truck recommendations.
- **Drivers & Field Techs → [Responder App](../apps/responder):** Shift schedules, timecards, training refreshers, and standalone job updates for technicians without a mounted tablet.
- **Depot Wall Screen → [Big Board](../apps/big-board):** Live fleet status, overdue route/stop alerts, and yard departure map.

![Metro Fleet Logistics Calls Dashboard showing live dispatch board and fleet unit locations](/img/setup-guides/metro-fleet-calls.png)

---

## Step 4 — Multi-Stop Routes, Ad-Hoc Jobs & Customer Pre-Plans

- **Planned Routes (`Mapping → Routes`):** Build reusable [Route Plans](../web-app/routes) with ordered customer stops, planned dwell times, depot start/end, and stop-order optimization. Attach routes directly to scheduled calls or start them from the **Unit** app — geofences check stops in and out automatically as trucks arrive.
- **Ad-Hoc Jobs & Call Templates (`Department Menu → Templates`):** Create job templates (*Delivery*, *Pickup*, *Service Call*) with [User Defined Fields](../web-app/user-defined-fields) for Order #, PO #, and Customer Reference.
- **Customer Directory (`Contacts`):** Import customer accounts with delivery dock notes and gate hours as **Alert Notes** so drivers see instructions automatically when dispatched.
- **Breakdown Run Card (`Calls → Run Cards`):** Set a Closest-Unit auto-dispatch rule for *Roadside Breakdown* → nearest available *Service Truck*.

---

## Step 5 — DOT Pre-Trip Checks, Meter Maintenance, Proof of Delivery & Invoicing

- **DOT Pre-Trip Checklists (`Checklists`):** Schedule *Vehicle Pre-Trip Inspection* (Unit, Each Shift, GPS location required; critical items: brakes, tires, lights, liftgate). With **Readiness Pro**, enable **Create a work order on failure** and **Place unit out of service** so an unsafe truck cannot be dispatched until cleared by maintenance.
- **Meter-Based Preventive Maintenance (Readiness Pro — `Work Orders`):** Schedule oil changes every 5,000 miles / 8,000 km and brake inspections every 20,000 miles driven automatically from vehicle odometer/tracker readings ([Work Orders](../web-app/work-orders)). Track filters, bulbs, wipers, and serialized handheld scanners in [Inventory](../web-app/inventory).
- **Proof of Delivery & End-of-Day Records (`Records`):** From the **Operational Report Templates** pack, enable *Delivery Run Report*, *Bus/Route End-of-Day Summary*, or *Job/Service Completion* (with customer signature and photo). Add a [Workflow](../web-app/workflows) on *Call Closed* to email the customer a proof-of-delivery PDF automatically.
- **DOT Certification Enforcement (Free — `Business Ops → Certifications`):** Enforce *CDL* + *DOT Medical Card* on the *Driver* role and *DOT Annual Inspection* on vehicles so expired drivers or uninspected trucks are blocked before dispatch.
- **Customer Invoicing & Route Costing (Business Ops):** Configure flat job rates, hourly technician rates, mileage, and parts under [Invoicing](../web-app/business-ops/invoicing) with Stripe online payment links, and track per-mile fuel/maintenance margins under [Field Costing](../web-app/business-ops/field-costing).
- **Workforce Pro & Relay (Optional):** Use [Supervisor Review](../web-app/workforce-pro/supervisor-review) for failed pre-trip checks, [Shift Logs](../web-app/workforce-pro/shift-logs) for day/night depot handovers, and [Resgrid Relay](../apps/relay/use-cases.md#delivery-transit-and-field-service) to bridge LTE PTT radios (Rapid Radios, Diga-Talk+) into the Dispatch console.

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and valid depot geofences.
- [ ] Every vehicle is created as a Unit with required Driver seat and optional GPS tracker binding.
- [ ] One multi-stop **Route** runs end-to-end in the **Unit** app with geofence stop check-ins verified.
- [ ] A simulated brake failure on the **Pre-Trip Checklist** places the vehicle *Out of Service* and opens a maintenance work order.
- [ ] CDL and DOT Medical certifications are enforced on the *Driver* role.
- [ ] One customer **Job/Service Completion** record and test invoice PDF are generated end-to-end.

Troubleshooting GPS drift, geofence check-ins, or tablet sync? See the [Troubleshooting Hub](../troubleshooting/overview).
