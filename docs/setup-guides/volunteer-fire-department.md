---
sidebar_position: 2
title: Volunteer Fire Department
---

# Empty-to-Live Guide: Volunteer Fire Department

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **volunteer or paid-on-call fire department** — whether you operate one firehouse with 15 members or a multi-station rural district with 80+ volunteers.

Every relevant Resgrid feature — both **included core modules** and **optional Paid Add-Ons** — has its own section below explaining **why it helps a volunteer fire company**, **how to configure it**, and where to read the full detailed setup and usage guide.

*(Running a career or combination department with 24/48 or Kelly career platoons? Use [Career & Combination Fire Department](fire-department) instead.)*

---

## How Resgrid Maps to a Volunteer Fire Company

| Your Volunteer Fire Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Firehouse / Substation** | **Station Group** (`Groups`) | Holds the station's physical address, first-due geofence, station dispatch email, and assigned members/apparatus. |
| **Qualification / Skill** | **Personnel Role** (`Personnel → Manage Roles`) | What you dispatch by and monitor readiness for (*Interior Firefighter*, *Driver/Operator*, *EMT*, *Chief Officer*). |
| **Apparatus** | **Unit** (`Units`) | Each Engine, Tanker/Tender, Brush Truck, Rescue, or Command vehicle with crew seats. |
| **County CAD Page / Alert** | **Call** (`Calls` + `Call Import`) | Created automatically from your dispatch center's email/SMS page (or manually) and pushed to phones with critical alerts. |
| **Who Is Coming / ETA** | **Personnel Status + Responder App** | Members tap *Responding to Station* or *Responding to Scene*; everyone sees live headcount, qualifications, and ETAs on the station Big Board. |
| **Who Is Available Today** | **Personnel Staffing** | Tracks *Available*, *Delayed*, *Unavailable*, or *On Duty Crew* — and lets you mute pages for unavailable members if desired. |

---

## Before You Start (10-Minute Prep)

Gather these details before opening Settings:
- Your firehouse street address(es) and the center point of your response district.
- A list of your apparatus names and types (e.g., *Engine 1*, *Tanker 1*, *Brush 1*, *Rescue 1*).
- Your member roster (names + email addresses + mobile numbers).
- Your county dispatch center's CAD paging email/text format (Active911, IAmResponding, county CAD email, or Resgrid Relay).

---

## Step 1 — Core Department Foundation

### 1.1 Configure General Department Settings
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

| Setting | Recommended Value | What It Does & How It Impacts Your Department |
|---|---|---|
| **Organization Type** | *Volunteer Fire* | Describes your agency for Admin Assist suggestions and `{{ department.type }}` workflow templates (never restricts any module). |
| **Time Zone** | Your local time zone | Controls every timestamp across call logs, schedules, daily resets, and mobile apps. |
| **Use 24-Hour Time** | **On** | Displays military time (`14:30`) consistently across alerts, logs, and station boards. |
| **Disable Auto-Available** | **Off** (or **On** if you hold long incidents) | When **Off**, a volunteer's status automatically returns to *Available* 1 hour after they tap *Responding* — helpful if volunteers forget to clear after short calls. Turn **On** if your calls routinely exceed 1 hour and you want members to stay *On Scene* until cleared. |
| **Personnel Staffing Reset** | **On** — Daily `06:00` → Meaning **Available** | Automatically clears forgotten *Unavailable* flags every morning so members don't miss daytime calls because they forgot to mark themselves back available after work or travel. |
| **Suppress (Mute) For These Staffing Levels** | Tick **Unavailable** (or leave off if you want everyone paged regardless) | When ticked, members set to *Unavailable* receive **zero** dispatch notifications — great for preventing alert fatigue when volunteers are out of town. |
| **Enable Modern Notifications** | **On** | Uses high-visibility modern emergency tones across everyone's Responder app. |
| **Default Map Center GPS Coordinates** | Decimal lat/long of your district center | Centers every map in the web system, Responder, Unit, IC, and Big Board on your first-due area. |

Click **Save** at the bottom of the page.

![Department Settings showing Organization Type, Time Zone, Disable Auto-Available, and Daily Staffing/Status Reset controls](/img/web-app/department/settings.png)

### 1.2 Keep the Menu Simple (Modules & Branding)
Open **Department Menu → Module Settings** — see our easy step-by-step guide: **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)**.
- **Turn On now:** Calls/Dispatch, Mapping, Personnel, Units, Messages, Calendar, Notes, Documents, Trainings, Checklists, Records/Logs, Reports.
- **Keep Off until ready (or add-on active):** Maintenance/Work Orders (Readiness Pro), Business Ops (unless billing/cost recovery), Shifts (turn on only if you run volunteer duty-crew signups). Turning unused modules off keeps the sidebar clean and uncluttered for non-technical volunteers. *Exception:* free **Certifications** (used in Step 4.6) stays under **Business Ops → Certifications** for administrators even with the Business Ops module off — the switch hides only invoicing, contractor billing, Cal OES MARS and Labor & Costing.
- Upload your department patch/logo under **Department Menu → Department Profile** so emails and PDF reports look official.

### 1.3 Tighten Key Security & Permissions
Open **Department Menu → Security & Permissions** — follow our step-by-step guide: **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**.

| Permission | Volunteer Recommendation | Impact |
|---|---|---|
| **Create Call** | *Department Admins & Selected Roles* (*Officer*, *Chief*) | Prevents accidental test dispatches by probationary members while letting officers create calls anytime. |
| **Close / Delete Call** | *Department Admins & Officers* (Delete: *Dept Admins only*) | Preserves incident history for state/NERIS reporting. |
| **View Personal Info** | *Everyone* (small company) or *Admins & Officers* (larger district) | Controls whether volunteers can see each other's phone numbers and addresses in Responder. |
| **Dispatch App Login / Command App Login** | *Department Admins & Officers* | Limits command board and dispatch console access to trained officers and keeps your Dispatcher Desk roster clean. |
| **Two-Factor Authentication (2FA)** | Required for Department Admins | Configured under **Security → Security Policy** to protect admin accounts. |

---

## Step 2 — Stations, Roles, Types & Custom Statuses

### 2.1 Create Your Stations & Draw First-Due Geofences
Need help choosing between Station Groups and Organizational Groups? Follow our step-by-step guide: **[Creating Groups & Stations](../how-tos/groups-and-stations)**.
1. Open **Department Menu → Stations and Groups → New Group**.
2. Create one **Station Group** per firehouse (e.g., *Station 1 - Main*, *Station 2 - West*), enter the street address, and assign your station captain as **Group Admin**. *(Remember: each volunteer belongs to one primary Group — use **Roles** below for specialty teams like Water Rescue or Hazmat.)*
   - **Mutual-aid neighbors:** If you keep their engines or tenders in Resgrid, put them in a separate group and tick **External resources**. Your bay display then shows only your own apparatus, while run cards can still propose theirs. See [External & Mutual-Aid Resources](../how-tos/external-resources).
3. Click **Geofence** on each station and draw its first-due response polygon on the map — this powers station-based run cards and district maps.

### 2.2 Create Capability-Based Personnel Roles
Follow our step-by-step guide: **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**.
1. Open **Left Menu → Personnel → Manage Roles → Add Role**.
2. Create roles by **capability** (not rank — ranks live separately under **Department Menu → Types → Ranks**):
   - *Chief Officer*, *Company Officer*, *Interior Firefighter*, *Exterior Firefighter*, *Driver/Operator*, *EMT / EMR*, *Fire Police / Support*, *Probationary*.
3. Drag roles into priority order (**Save order**) and optionally upload role map icons so Chief and Officer pins stand out immediately on the map.

### 2.3 Configure Types, Priorities & Quick Call Templates
Follow our step-by-step guide: **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**.
- **Unit Types:** *Engine*, *Ladder / Truck*, *Tanker / Tender*, *Brush*, *Rescue*, *Command*, *Utility*.
- **Call Types:** *Structure Fire*, *Brush / Wildland Fire*, *Vehicle Fire*, *Fire Alarm*, *Motor Vehicle Accident*, *Medical Assist*, *Gas Leak / Hazmat*, *Mutual Aid*, *Public Assist*.
- **Call Priorities:** Keep or customize four tiers — set **Emergency** and **High** to loud/critical alert tones and **Low / Routine** to gentle/non-critical alerts so routine work details don't wake the whole department at 02:00.
- **Call Templates:** Create 1-click templates for *Structure Fire*, *Medical Assist*, and *Drill / Work Detail* so officers can send manual pages in seconds.

### 2.4 Set Up Custom Statuses & Assign Meanings (Base Types)
Follow our step-by-step guide: **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**.
Open **Department Menu → Custom Statuses**, load the **Fire** template, and verify every option has a **Meaning (Base Type)**:
- **Personnel Statuses:** *Standing By* (`Available`), *Responding to Station* (`Responding`, Destination: *Stations*), *Responding to Scene* (`Responding`, Destination: *Calls*), *On Scene* (`On Scene`), *Not Responding* (`Not Responding`).
- **Unit Statuses (bound to Engine, Ladder, Tanker, Brush, Rescue):** *In Quarters* (`In Quarters`), *Available* (`Available`), *Responding* (`Responding`, Destination: *Calls*), *On Scene* (`On Scene`), *Returning* (`Returning`), *Out of Service* (`Maintenance` or `Unavailable` — **never** overwritten when a call closes!).

![Custom Statuses list showing Personnel, Staffing, and Unit status sets with meanings configured](/img/web-app/custom-statuses/index.png)

---

## Step 3 — Apparatus, Volunteers & App Rollout

### 3.1 Add Your Apparatus (Units) & Crew Seats
Follow our step-by-step guide: **[Adding Units, Unit Types & Crew Roles](../how-tos/units-and-crew-roles)**.
1. Open **Left Menu → Units → New Unit** for every frontline and reserve rig.
2. Assign each unit its **Unit Type**, **Station Group**, and **Custom Unit Status Set**.
3. Add **Unit Roles** (crew positions), e.g., on *Engine 1*: *Officer*, *Driver/Operator*, *Firefighter 1*, *Firefighter 2* — mark *Officer* and *Driver/Operator* required so officers immediately see when a truck is missing a driver.

### 3.2 Invite Your Members & Verify Contacts
Follow our step-by-step guide: **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**.
1. Send email invites via **Department Menu → Invites** (or bulk-import via [Import & Migration](../web-app/import-and-migration/overview)), assigning each volunteer their Station, Roles, and Rank.
2. Have every volunteer complete this **3-minute onboarding checklist**:
   - Install **Resgrid Responder** on iOS or Android and sign in ([Responder App Guide](../apps/responder)).
   - Allow **Notifications** and **Critical Alerts** (iOS) / set **Battery → Unrestricted** (Android) so emergency pages break through Do Not Disturb.
   - Open **Profile** in the Web System and **verify both Email and Mobile Number** ([Contact Verification](../web-app/contact-verification)) so backup SMS/email alerts deliver.
   - Enter their home street address (optional — enables accurate response ETAs when responding from home).

### 3.3 Mount Vehicle Tablets & Station Wall Display
- **Every Volunteer's Phone → [Resgrid Responder](../apps/responder):** Receive critical pages, tap *Responding to Station* or *Responding to Scene*, read pre-plans/SOGs, chat, RSVP to drills, and sign up for duty crews.
- **Station Bay TV → [Resgrid Big Board](../apps/big-board):** Wall monitor showing Active Calls, Responding Personnel (sorted to top with roles & ETAs), Unit Statuses, and Live District Map so incoming volunteers know who is driving and which rig rolls first.
- **Apparatus Tablets → [Resgrid Unit](../apps/unit):** Cab tablet on each Engine/Tanker/Rescue so crews tap *Responding / On Scene / In Quarters*, view hydrants, and submit weekly truck checks.
- **Chief / Command Vehicle → [Resgrid Incident Command (IC)](../apps/ic):** Tablet command board for working fires (ICS divisions, PAR accountability timers, tactical objectives, and command transfers).

![Responder mobile app Home screen used by volunteers to tap Responding to Station or Responding to Scene when tones drop](/img/apps/responder/home.png)

![Big Board station wall display showing live Active Calls, Units, Personnel, and district Map](/img/apps/bigboard/home.png)

---

## Step 4 — Core Operational Features for Volunteer Fire (Included Free)

### 4.1 County CAD Call Import & Automatic Paging
**Why it matters for Volunteer Fire:** Most volunteer fire companies are dispatched by a county 911 center over VHF/UHF tones plus a CAD email or SMS feed. Connecting Call Import turns county CAD dispatches into instant mobile push alerts, mapped call pins, and Big Board banners within seconds — eliminating reliance on slow carrier text paging alone.

**How to configure it:** Follow **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**:
1. Open **Department Menu → Call Settings** ([Call Import](../web-app/call-import)), copy your unique **Dispatch Email Address**, and select your CAD parser format (*Active911*, *IAmResponding*, county-specific, or *Generic*).
2. Forward county CAD emails directly (or bridge local firehouse SMTP/paging audio using the open-source **[Resgrid Relay](../apps/relay/smtp-dispatch)**).
3. Under **Department Menu → Dispatch Settings**:
   - **Use shift for group dispatch:** Keep **Off** so station dispatches alert *all* members of that station.
   - **Unit Dispatch → Also dispatch to entire group:** Turn **On** if paging *Engine 1* should page everyone at *Station 1*.
   - **Default Call Statuses:** Dispatched → *Responding*, Released → *Available*.

*Full setup & usage guide:* [Call Import](../web-app/call-import) · [Dispatch & Calls](../web-app/dispatch-calls) · [Resgrid Relay for Fire Departments](../apps/relay/use-cases.md#fire-departments)

### 4.2 Low-Readiness Alerts, Check-In Timers & Communication Tests
**Why it matters for Volunteer Fire:** Volunteer availability fluctuates drastically during weekday work hours. Knowing *before* tones drop that you have fewer than 2 qualified Driver/Operators available lets your Chief request automatic mutual-aid cover early — and running quarterly Communication Tests guarantees nobody quietly lost push notifications after an OS update.

**How to configure it:**
1. **Low-Readiness Thresholds (`Department Menu → Notifications`):** Create a notification rule: *Role: Driver/Operator available < 2* (and *Interior Firefighter < 4*) → alert *Chief Officer* and *Company Officer* roles.
2. **PAR & Rehab Check-In Timers (`Department Menu → Call Settings → Check-In Timers`):** Set a **20-minute PAR timer** for *Structure Fire* calls and a **45-minute Rehab timer** so chiefs get audible countdown warnings on working fires.
3. **Communication Tests (`Department Menu → Communication Tests`):** Schedule a quarterly delivery check verifying Push, SMS, and Email receipt across all active members.

*Full setup & usage guide:* [Notifications](../web-app/notifications) · [Check-In Timers](../web-app/call-checkin-timers) · [Communication Tests](../web-app/communication-tests)

### 4.3 Hydrants, Pre-Plans, Contacts & Mapping Layers
**Why it matters for Volunteer Fire:** Rural and suburban volunteer districts often mix municipal hydrants, dry hydrants, ponds/drafting sites, and rural driveway access hazards. Putting hydrants and target-hazard notes straight onto every volunteer's phone map saves critical minutes on mutual-aid and night calls.

**How to configure it:**
1. **Import Hydrants & Drafting Sites (`Left Menu → Mapping → Manage POIs → Import`):** Upload your hydrant CSV/KML with GPM flow notes, Storz fitting sizes, and dry-hydrant locations.
2. **Target-Hazard Pre-Plans (`Left Menu → Contacts`):** Create *Company / Location* contacts for schools, farms, churches, and commercial buildings, attach floorplans/pre-plan PDFs, and add **Alert Notes** (e.g., *Propane tanks behind barn; bridge weight limit 12 tons*) so crews see warnings automatically on dispatched calls.
3. **Weather Alerts (`Left Menu → Weather Alerts`):** Subscribe to your county's NOAA/NWS alert zones so severe storm, red-flag wildfire, and tornado warnings display on Big Board and Responder.
4. **Keep the maps readable:** A few hundred hydrants turn the bay display solid red. Leave them on in the **Unit** and **Responder** apps, where the driver needs them, and switch them off in Big Board under **Configure Dashboard → Map**. See [Clear a crowded map](../how-tos/map-layer-visibility).

*Full setup & usage guide:* [Mapping & POIs](../web-app/mapping) · [Contacts & Pre-Plans](../web-app/contacts) · [Weather Alerts](../web-app/weather-alerts)

![Calls Dashboard showing live unit statuses, district map with hydrants and pins, and pending calls](/img/web-app/dispatch/calls-dashboard.png)

### 4.4 Protocols, SOGs, Documents, Notes & Department Chat
**Why it matters for Volunteer Fire:** Keeping SOGs, radio channel plans, gate codes, and company announcements in binders at the station means newer volunteers never have them on scene. Centralizing them inside Resgrid makes every SOP searchable offline in Responder and keeps incident discussion out of messy personal SMS group threads.

**How to configure it:**
1. **Protocols (`Left Menu → Protocols`):** Enter key operational guides (*Structure Fire Size-Up*, *Highway Safety / Traffic Control*, *Mayday Procedure*) triggered by Call Type so they attach automatically to matching dispatches.
2. **Documents & Notes (`Left Menu → Documents` & `Notes`):** Upload your SOG manual, mutual-aid box cards, and radio frequency chart; pin bay door codes and equipment memos under *Notes* (marking officer-only notes *Admin Only*).
3. **Department Chat (`Left Menu → Chat`):** Create channels for *#general*, *#officers*, and *#truck-maintenance* — plus automatic per-incident channels for active calls.

*Full setup & usage guide:* [Protocols](../web-app/protocols/) · [Documents](../web-app/documents) · [Notes](../web-app/notes) · [Chat](../web-app/chat)

### 4.5 Volunteer Duty Crews, Calendar Drills & Activity Points
**Why it matters for Volunteer Fire:** Many volunteer companies boost night/weekend response reliability with voluntary duty crews, track attendance for Length of Service Awards (LOSAP) or stipends, and need quick RSVPs for training nights and community events.

**How to configure it:** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)**:
1. **Signup Shifts (`Left Menu → Shifts`):** Create optional evening or weekend *Duty Crew* signup shifts (set role targets like `1 Driver`, `2 Firefighters`) so volunteers claim open nights from Responder.
2. **Calendar Drills & RSVPs (`Left Menu → Calendar`):** Post monthly drills, truck-check nights, and business meetings with **Signup / RSVP** enabled and sync to Google/Apple Calendar ([Calendar Sync](../how-tos/calendar-sync)).
3. **Emergency Recall (`Shifts / Callbacks`):** Set up a multi-channel recall policy for major storms or large brush fires ([Callbacks & Emergency Recall](callbacks-and-emergency-recall)).

*Full setup & usage guide:* [Shifts](../web-app/shifts) · [Calendar](../web-app/calendar) · [Reports](../web-app/reports)

### 4.6 Apparatus & SCBA Checklists, Equipment Inventory & Certifications
**Why it matters for Volunteer Fire:** Even without full-time mechanics, NFPA compliance and firefighter safety require proving that trucks, SCBA packs, AED pads, and gear are inspected regularly and that member certifications (FF1/FF2, EVOC, SCBA fit test, CPR) never quietly expire.

**How to configure it:**
1. **Checklists (`Left Menu → Checklists`):** Load the free *Fire Apparatus Weekly* and *SCBA Monthly* starter templates, customize questions for your rigs, publish, and schedule weekly reminders.
2. **Inventory (`Left Menu → Inventory`):** Initialize Inventory, set each station as a stock location, track medical/foam consumables, and track serialized gear (SCBA packs, thermal cameras, portable radios, turnout gear sets).
3. **Certifications (Free — `Business Ops → Certifications`):** Load Fire certification types (*FF1*, *FF2*, *EVOC*, *EMT/EMR*, *CPR*, *SCBA Annual Fit Test*), map required certs to roles in *Warn Only* mode first, and enable 60/30/14-day automatic expiry email reminders.
4. **Free Training & Resgrid Academy (`Left Menu → Trainings`):** Build short refresher quizzes for SOG updates and assign the free **Member / Responder** track in [Resgrid Academy](../web-app/trainings/academy).

*Full setup & usage guide:* [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Certifications](../web-app/business-ops/certifications) · [Trainings](../web-app/trainings/)

### 4.7 Records (RMS), NERIS Incident Reporting & Community Risk Reduction
**Why it matters for Volunteer Fire:** Volunteer officers hate spending 45 minutes wrestling with complex RMS software after a 02:00 alarm. Resgrid's **Quick Entry** Records workflow makes filing run reports fast from a phone or laptop while preparing your agency for **NERIS** state/federal incident reporting and tracking free residential smoke-alarm installations (CRR).

**How to configure it:**
1. Open **Left Menu → Records → Activate** and select the **Quick Entry** lifecycle preset (so company officers can finalize routine calls quickly without multi-step bottlenecks).
2. Under **Records → Incident Reports → Settings**, enter your FDID and complete the Call Type → **NERIS** crosswalk.
3. Optionally enable **Community Risk Reduction (CRR)** to log public fire-prevention open houses and track resident **Smoke Alarm Installation Requests**.

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [NERIS Incident Reports](../web-app/records/incident-reports) · [Community Risk Reduction](../web-app/records/community-risk-reduction)

### 4.8 Announcements, Alert Screens & Turnout Times
**Why it matters:** Volunteers come from home and work, so they miss what is on the station whiteboard, and a truck whose driver is at home does not leave as fast as one with a duty crew.

- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Add *Crew at station* (`180` seconds) and *Crew at home* (`420` seconds) to your engine and tanker statuses, both with the meaning **In Quarters**. Closest-unit run cards then prefer the truck that can really leave first. Replace the numbers with your own times from the last ten calls.
- **[New calls full screen](../apps/big-board#call-alerts):** On the bay TV open **Settings → Call alerts**, switch on **Show new calls full screen** and pick the station. Members who walk in see the call, the address and the route without touching a phone.
- **[Announcements](../web-app/announcements):** Publish *Main Street bridge closed, use Route 9* with an end date. Every member sees it full screen before their next response, and you see who has not closed it yet.
- **[Contact Method Verification](../web-app/contact-verification):** A member with an unverified email address or a new, unverified mobile number gets no pages there. Ask for verification on the first drill night.

---

## Step 5 — Optional Paid Add-Ons Valuable for Volunteer Fire Departments

Core Resgrid already runs your entire volunteer department. As your needs grow, these optional **Paid Add-Ons** (managed under **Department Menu → Subscription & Billing** — [Subscription & Billing](../web-app/subscription-billing)) solve specific high-value pain points for volunteer agencies:

### Paid Add-On: Push-to-Talk (PTT) Voice
- **Value for Volunteer Fire:** Gives volunteers who do not have an assigned county portable radio (probationary members, fire police, support members, or volunteers responding in personal vehicles) instant encrypted group voice channels right inside the Responder and Unit apps — with optional Bluetooth PTT buttons and VHF/UHF radio bridging via [Resgrid Relay](../apps/relay/radio-bridge).
- **How to get started:** Purchase PTT seats under **Subscription & Billing**, create a *Department Ops* and *Fire Police / Traffic* voice channel under **Department Menu → Voice**, and assign permissions.
- **Full setup & usage guide:** [Voice & Audio (PTT)](../web-app/voice-audio) · [Resgrid Relay Radio Bridge](../apps/relay/radio-bridge)

### Paid Add-On: Readiness Pro (Work Orders & Equipment Service)
- **Value for Volunteer Fire:** When a volunteer fails a weekly truck check (dead scene light, low primer oil, leaking SCBA bottle, expired AED pads), **Readiness Pro** automatically creates a tracked maintenance **Work Order**, notifies your chief engineer/truck committee, and can place a critical apparatus **Out of Service** until repaired — eliminating sticky notes on the bay whiteboard. Also schedules annual NFPA 1911 pump, ladder, and hose tests automatically.
- **How to get started:** Activate Readiness Pro under **Subscription & Billing**, enable **Create a work order on failure** on your apparatus checklists, and add annual service schedules for pumps, ladders, and SCBA flow tests.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

### Paid Add-On: Enhanced AI (AI Call Enrichment, Assistant & Protocol Flashcards)
- **Value for Volunteer Fire:** County CAD emails are often cryptic shorthand (`10-50 PI HWY 99 MM14`). **Generic with AI Enrichment** automatically parses messy emails into clean Call Types, Priorities, and structured addresses. Volunteers can also ask the **Assistant** plain-English questions about your SOGs and practice for Fire 1/2 exams using **AI Protocol Flashcards**.
- **How to get started:** Activate Enhanced AI under **Subscription & Billing**, switch your Call Import format to *Generic with AI Enrichment*, and enable Knowledge Answers / Flashcards under **Protocols**.
- **Full setup & usage guide:** [Call Import AI Enrichment](../web-app/call-import#generic-with-ai-enrichment) · [Chat & Assistant](../web-app/chat) · [Protocol Flashcards & Practice](../web-app/protocols/flashcards-and-practice)

### Paid Add-On: LMS Add-On (ISO FSRS Compliance, Task Books & Formal Training)
- **Value for Volunteer Fire:** Proving **ISO FSRS** training credit (company drills, driver/operator hours, officer hours, new-driver training) directly lowers community fire insurance ratings (ISO Class). The LMS add-on adds multi-lesson courses with hosted training videos, probationary firefighter **Skill Sheets & Task Books**, QR class sign-in at drill night, and 1-click **ISO FSRS** and **NREMT NCCP** compliance reports.
- **How to get started:** Purchase 25-seat LMS packs under **Subscription & Billing → LMS**, assign seats to active firefighters under **Personnel**, and configure your annual training plan under **Trainings → Programs**.
- **Full setup & usage guide:** [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Skills & Task Books](../web-app/trainings/skills-and-task-books) · [ISO & NCCP Hours Reports](/web-app/trainings/hours-report)

### Paid Add-On: Private Inbound Dispatch Number (Paired with Free Dispatcher Desk)
- **Value for Volunteer Fire:** Gives rural districts a dedicated non-emergency phone/SMS number for burn-permit inquiries, hydrant issues, or community requests without publishing your Fire Chief's personal cell phone. Incoming texts and calls route to your on-call duty officer on the free **Dispatcher Desk** right from their phone ([Volunteer Fire Desk Walkthrough](dispatcher-desk-scenarios#volunteer-fire)).
- **How to get started:** Provision your number under **Department Menu → Call Settings → Private Inbound Dispatch Number**, enable **Dispatcher Desk** with *Allow duty without a shift*, and have your duty officer sign in from the Dispatch app.
- **Full setup & usage guide:** [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) · [Dispatcher Desk](../web-app/dispatcher-desk)

### Paid Add-On: Business Ops (Optional — Mutual-Aid Cost Recovery & Hazmat/Standby Billing)
- **Value for Volunteer Fire:** If your volunteer district deploys brush trucks or tenders on state/federal wildland fires (EMAC, Cal OES MARS, DNR) or bills insurance/utilities for hazmat or highway crash cost recovery, **Business Ops** converts free Deployment Daily Time Reports into rate-calculated invoices and agency reimbursement packets.
- **How to get started:** Activate Business Ops under **Subscription & Billing**, configure your state/agency **Rate Schedule**, and generate billing packets straight from completed deployments.
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Deployment Finance (Free Core)](../web-app/business-ops/deployment-finance) · [Cal OES MARS](../web-app/business-ops/cal-oes-mars)

---

## Go-Live Verification Checklist

Run these five checks before switching your whole volunteer roster onto Resgrid:

- [ ] Open **Help → Setup Report** — verify zero missing status meanings and valid map center coordinates.
- [ ] Send a test CAD email to your Call Import address (or create a test call manually) and confirm it appears in **Responder** with sound, map pin, and address.
- [ ] Have two officers tap *Responding to Station* and *Responding to Scene* in **Responder** and confirm they sort to the top of **Big Board**.
- [ ] Run a department [Communication Test](../web-app/communication-tests) to confirm push + SMS + email delivery across all active volunteers.
- [ ] Close the test call while *Utility 1* (or another apparatus) is *Out of Service* and verify the out-of-service truck **stays** *Out of Service*.

Need to fix a member's missing alert or status reset? Jump straight to the [Troubleshooting Hub](../troubleshooting/overview).
