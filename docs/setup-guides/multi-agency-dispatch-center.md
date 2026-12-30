---
sidebar_position: 15
title: Multi-Agency Dispatch Center
---

# Empty-to-Live Guide: Multi-Agency Dispatch Center

This step-by-step guide takes a brand-new, empty Resgrid department and builds a **county/regional 911 dispatch center (PSAP), mutual-aid coordination center, or shared regional dispatch service** that pages, monitors, and coordinates **multiple independent fire, EMS, rescue, and emergency-management agencies** — while preserving every member agency's complete autonomy over its own roster, apparatus, internal records, and NERIS reporting.

Every relevant core module (Department Links needs an eligible plan for the center and every linked agency) and optional **Paid Add-On** (including **Private Inbound Dispatch Number**, **Enhanced AI Multilingual Dispatch Intake**, **Push-to-Talk (PTT) / Relay**, **Workforce Pro**, **Incident Back Office**, **Business Ops**, **Advanced Data Protection**, **LMS**, and **Enterprise SSO/SCIM**) has its own dedicated section explaining **why it matters for a regional dispatch center**, **how to configure it**, and where to read the full setup & usage guide.

---

## How Resgrid Maps to a Multi-Agency Dispatch Center

| Your Dispatch Center Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Regional Dispatch Center / PSAP** | **Center Department** (its own Resgrid account) | Houses your telecommunicators, dispatch shifts, Dispatcher Desk queue, regional weather zones, and center Big Board displays. |
| **Member Fire / EMS / Rescue Agencies** | **Agency Departments** (each its own Resgrid account) | Every member agency keeps full control of its own personnel, units, custom statuses, records, billing, and NERIS ID. |
| **Cross-Agency Dispatch & Live Status Feed** | **Department Links** (`Department → Links`) | Connects the center to each member agency with explicit directional permissions (dispatch calls *to* agencies; read live unit/personnel status *from* agencies). |
| **Call-Taker Queue & Staggered Break Rules** | **Dispatcher Desk + Intake Channels** | Offers incoming calls, texts, and partner intake requests one-at-a-time to free on-duty dispatchers with minimum-staffing break protection. |
| **Regional Mutual-Aid Moves & Move-Ups** | **Resource Orders** (`Orders`) | Requests specific unit types across member agencies (e.g., *2 Tenders to Station 4*), tracks fills, and audits releases. |
| **Workstation Console & Video Wall** | **Dispatch App + Big Board** | Gives every dispatcher a multi-panel console across linked agencies and displays regional unit readiness on center wall monitors. |

---

## Step 1 — Center Department Settings, Security & Dispatcher Roles

### 1.1 Configure the Center Department & Strict PSAP Security
Create a dedicated **Center Department** (separate from any individual fire or EMS agency), open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)), and follow **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:

| Setting | Recommended Value | What It Does & How It Impacts Your Comm Center |
|---|---|---|
| **Organization Type** | *Dispatch Center / PSAP* | Optimizes Admin Assist checks and dispatch-first navigation defaults. |
| **Time Zone & 24-Hour Time** | Regional time zone + **24-Hour On** | Aligns CAD call timestamps, radio logs, and shift handovers across every member agency. |
| **Disable Auto-Available** | **On** | Ensures on-console dispatchers stay marked on-console for their full 8- or 12-hour shift. |
| **Unit Status Timers** | Warn 3 min / Alert 5 min (`Dispatch Settings`) | Highlights linked member apparatus in amber/red on center consoles if a truck hasn't marked en route after paging. |
| **Security Policy** | Enforce **2FA / MFA** for every dispatcher & supervisor | Meets CJIS/PSAP governance expectations for cross-agency dispatch authority. |

### 1.2 Modules & Terminology
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)**:
- Turn **On** Dispatch, Shifts, Mapping, Contacts, Protocols, Certifications, Resource Orders, Weather Alerts, Chat, Messages, Notes, Documents, and Workforce Pro (if using shift logs/hiring).
- Keep non-dispatch operational modules (like *Fire Protection* or *Hydrants*) switched **Off** in the Center Department so dispatchers see a clean, uncluttered console — each member agency manages its own station modules inside its own Resgrid department.

---

## Step 2 — Console Groups, Dispatcher Roles, Shared Types & Shifts

### 2.1 Create Dispatch Centers (Station Groups) & Shift Pods (Organizational Groups)
Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create **Station Groups** for your physical facilities (*Primary PSAP — County EOC* and *Backup Comm Center*) with addresses and geofences.
2. Create **Organizational Groups** for dispatch squads or desk pods (*A-Shift Dispatch*, *B-Shift Dispatch*, *Fire/EMS Desk*, *Call-Taker Desk*), assigning each Shift Supervisor as **Group Admin**.
3. **Agencies without their own Resgrid department:** Link agencies that have one with **Department Links** (Step 3.1). For the others (a helicopter service, a neighboring county), keep their units in a group with **External resources** ticked, so the consoles and the video wall count only the units you dispatch. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Set Up Dispatcher Roles, Permissions & Regional Call Standards
Follow **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**, **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**, and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- **Personnel Roles:** *Center Director*, *Desk Supervisor*, *Senior Dispatcher / CTO*, *Dispatcher (Call-Taker)*, *Backup / On-Call Dispatcher*.
- **Role Permissions (`Security → Permissions`):** Grant **Dispatch App Login**, **Create Call**, and **Close Call** to *Dispatcher* and *Desk Supervisor*; restrict **Manage Links** and **Department Settings** to *Center Director*.
- **Align Regional Call Types & Priorities Across Member Agencies:** Before linking agencies, agree on a concise regional list of Call Types (*Structure Fire*, *EMS Alpha/Bravo/Charlie/Delta/Echo*, *MVC with Entrapment*, *Wildland / Brush*, *Mutual Aid Move-Up*) and Call Priorities (*Emergency / Priority 1*, *Urgent / Priority 2*, *Non-Emergency / Priority 3*) so every dispatcher sees identical labels regardless of which agency they page.
- **Invite Your Telecommunicators:** Onboard all full-time and relief dispatchers via **Invite** or **Bulk Import**, verify every dispatcher's phone/email, and set up dispatch-only status labels (*On Console*, *Break / Relief*, *Supervisor*, *Off Duty*) following **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**.

### 2.3 Build 24/7 Dispatch-Only Shifts
Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)**:
- Create your 24/7 day/night or Pitman/Panama rotations under **Shifts** ([Rotation Guides](../web-app/shifts-rotation-guides)) with **This shift takes dispatchers** switched **On**.
- Assigning dispatchers to dispatcher-enabled shifts unlocks **Dispatcher Desk** coverage enforcement, staggered meal/break planning, and real-time console seat tracking.

---

## Step 3 — Core Multi-Agency Capabilities

### 3.1 Connect Every Member Agency via Department Links (Eligible Plans Required)
**Why it matters for Dispatch Centers:** Member fire departments and ambulance services refuse to give up ownership of their own rosters, trucks, or NERIS reports. **Department Links** gives your dispatch center seamless single-pane dispatch and live regional unit visibility while keeping every agency's data legally and operationally separate.

**Before you start:** Department Links is plan-gated. The dispatch center **and every participating agency** need plans that support links — a department on the Free Plan cannot create or accept one, even if the center is on a paid plan ([Department Links](../web-app/department-links)).

**How to configure it:** Each participating agency completes its own operational guide ([Fire](fire-department), [Volunteer Fire](volunteer-fire-department), [911 EMS](ems-agency), [SAR](search-and-rescue)). Then open **Department Menu → Links → New Link** ([Department Links](../web-app/department-links)):

![Department Links configuration page connecting a dispatch center to member agencies](/img/web-app/links/index.png)

1. Generate an invite link from the **Center Department** to each member agency (each agency's admin accepts and confirms sharing).
2. Configure directional permissions on every link:
   - **Calls (`Center → Agency`):** Lets dispatchers signed into the Center Department dispatch calls directly into the target agency — automatically triggering *that agency's* call numbering, run cards, priority alert tones, CAD notes, and NERIS incident records!
   - **Units & Personnel Status (`Agency → Center`):** Feeds live apparatus statuses, GPS positions, and staffing counts from every agency onto the Center's **Dispatch** console, **Mapping** view, and **Big Board**.
   - **Link Permissions:** Grant the Center *Create Call* (and optionally *Close Call* if your center handles call closure; otherwise agencies close their own calls).

*Full setup & usage guide:* [Department Links](../web-app/department-links)

### 3.2 Dispatch Workstations, Big Board Video Walls & Cross-Agency Run Cards
**Why it matters for Dispatch Centers:** High-volume centers need keyboard-fast multi-monitor consoles for every telecommunicator and an at-a-glance situational video wall so supervisors immediately spot delayed responses, stripped districts, or severe weather entering the county.

**How to configure it:**
1. **Every Dispatcher Position → [Dispatch App](../apps/dispatch)** (desktop Electron or browser across dual monitors): Dispatchers sign into the **Center Department**, view linked agencies' units and active calls side by side, pick linked agency targets on **New Call**, inspect call-triage protocols, and monitor live unit status timers.
2. **Comm Center Video Wall → [Big Board](../apps/big-board):** Mount one or more 4K wall monitors displaying countywide active calls, every linked agency's unit board with amber/red en-route timer warnings, live regional map, and active NWS **Weather Alerts**.
   - *Keep a regional map readable:* set agency boundaries to **Show** and dense layers to **Hide** under **Mapping → Layers → Layers on call maps**. Each console and wall monitor then keeps its own choice of layers. See [Clear a crowded map](../how-tos/map-layer-visibility).
3. **Regional Run Cards (`Calls → Run Cards`):** Configure center-side or agency-side [Run Cards](../web-app/run-cards) for multi-alarm structure fires, highway entrapments, and automatic mutual-aid box alarms so dispatchers recommend the exact right apparatus mix in one click.

![Resgrid Dispatch Console on a workstation showing Active Calls, Units, live Map, Activity Log, Personnel, Notes, and PTT bar](/img/apps/dispatch/console.png)

![Resgrid Big Board wall display showing Calls, Units, Personnel, regional Map, and live summary counters](/img/apps/bigboard/home.png)

*Full setup & usage guide:* [Dispatch App](../apps/dispatch) · [Big Board](../apps/big-board) · [Run Cards](../web-app/run-cards)

### 3.3 Dispatcher Desk, Minimum-Staffing Break Planner & Intake Channels (Included Free)
**Why it matters for Dispatch Centers:** During storms or simultaneous incidents, incoming non-emergency requests, partner transfers, and call-taker queues pile up fast — and unplanned meal breaks can accidentally leave the floor understaffed. **Dispatcher Desk** routes incoming work fairly one-at-a-time to free on-console dispatchers while enforcing supervisor-approved minimum staffing.

**How to configure it:** Open **Shifts → Dispatcher Desk → Dispatcher Desk Settings** ([Dispatcher Desk](../web-app/dispatcher-desk#desk-settings)):
1. Turn on **Route work to on-duty dispatchers** (it is **Off** by default, and nothing is offered to dispatchers until it is on), tick the work types under **Send to the desk**, and click **Save settings**. On each dispatch shift's **Dispatch roster**, tick **Desk supervisor** for two dispatchers.
2. Set **Minimum available** (for example, `4`; a shift's own **Minimum on desk** replaces it during that shift) and switch **Prevent breaks below the minimum** to **On**.
3. At shift change, Desk Supervisors click **Plan Breaks** to automatically stagger 30- and 60-minute lunches across the entire shift without ever dipping below minimum floor coverage.
4. Route each source deliberately so partner requests never page responders by accident:
   - **Partner requests:** Once [Intake Channels](../web-app/intake-channels/overview) are turned on for your department (they are rolling out in stages), create an email channel for each partner agency, or connect a partner web form through a **Signed webhook** channel. Intake channels always create pending calls for the desk.
   - **CAD / alarm email feeds:** Calls sent to the department's [dispatch import email](../web-app/call-import) go out **immediately** by default. If dispatchers should review them first, set **Emailed calls** to **Save as pending** in Dispatcher Desk Settings ([Email call mode](../web-app/dispatcher-desk#email-call-mode)).

![Dispatcher Desk board showing on-duty telecommunicators, active offers, queue depth, and break coverage](/img/web-app/dispatcher-desk/desk-board.png)

*Full setup & usage guide:* [Dispatcher Desk](../web-app/dispatcher-desk) · [Multi-Agency Walkthrough](dispatcher-desk-scenarios#multi-agency) · [Intake Channels](../web-app/intake-channels/overview)

### 3.4 Cross-Agency Resource Orders, Regional Comms, Certifications & Reporting (Included Free)
**Why it matters for Dispatch Centers:** When a working fire or county flood drains one district, your center needs an auditable mutual-aid move-up process, instant coordination with every agency chief, verified dispatcher credentials, and transparent monthly dispatch statistics.

**How to configure it:**
- **Cross-Agency Resource Orders (`Orders`):** Raise formal mutual-aid orders (*2 Water Tenders to Station 4*, *1 ALS Medic Move-Up to District 2*) under [Resource Orders](../web-app/resource-orders). Member agencies fill orders with named units, every acceptance and release is timestamped, and sending agencies can link the same order to **Deployments → External Orders** for state/FEMA cost recovery.
- **Regional Coordination & Weather:** Create a `regional-chiefs` channel in **Chat** (keeping incident-specific channels isolated inside each owning agency), configure a `chiefs@` [Distribution List](../web-app/distribution-lists), subscribe the center to all regional NWS **Weather Alerts** ([Weather Alerts](../web-app/weather-alerts)), and run monthly [Communication Tests](../web-app/communication-tests) per agency.
- **Dispatcher Certifications (Free):** Track *APCO/IAED Telecommunicator*, *EMD/EFD*, *CPR*, and *CJIS Security* certifications free under [Certifications](../web-app/business-ops/certifications) with automatic 60/30/14-day renewal alerts.
- **Regional Reporting & Call-Taking Protocols:** Keep agency incident/NERIS records inside each owning agency; use center **Reports** for call volumes, dispatch-to-en-route times, and dispatcher workload, schedule member agencies' [Reports & Exports](../web-app/records/reports-and-exports) to a regional summary mailbox, and publish EMD/EFD call-taking checklists and [Dispatch Case Reviews](../web-app/protocols/dispatch-case-reviews) under [Protocols](../web-app/protocols/).

*Full setup & usage guide:* [Resource Orders](../web-app/resource-orders) · [Certifications](../web-app/business-ops/certifications) · [Protocols](../web-app/protocols/) · [Reports](../web-app/reports)

### 3.5 Announcements & Wall Screens
**Why it matters:** Dispatchers change over at three different times, and a missed procedure change affects every agency you serve.

- **[Announcements](../web-app/announcements):** Publish *CAD maintenance from 02:00 to 02:30, take calls on paper* for the *Dispatcher* role. Give the shift supervisors' role the **Publish Announcements** permission, so that they do not need an administrator at night. Announcements reach your own department's members only; linked agencies publish their own.
- **[New calls full screen](../apps/big-board#call-alerts):** On the video wall leave the station on **No station**. When several calls come in together, the screen rotates through them.
- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Ask each agency for its real times and enter them in **that agency's** department: volunteer stations with crews at home need another number than staffed ones.

---

## Step 4 — Optional Paid Add-Ons Valuable for Multi-Agency Dispatch Centers

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Private Inbound Dispatch Number & Enhanced AI (Multilingual 24/7 Intake & AI Triage) — *High-Impact for PSAPs & Regional Centers*
- **Value for Multi-Agency Dispatch Centers:** Gives your center a dedicated inbound voice and SMS dispatch number integrated right into **Dispatcher Desk** — and with **Enhanced AI**, transforms how your floor handles surge volumes and non-English callers:
  - **AI Overflow & Text Triage:** When all dispatchers are tied up during a storm or mass-casualty incident, Enhanced AI immediately engages incoming SMS texters to collect exact location, callback number, and nature of emergency, queuing a clean structured summary for the next free dispatcher to accept.
  - **Multilingual Voice & Text Translation (Hosted Preview):** Reporters use their preferred language while dispatchers read and reply in English inside the **Dispatch** app. This is part of the planned hosted [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake) capability for **private site reporting**, as is multi-site keypad routing; availability depends on your number, region, and approved capabilities. It is not an emergency call-taking channel: immediate threats to life or property go through the site's emergency procedure and the appropriate emergency services.
  - **AI Email & Intake Enrichment:** Automatically extracts structured addresses, call types, and caller details from messy alarm-company or partner intake emails.
- **How to configure it:** Activate **Private Inbound Dispatch Number** and **Enhanced AI** under **Subscription & Billing**, provision your center's dedicated SMS/voice number under **Department Menu → Call Settings → Private Inbound Dispatch Number** (guided voice intake needs Enhanced AI), and, where the hosted preview is available to you, enable **Multilingual Dispatch Intake** with your region's supported languages and AI overflow rules.

![Multilingual Dispatch Intake settings configuring automatic real-time caller translation and AI triage rules](/img/web-app/intake-channels/multilingual-settings.png)

![Dispatch App text thread showing live two-way multilingual SMS intake integrated directly into Dispatcher Desk](/img/apps/dispatch/desk-text-thread.png)

- **Full setup & usage guide:** [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) · [Multilingual Dispatch Intake](../web-app/intake-channels/multilingual-dispatch-intake)

### Paid Add-On: Push-to-Talk (PTT) & Resgrid Relay (Regional Radio Bridge, Hosted CAD SMTP & Tone-Out)
- **Value for Multi-Agency Dispatch Centers:** Bridges VHF/UHF/P25 regional tactical and dispatch talkgroups directly into Resgrid **Push-to-Talk (PTT)** channels so dispatchers and mutual-aid responders on mobile devices share crystal-clear live audio with full recording. Even better, self-hosted regional centers can run a single **[Resgrid Relay](../apps/relay/use-cases.md#multi-agency-dispatch-centers)** server in hosted mode to:
  - Route county CAD dispatch emails into **every linked member agency** on your own domain ([SMTP Dispatch](../apps/relay/smtp-dispatch)),
  - Trigger station two-tone / QC-II alerting ([Dispatch Tone-Out](../apps/relay/dispatch-tone-out)), and
  - Record every regional radio transmission for QA and public-records requests ([Audio Recorder](../apps/relay/recorder)).
- **Full setup & usage guide:** [Voice & Audio](../web-app/voice-audio) · [Relay for Multi-Agency Dispatch Centers](../apps/relay/use-cases.md#multi-agency-dispatch-centers) · [Radio Bridge](../apps/relay/radio-bridge)

### Paid Add-On: Workforce Pro (Signed Shift Handovers, Hiring Assistant Overtime, Shift Bids & QA Tasks)
- **Value for Multi-Agency Dispatch Centers:** Comm centers live and die by overtime fairness, shift continuity, and QA follow-through. Workforce Pro provides:
  - **Signed Shift Handover Logs (`Shift Logs`):** Outgoing Desk Supervisors log active road closures, radio tower outages, agency apparatus out-of-service notices, and pending callbacks; incoming supervisors sign off digitally at shift change.
  - **Hiring Assistant & Shift Bids:** Fills unexpected dispatcher call-outs using fair, auditable overtime-rotation callout lists and runs annual seniority-based shift bidding without paper binders.
  - **Supervisor Tasks & QA Follow-Ups:** Tracks citizen callback follow-ups, call-review coaching items, and radio-console maintenance tickets to verifiable completion.
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Shift Logs](../web-app/workforce-pro/shift-logs) · [Hiring Assistant](../web-app/workforce-pro/hiring-assistant) · [Shift Bids](../web-app/workforce-pro/shift-bids) · [Tasks](../web-app/workforce-pro/tasks)

### Paid Add-On: Business Ops (Member-Agency Shared-Dispatch Billing & Cost Allocation)
- **Value for Multi-Agency Dispatch Centers:** If your shared dispatch authority bills participating fire districts, ambulance services, or municipalities per dispatched call, per capita, or on a monthly/quarterly retainer, **Business Ops** automates **Rate Schedules**, **Standing Interlocal Contracts**, **Invoicing**, and **Online/ACH Payment** tracking directly from Resgrid call counts — eliminating manual quarterly billing reconciliations.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Invoicing](../web-app/business-ops/invoicing) · [Rate Schedules](../web-app/business-ops/rate-schedules)

### Paid Add-On: Incident Back Office (Countywide Disaster & Multi-Agency EOC Escalation)
- **Value for Multi-Agency Dispatch Centers:** When a tornado, wildfire, or regional grid failure overwhelms normal 911 operations, **Incident Back Office** lets center leadership spin up a formal multi-agency **Command, Planning, Logistics, and Finance/Coordination** back office — tracking regional shelter status, IAPs, mutual-aid requests, and FEMA cost recovery without disrupting day-to-day 911 call-taking.
- **Full setup & usage guide:** [Incident Back Office Overview](../web-app/incident-back-office/overview) · [Coordination & EOC](../web-app/incident-back-office/coordination)

### Paid Add-On: Advanced Data Protection (ADP), LMS Add-On & Enterprise SSO/SCIM
- **Advanced Data Protection (ADP):** Encrypts a [defined set of fields](../web-app/data-protection#what-is-protected--and-what-is-not) with department-owned keys — caller details in call names, natures, notes and addresses, contacts, and Records narratives and restricted fields — with step-up verification and an audit of every protected read. Call numbers, priorities, statuses and timestamps stay plaintext. Legal holds and FOIA/public-records requests are part of **Records**, not ADP. *Guide:* [Advanced Data Protection](../web-app/data-protection) · [Legal Holds & Disclosures](../web-app/records/legal-holds-and-disclosures).
- **LMS Add-On:** Delivers mandatory annual **APCO / IAED EMD continuing education**, CAD software updates, and digital **CTO (Communications Training Officer) Task Books** for new dispatcher hires. *Guide:* [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Skills & Task Books](../web-app/trainings/skills-and-task-books).
- **Enterprise Plan (SSO & SCIM):** Connects your county/municipal **Microsoft Entra ID** or **Okta** directory so telecommunicators authenticate with government SSO and separated staff lose cross-agency dispatch access automatically. *Guide:* [Enterprise SSO & SCIM](../enterprise/sso-overview).

---

## Go-Live Verification Checklist

- [ ] **Center Department** configured with 24-hour time, **2FA/MFA** enforced, and **This shift takes dispatchers** enabled on all 24/7 dispatch shifts.
- [ ] Every member agency connected via **Department Links** with both directional permissions verified (`Center → Agency` test call dispatched; `Agency → Center` live unit status visible on console).
- [ ] Regional Call Type and Priority names aligned across every member agency and mirrored in shared **Run Cards**.
- [ ] **Dispatch App** dual-monitor workstations and **Big Board** video-wall monitors verified showing linked agency apparatus, active calls, and regional **Weather Alerts**.
- [ ] **Dispatcher Desk** minimum-staffing rule and **Plan Breaks** verified across a live shift handover (plus **Dedicated Number** / **Multilingual Enhanced AI** tested if enabled).
- [ ] One cross-agency **Resource Order** created, filled by a member agency, and returned end-to-end.

Need help troubleshooting linked unit visibility, break coverage rules, or cross-agency call routing? Visit the [Troubleshooting Hub](../troubleshooting/overview).
