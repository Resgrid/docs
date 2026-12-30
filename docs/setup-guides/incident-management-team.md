---
sidebar_position: 8
title: Incident Management Team (IMT)
---

# Empty-to-Live Guide: Incident Management Team (IMT)

This step-by-step guide takes an empty Resgrid department and configures it for a **Type 1, Type 2, Type 3, or Type 4 All-Hazards IMT, Wildland IMT, Regional Command Team, or Large-Event Incident Management Team** that deploys for multi-day or multi-week operations — often onto another agency's incident — with formal ICS command boards, IAP packages, position task qualifications, and IROC/EMAC deployment finance.

Every useful Resgrid feature and **Paid Add-On** (including **Incident Back Office**, **Business Ops**, **LMS**, **Push-to-Talk**, **Readiness Pro**, and **Workforce Pro**) has its own dedicated section explaining **why it matters for an IMT**, **how to configure it**, and where to read the full setup & usage guide.

---

## How Resgrid Maps to an Incident Management Team

| Your IMT Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **ICS Sections (Command, Ops, Plan, Logs, Fin)** | **Organizational Groups** (`Groups`) | Organizes team roster by section so you can page or poll one section at a time. |
| **ICS Position Qualifications (ICT3, OSC3, DIVS…)** | **Personnel Roles + Certifications** | Drives role-based callouts and tracks NWCG / NIMS position task books and Red Card / WCT expiration dates. |
| **Standard ICS Organization Templates** | **Command Definitions** (`Department → Commands`) | Pre-built Type 3 Wildland, All-Hazards, and Planned Event command trees ready to instantiate on any incident. |
| **Live Command Board & Accountability** | **Incident Command (IC) App** | Runs tactical divisions/groups, PAR check-in timers, objectives, outside mutual-aid resources, and command transfers. |
| **IAP Forms (ICS 202–221) & Activity Logs (214)** | **Records + Incident Back Office** | Produces per-incident numbered ICS forms, compiled IAP packets, Planning periods, Logistics requests, and Demob checklists. |
| **IROC / EMAC Resource Orders & Time Reports** | **Deployment Finance** (`Business Ops`) | Links external resource orders to team rosters, captures daily time reports (DTRs) in Responder, and exports finance cost packages. |

---

## Step 1 — Core Department Foundation & Security

### 1.1 Configure Department Settings
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)):

| Setting | Recommended Value | What It Does & How It Impacts Your IMT |
|---|---|---|
| **Organization Type** | *Wildland Fire* or *Multi-Discipline Response* | Tailors Admin Assist suggestions to ICS/IMT workflows without restricting any module. |
| **Time Zone & 24-Hour Time** | Home jurisdiction + **24-Hour On** | Matches IAP operational period conventions (`0600–1800`, `1800–0600`). |
| **Disable Auto-Available** | **On** | **Essential for multi-day deployments** so assigned overhead never resets to *Available* after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Mobilization availability is updated intentionally by team members (or monthly rotation). |

### 1.2 Modules, Branding & Permissions
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)** and **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- **Modules:** Turn **On** Calls, Mapping, Records, Incident Back Office, Documents, Notes, Calendar, Checklists, Inventory, Shifts (for operational periods), Trainings, and Business Ops.
- **Permissions:** Limit **Create / Close Incidents** and **Command (IC) App Login** to *Admins, ICs & Section Chiefs*; limit **Delete Records** to *Admins only*; require **2FA** under **Security Policy**.

---

## Step 2 — ICS Sections, Position Roles, Types & Mobilization Statuses

### 2.1 Create Your Cache Hub & ICS Section Groups
Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create a **Station Group** for your **Team Cache / Mobilization Point** (physical street address for trailer/equipment inventory and mobilization staging).
2. Create **Organizational Groups** for *Command*, *Operations*, *Planning*, *Logistics*, and *Finance/Admin* with Section Chiefs as **Group Admins**.
3. **Agency resources on the incident:** Track crews that turn up for one incident with **Add outside resource** in the IC app. Use a group with **External resources** ticked only for partners you work with again and again. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Create Position Roles, Types & Mobilization Statuses
Follow **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**, **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**, and **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**:
- **Personnel Roles:** Create one capability role per ICS position (*ICT3*, *Deputy IC*, *OSC3*, *PSC3*, *LSC3*, *FSC3*, *SOF3*, *PIO3*, *LOFR*, *DIVS*, *SITL*, *RESL*, *COML*, *FACL*, *TIME*) plus *Trainee* so mobilization callouts can target exact open seats (and members qualified in multiple positions can hold multiple roles!).
- **Unit Types:** *Overhead Team*, *Command Trailer*, *Support Vehicle*, *Engine / Crew*.
- **Call Types & Priorities:** *Incident Assignment*, *Planned Event*, *Exercise*, *Standby*, *Mutual Aid* — with *Immediate Mobilization* (Critical Alert), *Standard Assignment*, and *Planned Event* priorities.
- **Custom Statuses (with Base Types):** *Available for Assignment* (`Available`), *En Route to Incident* (`Responding`, Destination: *Calls*), *Checked In / Assigned* (`On Scene`), *Demobilized* (`Returning`), *Unavailable* (`Unavailable`).

### 2.3 Add Cache Units, Onboard Multi-Agency Overhead & Roll Out Apps
Follow **[Adding Units & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Add your *Command Trailer*, *Comms Kit*, and *Support Vehicles* as Units.
- Invite team members from across your partner agencies (existing Resgrid users link cleanly and switch under **Your Departments**), verify their email & mobile contacts, and roll out:
  - **IC, Deputy IC & Section Chiefs → [Incident Command (IC) App](../apps/ic):** Primary tablet workspace for tactical divisions, outside mutual-aid resources, PAR check-in timers, objectives, tactical maps, and shift-change command transfers.
  - **All Team Overhead & Trainees → [Responder App](../apps/responder):** Mobilization polls, callout alerts, offline ICS-214 activity logs, daily time reports (DTRs), and go-kit checklists.
  - **ICP / Command Trailer Wall → [Big Board](../apps/big-board):** Live incident overview, checked-in overhead by section, weather alerts, and operational map.
    - *One map per screen:* each display keeps its own layers, so the operations screen can show divisions while the logistics screen shows drop points and staging. See [Clear a crowded map](../how-tos/map-layer-visibility).
  - **Planning / Logistics / Finance Desks → Web System ([Incident Back Office](../web-app/incident-back-office/overview)):** Full multi-period desks on laptops.

---

## Step 3 — Core Operational Features for IMTs (Included Free)

### 3.1 Reusable ICS Command Definitions & Live Command Board
**Why it matters for IMTs:** Rebuilding divisions, branches, staging areas, and command staff lanes from scratch at hour one wastes precious briefing time. Pre-built **Command Definitions** instantiate your entire Type 3 org tree onto an incident in seconds.

**How to configure it:**
1. Open **Department Menu → Commands** ([Command Definitions](../web-app/command-definitions)) and build reusable templates for *Type 3 Wildland*, *Type 3 All-Hazards*, and *Large Planned Event* with standard sections, branches/divisions, and required position roles.
2. When mobilized, open the active Incident Call in the **[Incident Command (IC) App](../apps/ic)**, apply the matching Command Definition, assign incoming units/outside resources, and start PAR/operational timers.

![Command Definitions page in the Web App showing reusable ICS command structures](/img/setup-guides/tricounty-em-command.png)

![Incident Command board displaying ICS lanes, Accountability (PAR) status, and Incident Objectives](/img/apps/ic/command-board.png)

*Full setup & usage guide:* [Command Definitions](../web-app/command-definitions) · [Incident Command (IC) App](../apps/ic)

### 3.2 Mobilization Availability Polling, Callbacks & Emergency Recall
**Why it matters for IMTs:** Confirming who can commit to a 14-day assignment (with supervisor approval from their home agency) before locking a roster saves hours of phone calls during urgent mobilizations.

**How to configure it:**
1. Send a **Message with Responses** (*Available for 14-day assignment departing 06:00? Yes / No / Limited*) under **Left Menu → Messages**, targeting all ICS sections or specific needed Roles.
2. For rapid team activation, configure multi-channel **[Callbacks & Emergency Recall](callbacks-and-emergency-recall)** so unresponsive primary positions escalate automatically to alternates.

*Full setup & usage guide:* [Messages](../web-app/messages) · [Callbacks & Emergency Recall](callbacks-and-emergency-recall)

### 3.3 Standard ICS Form Suite (ICS 202–260), IAP Compilation & AARs
**Why it matters for IMTs:** Keeping ICS 202, 203, 204, 205, 206, 208, 214, and 215A in scattered Word documents creates version chaos between Planning and Operations. Centralizing them in Resgrid **Records** gives every form per-incident numbering, officer approval, and clean IAP compilation.

**How to configure it:**
1. Open **Left Menu → Records** and from the **Incident Support (ICS Logistics, Finance & Administration)** template pack, enable **per-incident numbering** and publish:
   - *Objectives & Org:* ICS 202, 203, 204, 207 (**Review Required** — Planning Section Chief approves)
   - *Comms, Medical & Safety:* ICS 205, 205A, 206, 208, 215A
   - *Status & Logistics:* ICS 209, 210, 211, 213, 213RR, 215, 221, 260
   - *Activity & Finance:* ICS 214 (**Quick Entry** — every member per operational period, works offline in Responder), OF-286, OF-288, OF-296, SF-261.
2. Compile approved forms into each operational period's **IAP Package**, and publish the *Exercise / AAR* pack at demobilization.

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [Authoring & Review](../web-app/records/authoring) · [Reports & Exports](../web-app/records/reports-and-exports)

### 3.4 Go-Kit Readiness, Cache Inventory, NWCG/NIMS Certifications & External Orders (Free)
**Why it matters for IMTs:** Showing up at a remote ICP with dead printer toners, uncharged radios, or an overhead member whose Red Card or WCT expired stops mobilization cold.

**How to configure it:**
1. **Checklists & Inventory (`Checklists` & `Inventory`):** Schedule monthly *Personal Go-Kit* (Personnel), quarterly *Team Cache* (Group), and *Command Trailer Pre-Trip* (Unit) checklists; track laptops, plotters, Starlink kits, satellite phones, and cache radios as **Serialized Assets** issued per assignment.
2. **Qualifications (Free — `Business Ops → Certifications`):** Add NWCG/NIMS certs (*ICT3–FSC3*, *DIVS*, *STEN*, *Red Card*, *RT-130*, *WCT*, *ICS-300/400*) and link them to each ICS position role in **Warn Only** mode; run the **Compliance Report** before every fire/hurricane season.
3. **Deployment Finance & External Orders (Free — `Business Ops → Deployments`):** Enter IROC/EMAC resource orders under **Deployments → External Orders** to prefill rosters; overhead file daily time reports (DTRs) and travel receipts from **Responder**; Finance approves and exports clean PDFs & CSVs.

*Full setup & usage guide:* [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Certifications](../web-app/business-ops/certifications) · [Deployment Finance](../web-app/business-ops/deployment-finance)

### 3.5 Announcements for the Whole Team
**Why it matters:** Overhead arrives from different agencies and time zones, and nobody can be sure that everyone has read the last email.

- **[Announcements](../web-app/announcements):** Publish *Travel day moved to Thursday, new assembly point* for the roles that deploy, with a push notification. Use **Show it again to members who already closed it** when a detail changes that matters to everyone.
- **[Contact Method Verification](../web-app/contact-verification):** Members who are activated twice a year often have an old address on file. Ask for verification when you renew qualifications.

---

## Step 4 — Optional Paid Add-Ons Valuable for Incident Management Teams

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Incident Back Office — *Core Operational Engine for Type 1–4 IMTs*
- **Value for IMTs:** Purpose-built for the Planning, Logistics, and Finance/Admin workload of multi-week IMT assignments. Manages NIMS position catalogs, multi-agency **Participant Check-In (ICS 211)**, formal **Operational Periods**, **Logistics Resource Requests** (equipment, catering, lodging/base camp beds, service tickets), **Finance Budgets, Procurement & Time Certification**, **Coordination Boards**, and formal **Demobilization & Closeout Checklists** so every host-agency audit passes cleanly.
- **How to configure it:** Activate Incident Back Office under **Subscription & Billing**, seed standard NIMS positions under **Incident Back Office → Positions**, configure your team defaults under **Settings**, and open an incident linked to your Incident Assignment Call at mobilization.
- **Full setup & usage guide:** [Incident Back Office Overview](../web-app/incident-back-office/overview) · [Getting Started](../web-app/incident-back-office/getting-started) · [Planning](../web-app/incident-back-office/planning) · [Logistics](../web-app/incident-back-office/logistics) · [Finance](../web-app/incident-back-office/finance)

![Incident Back Office Finance Desk showing committed spend, time certification queues, procurement, budget, and disaster recovery tabs](/img/web-app/incident-back-office/finance-desk.png)

### Paid Add-On: Business Ops (EMAC/State Cost Recovery, Cal OES MARS & Field Costing)
- **Value for IMTs:** Turns approved daily time reports and vehicle/equipment usage into rate-calculated agency reimbursement invoices and cost-recovery packets — including native **Cal OES MARS** F-42 filings for California IMTs, multi-agency **Rate Schedules**, **Invoicing**, and **Field Costing** after-action cost summaries for host jurisdictions and FEMA Public Assistance.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Cal OES MARS](../web-app/business-ops/cal-oes-mars) · [Field Costing](../web-app/business-ops/field-costing) · [Contractor Billing](../web-app/business-ops/contractor-billing)

### Paid Add-On: Push-to-Talk (PTT) & Resgrid Relay (ICP Command Comms)
- **Value for IMTs:** Gives Command, Planning, Logistics, and Finance sections instant encrypted voice channels over Starlink or cellular data on arrival — before local radio caches are even programmed — while a go-kit laptop running **[Resgrid Relay](../apps/relay/use-cases.md#incident-management-teams)** bridges the host agency's command VHF/UHF channel into Resgrid PTT and archives all command audio.
- **Full setup & usage guide:** [Voice & Audio (PTT)](../web-app/voice-audio) · [Resgrid Relay for IMTs](../apps/relay/use-cases.md#incident-management-teams)

### Paid Add-On: LMS Add-On (Position Task Books & Qualification Currency)
- **Value for IMTs:** Digitizes **NIMS / NWCG Position Task Books (PTBs)** so trainees collect evaluator sign-offs on real incidents and exercises, tracks annual RT-130 and refresher classes with QR sign-in, and generates verifiable certificates across partner agencies.
- **Full setup & usage guide:** [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Skills & Task Books](../web-app/trainings/skills-and-task-books)

### Paid Add-On: Readiness Pro & Workforce Pro (Optional)
- **Readiness Pro:** Keeps mobile command trailers, generators, Starlink kits, and radio caches deployment-ready with scheduled preventive maintenance and automatic repair **Work Orders** when a pre-trip check fails. *Guide:* [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service).
- **Workforce Pro:** Tracks cross-section follow-up **Tasks**, signed operational-period **Shift Logs**, and team member injury/smoke exposure records under **Wellness & Exposures**. *Guide:* [Workforce Pro Overview](../web-app/workforce-pro/index.md).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and **Disable Auto-Available** is **On**.
- [ ] Every ICS position exists as a Role with NWCG/NIMS certifications linked.
- [ ] Standard *Command Definition* templates instantiate cleanly on the **Incident Command (IC)** tablet.
- [ ] ICS 202, 204, 205, 206, and 214 definitions are published with per-incident numbering.
- [ ] One tabletop exercise runs end-to-end: mobilization poll → Incident Call → IC Board → Incident Back Office Check-In → IAP Packet → DTR Approval → AAR.

Need help with offline form sync, IC board handoffs, or radio PTT? See the [Troubleshooting Hub](../troubleshooting/overview).
