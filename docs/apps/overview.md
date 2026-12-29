---
sidebar_position: 1
title: Apps Overview
---

# Resgrid Apps Overview

Every Resgrid mobile, web, and desktop client application is built on **Resgrid Omni** — a single unified platform delivering consistent offline support, MapLibre maps, real-time SignalR updates, push-to-talk voice, multi-factor authentication, SSO, and department terminology across **iOS, Android, Web, Windows, macOS, and Linux**.

*(Older standalone legacy apps are no longer supported; all documentation here reflects the current Resgrid apps.)*

<AcademyVideo id="04-apps" />

---

## Which App Does Each Person Need?

| App | Designed For | Primary Use | Platforms | Access Control |
|---|---|---|---|---|
| **[Responder](responder)** | Every department member | Receive dispatch alerts, set personnel status & staffing, view calls/maps, chat, manage shifts, complete checklists/trainings/timecards | iOS, Android, Web, Desktop | Every active member |
| **[Unit](unit)** | Apparatus, ambulance, patrol car, or delivery vehicle tablets (MDT) | Shared vehicle terminal: unit status & transport destinations, crew role seats, continuous vehicle AVL/GPS, routes & stops, checklists, inventory | iOS, Android, Web, Desktop | Every active member (supports Shared Device mode) |
| **[Incident Command (IC)](ic)** | Incident Commanders, Chiefs, and EOC Managers | Digital ICS command board: divisions/groups, resource assignments, PAR accountability timers, objectives & needs, command log, command & resource maps | iOS, Android, Web, Desktop | Controlled by **Command App Login** permission |
| **[Dispatch](dispatch)** | Dispatchers and Duty Officers | Multi-panel dispatch console (or mobile phone tabs): create & dispatch calls, run cards, pending/scheduled/archived queues, Dispatcher Desk, destination availability | iOS, Android, Web, Desktop | Controlled by **Dispatch App Login** permission |
| **[Big Board](big-board)** | Station TVs, briefing rooms, and EOC wall displays | Live customizable widget dashboard: calls, units, unit status timer alerts, personnel, live map, weather, notes, and clock | iOS, Android, Web, Desktop | Every active member (stays signed in on wall displays) |
| **[Relay](relay/index.md)** | Local station/dispatch PC or server | Connects CAD dispatch email/SMTP, conventional & LTE push-to-talk radios, tone detection, and dispatch TTS/audio recording to Resgrid | Windows, macOS, Linux | Configured by Department Admins |

---

## Shared Capabilities Across All Resgrid Apps

- **Works offline:** Your shift's working data stays cached on the device. Actions taken without signal (status updates, notes, checklists, tasks, IC events) are encrypted in the local offline queue and sent automatically once connectivity returns. Check status anytime under **Settings → Advanced → Storage & Sync**.
- **Offline MapLibre maps:** Download your response-area map pack plus department layers, hydrants, POIs, custom maps, and indoor floor plans under **Settings → Offline Maps** so maps keep working when cellular service drops.
- **Announcements:** A department [announcement](../web-app/announcements) shows full screen once, until the member taps **Tap to continue**. Incoming calls always show on top of it.
- **Real-time updates:** Active calls, unit and personnel statuses, live GPS pins, chat messages, and weather alerts update immediately without refreshing.
- **Enterprise sign-in & protection:** Supports username/password, TOTP authenticator MFA, Passkeys, OIDC/SAML Single Sign-On (SSO), Shared Device sessions, and Step-Up Verification for [Advanced Data Protection](../web-app/data-protection).
- **Department terminology:** If your department renamed modules (for example, *Calls → Jobs* or *Units → Vehicles*) under **Department → Settings → Terminology**, every app reflects your exact wording automatically.

---

## Admin Rollout Checklist

Before asking your whole team to install the apps:

1. **Finish core configuration first:** Configure [Custom Statuses](../web-app/custom-statuses) (with Meanings / Base Types), [Types & Priorities](../web-app/types-configuration), [Groups & Stations](../web-app/groups-stations), and [Terminology](../web-app/department-settings#terminology) so members see your real buttons on their first sign-in.
2. **Set app access permissions:** Under **Department → Security → Permissions**, verify who is allowed to sign in to **Dispatch App Login** and **Command App Login**.
3. **Verify contact methods:** Ask members to verify their email and phone number in the Web System so backup SMS/email/voice alerts work alongside push notifications ([Contact Verification](../web-app/contact-verification)).
4. **Test one device per role:** Sign into Responder on one phone, Unit on one vehicle tablet, and Dispatch/BigBoard on your station display, then send a test call to confirm push sounds, critical alerts, and GPS pins work cleanly.
5. **Self-hosted server?** Give members your exact `https://` server URL and tell them to tap **Change Server URL** on the sign-in screen before signing in.
