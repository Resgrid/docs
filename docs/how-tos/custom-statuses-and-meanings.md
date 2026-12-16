---
sidebar_position: 6
title: Custom Statuses & Meanings
---

# How-To: Setting Up Custom Statuses & Meanings (Base Types)

Resgrid lets you customize the exact button labels and colors your team taps for **Personnel Statuses**, **Personnel Staffing Levels**, and **Unit Statuses** — whether you are a fire department (*In Quarters / Responding / On Scene*), an EMS agency (*Transporting / At Hospital*), a security team (*On Patrol / At Post*), or a delivery fleet (*Loading / En Route / Delivering*).

Just as important as the button text is assigning every status option its **Meaning (Base Type)** so Resgrid's automation understands what that button actually means.

![Custom Statuses list showing Personnel Statuses, Staffing Levels, and Unit Status Sets](/img/web-app/custom-statuses/index.png)

---

## Status vs. Staffing: Know the Difference

| Concept | What It Answers | Changes How Often? | Examples |
|---|---|---|---|
| **Personnel Status** | *"What are you doing **right now**?"* | Per call / activity | *Available*, *Responding to Station*, *Responding to Scene*, *On Scene*, *Not Responding* |
| **Personnel Staffing** | *"Are you **available to take calls** today?"* | Per shift / day / week | *On Shift*, *Available*, *On Call*, *Delayed*, *Unavailable*, *Off Duty* |
| **Unit Status** | *"What is this **vehicle/post** doing right now?"* | Per call / shift | *In Quarters*, *Available*, *Responding*, *Staging*, *On Scene*, *Transporting*, *Out of Service* |

---

## Why Status Meanings (Base Types) Are Critical

Whenever you create or edit a status option, Resgrid asks for its **Meaning (Base Type)**. **Never leave this set to `None`.**

Resgrid's automation reads the **Meaning** — not your custom button text — to decide:
- **Protecting Out-of-Service Units:** When a call closes, Resgrid sets the units still working it to the department's **Unit Call Release Status** — by default each unit's *Cleared* option (else *Available*, else *In Quarters*); a department can instead pick a meaning such as *In Quarters*, or leave statuses unchanged ([Unit status on dispatch and release](../web-app/department-settings#unit-status-on-dispatch-and-release)). Units already back in service, out of service (**Maintenance**), **Unavailable** or on a break, or working another open call keep their status, so a broken truck is never accidentally put back in service.
- **Closest-Unit Dispatch & Run Cards:** Units with Meaning **In Quarters** are measured from their Station's address; units with Meaning **Available** are measured from their live GPS coordinates; units with **Responding / On Scene / Transporting / Returning** are treated as busy.
- **Availability & Low-Readiness Alerts:** Personnel counts and low-role notifications count people using their Status and Staffing Meanings.
- **Big Board & Dispatch Highlighting:** Responding and On-Scene personnel sort to the top automatically based on Meaning.

If any custom status set still has unmapped options, Resgrid flags it with an orange **`without a meaning`** badge on the Custom Statuses page:

![Custom Statuses list highlighting an orange badge warning that a status set has an option without a meaning assigned](/img/web-app/custom-statuses/index-missing-meanings.png)

---

## Step 1 — Open Custom Statuses & Start from a Template

1. Click your **Department Name** in the top-right bar → **Custom Statuses**.
2. Notice the three panels:
   - **Current Unit Statuses** (you can create multiple sets — for example, one for *Fire Apparatus*, one for *Medic Units*, one for *Fixed Security Posts*).
   - **Custom Personnel Statuses (Actions)** (one set for the department).
   - **Custom Personnel Staffing Levels** (one set for the department).
3. Click **Add Unit Statuses** (or **Edit Personnel Statuses** / **Edit Staffing Levels**).
4. Use a built-in industry template (Fire, EMS, SAR, Security, Delivery) as a fast starting point, or add options manually.

---

## Step 2 — Configure Each Status Option Properly

Click **Edit** on any status set, then configure each option's behavior:

![Edit Custom Status Set showing each option's color, Base Type Meaning, Destination rule, and Note requirement](/img/web-app/custom-statuses/edit-meanings.png)

| Option Field | What It Does & Recommended Practice |
|---|---|
| **Button Text & Colors** | What crews see and tap in Responder, Unit, Dispatch, and Big Board. Use green for available/in quarters, blue for responding/en route, red for on scene, amber for staging/delayed, purple for transporting, and dark gray for out of service. |
| **Meaning (Base Type)** | Required! Pick the closest semantic meaning (*Available*, *In Quarters*, *Responding*, *Staging*, *On Scene*, *Transporting*, *At Hospital*, *Returning*, *Maintenance*, *Unavailable*, *Not Responding*). |
| **Destination** | Choose **None**, **Stations**, **Calls**, or **Stations & Calls** (or **POIs/Destinations** for *Transporting* / *At Hospital*). When set to *Calls*, tapping *Responding* prompts the member/unit to pick which active call they are responding to — linking them to the call automatically! |
| **Note** | **No Note**, **Optional**, or **Required**. Set **Required** on *Out of Service / Maintenance* so crews must record *why* a vehicle was taken out of service. |
| **Require GPS** | Captures the device's GPS coordinate when the status is tapped (great for *On Scene* or *Transporting*). |
| **Allowed Next Statuses** | Optionally restrict which buttons appear next (for example, after *Transporting*, highlight *At Hospital* next) to prevent mis-taps in the cab. |

![Editing an individual status option showing In Quarters Meaning, color controls, destination rule, and note rule](/img/web-app/custom-statuses/edit-option-in-quarters.png)

---

## Step 3 — Bind Unit Status Sets to Your Unit Types

Creating a Unit Status set does not activate it until you link it to your Unit Types:

1. Open **Department Menu → Types → Unit Types**.
2. Click **Edit** on each Unit Type (for example, *Engine*, *Medic*, *Patrol Car*).
3. Select the matching **Custom Status Set** from the dropdown and click **Save**.
4. Repeat for each Unit Type. Any new or existing unit of that type immediately displays those buttons in the Web System, Unit app, Dispatch app, and Big Board.

---

## Step 4 — Configure Auto-Reset & Auto-Available Rules (Important!)

Once your Custom Statuses and Staffing Levels are ready, check **Department Menu → Department Settings** to make sure automatic resets match your operation:

- **Disable Auto-Available:**
  - Leave **Off** if you want personnel who tap *Responding* to automatically return to *Available* after 1 hour (helpful for short volunteer calls when members forget to clear).
  - Turn **On** if your calls, patrols, shifts, or deliveries routinely last longer than 1 hour so members stay *On Scene* or *En Route* until cleared.
- **Personnel Staffing Reset:** Turn **On** (for example, daily at `06:00` → Meaning *Available*) for volunteer teams so forgotten *Unavailable* statuses don't keep members muted permanently. If you also use [Staffing Automation](../web-app/shifts#set-staffing-from-the-schedule) to set staffing at shift start and end, the two can undo each other (a 06:00 reset to *Available* overrides the *Off Duty* that a shift ending at 05:00 just set). Choose one, or set times and staffing levels that do not conflict.
- **Suppress Notifications For Staffing Levels:** Tick *Unavailable* or *Off Duty* if you want members on those staffing levels muted from routine calls (critical *Force Notify All* emergencies can still override this!).

![Custom Staffing Levels configuration showing Base Type Meanings for staffing options](/img/web-app/custom-statuses/staffing-meaning.png)

## Full Detailed Reference & Troubleshooting

- Full reference: [Custom Statuses](../web-app/custom-statuses) and [Department Settings](../web-app/department-settings).
- Status changing unexpectedly or units flipping back to Available? See [Troubleshooting Status, Staffing & Auto-Reset](../troubleshooting/status-staffing-and-auto-reset).
