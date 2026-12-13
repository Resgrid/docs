---
sidebar_position: 7
title: Emergency Management / EOC
---

# Empty-to-Live Guide: Emergency Management Agency & EOC

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **county, municipal, tribal, university, or corporate Emergency Management office and Emergency Operations Center (EOC)** — coordinating multi-agency activations, Emergency Support Functions (ESFs), shelter operations, weather monitoring, resource requests, and FEMA/EMAC cost recovery.

---

## How Resgrid Maps to an Emergency Operations Center (EOC)

| Your Emergency Management Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **EOC Activation / Disaster Event** | **Call** + **Call Templates** (`Calls`, `Templates`) | Tracks monitoring, partial, and full activations, launches an automatic EOC chat channel, and binds ICS forms and resource orders. |
| **EOC Sections & ESF Desks (ESF-1–15)** | **Organizational Groups** (`Groups`) | Organizes Command, Operations, Planning, Logistics, Finance/Admin, and each ESF desk with section chiefs as Group Admins. |
| **Primary EOC / Alternate EOC / Warehouse** | **Station Groups** (`Groups`) | Stores physical coordinates, cache inventory locations, and facility readiness checklists. |
| **Mobile Command / Generator / Comms Trailer** | **Units** (`Units`) | Tracks deployable physical assets (not EOC desks — keep desks as Groups!). |
| **SitReps, ICS Forms & Damage Assessments** | **Records + Incident Back Office** | Standardizes EOC Duty Logs, ESF Status Reports, Rapid Damage Assessments, and full ICS 202–260 forms numbered per incident. |
| **Partner Fire / EMS / Law Visibility** | **Department Links** (`Department → Links`) | Connects local partner Resgrid departments so the EOC map displays regional units and active calls in real time. |

---

## Step 1 — Core Department Foundation & Data Classification

### 1.1 Configure Department Settings & Security Policy

Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Tri-County Emergency Management dashboard showing Laura Hart, active EOC activation, Setup Wizard, and live status controls](/img/setup-guides/tricounty-em-dashboard.png)

| Setting | Recommended Value | What It Does & How It Impacts Your EOC |
|---|---|---|
| **Organization Type** | *Emergency Management / EOC* | Aligns Admin Assist setup guidance with EOC/ICS workflows. |
| **Time Zone & 24-Hour Time** | Local zone + **24-Hour On** | Standardizes operational periods, SitRep cutoffs, and FEMA time logs. |
| **Disable Auto-Available** | **On** | Keeps activated EOC staff and deployed assets from flipping back to *Available* after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Activation staffing is managed deliberately by operational period shifts. |
| **Data Classification & Policy** | *Government / CUI* preset (`Security → Security Policy`) | Enforces MFA, audit retention, and strong session lifetimes for FOUO/CUI emergency data. |
| **Modules** | Enable Calls, Mapping, Shifts, Calendar, Documents, Notes, Records, Inventory, Checklists, Incident Back Office, Weather Alerts, and Department Links. | Keeps the EOC workspace complete without clutter. |

---

## Step 2 — EOC Sections, ESFs, Roles, Types & Activation Statuses

### 2.1 Configure Types & Priorities

Open **Department Menu → Types** ([Types Configuration](../web-app/types-configuration)):
- **Unit Types:** *Mobile Command Post*, *Comms / Generator Trailer*, *Hazmat Trailer*, *Drone / UAS*, *Support Vehicle*.
- **Call Types:** *EOC Activation*, *Severe Weather*, *Flood*, *Wildfire*, *Hazmat Release*, *Power Outage*, *Shelter Opening*, *Resource Request*, *Public Health*, *Planned Event*, *Exercise*.
- **Call Priorities:** *Emergency / Full Activation* (Critical Alert), *High / Partial Activation*, *Medium / Enhanced Monitoring*, *Routine / Steady State*.
- **Certification Types:** *ICS-100/200/300/400*, *IS-700/800*, *G-Series EOC Courses*, *Shelter Manager*, *Damage Assessor*, *PIO*.

### 2.2 Build Sections, ESFs & Custom Statuses

1. **Stations & Groups (`Groups`):** Create Station groups for *Primary EOC*, *Alternate EOC*, and *Logistics Warehouse*; create Organizational groups for each ICS Section (*Command*, *Operations*, *Planning*, *Logistics*, *Finance/Admin*) and each ESF (*ESF-1 Transportation* through *ESF-15 External Affairs*).
2. **Roles (`Personnel → Manage Roles`):** *EOC Manager*, *Section Chief*, *ESF Lead*, *Duty Officer*, *PIO*, *Liaison*, *Shelter Manager*, *Damage Assessor*, *Radio Operator*.
3. **Custom Statuses (`Department Menu → Custom Statuses`):** Assign clear **Meanings (Base Types)** on every option:
   - **Personnel:** *Activated (In EOC)* (`On Scene`), *Activated (Remote)* (`On Scene`), *Deployed to Field* (`Responding`), *Standing By* (`Available`), *Off Duty* (`Unavailable`).
   - **Units:** *Available* (`Available`), *Deployed* (`On Scene`), *En Route* (`Responding`), *Out of Service* (`Maintenance`).

---

## Step 3 — Staff, Partner Agencies & App Rollout

- **Staff & Partner Liaisons:** Invite core staff and external partner agency representatives (Resgrid users can belong to multiple departments and switch seamlessly under **Profile → Your Departments**).
- **Partner Directory & Links:** Load shelter operators, utilities, hospitals, and mutual-aid coordinators under [Contacts](../web-app/contacts) (with shelter capacity & shutoffs as Pre-Plans), build external [Distribution Lists](../web-app/distribution-lists) (`esf-leads@`, `shelters@`), and establish [Department Links](../web-app/department-links) with local fire/EMS agencies so their live units appear on your EOC map.
- **Roll Out the Resgrid Apps:**
  - **EOC Wall Displays → [Big Board](../apps/big-board):** Dedicated monitors for Active Incidents/Activations, ESF/Section Staffing, Regional Map, Weather, and Shift Roster.
  - **EOC Manager & Section Chiefs → [Incident Command (IC)](../apps/ic):** Live ICS organizational lanes, incident objectives, PAR check-ins, and chronological command log.
  - **EOC Call Center / Duty Desk → [Dispatch App](../apps/dispatch):** Multi-panel intake console with **Dispatcher Desk** for public damage reports and shelter inquiries.
  - **Field Damage Assessors & Liaisons → [Responder App](../apps/responder):** Offline damage assessment records with GPS-tagged photos, activation pages, and operational-period shift signups.

![Tri-County Emergency Management Calls Dashboard showing Level 2 EOC Activation - Riverbend Flood Watch, Mobile Command Post, and district map](/img/setup-guides/tricounty-em-calls.png)

---

## Step 4 — Activations, Weather Alerts, Call Center Desk & Incident Back Office

- **Activation Templates (`Department Menu → Templates`):** Build reusable templates for *Level 3 Monitoring*, *Level 2 Partial Activation*, and *Level 1 Full Activation* pre-targeting the right section groups and ESF roles.
- **Weather Alerts (`Department Menu → Weather Alerts`):** Subscribe to every county NWS zone; route *Warnings* to the Duty Officer and log *Watches* to EOC Notes.
- **Public Damage / EOC Call Center (`Dispatcher Desk` + `Dedicated Number`):** During activations, enable [Dispatcher Desk](../web-app/dispatcher-desk) with sign-up call-taker shifts per operational period, **Allow duty without a shift** for spontaneous trained volunteers, and a [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) so residents can call or text storm damage directly into the dispatch queue ([Emergency Management Walkthrough](dispatcher-desk-scenarios#emergency-management)).
- **Extended Multi-Period Operations (`Incident Back Office`):** For multi-day disasters, activate [Incident Back Office](../web-app/incident-back-office/overview) to run formal Planning periods, Logistics resource requests & lodging, Finance budgets/procurement, Lifeline Coordination Boards, and Demobilization checklists.

![Incident Command board organizing active divisions, accountability check-ins, and incident objectives](/img/apps/ic/command-board.png)

---

## Step 5 — EOC Records, Warehouse Logistics, EMAC Finance & Readiness

- **EOC Records & ICS Forms (`Records`):** Publish *EOC Duty / Shift Log* (Quick Entry), *Agency / ESF Status Report* (Review Required per operational period), *Rapid Needs / Initial Damage Assessment* (retaining photo GPS coordinates), ICS 202/205/209/211/213RR/214/215/260 numbered **per incident**, and the *Exercise / AAR* pack. Use [Legal Holds & Disclosures](../web-app/records/legal-holds-and-disclosures) for post-disaster FOIA / public records compliance.
- **Warehouse Cache & Resource Orders (`Inventory`, `Orders`, `Checklists`):** Track cots, blankets, MREs, and bottled water as bulk inventory with reorder points; track generators, satellite phones, and radios as serialized assets; track external municipal loans via [Resource Orders](../web-app/resource-orders). Schedule monthly *EOC Readiness*, *Generator Load Test*, and annual *Shelter Site Inspection* checklists.
- **EMAC / State Cost Recovery (Free — `Business Ops → Deployment Finance`):** Record incoming and outgoing state/EMAC resource orders under [Deployment Finance](../web-app/business-ops/deployment-finance), collect daily time reports and expense receipts from Responder, and export reimbursement packages (plus [Cal OES MARS](../web-app/business-ops/cal-oes-mars) for California operational areas).
- **Certifications, Workforce Pro & Relay:** Track ICS-100–400/IS-700/800 free under [Certifications](../web-app/business-ops/certifications); assign after-action tasks and operational-period signed handovers with [Workforce Pro](../web-app/workforce-pro/index.md); and bridge EOC radio nets with [Resgrid Relay](../apps/relay/use-cases.md#emergency-management-and-eocs).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and MFA enforced on admin/EOC accounts.
- [ ] All ICS sections and ESFs exist as Groups with leads designated as Group Admins.
- [ ] Partial and Full Activation Call Templates and Weather Alert zones are verified.
- [ ] EOC Duty Log, ESF Status Report, and Rapid Damage Assessment definitions are published.
- [ ] At least one partner agency **Department Link** displays cleanly on the EOC map and **Big Board**.
- [ ] One tabletop activation runs end-to-end from Activation Call → IC Board → SitRep Record → AAR.

Troubleshooting partner visibility, alerts, or offline field assessments? Visit the [Troubleshooting Hub](../troubleshooting/overview).
