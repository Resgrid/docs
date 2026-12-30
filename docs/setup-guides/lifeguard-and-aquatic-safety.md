---
sidebar_position: 13
title: Lifeguard & Aquatic Safety
---

# Empty-to-Live Guide: Lifeguard & Aquatic Safety Agency

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for an **ocean or lake beach lifeguard agency, marine safety department, waterfront/water-park safety team, or municipal aquatic program** — combining tower/watercraft dispatch, NOAA marine conditions, public beach-flag pages, USLA annual statistics, beach attendance analytics, and automated foot-traffic people counts.

Every relevant core module and optional **Paid Add-On** (Readiness Pro for saltwater craft/AED maintenance, Workforce Pro for tower handover logs & exposure records, LMS for rookie academies & Junior Guards, PTT/Relay, and Business Ops for aquatic event standbys) has its own dedicated section explaining **why it adds value to an aquatic safety agency**, **how to configure it**, and where to read the full setup & usage guide.

---

## How Resgrid Maps to Lifeguard & Aquatic Safety

| Your Lifeguard / Marine Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Beach / Pool / District** | **Station & Organizational Groups** (`Groups`) | Stores each beach's geofence, NOAA buoy/surf zone links, beach captain (Group Admin), and public beach-flag listing. |
| **Lifeguard Tower / RWC / Rescue Boat / Beach Truck** | **Units** (`Units`) | Tracks fixed towers and GPS-tracked rescue craft/vehicles with required operator seats and cab/tower **Unit** tablets. |
| **Water Rescue / Lost Child / Medical Aid** | **Calls + Run Cards** | Dispatches closest tower + rescue watercraft + supervisor with coastal weather alerts automatically attached. |
| **Daily Tower Log & USLA Tallies** | **Records (Lifeguard Pack)** | Tracks daily flags, hourly attendance counts, water rescue details, and one-click USLA annual statistics (CSV/PDF). |
| **Public Beach Warning Flags & Surf** | **Public Conditions + Marine Conditions** | Publishes live beach flags (*Green / Yellow / Red / Double Red*), NOAA buoy/tide/rip-current data, and embeddable city widgets. |
| **Beach Crowd / Pool Deck Capacity** | **People Counts** (`Department → People Counts`) | Tracks live zone occupancy from counters or manual tower counts with high-capacity supervisor workflow alerts. |

---

## Step 1 — Operating Profile, Department Settings & Security

### 1.1 Configure Operating Profile & Department Settings
1. Start in **Admin Assist → Setup Wizard → Department Operating Profile** ([Setup Wizard & Report](../web-app/help-setup#department-operating-profile)): tick **Lifeguard and aquatic safety** (and *Seasonal* with your season dates if you run seasonally). This badges lifeguard templates across Protocols, Trainings, Courses, and Import & Migration.
2. Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)):

| Setting | Recommended Value | What It Does & How It Impacts Your Beaches |
|---|---|---|
| **Organization Type** | *Lifeguard and Aquatic Safety* | Tags your agency for setup suggestions without restricting any modules. |
| **Time Zone & 24-Hour Time** | Beach local zone + **24-Hour On** | Logs rescue dispatch-to-water times accurately to the minute. |
| **Call Numbering** | Pattern `LG-{YYYY}-{SEQ}` (4 digits) | Generates clean annual incident numbers (`LG-2026-0153`) resetting each year or season ([Call Numbering](../web-app/department-settings#call-numbering)). |
| **Personnel Staffing Reset** | **On** — End of guarded day → *Off Duty* | Automatically transitions guards off duty after towers close so overnight alerts never wake seasonal guards. |
| **Suppress Notifications For** | Tick **Off Duty** | Keeps off-duty guards quiet between guarded days. |
| **Personnel Location TTL** | `15` minutes (`Mapping Settings`) | Keeps roving patrol and rescue craft pins accurate on the district map. |

### 1.2 Modules, Branding & Permissions
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)** and **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- **Modules:** Turn **On** Calls, Mapping, Shifts, Checklists, Records, Trainings, Certifications, Inventory, Weather Alerts, Marine Conditions, Public Conditions, People Counts (and Routes if you patrol beaches).
- **Security:** Set **View Users / Units** to *Group Only* if separate supervisors manage independent beaches or pools; restrict **Delete Calls / Records** to *Admins only*; set **Dispatch App Login** to *HQ Dispatchers & Supervisors*.

---

## Step 2 — Beaches, Roles, Aquatic Types, Lifeguard Statuses & Units

### 2.1 Build Beaches (Station Groups) & Districts (Organizational Groups)
Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create **Organizational Groups** for districts or seasonal divisions (*North Coast District*, *Junior Lifeguard Staff*).
2. Create one **Station Group** per **Beach or Pool** with physical access coordinates, drawn beach-zone **Geofence**, and Beach Captain as **Group Admin**. *(Station Groups link directly to NOAA Marine Conditions and Public Beach Flag listings!)*
3. **Coastguard and neighboring beaches:** Put their boats in a separate group and tick **External resources**. Run cards can still propose the nearest boat, but your board shows only your own towers and craft. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Configure Aquatic Types, Roles & Built-In Lifeguard Statuses
Follow **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**, **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**, and **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**:
- **Unit Types:** *Lifeguard Tower* (Class: `Rescue`), *Rescue Watercraft* (`Watercraft`), *Rescue Boat* (`Watercraft`), *Beach Patrol* (`Patrol`), *Supervisor Truck* (`Command`).
- **Call Types:** *Water Rescue*, *Swimmer in Distress*, *Rip Current Rescue*, *Submerged Victim / Missing Swimmer*, *Boat in Distress*, *Medical Aid – Minor*, *Medical Aid – Major*, *Marine Life Sting*, *Lost Child / Lost Person*, *Ordinance Enforcement*, *Lightning – Clear the Water*, *Public Assist*.
- **Call Priorities:** Keep *Low / Medium / High / Emergency* — reserve **Emergency** (Critical Alert) for any person in the water.
- **Personnel Roles:** *Lifeguard*, *Senior Lifeguard*, *Lifeguard Supervisor*, *RWC Operator*, *Boat Operator*, *Dispatcher*, *EMT*, *Junior Lifeguard Instructor*.
- **Custom Statuses (Apply the Built-In Lifeguard Templates — All Base Types Pre-Mapped!):**
  - *Lifeguard Tower (Units):* Guarded · Responding · In Water · Water Closed · Unguarded.
  - *Rescue Craft & Vehicles (Units):* Available · On Patrol · Responding · On Scene · Returning · Out of Service.
  - *Lifeguard (Personnel):* On Tower · On Patrol · Responding · In Water · On Break · Off Duty.
  - *Staffing:* On Duty · On Call · On Break · Off Duty.

### 2.3 Add Towers, Rescue Craft, Seasonal Staff & Roll Out Apps
Follow **[Adding Units & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Create one **Unit** per tower (fixed coordinates, *2 Tower Lifeguards* roles) and per rescue watercraft/boat/beach truck (GPS tracked; *RWC* = Operator + Rescue Swimmer).
- Bulk-import seasonal returning lifeguards via [Import & Migration](../web-app/import-and-migration/overview), verify contacts, and roll out:
  - **Towers & Rescue Vehicles → [Unit App](../apps/unit):** Guards assign tower seats on the Roles card, tap *In Water* / *On Scene* (driving accurate **Time from Call to Water** metrics!), and submit tower opening & RWC checklists.
  - **HQ Tower / Dispatch → [Dispatch App](../apps/dispatch) + [Big Board](../apps/big-board):** Dispatch water rescues via lifeguard **Run Cards** (*Water Rescue*, *Submerged Victim*, *Lost Child*) and monitor every tower's guarded status.
    - *Place calls faster:* draw your beach zones as a layer and set it to **Show** on call maps (**Mapping → Layers**), so "near tower 5" is easy to find. Hide buoys and access points there. See [Clear a crowded map](../how-tos/map-layer-visibility).
  - **Submerged Victim / Mass Rescue → [Incident Command (IC) App](../apps/ic):** Run *Submerged Victim Search* (water line, rescue craft, shoreline, zone cover, medical) and *Mass Rescue* command boards.
  - **Every Lifeguard → [Responder App](../apps/responder):** Shift schedules, open shift signups, beach chat channels, emergency alerts, and offline tower logs/rescue reports.

---

## Step 3 — Core Operational Features for Lifeguard & Aquatic Safety (Included Free)

### 3.1 NOAA Marine Conditions & Live Public Beach Warning Flags
**Why it matters for Aquatic Safety:** Beachgoers constantly check surf height, rip-current risk, and whether lifeguards are on duty before heading to the beach. Automating NOAA feeds and publishing one authoritative public beach-flag widget reduces phone inquiries to HQ and keeps lifeguards and the public aligned.

**How to configure it:**
1. Open **Department Menu → Marine Conditions → Sources** ([Marine Conditions](../web-app/marine-conditions)) and click **Suggest** on each beach to bind the nearest NOAA buoy, tide station, and surf zone.

![Marine Conditions page displaying live NOAA buoy water temperature, wave height, wind, tide predictions, and rip-current forecast](/img/web-app/marine-conditions/index.png)

2. Open **Department Menu → Public Conditions → Settings** ([Public Conditions](../web-app/public-conditions)):
   - Tick each beach (station group), set its display order, and verify *Unit types that count* includes **Lifeguard Tower** (so a beach displays *Lifeguard on duty* only while at least one tower has been set *Guarded / Responding / In Water / Water Closed* within the last 12 hours).
   - Enable **Show marine conditions for each location** and copy the embed code (whitelisting the city's domain under **Websites allowed to embed**) or JSON feed for your municipal website.
   - Each morning, captains update each beach's warning flag (*Green / Yellow / Red / Double Red*), hazards, and notices; every change is logged under **History**.

![Public Conditions page for setting live warning flags, active hazards, and public notices per beach](/img/web-app/public-conditions/index.png)

*Full setup & usage guide:* [Marine Conditions](../web-app/marine-conditions) · [Public Conditions](../web-app/public-conditions)

### 3.2 Live Beach & Pool Capacity Tracking (People Counts)
**Why it matters for Aquatic Safety:** Holiday weekends and high-surf afternoons can push crowd density past safe tower ratios fast. Automated people counters or hourly tower counts warn supervisors early so they can open reserve towers or redeploy roving trucks.

**How to configure it:**
Open **Department Menu → People Counts** ([People Counts](../web-app/people-counts)) to define beach zones or pool decks with capacity thresholds. Connect automatic foot-traffic counters via API key (Resgrid stores counts only — never images or device IDs) or let towers log headcounts, triggering supervisor workflows as zones approach capacity.

![People Counts page tracking live zone occupancy and historical crowd capacity across beaches or facilities](/img/web-app/people-counts/index.png)

*Full setup & usage guide:* [People Counts](../web-app/people-counts)

### 3.3 Seasonal Shifts, Dispatch Run Cards & Coastal Weather Alerts
**Why it matters for Aquatic Safety:** Managing rotating full-time captains alongside 80 seasonal summer guards — while reacting immediately to coastal lightning and rip-current warnings — requires fast schedules and reliable mass alerts.

**How to configure it:** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)** and **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**:
1. **Season Rosters (`Shifts`):** Build one shift per beach covering tower seats, rotating patterns for full-time guards, and **Signup Shifts** / trade approvals for seasonal staff.
2. **Lifeguard Run Cards (`Calls → Run Cards`):** Configure cards for *Water Rescue* (closest tower + RWC + Supervisor), *Submerged Victim* (all adjacent towers + RWC + Rescue Boat + EMS), and *Lost Child* (beach sector towers + Beach Patrol).
3. **Coastal Weather Alerts (`Weather Alerts`):** Subscribe to coastal/marine NWS zones so rip current, high surf, and lightning warnings alert supervisors and attach automatically to calls.

*Full setup & usage guide:* [Shifts](../web-app/shifts) · [Run Cards](../web-app/run-cards) · [Weather Alerts](../web-app/weather-alerts)

### 3.4 Lifeguard Records Pack, USLA Annual Statistics & Beach Analytics
**Why it matters for Aquatic Safety:** Compiling end-of-season **USLA Annual Statistics** and defending beach-staffing budgets to city council used to take weeks of hand-counting paper tower logs. Resgrid generates both automatically from daily tower logs and individual rescue reports.

**How to configure it:** Enable the **Lifeguard and Aquatic Safety Pack** under [Records → Definitions](../web-app/records/definitions):

| Definition | Use |
|---|---|
| *Daily Tower / Beach Activity Log* (Quick Entry, prefix `DAL`) | One per tower/beach per day: guarded hours, flag & conditions (auto-fill water/air temp & wind via **Fill from marine data**), **hourly attendance counts**, and USLA activity tallies. |
| *Water Rescue Report* (Review Required) | Cause (rip current, surf, swiftwater, scuba, other), recognition method, equipment, distances, and outcomes (victim details restricted). |
| *Lifeguard Medical Aid* (Review Required) | Minor or major aid, chief complaint, care, EMS hand-off, and refusals. |
| *Lost / Found Person* | Description, search actions, and reunification (personal info restricted). |
| *Boat Rescue / Vessel Assist* | Vessel details, persons aboard, and estimated vessel value. |
| *Drowning / Fatal or Near-Fatal Incident* (Approval) | Guarded/unguarded status, timeline, resuscitation, and notifications. |

#### USLA annual statistics {#usla-annual-statistics}

The daily log's count fields follow the United States Lifesaving Association national reporting categories. Open **Records → Saved reports → USLA annual statistics** (available once you publish a Daily Log definition from the pack):
- **Totals & By Beach:** Sums all *finalized* daily logs for the chosen calendar year (dated by the log's own Date field, so a Dec 31 log entered Jan 3 still counts in December; open drafts are flagged separately).
- **Individual Reports Cross-Check:** Counts individual Water Rescue, Medical Aid, Lost/Found, Boat Rescue, and Drowning reports alongside the daily log totals — amber variances immediately highlight a missing report or log tally.
- **CSV / PDF & Annual Email:** Export CSV/PDF for the USLA portal, or schedule *USLA annual statistics* under **Profile → Reporting → Add scheduled report** (e.g., January 5 for the prior year, or weekly in-season for year-to-date).

#### Beach attendance and activity {#beach-attendance-and-activity}

Open **Records → Saved reports → Beach attendance and activity** to answer chief and city-council staffing questions:
- **Attendance & Heat Map:** Combines daily attendance estimates with hourly *Attendance counts* rows into day-by-hour heat maps (have towers count on the hour).
- **Rates per 100,000 Attendance:** Standard USLA comparison metric across beaches, broken down by warning flag, hazard, and rescue cause.
- **Time from Call to Water:** Links each *Water Rescue Report* to its Call; when lifeguards set **In Water** (towers) or **On Scene** (rescue craft), Resgrid reports median and 90th-percentile dispatch-to-water times ([Time from call to water](../web-app/records/reports-and-exports#time-from-call-to-water)).
- **Year-over-Year & Export:** Compares the current season side-by-side against the same dates last year with one-click CSV and PDF exports.

### 3.5 Tower Checklists, Aquatic Inventory, Protocols & Enforced Certifications (Free)
**Why it matters for Aquatic Safety:** Ensuring every tower opens with working AED pads, full oxygen cylinders, rescue cans/tubes, and USLA-certified guards protects swimmers and insulates your agency from liability.

**How to configure it:**
1. **Checklists & Inventory (`Checklists` & `Inventory`):** Schedule daily *Lifeguard Tower Opening*, daily *Rescue Watercraft Pre-Operation*, shift *Beach Patrol Vehicle Check*, and *AED Readiness Check*; track tubes, cans, boards, radios, AEDs, and expiring oxygen/first-aid supplies in [Inventory](../web-app/inventory).
2. **Protocols & Free Training (`Protocols` & `Trainings`):** Load the *Lifeguard operations starter set* (have your medical director review LG-103 and require pre-season acknowledgement) and *Lifeguard in-service training* categories.
3. **Certifications (Free — `Business Ops → Certifications`):** Load the **Lifeguard and Aquatic** gallery presets (*Open Water Lifeguard*, *Pool/Waterfront Lifeguard*, *Physical Requalification*, *RWC Operator*, *Boat Operator*, *Emergency Oxygen*, *Spinal Injury Management*, *BLS/CPR*, *EMR/EMT*) and enforce them on *Lifeguard* and *RWC Operator* roles (**Enforce** mode).

*Full setup & usage guide:* [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Protocols](../web-app/protocols/) · [Certifications](../web-app/business-ops/certifications)

### 3.6 Announcements & Tower Alert Screens
**Why it matters:** Guards sit alone in towers, and conditions change several times a day.

- **[Announcements](../web-app/announcements):** Publish *Rip current warning for the north beach today* for the shift on duty and let it end at closing time. Guards see it when they open the app in the tower.
- **[New calls full screen](../apps/big-board#call-alerts):** In the headquarters tower, pick the beach on the display. New rescues then come up full screen with the driving route from there.
- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Rescue craft on a trailer need longer than one at the waterline: *On trailer* `420`, *At the waterline* `60`.

---

## Step 4 — Optional Paid Add-Ons Valuable for Lifeguard & Aquatic Safety

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Readiness Pro (Rescue Craft, ATV, Tower & Oxygen/AED Work Orders)
- **Value for Lifeguard & Aquatic Safety:** Saltwater and sand punish rescue watercraft (PWCs), patrol trucks, towers, and medical gear. **Readiness Pro** converts failed daily RWC, patrol truck, or AED/oxygen tower checks directly into tracked mechanic/quartermaster **Work Orders**, pulls defective craft **Out of Service**, and schedules recurring engine-hour and seasonal **Equipment Service** maintenance automatically.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

### Paid Add-On: Workforce Pro (Tower Shift Handovers, Supervisor Review, Tasks & Injury/Exposure Logs)
- **Value for Lifeguard & Aquatic Safety:** Captures signed morning/evening beach condition handovers across towers (**Shift Logs**), requires captain **Supervisor Review** on daily AED/RWC safety checks, tracks seasonal repair/beach-hazard follow-up **Tasks**, automates peak-weekend shift callbacks (**Hiring Assistant**), and documents guard bloodborne, marine-envenomation, or sun/heat injuries under **Wellness & Exposures**.
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Shift Logs](../web-app/workforce-pro/shift-logs) · [Supervisor Review](../web-app/workforce-pro/supervisor-review) · [Wellness & Exposures](/web-app/personnel/my-exposures)

### Paid Add-On: LMS Add-On (Rookie Guard Academy, Swim/Rescue Skill Sheets & Junior Lifeguard Portal)
- **Value for Lifeguard & Aquatic Safety:** Runs seasonal rookie lifeguard academies and USLA recertification **Classes** with QR attendance check-in, digitizes physical swim, spinal-board, and *Submerged Victim Search* **Skill Sheets & Task Books**, issues verifiable certificates, and even manages public **Junior Lifeguard** or pool-operator registrations via the **External Learners** portal!
- **Full setup & usage guide:** [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Classes](../web-app/trainings/classes) · [Skills & Task Books](../web-app/trainings/skills-and-task-books) · [External Learners](../web-app/trainings/external-learners)

### Paid Add-On: Push-to-Talk (PTT) & Resgrid Relay, plus Business Ops (Optional)
- **Push-to-Talk (PTT) & Resgrid Relay:** Connects HQ, roving trucks, and inland pool supervisors over encrypted LTE PTT and bridges marine VHF / beach UHF repeaters into Resgrid via [Resgrid Relay](../apps/relay/radio-bridge). *Guide:* [Voice & Audio](../web-app/voice-audio).
- **Business Ops (Optional — Private Pool Contracts & Ocean Event Standbys):** Private aquatics management firms and municipal beach patrols can quote and invoice triathlons, surf contests, open-water swims, and HOA pool contracts using **Bids**, **Contracts**, and **Invoicing** with Stripe online payments. *Guide:* [Business Ops Overview](../web-app/business-ops/overview) · [Invoicing](../web-app/business-ops/invoicing).

---

## Limits to Know

- **Public & Marine Conditions:** NOAA marine feeds cover U.S. waters only; Resgrid does not read external flag sensors or water-quality probes, and flags are updated in the web app.
- **People Counts vs. USLA Attendance:** Sensor counts appear in People Counts reports and workflow alerts — they do not overwrite lifeguard estimates on daily logs.
- **USLA Submission:** Resgrid compiles USLA-ready totals (on screen, CSV, PDF, scheduled email) for entry into the USLA portal; it does not transmit directly to USLA.

---

## Go-Live Verification Checklist

- [ ] Operating profile has *Lifeguard and aquatic safety* and season dates set.
- [ ] Every beach is a Station group; every tower, watercraft, and vehicle is a Unit with roles and enforced certifications.
- [ ] Lifeguard custom status templates applied and **Staffing Reset** set to end of guarded day → *Off Duty*.
- [ ] NOAA **Marine Conditions** sources bound and **Public Conditions** page verified and linked/embedded.
- [ ] Lifeguard Records pack published, **USLA annual statistics** opened once, and **Tower Opening** / **RWC** checklists scheduled.
- [ ] Coastal weather alert zones active and Lifeguard starter protocols sent for pre-season acknowledgement.

Need help with tower tablets, coastal alerts, or offline records? Visit the [Troubleshooting Hub](../troubleshooting/overview).
