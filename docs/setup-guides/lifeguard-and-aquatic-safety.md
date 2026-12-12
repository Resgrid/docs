---
sidebar_position: 8.5
title: Lifeguard & Aquatic Safety
---

# Setting Up a Lifeguard or Aquatic Safety Agency

For ocean and lake beach lifeguard agencies, marine safety departments, waterfront and water park operators, and large pool programs. In Resgrid a **beach or pool is a station group**, a **lifeguard tower, rescue watercraft, rescue boat or beach patrol vehicle is a unit**, a **rescue, medical aid or lost child is a call**, and the daily tower log and incident reports are **records**.

Start by ticking **Lifeguard and aquatic safety** in the [operating profile](../web-app/help-setup#operating-profile) (and *Seasonal* operating hours with your season dates if you are seasonal). Admin Assist then suggests the modules lifeguard agencies use, the lifeguard templates are badged in the protocol, course and training category libraries, and the [department import](../web-app/import-and-migration/configure.md) suggests calling calls *Incidents* and personnel *Lifeguards*. Set the organization type to **Lifeguard and Aquatic Safety** under [Department Settings](../web-app/department-settings#organization-types) (a description only; nothing is hidden by it).

## 1 — Department settings

| Setting | Value |
|---|---|
| Time zone, address, map centre | The agency headquarters; centre the map on the beach. |
| 24-hour time | Your choice; most agencies log rescues to the minute. |
| [Call numbering](../web-app/department-settings#call-numbering) | Your own incident numbers: pattern `LG-{YYYY}-{SEQ}` with 4 sequence digits writes `LG-2026-0153` and starts again each year (or at your fiscal or season year start). |
| Staffing reset | At the end of the guarded day → *Off duty*. |
| Suppress notifications for | *Off duty*. |
| Mapping settings | Personnel location TTL 15 min; unit (vehicle and watercraft) tracking on. |
| Modules | Shifts, Checklists, Records, Trainings, Certifications, Inventory and Weather alerts on; Routes on if you run beach patrol routes. |
| Security policy | View users / units **group only** if several beaches are run by different supervisors; seasonal staff with the *User* role. |

## 2 — Types

| Type | Values |
|---|---|
| **Unit types** | Lifeguard Tower (class *Rescue*), Rescue Watercraft (*Watercraft*), Rescue Boat (*Watercraft*), Beach Patrol (*Patrol*: truck, UTV or ATV), Supervisor Truck (*Command*). The meaning is suggested from the name. |
| **Call types** | Water Rescue, Swimmer in Distress, Rip Current Rescue, Submerged Victim / Missing Swimmer, Boat in Distress, Medical Aid – Minor, Medical Aid – Major, Marine Life Sting, Lost Child / Lost Person, Ordinance Enforcement, Lightning – Clear the Water, Public Assist. Classes (*Rescue*, *Medical*, *Law enforcement*, *Disaster / weather*) are suggested from the names. |
| **Priorities** | Low, Medium, High, Emergency (built-in) are enough; Emergency for any person in the water. |
| **Certifications** | From the **Lifeguard and aquatic** category of the [certification type templates](../web-app/business-ops/certifications.md): Open Water Lifeguard, Pool / Waterfront Lifeguard, Lifeguard Physical Requalification, Rescue Watercraft Operator, Rescue Boat Operator, Emergency Oxygen Administration, Spinal Injury Management, Lifeguard Instructor; plus BLS (CPR/AED) and NREMT EMR / EMT where your lifeguards hold them. |

## 3 — Groups, roles, statuses

- **Station group per beach or pool** with its address and a geofence; an **organisational group** per district or season crew. Beach supervisors are group admins.
- **Roles**: Lifeguard, Senior Lifeguard, Lifeguard Supervisor, RWC Operator, Boat Operator, Dispatcher, EMT, Junior Lifeguard Instructor.
- **Custom statuses** (lifeguard templates):
  - *Lifeguard Tower* (units): Guarded · Responding · In Water · Water Closed · Unguarded.
  - *Lifeguard Rescue Craft and Vehicles* (units): Available · On Patrol · Responding · On Scene · Returning · Out of Service.
  - *Lifeguard* (personnel): On Tower · On Patrol · Responding · In Water · On Break · Off Duty.
  - Staffing: *On / Off Duty* (On Duty · On Call · On Break · Off Duty).

## 4 — Units and the roster

- One unit per **tower** (placed at the tower with its fixed location) and per **rescue craft and vehicle** (GPS tracked from the Unit app or a hardware tracker).
- **Unit roles** from the lifeguard templates: *Lifeguard Tower* (two Tower Lifeguards), *Rescue Watercraft* (RWC Operator and Rescue Swimmer), *Lifeguard Rescue Boat*, *Beach Patrol Vehicle*. Requiring the certification on the role keeps an unqualified operator off the watercraft.
- **Editable rosters**: build the season in [Shifts](../web-app/shifts.md) — one shift per beach with the towers' seats, rotating patterns for full-time staff, signups and trades for seasonal staff. Each tower's tablet runs the Unit app and records who is on the tower in its [unit role assignments](../apps/unit.md#unit-role-assignments), so the dispatcher sees who is on which tower.

## 5 — Calls and dispatch

- Dispatchers (or the headquarters tower) use the **Dispatch app** or the web; towers can start a call themselves from the Unit or Responder app with the location from the map.
- **Run cards** from the lifeguard templates: *Water rescue (guarded area)* sends the closest tower and a rescue watercraft, or two towers and a supervisor when no watercraft is within three minutes; *Submerged victim / missing swimmer* sends every close tower, both craft, a rescue boat, a supervisor and an ambulance, with a second level for dive teams and aircraft; *Lost child* and *Medical aid on the beach* send beach patrol.
- **Command boards** for big incidents: *Submerged Victim Search* (water line search, rescue craft, shoreline search, zone cover, medical) and *Mass Rescue / Multiple Victims*.
- **Live incident updates**: call notes, status changes and attachments reach every app as they happen; incident chat channels for the crews on the call.
- **Weather on calls**: with weather alerts on, the alerts for the call location are attached to the call.

## 6 — Records

From the **Lifeguard and Aquatic Safety Pack** in [Records](../web-app/records/definitions.md):

| Definition | Use |
|---|---|
| *Daily Tower / Beach Activity Log* (Quick entry, prefix DAL) | One per tower or beach per day: hours guarded, flag and conditions (water and air temperature, surf, hazards, water quality), **hourly attendance counts**, and the day's activity counts in the USLA categories. |
| *Water Rescue Report* (Review required) | Cause (rip current, surf, swiftwater, scuba, other), how the victim was recognized, method and equipment, distances, each victim's outcome. Victim details are restricted, injuries protected. |
| *Lifeguard Medical Aid* (Review required) | Minor or major aid, complaint, care and disposition, EMS hand-off and refusals. |
| *Lost / Found Person* | Description, search and reunification; the person and the reporting party are restricted. |
| *Boat Rescue / Vessel Assist* | Vessel, persons aboard and estimated value. |
| *Drowning / Fatal or Near-Fatal Incident* (Approval) | Guarded or unguarded, timeline, resuscitation, notifications. |

Records can be filled on phones and tablets (offline too) and exported as PDF or CSV.

### USLA annual statistics {#usla-annual-statistics}

The daily log's count fields follow the categories the United States Lifesaving Association publishes in its national statistics: beach attendance, rescues (with the rip current / surf / swiftwater / scuba / other split), preventive actions, medical aids (minor and major), boat rescues, boat passengers, vessel value, drownings guarded and unguarded, lost and found persons, enforcement actions, public safety lectures and students attending.

**Records → Saved reports → USLA annual statistics** (shown once you have a daily log definition from the pack) adds them up for you:

- **Totals** for the chosen calendar year (the current year runs to today), summed from the *finalized* daily logs dated in the year. The log's own *Date* decides the year, so a December 31 log entered on January 3 still counts in December. Drafts are not counted; the page says how many are still open.
- **By beach / station**: the same totals for each beach named on the logs.
- **Individual reports**: each category counted again from the water rescue (persons rescued, by cause), medical aid (minor or major), lost and found person, boat rescue (rescues, persons aboard, vessel value) and drowning (fatal, guarded or unguarded) reports of the same period. It is a check, not part of the totals; a figure in amber differs from the log total, which usually means a report or a log entry is missing. Attendance, preventive actions, enforcement actions and lectures come only from the logs.
- **CSV** and **PDF** (with *Export records*) to enter in the USLA reporting system or send to your chapter.
- **Every January by e-mail**: under **Profile → Reporting → Add scheduled report**, pick *USLA annual statistics* on a specific date (for example January 5); a delivery in January covers the year just ended, any other month the year to date, so a weekly schedule during the season keeps the chief up to date.

Members whose role sees only some stations get the totals for those stations, with a note saying so. If you need another breakdown (per tower, per month), a [saved report](../web-app/records/reports-and-exports.md#saved-reports) on the daily log with *Sum* aggregates and a *Group by* does it.

Count each rescue once: the individual reports carry the detail, the daily log carries the tally.

The log's water temperature, air temperature and wind can start from NOAA: with [marine data sources](../web-app/marine-conditions.md) set for the beach, **Fill from marine data** on the form fills the blank ones from the nearest buoy (surf height stays yours to enter).

### Beach attendance and activity {#beach-attendance-and-activity}

**Records → Saved reports → Beach attendance and activity** answers the questions a chief and the city ask during the season: which beaches and hours are busiest, how rescues and preventive actions compare with attendance, and what conditions the rescues happen in.

- Pick a **period** (it starts on the current season from the operating profile, or the most recent season out of season) and **All beaches** or one.
- **Attendance** is the day's *Beach attendance (day estimate)* on the logs; the **hourly** chart and the **day-by-hour heat map** come from the *Attendance counts* rows lifeguards add during the day (time, on the beach, in the water), so ask each tower to count at fixed times (for example every hour on the hour).
- **Rates per 100,000 attendance** are the measure USLA uses to compare beaches; a beach with few rescues per 100,000 and many preventive actions is usually a well-guarded one.
- **By flag** and **by hazard** use the flag and hazards on each log; **the water rescue breakdowns** (cause, activity, flag, attendance level, how recognized, rescue method) come from the *Water Rescue Report*s, so fill in those fields on every report.
- **Time from call to water**: link each *Water Rescue Report* to its call, and have lifeguards set **In Water** (towers and lifeguards) or **On Scene** (rescue craft) when they reach the swimmer. The report then shows the median and 90th percentile from dispatch to water, by beach and by how the swimmer was recognized. See [Time from call to water](../web-app/records/reports-and-exports#time-from-call-to-water).
- **Year over year**: for a season (or any period up to 366 days) the report sets the same dates a year earlier beside it, in total and per beach, so the end-of-season report to the city shows attendance, rescues, rates and response times against last season.
- **CSV** and **PDF** (with *Export records*) for council reports and staffing reviews.

## 7 — Readiness

- **Checklists** from the lifeguard templates: *Lifeguard Tower Opening* (unit, daily), *Rescue Watercraft Pre-Operation* (unit, daily), *Beach Patrol Vehicle Check* (unit, each shift); add *AED Readiness Check* for every AED. Turn on *Create a work order on failure* for the watercraft check.
- **Inventory**: rescue tubes and cans, fins, boards, radios, AEDs and oxygen as tracked items at each tower; oxygen cylinders and first aid stock with lots and expiry.

## 8 — Training and protocols

- **Protocols → Templates**: the *Lifeguard operations starter set* (tower operations and surveillance, water rescue, suspected spinal injury, lost and found persons, hazardous conditions and water closures). Fill in your details, have your medical director review LG-103, and require acknowledgement before the season.
- **Training records → Categories**: *Lifeguard in-service training* (physical requalification, rescue skills, medical care, rescue craft, surveillance); set your own hours and tests.
- **LMS** (add-on): the *Lifeguard in-service refresher* starter template (fill it with your own procedures), the *Submerged victim search drill* lesson plan and the *Lifeguard water rescue* skill sheet for skills checks.
- Certification **requirements** on the roles (Open Water Lifeguard and Physical Requalification on *Lifeguard*; Rescue Watercraft Operator on *RWC Operator*) with **Enforce** on, so nobody is rostered with a lapsed credential.

## 9 — Communication

- **Chat**: a channel per beach (group rule), a supervisors' channel and incident channels.
- **Messages** to the whole staff or a beach; **emergency SMS** through notifications and call dispatch for members who are not in the app.
- **Notes** and **Documents** for standing orders, beach maps and policies; **Protocols** with acknowledgements for anything everyone must read.
- **Weather alerts** with the coastal and marine zones for your beaches: rip current statements, beach hazards statements, high surf advisories, thunderstorms and lightning reach the supervisors and are attached to calls.
- **Notifications**: *Unit status changed* to *Unguarded* or *Water Closed* → supervisors; *Checklist missed* → beach supervisor; *Certification requirements due* reminds each lifeguard before a credential lapses.

## 10 — Public beach conditions

Turn on the [Public Conditions page](../web-app/public-conditions.md) (**Department menu → Public Conditions → Settings**) so swimmers and the city see each beach's flag before they arrive. A lifeguard department starts with beach warning flags (green, yellow, red, double red), *Lifeguard on duty* wording and the coastal weather alerts (rip current statements, beach hazards statements, high surf advisories, marine and thunderstorm warnings).

- **Locations**: tick each beach (station group); give it its public name and order along the coast.
- **Staffing**: a beach shows *Lifeguard on duty* while one of its towers is *Guarded*, *Responding*, *In Water* or *Water Closed*, set within the last 12 hours, so a tower left on *Guarded* overnight does not show as staffed. List *Lifeguard Tower* under **Unit types that count** if watercraft and vehicles should not count.
- **Who sets the flag**: by default each beach captain (group admin) updates their own beach. To let every lifeguard set their own tower's beach, set **Update public conditions** to *Everyone* with **Group only** on.
- **Each morning**: set the flag, hazards and a short note per beach; publish notices for closures, jellyfish or events. **History** under each beach is the flag log.
- **Marine conditions**: under **Marine Conditions → Sources**, give each beach its NOAA buoy, tide station and surf zone (**Suggest** lists the nearest ones). Lifeguards then see water temperature, waves, wind, tides and the surf zone forecast's rip current risk per beach, the public page shows them (**Show marine conditions for each location**, on by default for a lifeguard department), and the daily log's **Fill from marine data** fills water temperature, air temperature and wind. See [Marine Conditions](../web-app/marine-conditions.md).
- **Embed** the page on the city's beach page with the embed code (list the city's website under **Websites allowed to embed**), or use the JSON feed for the city's own site or app.

## 11 — Analytics

- **Reports**: call and unit response times, personnel hours and staffing, certification compliance, CSV/PDF downloads.
- **Map visualizations**: *Time of day*, *Seasonal patterns* and *Repeat locations* show where and when rescues happen along the beach; *Patrol coverage* shows where beach patrol drove.
- **[Beach attendance and activity](#beach-attendance-and-activity)** for attendance, rescues and preventive actions per beach, over time, by hour and by flag, the time from call to water, and the same dates a year earlier; **Records analytics** and saved reports for anything else on the logs.
- **[People Counts](../web-app/people-counts.md)** for automatic foot traffic: give each beach zone or pool deck an area with its capacity, and let people counters or camera systems that count on the device send counts with an API key (or have towers enter head counts). Lifeguards see how full each zone is now, workflows alert supervisors when a zone is nearly full or full, and the People Counts report shows the busiest days and hours for staffing. Resgrid stores the counts only, never images or device identifiers.

## Limits

- The [public conditions page](../web-app/public-conditions.md) shows what lifeguards set plus, optionally, NOAA [marine conditions](../web-app/marine-conditions.md) (United States waters only): Resgrid does not read your own flag sensors or water quality feeds, and conditions are set from the web app (not yet from the mobile apps).
- **Attendance** on the daily log and in the USLA totals is still the lifeguards' estimate: [People Counts](../web-app/people-counts.md) from sensors are reported on their own and do not fill the log. Resgrid accepts counts only; it does not connect to cameras or read video.
- Resgrid **does not submit** to USLA; it produces the totals (on screen, CSV, PDF and by e-mail) that you enter in the USLA reporting system.

## First-week checklist

- [ ] Operating profile: *Lifeguard and aquatic safety* ticked, season dates set
- [ ] Every beach as a station group; every tower, watercraft and vehicle as a unit with its role template
- [ ] Lifeguard status templates applied; staffing *On / Off Duty*
- [ ] Certification types added from the *Lifeguard and aquatic* templates; requirements enforced on the roles
- [ ] Lifeguard pack definitions published; USLA annual statistics opened once and scheduled to the chief for January
- [ ] Tower opening and watercraft checklists scheduled
- [ ] Weather alert zones set to the coastal and marine zones
- [ ] Marine Conditions sources set for each beach (buoy, tide station, surf zone)
- [ ] People Counts areas added for zones with people counters (optional), with an API key holding *Send people counts*
- [ ] Public Conditions page set up, beaches ticked, page turned on and linked or embedded on the city's beach page
- [ ] Lifeguard operations protocols edited, reviewed and sent for acknowledgement
