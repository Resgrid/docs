---
sidebar_position: 5
title: Run Cards & Automatic Dispatch
---

# Run Cards & Automatic Dispatch

A **run card** is a pre-planned response package: *"for a high-priority structure fire in District 1 send two engines, a truck, a rescue and a chief; on the second alarm add a tender and a brush unit."* Resgrid matches every new call against your run cards by **priority and call type**, works out which specific units and people should go — by **station response area** or by **closest available unit** — and either dispatches them automatically or pre-populates the New Call page for the dispatcher to confirm. Optional **move-up / backfill** recommendations keep station coverage intact.

Feature flag: `Dispatch.RunCards`. Menu: **Department dropdown → Dispatch Settings → Run Cards**, or `/User/RunCards`.

![Run cards](/img/web-app/run-cards/index.png)

<AcademyVideo id="05-calls" />

## Department-wide dispatch settings

**Department → Dispatch Settings → Run Cards & Automatic Dispatch** sets the defaults every card inherits:

| Setting | Options / meaning |
|---|---|
| **Automatic resource selection mode** | *Manual only* (cards define requirements but nothing is selected automatically), *Station based* (units from the station whose response area contains the call, cascading to the next nearest station on shortfall), *Closest unit* (nearest available resources by GPS / station location). |
| **Automatically dispatch recommended resources** | On: matched cards dispatch immediately when the call is created (including calls from email/SMS import and the API). [External units](#external-resources) stay off the call unless you page them. Off: recommendations pre-populate the New Call page for dispatcher review. |
| **Minimum unit staffing to dispatch** | Units staffed below this level (Partially staffed, Degraded …) are not selected even if their status matches. Units without defined roles always pass. |
| **Enable move-up / backfill recommendations** | After selection, check station coverage minimums and recommend relocating resources to depleted stations. |
| **Use own resources first** | In closest-unit and station-based mode. Off (the default): units and people of [external groups](groups-stations#external-resources) are ranked together with your own. On: they are picked only for what your own cannot fill, even when an external unit is closer. See [Own resources first](#own-resources-first). |
| **Closest unit response tuning** | For closest-unit mode: what "closest" means (**Rank closest units by**: *Fastest response* or *Shortest distance*, see [below](#fastest-response-or-shortest-distance)), maximum age of a GPS position, maximum radius, whether stale positions may still be used, ordering by driving ETA (and how many candidates get a drive-time lookup), and the two **turnout times** — *In-quarters turnout* and *Mobile turnout* (see below). |
| **Station coverage minimums** | Per station: minimum number of each unit type or personnel role that should remain available, a radius for closest-unit mode, enabled flag. |

Station response areas come from the **geofences** you draw on [Groups & Stations](groups-stations).

## How closest-unit mode measures a unit

Closest-unit mode ranks units by **response time**: how long the crew needs to get moving (the *turnout*) plus the travel time to the call. Where a unit is measured from decides which turnout applies:

![Closest unit response tuning with turnout times](/img/web-app/run-cards/closest-unit-tuning.png)

| The unit is… | Measured from | Turnout added |
|---|---|---|
| In a status whose **base type is In Quarters** (see [Custom Statuses](custom-statuses)) | Its **station's location**, whatever its GPS says | **In-quarters turnout** |
| In any other available status, with a GPS position | Its **live GPS position** (subject to the maximum location age) | **Mobile turnout** |
| Without any GPS position | Its **station's location** — it is taken to be at home | **In-quarters turnout** |

- **Station** means the station picked with the unit's current status (*Set Status*, or the apps, on an option whose destination is a station). A status set without a station uses the unit's own station. Station-based mode, coverage minimums and move-ups count the unit for the same station.
- A unit status option can have its own **Turnout time** (see [Custom Statuses](custom-statuses)), which replaces both turnout times above while a unit is in that status: for example 180 seconds with the crew at the station and 420 with the crew at home.
- Using the station for an in-quarters unit matters when the GPS comes from a tablet or phone: a device left on a desk, or a crew member's phone that went home, is not where the vehicle is.
- Both turnout times default to **0**, which ranks purely by distance (the behaviour before turnout times existed). Values above 1,800 seconds are capped.
- Travel time is a straight-line estimate unless **Order by driving ETA** is on, in which case the best candidates are re-ranked on turnout plus routed drive time.
- Example: an ambulance at its station 1 km away (2 min turnout + ~2 min travel) is ranked after an ambulance already on the road 1.5 km away (30 s turnout + ~3 min travel).
- A station needs coordinates (or a geofence, or an address that can be geocoded) on [Groups & Stations](groups-stations) for units to be placed there.

### Fastest response or shortest distance

**Rank closest units by** decides what "closest" means, for every closest-unit run card and for the [Nearest Units](dispatch-calls#nearest-units) list on New Call and Update Call:

| Option | Units are ranked by | Drive times |
|---|---|---|
| **Fastest response (turnout + travel time)** (the default) | Turnout plus travel time, as described above. | With **Order by driving ETA** on, the **ETA shortlist size** fastest candidates for each requirement get a routed drive time and are re-ranked on it. They are picked ahead of the units that only have a straight-line estimate. |
| **Shortest distance** | Straight-line distance to the call, whatever the turnout or drive time. Response time only breaks a tie. | With **Order by driving ETA** on, the **ETA shortlist size** nearest candidates for each requirement still get a routed drive time. It is shown with the pick, but never changes the order. |

- In a conditional run card, rows that ask for the *first arriving* unit still go to the fastest unit in either mode, and time conditions (*arrives before*, *available within*) measure the unit the card would pick, on its drive time when it has one.
- Station-based run cards ignore this setting: they fill from the station cascade as before.
- A straight-line estimate can be far too optimistic where the roads don't go straight to the call: a river, a one-way system or a city circulation plan can turn 3 km into a 13-minute drive. If a unit that should win sits just outside the shortlist, raise **ETA shortlist size** so its real drive time is looked up.
- Example: MUG 1 is 13 minutes away by road and MUG 2 is 6 minutes away in a straight line. With a shortlist of 1 only MUG 1's drive time is known, so MUG 1 is picked. With a shortlist of 2 both are looked up and MUG 2 wins if its drive really is shorter.

### Own resources first {#own-resources-first}

If you keep another organisation's units in an [external group](groups-stations#external-resources), run cards can pick them like any other unit. **Use own resources first**, under **Closest unit response tuning**, turns them into a backup.

![Use own resources first option in Dispatch Settings](/img/web-app/run-cards/own-first-setting.png)

| Setting | Two ambulances needed; the closest one belongs to the county | Fits |
|---|---|---|
| **Off** (the default) | The county ambulance and your closest one | Automatic aid: whoever is closest goes |
| **On** | Your own two, even though one is further away. If only one of yours is free, the county fills the second place | Mutual aid on request, paid contractors, units another control room manages |

*Off: the county ambulance is picked because it is closest.*

![Run card test with Use own resources first off](/img/web-app/run-cards/own-first-off.png)

*On: the same test picks the department's own two ambulances.*

![Run card test with Use own resources first on](/img/web-app/run-cards/own-first-on.png)

- It works in *closest unit* and in *station based* mode, for units and for people, and for every run card in the department.
- Your own resources that are inside their **rest period** still go before external ones.
- In station-based mode, all your own stations come before an external one, even when the call is inside the external station's response area.
- An external unit is never suggested for a move-up and never sent automatically to a call that is waiting for resources, whether this is on or off.
- External units are proposed but not paged, unless **Page external resources** is on in **Dispatch Settings**. While it is off, automatic dispatch and *strike next alarm* leave them off the call, count them as a shortfall and add a call note naming them ([details](../how-tos/external-resources#paging)).
- Check the result on the run card's **Test / Simulate** tab before you rely on it. Nothing is dispatched by a test.

### External resources and run cards {#external-resources}

A run card treats an [external group](groups-stations#external-resources) of either type, and everything under it, as another organization. Three settings work together:

| Setting | Where | Decides |
|---|---|---|
| **External resources** | On the group | *Whose* units and people they are |
| **Use own resources first** | Dispatch Settings, under **Closest Unit Response Tuning** | *When* a run card may pick them |
| **Page external resources** | Dispatch Settings, under **Unit Dispatch Settings** | *Whether* they are told, and whether automatic dispatch puts them on the call |

![Page external resources option in Dispatch Settings](/img/web-app/groups/page-external-resources.png)

**The order in which each requirement is filled:**

| Selection mode | **Use own resources first** off | **Use own resources first** on |
|---|---|---|
| **Manual only** | Nothing is picked | Nothing is picked |
| **Station based** or **Closest unit** | 1. Rested units, yours and theirs<br/>2. Units inside their rest period | 1. Your own rested units<br/>2. Your own units inside their rest period<br/>3. External rested units<br/>4. External units inside their rest period |

Within each step, *station based* starts with the stations whose response area contains the call and goes on to the next nearest; *closest unit* starts with the fastest or nearest, as set. Minimum staffing and dispatchable statuses apply to external units as they do to yours.

**What happens to an external unit the card picks:**

| How the call goes out | Paging off (the default) | Paging on |
|---|---|---|
| **A dispatcher** applies the recommendation and saves | On the call, not paged | On the call and paged |
| **Automatic dispatch** (web, apps, API, email, text and scheduled calls, and [pending calls](dispatch-calls#pending-and-scheduled-calls) when a dispatcher sends them) and **Strike next alarm** | Kept off the call. Counted as a shortfall, named in a call note. No replacement is looked for | On the call and paged |
| **A unit frees up** for a call that is waiting for resources | Never sent by itself; dispatchers are alerted | Never sent by itself; dispatchers are alerted |
| **Move-ups** | Never suggested | Never suggested |

The call note names the unit and its station:

![Call note naming County Medic 21, which the run card called for but automatic dispatch left off the call](/img/web-app/run-cards/external-withheld-note.png)

**What dispatchers see before they send:**

- On the web **New Call** page the recommendation adds the note *From another organization, not paged by Resgrid: (names). A dispatcher has to request them there.*
- In the Dispatch app the recipient picker lists the proposed unit with a **Not paged** badge, even while **Show external** is off.
- On the web, with automatic dispatch on, New Call ticks nothing in advance; the run card runs when you save. A unit you tick yourself always stays on the call, external or not.

**People** in external groups can fill a role requirement if they have an account in your department, hold the role and are available. In station-based mode they must be in a **Station Group**; someone directly in the Organizational parent is never picked.

**Conditional run cards** use the same order. A row is filled from its own unit types first, external ones included, and only then from its substitutes. With **Use own resources first** on, *arrives before* and *available within* measure your own unit first.

**An external unit already on the call** counts toward the requirements. Once your dispatcher has requested *County Medic 21* and added it, the card stops asking for that ambulance.

:::tip Don't set coverage minimums for an external station
Resgrid would watch it like one of yours and alert you when their station is empty.
:::

### Travel modes and road closures

Each unit is measured the way it travels, as set by the [travel mode](units#travel-mode) of its unit type or of the unit itself:

| Travel mode | Travel time |
|---|---|
| **Driving** (the default) | The routed road drive time, with the unit's vehicle size and weight limits and live traffic where configured. Driving units rank exactly as before |
| **Cycling**, **On foot** | Routed on cycle routes or footpaths; with an average speed set, the routed distance at that speed. A straight-line estimate is the distance × 1.3 at the mode's speed (15 km/h cycling, 5 km/h on foot, unless set) |
| **Air** | The straight line at the unit's air speed (180 km/h unless set). Never routed, so it needs no drive-time lookup and is not marked as an estimate |

- Turnout times are added on top, the same for every mode.
- Personnel (responders) are always measured as driving.
- Active [road closures](mapping#road-closures) that stop the unit's kind of traffic change its routed time: full closures are routed around as far as the installation's routing provider can, or charged the closure's detour time where it can't; partial closures slow the time spent inside them. Air units never meet a closure. Straight-line estimates ignore closures, so they matter for the units on the drive-time shortlist.
- The recommendation adds a note for each closure the drive times account for: *Drive times account for the road closure 'City marathon'.*
- The same measurement is used by conditional run cards, the [Nearest Units](dispatch-calls#nearest-units) list and the Awaiting Resources estimates.

Example: a festival closes the town centre to vehicles (a full closure that stops vehicles only). For a call on the far side of the centre, the ambulance 1 km away has to drive around it and needs 9 minutes, while the bike team 1.2 km away rides 1.5 km of streets through the centre in 6 minutes and is ranked first.

### When the call has no location

Closest-unit and station-based selection need the call's location. If the call has none, the card's **home station** is used instead and the recommendation says so; without a home station every requirement is reported as a shortfall (*"Call has no usable location"*).

- On the **New Call** page the recommendation refreshes as soon as the call is placed on the map — by **Find Address**, **What3Words**, **Find Plus Code**, clicking the map or dragging the pin. Picking the priority and type first is fine.
- When a call is saved with an address but no map pin (from the web, the apps, the API, email or SMS import), Resgrid geocodes the address (or What3Words) before the run card runs.

## Building a run card

**New Run Card** opens an editor with five tabs.

![Run card editor](/img/web-app/run-cards/new.png)

| Tab | What to set |
|---|---|
| **General** | Name, description, **Disabled**, per-card overrides of the department defaults (selection mode, auto-dispatch, minimum staffing) and a **home station** used when a call has no location. |
| **Triggers** | One or more triggers by **call priority**, **call type**, or **priority and type**. A card matches a call when *any* trigger matches; the most specific match wins (priority + type beats type, which beats priority). |
| **Alarm levels** | Level 1, 2, 3 … each with **unit type requirements** (e.g. Engine × 2, Ladder × 1) and **personnel role requirements** (e.g. Chief × 1, Paramedic × 2). Levels are **additive**: escalating to level 2 dispatches level 2's resources on top of what is already assigned. Name levels (*Working fire*) if you like. |
| **Dispatchable statuses** | Which unit statuses, personnel statuses and staffing levels count as *available* for this card. Leave empty to use the standard availability rules. |
| **Test / Simulate** | Pick a priority, type, location and alarm level and see what would be dispatched right now — nothing is actually dispatched. |

## How it plays out on a call

1. A call is created (web, app, email/SMS import, API).
2. The best-matching run card is found. Its alarm-level-1 requirements are filled from available resources using the selection mode.
3. If **auto-dispatch** is on, those resources are dispatched immediately, except [external ones](#external-resources) while they are not paged; otherwise the New Call page shows the recommendation for the dispatcher to accept or edit.
4. Escalating the call's **alarm level** (from the call page or the apps) fills the next level's requirements.
5. **Adding resources** to an active call, on the web [Update Call](dispatch-calls) page or in the [Dispatch app](../apps/dispatch#run-cards-and-recommendations), shows what the call's run card still needs at its current alarm level: the units and people already on the call count toward the requirements first (a unit of the required type, a person holding the required role, each counted once), and only what is missing is recommended. Nothing is dispatched until the dispatcher confirms.
6. If **move-up** is on and a station drops below its coverage minimum, a recommendation to relocate a unit appears.
7. The decision is recorded and can be captured as **evidence** on a [Record](records/authoring#evidence).

## Setup examples

| Department | Run cards |
|---|---|
| **Volunteer fire, 2 stations** | *Structure fire* (priority High + type Fire): L1 Engine×2, Tender×1, Chief role×1; L2 adds Engine×1 from the neighbouring station. *Medical*: Rescue×1, EMT role×2. Station-based mode, auto-dispatch off (officer reviews). |
| **Career fire, 5 stations** | Cards per type with closest-unit mode, auto-dispatch on, coverage minimums (1 engine per station), move-ups enabled. |
| **EMS** | *ALS emergency*: Ambulance×1 + Paramedic role×1; *BLS*: Ambulance×1. Minimum staffing *Fully staffed*. |
| **EMS with recognised turnout times** (e.g. Belgian ambulance / MUG) | Closest-unit mode ranked by **Fastest response**, **Order by driving ETA** on with a shortlist of 3–5; *At station* status with base type **In Quarters**; *Available on the road* (radiofonisch) with base type **Available**; In-quarters turnout **120**, Mobile turnout **30**. |
| **SAR** | *Missing person*: Team leader role×1, Searcher role×6, K9 role×1 — manual selection (people, not apparatus). |
| **Security** | *Alarm response*: Patrol unit×1 closest-unit, auto-dispatch on; *Medical on site*: adds First-aid role×1. |
| **Industrial ERT** | *Hazmat release*: Hazmat team×1 + Safety officer role×1 + Fire brigade×1; coverage minimum keeps one crew in the plant. |
| **Event medical, private EMS** | *Medical at event*: Ambulance×2, closest-unit mode. The public ambulance service in an external group, **Use own resources first** on. |
| **Fire with automatic aid** | *Structure fire*: Engine×3, closest-unit mode. Neighbouring engines in an external group, **Use own resources first** off, so the closest three are picked. If you dispatch automatically, turn **Page external resources** on, or your dispatcher has to request the neighbour from the call note. |

## Technical reference

| Item | Value |
|---|---|
| Routes | `/User/RunCards/{Index,New,Edit,Preview}`, `/User/Dispatch/GetDispatchRecommendation?priority=&type=&latitude=&longitude=&alarmLevel=`; v4 `GET RunCards/GetRecommendation` (new call) and `GET RunCards/GetCallRecommendation?callId=&alarmLevel=` and `/User/Dispatch/GetCallDispatchRecommendation?callId=&priority=&type=&latitude=&longitude=` (Update Call; form values override the stored call) (adding resources, both built by `DispatchRecommendationRequest.ForCallInProgress`: `DispatchRecommendationRequest.CountDispatchedTowardRequirements` at the call's current level; a higher level previews Strike Next Alarm, filled in full) |
| Settings | Department settings 58–60 (dispatch mode, auto-dispatch, tuning). Setting 60 is `DispatchRecommendationConfig`: location ages, radius, stale inclusion, routed ETA + shortlist, rest period, staffing gate, move-up, `InQuartersTurnoutSeconds`, `MobileTurnoutSeconds`, `OwnResourcesFirst`, `ClosestUnitRanking` (`ClosestUnitRankingModes`: `FastestResponse` 0, `ShortestDistance` 1; distance mode makes no routed lookups). Station coverage rows per group |
| Unit placement | `UnitResponseOrigin` (shared with the New Call nearest-units board): In Quarters base type (23) → station, else GPS fix, else station. Results carry `PositionSource`, `TurnoutSeconds`, `ResponseSeconds` (turnout + travel); `EtaSeconds` is travel only |
| Travel modes and closures | `UnitTravelProfile` (M0314: the unit's `TravelMode` / `TravelSpeedKmh`, else its type's) drives `IGeoService.GetTravelEstimateAsync`: walking and cycling routing profiles, air as a straight line (`EtaSources.Direct` 3, never routed), straight-line estimates × `UnitResponseOrigin.EstimatedRoadDistanceFactor` (1.3). The department's active closures for the unit's mode go with each routed lookup (`IRoadClosureService.GetRoutingClosuresAsync`); each closure is noted once per recommendation |
| Model | `RunCard`, `RunCardTrigger`, `RunCardAlarmLevel`, `RunCardUnitRequirement`, `RunCardRoleRequirement`, `RunCardStatusSelection`, `StationCoverageMinimum` |
| Feature flag | `Dispatch.RunCards` (seeded by M0116) |
| Workflow events | Run-card activation, escalation and move-up events (48–51) are available as triggers |
| Design | `int-Coordination/docs/architecture/run-cards-dispatch-design.md` |
