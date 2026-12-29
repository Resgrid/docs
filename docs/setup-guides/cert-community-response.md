---
sidebar_position: 12
title: CERT & Community Response
---

# Empty-to-Live Guide: CERT & Community Response Team

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **Community Emergency Response Team (CERT), neighborhood preparedness group, auxiliary/reserve corps, faith-based disaster relief team, or volunteer fire police**.

Because community volunteers span a wide range of technical comfort and participate part-time, this guide prioritizes **simplicity, clean uncluttered screens, reliable alerting, easy training RSVPs, and grant-ready volunteer hour tracking** — while explaining every relevant core module and optional Paid Add-On clearly.

---

## How Resgrid Maps to a CERT / Community Program

| Your CERT / Volunteer Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Neighborhood Team / Squad** | **Organizational Groups** (`Groups`) | Groups volunteers by neighborhood or district so team leaders can message or activate their area. |
| **Meeting Point / Supply Trailer** | **Station Group + Units** | Stores the staging address/supply cache (Station Group) and tracks trailers or deployed CERT squads (Units). |
| **Disaster Activation / Community Event** | **Call + Calendar** | Uses **Calendar** (with RSVP/sign-up sheets) for classes and events, and **Calls** for real disaster activations. |
| **Basic CERT, CPR & Background Checks** | **Certifications (Free)** | Tracks expiration dates and automatically reminds volunteers 60/30/7 days before renewal. |
| **Damage Surveys & Communications Logs** | **Records (CERT Pack)** | Captures GPS-tagged damage assessments offline in **Responder** and tracks volunteer hours for FEMA/grant reporting. |

---

## Step 1 — Keep the Interface Clean, Simple & Private

### 1.1 Configure Department Settings & Hide Unused Modules
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)) and follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)**:

| Setting | Recommended Value | What It Does & How It Impacts Your Volunteers |
|---|---|---|
| **Organization Type** | *CERT* | Tailors Admin Assist guidance for volunteer community teams. |
| **Disable Auto-Available** | **On** | Keeps deployed CERT volunteers from resetting to *Available* mid-activation after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Respects members who mark themselves *Inactive* during travel or busy seasons. |
| **Suppress Notifications For** | Tick **Inactive** | Prevents inactive/seasonal members from receiving urgent activation pages. |
| **Modules** (`Module Settings`) | Turn **On** ONLY: Calls, Mapping, Personnel, Units, Messages, Calendar, Documents, Notes, Trainings, Checklists, Inventory, and Records. (Turn **Off** Shifts, Work Orders, Business Ops Invoicing, and advanced modules until needed.) | **Hiding unused modules keeps the sidebar and mobile app simple and welcoming for non-technical volunteers!** |
| **Terminology (Optional)** | Rename *Calls* → *Activations* and *Units* → *Squads / Trailers* | Makes every button immediately intuitive to community volunteers. |

### 1.2 Protect Volunteer Privacy & Prevent Accidental Alerts
Follow **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- Set **View Personal Info** to *Department Admins & Team Leaders* so volunteer home addresses and personal cell numbers stay private.
- Set **Create / Close Calls** to *Department Admins & Team Leaders* to prevent accidental all-team alerts.
- Set **Dispatch App Login** to *Admins & Communications / Net Control Role* only.
- Enable **2FA** under **Security Policy** for Program Coordinators and Department Admins.

---

## Step 2 — Neighborhood Groups, Roles, Types & Simple Statuses

### 2.1 Build Your Staging Hub (Station Group) & Neighborhood Teams (Organizational Groups)
Need help with the difference between Resgrid's two group types? Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create one **Station Group** for your **CERT Staging Hub / Supply Cache** (with its physical address so supply trailers and cache inventory live there).
2. Create **Organizational Groups** for each neighborhood, zone, or squad (*North Neighborhood*, *Downtown Squad*, *Campus CERT*) with each Team Leader designated as **Group Admin**.
3. **City units at joint events** *(optional)*: If you keep the city's fire or medical units in Resgrid, put them in a separate group and tick **External resources**, so volunteers' team leads see only CERT squads on the Dispatch and Big Board screens. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Create Simple Roles, Types & 3-Button Statuses
Follow **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**, **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**, and **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**:
- **Personnel Roles:** *CERT Member*, *Team Leader*, *Program Coordinator*, *Logistics*, *Communications (HAM/GMRS)*, *Medical / First Aid*.
- **Unit Types & Units:** Follow **[Adding Units & Crew Roles](../how-tos/units-and-crew-roles)** to add *CERT Squad*, *Supply Trailer*, and *Support Vehicle* units (for example, *CERT Trailer 1*, *Medical Booth Team*, *Traffic Squad A*).
- **Call Types & Priorities:** *Disaster Deployment*, *Damage Assessment*, *Shelter Support*, *Traffic / Crowd Control*, *Search Assist*, *Community Event* — with *Urgent* (Critical Alert), *Standard*, and *Planned* (quiet) priorities.
- **Custom Statuses (Keep Minimal & Clear — with Base Types!):**
  - **Personnel Status:** *Available* (`Available`) · *Deployed* (`On Scene`, Destination: *Calls*) · *Not Available* (`Not Responding`).
  - **Staffing:** *Active* (`Available`) · *Deployable This Week* (`On Call`) · *Inactive* (`Unavailable`).

---

## Step 3 — Hands-On Volunteer Onboarding & App Rollout

The single highest-leverage step for a CERT program is hosting a **20-minute hands-on onboarding workshop** during a monthly meeting — follow **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:

1. Invite volunteers in batches under **Department Menu → Invites** (or bulk import from your city spreadsheet via [Import & Migration](../web-app/import-and-migration/overview)).
2. Walk everyone together through installing **[Resgrid Responder](../apps/responder)** on their phone, signing in, allowing **Notifications**, and verifying both **Email & Mobile Number** ([Contact Verification](../web-app/contact-verification)).
3. Mark long-inactive volunteers **Hidden** or **Disabled** rather than deleting them (preserving historical training and FEMA grant hours) and run a seasonal [Communication Test](../web-app/communication-tests) to catch changed cell numbers.
4. For event net control or shelter command posts, equip coordinators with **[Resgrid Dispatch](../apps/dispatch)** (tablet/laptop), **[Resgrid Incident Command (IC)](../apps/ic)** (Team Coordinator tablet), and **[Resgrid Big Board](../apps/big-board)** (projector/TV).
   - *Event maps:* give an event layer its start and end date and leave it on **Same as other maps**. It appears on every map on the day and disappears afterwards. See [Clear a crowded map](../how-tos/map-layer-visibility).

![Resgrid Responder Home screen showing simple one-tap Status and Staffing buttons ideal for community volunteers](/img/apps/responder/home.png)

---

## Step 4 — Core Operational Features for CERT Programs (Included Free)

### 4.1 Calendar RSVPs, Event Signups & Volunteer Drills
**Why it matters for CERT:** Community volunteers thrive on well-organized monthly meetings, refresher drills, and city fair medical/traffic booths. Built-in RSVPs and capped sign-up slots replace messy email chains and external SignUpGenius links.

**How to configure it:**
1. Open **Left Menu → Calendar** ([Calendar](../web-app/calendar)) and create Calendar Types for *Training*, *Monthly Meeting*, *Community Event*, and *Deployment*.
2. Enable **Signup / RSVP** on every class and community event, and share your department's iCal link so volunteers subscribe in Google or Apple Calendar ([Calendar Sync](../how-tos/calendar-sync)).
3. For multi-hour festival or shelter rotations, optionally turn on **Signup Shifts** ([Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)) so volunteers claim 4-hour booth shifts directly from Responder.

*Full setup & usage guide:* [Calendar](../web-app/calendar) · [Shifts](../web-app/shifts)

### 4.2 Trainings, Field Operating Guides, Notes & Chat
**Why it matters for CERT:** Keeping FEMA CERT manuals, local GMRS/HAM frequency charts, shelter maps, and refresher quizzes inside Responder means volunteers actually read and reference them during a power outage or community drill.

**How to configure it:**
1. Upload your Field Operating Guide, radio plan, and sponsoring-agency MOU under **Left Menu → Documents** ([Documents](../web-app/documents)); pin staging codes and reminders in **Notes** ([Notes](../web-app/notes)).
2. Create short online refresher quizzes (triage, fire extinguisher safety, light search) under **Left Menu → Trainings** ([Trainings](../web-app/trainings/)) and assign the free **Member / Responder** orientation in [Resgrid Academy](../web-app/trainings/academy).
3. Use **Chat** channels (*#general*, *#team-leaders*, *#radio-net*) to keep volunteer chatter organized without sharing everyone's personal cell numbers.

*Full setup & usage guide:* [Trainings](../web-app/trainings/) · [Documents](../web-app/documents) · [Chat](../web-app/chat)

### 4.3 Disaster Activations, Sponsoring-City Links & Event Net Control (Dispatcher Desk)
**Why it matters for CERT:** During a severe storm, earthquake, or large parade, coordinators need to know who can deploy right now, monitor field safety check-ins, and route incoming requests cleanly without overwhelming one person's personal phone.

**How to configure it:** Follow **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**:
1. **Availability Polls & Activations:** Poll availability first via **Messages with Responses**, then launch a *Disaster Deployment* call targeting *CERT Member* roles or specific neighborhood groups — or receive activations directly from your city/county EOC through a [Department Link](../web-app/department-links).
2. **Welfare Check-In Timers:** Enable a **2-hour field check-in timer** on activations so deployed neighborhood teams check in regularly ([Check-In Timers](../web-app/call-checkin-timers)).
3. **Event Net Control (`Dispatcher Desk`):** At large parades, marathons, or county fairs, enable the free [Dispatcher Desk](../web-app/dispatcher-desk) on an event-day signup shift so 2 net-control volunteers receive incoming texts in the **Dispatch** app and route the nearest CERT squad ([CERT & Event Medical Walkthrough](dispatcher-desk-scenarios#cert-event)).

*Full setup & usage guide:* [Dispatch & Calls](../web-app/dispatch-calls) · [Dispatcher Desk](../web-app/dispatcher-desk) · [Department Links](../web-app/department-links)

### 4.4 CERT Damage Assessments, Community Risk Reduction, Cache & Grant Hours
**Why it matters for CERT:** Sponsoring cities and FEMA grants require verifiable volunteer hours, background-check/CPR currency, smoke-alarm outreach statistics, and GPS-tagged neighborhood damage surveys.

**How to configure it:**
1. **CERT Records Pack (`Left Menu → Records`):** Publish *CERT Damage Assessment* (retains GPS photo coordinates offline in Responder), *CERT Assignment Tracking*, and *CERT Activity / Communications Log* using the **Quick Entry** preset. Log community preparedness booths and smoke-alarm installs under [Community Risk Reduction](../web-app/records/community-risk-reduction).
2. **Supply Trailer Cache & Checklists (`Inventory` & `Checklists`):** Track helmets, vests, first-aid kits, batteries, and GMRS radios in [Inventory](../web-app/inventory) and schedule quarterly trailer/AED expiration checks under [Checklists](../web-app/checklists).
3. **Certifications & Grant Hours (Free — `Business Ops`):** Track *CERT Basic*, *CPR/AED*, *ICS-100/IS-700*, and *Background Checks* free under [Certifications](../web-app/business-ops/certifications) (*Warn Only* + 60-day reminders); log deployment hours free under [Deployment Finance](../web-app/business-ops/deployment-finance) to export CSV totals for grant matches and municipal reporting.
4. **Public Class Recruitment (`Connect`):** Publish public class and meeting calendars via [Resgrid Connect](../web-app/connect).

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [Community Risk Reduction](../web-app/records/community-risk-reduction) · [Certifications](../web-app/business-ops/certifications) · [Deployment Finance](../web-app/business-ops/deployment-finance)

### 4.5 Announcements for Volunteers
**Why it matters:** Most volunteers open the app a few times a year, and a drill must never be mistaken for a real activation.

- **[Announcements](../web-app/announcements):** Publish *Drill on Saturday: this is not a real activation* for everyone, starting on the morning of the drill and ending with it.
- **[Contact Method Verification](../web-app/contact-verification):** Volunteers join with an address they rarely read. Verify email and mobile together at the first meeting, while you can help.

---

## Step 5 — Optional Paid Add-Ons Valuable for CERT & Community Programs

Most smaller CERT programs thrive entirely on core Resgrid. Larger city/county CERT programs get substantial value from these optional **Paid Add-Ons** under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Push-to-Talk (PTT) Voice (with Optional Resgrid Relay)
- **Value for CERT:** Most community volunteers do not own expensive commercial radios or amateur radio licenses. **Resgrid PTT** gives every volunteer instant encrypted group voice communications right inside the Responder app during parades, shelters, and storms — with zero radio hardware to buy, program, or maintain. Sponsoring agencies can also run [Resgrid Relay](../apps/relay/use-cases.md#cert-and-community-response) to bridge GMRS/HAM/city repeaters or play spoken activation announcements.
- **How to configure it:** Enable PTT seats under **Subscription & Billing**, create *Event Ops* and *Net Control* channels under **Department Menu → Voice**, and test in Responder before your next parade or drill.
- **Full setup & usage guide:** [Voice & Audio (PTT)](../web-app/voice-audio) · [Resgrid Relay for CERT](../apps/relay/use-cases.md#cert-and-community-response)

### Paid Add-On: Private Inbound Dispatch Number (Neighborhood Storm / Event Help Line)
- **Value for CERT:** Gives residents or event staff one official non-emergency phone/SMS number during local storms, community fairs, or wellness-check drives — routing incoming texts straight to your CERT Net Control volunteers on the free **Dispatcher Desk** without exposing any volunteer's personal phone number.
- **Full setup & usage guide:** [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) · [Dispatcher Desk](../web-app/dispatcher-desk)

### Paid Add-On: LMS Add-On (Public Resident CERT Classes & Verifiable Certificates)
- **Value for CERT:** Large municipal CERT programs that train hundreds of residents every year can use the **LMS Add-On** to run public resident course sign-ups (**External Learners** portal), host online CERT hybrid modules, take QR attendance at Saturday practicals, and issue branded CERT graduation certificates with QR verification codes.
- **Full setup & usage guide:** [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Classes](../web-app/trainings/classes) · [External Learners](../web-app/trainings/external-learners)

### Paid Add-On: Incident Back Office (Optional — Sponsoring-City Multi-Day Shelter Operations)
- **Value for CERT:** If your team is frequently activated to staff Red Cross or municipal shelters for multi-day disasters, **Incident Back Office** gives coordinators formal ICS 211 check-in, operational-period shift rosters, supply requests, and demobilization tracking compatible with your county EOC.
- **Full setup & usage guide:** [Incident Back Office Overview](../web-app/incident-back-office/overview)

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and unused modules are hidden for simplicity.
- [ ] At least 80% of active volunteers have installed **Responder** and verified both email and mobile number.
- [ ] Next three training classes and meetings are posted in **Calendar** with RSVP enabled.
- [ ] A test activation call reaches active volunteers while suppressing *Inactive* members.
- [ ] *CERT Damage Assessment* record definition is published and tested offline from a phone.
- [ ] Background check and CPR certifications are entered with 60-day renewal reminders.

Helping a volunteer troubleshoot missing notifications or login steps? Check the [Troubleshooting Hub](../troubleshooting/overview).
