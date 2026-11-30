---
sidebar_position: 4
title: Search & Rescue
---

# Setting Up a Search & Rescue Team

For volunteer SAR teams — ground, mountain, K9, technical rope, swiftwater, cave, drone — that are paged by a sheriff, park service or coordination centre and deploy for hours or days. The emphasis is on **dispatching by capability (roles)**, **maps**, **availability polling** and **mission records**.

## 1 — Department settings

| Setting | Value |
|---|---|
| Disable auto-available | **On** (members should not drift back to *Available* automatically). |
| Staffing reset | Off — availability is set deliberately. |
| Mapping settings | Personnel and unit location TTL 240–480 minutes (field teams report rarely). |
| New Call form fields | Show what3words and coordinates; make location required. |
| Modules | Shifts off (unless you run an on-call rota); Inventory, Checklists, Records, Calendar, Trainings on. |

## 2 — Types

| Type | Values |
|---|---|
| **Unit types** | Ground team, K9 team, Technical team, Swiftwater team, UTV/ATV, Drone, Command post, Vehicle. |
| **Call types** | Missing person, Overdue hiker, Injured hiker / rescue, Recovery, Evidence search, Mutual aid, Training / exercise, Standby (event). |
| **Call priorities** | Urgent (immediate response, full alert), Standard (respond within the hour), Planned (scheduled search / training). |
| **Certification types** | SARTECH II/III, Wilderness first aid / WFR, Rope technician, Swiftwater, K9 certification, Avalanche, Drone pilot (Part 107), ICS 100/200/700. |

## 3 — Groups, roles, statuses

- **Station**: the cache / meeting point (with address). **Organisational** groups: Ground, Technical, K9, Support/Logistics, Command.
- **Roles** (what you dispatch by): Ground searcher, Team leader, K9 handler, Rope tech, Swiftwater, Medical (WFR+), Drone pilot, Radio operator, Incident commander, Logistics.
- **Custom statuses**: personnel — Available · Responding to CP · At command post · Deployed in field · Returning · Not available; staffing — Available this week · Limited · Unavailable · Deployed elsewhere. Units (Team) — Staging · Assigned · Searching · Subject located · Returning.

## 4 — Personnel and units

- Invite members; ask for verified email + mobile, home address (for ETA to the trailhead) and the Responder app.
- Certifications with expiry drive who may be dispatched to technical roles.
- Units are your **teams** (Team Alpha … with roles Team leader, Navigator, Medic, Searcher ×4) and **vehicles** (UTVs, command trailer). Staff teams at the CP from the Unit app.

## 5 — Dispatch

- Callouts arrive by SMS or email from the sheriff — set up **email import** (Generic format) or **text-to-call**; or the duty officer creates the call in the Dispatch app. A text from a **Text-to-Call Source Number** is dispatched as soon as it arrives, so requests the on-call coordinator must vet first go through email import held as pending, or through an [intake channel](../web-app/intake-channels/overview), which always creates a pending call.
- Dispatch to **roles**, not groups: *Missing person* → Ground searcher + Team leader + K9 handler; *Rescue* → Rope tech + Medical.
- **Run cards**: *Missing person* (Urgent + Missing person): Team leader ×1, Ground searcher ×6, K9 team ×1; manual selection mode (people choose to respond).
- **Messages with responses** for availability polls: *Available for a callout starting 06:00 tomorrow? Yes / No / Later*.
- **Check-in timers**: *Sector rotation* 2 h per field team.

### Dispatcher desk

Let the week's on-call coordinator vet every request before the team is paged. On the free [dispatcher desk](../web-app/dispatcher-desk): tick **Route work to on-duty dispatchers** and pick the kinds of work under **Send to the desk** (nothing is routed until you do); clear **Dispatchers must be on a shift** (whoever signs in is on duty); set **Emailed calls** to **Save as pending** so the sheriff's emails wait for the coordinator; and give offers 90 seconds so they can be answered from the field. **Emailed calls** covers the department's dispatch import address, so have the sheriff email that address: a group or station dispatch address still dispatches at once. See [Search and rescue walkthrough](dispatcher-desk-scenarios#search-and-rescue).

## 6 — Mapping

- Layers: trail systems, land ownership, search segments exported from CalTopo/SARTopo (GeoJSON/KML), cell coverage.
- POI types: trailheads, huts, helispots, water sources, gates.
- **Custom maps**: raster tiles of your operating area for offline use; region maps for segments with POA.
- Consider hardware trackers on UTVs and the command trailer.

## 7 — Records (SAR pack)

Enable Records and create definitions from the **SAR Mission Pack**: *SAR Mission Summary*, *SAR Segment Debrief* (coverage / POD), *SAR Clue Report* (restricted). Add *Exercise / AAR* for trainings and *ICS 214* from the Incident Support pack for personal activity logs. Preset *Review required* with the operations chief as reviewer. Capture **unit tracking fixes** and **incident chat** as evidence on the mission summary.

## 8 — Readiness

- **Checklists**: *Personal 24-hour pack* (Personnel target, monthly, self-run), *Team cache inventory* (Group, quarterly), *UTV pre-trip* (Unit), *Rope kit inspection* (Serialized equipment, annual, witness).
- **Inventory**: team cache as a facility with containers; ropes, hardware, GPS units, radios and PLBs as serialized assets with retirement dates as expiry; issue personal gear to members with expected return.
- **Calendar**: trainings with sign-up sheets, fitness sessions, debriefs.
- **Trainings**: navigation, radio, ICS refreshers with quizzes for probationary members.

## 9 — Communication

- Chat channels per team; the incident channel is automatic per callout; **urgent** messages for recall.
- Notifications: *Team leader availability < 2* → coordinator.
- Workflows: *Call created* → email the sheriff's dispatch a confirmation; *Message sent (poll)* → webhook to a roster sheet.
- Voice: PTT channels per team where radio coverage is poor.

## 10 — Business Ops

- **Certifications** (free): SARTECH I–III, WFR/WFA, rope and swiftwater technician, avalanche, K9 team, helicopter operations, ICS-100/200; role requirements *Field team member* = SARTECH II **or** III, *Team leader* = SARTECH I; **Warn only** with holder notifications 60/30/7 days; the compliance report to the training officer quarterly.
- **Deployment Finance** (free): mutual-aid missions (state or EMAC deployments) as *Operational only* or *Cost recovery* deployments; volunteer hours per member from the daily time reports and the time CSV for grant reporting; expenses with receipts for reimbursement claims.
- **Field costing** (Business Ops, optional): resource cost profiles for UTVs, boats and drones to value in-kind contributions in grant applications.

See the [Business Ops overview](../web-app/business-ops/overview) for what is free and what needs the add-on.

## 11 — Workforce Pro

- **Seats**: the logistics and operations leads who assign tasks and review cache checks; team members only if you keep critical incident entries for them.
- **Tasks** ([Tasks](../web-app/workforce-pro/tasks.md)): a quarterly recurring *Check the team cache* for the logistics role, and *Follow-up* tasks after each search (return borrowed radios, debrief the family liaison).
- **Supervisor review** ([Supervisor review](../web-app/workforce-pro/supervisor-review.md)): runs of the team cache checklist with a failed item reviewed by the logistics lead.
- **Wellness** ([Wellness & Exposures](../web-app/workforce-pro/wellness.md)): critical incident entries after difficult searches, with peer support reminders.

See the [Workforce Pro add-on](../web-app/workforce-pro/index.md) for prices (per pack of 25 members) and [who needs a seat](../web-app/workforce-pro/index.md#who-needs-a-seat).

## Using Resgrid Relay

Relay can **bridge** your team's VHF channel to a Resgrid PTT channel from the command post, and join a Rapid Radios, Diga-Talk+ or other LTE push-to-talk talk group through a cabled **donor radio**, so members on the app, on VHF and on LTE radios all hear each other; the **recorder** keeps every transmission for the mission log. See [Relay for search and rescue](../apps/relay/use-cases.md#search-and-rescue).

## First-week checklist

- [ ] Roles match your capability matrix; certifications entered
- [ ] Custom statuses reflect CP → field → return flow
- [ ] Test callout by SMS import received by all
- [ ] Search-area layers loaded on the map and in Responder
- [ ] SAR Mission Summary definition published; a training mission recorded end-to-end
- [ ] SARTECH and first-aid types added; team roles carry requirements
