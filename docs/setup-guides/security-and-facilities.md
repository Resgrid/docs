---
sidebar_position: 9
title: Security & Facilities
---

# Empty-to-Live Guide: Security Company, Campus Security & Facilities Team

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **contract security company managing multiple client sites, a hospital/university/corporate campus security department, or an enterprise facilities response team**.

---

## How Resgrid Maps to Security & Facilities Operations

| Your Security / Facilities Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Client Account / Campus** | **Organizational Group** (`Groups`) | Groups multiple buildings or sites under one client so reports, chat, and permissions stay cleanly separated. |
| **Client Site / Building** | **Station Group** (`Groups`) | Holds the physical address, alarm-response geofence, assigned site supervisor (Group Admin), and post roster. |
| **Patrol Vehicle / Fixed Post** | **Unit** (`Units`) | Represents each roving patrol car, bike unit, K9, or fixed lobby post with live status and GPS/AVL tracking. |
| **Alarm / Escort / Maintenance Ticket** | **Call** (`Calls`) | Tracks alarm responses, trespass incidents, safety escorts, and urgent facility maintenance from dispatch through disposition. |
| **Guard Tour / Checkpoint Loop** | **Route** (`Mapping → Routes`) | Ordered patrol checkpoints with geofenced stop check-ins run directly from the **Unit** app. |
| **Daily Activity Report (DAR) / Incident Report** | **Records + Shift Logs** | Replaces paper clipboards with searchable patrol logs, incident statements, photo attachments, and nightly client PDF exports. |
| **Client Contracts & Event Quotes** | **Business Ops** (`Contracts`, `Bids`, `Invoicing`) | Tracks client contracts, rate cards (regular/OT/night/holiday), COI/bond compliance, standby quotes, and Stripe online invoicing. |

---

## Step 1 — Core Department Foundation & Client Isolation

### 1.1 Configure General Department Settings

Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Apex Patrol & Security dashboard showing Victor Grant, active calls, Setup Wizard, and live status controls](/img/setup-guides/apex-security-dashboard.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Operations |
|---|---|---|
| **Organization Type** | *Security / Facilities* | Tailors Admin Assist suggestions and workflow templates to security/facilities operations. |
| **Time Zone & 24-Hour Time** | Local zone + **24-Hour On** | Eliminates AM/PM errors across overnight guard shifts and incident timelines. |
| **Disable Auto-Available** | **On** | Prevents officers standing a multi-hour post or extended alarm response from reverting automatically after 1 hour. |
| **Personnel Staffing Reset** | **Off** (or at shift boundaries → *Off Duty*) | Keeps 3rd-shift overnight guards from being flipped off duty mid-shift. |
| **Suppress Notifications For** | Tick **Off Duty** | Stops off-shift officers from getting paged for routine alarms or escorts. |
| **Use Branding in Emails** | **On** (`Department → Profile`) | Ensures client patrol reports, bids, and invoices display your company logo and contact info. |
| **Personnel Location TTL** | `15` minutes (`Mapping Settings`) | Keeps roving patrol pins fresh on the operations center map without stale ghosts. |

### 1.2 Enforce Client Site Isolation & SSO

Open **Department Menu → Security & Permissions** ([Security & Permissions](../web-app/security-permissions)):
- Set **View Users** and **View Units** to **Group Only** when managing multiple external clients so guards at *Horizon Tech Campus* cannot view personnel or incidents at *Lakeside Medical Plaza*.
- Enable **SSO** (Entra ID, Okta, Google Workspace) and **MFA** under **Security → Security Policy** for supervisors and dispatchers.
- Restrict **Create / Close Calls** to *Admins, Dispatchers, & Site Supervisors* and **Delete Calls** to *Department Admins only* so incident records remain auditable.

---

## Step 2 — Types, Client Groups, Roles & Patrol Statuses

### 2.1 Configure Types, Priorities & Certifications

Open **Department Menu → Types** ([Types Configuration](../web-app/types-configuration)):
- **Unit Types:** *Patrol Vehicle*, *Fixed Post*, *Foot Patrol*, *Bike Patrol*, *Mobile Supervisor*, *K9*.
- **Call Types:** *Alarm Response*, *Suspicious Activity*, *Trespass*, *Safety Escort*, *Medical Assist*, *Fire Alarm*, *Access Control / Lockout*, *Facilities Maintenance*, *Welfare Check*.
- **Call Priorities:** *Emergency* (Critical Alert — overrides Do Not Disturb), *Urgent* (high tone), *Routine* (quiet tone for lock-ups and maintenance).
- **Certification Types:** *State Guard Card / Security License*, *First Aid / CPR / AED*, *Use of Force*, *Armed Endorsement & Firearm Requalification*, *Fire Warden*, *Forklift*.
- **Contact Note Types:** *Site Instructions*, *Key-Holder*, *Alarm Code* (restricted).

### 2.2 Create Client Groups, Site Geofences & Custom Statuses

1. **Stations & Groups (`Groups`):** Create an **Organizational** group per client, then a **Station** group per physical site with street address, site supervisor as **Group Admin**, and a drawn **Geofence** covering the property.
2. **Personnel Roles (`Personnel → Manage Roles`):** *Security Officer*, *Armed Officer*, *Site Lead*, *Mobile Supervisor*, *Dispatcher / SOC Operator*, *Fire Warden*.
3. **Custom Statuses (`Department Menu → Custom Statuses`):** Load the **Security** template and verify every option has a **Meaning (Base Type)**:
   - **Personnel:** *On Patrol* (`Available`), *At Post* (`Available`), *Responding* (`Responding`), *On Site* (`On Scene`), *On Break* (`Unavailable`), *Off Duty* (`Unavailable`).
   - **Units:** *Available / On Patrol* (`Available`), *Responding* (`Responding`), *On Site* (`On Scene`), *Out of Service* (`Maintenance` — protected from call-close resets!).

---

## Step 3 — Patrol Units, Guard Posts & App Rollout

### 3.1 Create Vehicles & Fixed Posts

Open **Units → New Unit** ([Units](../web-app/units)):
- Add one Unit per patrol vehicle (Role: *Officer*) and one per fixed lobby/gate post so dispatch sees coverage across every client contract at a glance.
- Bind fleet **Hardware GPS Trackers** under **Units → Tracking** ([Hardware GPS Tracking](../web-app/unit-tracking)) with priority above mobile GPS so the SOC always sees vehicle positions.

![Apex Patrol & Security Units screen showing Patrol 1 (On Site) and Post - Lobby Desk (On Patrol) organized by client site](/img/setup-guides/apex-security-units.png)

### 3.2 Roll Out the Resgrid Apps

- **Roving Vehicles & Fixed Post Tablets → [Unit App](../apps/unit):** Officers run checkpoint patrol **Routes**, update status (*Responding* → *On Site* → *On Patrol*), view indoor maps/gate codes, and complete shift-start vehicle & post-order checklists.
- **Individual Officers → [Responder App](../apps/responder):** Shift schedules, shift trades, open overtime pickups, critical alarm alerts, personal checklists, and DAR/Incident field records.
- **Security Operations Center (SOC) / On-Call Lead → [Dispatch App](../apps/dispatch):** Multi-panel dispatch console with alarm-response run cards, client intake queues, and **Dispatcher Desk** for rotating on-call dispatch phones.
- **SOC Video Wall → [Big Board](../apps/big-board):** Wall monitor showing active calls, patrol units with overdue status timers, and live multi-site map.

![Apex Patrol & Security Calls Dashboard showing live alarm responses, patrol unit statuses, and map pins](/img/setup-guides/apex-security-calls.png)

---

## Step 4 — Dispatch, Indoor Maps, Patrol Routes & Dispatcher Desk

- **Alarm Import & Intake Channels:** Forward alarm-monitoring emails via [Call Import](../web-app/call-import), route Microsoft Teams or email facility tickets through [Intake Channels](../web-app/intake-channels/overview), or let tenants/students text a [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number).
- **Dispatcher Desk (Free):** If officers take turns carrying the dispatch phone, enable [Dispatcher Desk](../web-app/dispatcher-desk) with **Dispatchers must be on a shift** cleared so whoever signs in receives incoming texts, facility tickets, and scheduled lock-ups ([Security & Facilities Walkthrough](dispatcher-desk-scenarios#security-facilities)).
- **Run Cards (`Calls → Run Cards`):** Create a Closest-Unit auto-dispatch card for *Alarm Response* (1 Patrol Vehicle) and add a *First Aid / CPR* role automatically for *Medical Assist*.
- **Indoor Maps & Site Pre-Plans:** Upload campus/building floor plans with access doors and muster points under [Indoor Maps](../web-app/indoor-maps) and store dogs, access hazards, and key-holders as **Alert Notes** under [Contacts](../web-app/contacts).
- **Patrol Routes (`Mapping → Routes`):** Build checkpoint routes per client site with geofence radii; officers run them from the **Unit** app so every checkpoint visit is timestamped automatically.

---

## Step 5 — Records, Readiness, Compliance & Client Billing

- **DAR & Incident Records (`Records`):** From the **Operational Report Templates** pack, publish *Security Patrol Log* (Quick Entry, group-scoped per site) and *Security Incident Report* (Review Required, involved persons restricted). Use [Reports & Exports](../web-app/records/reports-and-exports) + [Workflows](../web-app/workflows) to email clients a nightly patrol PDF automatically.
- **Checklists, Work Orders & Inventory (`Readiness`):** Schedule *Patrol Vehicle Start-of-Shift* (Unit, each shift), *Post Orders Acknowledgement* (Group), and *Weekly Lighting & Camera Audit* with **Create a work order on failure** (Readiness Pro) so broken locks or cameras become tracked [Work Orders](../web-app/work-orders). Track radios, body cams, keys, and uniforms in [Inventory](../web-app/inventory).
- **Guard License Enforcement (Free — `Business Ops → Certifications`):** Enforce *State Guard Card* (0-day grace) on the *Security Officer* role and *Armed Endorsement* on *Armed Officer* so an expired guard cannot be assigned.
- **Contracts, Rate Schedules, Bids & Invoicing (Business Ops):** Store one standing [Contract](../web-app/business-ops/contracts-and-compliance) per client site with COI/bond compliance docs and custom [Rate Schedules](../web-app/business-ops/rate-schedules) (regular, OT, night/holiday premiums, 4-hour minimums). Quote event security via [Bids & Deployment Wizard](../web-app/business-ops/bids-and-deployment-wizard), collect online payments with [Invoicing](../web-app/business-ops/invoicing), and run monthly margin reports under [Labor & Costing](../web-app/business-ops/workforce).
- **Workforce Pro (Optional):** Use [Shift Logs](../web-app/workforce-pro/shift-logs) for signed guard-to-guard DAR handovers and [Supervisor Review](../web-app/workforce-pro/supervisor-review) for failed facility audits.
- **Resgrid Relay (Optional):** Bridge radio channels or LTE PTT talk groups (Diga-Talk+, Rapid Radios) to Resgrid PTT and record transmissions ([Relay for Security & Facilities](../apps/relay/use-cases.md#security-and-facilities)).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and valid site geofences.
- [ ] **Group Only** isolation tested with two officer logins from different client sites.
- [ ] Every patrol vehicle and fixed post exists as a Unit with active shift staffing.
- [ ] One test alarm call dispatches the closest patrol unit and logs disposition notes.
- [ ] One patrol checkpoint **Route** is completed end-to-end in the **Unit** app.
- [ ] Guard Card certification enforcement is active on the *Security Officer* role.
- [ ] One nightly *Security Patrol Log* record is finalized and exported.

Need to troubleshoot missing alerts, offline patrol sync, or GPS drift? Visit the [Troubleshooting Hub](../troubleshooting/overview).
