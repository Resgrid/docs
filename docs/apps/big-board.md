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

### Summary & Roster Widgets
- **Calls Summary** — Active call count, optional breakdown by priority, and most recent call.
- **Units Summary** — Total units with counts for Available, Responding, and On Scene.
- **Personnel Status Summary & Personnel Staffing Summary** — Color-coded counts across personnel statuses and staffing levels.
- **Shift Roster** — Shows shifts on duty now and up next, on-duty counts, open slots, and roles still needed (available when the [Shifts workspace](../web-app/shifts.md#shifts-workspace) is enabled).
- **Weather Widget** — Local weather conditions (Imperial, Metric, or Standard) centered on your department's map coordinates or custom coordinates.
- **Notes Widget** — Station announcements and bulletins filtered by category.
- **Time Widget** — High-visibility 12-hour or 24-hour station clock with optional seconds.

### Push-to-Talk Voice & Audio Streams
Big Board also supports joining department **LiveKit WebRTC** voice channels (including BLE PTT headsets) and playing department radio/scanner **Audio Streams** directly from the station display computer.

## Settings & What Each Option Does

| Setting | Default | What It Does | How It Impacts Your Display |
|---------|---------|--------------|-----------------------------|
| **Server** | Resgrid Cloud | Selects Resgrid Cloud or a custom self-hosted API URL. | Only change for self-hosted deployments. |
| **Login Info** | Signed-in account | Account used to authenticate the wall display. | Best practice: create a dedicated read-only station account (e.g., `station1-board`) so personal password resets do not sign out the TV. |
| **Theme** | System | Switches between Light, Dark, and System appearance. | Dark mode reduces brightness in sleeping quarters and dark dispatch rooms. |
| **Language** | English | Sets the display interface language. | Translates standard UI text while honoring department terminology. |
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
