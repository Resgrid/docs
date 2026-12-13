---
sidebar_position: 15
title: Multi-Agency Dispatch Center
---

# Empty-to-Live Guide: Multi-Agency Dispatch Center

This step-by-step guide takes a brand-new, empty Resgrid department and builds a **county/regional 911 dispatch center, mutual-aid coordination center, or shared dispatch service** that pages, monitors, and coordinates **multiple independent agencies** while preserving every agency's full autonomy over its own roster, units, records, and NERIS reporting.

---

## How Resgrid Maps to a Multi-Agency Dispatch Center

| Your Dispatch Center Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Dispatch Center** | **Center Department** (its own Resgrid account) | Houses your dispatchers, center shifts, Dispatcher Desk queue, regional weather zones, and center Big Board displays. |
| **Member Fire / EMS / Rescue Agencies** | **Agency Departments** (each its own Resgrid account) | Every member agency keeps full control of its own personnel, units, custom statuses, records, and NERIS ID. |
| **Cross-Agency Dispatch & Live Status Feed** | **Department Links** (`Department → Links`) | Connects the center to each agency with explicit directional permissions (calls *to* agencies; live unit/personnel status *from* agencies). |
| **Regional Mutual-Aid Moves** | **Resource Orders** (`Orders`) | Requests specific unit types across agencies (e.g., *2 Tenders to Station 4*), tracks agency fills, and audits returns. |
| **Call-Taker Queue & Break Coverage** | **Dispatcher Desk + Dedicated Number** | Offers incoming calls, texts, and intake requests one-at-a-time to on-duty dispatchers with minimum-staffing break rules. |
| **Workstation Console & Wall Displays** | **Dispatch App + Big Board** | Gives every dispatcher a multi-panel console across linked agencies and displays regional unit availability on center monitors. |

---

## Step 1 — Set Up the Center Department & Dispatcher Shifts

1. Create the **Center Department** and configure **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)):
   - **Organization Type:** *Dispatch Center / PSAP*.
   - **Time Zone & 24-Hour Time:** Regional time zone + **24-Hour On**.
   - **Disable Auto-Available:** **On**.
   - **Security Policy:** Enforce **2FA / MFA** for every dispatcher and supervisor under **Security → Security Policy**.
2. Create **Station Groups** for your Primary Dispatch Center and Backup Center, and create Personnel Roles for *Dispatcher*, *Desk Supervisor*, and *Center Director*.
3. Grant **Dispatch App Login**, **Create Call**, and **Close Call** to *Dispatcher* and *Desk Supervisor* roles under **Security → Permissions**.
4. Build dispatch-only day/night shifts under **Shifts** ([Shifts](../web-app/shifts)) with **This shift takes dispatchers** enabled so supervisors schedule seats, enforce minimum staffing, and stagger lunches cleanly.

---

## Step 2 — Link Every Member Agency via Department Links

Each participating fire, EMS, or rescue agency completes its own operational guide ([Fire](fire-department), [Volunteer Fire](volunteer-fire-department), [911 EMS](ems-agency), etc.), and agrees on shared regional Call Type & Priority naming so dispatchers see consistent labels.

Open **Department Menu → Links → New Link** ([Department Links](../web-app/department-links)):

![Department Links configuration page connecting a dispatch center to member agencies](/img/web-app/links/index.png)

1. Generate an invite link from the **Center Department** to each member agency (the agency's administrator accepts and configures sharing).
2. Configure directional sharing on each link:
   - **Calls:** Share **Center → Agency** so dispatchers signed into the center can create and dispatch calls directly into the target agency's department (preserving that agency's own call numbering, run cards, notifications, and NERIS records!).
   - **Units & Personnel Status:** Share **Agency → Center** so the center's **Dispatch** console, **Mapping** view, and **Big Board** show live apparatus availability across the entire county.
   - **Permissions:** Grant the center *Create Call* permission on the link while letting each agency retain *Close / Delete* rights (or grant both if the center closes calls).

---

## Step 3 — Roll Out Dispatch Consoles, Big Board & Dispatcher Desk

### 3.1 Configure Dispatch Workstations & Wall Monitors

- **Every Dispatcher Position → [Dispatch App](../apps/dispatch)** (desktop Electron or browser on dual monitors): Dispatchers sign into the **Center Department**, view linked agencies' units/calls, select targets from linked agencies on **New Call**, and monitor real-time unit status timers.
- **Center Video Wall → [Big Board](../apps/big-board):** Displays aggregated active calls, linked agency units with amber/red status-timer warnings, regional map, and regional **Weather Alerts**.

![Resgrid Dispatch Console on a workstation showing Active Calls, Units, live Map, Activity Log, Personnel, Notes, and PTT bar](/img/apps/dispatch/console.png)

![Resgrid Big Board wall display showing Calls, Units, Personnel, regional Map, and live summary counters](/img/apps/bigboard/home.png)

### 3.2 Activate Dispatcher Desk & Intake Channels (Free)

Turn on [Dispatcher Desk](../web-app/dispatcher-desk) in the Center Department so pending calls, partner [Intake Channel](../web-app/intake-channels/overview) requests, and public SMS/voice messages to a [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) route fairly to free on-duty dispatchers:

- Configure two **Desk Supervisors** per shift and set **Minimum on desk** (for example, `4`) with **Prevent breaks below the minimum** enabled.
- Supervisors click **Plan Breaks** at shift start to stagger meals without dipping below minimum staffing ([Multi-Agency Walkthrough](dispatcher-desk-scenarios#multi-agency)).
- With **Enhanced AI**, set the SMS channel to **Enhanced AI** so texters are automatically asked for location and incident details while waiting for a live dispatcher to accept the thread.

---

## Step 4 — Mutual-Aid Resource Orders, Communication & Regional Reporting

- **Cross-Agency Resource Orders (`Orders`):** When a major fire needs mutual aid (*2 Water Tenders to Station 4*), raise an order under [Resource Orders](../web-app/resource-orders). Member agencies fill the order with specific units, and every acceptance and release is audited. Sending agencies can log the same order under **Deployments → External Orders** for cost recovery.
- **Regional Communication:** Create a coordinators' channel in **Chat** (incident channels remain cleanly inside each owning agency), build a `chiefs@` [Distribution List](../web-app/distribution-lists) across agencies, subscribe the center to all regional NWS **Weather Alert** zones, and run per-agency [Communication Tests](../web-app/communication-tests).
- **Records & Regional Reporting:** Incident records and NERIS submissions stay inside each owning agency; the center uses **Reports → Active Calls & Resources** plus its own activity logs, and agencies can schedule automated [Reports & Exports](../web-app/records/reports-and-exports) to a shared regional mailbox.
- **Certifications, Agency Billing & Workforce Pro:** Track dispatcher EMD/CPR/Telecommunicator credentials free under [Certifications](../web-app/business-ops/certifications); bill member agencies per call or monthly via [Invoicing](../web-app/business-ops/invoicing) (Business Ops); and keep signed shift-change supervisor handover logs and callback follow-ups under [Workforce Pro](../web-app/workforce-pro/index.md).
- **Resgrid Relay (Optional):** Self-hosted regional centers can run one [Resgrid Relay](../apps/relay/use-cases.md#multi-agency-dispatch-centers) SMTP dispatch server in hosted mode to route county CAD emails into every linked agency on your own domain, plus PTT voice recording and tone-out.

---

## Go-Live Verification Checklist

- [ ] **Center Department** configured with MFA enforced and dispatch-only shifts created.
- [ ] Every member agency linked via **Department Links** with call dispatch and live unit status verified on a test call.
- [ ] Regional Call Type and Priority names aligned across member agencies.
- [ ] **Dispatch** app workstations and **Big Board** wall monitors verified showing linked agency units and calls.
- [ ] **Dispatcher Desk** minimum staffing and **Plan Breaks** verified across one shift handover.
- [ ] One cross-agency **Resource Order** created, filled by a member agency, and returned end-to-end.

Need help troubleshooting linked unit visibility, break rules, or call dispatch routing? Visit the [Troubleshooting Hub](../troubleshooting/overview).
