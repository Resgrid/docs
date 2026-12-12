---
sidebar_position: 2
---

# Responder

Resgrid Responder is a cross-platform application designed for **individual first responder personnel**. It enables emergency responders to manage their status, view dispatch calls, communicate with team members, track their location in real-time, use push-to-talk voice channels, and coordinate through shifts and calendars — all from a single mobile interface.

<AcademyVideo id="04-apps" />

## Ideal Use Cases

- **On-Scene First Responders** — Volunteer firefighters, EMS personnel, or search & rescue team members who need to quickly update their status (responding, available, on-scene), view dispatch call details, and navigate to incident locations.
- **Push-to-Talk Field Communication** — Teams needing walkie-talkie-style voice communication via WebRTC voice channels, with Bluetooth PTT headset support or media button toggle.
- **Real-Time Personnel Tracking** — Departments needing GPS tracking of personnel on a shared map, with background location reporting and real-time updates.
- **Dispatch & Call Management** — Field-based call creation with multi-mode location entry, photo/file attachments, call notes, and dispatch selection of specific personnel, units, groups, or roles.
- **Shift & Calendar Coordination** — Responders managing their shift sign-ups and RSVP-ing to department calendar events.
- **Offline & Low-Connectivity Environments** — The offline queue ensures status updates and critical actions are queued and automatically synced when connectivity is restored, making it suitable for rural or disaster scenarios.

## Supported Platforms

| Platform | Support Level | Details |
|----------|:------------:|---------|
| **iOS** | ✅ Full | Primary target with CallKeep VoIP for background PTT and critical alerts |
| **Android** | ✅ Full | Primary target with foreground services for background location, audio, and BLE |
| **Web** | ⚠️ Partial | Sidebar/navigation supported; background features (BLE, CallKeep) unavailable. Docker deployment available |

## Operations & Features

### Status & Staffing Management
- Set your **personnel status** from department-configured options (e.g., Available, Responding, On Scene, Not Responding) with optional destination (call or station) and notes
- Set your **personnel staffing** level (e.g., On Shift, Available, Off Duty) with notes
- GPS coordinates are automatically captured with each status change
- Your **current status** is outlined in red with a **Current** tag; when it has [next statuses](../configuration/custom-statuses#next-statuses) configured, the Home status buttons offer only those, with a **Show all statuses** link
- **Hold to set**: with the department's *Hold to Set Status* setting on, press and hold a status button for two seconds to set it (a fill and countdown show progress; letting go early cancels). Statuses that need a note or a destination open that step, and its Save button is held the same way
- **Offline queue** persists status changes when offline and automatically retries when connectivity returns

### Home Dashboard
- Current user status and staffing cards with colour-coded indicators
- Department statistics overview (active calls, available units, on-duty personnel)
- Quick-action status and staffing buttons

### Calls
- View all **active dispatch calls** with priority indicators and search. Calls a dispatcher has saved as pending (not yet dispatched) never appear; they show up once they are sent
- **Create new calls** with:
  - Name, nature/description, priority, and type
  - Contact name and information
  - **Five location input methods**: address search (Google Geocoding), GPS coordinate entry, [what3words](https://what3words.com) word search, Plus Code search, and interactive map picker
  - **Dispatch selection**: multi-select personnel, groups, roles, units, or everyone. If nobody is picked, the call is created for information only and pages nobody: choose *Everyone* to page the whole department.
- **Call detail view** with tabbed content: info, contact, protocols, dispatched resources, and timeline
- Add **notes**, **images**, and **file attachments** to calls
- **Route to call** for turn-by-turn navigation, in the app chosen under **Settings → Navigation App** (the device's default, Google Maps, Apple Maps or Waze)
- Edit and close existing calls (permission-gated) — **Notify everyone on the call** (on by default) tells the dispatched personnel, groups, roles, units and command team it closed; a call under an active incident command is refused with the reason shown

### Personnel & Units
- View all **department personnel** with status, staffing, group, and role information
- **Filter** personnel by group, role, or status
- View all **department units** with current statuses
- Filter units by type and status

### Messaging
- **Inbox and sent messages** with search
- **Compose new messages** with recipient selection (users, groups, roles)
- Reply and respond to messages

### Map
- Full **Mapbox GL** interactive map with pins for personnel, units, calls, stations, and POIs
- Pins use the department's [uploaded icons](../web-app/mapping#custom-map-icons) for unit types, call types, POI types and personnel roles (a person shows their first role, in role order, with an icon); personnel cards show that role icon beside the name
- Call pins take the color of the call's priority and unit and personnel pins the color of their status ([icons by status and priority](../web-app/mapping#icons-by-status-and-priority))
- A **legend** button (top right of the map) opens the [map icon legend](../web-app/mapping#map-icon-legend) as a sheet: every icon the map can show, by call type and priority, unit type and status, and role and status, with the status and priority colors and stations and points of interest. The names and icons are the department's own (custom call types, priorities, statuses, unit types and status sets, and uploaded icons) and load fresh each time the legend opens. Members who can't see personal information don't see personnel pins, so their legend leaves out personnel too
- **Real-time updates** via SignalR for live position tracking
- **Heading-locked navigation mode** with tilted perspective for turn-by-turn orientation
- Recenter button to snap camera to current GPS position
- Tap pins for detail modals with type-specific information

### Push-to-Talk (PTT) Voice
- **LiveKit WebRTC** voice channels for real-time communication
- Join and leave department voice rooms
- Microphone toggle (mute/unmute)
- **Audio routing**: Bluetooth, speaker, or earpiece
- **CallKeep integration** for OS-level VoIP call handling (background audio on iOS)
- **Bluetooth PTT headsets**: scan, discover, and connect supported BLE devices (AINA PTT, B01 Inrico, HYS)
- **Media button PTT**: AirPods or wired headset media button triggers push-to-talk

### Audio Streams
- Listen to **department audio streams** (scanner feeds, dispatch audio)
- Play/pause streaming audio with sidebar indicator

### Calendar & Shifts
- View **department calendar events** with daily and upcoming views
- **RSVP** to calendar events (sign up or cancel attendance)
- View **shift schedules** and today's shifts, by **Month** or, with the [Shifts workspace](../web-app/shifts.md#shifts-workspace) on, by **Week**: each date lists its shift days (with tours that continue from the day before), staffing, open needs and who is on the roster
- Dates and times follow the department's time zone, not the phone's, and weeks start on your locale's first day. Calendar marks differ by shape as well as color: a check for your days, a ring for open days, a dot for full days
- **Sign up for shift days**
- **Day board** (shift supervisors, Shifts workspace on): **Open day board** on a shift day to add, move and remove members, choosing **This day only** or **From this day on**. Labor rule findings show and a reason is asked for when a rule needs one. Read-only when the day has passed, when you cannot change it, or when you are offline. See [Board](../web-app/shifts.md#board)
- A shift push (a change to a day you work, or a reminder) opens that shift day
- Shift screens refresh by themselves when the roster changes. Offline, they show the last roster read and when it was read. On a tablet the calendar shows the month beside the chosen day

### Contacts, Notes & Protocols
- **Contact directory** with detail views and notes per contact
- **Department notes** list with detail view
- **Emergency protocols/SOPs** with detail sheets

### Notifications
- **Push notifications** via Firebase Cloud Messaging with Notifee
- Android notification channels mapped to call priorities (emergency, high, medium, low, custom)
- iOS critical alert support to bypass Do Not Disturb
- **In-app notification inbox** powered by Novu with unread badges

### Real-Time Updates
- Two persistent **SignalR WebSocket** connections:
  - **Eventing Hub**: personnel status/staffing updates, unit status updates, call added/updated/closed
  - **Geolocation Hub**: live personnel and unit location updates
- Auto-reconnect with token refresh

### Chat & Assistant

Department, station, group and incident channels, direct messages (to people or to a unit's crew), threads, reactions, urgent messages with acknowledgement, and the **Assistant** for plain-language commands. Push notifications follow the web routing matrix (mentions, DMs and urgent messages push; open channels do not). Requires the `Chat.System` feature flag. See [Chat & Assistant](../web-app/chat).

### Checklists

Personal and assigned checks (start-of-shift, personal gear, station duties) run from the app with photos, signatures, N/A reasons and offline progress; due checks appear on the home screen. See [Checklists](../web-app/checklists).

### Field Records

When `Records.Field.Responder` is enabled, members author Records in the field (run reports, training records, department definitions such as SAR clue reports or damage assessments) with offline drafts, attachments and sync; finalisation can be handed to the System. See [Records](../web-app/records/overview).

### Deployments

With `Operations.Deployments` enabled the **Deployments** entry in the sidebar lists every deployment the member is rostered on (status, finance mode, window, incident and request numbers). Per deployment the member can:

- **Time** — start the day's **daily time report** and add their own entries (*Deployment / Standby / Travel*, from–to, unpaid break, notes); the app checks for overlaps and end-before-start before **Submit report**. Approval stays on the web. Reports are listed by the number the department issues them: `#3` with the built-in numbers, or its own format such as `DTR-2026-0003` when one is set under [Document numbering](../web-app/department-settings#document-numbering).
- **Usage** — record **odometer, engine hours and fuel** readings for a unit by phase (*Mobilization, Standby, Incident, Return*); conflicting readings are marked *Needs review*.
- **F-42** (Cal OES MARS, cost-recovery deployments) — draft the F-42 from the submitted time reports and **Validate** it against the portal rules; the handoff and every observation are web-only.

Contacts attached to a call show the **pre-plan** (construction, shutoffs, water supply, access, hazards) and **site files** on the call's Site Info tab. See [Deployment Finance](../web-app/business-ops/deployment-finance), [Cal OES MARS](../web-app/business-ops/cal-oes-mars) and [Contacts](../web-app/contacts).

### Tasks, reviews and shift logs (Workforce Pro)

With the [Workforce Pro add-on](../web-app/workforce-pro/index.md) and its feature flags, the side menu has (Omni):

- **Tasks**: **My tasks** with the same four lanes as the web (assigned to me, my roles, groups and units, created by me, Record work). Claim, start, block, complete (with a photo from the camera or library), comment and create tasks work offline and are sent when the device reconnects. Task managers with a seat can create tasks for others, and see the **Board** on tablets. A task whose category asks for a signature is completed on the web. See [Tasks](../web-app/workforce-pro/tasks.md#omni).
- **My reviews**: the review lanes with their counts; checklist runs open on the run sheet with **Acknowledge**, **Approve** and **Return** (online only), and clean runs can be acknowledged together. The submitter starts a correction run from the sheet. See [Supervisor review](../web-app/workforce-pro/supervisor-review.md#omni).
- **Shift logs**: **My crew's log** with the activity counts, the open tasks carried over and the entries. **Add entry** works offline; signing, acknowledging the handover and finalizing need a connection. See [Shift logs](../web-app/workforce-pro/shift-logs.md#omni).
- **Bids**: **My bid rounds** with your place and whether it is your turn. On your turn, pick vacation days (the calendar shows places left and full days) or one of the offered shifts, relief groups or positions, or **Finish my turn**. A push tells you when your turn starts and opens the round. Picking needs a connection; a pick retried after a dropped connection is recorded once. Running rounds and the seniority list are on the web. See [Bids and seniority](../web-app/workforce-pro/shift-bids.md#bidding).

Everything stays readable after the add-on lapses; nothing can be changed.

### Department terminology

Names a department sets under [Terminology](../web-app/department-settings#terminology) replace the app's own labels for every member, in every language: the side menu (Contacts, Map, Notes, Calendar, Shifts, Checklists, Records, Work orders), the **People**, **Units** and **Calls** tabs on the home screen, those modules' screen titles, and record types in Field Records (the list, the new-record chooser and record headings). Anything not renamed keeps the app's own, translated label. The app loads the names when it starts or a member signs in and keeps the last ones it received while offline.

![Responder with Contacts renamed Pre-Plans and Units renamed Apparatus](/img/apps/responder/terminology.png)

## Settings & Configuration

| Setting | Description |
|---------|-------------|
| **Server URL** | Custom API endpoint for self-hosted deployments |
| **Login Info** | Update username and password |
| **Theme** | Light, Dark, or System |
| **Language** | English, Spanish, Swedish, German, Greek, French, Italian, Polish, Ukrainian or Arabic |
| **Keep Alive** | Prevent screen from sleeping |
| **Navigation App** | App this device opens for directions to a call, destination or map pin: *Device default* (Android: the default maps app or the system chooser; iOS: Apple Maps), *Google Maps*, *Apple Maps* (iOS only) or *Waze*. If the chosen app isn't installed the next option is tried; Waze then opens its web link. A call without usable coordinates is navigated to by its address. Kept when someone signs out. |
| **Realtime Geolocation** | Send GPS position to API in real-time |
| **Background Geolocation** | Track location when app is backgrounded |
| **Bluetooth Device** | Scan and pair BLE PTT headsets |

## Hardware & Permission Requirements

### Required Hardware
| Hardware | Required | Purpose |
|----------|:--------:|---------|
| GPS | **Yes** | Personnel tracking and map positioning |
| Internet | **Yes** | API, SignalR, LiveKit, push notifications |
| Speaker | Recommended | Audio streams and voice playback |
| Microphone | Recommended | PTT voice communication |
| Camera | Optional | Taking photos for call documentation |
| Bluetooth LE | Optional | External PTT headset devices |

### iOS Permissions
| Permission | Reason |
|------------|--------|
| Location When In Use | Show current position on map |
| Location Always | Background GPS tracking for personnel positioning |
| Microphone | Voice PTT communication via LiveKit channels |
| Camera | Take photos for call documentation |
| Photos Library | Attach images to calls |
| Bluetooth | BLE PTT headset connectivity |

**Background Modes**: remote-notification, audio, bluetooth-central, voip

**Entitlements** (production): Critical alerts and time-sensitive notifications

### Android Permissions
| Permission | Reason |
|------------|--------|
| Fine/Coarse Location | GPS tracking for map and personnel positioning |
| Background Location | Background GPS tracking |
| Record Audio | Microphone input for PTT voice |
| Capture Audio Output | Audio routing for PTT/voice |
| Post Notifications | Push notifications (Android 13+) |
| Wake Lock | Keep device awake for active calls/PTT |
| Foreground Service | Background location tracking |
| Foreground Service (Microphone) | Background PTT voice |
| Foreground Service (Connected Device) | Background BLE headset |
| Foreground Service (Media Playback) | Background audio stream playback |
| Phone / CallKeep | System call integration for background audio |