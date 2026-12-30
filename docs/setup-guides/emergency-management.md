---
sidebar_position: 7
title: Emergency Management / EOC
---

# Empty-to-Live Guide: Emergency Management Agency & EOC

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **county, municipal, tribal, university, or corporate Emergency Management office and Emergency Operations Center (EOC)** — coordinating multi-agency activations, Emergency Support Functions (ESFs), shelter operations, weather monitoring, resource requests, public/partner intake, and FEMA/EMAC cost recovery.

Every relevant Resgrid feature — both **included core capabilities** and **optional Paid Add-Ons** (especially **Incident Back Office**, **Private Inbound Dispatch Number**, **Enhanced AI**, **Business Ops**, **Readiness Pro**, **ADP**, **PTT**, **LMS**, and **Enterprise SSO**) — has its own section explaining **why it adds value to an EOC**, **how to configure it**, and where to read the full setup & usage guide.

---

## How Resgrid Maps to an Emergency Operations Center (EOC)

| Your Emergency Management Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **EOC Activation / Disaster Event** | **Call** + **Call Templates** (`Calls`, `Templates`) | Tracks monitoring, partial, and full activations, launches an automatic EOC chat channel, and binds ICS forms and resource orders. |
| **EOC Sections & ESF Desks (ESF-1–15)** | **Organizational Groups** (`Groups`) | Organizes Command, Operations, Planning, Logistics, Finance/Admin, and each ESF desk with section chiefs as Group Admins. |
| **Primary EOC / Alternate EOC / Warehouse** | **Station Groups** (`Groups`) | Stores physical coordinates, cache inventory locations, and facility readiness checklists. |
| **Mobile Command / Generator / Comms Trailer** | **Units** (`Units`) | Tracks deployable physical assets (not EOC desks — keep desks as Organizational Groups!). |
| **SitReps, ICS Forms & Damage Assessments** | **Records + Incident Back Office** | Standardizes EOC Duty Logs, ESF Status Reports, Rapid Damage Assessments, and full ICS 202–260 forms numbered per incident. |
| **Partner Fire / EMS / Law Visibility** | **Department Links** (`Department → Links`) | Connects local partner Resgrid departments so the EOC map displays regional units and active calls in real time. |

---

## Step 1 — Core Department Foundation & Security Policy

### 1.1 Configure Department Settings & Government Security Policy
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Tri-County Emergency Management dashboard showing Laura Hart, active EOC activation, Setup Wizard, and live status controls](/img/setup-guides/tricounty-em-dashboard.png)

| Setting | Recommended Value | What It Does & How It Impacts Your EOC |
|---|---|---|
| **Organization Type** | *Emergency Management* | Aligns Admin Assist setup guidance with EOC/ICS workflows. |
| **Time Zone & 24-Hour Time** | Local zone + **24-Hour On** | Standardizes operational periods, SitRep cutoffs, and FEMA time logs. |
| **Disable Auto-Available** | **On** | Keeps activated EOC staff and deployed assets from flipping back to *Available* after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Activation staffing is managed deliberately by operational period shifts. |
| **Data Classification & Policy** | *Government / CUI* preset (`Security → Security Policy`) | Enforces 2FA/MFA, audit retention, and strong session lifetimes for FOUO/CUI emergency data. |

### 1.2 Modules, Terminology & Role-Based Access
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)** and **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- **Modules:** Turn **On** Calls, Mapping, Shifts, Calendar, Documents, Notes, Records, Inventory, Checklists, Weather Alerts, Public Conditions, People Counts, Department Links, Resource Orders, and Incident Back Office.
- **Terminology (Optional):** Rename *Calls* to *Activations* and *Contacts* to *Partner Agencies* so municipal/ESF liaisons immediately recognize EOC vocabulary.
- **Permissions:** Limit **Create / Close Activations** to *EOC Manager, Duty Officer & Admins*; set **Delete** to *Admins only*; require **2FA** for all accounts.

---

## Step 2 — EOC Facilities, ESF Groups, Roles, Types & Statuses

### 2.1 Build Facilities (Station Groups) & ESFs / ICS Sections (Organizational Groups)
Need help distinguishing Station vs. Organizational Groups? Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create **Station Groups** for physical facilities: *Primary EOC*, *Alternate EOC*, *Logistics Warehouse*, and *Primary Shelter Hub* (with street addresses so they hold Inventory caches and facility checklists).
2. Create **Organizational Groups** for each ICS Section (*Command*, *Operations*, *Planning*, *Logistics*, *Finance/Admin*) and each Emergency Support Function (*ESF-1 Transportation* through *ESF-15 External Affairs*), assigning Section Chiefs / ESF Leads as **Group Admins**.
3. **Partner agencies' units:** For resources you coordinate but do not command (public works, utilities, a neighboring county), create a separate group and tick **External resources**. The EOC wall shows your own resources by default; turn on **Show external resources** on the joint-command display. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Configure Types, Priorities, Activation Templates & Roles
Follow **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)** and **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**:
- **Unit Types:** *Mobile Command Post*, *Comms / Generator Trailer*, *Hazmat Trailer*, *Drone / UAS*, *Support Vehicle*.
- **Call Types:** *EOC Activation*, *Severe Weather*, *Flood*, *Wildfire*, *Hazmat Release*, *Power Outage*, *Shelter Opening*, *Resource Request*, *Public Health*, *Planned Event*, *Exercise*.
- **Call Priorities:** *Emergency / Full Activation* (Critical Alert), *High / Partial Activation*, *Medium / Enhanced Monitoring*, *Routine / Steady State*.
- **Call Templates:** Build 1-click templates for *Level 3 Monitoring*, *Level 2 Partial Activation*, and *Level 1 Full Activation* pre-targeting the right Section Groups and ESF Roles.
- **Personnel Roles:** *EOC Manager*, *Section Chief*, *ESF Lead*, *Duty Officer*, *PIO*, *Liaison*, *Shelter Manager*, *Damage Assessor*, *Radio Operator*.

### 2.3 Configure Activation Statuses, Deployable Assets & Staff Onboarding
Follow **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**, **[Adding Units & Crew Roles](../how-tos/units-and-crew-roles)**, and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- **Personnel Statuses:** *Activated (In EOC)* (`On Scene`), *Activated (Remote)* (`On Scene`), *Deployed to Field* (`Responding`), *Standing By* (`Available`), *Off Duty* (`Unavailable`).
- **Unit Statuses:** *Available* (`Available`), *Deployed* (`On Scene`), *En Route* (`Responding`), *Out of Service* (`Maintenance`).
- **Partner Liaisons:** Invite core county staff plus municipal, utility, Red Cross, and hospital liaisons. *(Users who already have Resgrid accounts at local fire/EMS agencies link seamlessly and switch under **Your Departments**.)*
- **Roll Out the Resgrid Apps:**
  - **EOC Wall Displays → [Big Board](../apps/big-board):** Dedicated screens for Active Activations, ESF/Section Staffing, Regional Map, Weather Alerts, and Shift Roster.
  - **EOC Manager & Section Chiefs → [Incident Command (IC)](../apps/ic):** Live ICS organizational lanes, incident objectives, PAR check-ins, and chronological command log.
  - **EOC Call Center / Duty Desk → [Dispatch App](../apps/dispatch):** Multi-panel intake console with **Dispatcher Desk** for public damage reports and shelter inquiries.
  - **Field Damage Assessors & Liaisons → [Responder App](../apps/responder):** Offline GPS-tagged damage assessment records, activation pages, and operational-period shift signups.
  - **Mobile Command Post / Trailers → [Unit App](../apps/unit):** Live AVL tracking, mobilization status, and trailer readiness checks.

![Tri-County Emergency Management Calls Dashboard showing Level 2 EOC Activation - Riverbend Flood Watch, Mobile Command Post, and district map](/img/setup-guides/tricounty-em-calls.png)

---

## Step 3 — Core Operational Features for Emergency Management & EOCs

### 3.1 Regional Situational Awareness: Department Links, Weather Alerts & Mapping
**Why it matters for EOCs:** During fast-moving floods, wildfires, or ice storms, the EOC needs live visibility into municipal fire/EMS calls, NWS warnings, evacuation polygons, and shelter/POD locations without calling each chief on the phone.

**How to configure it:**
1. **Department Links (`Department Menu → Department Links` — *Eligible Plans Required*):** Establish inbound links from local Resgrid fire, EMS, and SAR agencies so their active calls and units display directly on the EOC map and Big Board. Department Links is plan-gated: the EOC and every linked partner agency must be on a plan that supports links (the Free Plan does not).
2. **Weather Alerts (`Left Menu → Weather Alerts`):** Subscribe to every county NWS forecast zone; route *Warnings* immediately to the Duty Officer and log *Watches* to EOC Notes.
3. **POIs, Layers & Partner Directory (`Mapping` & `Contacts`):** Map every shelter, Point of Distribution (POD), sandbag site, hospital, and critical infrastructure facility as POIs; upload floodplains and evacuation zones as Map Layers; build external [Distribution Lists](../web-app/distribution-lists) (`esf-leads@`, `shelters@`, `mayors@`).
4. **What each screen shows:** Clear **On by default** on flood and evacuation zones, then switch on the hazard you are working on each EOC display (**Configure Dashboard → Map**). One wall can show the flood zones while another shows shelters and PODs. See [Clear a crowded map](../how-tos/map-layer-visibility).

*Full setup & usage guide:* [Department Links](../web-app/department-links) · [Weather Alerts](../web-app/weather-alerts) · [Mapping](../web-app/mapping) · [Contacts](../web-app/contacts)

### 3.2 Shelter Capacity, Public Conditions & EOC Operational Shifts
**Why it matters for EOCs:** Tracking live shelter occupancy (beds used vs. capacity) and publishing real-time public status (cooling centers, boil-water notices, road/facility status) reduces call-center overload while keeping EOC staff rotating cleanly on 12-hour operational periods.

**How to configure it:**
1. **People Counts (`Left Menu → People Counts`):** Set up live headcount trackers for each emergency shelter or warming/cooling center so Shelter Managers update headcounts from Responder and the EOC sees real-time capacity thresholds.
2. **Public Conditions (`Left Menu → Public Conditions`):** Publish simple public-facing readiness/advisory status banners (*Normal*, *Watch*, *Shelters Open*) embeddable on your county website.
3. **Operational Period Shifts & Emergency Recall:** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)** to create 12-hour Day/Night **Signup Shifts** for EOC activation periods, and configure [Callbacks & Emergency Recall](callbacks-and-emergency-recall) to alert ESF leads immediately when escalating to Level 1.

*Full setup & usage guide:* [People Counts](../web-app/people-counts) · [Public Conditions](../web-app/public-conditions) · [Shifts](../web-app/shifts)

### 3.3 EOC Call Center & Partner Intake (Dispatcher Desk + Intake Channels)
**Why it matters for EOCs:** Disasters flood email inboxes, web forms, Teams/Slack channels, and phone lines with municipal resource requests and resident damage reports. Funneling them into one vetted **Dispatcher Desk** queue guarantees zero requests fall through the cracks.

**How to configure it:**
1. Turn on **[Dispatcher Desk](../web-app/dispatcher-desk)** with operational-period call-taker shifts and **Allow duty without a shift** enabled for spontaneous trained volunteers ([Emergency Management Desk Walkthrough](dispatcher-desk-scenarios#emergency-management)).
2. Connect email, web form, or chat **[Intake Channels](../web-app/intake-channels/overview)** so incoming partner requests land automatically as Pending items offered to free EOC call-takers.

*Full setup & usage guide:* [Dispatcher Desk](../web-app/dispatcher-desk) · [Intake Channels](../web-app/intake-channels/overview)

### 3.4 EOC Records, ICS Forms, FOIA Disclosures & Legal Holds
**Why it matters for EOCs:** Post-disaster FEMA Public Assistance audits, state after-action reviews, and public records (FOIA) requests demand cleanly numbered ICS forms, GPS-verified damage photos, and tamper-proof preservation holds.

**How to configure it:**
1. Open **Left Menu → Records** and publish *EOC Duty / Shift Log* (Quick Entry), *Agency / ESF Status Report* (Review Required per operational period), *Rapid Needs / Initial Damage Assessment* (retaining photo GPS coordinates offline in Responder), ICS 202/205/209/211/213RR/214/215/260 numbered **per incident**, and the *Exercise / AAR* pack.
2. Configure **[Legal Holds & Disclosures](../web-app/records/legal-holds-and-disclosures)** so your PIO / County Counsel can fulfill public records requests cleanly with redactions and audit trails.

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [Legal Holds & Disclosures](../web-app/records/legal-holds-and-disclosures)

### 3.5 Warehouse Cache, Mutual-Aid Resource Orders, Readiness Checks & EMAC Time
**Why it matters for EOCs:** Knowing how many cots, blankets, MREs, generators, and satellite phones are actually in the warehouse — and proving monthly generator load tests — determines whether your EOC opens smoothly at hour zero.

**How to configure it:**
1. **Inventory & Resource Orders (`Inventory` & `Resource Orders`):** Track cots, blankets, MREs, and bottled water as bulk inventory with reorder points; track generators, satellite phones, and radios as **Serialized Assets**; fulfill municipal equipment loans via [Resource Orders](../web-app/resource-orders).
2. **Checklists & Certifications (`Checklists` & `Certifications`):** Schedule monthly *EOC Readiness*, *Generator Load Test*, and annual *Shelter Site Inspection* checklists; track *ICS-100/200/300/400*, *IS-700/800*, *Shelter Manager*, and *PIO* credentials free under [Certifications](../web-app/business-ops/certifications).
3. **EMAC & Disaster Time Tracking (Free — `Deployment Finance`):** Track incoming/outgoing state & EMAC orders and collect daily time reports + receipts in Responder for reimbursement exports ([Deployment Finance](../web-app/business-ops/deployment-finance)).

*Full setup & usage guide:* [Inventory](../web-app/inventory) · [Resource Orders](../web-app/resource-orders) · [Checklists](../web-app/checklists)

### 3.6 Announcements & EOC Alert Screens
**Why it matters:** An activation brings in people from other agencies who do not read your internal mail, and everybody has to start from the same information.

- **[Announcements](../web-app/announcements):** Publish *Next operational period starts 06:00, new safety message in Documents* for the section chiefs half an hour before the briefing. The **Not closed yet** list tells you whom to call.
- **[New calls full screen](../apps/big-board#call-alerts):** On the EOC video wall leave the station on **No station**: every new call then comes up. Set **Time on each call** longer when the room reads several calls in a row.

---

## Step 4 — Optional Paid Add-Ons Valuable for Emergency Management & EOCs

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Incident Back Office — *Flagship Add-On for Multi-Day EOC Activations*
- **Value for Emergency Management:** Purpose-built for declared emergencies and multi-day disasters that outgrow single-shift dispatch. **Incident Back Office** gives your EOC dedicated NIMS/ICS desks for **Command**, **Planning** (operational periods, IAP compilation, ICS 211 Check-In, Demobilization), **Logistics** (resource requests, service tickets, responder lodging/feeding), **Finance/Admin** (budgets, procurement, timekeeping, disaster recovery closeout), and shared **Lifeline Coordination Boards** across utilities and partner jurisdictions.
- **How to configure it:** Activate Incident Back Office under **Subscription & Billing**, seed NIMS positions under **Incident Back Office → Positions**, configure your authority/agency profile under **Settings**, and click **Open an incident** linked to your EOC Activation Call when activating Level 2 or Level 1.
- **Full setup & usage guide:** [Incident Back Office Overview](../web-app/incident-back-office/overview) · [Activation](../web-app/incident-back-office/activation) · [Planning](../web-app/incident-back-office/planning) · [Logistics](../web-app/incident-back-office/logistics) · [Finance](../web-app/incident-back-office/finance) · [Coordination Boards](../web-app/incident-back-office/coordination)

![Incident Back Office Command Desk showing active multi-period incident summary, inbound/outbound queues, lodging, and open resource requests](/img/web-app/incident-back-office/command-desk.png)

### Paid Add-On: Private Inbound Dispatch Number & Enhanced AI (Multilingual Disaster Hotline)
- **Value for Emergency Management:** Gives residents and municipal partners a dedicated disaster SMS/voice intake number (**Private Inbound Dispatch Number**) with AI voice/text overflow triage and spam screening (**Enhanced AI**; guided voice intake needs it) straight into the EOC Dispatcher Desk — plus multi-site keypad routing and **Multilingual Translation** where the planned hosted [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake) preview is available for your number and region — critical for serving diverse communities during storms and evacuations.
- **How to configure it:** Provision your inbound number under **Department Menu → Call Settings → Private Inbound Dispatch Number**, activate **Enhanced AI**, configure your dispatcher language profiles and site routing menu, and connect it to Dispatcher Desk.
- **Full setup & usage guide:** [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) · [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake)

### Paid Add-On: Business Ops (FEMA/EMAC Cost Recovery, Cal OES MARS & Vendor Contracts)
- **Value for Emergency Management:** Converts deployment time reports, municipal equipment usage, and emergency vendor procurements into structured reimbursement packages — supporting **Cal OES MARS** for California operational areas, **Rate Schedules** (FEMA equipment rates), **Field Costing**, and emergency **Contracts & Compliance** tracking.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Field Costing](../web-app/business-ops/field-costing) · [Cal OES MARS](../web-app/business-ops/cal-oes-mars)

### Paid Add-On: Readiness Pro (EOC Facility, Generator & Mobile Command Maintenance)
- **Value for Emergency Management:** Guarantees backup generators, satellite trailers, HVAC systems, and radio caches never fail during an activation by turning failed monthly tests into tracked **Work Orders** and automated engine-hour/annual **Equipment Service** schedules.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

### Paid Add-On: Advanced Data Protection (ADP), Workforce Pro, LMS, PTT & Enterprise SSO
- **Advanced Data Protection (ADP):** Envelope-encrypts Access & Functional Needs (AFN) registries, shelter resident medical records, and sensitive county data with step-up MFA audit trails. *Guide:* [Advanced Data Protection](../web-app/data-protection).
- **Workforce Pro:** Runs signed EOC operational-period **Shift Logs** (eliminating lost shift-change handovers), tracks after-action corrective **Tasks**, and logs responder injuries/exposures. *Guide:* [Workforce Pro Overview](../web-app/workforce-pro/index.md).
- **LMS Add-On:** Manages countywide ICS/NIMS training programs, exercise attendance with QR check-in, verifiable certificates, and **External Learners** portals for municipal partners & CERT volunteers. *Guide:* [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [External Learners](../web-app/trainings/external-learners).
- **Push-to-Talk (PTT) & Resgrid Relay:** Resilient LTE/Starlink EOC voice nets plus radio bridging for regional mutual-aid channels. *Guide:* [Voice & Audio](../web-app/voice-audio) · [Relay for EOCs](../apps/relay/use-cases.md#emergency-management-and-eocs).
- **Enterprise Plan (SSO & SCIM):** Connects county Microsoft Entra ID / Okta for automated staff sign-in and deprovisioning. *Guide:* [Enterprise SSO & SCIM](../enterprise/sso-overview).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and MFA enforced on admin/EOC accounts.
- [ ] All ICS sections and ESFs exist as Groups with leads designated as Group Admins.
- [ ] Partial and Full Activation Call Templates and Weather Alert zones are verified.
- [ ] EOC Duty Log, ESF Status Report, and Rapid Damage Assessment definitions are published.
- [ ] At least one partner agency **Department Link** displays cleanly on the EOC map and **Big Board**.
- [ ] One tabletop activation runs end-to-end from Activation Call → IC Board → SitRep Record → AAR (with an Incident Back Office stage between the IC Board and the SitRep if your department holds that add-on).

Troubleshooting partner visibility, alerts, or offline field assessments? Visit the [Troubleshooting Hub](../troubleshooting/overview).
