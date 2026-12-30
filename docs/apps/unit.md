---
sidebar_position: 3
title: Unit
---

# Unit

**Resgrid Unit** is built for **shared vehicle and apparatus devices** — mounted tablets and mobile data computers (MDCs) inside engines, ambulances, patrol vehicles, rescue trucks, command vehicles, and delivery vans. Unlike **Responder** (which tracks an individual person), **Unit** represents the apparatus itself, letting the crew update unit status, fill apparatus roles, run assigned call routes, complete daily vehicle checklists, record equipment usage, and communicate on push-to-talk (PTT) voice channels with minimal taps.

<AcademyVideo id="04-apps" />

## Ideal Use Cases

- **Apparatus & Ambulance Cab Tablets** — Mount an iPad, Android tablet, or Windows/Linux MDC in the cab showing live district mapping, active call details, one-tap status changes, and hospital/destination suggestions.
- **Crew Role Accountability** — Track who is riding in each seat (Officer, Driver/Operator, Firefighter, Paramedic, EMT) at the start of each shift.
- **Turn-by-Turn & Multi-Stop Routes** — Follow pre-defined department routes attached to a call or standalone transfer/patrol runs with stop check-ins and geofence arrival prompts.
- **Daily Apparatus Readiness** — Run vehicle and equipment checklists right from the cab tablet; critical failures can automatically flag the unit out of service and create a maintenance work order.
- **Continuous Vehicle GPS Tracking** — Report live unit coordinates to Dispatch, Big Board, and Incident Command — alongside or as backup to [Hardware GPS Trackers](../web-app/unit-tracking).

## Supported Platforms

| Platform | Support Level | Details |
|----------|:------------:|---------|
| **iOS (iPad & iPhone)** | Full | Landscape tablet split-view, CallKeep VoIP PTT, and Critical Alerts |
| **Android (Tablets & Phones)** | Full | Landscape tablet layout, priority channels, and background GPS/BLE services |
| **Web (Browser)** | Full | Runs on Chromebooks and ruggedized vehicle browsers |
| **macOS / Windows / Linux** | Full | Desktop / MDC packages for mounted in-vehicle computers |

## Step-by-Step: Setting Up an Apparatus Tablet

### 1. Sign In and Select the Active Unit

1. Sign in using either a dedicated apparatus account (for example, `engine1-mdc`) or a crew member account, and turn on **Settings → Shared device** if multiple shifts use the tablet.
2. Open **Settings → Unit Selection → Active Unit** and pick the apparatus this tablet belongs to (for example, **Engine 1**).
3. Turn on **Settings → Keep Alive** and **Background Geolocation** (if the vehicle does not use a hardware GPS tracker) so the tablet stays awake and visible on the live map throughout the shift.

![Resgrid Unit Settings screen showing Account, Shared device, Active Unit set to Engine 1 with the Set dispatched call as active switch on, and Preferences](/img/apps/unit/settings.png)

### 2. Navigate the Apparatus Sidebar & Live Map

On tablets and desktops, the **left sidebar** stays pinned beside every screen so the crew never loses sight of unit status, crew roles, active call, or check-in timers:

- **Unit Card** — Displays unit name (*Engine 1*), type, station, map-lock button, audio streams, and PTT voice controls.
- **Status Card** — Color-coded badge showing current unit status (*On Scene*, *Available*, *Responding*, etc.).
- **Roles Card** — Shows filled crew seats (*3 of 3 Roles*); tap to assign or swap crew members in seconds.
- **Active Call Card** — Shows the incident number, title, address, and one-tap buttons to **View** call details, get **Directions**, **Switch** active call, **Release** the unit from the call (`−`), or **Deselect** (`×`).
- **Check-In Card** — Displays active incident PAR / safety check-in countdown with a one-tap **Check In** button.
- **Quick-Launch Bar** — Direct shortcuts to **Chat**, **Checklists**, **Deployments**, **Inventory**, and **Records**.

![Resgrid Unit Map home screen showing pinned Engine 1 sidebar alongside live Cedar Valley district map with incidents, hydrants, staging areas, and hospitals](/img/apps/unit/map.png)

- Pins use your department's [uploaded map icons](../web-app/mapping#custom-map-icons) and automatically color-code by call priority and unit/personnel status ([icons by status and priority](../web-app/mapping#icons-by-status-and-priority)).
- Tap the **info (`i`) button** (bottom right) to open the department's live [map icon legend](../web-app/mapping#map-icon-legend).
- Tap the **layer button** (bottom left) to choose what the map draws: pins by kind, hydrants, points of interest by type and your department's [map layers](../web-app/mapping#map-layers). The choices are remembered on the device, so set up each cab tablet once.

![Unit app map with the Map layers sheet open over the current call](/img/apps/unit/map-layer-switches.png)

:::tip What to leave on
A fire crew wants **Hydrants**, Knox boxes and staging areas. An ambulance crew wants **Hospitals**. A delivery or transit driver wants depots and today's zones. Switch off the rest. See [Clear a crowded map](../how-tos/map-layer-visibility).
:::

### 3. Update Unit Status from the Status Console

Tap the **Status Card** (or open the **Status console**) to transition the unit through its response workflow:

![Resgrid Unit Status Console showing Engine 1 On Scene with Next Statuses buttons (Available, Returning) and Show all statuses option](/img/apps/unit/console.png)

1. **Choose the Next Status** — When your department configures [next statuses](../web-app/custom-statuses#next-statuses), the console presents only the logical next buttons (for example, *Available* and *Returning* while *On Scene*) with a **Show all statuses** link for exceptions.
2. **Hold to Set (Optional)** — When your department enables *Hold to Set Status*, press and hold the button for two seconds (a progress sweep prevents accidental bumps on rough roads; releasing early cancels).
3. **Pick Destination (If Required)** — Statuses configured for destinations prompt for a Call, Station, or Destination POI:
   - **Transport statuses** (*Transporting*, *At Hospital*) automatically pre-select the active call's assigned destination hospital (or keep the hospital the unit is already transporting to if the crew diverted).
   - **Destination lists** rank receiving facilities from the unit's current GPS position — open destinations first, with *Limited*, *Diversion*, and *Closed* badges, capability filter chips (*Cath Lab*, *Helipad*, *Stroke Center*), and [destination rule suggestions](../web-app/destinations#in-the-apps) (*Suggested*, *Missing: …*, *Unavailable now: …*).
4. **Add Optional Note & Save** — Status updates broadcast over SignalR immediately and queue locally when offline.

### 4. Manage Active Calls, Release & Crew Roles

#### Dispatched Call Becomes the Active Call {#dispatched-call-active}

When the unit is dispatched to a call (from the Web System, the Dispatch app, a [run card](../web-app/run-cards), or a call created through the API), the tablet makes that call its active call on its own and shows a short notice, for example *Dispatched: Structure fire is now the active call*. Nobody has to pull to refresh: the status console shows the status Resgrid set on dispatch (the department's [Unit Call Dispatch Status](../web-app/department-settings#unit-status-on-dispatch-and-release)) at the same time.

- **When it happens** — As soon as the dispatch reaches the tablet: the unit's status changes, the call is added or updated, a dispatch notification arrives while the app is open, or the app comes back to the front. A tablet that was closed fills an empty **Active Call** card with the dispatched call when it opens; a call already on the card stays.
- **Which call** — The call the unit is working: the call its latest status points to (the dispatch status points to the new call), otherwise the one open call it is dispatched to. A unit on several open calls whose status points to none of them keeps its active call.
- **The crew's choice wins** — A call picked with **Switch**, or a card cleared with **Deselect**, stays that way until the unit is dispatched to another call.
- **Routes start on their own** — When the call has a [pre-defined route](#call-routes), the unit's run starts and navigation opens, the same as when the crew sets the call active. If the unit is already running another route, the app asks first.
- **Turning it off** — Turn off **Settings → Unit Selection → Set dispatched call as active** on tablets where the crew always picks the active call. The unit's status and the calls list still update on their own.

#### Calls, Release & Roles

- **Calls tab** — Lists all active calls (pending calls never appear until dispatched). Tap any call to view **Info**, **Contact / Site Pre-Plan**, **Protocols**, **Dispatched**, **Timeline**, and **Route** tabs, attach photos/notes, or create/edit/close calls (permission-gated).
- **Release from Call (`−`)** — When stood down while the incident remains open, tap the **`−`** button on the Active Call card. Resgrid automatically sets the unit's configured release status, removes it from the call's active list, and clears the card for the next assignment. See [Releasing a unit or person from a call](../web-app/dispatch-calls#releasing-a-unit-or-person-from-a-call).
- **Crew & Unit Roles** — Tap the **Roles card** (*3 of 3 Roles*) in the sidebar to assign/unassign personnel to each apparatus role, or open the **Crew** screen when the [Shifts workspace](../web-app/shifts.md#shifts-workspace) is enabled to see who is rostered *On now* and *Later today*.

### 5. Follow Pre-Defined Call Routes & Multi-Stop Runs {#call-routes}

When a dispatcher attaches a pre-defined [route](../web-app/routes#routes-on-calls) to a call (or a crew starts a scheduled transport, patrol, or delivery route from the **Routes** tab):

1. **Setting the call active starts the route** — Selecting the call via the call picker, status sheet, or **Set Active**, or the unit being dispatched to it ([Dispatched Call Becomes the Active Call](#dispatched-call-active)), starts the unit's route run and opens turn-by-turn guidance (or the running route view when in-app guidance is not available on the device). The call page also shows **Start route** / **Continue route** with stop progress.
2. **Start leg** — If the route starts at a station or waypoint, guidance directs the unit to the route start first (*Drive to the route start first*), then transitions smoothly to Stop 1 on arrival (or immediately with **Go to the first stop**).
3. **Stop check-ins** — Each stop is checked in and out manually or via geofence arrival, automatically advancing guidance to the next stop.
4. **End leg** — Routes ending at a station or fixed point guide the crew to the end point and display **End route** on arrival.
5. **Handling a route already in progress** — If the unit already has an active or paused run, Resgrid prompts to **End it and start this route**, **Cancel it and start this route**, or **Keep the current route**.

Crews only need access to the call and unit — no special route-management permissions are required.

### 6. Checklists, Inventory, Chat, Field Records & Deployments

- **Checklists & Equipment** — Run apparatus daily/weekly, narcotics, or SCBA checklists right from the cab with witness hand-off and photo evidence. Critical failures can place the unit out of service and trigger a work order (Readiness Pro). View and consume equipment issued to the unit under **Inventory**. See [Checklists](../web-app/checklists) and [Inventory](../web-app/inventory).
- **Unit Chat** — Messages sent from the Unit app are attributed to the apparatus (with the individual crew member recorded), incident channels open automatically for dispatched calls, and direct messages sent to the unit reach the entire crew. See [Chat & Assistant](../web-app/chat).
- **Field Records** — Author **Unit activity** and run records with dispatch/en-route/on-scene timestamps prefilled from status history. See [Records](../web-app/records/overview).
- **Deployments** — Submit whole-crew **daily time reports**, record **usage readings** (odometer, engine hours, fuel) per deployment phase, and draft/validate Cal OES MARS **F-42** reports. See [Deployment Finance](../web-app/business-ops/deployment-finance).
- **Push-to-Talk Voice & Audio Streams** — Join LiveKit WebRTC voice channels with external vehicle-mounted Bluetooth PTT buttons (AINA PTT, B01 Inrico, HYS) and monitor department scanner/radio streams.
- **Alerts While the App Is Open** — A notification that arrives while Unit is on screen opens as an in-app alert showing its type (*Call*, *Message*, *Chat*, …) with **View** to open it, where the app has a screen for it. A [communication test](../web-app/communication-tests#push-notification) alert has **Confirm receipt**, which records the unit's response; a test notification tapped from the lock screen opens the same alert.

### Department Terminology {#department-terminology}

Custom module labels configured under [Terminology](../web-app/department-settings#terminology) (for example, *Apparatus* or *Pre-Plans*) apply automatically across Unit tabs, menus, and Field Records across all supported languages.

## Settings & What Each Option Does

| Setting | Default | What It Does | How It Impacts Your Apparatus Tablet |
|---------|---------|--------------|--------------------------------------|
| **Server** | Resgrid Cloud | Selects Resgrid Cloud or a custom self-hosted API URL. | Hosted agencies keep the default. |
| **Active Unit** | None Selected | Binds this tablet to a specific unit (e.g., *Engine 1*). | Required before unit status buttons, roles, checklists, and GPS tracking become active. |
| **Set dispatched call as active** | On | When the unit is dispatched, that call becomes the active call, and its pre-defined route (if any) starts. See [Dispatched Call Becomes the Active Call](#dispatched-call-active). | A call the crew picks stays until the next dispatch. Turn **Off** where the crew always picks the active call; status and calls still update on their own. Kept on the device across sign-outs. |
| **Login Info** | Signed-in account | Displays the signed-in username and updates credentials. | Use a dedicated unit account or enable **Shared device** so shift changes stay clean. |
| **Shared device** | Off | Enables fast shift-crew sign-in/switching on cab tablets. | Keeps attribution accurate on multi-shift apparatus. |
| **Theme** | System | Light, Dark, or System appearance. | Dark mode preserves night vision in apparatus cabs. |
| **Language** | English | Interface language (10 supported languages). | Translates UI labels while preserving department custom terminology. |
| **Navigation App** | Device default | Picks the maps app launched for directions (*Device default*, *Google Maps*, *Apple Maps*, *Waze*). | Persists across sign-outs; falls back gracefully if the app is not installed. |
| **Keep Alive** | Off | Prevents screen dimming and sleep mode. | Turn **On** for mounted vehicle tablets connected to ignition/shore power. |
| **Background Geolocation** | Opt-in | Continuously reports apparatus GPS location while backgrounded. | Keeps Dispatch and Big Board maps updated even when navigation is in the foreground. Disable if the vehicle already uses a [Hardware GPS Tracker](../web-app/unit-tracking) as primary source. |
| **Bluetooth Device** | None | Pairs BLE PTT headsets or cab-mounted PTT buttons (AINA, B01 Inrico, HYS). | Enables hands-free radio transmission on LiveKit voice channels. |

## Hardware & Permission Requirements

| Permission / Hardware | Required? | Purpose |
|-----------------------|:---------:|---------|
| **GPS / Location (Always)** | Required | Live apparatus positioning, geofenced route stops, and proximity-ranked destinations |
| **Internet (Cellular / Mobile Router)** | Required | Dispatch updates, SignalR status sync, PTT voice, and push notifications |
| **Notifications (Critical Alerts / Priority Channels)** | Strongly recommended | Audible dispatch tones even when navigation is in front |
| **Microphone & Audio / CallKeep** | Optional (required for PTT) | Two-way LiveKit voice channels and background audio |
| **Camera** | Optional | Checklist failure photos and scene attachments |
| **Bluetooth LE** | Optional | External cab or headset PTT buttons |

## Related Documentation

- [Apps Overview](overview) — Compare all five Resgrid apps.
- [Units (Web App)](../web-app/units) — Create apparatus, define crew roles, and configure unit types.
- [Destinations & Availability](../web-app/destinations) — Configure hospital capabilities and destination rules.
- [Hardware GPS Tracking](../web-app/unit-tracking) — Combine in-vehicle telematics trackers with the Unit app.
- [Troubleshooting: Apps, Offline & Voice](../troubleshooting/apps-offline-and-voice) — Resolve tablet sync, GPS, or audio issues.
