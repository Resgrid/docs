---
sidebar_position: 6
title: Search & Rescue (SAR)
---

# Empty-to-Live Guide: Search & Rescue (SAR) Team

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **volunteer or regional Search & Rescue team** — covering ground, mountain, K9, technical rope, swiftwater, cave, and UAS/drone units that respond to sheriff/park-service callouts, work across multi-hour backcountry missions with limited cell service, and document mission coverage and clues.

Every relevant Resgrid module — both **included core features** and **optional Paid Add-Ons** — has its own dedicated section explaining **why it matters for a SAR team**, **how to configure it**, and where to read the full detailed guide.

---

## How Resgrid Maps to Search & Rescue Operations

| Your SAR Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Specialty / Qualification (K9, Rope, WFR)** | **Personnel Roles + Certifications** | Lets coordinators page *only* the specialties needed for a mission while tracking SARTECH/WFR/K9 expiration dates. |
| **Field Search Team / UTV / Drone / CP** | **Units** (`Units`) | Models both physical vehicles/command trailers AND assembled field teams (*Team Alpha* with Team Leader, Navigator, Medic, Searchers). |
| **Cache / Staging / Specialty Squads** | **Station & Organizational Groups** (`Groups`) | Stores cache/trailhead hub addresses (Station Group) and organizes Ground, Technical, K9, Support, and Command rosters (Organizational Groups). |
| **Sheriff Callout / Mission** | **Call** (`Calls`) | Captures exact coordinates/what3words, attaches CalTopo/SARTopo segments, starts incident chat, and tracks field check-ins. |
| **Availability Polling** | **Messages with Responses** (`Messages`) | Polls who can deploy for tomorrow's 06:00 operational period (*Yes / No / Later*) before committing a roster. |
| **Mission Debrief, Segment POD & Clue Logs** | **Records (SAR Mission Pack)** | Captures field clue reports offline in **Responder** with GPS coordinates and compiles Mission Summaries for the sheriff. |

---

## Step 1 — Core Department Foundation & Backcountry Settings

### 1.1 Configure Department Settings
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Department Settings showing Disable Auto-Available, Staffing Reset, and Time Zone options](/img/web-app/department/settings.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Team |
|---|---|---|
| **Organization Type** | *Search and Rescue* | Tailors Admin Assist recommendations to SAR/mission workflows. |
| **Time Zone & 24-Hour Time** | Local zone + **24-Hour On** | Matches ICS operational periods and sheriff dispatch timestamps. |
| **Disable Auto-Available** | **On** | **Critical for SAR:** Prevents field teams on a 12-hour backcountry search from being flipped back to *Available* automatically after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Team members set weekly availability intentionally; daily resets would wipe out *Unavailable* travel notices. |
| **Location TTL** (`Mapping Settings`) | `240–480` minutes | Backcountry teams check in intermittently; a longer TTL keeps last-known GPS positions visible on the Command map. |
| **New Call Form Fields** (`Call Settings`) | Show **what3words** & **GPS Coordinates**; require Location | Ensures every trailhead and subject Last Known Point (LKP) has exact coordinates for offline routing. |

### 1.2 Modules, Branding & Security Permissions
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)** and **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- **Modules:** Turn **On** Calls, Mapping, Custom Maps, Personnel, Units, Messages, Calendar, Documents, Notes, Trainings, Inventory, Checklists, and Records. Keep Shifts off unless you rotate on-call duty coordinators.
- **Terminology (Optional):** Rename *Calls* to *Missions* and *Units* to *Field Teams* if desired.
- **Security:** Restrict **Create / Close Calls** to *Admins, Incident Commanders & Duty Coordinators* so accidental all-team pages cannot happen; restrict **View Personal Info** to *Admins & Team Leaders*; require **2FA** for admins and coordinators.

---

## Step 2 — Specialty Groups, Roles, Types, Field Teams & Statuses

### 2.1 Build Your Cache Station & Specialty Squads (Groups)
Need help choosing between Station Groups and Organizational Groups? Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create a **Station Group** for your **Team Cache / Command HQ** (with physical street address so it serves as an Inventory stock location and staging destination).
2. Create **Organizational Groups** for *Ground*, *Technical / Rope*, *K9*, *Swiftwater*, *UAS / Drone*, *Logistics / Support*, and *Command* (or put everyone in your Cache Station Group and assign multiple specialties via **Roles** below so cross-trained members show up in every specialty they hold!).
3. **Neighboring teams and helicopters:** To have run cards propose a partner team or a police helicopter, put their units in a separate group and tick **External resources**. Your overviews keep showing only your own team. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Create Capability Roles, Types & Priorities
Follow **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)** and **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**:
- **Personnel Roles:** *Incident Commander*, *Operations Chief*, *Team Leader*, *Ground Searcher*, *K9 Handler*, *Rope Tech*, *Swiftwater Tech*, *Medical (WFR+)*, *Drone Pilot (Part 107)*, *Radio Operator*, *Logistics*. Set role order and custom map icons so Team Leaders, Medics, and K9 Handlers stand out on the search map.
- **Unit Types:** *Ground Team*, *K9 Team*, *Technical Rope Team*, *Swiftwater Team*, *UTV / ATV*, *Drone / UAS*, *Command Post*, *Support Vehicle*.
- **Call Types:** *Missing Person*, *Overdue Hiker*, *Injured Hiker / Rescue*, *Recovery*, *Evidence Search*, *Mutual Aid*, *Training / Exercise*, *Event Standby*.
- **Call Priorities:** *Urgent* (immediate response, Critical Alert sound), *Standard* (respond within 1 hour), *Planned* (scheduled search/training, quiet).
- **Call Templates:** Create templates for *Missing Person — Immediate Callout*, *Technical Rescue*, and *Scheduled Multi-Day Operational Period*.

### 2.3 Configure SAR Custom Statuses with Base Types
Follow **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**. Verify every option carries its exact **Meaning (Base Type)**:
- **Personnel Statuses:** *Available* (`Available`), *Responding to CP* (`Responding`, Destination: *Calls*), *At Command Post* (`On Scene`), *Deployed in Field* (`On Scene`), *Returning* (`Returning`), *Not Available* (`Not Responding`).
- **Units (Field Teams & Vehicles):** *Staging* (`Available`), *Assigned* (`Responding`, Destination: *Calls*), *Searching* (`On Scene`), *Subject Located* (`On Scene`), *Returning* (`Returning`), *Out of Service* (`Maintenance`, Note **Required**).

### 2.4 Create Field Teams / Vehicles, Invite Members & Roll Out Apps
Follow **[Adding Units, Unit Types & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Create **Units** both for physical vehicles/UTVs/command trailers (with optional hardware GPS trackers) AND for assembled field search teams (*Team Alpha*, *Team Bravo* with crew seats: *Team Leader*, *Navigator*, *Medic*, *Searcher ×4*).
- Invite searchers, verify every member's email and SMS contact ([Contact Verification](../web-app/contact-verification)), and have members enter their home address for trailhead ETA calculations.
- **Roll Out the Resgrid Apps:**
  - **Every Searcher → [Responder App](../apps/responder):** Receive critical callouts, answer availability polls, navigate to trailheads, download **Offline Maps**, capture offline clue photos/GPS, and sync automatically back at base camp.
  - **Command Post / UTV Tablet → [Unit App](../apps/unit):** Staff field teams at the Command Post, track UTV locations, follow access routes, and submit pre-trip checklists.
  - **Search Manager / IC → [Incident Command (IC) App](../apps/ic):** Organize search teams into sector/segment lanes, monitor 2-hour field check-in timers, track tactical objectives, and maintain a chronological command log.
  - **On-Call Duty Coordinator → [Dispatch App](../apps/dispatch):** Vet incoming sheriff callouts via **Dispatcher Desk** before paging the full team.
  - **ICP Monitor → [Big Board](../apps/big-board):** Live command tent display showing deployed teams, check-in countdowns, weather alerts, and search map.

![Responder Map displaying street and topographic references, apparatus markers, and points of interest](/img/apps/responder/map.png)

![Incident Command board organizing active field teams into operational lanes with Accountability check-ins and Objectives](/img/apps/ic/command-board.png)

---

## Step 3 — Core Operational Features for Search & Rescue (Included Free)

### 3.1 Sheriff Callout Vetting via Call Import & Dispatcher Desk
**Why it matters for SAR:** Sheriff dispatch emails often start as preliminary inquiries (*overdue hiker — cell ping still pending*). Paging 80 volunteers at 01:30 before an Incident Commander confirms a mission creates severe volunteer burnout.

**How to configure it:** Follow **[Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications)**:
1. Connect your county sheriff's callout email to your department's [Call Import](../web-app/call-import) address and set **Emailed Calls → Save as Pending**.
2. Turn on the free **[Dispatcher Desk](../web-app/dispatcher-desk)** with *Dispatchers must be on a shift* cleared and a 90-second offer timer ([SAR Desk Walkthrough](dispatcher-desk-scenarios#search-and-rescue)).
3. Your on-call Duty Coordinator reviews the pending request right in the **Dispatch** app on their phone, calls the sheriff's deputy if needed, and then dispatches only the needed Roles (*Ground Searcher + Team Leader + K9 Handler*).

*Full setup & usage guide:* [Call Import](../web-app/call-import) · [Dispatcher Desk](../web-app/dispatcher-desk) · [Callbacks & Emergency Recall](callbacks-and-emergency-recall)

### 3.2 Backcountry Mapping Layers, Trailhead POIs, Offline Maps & Weather Alerts
**Why it matters for SAR:** Cell coverage disappears quickly past the trailhead. Giving searchers pre-downloaded offline maps, trailhead/helispot POIs, CalTopo/SARTopo search boundaries, and NOAA storm alerts keeps field teams oriented and safe.

**How to configure it:**
1. **Layers & POIs (`Left Menu → Mapping`):** Import trailhead, landing-zone (LZ), gate, and water-source POIs; upload GeoJSON/KML search segments or land-ownership overlays under **Manage Layers**.
2. **Offline Maps (`Responder → Settings → Offline Maps`):** Have members download your county's backcountry map tiles on Wi-Fi before mission season.
3. **Weather Alerts (`Left Menu → Weather Alerts`):** Subscribe to your mountain/county NWS zones so flash-flood, winter-storm, and lightning warnings post automatically to the ICP Big Board and Responder.
4. **What each map shows (`Mapping → Layers`):** Under **Layers on call maps**, set trail names and mile markers to **Show**, because callers use them to say where they are, and old search segments to **Hide**. On the ICP monitor, switch on only this mission's segments. See [Clear a crowded map](../how-tos/map-layer-visibility).

*Full setup & usage guide:* [Mapping & Layers](../web-app/mapping) · [Custom Maps](../web-app/custom-maps) · [Weather Alerts](../web-app/weather-alerts)

### 3.3 Field Welfare Check-In Timers & Availability Polling
**Why it matters for SAR:** Tracking when each field team last checked in on radio prevents lost or injured searchers from going unnoticed, while structured availability polls let Planning build tomorrow's 06:00 operational period cleanly.

**How to configure it:**
1. **Check-In Timers (`Department Menu → Call Settings`):** Configure a **2-hour Sector / Radio Check-In** timer (warning at 90 minutes) so overdue field teams highlight automatically on **IC** and **Big Board**.
2. **Messages with Responses (`Left Menu → Messages`):** Send a poll (*Available for tomorrow's 06:00 OP? Yes / No / Afternoon Only*) so every member taps one button in Responder and Planning gets an instant headcount.

*Full setup & usage guide:* [Check-In Timers](../web-app/call-checkin-timers) · [Messages](../web-app/messages)

### 3.4 SAR Mission Records, Clue Logs, Cache Inventory & Certifications
**Why it matters for SAR:** Sheriffs and state emergency management offices require documented clue chains, segment Probability of Detection (POD) debriefs, inspected technical rope gear, verified WFR/SARTECH/Part 107 credentials, and volunteer mission hours for grants and state reimbursement.

**How to configure it:**
1. **SAR Mission Records (`Left Menu → Records`):** Activate Records (**Review Required** by Operations Chief) and publish the **SAR Mission Pack**: *SAR Mission Summary*, *SAR Segment Debrief* (POD/coverage), *SAR Clue Report* (restricted fields, offline draft enabled in Responder with GPS photo capture), plus *ICS 214* and *Exercise / AAR*.
2. **Cache Inventory & Checklists (`Inventory` & `Checklists`):** Track ropes, harnesses, carabiners, PLBs, GPS handhelds, and radios as **Serialized Assets** with retirement dates as expiry; schedule monthly *Personal 24-Hour Pack* (Personnel), quarterly *Team Cache Inventory* (Group), *UTV Pre-Trip* (Unit), and annual witnessed *Rope Kit Inspection* checklists.
3. **Certifications & Grant Hours (Free — `Business Ops`):** Track *SARTECH II/III*, *WFR*, *Rope Tech*, *Swiftwater*, *K9*, *FAA Part 107*, and *ICS-100/200/700* under [Certifications](../web-app/business-ops/certifications) in *Warn Only* mode with 60/30/7-day reminders; log missions under [Deployment Finance](../web-app/business-ops/deployment-finance) to export volunteer hours and mileage receipts for sheriff/grant reimbursement.
4. **Resgrid Relay (Free / Open Source):** Run [Resgrid Relay](../apps/relay/use-cases.md#search-and-rescue) on an ICP laptop to bridge VHF/UHF search repeaters into Resgrid PTT and record all mission radio audio.

*Full setup & usage guide:* [Records Overview](../web-app/records/overview) · [Inventory](../web-app/inventory) · [Checklists](../web-app/checklists) · [Certifications](../web-app/business-ops/certifications) · [Deployment Finance](../web-app/business-ops/deployment-finance)

### 3.5 Announcements, Assembly Times & Verified Contacts
**Why it matters:** A mission moves faster than a briefing sheet, and members are spread over a mountain, a command post and their homes.

- **[Announcements](../web-app/announcements):** Publish *Command channel moves to TAC 4 at 14:00* for the groups in the field, with a push notification. An app that already loaded it shows it on time, even without coverage.
- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Give the snowcat or boat a status such as *Trailer, crew assembling* with the time your team really needs, for example `1800`. Run cards then compare it honestly with a truck that is ready to leave.
- **[Contact Method Verification](../web-app/contact-verification):** Callouts come rarely, so a wrong number is noticed too late. Check verification every season with a [communication test](../web-app/communication-tests).

---

## Step 4 — Optional Paid Add-Ons Valuable for Search & Rescue Teams

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)):

### Paid Add-On: Push-to-Talk (PTT) Voice
- **Value for SAR:** Connects searchers, K9 handlers, support drivers, and base camp coordinators over Starlink or cellular data when VHF repeaters don't reach deep valleys or out-of-county mutual-aid searchers lack programmed local radio channels — and pairs seamlessly with [Resgrid Relay](../apps/relay/radio-bridge) to bridge VHF/UHF repeaters.
- **How to configure it:** Enable PTT under **Subscription & Billing**, create *Command*, *Ops / Field*, and *Logistics* channels under **Department Menu → Voice**, and link Relay at the ICP.
- **Full setup & usage guide:** [Voice & Audio (PTT)](../web-app/voice-audio) · [Resgrid Relay for SAR](../apps/relay/use-cases.md#search-and-rescue)

### Paid Add-On: Incident Back Office (Multi-Day & Mutual-Aid Search Operations)
- **Value for SAR:** When a missing-person search stretches past 24 hours and brings in mutual-aid counties, state air assets, and dozens of outside K9/ground teams, **Incident Back Office** runs formal **ICS 211 Check-In**, multi-period **Planning**, **Logistics** feeding/lodging/resource requests, **Finance** state reimbursement tracking, and formal **Demobilization** sign-out so no searcher leaves the mountain unaccounted for.
- **How to configure it:** Activate Incident Back Office under **Subscription & Billing**, seed NIMS SAR positions, and open an incident linked to your active Mission Call whenever a search enters Operational Period 2.
- **Full setup & usage guide:** [Incident Back Office Overview](../web-app/incident-back-office/overview) · [Planning & Check-In](../web-app/incident-back-office/planning) · [Logistics](../web-app/incident-back-office/logistics)

### Paid Add-On: Advanced Data Protection (ADP)
- **Value for SAR:** Protects sensitive missing-person medical/mental-health histories, juvenile identities, family phone numbers, and law-enforcement evidence/clue notes with department-key envelope encryption and step-up MFA audit trails.
- **Full setup & usage guide:** [Advanced Data Protection](../web-app/data-protection)

### Paid Add-On: Readiness Pro (Technical Rope, UTV & Boat Maintenance)
- **Value for SAR:** Automatically generates tracked quartermaster/mechanic **Work Orders** whenever a team fails a UTV pre-trip, boat engine check, or rope/harness inspection — and locks out damaged life-safety gear until repaired or retired.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

### Paid Add-On: LMS Add-On & Workforce Pro (Optional)
- **LMS Add-On:** Digitizes probationary ground-searcher, K9, swiftwater, and technical-rope **Skill Sheets & Task Books**, hosts training courses, and proves annual SAR readiness qualifications. *Guide:* [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Skills & Task Books](../web-app/trainings/skills-and-task-books).
- **Workforce Pro:** Tracks confidential post-mission critical-incident peer-support follow-up under [Wellness & Exposures](/web-app/personnel/my-exposures) and quartermaster follow-up [Tasks](../web-app/workforce-pro/tasks).

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and **Disable Auto-Available** is **On**.
- [ ] Every SAR specialty is configured as a Personnel Role with linked certification requirements.
- [ ] Trailhead POIs and district map layers load cleanly in **Responder**, and members have downloaded **Offline Maps**.
- [ ] A test callout arrives via email/SMS, vets through the on-call coordinator on **Dispatcher Desk**, and dispatches to the test team.
- [ ] One mock mission completes end-to-end: Availability Poll → Callout → IC Board → Offline Clue Report → SAR Mission Summary finalized.

Troubleshooting offline sync, weak-signal GPS, or missing callout alerts? See the [Troubleshooting Hub](../troubleshooting/overview).
