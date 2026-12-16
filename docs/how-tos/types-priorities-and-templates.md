---
sidebar_position: 7
title: Call Types, Priorities & Templates
---

# How-To: Configuring Call Types, Priorities & Templates

Before dispatching your first call or job, take 10 minutes to set up your **Call Priorities**, **Call Types**, and **Call Templates**. Done properly, emergency calls wake crews up with critical alert tones while routine jobs stay quiet, and dispatchers can launch complex dispatches in two clicks.

![Types Configuration overview showing Call Priorities, Call Types, Unit Types, Certification Types, and Ranks tabs](/img/web-app/types/index.png)

---

## Step 1 — Configure Call Priorities (Alert Tones & Escalation)

**Call Priorities** control urgency, color badges, alert sounds, and which notification channels fire.

1. Click your **Department Name** in the top-right bar → **Types** → **Call Priorities**.
2. Review the built-in priorities (*Low*, *Medium*, *High*, *Emergency*) or click **New Call Priority** to create your own (for example, *STAT Transfer*, *Priority 1 Alarm*, *Same-Day Delivery*). **Your own priorities replace the built-in list:** as soon as you add one, *Low*, *Medium*, *High* and *Emergency* no longer appear. Create every priority your dispatchers need (including your routine and emergency levels) before relying on the new list.
3. Configure each priority carefully:

| Field | What It Does & How It Impacts Alerts |
|---|---|
| **Name & Color** | Badge text and pin color shown across Calls, Maps, Responder, Unit, Dispatch, and Big Board. |
| **Priority Meaning (Base Type)** | Maps your custom label to Resgrid's semantic urgency (*Low*, *Medium*, *High*, *Emergency*) for analytics and escalation. |
| **Default Priority** | Pre-selected whenever someone opens **New Call** (usually set to *Routine* or *Medium* so non-urgent entries don't accidentally blast critical tones). |
| **Alert Tone / Critical Alert** | Pick distinct tones per priority. High/Emergency priorities can use loud siren/klaxon tones that break through phone Do Not Disturb (when Critical Alerts are enabled on iOS/Android). |
| **Dispatch Personnel / Dispatch Units** | Controls whether this priority alerts assigned personnel and/or units. |
| **Force Notify All Personnel** | **Use with care!** Bypasses normal recipient targeting and staffing mute rules to alert **every active member** in the department (reserve for *Emergency / All-Hands / Mass Casualty / Major Storm Recall* only). |

4. Click **Save**.

![New Call Priority form showing Name, Color, Alert Tone, Default Priority, and Force Notify All Personnel options](/img/web-app/types/new-call-priority.png)

![Call Priority Meaning (Base Type) selector mapping custom priority labels to standard urgency levels](/img/web-app/types/call-priority-meaning.png)

---

## Step 2 — Configure Call Types (Categories & Analytics)

**Call Types** categorize every call (*Structure Fire*, *Chest Pain*, *Alarm Response*, *Delivery*, *Roadside Breakdown*, *Water Rescue*) and power **Protocols**, **Run Cards**, **Check-In Timers**, and **NERIS / Analytics** reports.

1. Go to **Department Menu → Types → Call Types** and click **New Call Type**.
2. Enter the **Call Type Name**.
3. Choose the **Call Class** (for example, *Fire*, *Medical*, *Traffic Collision*, *Alarm*, *Hazmat*, *Service Call*) so built-in analytics and NERIS incident crosswalks classify calls automatically.
4. Optionally upload a **Custom Map Icon** so fires, medical calls, and alarms are visually unmistakable on the live map.
5. Click **Save**.

![New Call Type form showing Call Type Name, Call Class, and optional custom map icon](/img/web-app/types/new-call-type.png)

---

## Step 3 — Build One-Click Call Templates & Call Note Templates

**Call Templates** pre-fill the New Call form (Call Name, Nature, Priority, Call Type, Check-In Timers, and even standard instructions) so dispatchers never waste precious seconds typing repetitive details under pressure.

1. Open **Department Menu → Templates** (or **Calls → Templates**).
2. Under **Call Quick Templates**, click **New Template**:
   - **Template Name:** Short label shown in the New Call dropdown (for example, `Residential Structure Fire`, `Hospital STAT Transfer`, `Mall Burglar Alarm`, `Roadside Breakdown`).
   - **Call Name & Nature:** Pre-filled title and description (you can still edit them before dispatching).
   - **Call Type & Priority:** Automatically locks in the right category and alert tone.
   - **Check-In Timers:** Pre-enable PAR or lone-worker welfare timers for high-risk call types automatically.
3. Under **Call Note Templates (Autofills)**, add 1-click log phrases crews and dispatchers use constantly (for example, `Command established — 360 size-up complete`, `Patient contact made`, `Perimeter secure — false alarm`, `POD signed by receiving dock`).

![Call Templates and Call Note Autofills list](/img/web-app/templates/index.png)

---

## Step 4 — Optional: Add Custom Fields to Calls (User Defined Fields)

Need dispatchers to capture extra structured data on every call — such as *Run / Ticket Number*, *Patient Room & Bed*, *Oxygen LPM*, *Client PO #*, *Alarm Zone*, or *Tailgate Required*?

1. Open **Department Menu → User Defined Fields** ([User Defined Fields](../web-app/user-defined-fields)).
2. Select **Calls** as the entity type.
3. Add text, number, dropdown, date, or checkbox fields and mark any required fields.
4. Every new field immediately appears on the Web New Call form and inside the Dispatch, Responder, and Unit apps.

## Full Detailed Reference

- [Types Configuration](../web-app/types-configuration)
- [Templates](../web-app/templates)
- [User Defined Fields](../web-app/user-defined-fields)
