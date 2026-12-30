---
sidebar_position: 2
title: Responder
---

# Responder

**Resgrid Responder** is the mobile and web application built for **individual personnel** — firefighters, EMTs, paramedics, search & rescue members, security officers, field technicians, and volunteers. Every member uses their own account to update status and staffing, receive dispatch alerts, view calls and pre-plans, navigate to scenes, coordinate shifts and calendar events, run checklists and field records, and talk on push-to-talk (PTT) voice channels.

<AcademyVideo id="04-apps" />

## Ideal Use Cases

- **On-Call & Volunteer First Responders** — Receive instant dispatch pages that bypass Do Not Disturb, tap **Responding to Station** or **Responding to Scene**, and let officers see who is coming in real time.
- **Career & Shift Personnel** — View upcoming platoon schedules, sign up for open shift days, bid on shifts, complete assigned start-of-shift checklists, and file field records.
- **Mobile Patrol, Field Service & SAR Teams** — Report live GPS position on the department map, queue status updates offline in dead zones, and download offline map packs before entering remote terrain.
- **Push-to-Talk Voice** — Join department voice channels with built-in audio, wired headsets, or paired Bluetooth PTT microphones.

## Supported Platforms

| Platform | Support Level | Details |
|----------|:------------:|---------|
| **iOS** | Full | iPhone and iPad, with Critical Alerts (bypass Do Not Disturb) and CallKeep VoIP background PTT |
| **Android** | Full | Phones and tablets, with priority notification channels and foreground services for background GPS, audio, and Bluetooth PTT |
| **Web (Browser)** | Full (core ops) | Runs in modern desktop and mobile browsers; native background Bluetooth PTT and CallKeep VoIP require the mobile app |

## Step-by-Step: Getting Started

### 1. Sign In

1. Open **Resgrid Responder** on your phone, tablet, or browser.
2. Enter your **Username** and **Password** (or tap **Sign in with SSO** if your organization uses Single Sign-On).
3. Only tap **Change Server URL** if your organization runs a self-hosted Resgrid server — hosted Resgrid Cloud users leave the default server unchanged.
4. Accept the **Notifications** and **Location** permission prompts so dispatch pages and map positioning work immediately.

![Resgrid Responder sign-in screen showing Username, Password, Login, Change Server URL, and Sign in with SSO](/img/apps/responder/sign-in.png)

:::tip Check Notifications Right Away
After signing in, open **Settings → Push Notifications** to verify your device shows registered. If alerts do not arrive, see [Troubleshooting: Notifications & Alerts](../troubleshooting/notifications-and-alerts).
:::

### 2. Update Your Status and Staffing (Home Screen)

The **Home** screen is designed for one-handed use when tones drop:

- **Top summary cards** show your current **My Status** (short-term response state, like *Available*, *Responding to Scene*, or *On Scene*) and **My Staffing** (longer-term availability, like *On Shift*, *On Call*, or *Off Duty*), plus live counters for **Active Calls**, **Calls I'm On**, **Weather Alerts**, and **Check-Ins**.
- **Due checks banner** at the top alerts you whenever personal or station checklists are due.
- Switch between **Status** and **Staffing** using the segmented control, then tap a button to update your state.

![Responder Home screen showing Status buttons, My Status, My Staffing, and active call counters](/img/apps/responder/home.png)

![Responder Home screen switched to the Staffing tab showing On Shift, Available, On Call, Delayed, Committed, and Off Duty](/img/apps/responder/staffing.png)

- Your **current status** is outlined with a border and tagged **Current**. When your administrator configures [next statuses](../web-app/custom-statuses#next-statuses), only the valid next steps appear first (with a **Show all statuses** link if you need an exception).
- **Hold to Set Status**: When enabled by your department, press and hold any status button for two seconds (a fill bar counts down; releasing early cancels) to prevent accidental pocket taps.
- **Destination & Notes**: Statuses that require a call, station, or note automatically prompt you before saving. GPS coordinates are attached automatically when location is permitted.
- **Offline Queue**: If you lose cell service, status updates save locally and sync automatically once signal returns.

### 3. View, Navigate To, and Create Calls

Tap the **Calls** tab in the bottom bar to see all active calls (color-coded by priority with filter pills and search). Pending calls that a dispatcher has not sent yet never appear here.

![Responder Calls screen showing color-coded active calls with priority filters and dispatched tags](/img/apps/responder/calls.png)

Tap any call to open **Call Details**:

![Responder Call Details screen showing emergency badge, embedded street map, action buttons, and Info/Protocols/Dispatched tabs](/img/apps/responder/call-detail.png)

- **Map preview & Route button** — Tap **Route** to open turn-by-turn directions in your chosen navigation app (**Settings → Navigation App**).
- **Notes, Images, Files, and Audio** — Review dispatcher updates, attached scene photos, pre-plan files, and audio clips, or add your own notes and photos from the field.
- **Tabs** — Switch across **Info**, **Protocols**, **Steps**, **Dispatched**, **Contact / Site Info** (including pre-plan shutoffs, water supply, and hazards), and **Activity** timeline.
- **Create or Close Calls** (permission-gated) — Tap the **`+`** button to open **New Call** with five location entry methods (address search, GPS coordinates, [what3words](https://what3words.com), Plus Code, or interactive map picker) and multi-select dispatch recipients (personnel, groups, roles, units, or *Everyone*). Leaving recipients blank saves an informational call without paging anyone. When closing a call, **Notify everyone on the call** is on by default; calls under an active Incident Command session cannot be closed until command ends.

### 4. View the Live Department Map

Open **Map** from the side menu to see your live blue GPS dot alongside active calls, units, personnel, stations, hydrants, and points of interest.

![Responder Map showing street tiles, live user position, Ladder 1 apparatus marker, hydrants, and active incident pins](/img/apps/responder/map.png)

- Pins use your department's [uploaded map icons](../web-app/mapping#custom-map-icons) and automatically take the color of each call's priority or each unit/person's current status ([icons by status and priority](../web-app/mapping#icons-by-status-and-priority)).
- Tap the **layer button** (bottom left) to [choose what the map shows](../how-tos/map-layer-visibility); your choices are remembered on the phone. Tap the **info (`i`) button** (bottom right) to open the live [map icon legend](../web-app/mapping#map-icon-legend) tailored to your department's own statuses, roles, and icons.
- Tap any pin for details, crew rosters, or one-tap directions.
- Members restricted from viewing personal information do not see personnel pins on the map or in the legend.

### 5. Monitor Department Personnel and Units

- **Personnel tab** — Lists every member's current status, staffing, station/group, and role icons, with instant filters by group, role, or status.
- **Units tab** — Lists every apparatus/vehicle with its current status and station, filterable by unit type and status.

### 6. Manage Shifts, Calendar, and Messages

Open **Shifts**, **Calendar**, or **Messages** from the side menu:

![Responder Shifts screen showing A Platoon, B Platoon, and Event Standby Crew with Today, My Shifts, Sign Up, and Calendar tabs](/img/apps/responder/shifts.png)

- **Shifts** — View today's active shifts, your assigned shifts, open sign-ups, and a **Month** or **Week** calendar (in your department's time zone). Calendar marks use both shape and color (check = your days, ring = open days, dot = full days). Shift supervisors with the [Shifts workspace](../web-app/shifts.md#shifts-workspace) enabled can open the **Day board** to add, move, or remove members for *This day only* or *From this day on* with live labor-rule checks.
- **Calendar** — Browse upcoming department trainings, meetings, and events and RSVP directly.
- **Messages** — Read inbox and sent messages, reply, or compose new messages to individuals, groups, or roles.

### 7. Additional Field Modules in the Side Menu

Depending on your department's enabled modules and permissions, the side menu also gives you access to:

- **Chat & Assistant** — Department, station, group, and incident channels, direct messages (to individuals or a unit's crew), threads, reactions, urgent messages with acknowledgement, and the plain-language **Assistant**. See [Chat & Assistant](../web-app/chat).
- **Checklists** — Complete personal gear, station duty, or assigned checklists with photos, signatures, N/A reasons, and offline draft support. See [Checklists](../web-app/checklists).
- **Protocols & Training** — Read department SOPs, medical protocols, and assigned training courses (available offline after sync). See [Protocols](../web-app/protocols/) and [Trainings](../web-app/trainings/).
- **Field Records** — Author run reports, training logs, or custom department records (such as SAR clue logs or damage assessments) offline and sync when connected. See [Records](../web-app/records/overview).
- **Contacts & Notes** — Search the department contact directory and station/policy notes.
- **Push-to-Talk (PTT) Voice & Audio Streams** — Join LiveKit WebRTC voice channels (with Bluetooth PTT headset support for AINA PTT, B01 Inrico, and HYS devices, plus AirPods/wired headset media-button PTT) or listen to live department radio/scanner audio streams.
- **Workforce Pro (Tasks, Reviews, Shift Logs, Bids)** — Manage **My tasks** offline (claim, start, block, complete with photos), review checklist runs under **My reviews**, contribute to **My crew's shift log**, and submit **Shift & Vacation Bids** when your turn opens. See [Workforce Pro](../web-app/workforce-pro/index.md).

### Deployments {#deployments}

When [Deployment Finance](../web-app/business-ops/deployment-finance) is enabled, rostered members can open **Deployments** in the side menu to submit personal **daily time reports** (*Deployment / Standby / Travel*), log **unit usage** (odometer, engine hours, fuel), and draft/validate Cal OES MARS **F-42** forms directly from the field.

### Department Terminology

When your administrator renames modules under [Terminology](../web-app/department-settings#terminology) (for example, renaming *Contacts* to *Pre-Plans* and *Units* to *Apparatus*), Responder automatically updates the side menu, Home tabs, screen titles, and Field Records labels across every language.

![Responder displaying customized department terminology with Contacts renamed Pre-Plans and Units renamed Apparatus](/img/apps/responder/terminology.png)

## Settings, Offline Maps & Sync

Open **Settings** from the side menu to customize Responder and verify your connection and offline storage.

![Responder Settings screen showing Account, Preferences, Navigation App, and Push Notifications](/img/apps/responder/settings.png)

![Responder Storage and Sync screen displaying local database usage, pending offline changes, and sync status](/img/apps/responder/storage-sync.png)

| Setting | Default | What It Does | How It Impacts Your Experience |
|---------|---------|--------------|-------------------------------|
| **Server** | Resgrid Cloud | Sets the API server URL. | Hosted users keep the default; self-hosted agencies enter their own server URL. |
| **Login Info** | Signed-in account | Displays your username and lets you re-enter credentials. | Keeps your session authenticated for push notifications and real-time updates. |
| **Sign-in and security** | Password | Configures passkeys, biometric unlock, and active sessions. | Speeds up daily sign-in without typing long passwords. |
| **Approve sign-in?** | On demand | Approves quick sign-in requests on shared apparatus tablets or wall displays. | Lets you sign in a station computer without typing your password on a shared keyboard. |
| **Theme** | System | Chooses Light, Dark, or System appearance. | Dark mode reduces screen glare during night responses. |
| **Language** | English | Selects app interface language (English, Spanish, Swedish, German, Greek, French, Italian, Polish, Ukrainian, or Arabic). | Translates built-in menus while preserving department custom terminology. |
| **Navigation App** | Device default | Picks the navigation app launched by **Route** (*Device default*, *Google Maps*, *Apple Maps* on iOS, or *Waze*). | Persists across sign-outs; falls back automatically if the selected app is not installed. |
| **Push Notifications** | Registered on login | Shows whether push alerts are registered and lets you re-register or test alerts. | First place to check if a member is missing dispatch pages. |
| **Realtime & Background Geolocation** | Off until opted in | Sends live GPS position to the department map while open or in the background. | Enables officers and dispatchers to see responder locations; uses additional battery when background tracking is on. |
| **Keep Alive** | Off | Prevents the screen from sleeping while Responder is open. | Helpful when plugged into a vehicle charger on long incidents. |
| **Bluetooth Device** | None | Scans and pairs supported BLE PTT microphones (AINA PTT, B01 Inrico, HYS). | Maps physical headset PTT button presses directly to your active LiveKit voice channel. |
| **Offline Maps** | None downloaded | Downloads map tile packs for your response district. | Ensures street maps still load when responding in rural or disaster dead zones. |
| **Storage & Sync** | Auto-sync | Displays local cache size, **Pending changes** (waiting/failed/stuck), and manual sync/cleanup controls. | Shows immediately if offline edits are waiting to upload after a connectivity drop. |

## Hardware & Permission Requirements

| Permission / Hardware | Required? | Why Responder Uses It |
|-----------------------|:---------:|----------------------|
| **Internet (Cellular / Wi-Fi)** | Required | Live calls, real-time SignalR status sync, PTT voice, and push notifications |
| **Notifications (incl. iOS Critical Alerts / Android Priority Channels)** | Strongly recommended | Ensures emergency dispatches sound even when the phone is locked or on Do Not Disturb |
| **Location (When In Use / Always)** | Recommended | Centers the map, stamps GPS on status updates, and powers optional live personnel tracking |
| **Microphone & Audio / CallKeep** | Optional (required for PTT) | Enables two-way push-to-talk voice channels and background audio |
| **Camera & Photos** | Optional | Attaches scene photos to calls, checklists, tasks, and field records |
| **Bluetooth** | Optional | Connects external BLE push-to-talk headsets |

## Related Documentation

- [Apps Overview](overview) — Compare all five Resgrid apps to see which app fits each role.
- [Troubleshooting: Notifications & Alerts](../troubleshooting/notifications-and-alerts) — Fix missing push alerts or quiet call sounds.
- [Troubleshooting: Apps, Offline & Voice](../troubleshooting/apps-offline-and-voice) — Fix stuck offline queues, sync errors, or PTT audio issues.
