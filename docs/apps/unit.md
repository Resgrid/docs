---
sidebar_position: 3
---

# Unit

Resgrid Unit is a cross-platform application designed for **vehicle and apparatus-level operations**. Where the Responder app is designed for individual personnel, the Unit app is designed to represent a **shared device mounted in or associated with a unit** (engine, ambulance, patrol car, etc.), providing crews with live dispatch data, voice channels, GPS tracking, and status reporting with minimal interaction required.

<AcademyVideo id="04-apps" />

## Ideal Use Cases

- **Apparatus-Mounted Tablets** — Mount a tablet in the cab of an engine, ambulance, or command vehicle as a dedicated dispatch terminal with live map, call details, and status controls.
- **Shared Crew Devices** — A single device shared among the crew of a unit, where role assignments track who is filling which position (Driver, Officer, Firefighter, etc.).
- **Vehicle GPS Tracking** — Continuous foreground and background GPS reporting to show unit positions on department maps in real-time.
- **Field Push-to-Talk** — Walkie-talkie-style voice communication from the apparatus, with support for vehicle-mounted Bluetooth PTT buttons.
- **Dispatch Monitoring** — View active calls, set the unit's active call, get turn-by-turn navigation to incident locations, and add call notes from the field.
- **Offline / Low-Connectivity Environments** — Status changes and other actions are queued when offline and automatically retried when connectivity returns.

## Supported Platforms

| Platform | Support Level | Details |
|----------|:------------:|---------|
| **iOS** | ✅ Full | iPhone and iPad, with CallKeep VoIP and critical alerts |
| **Android** | ✅ Full | Phones and tablets, with foreground services for background operations |
| **Web** | ✅ Full | Expo web export served via nginx/Docker |
| **macOS** | ✅ Full | Electron — DMG and ZIP targets for Intel (x64) and Apple Silicon (arm64) |
| **Windows** | ✅ Full | Electron — NSIS installer and portable executable (x64) |
| **Linux** | ✅ Full | Electron — AppImage, DEB, and RPM packages (x64) |

## Operations & Features

### Real-Time Map (Home Tab)
- Full **Mapbox GL** interactive map as the primary home screen
- Renders map pins for personnel, units, stations, and calls with custom icons: the department's [uploaded icons](../web-app/mapping#custom-map-icons) for unit types, call types, POI types and personnel roles, on phones, tablets, the browser and the desktop app; the built-in pin when there is none or it cannot load
- Call pins take the color of the call's priority and unit and personnel pins the color of their status ([icons by status and priority](../web-app/mapping#icons-by-status-and-priority))
- A **legend** button (bottom right of the map, above the recenter button) opens the [map icon legend](../web-app/mapping#map-icon-legend) as a sheet: every icon the map can show, by call type and priority, unit type and status, and role and status, with the status and priority colors and stations and points of interest. The names and icons are the department's own (custom call types, priorities, statuses, unit types and status sets, and uploaded icons) and load fresh each time the legend opens
- **Dark/light theme** toggle for map style
- **Camera follow modes**: normal tracking vs. locked navigation mode (heading-oriented, tilted perspective for turn-by-turn navigation)
- **Recenter button** snaps camera back to current GPS position
- Tap pins for type-specific detail modals (call, personnel, unit, station)
- Map lock toggle in the sidebar unit card

### Unit Status Management
- Multi-step status flow via bottom sheet:
  1. **Select Status** — Choose from department-configured custom unit statuses with colour-coded buttons (Available, Responding, On Scene, Returning, Out of Service, etc.)
  2. **Select Destination** — Optional step depending on status type: None, select a Call, select a Station/Group, or select a point of interest (a destination)
  3. **Add Note** — Optional free-text note attached to the status change
- Status changes are sent to the API and propagated in real-time via SignalR
- **Offline queue**: status changes made while offline are persisted and retried when connectivity returns
- Colour-coded status card in the sidebar reflects the current state
- The unit's **current status** is outlined in red with a **Current** tag, in the sidebar buttons and in the status sheet
- **Next statuses**: when the current status has [next statuses](../configuration/custom-statuses#next-statuses) configured, only those are offered, with a **Show all statuses** link for anything out of sequence
- **Hold to set**: with the department's *Hold to Set Status* setting on, a status is set by pressing and holding its button for two seconds. A fill sweeps across the button with a countdown, and letting go early cancels. A status that needs nothing more saves straight away (a call destination is taken from the active or dispatched call); one that needs a note or a destination opens that step, whose submit button is held the same way
- **Transport statuses** (Transporting, At Hospital) that offer points of interest pre-select the active call's **destination point of interest**, marked *Assigned to call*. A call whose destination is an address or point rather than a point of interest keeps the call as the destination. A unit that is already transporting (its current status is Transporting or At Hospital with a hospital of its own) starts on that hospital instead of the call's, so a crew that changed hospital on the way keeps it for the next status. See [Transport destinations](../web-app/dispatch-calls#transport-destinations)
- **Destination lists** rank points of interest from the unit's position: those that can take the patient first, with *Limited*, *Diversion* and *Closed* badges, and a capability chip (*Cath Lab*, *Helipad*) narrows the list to the nearest offering it. With the department's [destination suggestions](../web-app/destinations#destination-suggestions) on, the list follows its [destination rules](../web-app/destinations#destination-rules) for the call and the unit's type, with *Suggested*, *Missing: …* and *Unavailable now: …* tags. With *Suggest and fill in*, a Transporting or At Hospital status with no reported or assigned hospital starts on the suggestion; *Finding the suggested destination...* holds the save button for up to 8 seconds while it arrives. See [In the apps](../web-app/destinations#in-the-apps)

### Unit Role Assignments
- Role management bottom sheet from the sidebar roles card
- View all roles defined for the active unit with currently assigned personnel
- **Assign/unassign** department personnel to each role (e.g., Driver, Officer, Firefighter)
- Displays fill count (e.g., "2/4 Roles Filled")

### Crew
With the [Shifts workspace](../web-app/shifts.md#shifts-workspace) on, the **Crew** screen lists who is rostered on the active unit today, **On now** and **Later today**, and how each is on (standing roster, signed up, trade, unit crew and so on). When the department does not count unit crews as on duty, the screen says so. It refreshes when the roster changes and shows the last roster read when offline.

### Active Call Management
- **Active Call sidebar card** shows the currently selected call with View, Directions, and Deselect actions
- Tap to open a bottom sheet to switch the active call
- Quick access to turn-by-turn navigation to the call location
- **Release from call** (Omni): when the crew is stood down, the active call card releases the unit from the call while the call stays open. The unit gets the department's release status (unless it is already back in service, out of service or on another call), leaves the call's lists, and the active call is cleared, ready for the next one. Allowed for anyone who may set the unit's status; see [Releasing a unit or person from a call](../web-app/dispatch-calls#releasing-a-unit-or-person-from-a-call)
- **Route** (Omni): on a call with a pre-defined route, the card shows the route's name, the unit's progress (*2 of 5 stops*) and a link to the route preview, and its **Route** action starts or continues the route (below)

### Call routes
A dispatcher can put a pre-defined [route](../web-app/routes#routes-on-calls) on a call (Omni Unit app):

- **Setting the call as the active call starts its route.** However the call becomes active (the call picker, the status sheet's destination step, **Set Active** on the call or the map), the unit's run of the route starts and in-app navigation opens. Where the device cannot navigate in the app, the running route screen opens instead. The call's page also has **Start route**, or **Continue route** with the progress once it runs, beside its title.
- **First to the route start.** When the route starts at a station or a point, navigation leads there first (*Drive to the route start first*). On arrival, *You have reached the route start* goes on to the first stop by itself after a few seconds, or at once with **Go to the first stop**; **Not there yet** returns to guidance.
- **Then each stop.** Each stop is checked in and out as on any route (by hand or by its geofence), and guidance goes on to the next one.
- **The end leg ends the route.** When the route ends at a station or a point, the last leg runs there and arriving shows **End route**, which ends the run and the guidance. A route that ends at its last stop is over after that stop.
- **Another route running.** If the unit already runs (or has paused) another route, *Another route is running* asks to **End it and start this route**, **Cancel it and start this route**, or **Keep the current route**.
- Starting the same call's route again continues the run already going (a paused run is resumed). A run that outlived the app is picked up again when it starts. Offline, a run of the call the device already knows still opens, and reaching the start is queued like a check-in.

The crew needs no route permissions for this: being able to see the call and the unit is enough. The running route screen names the call a run was started for.

<!-- Screenshots to take: Unit app active call card with the route line and Route action; navigation "You have reached the route start" panel; "Another route is running" dialog; "End route" arrival panel. -->

### Calls
- **Call list** with search and pull-to-refresh. Pending calls (saved but not yet dispatched) never appear; they show up once a dispatcher sends them
- **Create new calls** with:
  - Name, nature/description, priority, and type
  - Contact name and information
  - **Five location input methods**: address search (Google Geocoding), GPS coordinate entry, [what3words](https://what3words.com) word search, Plus Code search, and interactive map picker
  - **Location from POI**, a **Destination** (a point of interest, or an address or point) and a pre-defined **Route** (Omni), as in the [Dispatch app](dispatch#call-locations-destinations-and-routes), with the **Suggested destinations** panel when the department's [destination suggestions](../web-app/destinations#destination-suggestions) are on
  - **Dispatch selection**: multi-select users, groups, roles, units, or everyone. If nobody is picked, the call is created for information only and pages nobody: choose *Everyone* to page the whole department.
- **Call detail view** with tabs: Info, Contact, Protocols, Dispatched resources, and Timeline, plus **Route** (Omni) on a call with a route: the route and the runs units started for it
- Add **notes**, **images**, and **file attachments** to calls
- **Route to call** for turn-by-turn navigation, in the app chosen under **Settings → Navigation App** (the device's default, Google Maps, Apple Maps or Waze)
- Set as active call, edit, and close calls (permission-gated) — **Notify everyone on the call** (on by default) tells the dispatched personnel, groups, roles, units and command team it closed; a call under an active incident command is refused with the reason shown

### Push-to-Talk (PTT) Voice
- **LiveKit WebRTC** integration for real-time voice channels
- Join and leave department voice rooms
- Microphone toggle (mute/unmute) with "Talking" indicator in the sidebar
- **Audio routing**: Bluetooth, speaker, or earpiece
- **CallKeep integration** for OS-level VoIP call handling (iOS CallKit, Android ConnectionService)

### Bluetooth PTT Devices
- BLE device management for external push-to-talk buttons
- **Scan, discover, and connect** to supported BLE audio devices
- **Supported devices**: AINA PTT, B01 Inrico, HYS headsets
- Per-device protocol parsing for PTT button press/release events
- PTT button press toggles LiveKit microphone (push-to-talk behaviour)
- Volume control and audio routing forwarded to LiveKit
- Preferred device persistence across sessions

### Audio Streams
- Listen to **department audio streams** (scanner feeds, dispatch audio)
- Play/pause streaming audio with sidebar radio icon indicator

### Contacts, Notes & Protocols
- **Contact directory** with search, pull-to-refresh, and detail bottom sheet
- **Department notes** list with detail view
- **Emergency protocols/SOPs** with detail sheets

### Notifications
- **Push notifications** via Firebase Cloud Messaging with Notifee
- **Android notification channels** mapped to call priorities: emergency (P0), high (P1), medium (P2), low (P3), plus 25 custom priority channels
- iOS critical alert support to bypass Do Not Disturb
- Custom notification sounds per channel
- Handles foreground, background, and killed-state notification delivery
- Notification tap navigates to the relevant call
- **In-app notification inbox** powered by Novu with unread badges

### Real-Time Updates (SignalR)
- Two persistent WebSocket connections:
  - **Eventing Hub**: personnel status/staffing updated, unit status updated, calls updated/added/closed
  - **Geolocation Hub**: live personnel and unit location updates
- Auto-reconnect with 5 retries and token refresh
- Events trigger automatic store refreshes

### Background Location Tracking
- Foreground and background GPS tracking via Expo Location and Task Manager
- Sends unit position updates to the Resgrid API at regular intervals
- Configurable on/off in settings; opt-in during onboarding
- Web fallback via browser Geolocation API

### Offline Resilience
- **Offline event queue** persists pending API operations when offline
- Automatically retries queued events when connectivity is restored
- Stored via MMKV for fast, synchronous persistence

## Navigation Structure

The app uses a sidebar/drawer layout that adapts to orientation:

- **Portrait**: Left drawer (swipe or hamburger button)
- **Landscape/Tablet**: Fixed side panel always visible

**Sidebar contains**:
- Unit card (name, type, group, voice/map-lock/audio buttons)
- Status card (colour-coded current status)
- Roles card (role fill count, tap to manage)
- Active Call card (or "select call" prompt)
- Quick-action status change buttons

**Main tabs**: Map (Home), Calls, Contacts, Notes, Protocols, Settings

**Modal screens**: Create New Call, Call Detail, Edit Call

### Chat

Unit identity chat: messages sent from the app are attributed to the unit (with the human sender recorded), incident channels open automatically for dispatched calls, and DMs addressed to the unit reach the whole crew. See [Chat & Assistant](../web-app/chat).

### Checklists and equipment

Unit-targeted checklists (apparatus daily / weekly, SCBA, equipment checks) run from the tablet with witness hand-off, photos and evidence; failed critical items can place the unit out of service and raise a work order (Readiness Pro). The equipment issued to the unit from [Inventory](../web-app/inventory) is listed for reference and consumption. See [Checklists](../web-app/checklists).

### Field Records

With `Records.Field.Unit` enabled the crew authors **Unit activity** and run records from the app, with the unit's times prefilled from status changes. See [Records](../web-app/records/overview).

### Deployments

With `Operations.Deployments` enabled the hidden **Deployments** tab lists the deployments the active unit is rostered on. The crew files the **daily time report** for the whole crew (every seat plus the unit itself: *Deployment / Standby / Travel*, from–to, unpaid break), records **usage readings** (odometer, engine hours, fuel) per phase, and — on Cal OES cost-recovery deployments — drafts and validates the **F-42**. Submitted reports are approved on the web and feed [Contractor Billing](../web-app/business-ops/contractor-billing) or [Cal OES MARS](../web-app/business-ops/cal-oes-mars). Reports are listed by the number the department issues them: `#3` with the built-in numbers, or its own format such as `DTR-2026-0003` when one is set under [Document numbering](../web-app/department-settings#document-numbering). See [Deployment Finance](../web-app/business-ops/deployment-finance).

### Hardware GPS trackers

Vehicles with a hardware tracker report position alongside (or instead of) the app; the web administrator sets the source priority. See [Hardware GPS Tracking](../web-app/unit-tracking).

### Department terminology

Names a department sets under [Terminology](../web-app/department-settings#terminology) replace the app's own labels: the Map, Calls, Contacts and Notes tabs, the Checklists, Inventory and Records entries and their screen titles, and record types in Field Records (the list, the new-record chooser and record headings). The names load when the app starts or the crew signs in, and are cleared when someone signs out.

## Settings & Configuration

| Setting | Description |
|---------|-------------|
| **Server URL** | Custom API endpoint for self-hosted deployments |
| **Active Unit** | Select which unit this device represents (dropdown of assigned units) |
| **Login Info** | Update username and password |
| **Theme** | Light, Dark, or System |
| **Language** | English, Spanish, Swedish, German, Greek, French, Italian, Polish, Ukrainian or Arabic |
| **Keep Alive** | Prevent screen from sleeping (useful for apparatus-mounted tablets) |
| **Navigation App** | App this device opens for directions to a call, destination or map pin: *Device default* (Android: the default maps app or the system chooser; iOS: Apple Maps), *Google Maps*, *Apple Maps* (iOS only) or *Waze*. If the chosen app isn't installed the next option is tried; Waze then opens its web link. A call without usable coordinates is navigated to by its address. Kept when someone signs out. |
| **Background Geolocation** | Enable/disable background GPS tracking |
| **Bluetooth Device** | Scan and pair BLE PTT headsets |

### Onboarding
First-time setup includes a 3-page walkthrough:
1. **Location tracking** permission request
2. **Notification** permission request
3. **Call interaction** (CallKeep) setup

## Hardware & Permission Requirements

### Required Hardware
| Hardware | Required | Purpose |
|----------|:--------:|---------|
| GPS | **Yes** | Core unit tracking and map positioning |
| Internet | **Yes** | API, SignalR, LiveKit, push notifications |
| Speaker | Recommended | Audio streams and voice playback |
| Microphone | Recommended | PTT voice communication |
| Camera | Optional | Attaching images to calls |
| Bluetooth LE | Optional | External PTT button devices (AINA, B01 Inrico, HYS) |

### iOS Permissions
| Permission | Reason |
|------------|--------|
| Location When In Use | Map and unit tracking |
| Location Always | Background unit location reporting |
| Microphone | PTT voice communication |
| Camera | Attaching images to calls |
| Bluetooth Always | BLE PTT device connectivity |

**Background Modes**: remote-notification, audio, bluetooth-central, voip

**Entitlements** (production): Critical alerts and time-sensitive notifications

### Android Permissions
| Permission | Reason |
|------------|--------|
| Fine Location | GPS tracking |
| Background Location | Background unit position reporting |
| Record Audio | PTT voice |
| Capture Audio Output | Audio stream capture |
| Camera | Image attachments |
| Post Notifications | Push notifications (Android 13+) |
| Wake Lock | Keep device awake for tracking |
| Read Phone State / Manage Own Calls | CallKeep VoIP integration |
| Foreground Service | Persistent background services |
| Foreground Service (Microphone) | Voice in foreground service |
| Foreground Service (Phone Call) | VoIP in foreground service |
| Foreground Service (Connected Device) | BLE in foreground service |
| Foreground Service (Media Playback) | Audio stream in foreground service |

### Desktop (Electron)
- macOS: hidden title bar with traffic light inset
- Notification IPC bridge for web-to-native notifications
- Deep link handling support
- Custom `app://` protocol for serving the Expo web export
