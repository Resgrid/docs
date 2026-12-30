---
sidebar_position: 1
title: Quick Start
---

# Quick Start: From Empty Department to Live Operations

Welcome to Resgrid. Whether you run a volunteer fire company, a 911 EMS agency, a private interfacility transport fleet, a security company, an industrial plant response team, or a delivery operation, you do **not** need a technical background to get your entire team running.

Follow these four phases in order to go from a brand-new, empty department to live dispatching and daily use.

<AcademyVideo id="00-start" />

---

## Step 1 — Choose Hosted or Self-Hosted

- **Resgrid Hosted (Recommended for most departments):** Create your account at [resgrid.com](https://resgrid.com) and start configuring right away — no servers, SSL certificates, or updates to manage. Have your mailbox open: Resgrid sends you a 6-digit code, and [your department becomes active](../web-app/contact-verification#a-new-department-has-to-verify-first) when you enter it. See [Hosted vs Self-Hosted](hosted).
- **Self-Hosted:** Run the open-source Resgrid server on your own Linux VM, Windows laptop (offline), Incident Command Kit (RICK), or Kubernetes cluster. See [Self-Hosted Quick Start](../self-hosted/quick-start).

---

## Step 2 — Pick Your Organization Setup Guide

Every Resgrid feature works for every organization type, so the fastest way to configure your department is to follow the step-by-step recipe written for your kind of operation. Each guide gives you concrete values to enter, explains **what every setting changes across the system**, and shows real screenshots of each screen:

| Your Organization | Recommended Starting Guide |
|---|---|
| Volunteer Fire Department | [Volunteer Fire Department](../setup-guides/volunteer-fire-department) |
| Career or Combination Fire Department | [Career & Combination Fire Department](../setup-guides/fire-department) |
| 911 / Fire-Based EMS Agency | [911 EMS Agency](../setup-guides/ems-agency) |
| Private Ambulance & Interfacility Transport | [Private EMS & Interfacility Transport](../setup-guides/private-ems-transport) |
| Emergency Management / EOC | [Emergency Management & EOC](../setup-guides/emergency-management) |
| Incident Management Team (IMT) | [Incident Management Team](../setup-guides/incident-management-team) |
| Search & Rescue (SAR) | [Search & Rescue](../setup-guides/search-and-rescue) |
| CERT / Community Response | [CERT & Community Response](../setup-guides/cert-community-response) |
| Lifeguard & Aquatic Safety | [Lifeguard & Aquatic Safety](../setup-guides/lifeguard-and-aquatic-safety) |
| Security & Facilities | [Security & Facilities](../setup-guides/security-and-facilities) |
| Industrial ERT / Plant Fire Brigade | [Industrial Emergency Response](../setup-guides/industrial-emergency-response) |
| Delivery, Transit & Field Service | [Delivery, Transit & Field Service](../setup-guides/delivery-transit-field-service) |
| Contract Services (Wildland, Event Medical, Private Fire) | [Contract Services Provider](../setup-guides/contract-services-provider) |
| Multi-Agency Dispatch Center | [Multi-Agency Dispatch Center](../setup-guides/multi-agency-dispatch-center) |

Not sure which fits best? See the full directory of all 34 organization types in [Choosing a Setup Guide](../setup-guides/overview), or walk through the generic screen-by-screen setup in [Set Up a Department](../how-tos/setup-department) and the in-app [Setup Wizard & Setup Report](../web-app/help-setup).

:::tip Moving from another system?
Have spreadsheets of members, apparatus, stations, or hydrants? Use [Import & Migration](../web-app/import-and-migration/overview) to validate and bulk-import everything cleanly instead of typing rows by hand.
:::

---

## Step 3 — Roll Out the Right Resgrid Apps

Resgrid's client apps are all built on **Resgrid Omni** (available on iOS, Android, Web, and Desktop). Give each person the app built for their role:

| App | Who Uses It |
|---|---|
| **[Responder](../apps/responder)** | Every member on their phone — receive dispatches, set status/staffing, view calls & maps, chat, complete checklists & trainings. |
| **[Unit](../apps/unit)** | Shared tablet or laptop mounted in each vehicle/apparatus — unit status, crew assignments, GPS/AVL, routes, and navigation. |
| **[Incident Command (IC)](../apps/ic)** | Incident commanders and command post staff — ICS command boards, accountability & PAR timers, objectives, and command maps. |
| **[Dispatch](../apps/dispatch)** | Dispatchers and duty officers — multi-panel console, call creation, run cards, pending/scheduled queues, and Dispatcher Desk. |
| **[Big Board](../apps/big-board)** | Station TVs and EOC wall displays — customizable live widgets for calls, units, personnel, maps, weather, and unit status timers. |
| **[Relay](../apps/relay/index.md)** | Local PC/server bridge — turns CAD dispatch emails into calls, bridges two-way/LTE radios to PTT, and handles tone-out/recording. |

See [Apps Overview](../apps/overview) for a complete feature comparison and rollout checklist.

---

## Step 4 — Verify & Troubleshoot

Before paging your whole department:

1. Open **Help → Setup Report** in the System to verify every critical check passes ([Help & Setup](../web-app/help-setup)).
2. Send a test call and run a [Communication Test](../web-app/communication-tests) to confirm push, SMS, and email alerts reach your officers.
3. Bookmark the [Troubleshooting Hub](../troubleshooting/overview) — it gives plain-English diagnostic steps for every common member issue (missing alerts, auto-available resets, GPS pins, login/MFA lockouts, run-card skips, and offline sync).
