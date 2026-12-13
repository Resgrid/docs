---
sidebar_position: 12
title: CERT & Community Response
---

# Empty-to-Live Guide: CERT & Community Response Team

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **Community Emergency Response Team (CERT), neighborhood preparedness group, auxiliary/reserve corps, faith-based disaster relief team, or volunteer fire police**. Because community volunteers span a wide range of technical comfort and participate part-time, this blueprint prioritizes **simplicity, zero clutter, reliable alerting, easy training RSVPs, and straightforward deployment tracking**.

---

## How Resgrid Maps to a CERT / Community Program

| Your CERT / Volunteer Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Neighborhood Team / Squad** | **Organizational Groups** (`Groups`) | Groups volunteers by neighborhood or district so team leaders can message or activate their area. |
| **Meeting Point / Supply Trailer** | **Station Group + Units** | Stores the staging address/supply cache and tracks trailers or deployed CERT squads. |
| **Disaster Activation / Community Event** | **Call + Calendar** | Uses **Calendar** (with RSVP/sign-up sheets) for classes and events, and **Calls** for real disaster activations. |
| **Basic CERT, CPR & Background Checks** | **Certifications (Free)** | Tracks expiration dates and automatically reminds volunteers 60/30/7 days before renewal. |
| **Damage Surveys & Communications Logs** | **Records (CERT Pack)** | Captures GPS-tagged damage assessments offline in **Responder** and tracks volunteer hours for FEMA/grant reporting. |

---

## Step 1 — Keep the Interface Clean & Simple

### 1.1 Configure Department Settings & Modules

Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)):

| Setting | Recommended Value | What It Does & How It Impacts Your Volunteers |
|---|---|---|
| **Organization Type** | *CERT / Community Response* | Tailors Admin Assist guidance for volunteer community teams. |
| **Disable Auto-Available** | **On** | Keeps deployed CERT volunteers from resetting to *Available* mid-activation after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Respects members who mark themselves *Inactive* during travel or busy seasons. |
| **Suppress Notifications For** | Tick **Inactive** | Prevents inactive/seasonal members from receiving urgent activation pages. |
| **Modules** (`Department Modules`) | Turn **On** ONLY: Calls, Mapping, Personnel, Messages, Calendar, Documents, Notes, Trainings, Certifications, and Records. (Turn **Off** Shifts, Work Orders, Business Ops Invoicing, and advanced modules until needed.) | Hiding unused modules keeps the sidebar and mobile app simple and welcoming for non-technical volunteers! |

### 1.2 Protect Volunteer Privacy

Open **Department Menu → Security & Permissions** ([Security & Permissions](../web-app/security-permissions)):
- Set **View Personal Info** to *Department Admins & Team Leaders* so volunteer home addresses and personal cell numbers stay private.
- Set **Create / Close Calls** to *Department Admins & Team Leaders* to prevent accidental all-team alerts.
- Enable **2FA** for Program Coordinators and Department Admins.

---

## Step 2 — Neighborhood Groups, Roles, Types & Simple Statuses

1. **Types (`Department Menu → Types`):**
   - **Unit Types:** *CERT Squad*, *Supply Trailer*, *Support Vehicle*.
   - **Call Types:** *Disaster Deployment*, *Damage Assessment*, *Shelter Support*, *Traffic / Crowd Control*, *Search Assist*, *Community Event*.
   - **Call Priorities:** *Urgent* (Critical Alert for disaster activations), *Standard*, *Planned* (quiet for drills/events).
   - **Certification Types:** *CERT Basic Training*, *CPR / First Aid / AED*, *Traffic Control*, *Shelter Operations*, *ICS-100 / IS-700*, *Background Check* (with expiry!).
2. **Groups (`Groups`):** Create one **Station** group for your staging hub/cache and **Organizational** groups per neighborhood or squad with each Team Leader as **Group Admin**.
3. **Roles (`Personnel → Manage Roles`):** *CERT Member*, *Team Leader*, *Program Coordinator*, *Logistics*, *Communications (Ham/GMRS)*, *Medical*.
4. **Custom Statuses (`Department Menu → Custom Statuses`):** Keep buttons minimal and self-explanatory — verify every option has a **Meaning (Base Type)**:
   - **Personnel Status:** *Available* (`Available`) · *Deployed* (`On Scene`) · *Not Available* (`Not Responding`).
   - **Staffing:** *Active* (`Available`) · *Deployable This Week* (`On Call`) · *Inactive* (`Unavailable`).

---

## Step 3 — Volunteer Onboarding Session & App Rollout

The single highest-leverage step for a CERT program is hosting a **20-minute hands-on onboarding workshop** during a monthly meeting:

1. Invite volunteers in batches under **Department Menu → Invites** (or bulk import via [Import & Migration](../web-app/import-and-migration/overview)).
2. Walk everyone together through installing **[Resgrid Responder](../apps/responder)** on their phone, signing in, allowing **Notifications**, and verifying their **Email & Mobile Number** ([Contact Verification](../web-app/contact-verification)).
3. Mark long-inactive volunteers **Hidden** rather than deleting them (preserving historical training/grant hours) and run a seasonal [Communication Test](../web-app/communication-tests) to catch changed phone numbers.
4. For event net control or command posts, equip coordinators with **[Resgrid Dispatch](../apps/dispatch)** (tablet/laptop) and **[Resgrid Big Board](../apps/big-board)** (projector/TV).

![Resgrid Responder Home screen showing simple one-tap Status and Staffing buttons ideal for community volunteers](/img/apps/responder/home.png)

---

## Step 4 — Trainings, Calendar RSVPs, Activations & Event Net Control

- **Calendar & Sign-Up Sheets (`Calendar`):** Create Calendar Types for *Training* (with RSVP), *Monthly Meeting*, *Community Event* (with capped sign-up slots), and *Deployment*.
- **Trainings, Documents & Notes:** Upload your Field Operating Guide, radio frequency plan, and sponsoring-agency MOU under [Documents](../web-app/documents); post standing orders in [Notes](../web-app/notes); run online refresher quizzes between in-person classes under [Trainings](../web-app/trainings/).
- **Activations & Availability Polls:** Poll volunteer availability first via **Messages with Responses**, then dispatch a *Disaster Deployment* call to *CERT Member* roles or neighborhood groups (or receive activations from your county EOC via a [Department Link](../web-app/department-links)). Set 2-hour field [Check-In Timers](../web-app/call-checkin-timers) for deployed teams.
- **Event Net Control (`Dispatcher Desk`):** At large parades or fairs, enable [Dispatcher Desk](../web-app/dispatcher-desk) on an event-day sign-up shift so 2 net-control volunteers receive event-staff texts in the **Dispatch** app and route the nearest CERT squad ([CERT & Event Medical Walkthrough](dispatcher-desk-scenarios#cert-event)).

---

## Step 5 — CERT Records, Community Risk Reduction & Grant Hours

- **CERT Records Pack (`Records`):** Publish *CERT Damage Assessment* (keeps photo GPS coordinates offline in Responder), *CERT Assignment Tracking*, and *CERT Activity / Communications Log* using the **Quick Entry** preset (reviewed by the Program Coordinator). Log preparedness fairs and smoke-alarm installs under [Community Risk Reduction](../web-app/records/community-risk-reduction) for municipal/FEMA grant reporting.
- **Certifications & Grant Hours (Free — `Business Ops`):** Track *CERT Basic*, *CPR/AED*, *ICS-100/IS-700*, and *Background Checks* free under [Certifications](../web-app/business-ops/certifications) in **Warn Only** mode; track volunteer deployment hours free under [Deployment Finance](../web-app/business-ops/deployment-finance) to export CSV totals for grant matches and Points of Light reporting.
- **Public Recruitment (`Connect`) & Optional Relay:** Publish class dates via [Resgrid Connect](../web-app/connect), and optionally use [Resgrid Relay](../apps/relay/use-cases.md#cert-and-community-response) to announce activations aloud on a CERT PTT voice channel.

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and unused modules are hidden for simplicity.
- [ ] At least 80% of active volunteers have installed **Responder** and verified both email and mobile number.
- [ ] Next three training classes and meetings are posted in **Calendar** with RSVP enabled.
- [ ] A test activation call reaches active volunteers while suppressing *Inactive* members.
- [ ] *CERT Damage Assessment* record definition is published and tested offline from a phone.
- [ ] Background check and CPR certifications are entered with 60-day renewal reminders.

Helping a volunteer troubleshoot missing notifications or login steps? Check the [Troubleshooting Hub](../troubleshooting/overview).
