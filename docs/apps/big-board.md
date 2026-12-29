---
sidebar_position: 5
title: Big Board
---

# Big Board

**Resgrid Big Board** is a customizable wall-display and situational-awareness dashboard built for **fire stations, EMS bases, dispatch rooms, Emergency Operations Centers (EOCs), and briefing rooms**. Compose your display from live widgets — Calls, Units, Personnel, Map, Unit Alerts, Summary counters, Shift Roster, Weather, Notes, and Clock — and mount it on a station TV, monitor, or command tablet.

<AcademyVideo id="04-apps" />

## Ideal Use Cases

- **Station Wall Displays** — Mount a TV in the day room or apparatus bay showing live calls, apparatus statuses, personnel staffing, and an auto-updating district map.
- **Emergency Operations Centers (EOC)** — Build dedicated multi-widget situational awareness screens for command staff and agency liaisons.
- **Unit Status Timer Monitoring** — Keep the **Unit Alerts** widget visible so supervisors spot apparatus that have stayed in *Responding*, *On Scene*, or *At Hospital* past department thresholds.
- **Shift Briefings & Remote Monitoring** — Give chief officers and duty supervisors a single-glance summary of department readiness on desktop, tablet, or browser.

## Supported Platforms

| Platform | Support Level | Best Fit |
|----------|:------------:|----------|
| **Web (Browser)** | Full | Station wall TVs, Chromebooks, kiosk displays, and Docker deployments |
| **macOS / Windows / Linux** | Full | Desktop station monitors and command centers (1400×900 default window) |
| **iPadOS / Android Tablets** | Full | Command vehicles and portable EOC tablets |

## Step-by-Step: Setting Up a Station Display

### 1. Sign In and Add Widgets

When you first sign in to **Big Board**, the dashboard starts blank so you can choose only the panels your station needs:

1. Tap **Add Widget** (or tap the gear icon in the top-right bar to open **Configure Dashboard**).
2. Select a widget tab along the top (**Calls**, **Units**, **Personnel**, **Map**, **Unit Alerts**, **Scheduled Calls**, **Calls Summary**, **Units Summary**, **Personnel Status Summary**, **Personnel Staffing Summary**, **Shift Roster**, **Weather**, **Notes**, or **Time**).
3. Toggle which columns appear, reorder columns with the up/down arrows, and adjust font sizes so text is readable from across the bay.
4. Tap **+ Add to dashboard**, repeat for your other widgets, then tap **Done**.

![Big Board Configure Dashboard screen showing widget tabs, visible column toggles, column order controls, and Add to dashboard button](/img/apps/bigboard/configure.png)

### 2. Arrange and Resize Your Wall Display

Back on **Dashboard**, your live widgets immediately begin updating in real time over SignalR:

![Big Board Dashboard displaying Calls, Units, Personnel, Map, Calls Summary, and Units Summary widgets for Cedar Valley Fire & Rescue](/img/apps/bigboard/home.png)

- Tap **Edit** (top right) to drag widgets into a new layout, resize them across grid columns, or remove panels you no longer need.
- Layout changes are saved locally on the device and restored automatically after browser or TV restarts.
- Turn on **Settings → Keep Alive** so the TV or tablet never dims or goes to sleep.

### 3. Monitor Full-Screen Views from the Side Menu

Even with a tailored dashboard on the home screen, officers can open full-screen views anytime from the side menu: **Calls**, **Personnel**, **Units**, **Map**, **Contacts**, **Notes**, and **Protocols**.

![Big Board full-screen Units view showing all department apparatus, status badges, and station assignments](/img/apps/bigboard/units.png)

![Big Board full-screen Map view displaying live calls, hospitals, apparatus, and street tiles](/img/apps/bigboard/map.png)

## Available Widgets & What Each Shows

### Calls Widget
Displays active dispatch calls with configurable columns (**ID**, **Name**, **Address**, **Timestamp**, **Priority**, **Dispatched**), column ordering, linked-call toggle, and adjustable font size.

### Units Widget
Lists department apparatus with configurable columns (**Name**, **Station**, **Type**, **State**, **Updated**), group filters, group sort order, and font size. When your department configures [unit status timers](../web-app/department-settings), units exceeding a threshold automatically float to the top highlighted in **amber** (warning) or **red** (alert) showing elapsed time in status.

### Unit Alerts Widget
A focused panel showing only units that have exceeded a unit status timer, sorted most urgent first. Dispatchers (members with the **Create Call** permission) can tap an alert to:

- **Acknowledge** — Marks the alert *Seen by (name)* across every Big Board in the department so everyone knows it is being addressed.
- **Mute** — Moves the unit to a collapsed *Muted* section until its status changes or for 15, 30, or 60 minutes (returning as acknowledged when a timed mute expires).
- **Add a note** — Records the explanation (required if your department enables **Reason when acknowledging** in Department Settings).
- **Clear** — Restores full visual alerting.

Status timers highlight units on Big Board and the Dispatch console; they do not send push pages or text messages.

### Personnel Widget
Displays department personnel with configurable columns (**Name**, **Group**, **Staffing**, **Status**, **Roles**, **Timestamp**), optional *Sort responding to top*, *Hide not responding / unavailable*, custom status display labels, group filtering, and adjustable font size.

### Map Widget
Interactive street map displaying live pins for calls, units, personnel, stations, and POIs using your department's [uploaded map icons](../web-app/mapping#custom-map-icons) and [status/priority colors](../web-app/mapping#icons-by-status-and-priority). Configure default zoom, center coordinates, marker visibility toggles, linked calls, and label hiding.

#### Choose what the map shows
A county-wide hydrant map can bury the calls and units a wall display is there to show. Each display can switch off what it does not need:

1. Tap the gear icon to open **Configure Dashboard** and open the **Map** tab.
2. Under **Visible Pins**, switch each kind of pin on or off.
3. Under **Map layers**, switch each of your department's [map layers](../web-app/mapping#map-layers) on or off.
4. Tap **Done**.

![Configure Dashboard, Map tab, with Hydrants off and the Map layers section below the pins](/img/apps/bigboard/map-layer-switches.png)

| Switch | What it does | Switch it off when |
|---|---|---|
| **Show Calls**, **Show Units**, **Show Stations**, **Show Personnel** | The live pins | The board has a different job, for example a map of units only |
| **Hydrants** | Your [hydrant records](../web-app/records/hydrants) | Almost always on a wall display; crews see them in the Unit app |
| **Points of interest** | Every type at once. The types are listed under it, to switch one at a time | Only some types matter here, such as hospitals for an EMS supervisor |
| **Map layers** | One switch for each layer: districts, water mains, event courses | The layer is dense, or about somewhere else |
| **Hide Labels** | Keeps the pins, removes the text under them | The screen is small or the pins are close together |

![Big Board map with calls, units, hospitals and first-due areas visible after hiding the hydrants](/img/apps/bigboard/map-clear.png)

The choices are saved on that display and stay across restarts, so every screen can show something different. A layer nobody has switched here follows its own default, and turns on by itself while its event runs. [Clear a crowded map](../how-tos/map-layer-visibility) covers every map and suggests a setup for each type of department.

### External Resources
A wall display should answer one question at a glance: *what can we send right now?* Units, people and stations of [external groups](../web-app/groups-stations#external-resources) (mutual-aid partners, the public ambulance service, a subcontractor) are therefore left out of the Units, Unit Alerts, Personnel, Map and summary widgets.

![Big Board showing only the department's own units, people and counts](/img/apps/bigboard/external-hidden.png)

To show them on a board:

1. Tap the gear icon to open **Configure Dashboard**.
2. Open the tab of any of those widgets, for example **Units**.
3. Under **External resources**, turn on **Show external resources**.
4. Tap **Done**.

![Widget settings with the External resources section and its switch](/img/apps/bigboard/external-setting.png)

It is one setting for the whole board and it is saved on that display, so each screen can differ: own units in the crew room, everyone in a joint command post. The section appears only when your department has an external group.

### Summary & Roster Widgets
- **Calls Summary** — Active call count, optional breakdown by priority, and most recent call.
- **Units Summary** — Total units with counts for Available, Responding, and On Scene.
- **Personnel Status Summary & Personnel Staffing Summary** — Color-coded counts across personnel statuses and staffing levels.
- **Shift Roster** — Shows shifts on duty now and up next, on-duty counts, open slots, and roles still needed (available when the [Shifts workspace](../web-app/shifts.md#shifts-workspace) is enabled).
- **Weather Widget** — Local weather conditions (Imperial, Metric, or Standard) centered on your department's map coordinates or custom coordinates.
- **Notes Widget** — Station announcements and bulletins filtered by category.
- **Time Widget** — High-visibility 12-hour or 24-hour station clock with optional seconds.

### New Calls Full Screen {#call-alerts}

A station display is there to be looked at when the tones go off. With **Settings → Call alerts → Show new calls full screen** on, a new call takes over the whole board: what it is, who goes from this station, and the drive from this station to the scene. It is off until you turn it on.

![A new call filling the Big Board screen, with the units dispatched from Station 1, the route map and the driving directions](/img/apps/bigboard/call-alert.png)

**Set it up for a station**

1. Open **Settings** on the display and find **Call alerts**.
2. Turn on **Show new calls full screen**.
3. Under **This board's station**, pick the station where the screen hangs. Leave it on **No station** for a dispatch center or command post that wants to see every call.
4. Leave **Only calls that dispatch this station** on, so that a crew is not woken for another station's call.
5. Set the two times (see the table) and decide about the driving directions.
6. Create a test call that dispatches one of the station's units and look at the screen from where the crew stands.

![Call alerts settings with Station 1 picked](/img/apps/bigboard/call-alert-settings.png)

| Option | Default | What it does | When to change it |
|---|---|---|---|
| **Show new calls full screen** | Off | A new call covers the board. | On for bay and watch room screens. Off for a board that has to show the overview at all times. |
| **This board's station** | No station | Directions start here, and the board can show only this station's calls. | Always pick one for a screen in a station. |
| **Only calls that dispatch this station** | On | A call shows when it dispatches the station, one of its units, or someone in it or in a group beneath it. | Off in a small department, where everybody wants to see every call. |
| **Time on each call** | 20 seconds | With several calls up, how long each one stays before the next. 5 to 300 seconds. | Longer for a screen people read from far away, shorter for a busy center. |
| **Time a call stays up** | 5 minutes | How long a call can cover the board. 1 to 60 minutes. | About your turnout time plus a minute. Volunteers who drive to the station first need longer. |
| **Show the route and driving directions** | On | Adds the route on the map and the turn-by-turn list. | Off when crews navigate with the Unit app, so that the call details get more room. |

**On the screen**

- The newest call shows at once. With more than one, *Call 1 of 3* and *Next call in 12 s* tell you where you are. **Pause rotation** holds the call on the screen, for example while the crew reads the directions.
- **Close this call** or **Close all** brings the board back early. A call also leaves when its time is up or when it is closed.
- Calls that were already open when the board started do not come up. A pending or scheduled call comes up when it is dispatched.
- Directions need an address or position for both the station and the call, and a server with routing. Without them the screen says why, and *Straight-line estimate, not a road route* means that the distance is not measured by road.
- The settings belong to this display and stay after signing out.

| Department type | Settings that fit |
|---|---|
| **Volunteer fire** | Station picked, **Time a call stays up** 15 minutes, directions on: members arrive one after another and all of them can read it. |
| **Career fire, EMS** | Station picked, only its own calls, 3 minutes, directions on. |
| **Dispatch center, EOC** | No station, 10 seconds on each call, directions off. |
| **Security** | The site's group as the station, so that a site office sees only its own alarms. |
| **Industrial ERT** | The fire hall as the station, 10 minutes, directions off when the plant is not on public road maps. |
| **Lifeguard** | HQ screen without a station, so that every tower's rescue shows. |

### Announcements
A department [announcement](../web-app/announcements#wall-displays) covers the board for 60 seconds, then closes by itself. That does not count as read. Tap **Tap to continue** to close it sooner.

### Push-to-Talk Voice & Audio Streams
Big Board also supports joining department **LiveKit WebRTC** voice channels (including BLE PTT headsets) and playing department radio/scanner **Audio Streams** directly from the station display computer.

## Settings & What Each Option Does

| Setting | Default | What It Does | How It Impacts Your Display |
|---------|---------|--------------|-----------------------------|
| **Server** | Resgrid Cloud | Selects Resgrid Cloud or a custom self-hosted API URL. | Only change for self-hosted deployments. |
| **Login Info** | Signed-in account | Account used to authenticate the wall display. | Best practice: create a dedicated read-only station account (e.g., `station1-board`) so personal password resets do not sign out the TV. |
| **Theme** | System | Switches between Light, Dark, and System appearance. | Dark mode reduces brightness in sleeping quarters and dark dispatch rooms. |
| **Language** | English | Sets the display interface language. | Translates standard UI text while honoring department terminology. |
| **Call alerts** | Off | Shows a new call over the whole board, with the route from the station. See [New Calls Full Screen](#call-alerts). | Turn **On** for bay and watch room screens. |
| **Keep Alive** | Off | Prevents the operating system or screen from sleeping. | Turn **On** for every mounted station display or kiosk. |
| **SignalR Status (Side Menu)** | Connected | Shows live WebSocket connection health plus a manual **Reconnect** button. | Whenever a unit or call updates, Big Board reloads fresh status data from the server so the TV never shows stale information. |
| **Bluetooth Device** | None | Pairs BLE PTT headsets (AINA PTT, B01 Inrico, HYS). | Optional for command post displays used as radio consoles. |

## Self-Hosted Docker Deployment (Optional)

For dedicated station kiosks running self-hosted infrastructure, the web build of Big Board can be served via Docker:

```bash
docker-compose up -d
# Or build and run directly:
docker build -t resgrid-bigboard-web .
docker run -p 3000:80 --env-file .env.docker resgrid-bigboard-web
```

## Related Documentation

- [Apps Overview](overview) — Choose the right Resgrid app for each device.
- [Department Settings](../web-app/department-settings) — Configure Unit Status Timers and Map Center coordinates.
- [Troubleshooting: Maps, GPS & Routes](../troubleshooting/maps-gps-and-routes) — Fix blank maps or incorrect default zoom on wall displays.
