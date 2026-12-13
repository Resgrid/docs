---
sidebar_position: 13
title: Lifeguard & Aquatic Safety
---

# Empty-to-Live Guide: Lifeguard & Aquatic Safety Agency

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for an **ocean or lake beach lifeguard agency, marine safety department, waterfront/water-park safety team, or municipal aquatic program** — combining tower/watercraft dispatch, NOAA marine conditions, public beach-flag pages, USLA annual statistics, beach attendance analytics, and automated foot-traffic people counts.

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

## Step 1 — Operating Profile, Department Settings & Call Numbering

1. Start in **Admin Assist → Setup Wizard → Department Operating Profile** ([Setup Wizard & Report](../web-app/help-setup#operating-profile)): tick **Lifeguard and aquatic safety** (and *Seasonal* with your season dates if you run seasonally). This badges lifeguard templates across Protocols, Trainings, Courses, and Import & Migration.
2. Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)):

| Setting | Recommended Value | What It Does & How It Impacts Your Beaches |
|---|---|---|
| **Organization Type** | *Lifeguard and Aquatic Safety* | Tags your agency for setup suggestions without restricting any modules. |
| **Time Zone & 24-Hour Time** | Beach local zone + **24-Hour On** | Logs rescue dispatch-to-water times accurately to the minute. |
| **Call Numbering** | Pattern `LG-{YYYY}-{SEQ}` (4 digits) | Generates clean annual incident numbers (`LG-2026-0153`) resetting each year or season ([Call Numbering](../web-app/department-settings#call-numbering)). |
| **Personnel Staffing Reset** | **On** — End of guarded day → *Off Duty* | Automatically transitions guards off duty after towers close so overnight alerts never wake seasonal guards. |
| **Suppress Notifications For** | Tick **Off Duty** | Keeps off-duty guards quiet between guarded days. |
| **Personnel Location TTL** | `15` minutes (`Mapping Settings`) | Keeps roving patrol and rescue craft pins accurate on the district map. |
| **Modules** | Turn **On** Calls, Mapping, Shifts, Checklists, Records, Trainings, Certifications, Inventory, Weather Alerts, Marine Conditions, Public Conditions, People Counts (and Routes if you patrol beaches). | Activates the full aquatic safety toolset. |
| **Security & Permissions** | Set **View Users / Units** to *Group Only* if separate supervisors run independent beaches; assign seasonal staff the *User* role. | Keeps multi-beach administration cleanly separated. |

---

## Step 2 — Aquatic Types, Roles, Status Templates & Unit Seats

1. **Types (`Department Menu → Types`):**
   - **Unit Types:** *Lifeguard Tower* (Class: `Rescue`), *Rescue Watercraft* (`Watercraft`), *Rescue Boat* (`Watercraft`), *Beach Patrol* (`Patrol`), *Supervisor Truck* (`Command`).
   - **Call Types:** *Water Rescue*, *Swimmer in Distress*, *Rip Current Rescue*, *Submerged Victim / Missing Swimmer*, *Boat in Distress*, *Medical Aid – Minor*, *Medical Aid – Major*, *Marine Life Sting*, *Lost Child / Lost Person*, *Ordinance Enforcement*, *Lightning – Clear the Water*, *Public Assist*.
   - **Call Priorities:** Keep *Low / Medium / High / Emergency* — reserve **Emergency** (Critical Alert) for any person in the water.
   - **Certifications (`Business Ops → Certifications`):** Load the **Lifeguard and Aquatic** gallery presets (*Open Water Lifeguard*, *Pool / Waterfront Lifeguard*, *Lifeguard Physical Requalification*, *Rescue Watercraft Operator*, *Rescue Boat Operator*, *Emergency Oxygen Administration*, *Spinal Injury Management*, *Lifeguard Instructor*, plus *BLS/CPR* and *EMR/EMT*).
2. **Groups (`Groups`):** One **Station** group per beach or pool (with geofence and beach captain as Group Admin); **Organizational** groups per district or seasonal crew.
3. **Roles (`Personnel → Manage Roles`):** *Lifeguard*, *Senior Lifeguard*, *Lifeguard Supervisor*, *RWC Operator*, *Boat Operator*, *Dispatcher*, *EMT*, *Junior Lifeguard Instructor*. Enforce required certifications on *Lifeguard* and *RWC Operator* (**Enforce** mode) so nobody is rostered with a lapsed credential.
4. **Custom Statuses (`Department Menu → Custom Statuses`):** Apply the built-in **Lifeguard** templates (every option pre-mapped to its **Meaning / Base Type**):
   - *Lifeguard Tower (Units):* Guarded · Responding · In Water · Water Closed · Unguarded.
   - *Rescue Craft & Vehicles (Units):* Available · On Patrol · Responding · On Scene · Returning · Out of Service.
   - *Lifeguard (Personnel):* On Tower · On Patrol · Responding · In Water · On Break · Off Duty.
   - *Staffing:* On Duty · On Call · On Break · Off Duty.

---

## Step 3 — Towers, Rescue Craft, Shifts & App Rollout

- **Units (`Units`):** Create one Unit per tower (fixed coordinates) and per rescue watercraft/boat/beach truck (GPS tracked via **Unit** app or hardware tracker), using lifeguard Unit Role templates (*Lifeguard Tower* = 2 Tower Lifeguards; *RWC* = Operator + Rescue Swimmer).
- **Season Rosters (`Shifts`):** Build one shift per beach covering tower seats, rotating patterns for full-time guards, and signups/trades for seasonal staff.
- **App Rollout:**
  - **Towers & Rescue Vehicles → [Unit App](../apps/unit):** Guards assign who is seated in the tower on the Roles card, tap *In Water* / *On Scene* (driving accurate time-to-water metrics), and run tower opening & RWC checklists.
  - **HQ Tower / Dispatch → [Dispatch App](../apps/dispatch) + [Big Board](../apps/big-board):** Dispatch water rescues via lifeguard **Run Cards** (*Water Rescue*, *Submerged Victim*, *Lost Child*) and monitor every tower's guarded status.
  - **Submerged Victim / Mass Rescue → [Incident Command (IC) App](../apps/ic):** Run *Submerged Victim Search* (water line, rescue craft, shoreline, zone cover, medical) and *Mass Rescue* command boards.
  - **Every Lifeguard → [Responder App](../apps/responder):** Shift schedules, open shift signups, beach chat channels, emergency alerts, and offline tower logs/rescue reports.

---

## Step 4 — Public Beach Flags, NOAA Marine Data & People Counts

### 4.1 Connect NOAA Marine Conditions & Publish Public Beach Flags

1. Open **Department Menu → Marine Conditions → Sources** ([Marine Conditions](../web-app/marine-conditions)) and click **Suggest** on each beach to bind the nearest NOAA buoy, tide station, and surf zone.

![Marine Conditions page displaying live NOAA buoy water temperature, wave height, wind, tide predictions, and rip-current forecast](/img/web-app/marine-conditions/index.png)

2. Open **Department Menu → Public Conditions → Settings** ([Public Conditions](../web-app/public-conditions)):
   - Tick each beach (station group), set its public display order, and verify *Unit types that count* includes **Lifeguard Tower** (so a beach displays *Lifeguard on duty* only while at least one tower has been set *Guarded / Responding / In Water / Water Closed* within the last 12 hours).
   - Enable **Show marine conditions for each location** and copy the embed code (whitelisting the city's domain under **Websites allowed to embed**) or JSON feed for your municipal website.
   - Each morning, captains update each beach's warning flag (*Green / Yellow / Red / Double Red*), hazards, and notices; every change is logged under **History**.

![Public Conditions page for setting live warning flags, active hazards, and public notices per beach](/img/web-app/public-conditions/index.png)

### 4.2 Track Live Crowd Capacity with People Counts

Open **Department Menu → People Counts** ([People Counts](../web-app/people-counts)) to define beach zones or pool decks with capacity thresholds. Connect automatic foot-traffic counters via API key (Resgrid stores counts only — never images or device IDs) or let towers log headcounts, triggering supervisor workflows as zones approach capacity.

![People Counts page tracking live zone occupancy and historical crowd capacity across beaches or facilities](/img/web-app/people-counts/index.png)

---

## Step 5 — Records, USLA Annual Statistics, Beach Analytics & Readiness

### 5.1 Lifeguard Records Pack

Enable the **Lifeguard and Aquatic Safety Pack** under [Records → Definitions](../web-app/records/definitions):

| Definition | Use |
|---|---|
| *Daily Tower / Beach Activity Log* (Quick Entry, prefix `DAL`) | One per tower/beach per day: guarded hours, flag & conditions (auto-fill water/air temp & wind via **Fill from marine data**), **hourly attendance counts**, and USLA activity tallies. |
| *Water Rescue Report* (Review Required) | Cause (rip current, surf, swiftwater, scuba, other), recognition method, equipment, distances, and outcomes (victim details restricted). |
| *Lifeguard Medical Aid* (Review Required) | Minor or major aid, chief complaint, care, EMS hand-off, and refusals. |
| *Lost / Found Person* | Description, search actions, and reunification (personal info restricted). |
| *Boat Rescue / Vessel Assist* | Vessel details, persons aboard, and estimated vessel value. |
| *Drowning / Fatal or Near-Fatal Incident* (Approval) | Guarded/unguarded status, timeline, resuscitation, and notifications. |

### USLA annual statistics {#usla-annual-statistics}

The daily log's count fields follow the United States Lifesaving Association national reporting categories. Open **Records → Saved reports → USLA annual statistics** (available once you publish a Daily Log definition from the pack):

- **Totals & By Beach:** Sums all *finalized* daily logs for the chosen calendar year (dated by the log's own Date field, so a Dec 31 log entered Jan 3 still counts in December; open drafts are flagged separately).
- **Individual Reports Cross-Check:** Counts individual Water Rescue, Medical Aid, Lost/Found, Boat Rescue, and Drowning reports alongside the daily log totals — amber variances immediately highlight a missing report or log tally.
- **CSV / PDF & Annual Email:** Export CSV/PDF for the USLA portal, or schedule *USLA annual statistics* under **Profile → Reporting → Add scheduled report** (e.g., January 5 for the prior year, or weekly in-season for year-to-date).

### Beach attendance and activity {#beach-attendance-and-activity}

Open **Records → Saved reports → Beach attendance and activity** to answer chief and city-council staffing questions:

- **Attendance & Heat Map:** Combines daily attendance estimates with hourly *Attendance counts* rows into day-by-hour heat maps (have towers count on the hour).
- **Rates per 100,000 Attendance:** Standard USLA comparison metric across beaches, broken down by warning flag, hazard, and rescue cause.
- **Time from Call to Water:** Links each *Water Rescue Report* to its Call; when lifeguards set **In Water** (towers) or **On Scene** (rescue craft), Resgrid reports median and 90th-percentile dispatch-to-water times ([Time from call to water](../web-app/records/reports-and-exports#time-from-call-to-water)).
- **Year-over-Year & Export:** Compares the current season side-by-side against the same dates last year with one-click CSV and PDF exports.

### 5.2 Readiness, Training & Weather Alerts

- **Checklists (`Checklists`):** Schedule *Lifeguard Tower Opening* (daily), *Rescue Watercraft Pre-Operation* (daily, *Create a work order on failure* on), *Beach Patrol Vehicle Check* (each shift), and *AED Readiness Check*. Track tubes, cans, radios, AEDs, and expiring oxygen/first-aid supplies in [Inventory](../web-app/inventory).
- **Protocols & Training (`Protocols`, `Trainings`):** Load the *Lifeguard operations starter set* (have your medical director review LG-103 and require pre-season acknowledgement) and *Lifeguard in-service training* categories (plus LMS *Submerged victim search drill* and *Water rescue skill sheet* if licensed).
- **Coastal Weather Alerts (`Weather Alerts`):** Subscribe to coastal/marine NWS zones so rip current, high surf, and lightning warnings alert supervisors and attach automatically to calls.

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
