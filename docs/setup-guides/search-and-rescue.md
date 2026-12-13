---
sidebar_position: 6
title: Search & Rescue (SAR)
---

# Empty-to-Live Guide: Search & Rescue (SAR) Team

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **volunteer or regional Search & Rescue team** — covering ground, mountain, K9, technical rope, swiftwater, cave, and UAS/drone units that respond to sheriff/park-service callouts, work across multi-hour backcountry missions with limited cell service, and document mission coverage and clues.

---

## How Resgrid Maps to Search & Rescue Operations

| Your SAR Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Specialty / Qualification (K9, Rope, WFR)** | **Personnel Roles + Certifications** | Lets coordinators page *only* the specialties needed for a mission while tracking SARTECH/WFR expiration dates. |
| **Field Search Team / UTV / Drone / CP** | **Units** (`Units`) | Models both physical vehicles/command trailers AND assembled field teams (*Team Alpha* with Team Leader, Navigator, Medic, Searchers). |
| **Cache / Staging / Specialty Squads** | **Station & Organizational Groups** (`Groups`) | Stores cache/trailhead hub addresses and organizes Ground, Technical, K9, Support, and Command rosters. |
| **Sheriff Callout / Mission** | **Call** (`Calls`) | Captures exact coordinates/what3words, attaches CalTopo/SARTopo segments, starts incident chat, and tracks field check-ins. |
| **Availability Polling** | **Messages with Responses** (`Messages`) | Polls who can deploy for tomorrow's 06:00 operational period (*Yes / No / Later*) before committing a roster. |
| **Mission Debrief, Segment POD & Clue Logs** | **Records (SAR Mission Pack)** | Captures field clue reports offline in **Responder** with GPS coordinates and compiles Mission Summaries for the sheriff. |

---

## Step 1 — Core Department Foundation & Backcountry Settings

Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)).

![Department Settings showing Disable Auto-Available, Staffing Reset, and Time Zone options](/img/web-app/department/settings.png)

| Setting | Recommended Value | What It Does & How It Impacts Your Team |
|---|---|---|
| **Organization Type** | *Search & Rescue* | Tailors Admin Assist recommendations to SAR/mission workflows. |
| **Disable Auto-Available** | **On** | **Critical for SAR:** Prevents field teams on a 12-hour backcountry search from being flipped back to *Available* automatically after 1 hour. |
| **Personnel Staffing Reset** | **Off** | Team members set weekly availability intentionally; daily resets would wipe out *Unavailable* travel notices. |
| **Location TTL** (`Mapping Settings`) | `240–480` minutes | Backcountry teams check in intermittently; a longer TTL keeps last-known GPS positions visible on the Command map. |
| **New Call Form Fields** (`Call Settings`) | Show **what3words** & **GPS Coordinates**; require Location | Ensures every trailhead and subject Last Known Point (LKP) has exact coordinates for offline routing. |
| **Modules** | Enable Calls, Mapping, Custom Maps, Personnel, Units, Messages, Calendar, Trainings, Inventory, Checklists, and Records. | Keep Shifts off unless you rotate on-call duty coordinators. |

---

## Step 2 — Specialty Roles, Types & Field Statuses

1. **Types (`Department Menu → Types`):**
   - **Unit Types:** *Ground Team*, *K9 Team*, *Technical Rope Team*, *Swiftwater Team*, *UTV / ATV*, *Drone / UAS*, *Command Post*, *Support Vehicle*.
   - **Call Types:** *Missing Person*, *Overdue Hiker*, *Injured Hiker / Rescue*, *Recovery*, *Evidence Search*, *Mutual Aid*, *Training / Exercise*, *Event Standby*.
   - **Call Priorities:** *Urgent* (immediate response, Critical Alert sound), *Standard* (respond within 1 hour), *Planned* (scheduled search/training, quiet).
   - **Certification Types:** *SARTECH II / III*, *Wilderness First Responder (WFR)*, *Rope Technician*, *Swiftwater*, *K9 Certification*, *Avalanche*, *FAA Part 107 Drone Pilot*, *ICS-100/200/700*.
2. **Groups (`Groups → New Group`):** Create a **Station** group for your Team Cache/HQ plus **Organizational** groups for *Ground*, *Technical*, *K9*, *Logistics/Support*, and *Command*.
3. **Personnel Roles (`Personnel → Manage Roles`):** Create capability roles (*Ground Searcher*, *Team Leader*, *K9 Handler*, *Rope Tech*, *Swiftwater*, *Medical (WFR+)*, *Drone Pilot*, *Radio Operator*, *Incident Commander*, *Logistics*).
4. **Custom Statuses (`Department Menu → Custom Statuses`):** Assign clear **Meanings (Base Types)** on every option:
   - **Personnel:** *Available* (`Available`), *Responding to CP* (`Responding`), *At Command Post* (`On Scene`), *Deployed in Field* (`On Scene`), *Returning* (`Returning`), *Not Available* (`Not Responding`).
   - **Units (Field Teams):** *Staging* (`Available`), *Assigned* (`Responding`), *Searching* (`On Scene`), *Subject Located* (`On Scene`), *Returning* (`Returning`).

---

## Step 3 — Teams, Offline Maps & App Rollout

- **Personnel & Field Teams:** Invite members via **Department Menu → Invites**; have every searcher verify email & SMS and enter their home address (for trailhead ETA calculations). Create **Units** both for vehicles/UTVs (with optional hardware trackers) AND for field teams (*Team Alpha*, *Team Bravo* with roles: *Team Leader*, *Navigator*, *Medic*, *Searcher ×4*).
- **Map Layers & Offline Packs:** Upload trail maps, land ownership, and CalTopo/SARTopo search segments (GeoJSON/KML) under [Mapping → Manage Layers](../web-app/mapping), add trailheads, helispots, and gates as POIs, and instruct every member to download **Offline Maps** inside **Responder → Settings → Offline Maps** before heading into the backcountry.
- **Roll Out the Resgrid Apps:**
  - **Every Searcher → [Responder App](../apps/responder):** Receive critical callouts, answer availability polls, navigate to trailheads, capture offline clue photos/GPS, and sync automatically back at base camp.
  - **Command Post / UTV Tablet → [Unit App](../apps/unit):** Staff field teams at the Command Post, track UTV locations, and complete pre-trip checklists.
  - **Search Manager / IC → [Incident Command (IC) App](../apps/ic):** Assign search teams into sector/segment lanes, monitor 2-hour field check-in timers, log objectives, and keep a chronological command log.
  - **On-Call Duty Coordinator → [Dispatch App](../apps/dispatch):** Vet incoming sheriff callouts via **Dispatcher Desk** before paging the full team.

![Responder Map displaying street and topographic references, apparatus markers, and points of interest](/img/apps/responder/map.png)

![Incident Command board organizing active field teams into operational lanes with Accountability check-ins and Objectives](/img/apps/ic/command-board.png)

---

## Step 4 — Sheriff Callouts, Vetting via Dispatcher Desk & Check-In Timers

- **Vetting Sheriff Callouts (`Dispatcher Desk` + `Call Import`):** Route the sheriff's callout email to your department dispatch import address with **Emailed Calls → Save as Pending** and turn on [Dispatcher Desk](../web-app/dispatcher-desk) (with **Dispatchers must be on a shift** cleared and a 90-second offer timer). That way the week's on-call coordinator vets the request from their phone before paging the entire roster ([SAR Walkthrough](dispatcher-desk-scenarios#search-and-rescue)).
- **Dispatch by Role & Run Cards:** Page *Missing Person* to *Ground Searcher + Team Leader + K9 Handler* (using Manual Selection mode on [Run Cards](../web-app/run-cards) so volunteers self-select their availability).
- **Check-In Timers (`Department Menu → Call Settings`):** Configure a 2-hour *Sector Rotation / Radio Check-In* timer so overdue field teams flag immediately at the Command Post.

---

## Step 5 — Mission Records, Gear Cache, Grant Hours & Radio Bridge

- **SAR Mission Records (`Records`):** From the **SAR Mission Pack**, publish *SAR Mission Summary*, *SAR Segment Debrief* (POD/coverage), and *SAR Clue Report* (restricted fields, offline draft enabled in Responder) plus *ICS 214* and *Exercise / AAR* with **Review Required** by the Operations Chief.
- **Cache Inventory & Gear Checklists (`Inventory`, `Checklists`):** Schedule monthly *Personal 24-Hour Pack* (Personnel), quarterly *Team Cache Inventory* (Group), *UTV Pre-Trip* (Unit), and annual witnessed *Rope Kit Inspection* (Serialized Equipment). Track ropes, harnesses, GPS handhelds, PLBs, and radios with retirement dates as expiry.
- **Certifications & Grant Hours (Free — `Business Ops`):** Track SARTECH/WFR/K9 certs under [Certifications](../web-app/business-ops/certifications) in **Warn Only** mode with 60/30/7-day reminders; log state/EMAC missions under [Deployment Finance](../web-app/business-ops/deployment-finance) to export volunteer hours and receipts for reimbursement or grants (plus optional [Field Costing](../web-app/business-ops/field-costing) for in-kind UTV/drone valuation).
- **Workforce Pro & Relay (Optional):** Use [Wellness & Exposures](/web-app/personnel/my-exposures) for post-mission critical-incident peer-support follow-up, and run [Resgrid Relay](../apps/relay/use-cases.md#search-and-rescue) at the Command Post to bridge VHF/LTE radios into Resgrid PTT and record mission traffic.

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and **Disable Auto-Available** is **On**.
- [ ] Every SAR specialty is configured as a Personnel Role with linked certification requirements.
- [ ] Trailhead POIs and district map layers load cleanly in **Responder**, and members have downloaded **Offline Maps**.
- [ ] A test callout arrives via email/SMS, vets through the on-call coordinator, and dispatches to the test team.
- [ ] One mock mission completes end-to-end: Poll → Callout → IC Board → Offline Clue Report → SAR Mission Summary finalized.

Troubleshooting offline sync, weak-signal GPS, or missing callout alerts? See the [Troubleshooting Hub](../troubleshooting/overview).
