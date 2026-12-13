---
sidebar_position: 6
title: Shift logs
slug: /web-app/workforce-pro/shift-logs/
---

# Shift logs and handover

A **shift log** is one crew's record of one shift: what happened (the activity), what the crew wrote down (entries) and the handover to the next crew. Logs open on their own when a shift starts. The outgoing crew signs the handover off, the incoming crew acknowledges it, the log is finalized, and a manager can mark it reviewed. Each log is a [Records](../records/overview.md) record, so it can be searched and printed like any other.

:::note Workforce Pro add-on
Shift logs are part of the [Workforce Pro add-on](./index.md).

- Crew members add entries, sign the handover and acknowledge it **without** a seat.
- **Finalizing** a log, reviewing or reopening it and setting the log schedule need your own [Workforce Pro seat](./seats.md).
- When Workforce Pro lapses, every log stays readable and nothing can be added or changed.
:::

**Where to find it:**

- **Shift logs** in the left menu, below **My reviews**. The page strip has **Logs**, **Awaiting review** (managers with a seat) and, for department and group admins, **Log schedule**.
- The **Shift logs** lane of [My reviews](./supervisor-review.md#my-reviews).
- **Shift logs** in the [Responder app](/apps/responder). See [Responder app](#omni).
- **Open in Records** on a log, and the record type **Shift log** in [Records](../records/overview.md).

Shift logs need Records to be turned on: each log is stored as a Records record.

![Shift logs page: Station 2 duty crew with the current open log and yesterday's finalized log, and Station 1 with no log yet and Open the current log](/img/web-app/workforce-pro/shift-logs-index.png)

## Who can do what

| Who | What they can do |
|---|---|
| **The log's crew** | Read the log, add entries, edit the handover summary. |
| **The crew lead** (a crew member who is an admin of the group, or any crew member when no admin is on the crew) | Also **Sign the handover** and **Finalize log** (finalizing needs their own seat). |
| **The next crew** (the crew of the group's next log) | Read the log and **Acknowledge the handover**. |
| **Group members** | Read the group's logs. |
| **Managers** (department admins, and group admins for their group) | Read every log of their groups. With their own seat: add entries, sign, acknowledge, finalize, **Mark reviewed**, **Reopen log** and **Open the current log**. |
| **Department admins** with their own seat | Also the **Log schedule**. Group admins can see it but not change it. |

## Set up the log schedule {#set-up-the-log-schedule}

The log schedule says when logs open. **Shift logs → Log schedule → Add to the log schedule** (department admins with a seat).

| Field | What it does |
|---|---|
| **Group** | The group (station) whose crew keeps the log. |
| **Opens** | **Each shift day of a shift**: one log per day of the chosen shift, for that group. **Daily at a set time**: one log every day for the group, for departments that do not use shifts. |
| **Shift** | For *Each shift day*: a [shift](../shifts.md) that has this group. |
| **Daily start time** | For *Daily*: when each day's log opens (`07:00`). |
| **Active** | Untick to stop opening logs. Existing logs are kept. |

- Local times are read in the department's time zone at the time you save.
- A group can have one active schedule of each kind for a shift: *This group already has that log schedule.*
- The first save sets up the **Shift log** record type in Records. If Records is off, you see *The Shift log record type could not be set up in Records.*
- Crew-based schedules are not available yet.

![Log schedule with Station 2 opening a log each shift day of the Station 2 duty crew shift and Station 1 daily at 07:00, above the form to add a schedule](/img/web-app/workforce-pro/shift-logs-schedule.png)

## How logs open

The Workforce Pro sweep checks every 5 minutes and opens a log when its window starts:

| Schedule | Window | Crew |
|---|---|---|
| **Each shift day** | From the shift day's start to its end. | The day's roster for the group. |
| **Daily** | From the daily start time to the same time the next day (23 or 25 hours when the clocks change). | The group's members. |

- The log shows the crew it used when it opened.
- Exactly one log opens per window, also if the sweep runs twice.
- No back-filling: nothing opens for a window that started before the schedule existed or was switched on, or more than 2 hours ago. If the sweep missed a window, a manager with a seat selects **Open the current log** on the **Logs** page.
- The **Logs** page lists the current and recent logs of each schedule with their **Shift window**, **State** and **Crew**. The running one is marked **Current**.

A log is **Open**, then **Handover signed**, **Handover acknowledged** and **Finalized**. A finalized log also shows whether it was reviewed.

## The activity summary {#the-activity-summary}

**Activity** counts what happened in the shift window, from each module's own data:

| Line | What is counted |
|---|---|
| **Calls** | Calls for the group's units or station. |
| **Unit status changes**, **Units out of service** | For the group's units. |
| **Checks done**, **Checks missed** | Checklist runs for the group, its units and the crew. |
| **Tasks done**, **Tasks overdue** | [Tasks](./tasks.md) for the crew members, the group and its units. |
| **Training sessions** | Class sessions in the window with a crew member enrolled. |
| **Inventory used** | Inventory used by the group. |
| **Work orders opened**, **Work orders closed** | Only with [Readiness Pro](../work-orders.md). |

- The summary holds **references and counts only** (ids and times), never module text. Each line opens the live item under that module's own permission.
- While the log is open, it is *computed from module data for the shift window*. At **Finalize** the references and counts are frozen into the record and never change.
- A line that could not be read shows *unavailable*. A module that is switched off is left out.

![Open shift log for Station 2 with its activity summary: calls, unit status changes, checks done by checklist and unit, tasks done and overdue, and work orders opened and closed, plus the shift window and the crew of seven](/img/web-app/workforce-pro/shift-logs-activity.png)

## Entries

Crew members (and managers with a seat) select **Add entry**:

- **Time**: within the shift window (an hour either side) and not in the future. Empty means now.
- **Category**: General, Operations, Equipment, Personnel, Safety, Training or Other.
- **Entry**: the text. The author is kept.

A log holds up to 500 entries. Entries cannot be added once the log is finalized.

## Handover {#handover}

The **Handover** section has four parts:

1. **Handover summary**: the outgoing crew writes what the next crew needs to know and selects **Save summary**.
2. **Open tasks carried over**: the crew's open tasks. *The crew's open tasks stay open; the next crew sees them here.* They are links, not copies.
3. **Outgoing sign-off**: the crew lead selects **Sign the handover**. The statement reads *I hand over this shift: the log's entries and activity are complete to the best of my knowledge.* The log shows *Signed by* and when.
4. **Incoming acknowledgement**: after the sign-off, a member of the next crew selects **Acknowledge the handover**. The member who signed cannot acknowledge their own handover.

![A finalized Station 2 shift log: the frozen activity, five crew entries, and the handover with its summary, five open tasks carried over, the crew lead's sign-off and the next crew's acknowledgement, with Mark reviewed for the manager](/img/web-app/workforce-pro/shift-logs-handover.png)

## Finalize {#finalize}

1. Check that every entry has its time, category and text.
2. Select **Finalize log** and confirm: *Finalize this log? Its activity is frozen and entries can no longer be added.*

The crew lead or a manager finalizes, with their own seat. Signing the handover first is not required.

**Reopen log** (a manager with a seat) opens a Records amendment of a finalized log. The frozen activity stays frozen. A review of the earlier finalized log is cleared, so the log is reviewed again once it is finalized again.

## Review a finalized log {#review-a-finalized-log}

A manager of the log's group reads the finalized log and marks it reviewed.

1. Open **Shift logs → Awaiting review**, or the **Shift logs** lane of [My reviews](./supervisor-review.md#my-reviews). Both list *finalized logs from the last 14 days that wait on your review.*
2. Open the log and read it.
3. Select **Mark reviewed**: *Confirms you have read this finalized log. The log itself does not change.* The log then shows *Reviewed by* and when.

- You need your own seat and to be a manager of the log's group (department admins: every group).
- **Separation of duties**: the member who signed the handover or finalized the log cannot review it: *Another manager must review this log: you signed its handover or finalized it.*
- There is no comment. Each log is reviewed once: *This log has already been reviewed.*

## In Records

Each log is a Records record of the type **Shift log**, numbered with the prefix `SLG`.

- **Open in Records** opens it. Find logs in the Records work queue and search like any record, and download its PDF ([Records reports and exports](../records/reports-and-exports.md)).
- Records' own lifecycle events (for example finalized) fire for logs, as for any record.
- The free Records templates (shift summary, EOC duty log, industrial shift handover) are unchanged.

## Protected data

Entry text and the handover summary are classified **Protected** in the Shift log record type, and a department cannot loosen that. With [Advanced Data Protection](../data-protection.md), the shift log page shows *Protected: open the record in Records to unlock it.* Unlock them on the record's Records page. The window, group, crew, states and the activity references are always readable. Workflow events carry ids, counts and times only, never entry text.

## Read-only after a lapse

| State | Shift logs |
|---|---|
| **Not available** (`Workforce.Pro` or `Workforce.ShiftLog` off) | The pages are hidden and no logs open. The logs stay in Records. |
| **Licensed**, or **payment failed** within the 7-day grace | Full. |
| **Not licensed** | **Read-only**: *Workforce Pro has lapsed: shift logs are read-only. Every log can still be opened and read; nothing can be added or changed.* No logs open and nothing can be reviewed. When Workforce Pro comes back, logs open for new windows only. |

## Responder app {#omni}

The Responder app has **Shift logs** while shift logs are available:

- **My crew's log**: the current and recent logs of the crews you are on.
- A log's page: the window in department time, the crew, the activity counts (calls, units, checklist runs, tasks and work orders open in the app; other lines say to open them on the web), the open tasks carried over and the entries. Protected entry text shows the unlock prompt.
- **Add entry** (time, category, text) works offline and is sent when the device reconnects.
- The handover: the summary, **Sign the handover** (with the statement), **Acknowledge the handover** and **Finalize log**, from the steps you may take. These need a connection.
- Read-only after a lapse.

Reopening, **Mark reviewed** and the log schedule are on the web.

## Setup examples

| Organization | Log schedule |
|---|---|
| **Career fire** (24-hour shifts) | *Each shift day* of the A, B and C shifts for each station group. The company officer signs the handover at 07:00; the oncoming officer acknowledges. The battalion chief marks the station logs reviewed. |
| **Industrial ERT** (12-hour crews) | *Each shift day* of the day and night shifts for the brigade group. The activity shows checks missed and work orders opened, for the handover. |
| **EMS** | *Each shift day* for each station; entries for equipment swaps and unit status issues. |
| **Volunteer fire or SAR** without shifts | *Daily at a set time* (`06:00`) for the duty group; entries by whoever is on call. |
| **Dispatch center** | *Daily at a set time* for the dispatch group, with entries for radio problems and handover notes. |

## Technical reference

| Item | Value |
|---|---|
| Routes | `/User/ShiftLogs/{Index,View,Record,AddEntry,SaveSummary,Sign,Acknowledge,Finalize,Reopen,MarkReviewed,OpenCurrent,Anchors,SaveAnchor}` (`ShiftLogsController`); `Index?filter=` the awaiting-review list |
| v4 API | `api/v4/ShiftLogs/{GetAccess,GetLogs,GetLog,GetDigest,GetAnchors,SaveAnchor,OpenCurrent,AddEntry,SaveSummary,SignHandover,AcknowledgeHandover,Finalize,Reopen,MarkReviewed}` |
| Feature flags | `Workforce.Pro` and its child `Workforce.ShiftLog` (seeded off by M0430) |
| Data | `ShiftLogAnchors` (Kind ShiftGroup or DailyGroup), `ShiftLogLinks` (one per anchor window, unique), migration M0430. The record definition comes from the add-on pack `pack.workforce.shift-log` (definition `workforce-shift-log`). |
| Field type | `RmsFieldType.ActivityDigest` (26): computed on read while the record is a draft, stored as references and counts at finalize |
| Signature | `SignatureSubjectKinds.ShiftLogHandover` (29), L1 attest |
| Worker | 103 *Workforce Pro Sweep*, every 5 minutes: opens logs whose window started within the last 2 hours |
| Workflow triggers | 321–323 `shift_log_event.*` (opened, handover signed, handover acknowledged). Finalize uses the Records triggers. See [Workflows](../workflows.md#workforce-pro-triggers). |
| Review | Who and when on the log's link (`ShiftLogLinks`), review window 14 days, cleared on reopen; the My reviews lane reads `IShiftLogService.ListAwaitingReviewAsync` |
| Audit | *Shift Log Schedule Changed*, *Shift Log Finalized*, *Shift Log Reopened*, *Shift Log Reviewed* |
