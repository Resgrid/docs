---
sidebar_position: 17
title: Shifts
---

# Shifts

**Shifts** schedule who is on duty. Resgrid supports **assigned** shifts (you put people on the roster), **signup** shifts (members sign up for open slots, with per-group quotas), recurring shift patterns, trades between members and attendance tracking — and shifts can drive dispatch (*dispatch shift instead of group*) and checklist scheduling.

Members record when they can work in [Availability](#availability). [Labor rules](#labor-rules) check work and rest limits. The [coverage look-ahead](#coverage-look-ahead) warns about gaps on the days ahead. [Callbacks](#callbacks) offer open seats to members in waves, and an [emergency recall](#emergency-recall) calls off-duty members back to duty. All of them are free, part of Shifts.

**Left menu → Shifts** opens the [Shifts workspace](#shifts-workspace): one page with a row of tabs for the roster, the calendar, sign-ups, approvals and every other Shifts feature. Supervisors land on the **Board**, everyone else on **My schedule**. The **Settings** tab gathers static shifts, templates, staffing, rotations, labor rules, the department's shift rules and each member's own notification and sharing settings. Department-wide options are also under **Department Settings → Shifts**.

**Shifts** in the left menu is a group. It holds, in order, **Shifts** (the workspace), **Time off**, **Availability**, **Callbacks**, **Recall**, **Trade ledger**, **Rotations**, **Coverage look-ahead**, **Labor Rules** and **Dispatcher Desk**, each while its feature is on. Availability, Callbacks and Recall show to every member. Coverage look-ahead shows to members who can see some group's coverage, and Labor Rules to the members who manage or override labor rules and to department admins.

![Shifts](/img/web-app/shifts/index.png)

<AcademyVideo id="08-shifts" />

## Shifts workspace {#shifts-workspace}

The **Shifts workspace** is where everything about shifts happens. A row of tabs runs across the top of every Shifts page, so moving from the roster to sign-ups, time off or callbacks never leaves Shifts. A tab shows only while its feature is on and you may use it. The **Approvals** tab shows how many decisions are waiting for you.

**Start…** at the top of every Shifts page starts the common tasks from anywhere in the workspace: **New shift**, **New rotation**, **Request time off**, **Print roster** and **Start callback**, each shown only when its feature is on and you may use it.

| Tab | What it is | Who sees it |
|---|---|---|
| **Board** | The [roster board](#board): who works where, by day, group and seat. | Supervisors: department admins, members of a role chosen for shift creation, and group admins |
| **Calendar** | [Every shift day](#calendar) by month, week, day or list. | Everyone |
| **Sign-ups** | [Open shift days](#sign-ups-and-the-waitlist) to sign up for, with a waitlist. | Everyone |
| **My schedule** | [Your upcoming duty](#my-schedule), trades, time off and offers. | Everyone |
| **Approvals** | [Sign-ups, trades and time off](#approvals) waiting for your decision. | Members who approve sign-ups, trades or time off |
| **On duty** | [On Duty Now](dispatcher-desk#on-duty-page): who is on duty right now. | Everyone |
| **Shifts** | The shift definitions, with **Open in editor**, **New shift** and **New static shift**. | Everyone; changes need the shift rights |
| **Time off**, **Trades**, **Callbacks**, **Recall**, **Availability**, **Coverage** | [Time off](time-off.md), the [trade ledger](#trade-ledger), [callbacks](#callbacks), [emergency recall](#emergency-recall), [availability](#availability) and the [coverage look-ahead](#coverage-look-ahead). | As on each feature's own page |
| **Packs** | [Shift packs](shift-packs.md): activity points, response objectives and the ECC, EMS demand, EOC and deployment alert packs. | Members, when at least one pack is on; each pack shows to the members who may use it |
| **Dispatch desk** | The [Dispatcher Desk](dispatcher-desk). | Dispatchers, shift managers and department admins |
| **Shift logs**, **Time and pay**, **Labor analytics** | [Shift logs](workforce-pro/shift-logs.md), [time and pay](workforce-pro/time-and-pay.md) and [labor analytics](workforce-pro/labor-analytics.md). | With the [Workforce Pro add-on](workforce-pro/index.md); labor analytics to members who may see pay |
| **Settings** | The settings hub ([below](#settings-hub)). | Everyone; each card shows to the members who can use it |

The workspace is free, part of Shifts, and on for every department (feature flag `Shifts.Workspace`).

### Settings hub {#settings-hub}

**Settings** (*Shift settings*) collects the pages you set up once and come back to rarely, as cards in three groups:

| Group | Cards |
|---|---|
| **Scheduling** | **Static shifts** ([below](#static-shifts)); **Templates** ([below](#templates-copy-and-bulk-changes)) and **Staffing** ([Shift Staffing](#shift-staffing)) for supervisors; **Rotations** and **Labor rules** for the members who manage them |
| **Department rules** (department admins) | **Roster settings** ([below](#roster-settings)), **Staffing automation** ([staffing from the schedule](#set-staffing-from-the-schedule)) and **Notifications** ([notification settings](#notification-settings)) |
| **Your settings** (everyone) | **My notifications** ([below](#my-notifications)) and **Sharing** ([calendar feeds and roster links](#sharing-the-roster)) |

![Shift settings with the Scheduling, Department rules and Your settings cards](/img/web-app/shifts/workspace-settings.png)

### This day only or from this day on {#this-day-only-or-from-this-day-on}

On an **assigned** shift, every change to who is on asks how far it reaches:

- **This day only**: only that shift day changes. The member is added for the day, moved to another group for the day, or taken off the day; the shift's other days are left as they are.
- **From this day on**: the shift's **standing roster** changes from that day forward. Days before it keep the roster they had, so past rosters, staffing and hours never change. It needs the right to edit shifts, as editing a shift does.

The standing roster keeps its history: a member added from 1 March is on from 1 March, and a member taken off from 1 March stays on every day before it. Saving the standing roster in the [editor](#creating-shifts) changes it from today. Changes on a **sign-up** shift are always for the day only.

### Board {#board}

The **Board** (*Roster board*) is where supervisors build and change the roster. Pick **Day**, **Week**, **2 weeks** or **4 weeks**, move with **Previous**, **Today** and **Next**, and narrow it to one **Shift** or **Group**.

Each shift day shows its groups with the members on them, what each group has **Still needed** (role by role) and, when the shift has [positions](#positions), its seats. Badges on a member say more: **Pending** (a sign-up waiting for approval), **Trade**, **Off** (on approved time off; never the type), **Partial**, **Holdover** or **Early relief** (on for part of the day), **Certification** and **Conflict** warnings, **Acting** in a seat, **Not qualified** for a seat and **Hidden** (supervisors only). A day that has ended shows **Ended** and can no longer change; a day in progress shows **Running**.

The tiles above the board count **Filled / required**, **Open slots**, **Off**, **Warnings** and **Pending**. Choose a tile to show only those members; **Filled / required** shows everyone again.

**Changing the roster.** Drag a member from **Available members** (search by name, filter by role, or tick **Only members not on this day**) onto a group on a day, from one group to another, or onto a seat. Without a mouse, press Enter on a member to pick them up, use the arrow keys to choose where, and press Enter to place them; Escape cancels and Delete removes. Each change asks **This day only** or **From this day on** ([above](#this-day-only-or-from-this-day-on)); a seat is always set for the day only. When a [labor rule](#labor-rules) asks for a reason, the board shows the findings and asks for one. **Undo** takes back the last change. A group admin changes only their own groups.

**Table view** shows the same roster as a table (date, shift, group, member, status and what is still needed), **Print** prints it, and **Open day** opens a [day view](#day-view). The board refreshes itself when someone else changes the roster.

When static crews count as on duty ([Roster settings](#roster-settings)), the board also shows each static shift's units and crews. They change on the [static shift](#static-shifts), not on the board.

![Roster board, week view: the tiles above the board, Available members on the left and each shift's groups by day, with members on approved time off marked Off](/img/web-app/shifts/workspace-board.png)

### Calendar {#calendar}

The **Calendar** shows every shift day and static shift day by **Month**, **Week**, **Day** or **List**. Each day shows whether it is **Filled**, **Short** or **Open** and how many people are still needed, and your own days are marked **You**. Filter it by **Shift** or **Group**, or tick **Only my shifts**. Times are the department's local times whatever your device's time zone, and an overnight or 24-hour tour spans every day it covers. Choose a day to open it. **Subscribe to my shifts** adds your shifts to your own calendar app ([below](#subscribe-to-my-shifts)).

![Calendar, month view: the coverage strip above it and each shift day by shift, with short and open days marked and your own days outlined](/img/web-app/shifts/workspace-calendar.png)

### Sign-ups and the waitlist {#sign-ups-and-the-waitlist}

**Sign-ups** lists the open shift days in a date range (at most 62 days) with what each group still needs, role by role (*EMT: 1 needed*). Filter by group or role, tick **Only where I am eligible** (days that need a role you hold), or **Show my days**.

- **Sign up** puts you on the day. On a shift whose sign-ups need approval it waits (**Needs approval**) until a supervisor decides. **Withdraw** takes you off again and opens your place for someone else. Once a day has started, changes go through a supervisor.
- When a group is **Full**, **Join the waitlist**. When a place opens in that group on that day (someone withdraws or is taken off, or a request is denied), the first member on its waitlist, in the order they joined, is put on the day; on a shift that needs approval that sign-up then waits for approval like any other. **Leave the waitlist** takes you off it. Being on a waitlist is not a sign-up, never fills a need and is never traded.
- Before a sign-up is sent, Resgrid checks the [labor rules](#labor-rules) and shows any findings: a **Block** stops it (ask a supervisor), and a rule that needs a reason asks for one. A day that overlaps another shift day you are on is shown as a warning (*Overlapping shift*), even when no rule set is active, and you can still sign up.
- When **multi-group signup** is allowed in department settings, members can sign up under groups other than their own.

The **coverage strip** above the list shows each day of the range as filled, short or open, with your own days marked. Choose a day to jump to it.

![Sign-ups for two weeks with Show my days ticked: your own shift days, and a Weekend standby day that is short two people and needs approval, with Sign up](/img/web-app/shifts/workspace-signups.png)

### My schedule {#my-schedule}

**My schedule** lists your next **14**, **30** or **60** days: your shift days and static shift days with your state (**On duty**, **Waiting for approval**, **On the waitlist**, **Denied** or **Off**), trades (offered by you or asked of you, and whether they are open, waiting for approval or traded), [time off](time-off.md), [callback offers](#callbacks) with the time to answer by, and your hours on shift. A tour that started on an earlier day and is still running is listed too. Its buttons are **Find open shifts**, **Request time off**, **Subscribe to my shifts** and **My shift notifications**. If one part cannot be read, the page says so and still shows the rest.

- **Removed or refused** lists the shift days from the past week to 90 days ahead that a supervisor took you off (**Removed**) or turned your request down (**Refused**), with the group and the supervisor's note. A day you are back on is not listed.
- **History** shows the days you worked or were off on leave, newest first, 30 days at a time with your hours on shift. **Show older days** goes back a further 30 days, up to a year.

![My schedule for the next 30 days: 84 hours on shift, the shift days marked On duty, a vacation waiting for approval, and a refused sign-up with the supervisor's note under Removed or refused](/img/web-app/shifts/workspace-my-schedule.png)

### Approvals {#approvals}

**Approvals** collects what is waiting for your decision: **Sign-ups**, **Trades** and **Time off**, with a count for each. Each row shows the member, the shift or type, when, and how long it has waited. **Approve** and **Deny** take an optional note; approving a sign-up or a trade first shows its [labor rule](#labor-rules) findings. Time off is decided under the [time off](time-off.md) rules, and the page says when a decision could not be made.

![Approvals with All, Sign-ups, Trades and Time off counts: a vacation request and two Weekend standby sign-ups, each with Approve and Deny](/img/web-app/shifts/workspace-approvals.png)

### Day view {#day-view}

Choosing a day on the board, the calendar or a sign-up opens its **day view**: a timeline of who is on duty across the day, the members on the roster by group and seat with their hours, and **Needs remaining** (*Every need is filled*, or how many people and required seats are still open). Supervisors **Add a member** to a group and **Remove** members, with the same [This day only / From this day on](#this-day-only-or-from-this-day-on) choice, and can save the day's roster as a [template](#templates). Times are in the department's time zone.

- **Warnings** on a member's row (shown to supervisors and to that member): a certification required for a role they fill that is missing or lapsed, and anything else they are on at the same time (another shift, a deployment, a calendar item they signed up for or must attend, or a class they are enrolled in). Warnings never take anyone off the roster.
- A **Hidden** badge (supervisors only) marks members hidden from personnel lists; they still count as on duty.
- Members who were deleted or disabled are not listed. If the roster cannot be read, the page says so instead of showing an empty day.
- **Sign-ups, trades and dispatchers** below the roster: your own status for the day with **Sign up**, **Withdraw** and **Request trade**; sign-ups waiting for approval, which supervisors approve or deny with a note; the day's [dispatchers](#dispatchers-on-duty); and trades waiting for review. **Tools for this day** links to the day's seats, segments, **Open vacancy** and staffing, as your rights allow.

![Day view of a running Station 1 day crew day: the timeline, the Station 1 roster with Every need is filled, Add a member, Your Status, Tools for this day and Save this day as a template](/img/web-app/shifts/workspace-day.png)

## Creating and editing shifts {#creating-shifts}

**New shift** (at the top of the **Shifts** tab, or from a [template](#templates)) and **Open in editor** open the **shift editor**: name, times, groups and needs, standing roster, seats and days on one page. Creating needs the `Shift_Create` policy and changing a shift `Shift_Update`.

![Shift editor for Station 1 day crew: basics, times with Also apply the new times to days that have already started, type, groups and role needs, the standing roster, seats and the days calendar with started days locked](/img/web-app/shifts/workspace-editor.png)

| Section | Field | Description |
|---|---|---|
| **Basics** | **Name** | Display name |
| | **Code** | A short label shown on calendars and boards |
| | **Color** | The shift's color on calendars and boards. The editor warns when text on it would be hard to read |
| **Times** | **Starts at** | Start time, in the department's time zone |
| | **Length (hours)** and **minutes** | How long each day runs, up to 336 hours, so 48 and 72-hour tours work. The editor shows when the day ends (*the next day*, *after 2 days*) |
| **Type** | **Assigned (standing roster)** or **Sign-up** | Assigned shifts have a standing roster; on sign-up shifts members sign up for open places. The type is set when the shift is created. A member who may create only sign-up shifts sees *You can create sign-up shifts only* |
| | **Sign-ups need approval** | A supervisor approves each sign-up |
| **Groups and role needs** | | The groups (stations) the shift runs in and, per group, the roles needed and how many are **Required**. A group admin picks only groups they supervise |
| **Standing roster** | | Assigned shifts: the members on every day of the shift, by group. A save changes it from today and keeps its [history](#this-day-only-or-from-this-day-on) |
| **Seats** | | The [positions](#positions) to fill on each day: name, group (or the whole shift), the role needed, a unit, the minimum and whether the seat is required. Needs [rotations](#rotations) |
| **Days** | | The dates the shift runs, picked on a month calendar. Days that have started are locked. Removing days asks first and cancels the sign-ups on them, and leaving no upcoming day asks again. At most 400 days in one save |

**Save shift** reports how many days were added, removed and kept. **Dispatch and automation**, at the top of the editor and on each shift's row on the **Shifts** tab, opens the shift's other settings: [Dispatchers on duty](#dispatchers-on-duty) and whether the shift [sets staffing from the schedule](#set-staffing-from-the-schedule).

Changing the start time or length moves every shift day that has not started yet. Days that already started keep the times they ran on, so past rosters, staffing and hours stay as they were, unless you tick **Also apply the new times to days that have already started**. Every time change is recorded in the audit log (**Shift Times Changed**).

Each shift day's start and end are worked out in the department's time zone, so a 24-hour tour over the spring clock change runs 23 hours and one over the fall change runs 25.

Events: `ShiftCreatedEvent` when a shift is created; `ShiftUpdatedEvent` only when the name, code, color, approval setting, times or standing roster changed; `ShiftDaysAddedEvent` only when the dates changed. A save that changes nothing sends no notice.

### Deleting a shift

**Delete** on the shift's row on the **Shifts** tab (`Shift_Delete` policy) removes the shift after checking that it belongs to your department. Its dispatch roster, desk settings and future breaks go with it.

## Static shifts {#static-shifts}

A **static shift** (also called a *workshift*) schedules **units** rather than people. It covers one continuous period, for example a platoon's tours for a month, and lists the units that work it. Its crew is whoever is in each unit's roles, so it has no roster of its own. Static shifts are the *each shift* anchor for [checklist schedules](checklists) and [recurring tasks](workforce-pro/tasks.md#recurring-tasks), and by default their crews count as on duty ([Roster settings](#roster-settings)).

**Settings → Static shifts** lists them (name, times and units) with **Edit** and **Delete**, and shows **Crews this week**: each static shift day with its units and the members crewing them. **New static shift** is at the top of the **Shifts** tab. Crews are read-only there: change the units on the static shift, or who holds each unit's roles.

![Static shifts with A platoon units (Engine 3 and Medic 7) and Crews this week](/img/web-app/shifts/workspace-static-shifts.png)

| Field | Required | Description |
|-------|----------|-------------|
| Name | Yes | The static shift's name |
| Start Time | Yes | Start, in department time |
| End Time | Yes | End, in department time |
| Units Assigned | No | The units that work it |

- **Rights:** creating needs `Shift_Create`, editing `Shift_Update` and deleting `Shift_Delete`. Deleting asks for confirmation. Every change is audited with the IP address and user agent.
- **Days:** a static shift's days are its period cut into 24-hour pieces from the start time (the last day ends at the end time), in department time. A day's page shows the static shift, the department's units and the people on them.
- **Staffing:** each day is staffed automatically by the current crew of every unit on it. To record who actually crewed a day, a department-wide supervisor opens [Staffing](#shift-staffing), chooses **Static Shift**, the static shift and the day, adjusts the people under each unit and chooses **Approve Staffing**; **Revert to Automatic** goes back to the unit crews.
- **Hours:** each person on a static shift day counts for that day's hours in the [On-Shift Hours report](/web-app/reports/#on-shift-hours-report) (a 07:00–19:00 three-day static shift gives two 24-hour days and a 12-hour last day), for the unit's station when a group report is run.
- **On duty:** with **Count static (unit) shift crews as on duty** on in [Roster settings](#roster-settings) (the default), crews show on the board and on-duty lists and are paged by shift-based dispatch. **Include static (unit) shift crews** in [staffing automation](#set-staffing-from-the-schedule) sets their staffing at the start and end.
- **Elsewhere:** static shift days show on the [calendar](#calendar) and in crew members' [My schedule](#my-schedule).

Examples: A, B and C platoon static shifts as the *each shift* anchor for checklist schedules and shift-based dispatch (career fire); 12-hour day and night static shifts (EMS); site shift patterns per client (security).

## Templates, copy and bulk changes {#templates-copy-and-bulk-changes}

Supervisors reuse rosters instead of building them again. Each of these shows **what will change** first and changes nothing until you confirm. Each runs the same checks as a single change: your own groups only, no days that have ended, the [labor rules](#labor-rules) (with a reason when a rule asks for one), and a warning, never a block, when a member holds none of a group's roles.

### Templates {#templates}

**Settings → Templates** lists the department's templates with their kind, shift, entries and when they were last changed. There are two kinds:

- **Day roster**: who is on a shift day, by group. Save one from a [day view](#day-view) (*Save this day as a template*), for the whole day or one group.
- **Shift definition**: a shift's times, color, code, type, approval setting, groups and role needs, and seats, without dates or people. **Save a shift as a template** on the Templates page saves one, and **New shift from this template** creates a shift from it, with the name and days you give, and opens it in the [editor](#creating-shifts).

**Apply** a day roster template to a shift:

| Field | What it does |
|---|---|
| **First day** and **Number of days** | The days to fill. |
| **Scope** | **These days only** puts members on those shift days. **From the first day on (standing roster)** changes the shift's standing roster from the first day, like [From this day on](#this-day-only-or-from-this-day-on). |
| **Mode** | **Add to the roster already there**, or **Replace the roster** (members not in the template are taken off). |
| **Reason** | Needed only when a labor rule asks for one. |

**Preview** lists each day, member and change (**Add**, **Remove** or **Move**) with its result: **Will apply**, **No change**, **Skipped** (for example the member has left the department, or the day has ended) or **Blocked** (a labor rule). **Apply these changes** applies the rows marked *Will apply* and reports how many members were added, removed and moved. Deleting a template never changes rosters already filled from it.

![Templates with a shift definition and a day roster template, Apply and New shift from this template, and Save a shift as a template](/img/web-app/shifts/workspace-templates.png)

### Copy a day or a week

On the **Board**, the **Roster changes** buttons (supervisors) hold **Copy day**, **Copy week**, **Bulk change** and **Apply template**. **Copy day** and **Copy week** copy a shift's roster for one day or one week (up to 14 days) to a later start date, on the same shift or another one, for every group or one group, adding to the roster there or replacing it.

### Bulk changes

**Bulk change** (*Bulk roster change*) adds, moves or removes members across many days at once, on those days only or from the first day on: up to 62 dates and 500 changes in one go. A move names the group to move from and the group to move to.

Every copy, bulk change and template applied from the board shows the same **Preview** first, with conflicts and [labor rule](#labor-rules) findings, and asks for a reason when a rule needs one. On a **sign-up** shift only **This day only** is offered.

Templates, copies and bulk changes are recorded in the audit log (**Shift Template Changed**, **Shift Bulk Change Applied**) with the counts, scope, mode and dates, never member names. Every shift day they change sends the usual [shift notifications](#shift-notifications).

## Shift notifications {#shift-notifications}

Shift notices tell members about changes that affect them: a new or changed shift, being added to or taken off a day, a decision on their sign-up, trades, requests waiting for their approval, and a reminder before a day they work. They go out by push, email and text message through each member's own notification options. A push opens the shift day in the [Responder app](../apps/responder.md).

| Notice | Who gets it |
|---|---|
| New shift | Members of the shift's groups and its standing roster, never the whole department. A shift with no groups and nobody on its roster announces nothing. |
| Shift changed, days added | The standing roster and members with a sign-up (pending, approved, assigned or on the waitlist) on a day from today on. A save that changes nothing sends nothing. |
| Added to or taken off a day | The member, never the supervisor who made the change. |
| Sign-up decision | The member. |
| Trade requested, proposed, rejected, filled or approved | The members in the trade. |
| Sign-up or trade waiting for approval | Department admins, the group's admins and members of the **Approver roles**, never the member who asked. |
| Reminder before a day starts | Members working the day, and the dispatchers on its dispatch roster. |

**Urgent changes.** A change to whether a member works a day that starts within the next 24 hours (added, taken off, a trade filled or approved, a sign-up decided) is **urgent**. It is sent at once, even in quiet hours, to members who turned that kind of notice off or chose the digest.

Notices held for quiet hours or a digest go out within 5 minutes of their time. A held notice older than 7 days is dropped.

### Notification settings {#notification-settings}

**Settings → Notifications** (department admins) sets how shift notices reach members. Changes are recorded in the audit log (**Shift Notification Policy Changed**).

| Setting | Default | What it does |
|---|---|---|
| **Members may choose a daily digest** | On | Members who choose it get non-urgent notices (shift changes, assignments more than 24 hours ahead, sign-up decisions and trades) as one notice a day. |
| **Digest time** | 18:00 | The department's local time the digest is sent. |
| **Quiet hours** (**From**, **Until**) | Off (22:00 to 07:00 when on) | Non-urgent notices wait until quiet hours end. |
| **Send shift notices whatever the member's staffing level** | Off | Members whose staffing level would otherwise stop notifications (for example *Unavailable*) still get shift notices. Disabled and deleted members never do. |
| **Approver roles** | None | Members of these roles also get sign-up and trade approval requests, as well as department and group admins. |
| **Send a reminder before each shift day** | On | Members working the day get a reminder before it starts. The 24-hour reminder follows this setting too. |
| **Reminder lead time (minutes)** | 60 | When the reminder is sent and the **Shift day starting** [workflow trigger](workflows.md#trigger-event-types) fires: 0 (at the start) to 1440. |

![Shift notification settings: digest, quiet hours, staffing level, approver roles and reminders](/img/web-app/shifts/notification-settings.png)

### My notifications {#my-notifications}

**Settings → My notifications** (every member; also **My shift notifications** on My schedule) chooses which shift notices you get: **Shift changes**, **Assignments**, **Sign-up decisions**, **Trades**, **Approval requests** and **Reminders**. When the department allows it, **Send non-urgent notices as one daily digest** collects shift changes, assignments more than 24 hours ahead, sign-up decisions and trades into one notice a day. Urgent changes are always sent. When the department sends no reminders, the page says so.

![My shift notifications with the notice kinds to receive and the daily digest choice](/img/web-app/shifts/my-notifications.png)

## Sharing the roster {#sharing-the-roster}

**Settings → Sharing** puts the roster where people already look: their own calendar app, a web page, a screen on the station wall, paper, a spreadsheet or another department. Shared views never show contact details, notes or why someone is off, and members hidden from personnel lists are counted but never named.

### Subscribe to my shifts {#subscribe-to-my-shifts}

Every member can make a calendar link for their own shifts and add it to Google Calendar, Outlook or Apple Calendar (**Subscribe to my shifts**, also on the Calendar and My schedule). The calendar app reads the link by itself, so sign-ups, trades and assignments show up without anyone doing anything; a calendar app can take up to 15 minutes to see a change. Days waiting for approval show as tentative and a traded day says so.

The link is shown **only once**, when it is made. If it is lost or someone else has it, **Make a new link**: the old one stops working at once. **Turn off** stops it for good. A member's link also stops working when they leave the department.

### Department feeds, live roster links and station displays

Members allowed to **Share shift rosters** ([permission 152](../configuration/permissions.md#shifts); department admins when no rule is saved) make these on the same page:

| Kind | What it is | Choices |
|---|---|---|
| **Department calendar feed** | A calendar of shift days for some groups or the whole department, with who is on duty (or only how many) and the open positions. | Name, groups, shifts, **Show names**, **Include static (unit) crews**. Never expires; turn it off to stop it. |
| **Live roster link** | A web page anyone with the link can open: who is on duty and the open positions, refreshed every 5 minutes. | Name, groups, shifts, **Days ahead**, **Show names**, **Include static (unit) crews**, **Show a map of each station**, **Expires after (days)**: 1 to 365, 90 by default. |
| **Station display** | A full-screen page for a screen on a station wall: the shift on now and the next one, who is on and the open positions. It refreshes itself every minute. | Name, **Station (group)**, **Show names**, **Include static (unit) crews**. Never expires; turn it off to stop it. |

- Each link is shown once, when it is made (**Copy the link now**). Anyone who has it can open it, so make a new one or turn it off if it gets out.
- The list shows what each link shows, when it was made, when it expires, when it was last opened, its views over the last 30 days and its status (**On**, **Turned off** or **Expired**), with **New link** and **Turn off**.
- With **Group only** on the permission, a member shares only their own group and the groups they administer, and must pick them.
- Making, replacing and turning off links is recorded in the audit log (**Shift Calendar Feed Token Changed**, **Roster Share Link Created**, **Roster Share Link Revoked**, **Station Display Changed**). The audit never holds the link itself.

![Sharing: your shift calendar link, department calendar feeds, live roster links with views and status, and station displays](/img/web-app/shifts/sharing.png)

![A live roster link opened in a browser: each day's shifts with who is on duty, the shifts on now marked On now](/img/web-app/shifts/live-roster-page.png)

Calendar feeds work only while calendar feeds are turned on for the Resgrid installation; live roster links and station displays need the Shifts workspace.

### Print, PDF and Excel

- **Day roster** (a tab on the Sharing page): pick a **Date** and, if you like, a **Group**, then **Print** or **Download PDF** (Letter for English, A4 otherwise). It lists each shift, group, member, roles and time, and the open positions. The printout is for internal use, so it names hidden members.
- **Print** on the [Board](#board) prints the board as shown.
- The [On-Shift Hours report](/web-app/reports/#on-shift-hours-report) has **Download Excel**.

### Department Links

A [department link](department-links.md#shift-roster) can share your shift roster with the linked department: tick **Shift roster** in the link's sharing settings. The other department then has **View roster** on the link: who is on duty, their groups and roles, and the open positions for the next 7 days. Names only, never contact details.

## Dispatchers on duty

Shifts can also schedule your **dispatchers**. Tick **This shift takes dispatchers** in the shift's **Dispatchers on duty** section (**Dispatch and automation** in the [editor](#creating-shifts) or on the shift's row on the **Shifts** tab) to give it a dispatch roster beside the responders, or make it a **Dispatch-only shift** for a dispatch center's A, B and C shifts. The section also sets how many dispatchers the shift needs, the minimum who must stay available, who is **Desk supervisor**, and the shift's break plan.

Each shift day then shows a **Dispatchers on duty** box: who is dispatching and when, **Sign up as dispatcher** on Sign-up shifts (with approval when the shift requires it), **Add a dispatcher to this day** for shift managers, and a **Break planner** button. The **On Duty Now** page lists the dispatchers on the desk with their state, break and work.

Dispatchers on duty who sign in to the [Dispatch app](../apps/dispatch#dispatcher-desk) get pending and scheduled calls, texts and phone calls offered to them, plan and take breaks, and see the team's coverage on one timeline. Offers need routing turned on first: an administrator ticks **Route work to on-duty dispatchers** and picks the kinds of work under **Send to the desk** on **Shifts → Dispatcher Desk → Dispatcher Desk Settings**. Until then a roster can be kept and dispatchers can sign in and take breaks, but nothing is offered to them. When the desk is available to you, the workspace has a **Dispatch desk** tab and **Shifts** in the left menu becomes a group with **Shifts** and **Dispatcher Desk**; **Dispatcher Breaks**, **Dispatcher Activity** and (administrators) **Dispatcher Desk Settings** are buttons at the top of the Dispatcher Desk board. Everything about it is on [Dispatcher Desk](dispatcher-desk#dispatchers-on-duty).

![The shift's Dispatchers on duty section under Dispatch and automation: This shift takes dispatchers, dispatchers needed, minimum on desk, the break plan and the dispatch roster with On roster and Desk supervisor](/img/web-app/dispatcher-desk/shift-dispatchers.png)

## Shift Trades

The trade system enables personnel to swap shifts:

### Trade Workflow

```
1. Request Trade → 2. Other User Processes → 3. Propose Days → 4. Accept/Reject → 5. Complete
```

### 1. Request Trade
**Action:** `RequestTrade`
- Select a shift signup to trade
- Choose target personnel
- Fires `ShiftTradeRequestedEvent`

### 2. Process Trade
**Action:** `ProcessTrade`
- View trade request details
- Propose alternate shift days
- Fires `ShiftTradeProposedEvent`

### 3. Reject Trade
**Action:** `RejectTrade`
- Provide a rejection reason
- Fires `ShiftTradeRejectedEvent`

### 4. Finish Trade
**Action:** `FinishTrade`
- Complete the trade by selecting a user or target signup
- Fires `ShiftTradeFilledEvent`

### Approving a trade
Trades waiting for an approver are on the workspace's [Approvals](#approvals) tab. When a trade waits for an approver, the approver's **Approve** (web or app) is recorded as a [level 1 signature](./signatures/index.md#signature-levels) bound to the trade: who trades out, who takes the day, which signups and day, and when it was asked. The approver rules and the labor rule check run first; if the approval then cannot be recorded, the signature is voided. A denial is not signed.

## Trade ledger

When a trade is finished, Resgrid records who worked for whom on **Shifts → Trade ledger**: the shift, the date, the hours and, when your department sets a repayment window, the date the hours are due back. The trade ledger is free, part of Shifts, and on for every department (feature flag `Shifts.TradeLedger`).

:::info The ledger is informational
Under the US Fair Labor Standards Act (29 USC 207(p)(3)), time traded between public-agency employees does not have to be paid back. The ledger shows the balance between members so your department can follow its own rules. Resgrid calculates; your department confirms. This is not legal advice: confirm how traded time is treated under the laws of your jurisdiction and your labor agreements.
:::

- **What is recorded**: one row per side of a finished trade (a swap records both directions). Rows are never changed or deleted; a correction is a new row. When a trade changes after it was recorded (another member takes the shift, or the trade is gone), the earlier row is reversed and the new side recorded.
- **Paying back**: hours owed are paid back when the other member works for you in a later trade; the oldest hours between the two members are settled first. A member who is owed hours can **forgive** them, all or part.
- **States**: *Owed*, *Overdue* (past the due date), *Partly repaid*, *Repaid* and *Forgiven*.
- **My ledger**: every member sees their balance with each member they traded with, their open hours and the history.
- **Department**: members with **Manage trade ledger** (146) see every member's totals and open hours, forgive on a member's behalf, and record an **adjustment** (hours owed between two members, with a reason: correction, duplicate, paid out, agreement, carried over or other) or reverse one. Each is audited as *Shift Trade Ledger Adjusted*. With **Group only**, they see and act for members of their own group only.
- **Rules** (department admins): whether a trade waits for an approver (the shift's own setting, every trade, or when the requester would owe more than a number of hours), how many open trade requests a member may have, the most hours a member may owe before asking for another trade, how many hours before the shift a trade must be asked for, the repayment window in days, and whether to notify when hours are overdue. Empty fields mean no limit. Changes are audited as *Shift Trade Rules Changed*.
- **Overdue**: the worker checks the ledger every hour. Hours past their due date show as *Overdue* and, with the notice on, raise the **Shift trade payback overdue** workflow trigger (337) once per debt.
- **On the roster**: the member who works the shift is on the roster and in the On-Shift Hours report, marked as working for the scheduled member.
- **Timecards**: with Workforce Pro time and pay, see [Traded shifts](workforce-pro/time-and-pay.md#traded-shifts).

## Shift Staffing

Shift Staffing is where a supervisor records **who actually worked** each shift day. Every shift day is staffed **automatically** from the shift itself until a supervisor **approves** its staffing here; the approved staffing then replaces the automatic one for that day, and the [On-Shift Hours report](/web-app/reports/#on-shift-hours-report) shows which hours come from each.

**Settings → Staffing** in the Shifts workspace, or **Shift Staffing** at the top of a shift day's page (that opens the editor on the day). Department admins and department-wide shift managers see every shift and static shift; a group admin sees the shifts with one of their groups and staffs only those groups' slots.

![Shift staffing](/img/web-app/shifts/shift-staffing.png)

### Staffing by Day

The list at the top shows every shift day and [static shift](#static-shifts) day in a date range (past days included, up to 62 days at a time), with its type, time, hours, the number of people staffing it and whether its staffing is **Automatic** or **Approved** (with who approved it and when). An approved day also shows how it differs from the shift: *+2 / -0* means two people on the approved staffing are not on the shift's roster and nobody on the roster was left off. Filter it by shift type, and choose **Select** on a row to open that day below.

### Automatic staffing

| Shift type | Automatic staffing is |
|---|---|
| **Assigned** | The shift's standing roster, less anyone taken off that day, plus anyone a supervisor added for the day or who took the slot in a completed trade. |
| **Signup** | Everyone signed up for the day (a signup still waiting for approval does not count), plus supervisor additions and trades. |
| **Static shift** | The current crew of each of the static shift's units (the people in its unit roles). |

Automatic staffing always reflects the shift as it is set up now, so changing a standing roster or a unit crew also changes the automatic staffing of past days. Approve the days you need recorded exactly.

![A past day still staffed automatically](/img/web-app/shifts/shift-staffing-automatic.png)

### Setting the staffing

1. Choose the **Shift Type** (assigned or signup shift, or a static shift — static shifts are for department-wide supervisors), the shift and the day. Past days can be picked.
2. **Current Staffing** shows the day's time, whether it is in progress or over, how it is staffed now, who the shift itself puts on the day and, for an approved day, who approved it, the note and the differences from the shift.
3. Change the people in each picker. Shifts have one picker per group plus *Non-group personnel*; a static shift has one picker per unit, starting from the unit's current crew. A group another supervisor runs is shown but kept as it is.
4. Choose **Approve Staffing**.

What approving does depends on the day:

- **The day has not ended:** the day's roster follows the approved staffing. People added are put on the day (a pending signup is approved), and people you remove from the pickers are taken off the day. Someone who joined the roster after the staffing was last approved is never taken off without being shown.
- **The day is over:** the roster is not changed; the approved staffing records who worked it.

**Revert to Automatic** removes the approved staffing of the day so it is staffed automatically again (it needs the whole shift, so a group admin of only some of its groups cannot). The roster is left as it is.

![Static shift staffing by unit](/img/web-app/shifts/shift-staffing-static.png)

## Set staffing from the schedule

**Settings → Staffing automation** in the Shifts workspace sets each member's staffing from the shift schedule, so nobody has to change it in the app. When a shift day a member is on starts, their staffing is set to the start staffing (for example *On Shift*); when it ends, it is set to the end staffing (for example *Off Duty* or *Unavailable*). Only department admins can open the page.

Who counts as on a shift day is the same roster the rest of Shifts uses: the standing roster of an assigned shift, approved sign-ups, supervisor additions and completed trades. A sign-up still waiting for approval does not count. Deleted, disabled and hidden members are skipped. [Static shift](#static-shifts) crews are covered when **Include static (unit) shift crews** is ticked.

### Settings

![Staffing Automation settings](/img/web-app/shifts/staffing-automation-settings.png)


| Setting | What it does |
|---|---|
| **Set members' staffing from the shift schedule** | Turns it on. Off by default. |
| **Shifts** | *Every shift*, or *Only the shifts ticked below*. With chosen shifts, **New Shift** and **Edit Shift** also show a checkbox for the shift. |
| **Include static (unit) shift crews** | Members of every static shift's crew get the same start and end changes as shift days. The shift choice above applies to scheduled shifts only; ticking this alone covers static crews only. |
| **When a shift day starts** / **When a shift day ends** | The staffing to set. A *staffing meaning* (On Shift, Off Duty, Unavailable...) follows your staffing levels if you rename or replace them; a specific level is used as is. A choice that matches none of your levels sets nothing, and the page warns you. |
| **Minutes before the start** / **Minutes after the end** | Set the start staffing early or the end staffing late, 0 to 120 minutes. |
| **Never override at a shift's start** | Staffing meanings a member set themselves that are left as they are, at the start and at the end, for example *Unavailable* when they are sick. On first use the page ticks *Unavailable*. |
| **Wait for members still on a call** | While a member's status (set during the shift) puts them on a call (*Responding*, *Dispatched*, *En Route*, *On Scene*, *Transporting* and the like), the end staffing waits until the status changes or the wait runs out (1 to 720 minutes; 240 is suggested). |

### How the changes behave

- Changes are written within 5 minutes of the due time. They do not send the member or supervisors a notification; screens and the apps update as usual, and the staffing history shows the note *Shift start: A Shift* or *Shift end: A Shift*.
- A member already at the target is left alone. A member who changed their staffing after a change was due keeps their choice.
- Back-to-back and overlapping shift days never flap: the end is skipped when another shift day the member is on covers it, or starts within 30 minutes after it (or within the start lead, if that is longer). A 24-hour crew on consecutive days stays on duty from the first day's start to the last day's end.
- Turning it on during a shift day starts that day's members on the next pass, except a member who changed their staffing after the day started.
- A member taken off a running shift day, or a day deleted while it runs, gets the end staffing on the next pass.
- Turning the automation off, or taking a shift out of the chosen shifts, closes its running days without an end change.

:::caution
**Department Staffing Reset** and members' **Staffing Schedules** also change staffing. A nightly reset to *Unavailable* makes every shift start leave staffing as it is. The page warns when either is active; turn the reset off or check the **History** tab.
:::

### Preview and History

**Preview** lists the changes due in the next 24 hours: member, shift, start or end, the staffing it sets and what is expected to happen, worked out from each member's staffing and status now. Each change it expects is carried into the ones after it, so tonight's end makes tomorrow's start a change again. A member on a call now shows *Will wait (on a call now)* at the end.

![Staffing Automation preview](/img/web-app/shifts/staffing-automation-preview.png)

**History** lists the last 7 days of shift days, with what was set or left as is at the start and the end, and why. Filter it by member or shift.

![Staffing Automation history](/img/web-app/shifts/staffing-automation-history.png)

## Time off

Members ask for time off against their shifts on **Shifts → Time off** (also **Request time off** in the workspace's **Start…** menu and on **My schedule**), and their supervisors, or the department's approval chain, approve or deny it. Time off is free, part of Shifts.

- **Request**: pick a type (Vacation, Sick and Personal to start), whole days or part of a day, review what it takes (rostered hours, shift days, places left under the limits) and send it. Some requests are approved at once: a type that needs no approval, or a request at or under the policy's auto-approve hours.
- **Decide**: the member's policy approvers (department admins, the admins of the member's group where the policy allows, and the policy's approver roles) or the approval chain. Members holding the **Approve time off** permission (142) can decide outside either, which is audited. A supervisor can record a sick call for a member; it is approved at once and skips notice and blackouts.
- **On the roster**: a member on approved time off stays on the shift day marked **Off**. They are not on duty, do not fill the day's needs, are left out of shift-based dispatch and automatic staffing, and staffing automation skips them. Everyone except the member, their approvers and Approve time off holders sees only **Off**, never the type or reason.
- **Rules**: department admins set the types (approval, notice, reason, document, part days, limits, training pause, staffing at the start and end) and the policies for the department or per group (who approves, escalation, how many may be off per day or per shift day, how far ahead, how long, auto-approve, how long members may cancel) with blackout dates.

Everything about it is on [Time off](time-off.md).

## Rotations

**Shifts → Rotations** generates shift days from a repeating pattern, so a shift follows one crew without anyone entering its days by hand. Rotations are free, part of Shifts, and on for every department (feature flag `Shifts.Rotations`). Members see which crews are on duty, the shifts on a rotation and each day's seats; members with **Manage rotations** (147) change them (department admins by default).

### Patterns and presets

A pattern is a cycle of days, the crew labels (A, B, C…) and, for each crew, a code for each day of the cycle: `W` or `D` for a day tour, `N` for a night tour, any short code you use, and `O` or `-` for off. Start from a preset and change anything after:

| Preset | Cycle | Crews | Typical use |
|--------|-------|-------|-------------|
| 24/48 | 3 days | A, B, C | Career fire, 24 hours on and 48 off |
| 24/72 | 4 days | A–D | Fire, 24 on and 72 off |
| 48/96 | 6 days | A, B, C | Fire, two 24-hour tours then four days off |
| California swing | 9 days | A, B, C | Fire, on-off-on-off-on then four off |
| 24/48 with Kelly days | 3 days | A, B, C | 24/48 with a relief day every seventh tour (set the relief rule on each shift) |
| Pitman 2-2-3 | 14 days | A–D (D and N) | 911 and dispatch centres, 12-hour days and nights |
| DuPont | 28 days | A–D (D and N) | Industrial emergency response teams, 12-hour tours with a seven-day break |
| 4 on, 4 off | 8 days | A–D (D and N) | 12-hour days or nights |
| 5 on, 2 off | 7 days | A | Weekday staff |

**Check** draws one cycle as a grid and highlights cycle days no crew works (expected for 5-2, a gap for round-the-clock cover). Saving a pattern that shifts follow re-applies them from tomorrow; days already worked never change. Changes are audited as *Rotation Pattern Changed*.

### A shift's rotation

Each shift follows **one crew** of a pattern: create one shift per crew (an *A Shift*, a *B Shift*…). On the shift's **Rotation** page choose the pattern, the crew, the code (only for patterns with day and night codes) and the **anchor date**, the date that is day 1 of the cycle. **Preview** lists the days that would be added, removed and kept; **Apply** writes them.

- Days are generated up to **Days ahead** (400 by default, up to 800) and extended every night by worker 104. Past days are never rewritten.
- With **Remove future days the pattern no longer works**, days the new pattern does not work are removed, except days someone has signed up for, which are kept and listed.
- **Stop rotation** stops generating days; the days already generated stay.
- Applying is audited as *Shift Rotation Applied* and raises the **Rotation days generated** workflow trigger (338); a changed pattern raises **Rotation pattern changed** (339).

### Day exceptions

On the shift's Rotation page add a **Skip** (no tour that day), a **Holiday** (no tour, marked as a holiday) or a **Move** (the tour moves to another date), for today or later. The rotation is re-applied at once.

### Relief (Kelly) days

A relief rule gives each member of the shift one tour off every *N*th tour (for example 7). Give each member a **relief group** from 1 to *N*; members in different groups take their relief on different tours, so the crew is short at most one group per tour. Relief days are written ahead with the shift's days and show as time off on the roster (they do not pause training requirements), are listed under **Relief days ahead** on the shift's Rotation page, and can be cancelled one by one before they start. A skipped tour gives no relief; a moved tour moves its relief with it. Stopping a rule cancels its relief days after today.

### Relief days as time off {#relief-days-as-time-off}

A relief rule can name a **time-off type**, usually one with the category *Relief/Kelly* (for example *Kelly day*, made under **Shifts → Time off → Time-off types**). While [time off](time-off.md) is on (`Shifts.TimeOff`), each of the rule's relief days is then written as **approved time off** of that type:

- It is approved as it is written. No approval, notice, blackout dates or limits apply, and its history shows that the relief rule granted it.
- It is the member's leave for that day, like any approved time off. **Employees off**, [timecards](workforce-pro/time-and-pay.md), the staffing the type sets when it starts and ends, and the member's personal data export all include it.
- It changes only from **Shifts → Rotations**: cancel the relief day, or change or stop the rule. On the Time off pages, cancel, end early, approve or deny and attach are refused for it.
- Changing the rule's time-off type writes its future relief days again with the new type.

Without a type, or while time off is off, relief days are plain relief leave as before: the member is off the roster that day, but no time off request is written.

### Positions

A shift's **Positions** are the seats each of its days must fill: a name, a role (or any role for a minimum complement), optionally one of the shift's groups and a unit, a minimum count, whether the seat is required and active hours (blank for the whole day). Active hours count from the start of the shift day, so 00:00 is the shift's start time, and a window can wrap (19:00 to 07:00). The day page's **Seats** button shows who sits where:

- Members holding the role sit first, then members whose role can fill it under **Role coverage**. The scarcest seats are filled first and each member sits once.
- A seat filled through an acting link shows **Acting** and its pay code.
- **If not qualified**: *Warn* seats a member whose certification for the role lapsed and flags it; *Block* keeps them out. The department's [roster setting](#roster-settings) *Block* makes every seat Block and *Off* skips the check.
- Empty required seats show as short.

### Role coverage

**Shifts → Rotations → Role coverage** (department-wide managers) sets which role can fill another role's seat, for example *Lieutenant can fill Captain (acting, pay code ACT-CPT)* and *Engineer can fill Lieutenant (acting)*. Coverage chains: an engineer can then act as captain. Changes are audited as *Role Coverage Changed*.

### Seat suggestions and overrides {#seat-suggestions-and-overrides}

A shift day's **Seats** page also helps fill what is short:

- **Suggestions.** Each short seat that is within its hours lists up to five **Move up** and five **Backfill** suggestions. They are suggestions only: nothing is assigned until you change the day yourself or start a [callback](#callbacks).
  - *Move up*: a member on duty in another seat who can fill the short one, through their role or [role coverage](#role-coverage) (an acting move shows **Acting**). It also names who could backfill the seat they leave: a member on duty without a seat first, then an off-duty member, or nobody.
  - *Backfill*: an off-duty member who can fill the seat: active, not on leave, not rostered at that time and not marked *Unavailable* in [Availability](#availability). Members on stand-by or available come first, then members holding the seat's role, then acting. A *Block* seat never suggests a member who is not qualified.
- **Seat anyway.** A *Block* seat lists the members it keeps out under *Kept out (not qualified)*. Members who can manage the shift's positions (**Manage rotations**) can seat one of them for that shift day only. The member sits with the qualification warning and an **Overridden** badge. Seating and removing an override are both recorded in the audit log as *Seat Qualification Overridden*.
- **Handover** starts the Records shift handover for the day, so the outgoing crew can hand over to the incoming one. With Workforce Pro, [shift logs](workforce-pro/shift-logs.md) carry a signed handover.

### Examples

Step by step, with the relief rules, positions and coverage to add: [Rotation guides](shifts-rotation-guides.md).

- **Career fire, 24/48 with Kelly days** ([guide](shifts-rotation-guides.md#fire)): start from *24/48 with Kelly days*, create an A, B and C shift, bind each to its crew with the same anchor date, add positions (Captain, Engineer, two Firefighters) and a relief rule of 7 with members spread over groups 1 to 7.
- **911 centre, Pitman 2-2-3** ([guide](shifts-rotation-guides.md#ecc)): start from *Pitman*, create four shifts (A days, B days, C nights, D nights) and bind each to its crew with code D or N; add console positions by role.
- **Industrial ERT, DuPont** ([guide](shifts-rotation-guides.md#ert)): start from *DuPont*, create a day shift and a night shift for each of crews A–D (codes D and N), and add positions for the ERT leader and each qualification.

Admin Assist flags a pattern in use that leaves days with no crew, and a rotation that has fallen behind in generating its days.

## Roster settings

**Settings → Roster settings** in the Shifts workspace (department admins) sets how the one roster behind Shifts works. The same roster decides who is on duty for shift-based dispatch, dispatch recommendations, nearest unit, on-duty lists and [staffing from the schedule](#set-staffing-from-the-schedule).

| Setting | Default | What it does |
|---------|---------|--------------|
| Count static (unit) shift crews as on duty | On | On (default): members on a static unit shift count as on duty for shift-based dispatch, nearest unit and on-duty lists. Off: static crews show on their own pages only. Shift-driven staffing follows shift days either way. |
| Certification checks | Warn | **Warn** flags a member on a shift day who lacks a certification required for a role they fill. **Off** skips the check (and seats every member in [positions](#positions)). **Block** flags them too and keeps them out of every [position](#positions) seat, whatever the position's own setting |
| Do not check for overlapping assignments | Off | Off: shift day pages warn about overlaps. On: no overlap warnings |

Saving is recorded in the audit log (**Shift Roster Settings Changed**). Admin Assist flags members on the next seven days of shift days with a certification gap or an overlap.

:::note Changed in December 2026
Static (unit) shift crews now count as on duty by default, so shift-based dispatch and paging include them. A department that only wants scheduled shifts to page can turn **Count static (unit) shift crews as on duty** off here.
:::

### Removing someone and denying a request

**Remove** on a shift day takes the person off that day in that group only. They stay on the shift's other days and in any other group they are in.

**Deny** on a sign-up request affects only that request. A member who stands on the shift in one group and asks for a second group stays on their own group when the request is denied. Before December 2026 a denied request also took them off their own slot for the day.

### Who can create shifts

With **Who can create shifts** set to **Everyone**, every member can create **sign-up** shifts, for any group. That alone does not let them assign people, approve sign-ups or trades, staff days or edit shifts: those come from being a department admin, a role chosen for shift creation, or a group admin. Before December 2026, *Everyone* made every member a shift supervisor for every group. Disabled members cannot create or manage shifts.

## Availability {#availability}

**Shifts → Availability** is where members say when they can work, when they cannot, and when they are on stand-by. Availability is free, part of Shifts, and on for every department (feature flag `Shifts.Availability`). Tabs: **My availability**, **Team** and **Labor classes**.

### Availability windows

Each window has a type:

| Type | Meaning |
|------|---------|
| **Available** | You can be scheduled or called. |
| **Preferred** | You would like to work then. Like Available, you can be scheduled or called. |
| **Unavailable** | Do not schedule or call you. It wins over any other window it overlaps. |
| **Stand-by** | You are on call and can respond within the **Response time (minutes)** you give, up to 24 hours. Only stand-by takes a response time. |

A window is either **Every week** or **Once**:

- **Every week**: the days you tick, **From** and **To** in department time. A **To** at or before the **From** runs into the next day. **Starting on** and **Ending on** dates are optional.
- **Once**: a **Starts** and an **Ends**.

A window lasts from 15 minutes to 14 days. It can also set a **Staffing level** when it starts (*Do not change* by default). Each window shows who set it: *Member*, *Supervisor*, *Integration* or *Staffing schedule*.

Every window added, changed or removed raises the **Availability changed** workflow trigger (342).

### Supervisors and the Team view

Department admins can see and change every member's availability. A group admin can do the same for members of the groups they administer. A change made for a member is audited as *Availability set by supervisor*.

**Team** shows, day by day, who is available, unavailable, preferring or on stand-by. It covers 14 days by default and up to 62 days at a time, with a group filter. Its **Members** list opens a member to add or change their availability for them.

### Staffing schedules

**Convert my staffing schedules** turns each of your active staffing schedules into a weekly availability window that sets the same staffing level at the same time, then turns the schedule off. Schedules are kept, not deleted. Department admins can do this for a member with **Convert this member's staffing schedules**.

### Labor classes

Department admins record each member's **labor class**: *Career*, *Part-time*, *Per diem*, *Volunteer*, *Paid on call*, *Dispatcher*, *Contractor*, or *Department-defined* with a name of up to 50 characters. **From** and **To** dates are optional, so a member can hold different classes over time. [Labor rule sets](#labor-rules) can apply to chosen classes. Changes are audited as *Member labor class changed*.

### Shift segments

A **Segments** button on every shift day page records when a member works only part of the day, or more than it:

| Segment | What it records |
|---------|-----------------|
| **Partial** | The member works only part of the day. Both times are inside the day, and it cannot cover all of it. |
| **Holdover** | The member stays after the day ends. Only the end time is used. |
| **Early relief** | The member starts before the day begins. Only the start time is used. |

A holdover or early relief lasts at most 24 hours. A member has at most one segment of each type per day; saving again changes it. Staffing, coverage and dispatch use the adjusted times.

Everyone can see a day's segments. Members who can manage the shift's group add and change them, for members who are on the day. Department admins can always remove one. Changes are audited as *Shift segment adjusted*.

### Where availability is used

- [Callbacks](#callbacks) offer a seat first to members who said they are available for all of it, and skip members with an Unavailable window over it.
- The [coverage look-ahead](#coverage-look-ahead) shows how many members said they can work a short shift day and are not on it.
- Available, Preferred and Stand-by windows all count as able to work.

## Labor rules {#labor-rules}

**Shifts → Labor Rules** checks sign-ups, assignments, trades and callback offers against work and rest limits. A rule can inform, warn, need a reason, or block. Labor rules are free, part of Shifts, and on for every department (feature flag `Shifts.LaborRules`). Tabs: **Rule sets**, **Opt-outs** and **Overrides**.

Members with **Manage labor rules** (148) add, change, activate and retire rule sets (department admins by default). Members with **Override labor rules** (149) can go past a rule that blocks. See [Permissions](../configuration/permissions.md).

### Packs

**Add a rule set from a pack**, check its rules, then preview and activate it.

:::warning Not legal advice
The packs and the numbers in them (rest hours, shift lengths, days off, weekly averages and the rest) are suggested starting points taken from published rules. They are not legal advice, can be out of date or incomplete, and may not apply to your service, your country, state or province, or your labor agreements. Confirm every number with the laws of your own jurisdiction, your agreements and your legal counsel before you activate a set. Resgrid shows the same notice when you choose a pack, edit a set made from one, and activate it.
:::

| Pack | Rules (severity) |
|------|------------------|
| **NWCG work/rest (wildland fire)** | Work-to-rest ratio 2:1 in a 24-hour window (*Reason required*); maximum shift length 16 hours (*Reason required*); maximum continuous work 24 hours, with breaks under 60 minutes counting as work (*Block*); 2 days off after 14 days of work (*Block*) |
| **EU Working Time Directive** | Minimum rest between shifts 11 hours (*Warning*); weekly rest 24 hours in 7 days (*Warning*); average weekly hours 48 over 17 weeks (*Block*; members may opt out); night work average 8 hours over 17 weeks, with night from 23:00 to 06:00 and 3 night hours making a night shift (*Warning*); break after 6 hours (*Information*) |
| **UK Working Time Regulations** | The same five rules and severities as the EU pack |
| **Canada Labour Code (federal)** | Minimum rest between shifts 8 hours; weekly rest 24 hours in 7 days (both *Reason required*) |
| **Ontario Employment Standards Act** | Minimum rest between shifts 11 hours; weekly rest 24 hours in 7 days; at most 48 hours in a week (all *Warning*); shift length over 8 hours and an eating period after 5 hours (both *Information*). Firefighters are exempt from these hours-of-work rules in Ontario; the pack is for other staff such as communications or industrial response teams |
| **Fatigue basics** | Maximum shift length 24 hours; minimum rest between shifts 8 hours; at most 7 days in a row (all *Warning*) |
| **Custom** | An empty set for your own rules |

### Rules

A set can hold any of these rules: *Maximum continuous work*, *Minimum rest between shifts*, *Maximum shift length*, *Work-to-rest ratio*, *Maximum days in a row*, *Days off after a run of work days*, *Weekly rest*, *Night work average*, *Break after hours worked* and *Average weekly hours*. Each rule has its limits, a severity, where it is **Checked at** (*Sign-up*, *Assignment*, *Trade*, *Offer*) and an **On** switch.

| Severity | What happens |
|----------|--------------|
| **Information**, **Warning** | The finding is shown (*Labor rules: …*) and the change goes ahead. |
| **Reason required** | Whoever makes the change can go ahead by giving a reason. |
| **Block** | Only someone who holds **Override labor rules** (149) for the member can go ahead, with a reason. Nobody can override a rule for themself. |

A break rule can only inform or warn: shift records do not show when breaks were taken.

The set itself has a **Name** (up to 100 characters), an **Effective from** date and **Applies to**: the labor classes it covers. Tick none to apply the set to every member. A member with no [labor class](#labor-classes) matches only sets for every member. Every change raises the set's version, and an override records the version it was given under. Changes are audited as *Labor rule set changed*.

### Activating a set

**Preview and activate** checks the roster of the next 28 days against the set and lists the members with findings. If the roster cannot be read there is no preview, but the set can still be activated. **Activate rule set** is audited as *Labor rule set activated* and raises the **Labor rule set activated** workflow trigger (344). **Deactivate** stops a set from checking. **Retire** stops it at once and cannot be undone.

### Where rules are checked

- **Sign-up**: a member signs up for a shift day.
- **Assignment**: a supervisor puts a member on a shift day, or fills a vacancy by hand.
- **Trade**: when a trade is finished, both members are checked, each for the day they take in place of the day they give.
- **Offer**: a [callback](#callbacks) skips a member that a Block or Reason-required rule would stop (*Not enough rest*). A member with only a warning is still offered, marked *Labor rule warning*. When a member accepts, a Block rule stops them (*A labor rule stops you from taking this seat*).

Sign-ups, assignments and trades are also checked against the member's other shift days, with or without an active rule set. A day that overlaps another is the warning *Overlapping shift* (*Overlaps Station 1 A by 12 hours.*): it is shown, and the change goes ahead. Some departments put a member on a standby day on top of a tour on purpose, so an overlap never blocks. Callback offers and time off are not checked for overlaps.

When a change needs a reason or an override, the **Labor rule check** page lists the findings with **Go ahead** and **Cancel**. Each Block or Reason-required finding that someone goes past is recorded as an override. It is audited as *Labor rule overridden* and raises the **Labor rule overridden** workflow trigger (343). The reason is never sent to workflows.

If a check cannot run, the change goes ahead without findings.

### Overrides

**Overrides** lists the findings gone past with a reason in the last 90 days: when, the member, the rule, its severity, where it was checked, the measured value and limit, the rule set, who did it and the reason.

Reasons are protected by [Advanced Data Protection](data-protection.md). The list shows *Protected* until you verify yourself again to reveal them. A reason that cannot be protected is not kept (*Not kept*).

Department admins, **Manage labor rules** holders and **Override labor rules** holders not limited to a group see every override. An Override labor rules holder limited to their group sees the overrides for members of their groups, plus overrides about themself.

### Working time opt-outs

Only the 48-hour average week (*Average weekly hours*) can be opted out of. On **Opt-outs**, **Record an opt-out** for a member with the date they signed it, and **Withdraw** it with a date. While the opt-out is in force, the member is not checked against that rule. Keep the signed agreement on file: Resgrid does not store it. Recording and withdrawing need **Manage labor rules** and are audited as *Working time opt-out recorded* and *Working time opt-out withdrawn*.

## Coverage look-ahead {#coverage-look-ahead}

**Shifts → Coverage look-ahead** lists shortfalls on shift days that have not started: each group's required roles, the shift's required [positions](#positions) and minimum complements. Schedulers are told once about each new gap. The look-ahead is free, part of Shifts, and on for every department (feature flag `Shifts.Coverage`). Tabs: **Look-ahead** and **Open alerts**.

**Who sees it.** Department admins and members who can create shifts see every group. A group admin sees their groups and the groups under them, plus whole-shift needs of shifts that include one of their groups.

### Look-ahead

**Days ahead** is 14 by default (1 to 31), with a group filter. Each row shows:

| Column | What it shows |
|--------|---------------|
| **Shift**, **Starts**, **Group** | The shift day and the group the need belongs to (*Whole shift* for a position or minimum complement without a group) |
| **Need** | *Role* (a group's required role), *Position* or *Minimum complement* |
| **Required**, **Filled**, **Short** | How many are needed, on the roster for it, and still needed |
| **Available** | Members who said they can work the whole shift and are not on it ([availability](#availability)) |
| **Alert** | Since when an alert is open, and whether schedulers were told |

**Open day** and **Seats** open the shift day.

Only members on duty fill a need. A sign-up waiting for approval and a member on time off never fill one. Position and minimum-complement needs are the empty required seats from [Positions](#positions), checked while rotations (`Shifts.Rotations`) are on.

### Alerts

Every hour, worker 105 checks shift days from today through the next 7 days. Days that have started are not checked.

- A new shortfall opens an alert. Department admins are told about every new alert, and group admins about their groups' alerts. Each reader gets one notice per check, in their own language.
- An alert closes by itself once its need is filled, and opens again if the need goes short again.
- **Shift understaffed** (340) fires when schedulers are told about an alert, and again when a told alert goes short again. **Shift coverage restored** (341) fires when a told alert is filled.
- With **Open a vacancy from staffing alerts** on in the [callback delivery settings](#delivery-settings), open alerts in the next 7 days open vacancies for a [callback](#callbacks).

## Callbacks {#callbacks}

**Shifts → Callbacks** fills open seats. A **vacancy** is a seat that needs someone: a shift day, part of one, or a window you enter. A **callback** offers it to members in waves, by push, text message, voice call and email. The first member to accept gets the seat. Callbacks are free, part of Shifts, and on for every department (feature flag `Shifts.Vacancies`). Text messages and voice calls are metered.

Tabs: **Overview**, **My offers**, **Metrics** and **Delivery settings**. Every member answers their own offers on **My offers**; members who cannot manage vacancies go straight there.

**Who manages vacancies.** Members with **Manage vacancies** (150) open, fill and cancel vacancies and start and stop callbacks (department and group admins by default). With **Group only**, they manage their own groups' vacancies. Delivery settings, **Check offer log** and vacancies with no group need department-wide rights: department admins, or a Manage vacancies holder who is not limited to a group.

### Vacancies

**Overview** shows **Open**, **Offering**, **Filled (30 days)** and **Unfilled (30 days)**, then the vacancies, filtered by status, group and cause.

- **Status**: *Open*, *Offering* (a callback is running), *Filled*, *Cancelled* or *Expired*.
- **Cause**: *Member absence*, *Understaffed*, *Deployment*, *Extra staffing* or *Event*.
- **Source**: *By hand*, *Staffing alert*, *Time off* or *Deployment backfill*.

**New vacancy** (on Callbacks, or on a shift day page for managers) opens a seat by hand:

1. Pick a **Shift day (next 14 days)**. Leave the times empty for the whole day, or enter part of it. Or choose *No shift day* and enter when the seat starts and ends (department time).
2. Optionally pick the **Position**, **Role**, **Group** and **Replaces member**. The member being replaced is never offered the seat.
3. **Open vacancy**. The seat must start in the future and last at most 14 days.

Opening a vacancy by hand is audited as *Vacancy created manually*. Every vacancy, by hand or automatic, raises the **Vacancy created** workflow trigger (345).

### Automatic vacancies

Some vacancies open by themselves. They only open: a manager still starts the callback.

| Source | What opens it | Setting |
|--------|---------------|---------|
| **Time off** | [Time off](time-off.md) is approved: one *Member absence* vacancy for each seat the member holds in the next 14 days. If the time off is withdrawn or no longer approved, the vacancy is cancelled. | **Open a vacancy when time off is approved** (on) |
| **Staffing alert** | An open [coverage alert](#coverage-look-ahead) in the next 7 days: an *Understaffed* vacancy. When the alert is no longer open, the vacancy is cancelled (*Covered another way*). | **Open a vacancy from staffing alerts** (off) |
| **Deployment backfill** | A member is held by a deployment: one *Deployment* vacancy for each of their home seats in the next 14 days. Cancelled when the member comes home. See [Deployment holds](#deployment-holds). | **Open backfill vacancies for deployed members** (on) |

Worker 106 opens time off and staffing alert vacancies every 10 minutes, and deployment backfill every 15 minutes.

### Starting a callback

**Start callback** on a vacancy shows a preview first. Nothing is sent until you start it.

- **Settings**: **Channels**, **Members per wave (0 = everyone at once)**, **Minutes between waves**, **Minutes to answer an offer** and **Hold text messages and voice calls during quiet hours** (on). **Update preview** recounts.
- **Tiles**: members offered, waves, members skipped, and when the first and last waves go.
- **Messages (estimate)**: push notifications, text messages, voice calls and emails if every member listed is offered, against the callback caps and what is left this month. A warning shows when an estimate passes a cap, or when it is quiet hours now.
- **Offer order**: members who said they are available for the whole seat come first, then members of the vacancy's group, then the rest by name. Badges: *Said available*, *In the group*, *Labor rule warning*.
- **Skipped**: who is not offered, and why:

| Reason | Meaning |
|--------|---------|
| *Excluded* | The member the vacancy replaces |
| *Not qualified for the seat* | The member cannot fill the seat's role, even under [role coverage](#role-coverage), or lacks a certification when certification checks are *Block* |
| *On leave* | On time off or leave during the seat |
| *Already rostered* | On another shift during the seat |
| *Said unavailable* | An Unavailable [availability](#availability) window covers the seat |
| *Cannot be reached* | None of the callback's channels reaches the member |
| *Not enough rest* | A Block or Reason-required [labor rule](#labor-rules) would stop them |

Deleted, disabled and hidden members are never offered a seat. A callback cannot start once the seat has started. Starting is audited as *Callback campaign started*.

### Waves and answers

- The first wave goes at once. Each next wave goes after **Minutes between waves**, whether or not anyone answered.
- An offer is open for **Minutes to answer an offer**, but never past the seat's start. An offer nobody answers becomes *No answer*.
- **The first member to accept gets the seat.** Resgrid checks again that they are not rostered or on leave during the seat, and that no Block labor rule stops them. If two members accept at the same moment, only one gets it.
- The winner is put on the shift day, when the seat is on one, and told *Shift confirmed* by push, text message and email. A member who accepts later is told *Someone else took the seat first*.
- Accepting raises **Vacancy offer accepted** (346) and **Vacancy filled** (347).
- A callback ends when the seat is filled, when it is stopped, when nobody is left to offer, when a cap is reached, or when the seat starts (*Expired*).
- **Stop callback** withdraws the open offers. The vacancy stays open. Stopping is audited as *Callback campaign stopped*.

Members answer on **My offers** (**Accept** or **Decline**), by replying to the text message, on the voice call, or from the apps. What members receive, and the replies Resgrid understands, are in [Notifications → Shift offers and recalls](notifications.md#shift-offers-and-recalls).

### Filling or cancelling by hand

- **Fill by hand** puts the member you choose on the seat, with a reason. Labor rules are checked as an assignment, so a finding may need a reason or an override first. You cannot fill a seat with the member it replaces, an inactive member, or a member who is rostered or on leave during it. A running callback ends as filled. Audited as *Vacancy filled manually*; raises **Vacancy filled** (347).
- **Cancel vacancy** needs a reason (for example *No longer needed*, *Covered another way* or *Created in error*). A running callback stops and its open offers are withdrawn. Audited as *Vacancy cancelled*.

### Unfilled seats

When a seat is still open **Alert managers this many hours before an unfilled seat starts** (12 by default), department admins and the admins of the seat's group get one *Vacancy still open* notice, and **Vacancy unfilled** (348) fires once. With 0, this happens only when the seat starts. At the seat's start an open vacancy expires, with the notice if it was not sent yet.

### Quiet hours and caps

Quiet hours (22:00 to 07:00 department time by default) keep text messages and voice calls from waking members. While they are on and the callback holds text messages and voice calls (the default):

- An offer goes at once by push and email, if the member can be reached that way. No text message or call follows when quiet hours end.
- An offer the member can only get by text message or voice call waits, and is sent when quiet hours end.

Caps are counts, not money. 0 means no cap.

| Cap | Default |
|-----|---------|
| Text messages per callback | 50 |
| Voice calls per callback | 20 |
| Text messages per month | 500 |
| Voice calls per month | 200 |

Past a cap, offers fall back to push and email. An offer left with no channel is *Not delivered*. The monthly caps count callbacks and [recalls](#emergency-recall) together, by calendar month in department time. An emergency recall ignores quiet hours and caps, but its text messages and calls still count toward the month.

### Delivery settings {#delivery-settings}

**Delivery settings** shows this month's text messages and voice calls (with how many are left) and whether quiet hours are in effect now. It sets:

| Setting | Default | What it does |
|---------|---------|--------------|
| **Default channels** | Push | The channels a new callback starts with. Push notifications are always used. |
| **Allow text messages (SMS)** | Off | Lets callbacks and recalls send text messages. |
| **Allow voice calls** | Off | Lets callbacks and recalls make voice calls. |
| **Members per wave** | 10 | 0 to 500. 0 offers everyone at once. |
| **Minutes between waves** | 15 | 1 to 1440. |
| **Minutes to answer an offer** | 60 | 5 to 10080. |
| **Use quiet hours**, **Quiet hours start**, **Quiet hours end** | On, 22:00, 07:00 | Department time. |
| **Text messages per callback**, **Voice calls per callback**, **Text messages per month**, **Voice calls per month** | 50, 20, 500, 200 | 0 to 100000; 0 means no cap. |
| **Open a vacancy when time off is approved** | On | See [Automatic vacancies](#automatic-vacancies). |
| **Open a vacancy from staffing alerts** | Off | See [Automatic vacancies](#automatic-vacancies). |
| **Open backfill vacancies for deployed members** | On | Also decides whether deployed members are held off their home rosters; see [Deployment holds](#deployment-holds). |
| **Alert managers this many hours before an unfilled seat starts** | 12 | 0 to 720. 0 alerts at the start only. |

Changes are audited as *Vacancy delivery policy changed*.

### Offer log

Each vacancy has an **Offer log**: when it opened, each offer, skip, answer, fill, stop and cancel, in order. The log is read-only. Each entry's hash covers its content and the hash of the entry before it, so a changed or removed entry is found.

- **Check offer log** checks the department's whole log. Worker 106 also checks each department's log once a week.
- If the check fails, department admins get one *Offer log check failed* notice. Entries that no longer match their hash are marked *Altered*.
- **Export CSV** downloads a vacancy's log (`vacancy-{id}-offer-log.csv`) with each entry's sequence, time, action, member, channel, wave, place in the list, reason, actor, hashes and whether its hash is valid.

### Metrics

**Metrics** covers vacancies opened in the **Last 30 days** or **Last 90 days**: fill rate (filled out of filled and expired), average and median time to fill, offers per fill, opened, filled (by offer and by hand), expired unfilled, cancelled, still open, offers sent, accepted, declined, no answer, and **Answers by channel**.

## Emergency recall {#emergency-recall}

**Shifts → Recall** calls off-duty members back to duty now. They answer **Coming**, with an optional ETA, or **Can't come**. The same page sends a **deployment availability poll** and shows the members a deployment holds off their home roster. Recall is free, part of Shifts, and on for every department (feature flag `Shifts.Recall`). Text messages and voice calls are metered.

Members with **Start recall** (151) and department admins start and close recalls and polls, and see the consoles and holds. Every member answers their own.

Tabs: **Recalls**, **Start a recall**, **Deployment poll** and **Deployment holds**. **Recalls** lists those *Waiting for your answer* and, for members who can start recalls, the *Open recalls* and those *Closed in the last 30 days*.

### Starting a recall

| Field | What it does |
|-------|--------------|
| **Message** | What members read, like a dispatch nature. Required, at most 250 characters. |
| **Report to** | Station or staging area. Optional, at most 200 characters. |
| **Group** | *Whole department*, or a group with the groups under it. |
| **Roles** | Optional. Members holding any chosen role (up to 50 roles). |
| **Number needed** | Optional, 1 to 10,000. The console shows how many more are needed. |
| **Send by** | Push is always used. Text message and voice call only when the [delivery settings](#delivery-settings) allow them (*not allowed by the delivery policy* otherwise). Email. |
| **Also ask members who are on duty now** | Off by default: only members off duty now are asked. |
| **Answers close after** | *Open until closed*, 15 or 30 minutes, 1, 2, 4, 8, 12, 24 or 48 hours, or 7 days. 1 hour by default. |

**Count recipients** shows how many members would be asked. The page also shows this month's text message and voice call use. **Start recall** asks *Send this emergency recall now?*

Who is asked: active members in the group and roles who are off duty now (unless on-duty members are included), not on off-duty leave and not held by a deployment. Deleted, disabled and hidden members are never asked. If the roster cannot be read, nobody is left out for being on duty.

:::caution Life safety
An emergency recall ignores quiet hours and the delivery caps, so the monthly cap never blocks it. Its text messages and voice calls still count toward this month's use. Its push notification uses the critical channel with the emergency sound.
:::

Resgrid sends while you wait for up to 20 seconds. Worker 106 sends the rest within a minute (*Recall started: 40 of 120 sent so far; the rest are on their way.*). A member nothing could be delivered to shows *Not reached*. Starting is audited as *Recall started* and raises the **Recall started** workflow trigger (349).

### Answers and the console

Members answer **Coming**, with an optional ETA of 0 to 720 minutes, or **Can't come**. They answer on the recall's answer page (**Answer**), by text message reply, on the voice call, or from the apps. They can change their answer while the recall is open.

**Open console** shows the recall live; it refreshes every 10 seconds. It shows:

- Tiles for **Needed**, **Coming**, **Available**, **Can't come**, **Waiting** and **No answer**.
- How many are still short of the number needed, or *Number needed reached*.
- How many could not be reached, and how many are still being sent.
- Each answer, with its ETA and how the recall was delivered.

**Close recall** asks *Close this recall? Members can no longer answer.* Members who have not answered become *No answer*. Tick **Send a stand-down to members who are coming** to send them a *Stand down* notice. Closing is audited as *Recall closed*. A recall with a close time is closed by worker 106 at that time, without a stand-down. Either way the **Recall closed** workflow trigger (350) fires.

### Deployment availability poll

**Deployment poll** asks members whether they can go on an active deployment. They answer **Available** or **Can't come**.

- The message is optional. Left empty, members read the deployment's name.
- Members already on the deployment are not asked. **Also ask members who are on duty now** is ticked by default.
- Answers close after 24 hours by default.
- A poll is not an emergency. It keeps quiet hours and the caps: during quiet hours, or once the caps are used up, it goes out by push and email only. Text messages and calls it holds back are not sent later.

The poll's console lists the **Available members**, with **Open the deployment roster** to add them; members already added show **On the deployment**. Closing a poll with the stand-down ticked sends *Deployment poll closed* to the members who answered Available.

### Deployment holds {#deployment-holds}

Members on an *Active* or *Demobilizing* [deployment](business-ops/deployment-finance.md) are held off their home shift rosters:

- The hold is an off-duty *Deployment* leave period. It never pauses training.
- Each of their home seats in the next 14 days opens a backfill vacancy for a [callback](#callbacks).
- When the member comes home (removed from the deployment, or the deployment is completed or cancelled), the hold is released, the leave ends and open backfill vacancies are cancelled.
- Worker 106 syncs holds every 15 minutes.

Holds follow **Open backfill vacancies for deployed members** in the [delivery settings](#delivery-settings). With it off, members are not held, and holds already in place are released.

**Deployment holds** lists each hold: the deployment, the member, **Held from – to**, *Held* or *Released*, and its backfill vacancies. **Show released** adds released holds.

## Shift logs and per-shift tasks (Workforce Pro)

With the [Workforce Pro add-on](workforce-pro/index.md), shifts also drive:

- **[Shift logs](workforce-pro/shift-logs.md)**: a log opens for each shift day of a shift, per shift group, with the day's roster as its crew. The crew writes entries and hands over to the next crew, and a manager reviews the finalized log.
- **[Recurring tasks](workforce-pro/tasks.md#recurring-tasks)** that repeat *Every shift*: a task opens when each day of the chosen shift starts.

## Setup examples

| Department type | How to set it up |
|---|---|
| **Volunteer fire** | Signup shifts per station (e.g. *Night duty crew* 18:00–06:00) with a quota of 4 and a required *Driver* role; allow multi-group signup for neighbouring stations; turn on *Dispatch shift instead of group* only once signups are reliable. Members subscribe to their shifts in their phone calendars, and a station display on the bay screen shows who is on. |
| **Career fire / EMS** | Assigned shifts on a 24/48 or 48/96 pattern, one shift group per station, personnel assigned by platoon; trades require officer approval. The company officer approves each tour's staffing on **Shift Staffing** after it ends (call-backs added, sick leave removed), so the On-Shift Hours report matches payroll. Save each platoon's day roster as a template; when a crew changes, move members on the board **From this day on**. |
| **SAR** | Signup *on-call* weeks rather than shifts; use the Calendar for trainings. |
| **Emergency management / EOC** | Assigned 12-hour EOC shifts during activations; roles per section; signup for volunteer positions. |
| **Dispatch center** | Dispatch-only Assigned A, B and C shifts with **This shift takes dispatchers**, a standing dispatch roster with one **Desk supervisor** each, and a break plan; see [Dispatcher Desk](dispatcher-desk#setup-examples). |
| **Security** | Assigned shifts per client site, rotating patterns, trades allowed within the same site group. |
| **Industrial ERT** | Assigned shifts matching plant crews; minimum quota per qualification (confined space, hazmat). |

## Technical reference

Workspace (M0455; feature flag `Shifts.Workspace`, seeded on, a staged rollout and kill switch): `ShiftWorkspaceController` `/User/ShiftWorkspace/{Index,Board,Day,Editor,Crews,Templates,ApplyTemplate,Settings}` (Index sends supervisors to Board and members to My schedule) and `ShiftScheduleController` `/User/ShiftSchedule/{Calendar,Signups,MySchedule,Approvals}`. While the flag is on, the classic GET pages redirect to the workspace (`ShiftsWorkspaceRedirectFilter` on `ShiftsController`): `Shifts/ViewShift`, `Signup` and `ShiftDaySignup` to `ShiftWorkspace/Day`, `NewShift` and `EditShift{Details,Days,Groups}` to `ShiftWorkspace/Editor`, `Approvals` to `ShiftSchedule/Approvals` and `YourShifts` to `ShiftSchedule/MySchedule`; POST endpoints are unchanged. While it is off, Day, Editor, MySchedule and Approvals redirect back to their classic page and the other workspace pages return 404, as all of them do while the Shifts module is off. The day view loads `Shifts/DayPanels?shiftDayId=` (status, sign-up, trades, dispatchers); `Shifts/ShiftOptions?shiftId=` is **Dispatch and automation**. The **Start…** menu is `ShiftWorkspaceActionsViewComponent`. The calendar's JSON feed `ShiftSchedule/Days?start=&end=&shiftId=` (at most 62 days) needs only `Shift_View` and the module. Tabs: `ShiftWorkspaceTabsViewComponent` (keys `ShiftWorkspaceTabKeys`). React elements `rg-shift-roster-board`, `rg-shift-day-view`, `rg-shift-editor`, `rg-shift-crews`, `rg-shifts-calendar`, `rg-shift-signup-board`, `rg-shift-my-schedule`, `rg-shift-approvals`. `ShiftsController` (`/User/Shifts/*`) serves the Shifts tab, On duty, staffing, trades and the JSON endpoints below; static shifts are `WorkshiftsController` (`WorkshiftEntity` unit links, re-created on each save). Permission `CreateShift`; events `ShiftCreatedEvent`, `ShiftTradeRequestedEvent`, `ShiftTradeFilledEvent`; module switch `ShiftsDisabled`.

- **Standing roster and scopes** (M0455): `ShiftPersons.EffectiveFrom` / `EffectiveTo` (department-local dates, inclusive, null = open). *From this day on* ends one row and starts another (`IShiftsService.ChangeStandingRosterAsync`); *This day only* writes `ShiftSignups` rows (Kind 1 Removal, SupervisorAssigned). Readers filter with `StandingRoster.On` / `Current`.
- **Waitlist**: `ShiftSignups` Kind 3, stored `Denied` so older readers skip it; promotion in sign-up order when a place opens.
- **Templates, copy and bulk** (M0455): `ShiftTemplates` (Kind 1 DayRoster, 2 ShiftDefinition; ids as JSON; soft delete), `IShiftRosterChangesService` (preview then apply; at most 62 dates, 500 changes and a 14-day copy). Audit types `ShiftTemplateChanged`, `ShiftBulkChangeApplied`.
- **Realtime**: `shiftRosterUpdated` (`EventingTypes` 22; the id is the shift day, empty for a shift-wide change) after every roster change. The board, sign-ups, On duty, the day page and Omni refetch on it.
- **Notifications** (M0454): setting 158 `ShiftNotificationPolicy` (ProtoBuf members 1–9), `ShiftNotificationPreferences` (opt-outs and digest), `ShiftNotificationQueue` (held notices), `IShiftNotificationService`. Worker 107 (*Shift Notifications*, every 5 minutes) sends held and digest notices, drops held notices after 7 days, and sends the lead reminder and raises trigger 356 once per day (`ProcessLogTypes.ShiftDayStarting`); worker 6 sends the 24-hour reminder. Push code `SH:{shiftDayId}`. Web `/User/ShiftNotifications/{Index,Mine}`. Audit type `ShiftNotificationPolicyChanged`. Changing *Dispatch shift instead of group* (setting 22) is audited as `ShiftDispatchKillSwitchChanged`.
- **Workflows**: triggers 351–356 (`shift_event.*`), listed under [Workflows](workflows.md#trigger-event-types).
- **Sharing** (M0454 `RosterShareTokens`, M0455 `RosterShareViews`, M0456 `DepartmentLinks.DepartmentShareRoster` / `LinkedDepartmentShareRoster`): token kinds 1 MemberCalendar, 2 DepartmentCalendar, 3 RosterLink, 4 StationDisplay; only the SHA-256 of a token is stored. Anonymous routes `/api/v4/ShiftCalendarFeed/Member/{token}.ics`, `/api/v4/ShiftCalendarFeed/Department/{token}.ics`, `/public/shifts/roster/{token}` (with `/feed.json` and `/map/{groupId}.png`) and `/public/shifts/display/{token}` (with `/feed.json`), rate limited to 120 requests a minute per IP address. Web `/User/ShiftSharing/{Index,DayRoster,DayRosterPdf,LinkedRoster}`, `/User/Reports/OnShiftHoursReportXlsx`. Permission 152 `ShareShiftRosters`; department link share type 6 `Roster`. Calendar feeds need `CalendarConfig.ICalFeedEnabled` and are cached for the smaller of 15 minutes and `ICalFeedCacheDurationMinutes`. Audit types `ShiftCalendarFeedTokenChanged`, `RosterShareLinkCreated`, `RosterShareLinkRevoked`, `StationDisplayChanged`.

Roster: every "who is on" question goes through `IRosterService` (`RosterService`), which reads date-bounded rows (`IRosterReadRepository`) and resolves them with `RosterResolver` into `RosterSegment`s (standing roster, sign-ups, supervisor assignments, trades; static crews per setting 156 `ShiftRosterPolicy`). Deleted, disabled and dormant members are removed, hidden members are flagged, and approved leave marks a member Off. On-duty reads are cached in five-minute buckets per department and every roster write moves them to a new version. A failed read throws `RosterUnavailableException`: dispatch falls back to paging the whole group, pages show an error. Shift times are `Shifts.StartMinuteOfDay` and `Shifts.DurationMinutes` and each day's instants are `ShiftDays.StartsOnUtc` / `EndsOnUtc` (M0445; the `StartTime`/`EndTime` text is kept for older clients). Web `/User/ShiftRosterSettings`; v4 `api/v4/Shifts/GetRoster?start=&end=` returns segments with UTC instants and the department's time zone id (at most 62 days). Audit types `ShiftTimesChanged`, `ShiftRosterPolicyChanged`.

Staffing: `IShiftStaffingService` (`ShiftStaffingService`) resolves each occurrence's effective staffing (`ShiftDayStaffing`, source `Automatic` or `Manual`). A shift day's approved staffing is the latest `ShiftStaffings` row (with `ShiftStaffingPersons`) for its shift and date; saving again adds a row, **Revert to Automatic** deletes them. A static shift day's approved staffing is its `WorkshiftFills` rows (`Approved`, `FilledById` = user id since migration M0305). Automatic staffing comes from the roster (on-duty roster entries) and, for static shifts, `UnitActiveRoles`. Roster changes on save go through `AssignUserToShiftDayAsync` / `RemoveUserFromShiftDayAsync`, so the usual roster-change notifications fire.

Availability, labor rules, coverage, callbacks and recall: every web page and v4 route returns 404 while its feature flag (`Shifts.Availability`, `Shifts.LaborRules`, `Shifts.Coverage`, `Shifts.Vacancies`, `Shifts.Recall`) or the Shifts module is off. v4 controllers use the `Shift_View` policy and check rights inside.

- **Availability** (M0449): `MemberAvailabilities`, `MemberLaborClasses`, `ShiftSegmentAdjustments`. Web `/User/ShiftAvailability/{Index,Save,Delete,Convert,Team,LaborClasses,SaveLaborClass,DeleteLaborClass,Segments,SaveSegment,DeleteSegment}`. Audit types `AvailabilitySetBySupervisor`, `MemberLaborClassChanged`, `ShiftSegmentAdjusted`.
- **Labor rules** (M0450): `LaborRuleSets`, `LaborRules`, `LaborRuleOverrides`, `LaborRuleOptOuts`. Override reasons are sealed under Advanced Data Protection catalog 43. Web `/User/LaborRules/{Index,AddPack,Set,SaveSet,SaveRule,Preview,Activate,Deactivate,Retire,OptOuts,RecordOptOut,WithdrawOptOut,Overrides,OverridesRevealed}`. Audit types `LaborRuleSetChanged`, `LaborRuleSetActivated`, `LaborRuleOverridden`, `WorkingTimeOptOutRecorded`, `WorkingTimeOptOutWithdrawn`.
- **Coverage** (M0451): `ShiftCoverageAlerts`, one row per need, opened, closed and reopened by worker 105 (*Shift Coverage*, hourly). Web `/User/ShiftCoverage/{Index,Alerts}`.
- **Callbacks** (M0452): `StaffingVacancies`, `VacancyCampaigns`, `VacancyOffers`, `VacancyOfferEvents` (the offer log: append only, SHA-256 hash chain per department, unique sequence per department) and `VacancyOfferChainCheckpoints`. Codes and ids only, no free text. The delivery policy is department setting 157 `VacancyDeliveryPolicy`. Web `/User/ShiftCallbacks/{Index,New,Details,LogCsv,VerifyChain,Start,Stop,Cancel,Fill,MyOffers,Respond,Delivery,Metrics}`. Audit types `VacancyCreatedManually`, `VacancyCancelled`, `VacancyFilledManually`, `CampaignStarted`, `CampaignStopped`, `VacancyDeliveryPolicyChanged`.
- **Recall** (M0453): `Recalls`, `RecallResponses`, `ShiftDeploymentHolds`. Web `/User/ShiftRecall/{Index,Start,DeploymentPoll,Console,ConsoleData,Close,Respond,Holds}`. Audit types `RecallStarted`, `RecallClosed`.
- **Worker 106** (*Shift Callbacks*) runs every minute: sends due waves and held offers, times out offers, ends campaigns, expires vacancies and sends unfilled notices, and closes recalls at their close time. Every 10 minutes it opens automatic vacancies; every 15 minutes it syncs deployment holds; it checks each department's offer log once a week.
- **Outreach**: offers use push code `VO:` and recalls and polls `RC:`, followed by a token. Text messages go out on the direct provider path, from the department's text-to-call number, so replies route back to the text chatbot. Voice answers come in through the Twilio `ShiftOfferCall` and `RecallCall` endpoints. Emails link to My offers or the recall's answer page, which need sign-in.

### Data Endpoints
| Endpoint | Purpose |
|----------|---------|
| `GetShiftCalendarItems` | Calendar items for all shifts + workshifts |
| `GetShiftCalendarItemsForShift` | Calendar items for one shift |
| `GetShiftCalendarItemTypes` | Shift types with colors for calendar legend |
| `GetPersonnelForShift` | Personnel assigned to a shift (optionally by group) |
| `GetShiftGroups` | Groups assigned to a shift |
| `GetShiftDays` | Shift days with processed status |
| `GetShiftJson` | Full shift object |
| `GetShiftsForDepartmentJson` | All shifts (id, name) |
| `GetPersonnelNotOnShiftDay` | Personnel matching role requirements but not signed up |
| `GetShiftDaysUserIsOn` | Shift days the current user is on |
| `GetStaffingOverview` | Shift and static shift days in a range (at most 62 days) with their staffing source, for *Staffing by Day* |
| `GetShiftDayStaffing` | One shift day's automatic and approved staffing, groups and differences |
| `GetWorkshiftDays` | A static shift's days (department-local dates) |
| `GetWorkshiftDayStaffing` | One static shift day's staffing per unit |
| `ShiftSchedule/Days` | Shift and static shift days in a range (at most 62 days) with fill state and the signed-in member's state, for the calendar, sign-ups and the coverage strip; 503 when the roster cannot be read |
| v4 `api/v4/Shifts/` (writes and range) | `CreateShift`, `UpdateShift`, `DeleteShift`, `AddShiftDays`, `RemoveShiftDays`, `SetShiftGroups`; `GetRosterRange` (roster and needs for at most 62 days) |
| v4 `api/v4/ShiftBoard/` | `GetBoard?start=&end=&shiftId=&groupId=` (at most 31 days), `GetBoardDay?shiftDayId=`, `AssignMember`, `MoveMember`, `RemoveMember`, `AssignSeat`. `Scope` 0 DayOnly, 1 FromThisDayOn (needs the `Shift_Update` claim) |
| v4 `api/v4/ShiftRosterChanges/` | `PreviewBulk`, `ApplyBulk`, `PreviewCopy`, `ApplyCopy`, `GetTemplates`, `GetTemplate`, `SaveDayTemplate`, `SaveShiftTemplate`, `RenameTemplate`, `DeleteTemplate`, `PreviewApplyTemplate`, `ApplyTemplate`, `CreateShiftFromTemplate`, `GetWaitlist`, `JoinWaitlist`, `LeaveWaitlist` (404 while `Shifts.Workspace` is off) |
| v4 `api/v4/ShiftCalendarFeed/` | `GetMyFeed`, `CreateMyFeed`, `RevokeMyFeed`, and the anonymous `.ics` feeds |
| v4 `api/v4/Availability/` | `GetAvailabilityAccess`, `GetMyAvailability`, `SaveAvailability`, `DeleteAvailability`, `GetTeamAvailability`, `ConvertStaffingSchedules`, `GetLaborClasses`, `SaveLaborClass`, `DeleteLaborClass`, `GetSegmentAdjustments`, `SaveSegmentAdjustment`, `DeleteSegmentAdjustment` |
| v4 `api/v4/LaborRules/` | `GetLaborRulesAccess`, `GetRuleSets`, `GetPacks`, `AddPack`, `SaveRuleSet`, `SaveRule`, `DeleteRuleSet`, `PreviewActivation`, `ActivateRuleSet`, `GetOptOuts`, `SaveOptOut`, `WithdrawOptOut`, `GetOverrides`, `CheckShiftDay` |
| v4 `api/v4/Coverage/` | `GetCoverageAccess`, `GetLookAhead`, `GetOpenAlerts` |
| v4 `api/v4/Vacancies/` | `GetVacancies`, `GetVacancy`, `OpenVacancy`, `CancelVacancy`, `FillVacancy`, `PreviewCampaign`, `StartCampaign`, `StopCampaign`, `GetMyOffers`, `RespondToOffer` (by `VacancyOfferId` or `Token`, with `Accept`) |
| v4 `api/v4/Recalls/` | `GetRecalls`, `GetRecall`, `StartRecall`, `StartDeploymentPoll`, `CloseRecall`, `GetMyRecalls`, `Respond` |

### Interactions with Other Modules
| Module | Interaction |
|--------|-------------|
| **Dispatch** | Shift-based dispatch replaces group dispatch with shift personnel |
| **Dispatcher desk** | Dispatch rosters, desk supervisors and break plans live beside the shift (`ShiftDispatchSettings`, `ShiftDispatchers`; M0324); deleting a shift removes them and its future breaks. See [Dispatcher Desk → Technical reference](dispatcher-desk#technical-reference) |
| **Groups** | Shifts reference groups for assignments |
| **Personnel Roles** | Role requirements define shift needs |
| **Dashboard** | Staffing levels affected by shift assignments |
| **Calendar** | Shift days displayed on shift calendar |
| **Static shifts** | Static shift days show on the calendar and in My schedule and, when counted as on duty, on the board and on-duty lists; see [Static shifts](#static-shifts) |
| **Department Links** | The **Shift roster** share (type 6, M0456) shows the linked department your roster for the next 7 days; see [Department Links](department-links.md#shift-roster) |
| **Notifications and workflows** | [Shift notifications](#shift-notifications) (push code `SH:`) and workflow triggers 351–356 ([Workflows](workflows.md#trigger-event-types)) |
| **Department** | Multi-group signup and dispatch settings |
| **Reports** | Shift readiness report analyzes fulfillment; the On-Shift Hours report totals hours from each day's staffing |
| **Trade ledger** | Finished trades write `ShiftTradeLedgerEntries` rows (append only, unique `EntryKey` per department; M0444) and the department's rules are one `ShiftTradePolicies` row. `IShiftTradeLedgerService` computes balances (never stored); v4 `api/v4/ShiftTradeLedger/` (`GetTradeLedgerAccess`, `GetMyTradeLedger`, `GetMemberTradeLedger`, `GetDepartmentTradeLedger`, `GetTradeLedgerEntries`, `GetTradeRules`, `SaveTradeRules`, `ForgiveTradeHours`, `AdjustTradeLedger`, `ReverseTradeAdjustment`); web `/User/ShiftTradeLedger/{Index,Member,Department,Rules}` |
| **Time off** | Approved [time off](time-off.md) marks the member **Off** on the shift days it covers (`ShiftDayRosterEntry.OnLeave`, not on duty) through the shared leave record (`MemberLeavePeriods`, M0441); the time-off pages join the Shifts menu group |
| **Availability** | [Availability](#availability) windows order and skip callback candidates and feed the look-ahead's *Available* count; segments adjust a member's times on a shift day for staffing, coverage and dispatch. Workflow trigger 342 |
| **Labor rules** | [Labor rules](#labor-rules) are checked at sign-up, assignment, trade finish and callback offers and accepts; override reasons are protected by [Advanced Data Protection](data-protection.md). Workflow triggers 343–344 |
| **Coverage look-ahead** | Worker 105 raises coverage alerts (workflow triggers 340–341) and can open *Understaffed* vacancies |
| **Callbacks and recall** | Time off, coverage alerts and deployments open vacancies; offers and recalls go out by push, text message, voice call and email, and text replies are read by the text chatbot. Workflow triggers 345–350 are listed under [Workflows](workflows.md#trigger-event-types) |
| **Workforce Pro** | [Shift logs](workforce-pro/shift-logs.md) open per shift day and shift group (`ShiftLogAnchors` kind ShiftGroup); [recurring tasks](workforce-pro/tasks.md#recurring-tasks) can anchor on a shift's days |
