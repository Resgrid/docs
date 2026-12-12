---
sidebar_position: 17.6
title: Time off
---

# Time off

**Time off** lets members ask for time off against their shifts, and lets their supervisors (or your department's approval chain) approve or deny it. Once approved, the time off follows the member everywhere it matters: they show as **Off** on the shift roster, staffing automation leaves them alone, approvals that would wait for them go to their delegate, and their training due dates pause when the kind of time off says so.

Time off is **free**. It is part of [Shifts](shifts.md), not of [Workforce Pro](workforce-pro/index.md). Leave balances, accruals and payout are planned for Workforce Pro later; requests, approvals, limits, blackouts and the who's-off view stay free.

A few examples:

- A firefighter asks for three vacation days in March. The captain approves it from the **Approvals** tab. The three tours show the firefighter as **Off**, and the next member who asks for one of those days sees how many places are left.
- An EMT calls in sick at 05:30. The shift supervisor records the sick day for them; it is approved at once, and no notice rule applies.
- A search and rescue volunteer enters a two-week trip. Before a callout, the coordinator checks **Employees off** to see who is away.

## Where to find it

- **Left menu → Shifts → Time off.** While time off is available, **Shifts** in the left menu becomes a group holding **Shifts**, **Time off** and, where it is used, the **Dispatcher Desk**.
- The **Time off** tab of the [Shifts workspace](shifts.md#shifts-workspace), **Request time off** in its **Start…** menu, and **Request time off** on **My schedule**.

Time off is there whenever the Shifts module is on (with Shifts turned off in the department's module settings, its pages are not found). It needs no add-on, and every active member can request their own time off; nothing has to be set up first. The first time anyone opens the request form or the types page, or an app asks for the list of types, the department gets three types to start with: **Vacation**, **Sick** and **Personal**. With no policy saved, a [built-in policy](#policies) applies.

Resgrid can switch time off off for everyone with the operator flag `Shifts.TimeOff` (on for every department). While it is off, the pages and the API answer *not found*, the menu entry and button disappear and the background pass skips time off. Time off that was already approved stays on the member's leave record.

| Tab | Who sees it | What it holds |
|---|---|---|
| **My time off** | Every member | Your own requests, and the way to request time off. |
| **Approvals** | Members who can decide someone's time off | Pending requests you may approve or deny, with a count. |
| **Employees off** | Every member | Who is off on each day of a date range. |
| **Time-off types** | Department admins | The kinds of time off members can request, and their rules. |
| **Policies** | Department admins | Who approves, the limits and the blackout dates, for the department or per group. |

## Request time off

### My time off

**My time off** lists your requests that are still to come or running, and those that ended in the last 90 days: type, dates, hours, the shift days you are rostered on, state and when you sent it. Open one to see its page. A line above the list says how long before the start you may cancel approved time off (it comes from your [policy](#policies)). **Withdraw** takes back a request that is still pending; **Cancel** cancels approved time off while you still may.

![My time off with a pending two-day vacation, its hours and shift days, and the cancel rule above the list](/img/web-app/time-off/my-time-off.png)

### The request form

Choose **Request time off** and fill in:

1. **Type**. Each type shows its rules: whether it needs approval, how much notice it needs, whether it asks for a reason or a document, whether it allows part of a day, and whether it is outside the limits.
2. **Member** (only for people who may [record time off for others](#record-time-off-for-a-member)). **Yourself** is first.
3. **Whole days** (first and last day) or **part of a day** (one day, with a from and to time; 24:00 is the end of the day). Part of a day is offered only when the type allows it.
4. **Reason**, only when the type asks for one. It is private: only you, your approvers and [Approve time off](#approve-time-off-permission) holders see it.
5. **Review**.

### Review before you send

The review step checks the request without sending it, and shows:

- the dates and the number of days;
- **Hours**: the hours of your rostered shifts the time off covers. If you are not rostered on any shift in that time, it is the length of the time off itself;
- the **shift days** you are rostered on in that time, by shift name and time;
- under a limit, the **places left** on each date, or the dates that are already **full** (a request with a full date cannot be sent);
- what happens when you send it: approved at once, sent to your approvers, sent to the department's approval chain, or (when recording for someone else) recorded and approved;
- a document box (up to 5 MB) when the type asks for a document. You can attach it now or later on the request's page, but it must be there before the request can be approved.

If something stops the request, the review step says why and there is no **Send request** button: choose **Back**, change it and review again. Otherwise choose **Send request** (or **Record time off** when recording for someone else).

![Review step for two days of military leave: 24 hours over two rostered Station 1 tours, the days affected, and the supporting document the type asks for](/img/web-app/time-off/review.png)

### What a request is checked against

| Check | Rule |
|---|---|
| **Notice** | A type with notice hours: the time off must start at least that many hours from now. A type with no notice may start up to **14 days in the past**, so a sick day can be entered afterwards. |
| **How far ahead** | The policy's **Max days ahead**: the first day can be at most that many days from today. |
| **Longest request** | The policy's **Max length (days)**, never more than 366 days. |
| **Blackouts** | A request of a limited type cannot include a [blackout date](#blackout-dates) of your policy. |
| **Overlap** | It cannot overlap another of your requests that is pending or approved. |
| **Max off per day / per shift day** | Limited types only. A date is full when the policy's limit is taken. Places are taken when a request is **approved**, so the limit is checked again then. |
| **Reason / part of a day** | A reason when the type asks for one; part of a day only when the type allows it. |

Types marked **Exempt from limits** (sick, injury on duty and bereavement start that way) ignore blackouts and are neither stopped by nor counted against the per-day limits.

### Approved at once

A request is approved the moment it is sent when its type **does not need approval**, or when its hours are **at or under the policy's auto-approve hours**, and the limits have room. A type that asks for a **document** is never approved at once: it waits for an approver, even if the type needs no approval otherwise. Everything else waits as **Pending**.

## Record time off for a member

When a member calls in sick, a supervisor can enter it for them: choose the member under **Member** on the request form. You can record time off for the members whose requests you may approve under their policy, and, if you hold **Approve time off**, for the members it covers.

Recorded time off:

- skips the notice, how-far-ahead and blackout checks. It still cannot start more than 14 days back, be longer than the policy allows or overlap the member's own requests, and the per-day limits still apply to limited types;
- is **approved at once**, even when the type needs approval or a document (attach the document afterwards on the request's page);
- shows **Recorded by** on the request's page, and the member is told it was approved;
- is audited as a decision outside the chain when the person recording it is not one of the member's policy approvers (an Approve time off holder).

## Approve and deny

### Who decides

Each request is decided according to the member's [policy](#policies), in one of two modes.

**Supervisors** (the default). One approval decides. The approvers are:

- department admins;
- the admins of the member's own group, when the policy has **Group admins approve** ticked;
- members of the policy's **approver roles**, wherever they are in the department.

Department-wide shift managers (the **Create Shift** permission) are not approvers by that alone, because approvers see the type and reason. Add their role to the policy's approver roles, or give them [Approve time off](#approve-time-off-permission).

**Approval chain**. The request goes to the department's [approval chain](signatures/approval-chains.md) for **Time off requests** (**Approvals → Chains**). The chain's steps decide it in **My approvals**: the last approval approves the request (the limits are checked then; if a day has filled up, the request stays pending for a department admin or an Approve time off holder to decide), and a rejection denies it with the rejection reason as the note. The chain's own step escalation applies. If the department has no active chain for time off, or the request cannot be sent to it, the request goes to the policy's supervisors instead.

**Outside the policy or the chain.** Department admins and [Approve time off](#approve-time-off-permission) holders can decide any request they cover, including one waiting in the approval chain (the chain request is then withdrawn). Such a decision is marked **Outside chain** and audited.

Nobody approves their own request, except a department admin (audited as outside the chain).

### The Approvals tab

**Approvals** lists the pending requests you may decide, with the member, type, dates, hours, rostered shift days, when it was sent, **Escalated** when it waited past the escalation time, and whether a document is attached. Approve or deny from the list or from the request's page, with an optional note. The note is private, like the reason. A request your decision would take outside the policy's approvers or the chain is marked **Outside chain**.

Approving is refused when the type asks for a document and none is attached, or when a limit filled up since the request was sent (the full dates are named). A denied request tells the member it was not approved.

![Approvals tab with a request waiting for a decision, a note box and Approve and Deny; the warning shows a department admin deciding outside the normal approvers](/img/web-app/time-off/approvals.png)

### Escalation

In Supervisors mode, a request nobody decides within the policy's **Escalate after (hours)** (48 hours with the built-in policy) is sent once to the **backup approvers**: the department admins and the Approve time off holders for that member, at every level the permission offers (group admins, the selected roles, or both). The request is marked **Escalated**; the policy's approvers can still decide it. Blank means it never escalates.

### A request's page

The member, their approvers and Approve time off holders can open a request. Nobody else can.

It shows the member, the dates, hours and rostered shift days, the state, when it was sent (and who recorded it, if a supervisor did), when it was decided, the type and the reason. The **history** lists every step with who and when, any note, and **Outside chain** where that applies: sent, approved at once, recorded by a supervisor, sent to the approval chain, escalated, approved, denied, withdrawn, cancelled, and changed (ended early). A request sent to the approval chain links to its approval.

**Documents** (a doctor's note, orders) can be attached by the member or anyone who can open the request, while it is pending or approved, up to 5 MB each. They are always downloaded, never shown in the page. A document can be deleted only while the request is pending.

The buttons follow what you may do: **Approve** and **Deny**, **Withdraw**, **Cancel time off** (with an optional note), **End early**, **Attach**.

## Withdraw, cancel and end early

| Action | When | Who |
|---|---|---|
| **Withdraw** | A pending request. | The member, at any time. |
| **Cancel** | Approved time off that has not started. | The member, until the policy's **Members may cancel until (hours before)**: 24 hours before the start with the built-in policy, 0 means until it starts, blank means only an approver may cancel. The member's approvers and Approve time off holders, at any time before it starts. |
| **End early** | Approved time off that is running (the member came back). | The member, their approvers and Approve time off holders. |

Withdrawing or cancelling frees the limit places and removes the time off from the roster and the leave record. Either can carry an optional private note. When someone other than the member cancels approved time off, the member is told.

**End early** ends the time off now (at the next minute). Its hours and rostered shift days are worked out again, the places it held from tomorrow on are freed, and the roster and leave record follow. The history shows **Ended early**. Time off that has started can only be ended early, not cancelled.

## What approval changes

Approving time off writes the member's **leave record**: the one "member is away" record that Shifts, staffing automation, approvals and training all read. It is the same record as **Trainings → [Leave of Absence](trainings/index.md#leave-of-absence)**. Cancelling removes it and ending early shortens it.

| Where | What happens |
|---|---|
| **Shift roster** | The member stays on each shift day the time off covers, marked **Off** (*On approved time off or leave*), and is not on duty: they do not fill the day's needs, are left out of shift-based dispatch and of the day's automatic staffing on [Shift Staffing](shifts.md#shift-staffing). Their own shift day page says *You are on approved time off for this shift day.* A shift day counts as covered when the time off covers its start, or, while the day runs, the current time. |
| **Dispatcher desk** | A dispatcher on the time off stays on the shift day's [dispatch roster](dispatcher-desk.md#dispatchers-on-duty) marked **Off** and is not on duty: not counted toward the dispatchers needed or the coverage lane, given no planned breaks and sent no shift reminder. |
| **Staffing automation** | [Set staffing from the schedule](shifts.md#set-staffing-from-the-schedule) skips a shift day that starts while the member is off: neither its start nor its end staffing is set (History: *Skipped (member on leave)*). Time off that begins during a shift day ends that day for the member at the time off's start. |
| **Staffing** | If the type sets **Staffing when it starts**, the member's staffing is set to it when the time off starts (staffing note *Time off*). If it sets **Staffing when it ends**, that staffing is set when it ends, but only if the member still has the staffing the time off set (note *Back from time off*). Both are written within about 5 minutes. |
| **Approvals** | While the time off runs, the member counts as away for [approval chains](signatures/approval-chains.md#delegates): their delegate stands in on named steps. |
| **Training** | Due dates and reminders pause, and move on afterwards by the length of the leave, **only when the type has Pauses training ticked and the time off is whole days**. Such time off appears on Trainings → Leave of Absence as *Time off*, without its type or reason, and is changed only from Shifts. |
| **Employees off** | The member is listed as off on those days. |
| **Callbacks** | With **Open a vacancy when time off is approved** on (the default, in the callback delivery settings), each seat the member holds in the next 14 days opens a vacancy that a manager can fill with a [callback](shifts.md#callbacks). If the time off is withdrawn or no longer approved, the vacancy is cancelled. |

## Employees off

**Employees off** shows who is off on each day of a date range: today and the next 13 days to start with, up to 93 days at a time (**From**, **To**, **Show**). Each day lists the members off with their group, and the hours for part of a day.

Every member can open it, but most see only that someone is **Off**. The type (and its colour) is shown only to those who can open that request, and pending requests appear (marked pending) only to their approvers. When **View users** on Security and Permissions is limited to the member's group, members see only the people they may view there; approvers always see the members they approve for.

![Employees off for two weeks: who is off each day with their type, and a pending request marked Pending](/img/web-app/time-off/employees-off.png)

## Privacy

| Who | Sees |
|---|---|
| The member, their policy approvers and Approve time off holders for them | Everything: type, reason, notes, history and documents. |
| Everyone else | That the member is **Off** and when, on the roster and in Employees off (limited by **View users**). They cannot open the request. |
| Approvers' notices | The member's name and the dates; never the type or the reason. |
| Workflows | Ids, dates, states and counts; never the type, reason or a note. |
| Trainings → Leave of Absence | *Time off*, without the type or reason. |

With [Advanced Data Protection](data-protection.md#shifts-time-off), the reason, decision notes, and the file names and contents of documents are protected fields. If they cannot be protected at the moment of saving, the request (or the document) is not kept and you are asked to try again; a decision still stands but its note is not kept.

A member's own data download includes `time_off.json`: their requests with the type, dates, state, hours, reason, history and the names of the files they attached (not the file contents).

## Notifications

| Notice | When | Who gets it |
|---|---|---|
| **Time off request** | A request waits for a decision (Supervisors mode). | The admins of the member's group (when the policy lets group admins approve) and the members of the policy's approver roles; the department admins when there is nobody else. Never the member. |
| **Time off request waiting** | Nobody decided within the escalation time. | The backup approvers: department admins and Approve time off holders for the member. |
| **Time off** (approved, not approved, cancelled) | Someone else approved it (an approver, the chain, or a supervisor recording it), denied it, or cancelled approved time off. | The member. Not sent when the request was approved at once or the member cancelled it themselves. |

In approval chain mode the chain's own notices go to its approvers. Time-off notices are delivered like the [other member notices](notifications.md#member-notices) (push, e-mail, and text for members who turned it on) and link to the request's page.

## Types

**Time-off types** (department admins) lists the kinds of time off with their category, approval and notice, their rules and the staffing they set. **Add type** opens the form; choosing a **Category** fills in that category's defaults, which you can then change. **Archive** hides a type from new requests; requests already made keep it. **Restore** brings it back.

| Field | What it does |
|---|---|
| **Name**, **Code**, **Color** | How the type is shown (code up to 16 characters; colour for lists). |
| **Category** | Vacation, Sick, Holiday, Comp, Family/medical, Injury on duty, Bereavement, Military, Union, Training, Relief/Kelly, Personal or Other. Sets the defaults of a new type. |
| **Paid**, **Counts as hours worked** | Recorded on the type for pay and hours worked. |
| **Requires approval** | Off: approved at once when sent (unless the type asks for a document). |
| **Notice (hours)** | How long before the start a member must ask. 0: no notice, and the time off may start up to 14 days back. |
| **Requires a reason** | The request form asks for a private reason. |
| **Requires a document** | A document must be attached before the request can be approved. |
| **Pauses training** | Approved whole days of this type pause training due dates. |
| **Exempt from limits** | Ignores blackouts and the per-day limits, and does not count toward them. |
| **Allow part of a day** | Members can ask for hours within one day. |
| **Staffing when it starts** / **Staffing when it ends** | A staffing level from your [staffing levels](custom-statuses.md) to set when the time off starts and ends, or leave staffing alone. The end staffing is set only if the member still has the start staffing. |
| **Sort order** | The order on the request form. |

Defaults by category:

| Category | Defaults |
|---|---|
| Vacation, Personal, Holiday, Comp | Paid, needs approval, 72 hours' notice, part of a day allowed. |
| Sick | Paid, needs approval, no notice, exempt from limits. |
| Bereavement | Paid, needs approval, exempt from limits. |
| Injury on duty | Paid, needs approval, pauses training, exempt from limits, whole days only. |
| Family/medical, Military | Unpaid, needs approval, document required, pauses training, exempt from limits, whole days only. |
| Relief/Kelly | Paid, no approval needed, exempt from limits. |
| Union, Training, Other | Unpaid, needs approval, no notice. |

The three starting types are **Vacation** (VAC), **Sick** (SICK) and **Personal** (PERS), with their category's defaults.

![Time-off types with Vacation, Sick, Personal and Military leave, and the edit form for Sick (no notice, part days, exempt from limits)](/img/web-app/time-off/types.png)

## Policies

**Policies** (department admins) decide who approves and how much time off is allowed. There is one **department default** policy and, optionally, one policy per [group](groups-stations.md). A member falls under the policy of their own group, else the department default, else the **built-in policy**: Supervisors mode, group admins approve, escalation after 48 hours, members may cancel until 24 hours before, no limits and no blackouts. Department admins are always approvers.

| Field | What it does |
|---|---|
| **Applies to** | The department default or one group (a group with a policy cannot get a second one; a saved policy keeps its scope). |
| **Approval** | **Supervisors** or **Approval chain** ([who decides](#who-decides)). |
| **Group admins approve** | The admins of the member's group approve (Supervisors mode). |
| **Approver roles** | Members of these roles approve (Supervisors mode). |
| **Escalate after (hours)** | Tell the backup approvers when nobody decided in this time. Blank: never. |
| **Max off per day** | The most members under this policy off on one day (limited types). Blank: no limit. |
| **Max off per shift day** | The most members under this policy rostered on one shift day who may be off (limited types). Members under other policies on the same shift day count toward their own policy's limit. Blank: no limit. |
| **Max days ahead** | How far ahead time off may start. Blank: no limit. |
| **Max length (days)** | The longest single request, at most 366. |
| **Auto-approve up to (hours)** | Requests of at most this many hours, with the limits clear, are approved when sent. Blank: never. |
| **Members may cancel until (hours before)** | How long before the start members may cancel approved time off themselves. 0: until it starts. Blank: only an approver may cancel. |

Deleting a policy deletes its blackout dates; its members fall back to the department default (or the built-in policy).

### Blackout dates

Open a saved policy to add **blackout dates**: a first and last day (up to 366 days) and a label, such as *Fourth of July* or *Plant shutdown*. Members under that policy cannot request limited types on those dates; the review step names the blacked-out dates. Exempt types and time off a supervisor records are not affected, and requests made before the blackout was added stay as they are.

![Station 2 policy: supervisors and group admins approve, at most 1 off per shift day, escalation after 24 hours, and a Holiday staffing blackout](/img/web-app/time-off/policy.png)

## Approve time off permission

**Approve time off** (permission 142, on **Security and Permissions**; see [Time off permissions](security-permissions.md#time-off)) lets a member decide time off **outside** the policy's approvers and the approval chain. A holder can approve or deny any pending request they cover, record time off for those members, cancel approved time off before it starts, end it early, see the type, reason and documents, and gets the escalation notices as a backup approver. Every decision a holder makes outside the policy or chain is marked **Outside chain** and audited.

With no rule saved, only department admins hold it. It can be widened to group admins, chosen roles, or both; *Everyone* is not offered. With **Group only**, a holder covers only members of their own group. Policy approvers decide the requests in their policy without it. A change applies to the next decision; it does not wait for the member to log in again.

## Who can do what

| Action | Who |
|---|---|
| Request, withdraw and (within the policy's window) cancel your own time off; end it early; see Employees off | Every active member |
| Approve or deny | The member's policy approvers (Supervisors mode), the approval chain's approvers (Approval chain mode), department admins and Approve time off holders (outside the chain, audited) |
| Record time off for a member | The member's policy approvers, department admins and Approve time off holders |
| Cancel approved time off before it starts, end it early, attach documents | The member's policy approvers, department admins and Approve time off holders (and the member) |
| Open a request, see its type, reason, notes and documents | The member, their policy approvers, department admins and Approve time off holders |
| Types, policies and blackout dates | Department admins |

## In the apps

In the Resgrid app, **Shifts → Time off** has three tabs: **My time off**, **Who's off** and **Approvals** (shown to members who can decide someone's time off, or who have requests waiting). **Request time off** walks through the same review as the web, with the rostered shift days, hours and places left, and an optional document. A request's page offers the same buttons as the web page. On the shift roster, a member on approved time off shows a muted **Off** badge and is left out of the on-duty count. Tapping a time-off notification opens the request. The screens appear only when the department has Shifts on and time off is available.

The apps read and act on time off through the [v4 API](#technical-reference) with the same rules as these pages: the types, the member's own requests, preview and send (including recording for a member), documents, withdraw, cancel and end early, a request with its history, the approval queue and decisions, and Employees off. Shift roster rows carry `OnLeave`, so a member on time off can be shown as **Off**, and the rights call carries `CanApproveTimeOff`, so approvals are offered only to members who can decide someone's time off. A request's type, reason, notes and documents reach only the people who see them on the web.

## Setup examples

| Organization | How to set it up |
|---|---|
| **Career fire** | Groups per station. A policy per station: **Group admins approve** (the station captains), approver role *Battalion Chief*, **Max off per shift day** 2 (an engine company keeps its minimum crew), **Max days ahead** 365, **Escalate after** 24 hours, members may cancel until 72 hours before; blackouts for July 4 and New Year's Eve. Types: Vacation (72 hours' notice), Sick (captains record sick calls; staffing *Unavailable* when it starts), Kelly day (Relief/Kelly, no approval, exempt), Injury on duty (document, pauses training). **Approve time off** for *Admins + Battalion Chief*. |
| **Volunteer fire** | Keep the built-in policy. Add a type *Away* (Other, no approval, no notice, part of a day allowed, staffing *Unavailable* when it starts and *Available* when it ends), so members marking themselves away are off the duty-crew roster without anyone approving it. **Max off per shift day** 2 on the department default if the duty crew must keep enough drivers. |
| **EMS** | Department default in **Approval chain** mode with a *Time off requests* chain: step 1 *Shift Supervisor* role, step 2 *Operations Manager*, escalation after 24 hours. **Auto-approve up to** 4 hours for appointments. **Max off per day** 3. Family/medical leave with **Requires a document** and **Pauses training**, so CE due dates wait. Supervisors record sick calls; **Approve time off** for *Admins + Operations Manager* for urgent decisions outside the chain. |
| **Search and rescue** | Built-in policy. Types *Away* (Other, no approval, no notice, staffing *Unavailable* when it starts) and *Military deployment* (Military, pauses training, so certifications are not overdue on return). The team coordinator checks **Employees off** before callouts and training weekends. |
| **Industrial ERT** | Groups per plant crew. A policy per crew with the crew's shift superintendent role as approver, **Max off per shift day** 1 so each crew keeps its qualified responders, blackouts for turnarounds and planned shutdowns. **Approve time off** for *Admins + Shift Superintendent* with **Group only**, so each superintendent decides only for their own crew. |
| **Dispatch centre** | A policy for the dispatch group: approver role *Dispatch Supervisor*, **Max off per shift day** 1 and **Max off per day** 2, **Escalate after** 12 hours, blackouts for New Year's Eve and July 4; the *Dispatch Supervisor* on duty records sick calls. A dispatcher on time off stays on the shift's [dispatch roster](dispatcher-desk.md#dispatchers-on-duty) marked **Off** and is not on duty at the desk, so nobody has to take them off the day by hand. |

## Technical reference

| Item | Value |
|---|---|
| Pages | `ShiftTimeOffController` (web, policy `Shift_View`; every action is 404 while the flag is off or the department has turned Shifts off): GET `/User/ShiftTimeOff/Index`, `New?userId=`; POST `New` (back from review), `Review`, `Submit` (multipart, optional `document`), `Decide` (`id`, `approve`, `note` ≤ 1000), `Cancel` (`id`, `note`), `EndEarly` (`id`), `Attach` (`id`, `document`), `DeleteFile` (`id`, `requestId`); GET `Detail?id=`, `Download?id=`, `Approvals`, `Off?from=&to=`; department admins: GET `Settings?id=&category=`, POST `SaveType`, `ArchiveType`; GET `Policies?id=&add=&groupId=`, POST `SavePolicy`, `DeletePolicy`, `SaveBlackout`, `DeleteBlackout`. Views `Views/ShiftTimeOff/*`. Menu: `_Navigation.cshtml` (Shifts group); heading button `ShiftTimeOffButton` view component on Shifts and Your Shifts |
| Strings | `Resgrid.Localization.Areas.User.ShiftTimeOff.ShiftTimeOff`; roster badge `Shifts.OnLeaveBadge` / `OnLeaveBadgeTitle` / `MyStatusOnLeave`; notices `ContentNotices` `TimeOff.*` |
| Permission | `PermissionTypes.ApproveTimeOff` (142), descriptor in `TimeOffPermissionCatalog` (no row: department admins; actions 0, 1, 2 and 4, *Everyone* not offered; group lock offered). No claim: `TimeOffService.GetActorAsync` reads the row on every decision |
| Rules | `TimeOffRules` (`Validate`, `MeasureHours`, `AutoApproves`, `EscalationDue`, `CanMemberCancel`, `CanEndEarly`; `MaxRetroDays` 14, `MaxRequestDaysCap` 366, `MaxRangeDays` 93) and `TimeOffAuthority` (`IsPolicyApprover`, `CanOverride`, `DecideRights`, `SeesDetails`, `CanRecordFor`) in `Resgrid.Model/TimeOff` |
| Services | `ITimeOffService` / `TimeOffService` (types, policies, blackouts, requests, decisions, files, slot claims, sweep, notices); shared leave record `IMemberLeaveService.SyncTimeOffAsync` / `RemoveTimeOffAsync`. Slot places are rows in `TimeOffSlotClaims`, unique per scope, date and place (`day:{groupId or 0}`, `shiftday:{shiftDayId}`), so two approvals cannot take the last place |
| Approval chain | Subject kind `SignatureSubjectKinds.TimeOffRequestApproval` (32), `TimeOffRequestApprovalSource` (available while the flag is on; submittable while pending; no amount). The approval document carries member, type, dates, rostered hours and shift days and whether a document is attached, never the reason |
| Storage | M0441 `AddMemberLeaveSourceAndDutyFlags`: `MemberLeavePeriods.Source` (0 Manual, 1 TimeOff), `TimeOffRequestId` (one period per request), `PausesTraining`, `OffDuty` (existing rows off duty except light duty). M0442 `AddTimeOff`: `TimeOffTypes`, `TimeOffPolicies`, `TimeOffBlackouts`, `TimeOffRequests`, `TimeOffDecisions` (append only), `TimeOffRequestFiles` (base64 content, at most 5 MB), `TimeOffSlotClaims`. SQL Server and PostgreSQL; no foreign keys; purged with the department |
| Enums (append only) | `TimeOffRequestStates` 0 Draft (reserved), 1 Pending, 2 Approved, 3 Denied, 4 Cancelled, 5 Withdrawn; `TimeOffDecisionOutcomes` 0 Submitted, 1 Approved, 2 Denied, 3 Withdrawn, 4 Cancelled, 5 AutoApproved, 6 Escalated, 7 SentToChain, 8 RecordedBySupervisor, 9 Edited; `TimeOffApprovalModes` 0 Supervisors, 1 ApprovalChain; `TimeOffCategories` 0–12; `TimeOffRefusals` 0–17 |
| Flag | `Shifts.TimeOff` (`FeatureFlagKeys.ShiftsTimeOff`), seeded on globally by M0442; read fail-closed |
| Worker | 7 **Staffing Scheduler** (`StaffingScheduleTask`, every 5 minutes), third phase after staffing schedules and shift staffing: `TimeOffSweepLogic` → `TimeOffService.SweepAsync` (leave staffing at the start, return staffing at the end only when the member's latest staffing is the one the leave wrote, escalation once; looks back 14 days, 200 requests a pass) |
| Workflow triggers | 327 `TimeOffRequested`, 328 `TimeOffDecided`, 329 `TimeOffCancelled` (family `time_off_event`); see [Workflows](workflows.md#trigger-event-types) |
| Audit log types | `TimeOffTypeChanged`, `TimeOffPolicyChanged` (also blackouts), `TimeOffDecidedOutsideChain` (ids, states and dates; never the reason); the leave record writes `MemberLeavePeriodChanged` |
| Advanced Data Protection | Catalog 41, Personnel family: `TimeOffRequests.Reason`, `TimeOffDecisions.Note`, `TimeOffRequestFiles.FileName` and `Content` |
| Notifications | Content notices (push, e-mail, text) with push code `TO:` + request id, linking `/User/ShiftTimeOff/Detail?id=` |
| v4 API | `api/v4/TimeOff` (policy `Shift_View`; 404 while the flag is off; local dates `yyyy-MM-dd`, local times `HH:mm`): GET `GetTimeOffTypes`, `GetMyTimeOff?from=&to=` (default 90 days back to a year ahead, at most 1,098 days), POST `PreviewTimeOff` and `SubmitTimeOff` (`TimeOffTypeId`, `StartDate`, `EndDate`, `IsPartial`, `FromTime`, `ToTime`, `Reason`, `ForUserId` to record for a member), POST `AttachTimeOffFile` (multipart `TimeOffRequestId`, `file`), POST `CancelTimeOff` (`TimeOffRequestId`, `Note`), POST `EndTimeOffEarly`, GET `GetTimeOffRequest?id=`, GET `GetTimeOffFile?id=`, GET `GetTimeOffApprovalQueue`, POST `DecideTimeOff` (`TimeOffRequestId`, `Approve`, `Note`), GET `GetEmployeesOff?from=&to=` (at most 93 days). Also `Security/GetCurrentUsersRights` → `CanApproveTimeOff`, and `OnLeave` on Shifts roster rows |
| Data download | GDPR export section `time_off.json` (`TimeOffGdprExportSection`) |
| Admin Assist | Capability `shift-time-off`, permission `permission.ApproveTimeOff` |
