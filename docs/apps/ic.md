---
sidebar_position: 6
title: Incident Command (IC)
---

# Incident Command (IC)

**Resgrid Incident Command (IC)** is a tablet- and desktop-first command board application designed for **incident commanders, battalion chiefs, safety officers, division supervisors, and EOC section chiefs**. It turns an active dispatch call into a structured ICS command workspace with drag-and-drop tactical lanes, live Personnel Accountability Reports (PAR) and check-in timers, incident objectives, a tactical command map, an immutable incident log, command transfer, and hospital/destination availability updates.

## Ideal Use Cases

- **Fireground Command** — A battalion chief running a working structure fire from a command vehicle tablet: organizing units and crews into *Division Alpha*, *Ventilation Group*, *Medical Group*, and *RIT*, tracking PAR timers, and watching apparatus positions on the command map.
- **Multi-Casualty & Major EMS Incidents** — Tracking triage, treatment, and transport groups while updating receiving hospital diversion and capability status directly from destination details.
- **Search & Rescue (SAR) and Wildland Deployments** — Managing field teams, outside/mutual-aid resources, incident objectives, and timed safety check-ins from a mobile command post.
- **Emergency Operations Centers (EOC) & Planned Events** — Running formal ICS sections, documenting decisions in the chronological incident log, and cleanly transferring command at shift change.

## Supported Platforms

| Platform | Support Level | Best Fit |
|----------|:------------:|----------|
| **iPadOS (iPad)** | Full | Mobile command vehicles and fireground buggies |
| **Android Tablets** | Full | Ruggedized field command tablets |
| **Web (Browser)** | Full | Command post laptops and EOC workstations |
| **macOS / Windows / Linux** | Full | Desktop command stations |

## Step-by-Step: Starting and Running Command

### 1. Sign In and Open Active Calls or Incidents

Sign in with your Resgrid username and password (the same account you use in the Web App and Responder). If your department requires a **Shared Device** PIN on command tablets, open **Settings → Shared device** to configure quick officer handoff.

- Tap **Calls** in the bottom bar to browse active incidents and establish command on any call that does not yet have an active commander.
- Tap **Command** (or open **Incidents** from the side menu) to view incidents where command is already established. Active incidents managed on your current device are tagged **ON THIS DEVICE** and **ACTIVE**.

![Incident Command active incidents list showing Oakridge Command on Call #26-0412](/img/apps/ic/incidents.png)

![Incident Command active calls list with priority color coding and dispatched resources](/img/apps/ic/calls.png)

### 2. Establish Command and Build Your Command Structure

When you open an active incident on the **Command** board, the top banner displays the **Call Number**, **Command Name** (for example, *Oakridge Command*), live **Scene time** elapsed counter, and the current **Commander**.

![Incident Command board showing tactical lanes, Accountability (PAR) status, and Incident Objectives](/img/apps/ic/command-board.png)

From the command board you can organize resources in seconds:

1. **Add Lanes (`+ Add lane`)** — Create ICS divisions, groups, branches, staging areas, or functional assignments (such as *Division Alpha*, *Ventilation Group*, *Medical Group*, *Safety*, or *Rehab*), each with a color border and ICS category.
2. **Assign Resources to Lanes** — Tap the person-plus icon on any lane to move unassigned units and personnel into that lane, or drag resources between lanes as tactics evolve. Every resource card shows how long it has been in its current assignment.
3. **Add More Department Resources (`Add to incident`)** — Pull additional apparatus or personnel onto the incident without leaving the board.
4. **Track Mutual-Aid / Outside Resources (`Add outside resource`)** — Log neighboring agency units, utility crews, or contractors that do not have Resgrid accounts so they still appear in your lanes and accountability count.

:::tip Calls Under Active Command Cannot Be Closed Accidentally
While an incident has an **ACTIVE** command session, Resgrid blocks dispatchers and field users from closing the underlying call until command is ended via **End command**. This prevents accidental loss of accountability or tactical tracking mid-incident.
:::

### 3. Monitor Accountability (PAR) and Check-Ins

The **Accountability (PAR)** panel tracks every member assigned to the incident against your department's check-in interval:

- **OK (Green)** — Member or crew has checked in within the interval.
- **WARNING (Amber)** — Check-in is coming due soon.
- **CRITICAL (Red)** — Member or crew is overdue for check-in; an entry is also written to the Incident Log so nothing is missed.
- Tap **Check-ins** to record a completed PAR check-in for an individual, crew, or entire division.

For details on configuring department-wide check-in timers, see [Department Settings → Check-Ins](../web-app/department-settings).

### 4. Track Incident Objectives

The **Objectives** panel lets the Incident Commander record operational benchmarks (for example, *Knock down main body of fire*, *Primary search complete*, *Protect Bravo side exposure*) and track completion percentages.

1. Tap **+ Add objective** to create a new benchmark or general objective.
2. Tap an objective to update progress, change status (*In Progress*, *Complete*), or add notes.
3. Progress updates are timestamped automatically in the Incident Log.

### 5. Use the Tactical Command Map

Tap **Command map** in the top bar to view a zoomed-in tactical map centered on the incident address.

![Incident Command tactical map displaying the Command Post marker and live apparatus positions around the scene](/img/apps/ic/command-map.png)

- Displays the incident location, command post marker, and live positions of assigned apparatus (for example, *Engine 1* and *Ladder 1*) on interactive street maps.
- Tap the layer button in the lower-right corner to switch map styles or toggle map overlays (hydrants, pre-plan zones, custom GeoJSON layers).
- Tap any pin to inspect unit status, crew assignments, or pre-plan details.

### 6. Review the Chronological Incident Log

Tap **Incident log** in the top bar for a searchable, chronological timeline of every command action: when command was established, lane assignments, objective completions, PAR warnings/criticals, command transfers, and manual command entries.

![Incident Command chronological incident log showing command establishment and PAR alerts](/img/apps/ic/command-log.png)

This log stays attached to the call after command ends, giving officers an accurate audit trail for after-action reviews, NERIS/NFIRS reporting, and [Records](../web-app/records/overview).

### 7. Update Hospital & Destination Availability

Commanders and medical group supervisors can inspect and update receiving facility status (such as hospital diversion or downed capabilities like *Cath Lab*) directly from **POIs** in the side menu without calling the dispatch center.

![POI detail view in Incident Command showing St. Mary's Regional Hospital on Diversion with Cath Lab struck through and Set availability button](/img/apps/ic/poi-detail.png)

1. Open **POIs** from the side menu and select a destination (for example, *St. Mary's Regional Hospital*).
2. Review its current status badge (*Open*, *Limited*, *Diversion*, *Closed*) and capability tags (unavailable capabilities appear struck through in red).
3. Tap **Set availability** to change status, mark specific capabilities unavailable, enter a short note, and set an automatic expiration window. Changes propagate immediately to the Dispatch and Unit apps' destination pickers.

### 8. Transfer or End Command

- **Transfer command** — Tap **Transfer command** in the top banner when a higher-ranking officer arrives or at shift change. Select the incoming Incident Commander; the full command structure, lanes, PAR timers, and objectives stay intact and the handoff is logged automatically.
- **End command** — Tap **End command** once tactical operations conclude and accountability is cleared. Ending command marks the command session complete and unlocks the underlying call so dispatch can close it.

### 9. Reference Protocols & Command Details

- **Command details** — Opens incident metadata, call notes, site pre-plans, and contact information.
- **Incident assistant** — When your department has [AI Assistant](../web-app/chat) enabled, assists commanders with rapid incident summaries and protocol lookups.
- **Protocols** — Available in the side menu for quick access to department SOPs, hazmat guides, and medical protocols even when cellular coverage drops.

## Settings & What Each Option Does

Open **Settings** from the side menu to configure the command tablet before going in service.

![Incident Command Settings screen showing Account, Shared device, Preferences, and Push Notifications](/img/apps/ic/settings.png)

| Setting | Default | What It Does | How It Impacts Your Team |
|---------|---------|--------------|--------------------------|
| **Server** | Resgrid Cloud | Points the app to Resgrid Cloud or a self-hosted API URL. | Only change this if your organization runs a self-hosted Resgrid server. |
| **Login Info** | Signed-in account | Shows the officer currently signed in and lets you update credentials. | Command actions, transfers, and log entries are attributed to this user. |
| **Sign-in and security** | Password | Manages passkeys, biometrics, and active device sessions. | Enables faster, secure unlock on dedicated command tablets. |
| **Shared device** | Off | Enables rapid user switching on a vehicle-mounted command tablet. | Prevents an officer from accidentally logging command actions under the previous shift commander's name. |
| **Theme** | System | Switches between Light, Dark, and System appearance. | Dark mode reduces cab glare during night incidents. |
| **Language** | English | Sets the app display language. | Department [custom terminology](../web-app/department-settings#terminology) still applies on top of the selected language. |
| **Navigation App** | Device default | Picks which maps app opens when tapping **Route** on a call or POI (Device default, Google Maps, Apple Maps, Waze). | Ensures chiefs get turn-by-turn directions in their preferred navigation app. |
| **Push Notifications** | Prompt on install | Registers the tablet for real-time dispatch, PAR, and command alerts. | Required for background alerts when the tablet screen is locked or another app is open. |
| **Keep Alive** | Off | Keeps the tablet screen awake while mounted in a command vehicle. | Recommended **On** for apparatus/command buggies plugged into vehicle power. |

## Related Documentation

- [Command Definitions (Web App)](../web-app/command-definitions) — Pre-configure reusable ICS templates by call type.
- [Incident Back Office](../web-app/incident-back-office/overview) — Extended EOC Logistics, Finance, Planning, and Demobilization desks for multi-period incidents.
- [Destinations & Availability](../web-app/destinations) — Configure hospital capabilities and destination rules.
- [Troubleshooting: Apps, Offline & Voice](../troubleshooting/apps-offline-and-voice) — Resolve sync, login, or map issues on command tablets.
