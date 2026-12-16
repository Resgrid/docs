---
sidebar_position: 10
title: Shifts & On-Duty Rosters
---

# How-To: Setting Up Shifts & On-Duty Rosters

Whether you staff **24/48 career fire platoons**, **12-hour EMS or security rotations**, **volunteer weekend duty crews**, or **24/7 dispatchers**, Resgrid **Shifts** tracks who is scheduled on duty, automates staffing statuses, manages time-off and trades, and drives shift-based dispatch.

![Shifts overview showing active shifts, schedules, and Shifts Workspace controls](/img/web-app/shifts/index.png)

---

## Assigned Shifts vs. Signup Shifts: Which One Should You Choose?

When creating a shift, Resgrid asks for its **Assignment Type**:

| Shift Type | How People Get on the Roster | Best For |
|---|---|---|
| **Assigned Shift** | Administrators or shift managers assign standing personnel/platoons to repeating shift days (for example, *A Platoon* works every 3rd day). | Career fire platoons (24/48, 48/96, Kelly), scheduled EMS/ambulance crews, fixed security post schedules, depot driver shifts, 24/7 dispatch centers. |
| **Signup Shift** | Administrators define open slots per day (optionally requiring approval); members pick up open shifts themselves from the web or Responder app. | Volunteer evening/weekend duty crews, special event medical/security standbys, part-time fill-in pools, CERT event booths. |

---

## Step 1 — Create Your First Shift

1. Open **Left Menu → Shifts** (if hidden, turn **Shifts** on under [Terminology & Modules](terminology-and-modules)).
2. Click **New Shift** (or open the **Shifts Workspace** editor if enabled).
3. Fill in the core schedule details:

| Field | What to Configure & Impact |
|---|---|
| **Name & Code** | Clear label and short badge (for example, `A Platoon` / `A`, `Day Shift` / `DAY`, `Weekend Duty Crew` / `WKD`). |
| **Color** | Color displayed on shift calendars, timelines, and Responder schedules. |
| **Assignment Type** | **Assigned** (fixed roster) or **Signup** (open claimable slots; optionally enable *Require Approval* so a supervisor confirms each signup). |
| **Start Time & Hours** | Shift start clock time and duration (for example, `07:00` for `24` hours, or `06:00` for `12` hours). |
| **Schedule Pattern / Rotation** | Manual dates, weekly repeating days, or repeating multi-day platoon cycles (24/48, 48/96, Kelly, Dupont, Pitman — see [Rotation Guides](../web-app/shifts-rotation-guides) and [Shift Packs](../web-app/shift-packs)). |
| **Groups & Roles** | Assign which Station Groups work on this shift and set role staffing targets per station (for example, *Station 1* needs `1 Officer`, `1 Driver`, `2 Firefighters`). |
| **Personnel** | For Assigned shifts, select the standing crew members on this platoon. |
| **Dispatchers on Duty** *(optional)* | Tick **This shift takes dispatchers** to roster Dispatcher Desk staff and plan their breaks (see [Dispatcher Desk](../web-app/dispatcher-desk)). |

4. Click **Save Shift**.

![Shifts Workspace editor showing shift details, groups, staffing targets, and schedule configuration](/img/web-app/shifts/workspace-editor.png)

![Shift Rotation pattern configuration supporting 24/48, 48/96, Kelly, Pitman, and custom cycles](/img/web-app/shifts/rotations.png)

---

## Step 2 — Automate Personnel Staffing from Shifts (Optional, Huge Time-Saver!)

Tired of crews forgetting to switch their staffing level from *Off Duty* to *On Shift* at `07:00`?

1. In the **Shifts** workspace, open **Settings → Staffing automation** (department admins only).
2. Turn on **Set members' staffing from the shift schedule** and choose the staffing to set **When a shift day starts** (for example *On Shift*) and **When a shift day ends** (for example *Off Duty*). Resgrid then switches rostered members automatically, skipping members on approved Time Off and following completed shift trades. Staffing a member set themselves that is ticked under **Never override at a shift's start** is left as it is at the start and the end: the page ticks *Unavailable* on first use, so a member who set *Unavailable* when sick keeps it. Review those protected staffing levels and the start and end targets against your policy before you rely on the automation.
3. Check for conflicting automation first: a **Personnel Staffing Reset** in Department Settings (or members' own **Staffing Schedules**) also changes staffing, and a nightly reset to *Unavailable* makes every shift start leave staffing as it is. Turn the reset off, or check the **History** tab after the first shift change to confirm members moved as expected ([Set staffing from the schedule](../web-app/shifts#set-staffing-from-the-schedule)).
4. *(Career/Platoon Agencies)* Combine this with **Department Menu → Dispatch Settings → Use Shift for Group Dispatch = On** so paging *Station 1* alerts only the platoon currently on duty instead of waking off-duty shifts at home.

![Staffing Automation settings showing on-shift and off-shift staffing transitions](/img/web-app/shifts/staffing-automation-settings.png)

---

## Step 3 — Manage Daily Coverage, Time Off, Trades & Callbacks

Once shifts are running, supervisors use the **Shifts Workspace** to handle everyday changes cleanly:

![Shifts Workspace board showing live shift coverage, open positions, and daily staffing](/img/web-app/shifts/workspace-board.png)

- **Daily Coverage & On Duty Now:** View every active shift day, see open seats in red, approve pending volunteer signups, and check **On Duty Now** for real-time coverage.
- **Time Off & Trade Ledger:** Members request vacation/sick leave under [Time Off](../web-app/time-off) and swap shifts with peers using the **Trade Ledger** (with supervisor approval and role qualification checks).
- **Filling Shortfalls Quickly:** Use [Callbacks & Emergency Recall](../setup-guides/callbacks-and-emergency-recall) (or the Workforce Pro [Hiring Assistant](../web-app/workforce-pro/hiring-assistant) for union/seniority overtime lists) to fill open seats fast without phone trees.

## Full Detailed Reference

- [Shifts Full Guide](../web-app/shifts)
- [Shift Rotation Guides (24/48, 48/96, Kelly, Pitman, Dupont)](../web-app/shifts-rotation-guides)
- [Shift Packs](../web-app/shift-packs)
- [Time Off](../web-app/time-off)
- [Dispatcher Desk](../web-app/dispatcher-desk)
