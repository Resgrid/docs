---
sidebar_position: 4
title: Tasks
slug: /web-app/workforce-pro/tasks/
---

# Tasks

**Tasks** track follow-up work: replace a cracked hose, fix a bay door, call a property owner back, close a corrective action from an inspection. Each task has a number (for example `TSK-2026-000012`), a category, a priority, a due date and who it is for. A task can repeat on a schedule, come from a call, an inspection violation, a failed checklist item or a Records corrective action, wait for a second member to verify it, and become a Readiness Pro work order.

:::note Workforce Pro add-on
Tasks are part of the [Workforce Pro add-on](./index.md). A seat is needed to **manage** tasks, not to do them.

- Any active member can create a task for themselves and claim, start, block and complete the tasks given to them, with or without a seat.
- Assigning tasks to others, the board, recurring tasks, reports, verifying, and reassigning or cancelling other members' tasks need the **Manage tasks** permission **and** your own [Workforce Pro seat](./seats.md).
- When Workforce Pro lapses, tasks become read-only. See [Read-only after a lapse](#read-only-after-a-lapse).
:::

**Where to find it:**

- **Tasks** in the left menu, below **Shifts**. The page strip has **My tasks**, then **Board**, **Recurring** and **Reports** for task managers, and **Categories** for department admins. **New task** is at the top right.
- The **Tasks** panel on a call (**Dispatch → View call**), on each violation of an [inspection](../records/inspections.md) and on a [checklist](../checklists.md) run whose items open tasks.
- The **Task** cell of a corrective-action row in [Records](../records/overview.md).
- The **My tasks** and **Task board** widgets on the [home dashboard](../dashboard.md), and **My tasks** on the [Calendar](../calendar.md).
- **Tasks** in the [Responder app](/apps/responder). See [Responder app](#omni).

![My tasks for a captain: three tasks assigned to him (one overdue), five unclaimed tasks for his group, roles and unit, two tasks he created and an empty Record work lane](/img/web-app/workforce-pro/tasks-my-tasks.png)

## Who can do what

| Who | What they can do |
|---|---|
| **Every active member** | See the tasks they are for, created, claimed or completed. Create a task for **Myself**. Claim a shared task. Start, block, unblock, comment on, attach files to and complete the tasks given to them. Edit and cancel their own self tasks. No seat needed. |
| **Task managers** (**Manage tasks** and their own seat) | Create tasks for people, roles, groups and units. Reassign, cancel and reopen other members' tasks. Verify or send back completed tasks. Use the **Board** and its bulk actions, **Recurring** and **Reports**. Skip a recurring occurrence. Promote a task to a work order. |
| **Department admins** (with their own seat) | Everything above, plus **Categories**. |

**Manage tasks** defaults to department and group admins. Change it on **Security & Permissions** ([Manage tasks](../security-permissions.md#workforce-pro)). With **Group only** ticked, a task manager manages only the tasks of their own groups: the group, its members and the units stationed in it.

A member who holds Manage tasks but no seat sees: *You hold the Manage tasks permission but no Workforce Pro seat, so the board and assigning tasks to others are not available to you.* Their own tasks keep working.

## Who a task is for

| For | Who does it |
|---|---|
| **Myself** or a **person** | That member. |
| A **role** | Any member who holds the role. |
| A **group** | Any member of the group. |
| A **unit** | Any member staffed on the unit at the time. |

A task for a role, group or unit is **one** task, shown in **My roles, groups and units** for everyone it is for. The first member to select **Claim** takes it. If two members claim at once, one wins and the other is told *Someone else changed this task first.* **Release** gives a claimed task back.

Crews and on-duty crews as audiences are not available yet.

## Task states

| State | Meaning |
|---|---|
| **Open** | Not started. |
| **In progress** | Claimed or started. |
| **Blocked** | Waiting on something. **Block** asks *Why is it blocked?*; **Unblock** returns it to work. |
| **Done** | Completed. In a category that needs verification, it waits in **Awaiting verification**. |
| **Verified** | A task manager checked the work. |
| **Cancelled** | Cancelled with a reason, skipped (a recurring occurrence) or promoted to a work order. |

- **Send back** (a task manager, on a task that is Done and waiting for verification) returns it to **In progress** with *What still needs to be done?*
- **Reopen** (a task manager) returns a Done, Verified or Cancelled task to **Open** with a reason.
- Every step is on the task's **Timeline**: who did what, and when. The timeline is never edited.

## Create a task

1. Select **New task**.
2. Enter a **Title**, for example *Replace the cracked hose on Engine 2*.
3. Add a **Description** if you need one, and choose the **Category**, **Priority** (*Category default*, Low, Normal, High or Urgent) and **Due** (department time; leave it empty for no due date).
4. Choose who it is **For**. Without Manage tasks and a seat, the only choice is **Myself**: *Tasks you create here are yours.*
5. Select **Save**. The page says *Task created.* When the task is for someone else, the members it is for are told *Task assigned:* and the title.

To change who it is for later, a task manager uses **Reassign** on the task page.

![New task form with title, description, the Corrective action category, a due date and Engine 3 chosen under For](/img/web-app/workforce-pro/tasks-new-task.png)

## My tasks

**My tasks** shows four lanes, overdue first:

| Lane | What is in it |
|---|---|
| **Assigned to me** | Tasks for you, and shared tasks you claimed. |
| **My roles, groups and units** | Unclaimed tasks for a role, group or unit you belong to. Claim one to take it on. |
| **Created by me** | Tasks you asked others to do that are still open. |
| **Record work** | [Records](../records/overview.md) work assigned to you (complete, review, correct, attach or acknowledge a record). It is read-only here: **Open the record** and do the work on the record itself. |

Each lane shows up to 50 tasks (*Showing 50 of 63.*).

## Complete a task

1. Open the task and select **Complete**.
2. Fill in what the category asks for:
   - **Completion note**: optional, or required when the category says so.
   - **Photo**: a PNG or JPEG up to 10 MB, or a photo already attached to the task. Required when the category says so.
   - **Signature**: the form shows *I completed this task as recorded.* Completing signs the task with your account. With **Signature with identity check**, you confirm who you are again first.
3. Select **Complete**, or **Sign and complete** when the category asks for a signature.

A completion signature is an [e-Sign](../signatures/index.md) signature over the task as completed (the task, its completer, the note and the photo). Its check reads **Matches** while the task stays as signed, and **Content changed** once the task is reopened or its photo is gone.

**Files:** any member who can see a task can **Attach a file** (PNG, JPEG or PDF up to 10 MB, at most 50 per task). Photos are re-saved without location or device details. When the server does not scan files, a file is stored and marked **Not scanned**, as for checklist evidence.

![Task page for an overdue corrective action with the Complete form open: a required completion note, an optional photo and the signature statement above Sign and complete](/img/web-app/workforce-pro/tasks-detail-complete.png)

## Categories {#categories}

A category sets a task's completion rules, reminders and escalation. **Tasks → Categories** (department admins). The first time tasks are used, four built-in categories are added. You can edit them:

| Category | Built-in rules |
|---|---|
| **Corrective action** | High priority, needs verification, completion note required |
| **Maintenance** | None |
| **Administrative** | None |
| **Follow-up** | None |

| Field | What it does |
|---|---|
| **Name**, **Badge color**, **Sort order** | How the category shows in lists. |
| **Default priority** | Used when a task's priority is *Category default*. |
| **Needs verification** | A completed task waits until a task manager verifies it. |
| **The verifier must not be the member who completed it** | Separation of duties for verification. |
| **A completion note is required** | The member writes what was done. |
| **A photo is required to complete** | The member attaches a photo when completing. |
| **Signature to complete** | *No signature*, *Signature* (signed with the member's account) or *Signature with identity check* (the member confirms who they are again first). |
| **Due-soon reminder, minutes before due** | Default 60. 0 sends no due-soon reminder. Members are always told when a task is due. |
| **Escalation** | Up to five steps. Each step notifies once, when a task is still open that many minutes after it was due. Notify a person, a role, a group or the department administrators. |
| **Archive this category** | An archived category stays on its tasks but cannot be chosen for new ones. |

![Editing the Corrective action category: high default priority, verification by a different member, a required note, a signature, a 240-minute due-soon reminder and two escalation steps](/img/web-app/workforce-pro/tasks-category-edit.png)

## Reminders and escalation

The Workforce Pro sweep runs every 5 minutes. For each open task with a due date it sends, once each:

| Notice | Who gets it |
|---|---|
| *Task due soon:* (the category's minutes before due) | The member doing it, or every member of an unclaimed role, group or unit. |
| *Task due now:* | The same members. |
| *Task overdue:* | The member who created it, when someone else is doing it. |
| *Task escalated:* (each escalation step) | The step's person, role, group or department admins. |
| *Task needs an owner:* | The creator, when the member doing it is no longer active. The board counts the task under **Needs an owner**. |

Notices follow each member's [notification settings](../notifications.md) (push, SMS, email). They carry the task's title and a link, never its description or notes. Deleted, disabled and hidden members are skipped.

## The board {#board}

**Tasks → Board** (task managers with a seat) shows every open task in the department, or in your groups with **Group only**.

- **Tiles**: **Open work**, **Overdue**, **Blocked**, **Needs an owner** and **Awaiting verification**. Select a tile to filter the list.
- **Filters**: **State**, **Category**, **Who it is for** (member, role, group or unit), **Overdue only**, **Needs an owner only**.
- **Bulk action**: tick tasks, choose **Reassign** (and **Reassign to**) or **Cancel task** (with a reason), and select **Apply to selected**. Up to 100 tasks at a time. A task that changed since the board loaded is skipped and reported: *2 tasks were not updated: …*

![Task board with the Open work, Overdue, Blocked, Needs an owner and Awaiting verification tiles, the filters, the bulk action bar and the department's open tasks, overdue ones first](/img/web-app/workforce-pro/tasks-board.png)

## Recurring tasks {#recurring-tasks}

**Tasks → Recurring → New recurring task** (task managers with a seat) creates a task on a schedule.

| Field | What it does |
|---|---|
| **Title**, **Description**, **Category**, **Priority**, **For** | Copied into each task. |
| **Repeats** | Every shift, Daily, Weekly, Monthly, Quarterly, Every six months or Yearly. |
| **Times of day** | 24-hour times, comma separated (`08:00, 17:00`). Not used for Every shift. |
| **Days of the week** | For Weekly. None ticked means every day. |
| **Day of the month**, **Month** | For monthly and rarer schedules. |
| **Shift** | For Every shift: a [static shift](../shifts.md#static-shifts) or a [shift](../shifts.md). A task opens when each day of that shift starts. |
| **Time zone**, **Starts on**, **Ends on** | When the schedule runs. |
| **Due after (minutes)** | How long after each occurrence starts the task is due (up to 30 days). |

- Each occurrence becomes a task about a week ahead. The recurring task's page lists the **Next occurrences** and the **Open occurrences**.
- Each new occurrence is assigned to the recurring task's audience: they are told *Task assigned:* and the title, once per occurrence.
- **Skip** (on the recurring task's page or the task) cancels one occurrence. It is kept as *skipped* and never created again.
- An occurrence still open when the next one starts stays open and shows as overdue.
- **Pause** cancels the future occurrences nobody has touched. **Resume** starts again from now; missed occurrences are not created.

![Recurring task form for a weekly SCBA bottle and mask check for Station 1, every Monday at 08:00, due 480 minutes later](/img/web-app/workforce-pro/tasks-recurring-edit.png)

## Where tasks come from {#sources}

A source keeps a link both ways: the task shows its **Source**, and the source lists its tasks.

| Source | Where | What is filled in |
|---|---|---|
| **Call** | **Tasks** panel on **Dispatch → View call** → **Create task** | Title *Follow-up for call 26-0412*; the task opens the call. |
| **Inspection violation** | The **Tasks** box under each violation on an inspection → **Create task** | Title *Corrective action for violation …*, the violation's due date, and its corrective action as the description. |
| **Failed checklist item** | Opened by Resgrid when the run is submitted (see [below](#failed-checklist-items)). Listed in the **Tasks** panel of the run. | Title *Tire pressure: failed check*, the item's category and audience, and the failed answer's note as the private description. No due date. |
| **Records corrective-action row** | The **Task** cell of a saved row → **Create task** (opens in a new tab) | The row's action as the title (or *Corrective action from* the record), its **Due** date (end of that day) and its **Owner** when that member is active. |

The corrective action of a violation and a row's text are copied only when you can read them in plain text. A protected value is not copied: *The source's text is protected, so it was not copied into the description.* The title then stays generic.

You need to see the call, inspection, run or record to create a task from it. Without Workforce Pro the panels and the **Create task** button are not shown, and a Task cell stays empty.

### Failed checklist items {#failed-checklist-items}

In the [checklist](../checklists.md) editor, each item has the options **Open a Workforce Pro task on failure**, **Task category** and **Task for**:

| Task for | Who gets the task |
|---|---|
| **The member who submitted the run** | The default. |
| **The checklist's assignee** | Whoever the schedule assigned the check to; the submitter for an on-demand or unassigned run. |
| **A role** | Any member of the chosen **Role**. |

- When the run is submitted, each failed item with the option opens **one** task, created by Resgrid. Submitting again, or a retry, never opens a second one.
- The members it is for are told *Task assigned:*. If the audience no longer resolves (a deleted role, an inactive member), the task goes to the submitter.
- The run's page lists the tasks its items opened.
- Nothing is opened for runs submitted while Workforce Pro was not active, also after you buy it.

### Records corrective-action rows {#records-corrective-action-rows}

The **Task** field is on the corrective-action rows of three Records templates: *Incident / Near Miss* (Industrial), *After-Action Report / Improvement Plan* (Exercise) and *Corrective action* (Incident support).

1. Save the record, so the row exists.
2. In the row's **Task** cell, select **Create task**. The task form opens pre-filled.
3. Save the task. The cell shows the task's number, title and live state, with *opened from this row; saved with the record*. It is stored on the record's next save.

A viewer who cannot see the task sees its number only.

## Promote to a work order {#promote-to-a-work-order}

With the [Readiness Pro](../work-orders.md) add-on, a task manager can turn open work into a work order: **Promote to work order** on the task page.

- The work order is a *Corrective* work order with the task's title, description and due date, and the task number at the end of the description. Urgent becomes Emergency priority. A task for a unit or group targets that unit or group.
- The task closes as **Cancelled** (promoted) and shows **Work order** with the work order's live status.
- Without Readiness Pro the button is not shown: *Promoting to a work order needs Readiness Pro maintenance.*

## Reports

**Tasks → Reports → Task completion and overdue** (task managers with a seat).

- Choose **From**, **Until** (up to a year) and **Group by** owner or category.
- Columns: **Created**, **Due**, **Completed**, **On time**, **Late**, **Overdue** (due in the range and still open), **Cancelled** and **Average hours to complete**.
- **Download CSV** or **Download Excel**. Counts only: descriptions and notes are never included.
- A range with more than 20,000 tasks counts the first 20,000.
- **Schedule it**: under **Profile → Reporting**, add a scheduled report of the type **Task completion and overdue**. It is emailed as a PDF for the last 30 days by owner, counts only. Only members with Manage tasks (and their seat while licensed) can schedule it; a group-locked manager gets their own groups.

## Dashboard widgets

| Widget | What it shows | Who can add it |
|---|---|---|
| **My tasks** | Your open tasks, assigned to you or waiting in your roles, groups and units, overdue first. | Every member, while Tasks is available |
| **Task board** | Overdue, blocked and ownerless tasks across the department, and those awaiting verification. | Members with Manage tasks. Without a seat it says *The task board needs a Workforce Pro seat for you.* |

Both are in the **Planning** group of the widget gallery. Department admins see them as locked cards while the add-on is not bought.

## Calendar

On the [Calendar](../calendar.md), tick **My tasks** above the calendar to show your open tasks on their due dates: tasks for you, tasks you claimed, and unclaimed tasks for your roles, groups and units. Tasks without a due date are not shown. The tick appears while Tasks is available.

## Protected data

In a department with [Advanced Data Protection](../data-protection.md):

- **Protected**: the description, comments, completion, block, cancel and send-back notes, recurring task descriptions, and every file.
- **Always readable**: the title, number, category, priority, state, who it is for, source and dates. Keep personal details out of the title.
- The task page shows *This department protects task text. Unlock protected data to read the description, notes and comments.* Select **Unlock protected data** to read them or to edit the description.
- Notifications, reports, workflow events and the dashboard never carry protected text.

## Read-only after a lapse

| State | Tasks |
|---|---|
| **Not available** (`Workforce.Pro` or `Workforce.Tasks` off) | The menu item, panels and widgets are hidden and the pages answer *not found*. Nothing is deleted. |
| **Licensed**, or **payment failed** within the 7-day grace | Full. During the grace, department admins see *A Workforce Pro payment failed. Tasks keep working until* the end date. |
| **Not licensed** (never bought, cancelled or lapsed) | **Read-only**: *Workforce Pro has lapsed: tasks are read-only. Every task you could open before can still be opened and read; nothing can be added or changed.* No reminders, escalation or recurring tasks. The board is not available; task managers can still read the recurring tasks and the report. |

When Workforce Pro comes back, nothing is replayed: missed occurrences and reminders are not sent late.

## Responder app {#omni}

The Responder app has **Tasks** while Tasks is available:

- **My tasks** with the same four lanes. Record work opens the record.
- A task's page with its description (or the unlock prompt), timeline and the steps you may take.
- **New task**: for yourself, or for a member, group or unit if you are a task manager with a seat.
- Claim, start, block, complete, comment and create work offline. They are sent when the device reconnects.
- **Complete** with a photo from the camera or library, and add photos to a task. Photos need a connection.
- The **Board** on tablets.
- Read-only after a lapse.

A task whose category asks for a signature is completed on the web: Omni says so and does not complete it. Reassigning and editing are on the web too.

## Setup examples

| Organization | How they use it |
|---|---|
| **Career fire** | *Corrective action* with verification for apparatus defects. A recurring task *Check SCBA bottles* for Engine 1, repeating Every shift on the A shift. The battalion chief watches the board for overdue work. |
| **Volunteer fire** | Self tasks for members (*Renew driver's licence copy*). Officers assign station chores to the station group; one member claims each. |
| **EMS** | *Follow-up* tasks from calls (*Return the borrowed backboard to County General*). Monthly recurring *Restock the supervisor vehicle* for the supervisor role. |
| **Industrial ERT** | Inspection violations and failed *Rescue equipment weekly* items become *Corrective action* tasks with a photo required and a different verifier. Near-miss corrective actions get a task from their Records row. Escalation to the site safety lead after 24 hours overdue; promote equipment repairs to Readiness Pro work orders. |
| **SAR** | Quarterly *Check the team cache* for the logistics role. Follow-up tasks after each search. |
| **Emergency management** | Administrative tasks after an exercise, assigned to each ESF lead, with the completion report for the after-action review. |

## Technical reference

| Item | Value |
|---|---|
| Routes | `/User/Tasks/{Index,Board,View,New,Edit,Save,Command,Comment,Complete,CompleteSigned,Attach,DownloadFile,Promote,Skip,Bulk,Recurring,EditRecurrence,SaveRecurrence,SetRecurrenceActive,Reports,ReportExport,Categories,EditCategory,SaveCategory,Reopen}` (`TasksController`) |
| v4 API | `api/v4/Tasks/{GetAccess,GetMyTasks,GetBoard,GetBoardCounts,GetTask,GetCategories,GetRecordWork,CreateTask,EditTask,Claim,Release,Start,Block,Unblock,Complete,CompleteWithFile,AttachFile,GetFile,Verify,Return,Cancel,Reopen,Reassign,Comment,Promote,SkipOccurrence,GetRecurrences,GetRecurrence,SaveRecurrence,SetRecurrenceActive,Bulk,GetLinkedTasks,GetSourceDraft,GetCompletionReport}`. Refusals as ProblemDetails with the code (402 `WorkforceProRequired`, 403 `SeatRequired`). `Security/GetCurrentUsersRights` adds `TasksOffered`, `HoldsWorkforceProSeat`, `CanManageTasks`. |
| Feature flags | `Workforce.Pro` and its child `Workforce.Tasks` (seeded off by M0428). See [Feature flags](../../reference/feature-flags.md). |
| Permission | `PermissionTypes.ManageTasks` (139), default department and group admins, group lock offered |
| Gate | `IDepartmentTasksService` with `WorkforceProAccessService`: reads need the flags and an active member; writes need the add-on licensed; managing needs Manage tasks and the acting member's seat (D33) |
| Worker | 103 *Workforce Pro Sweep*, every 5 minutes: reminders, overdue, escalation, owners no longer active, recurrence occurrences (7-day horizon), the add-on state events |
| Migrations | M0428 (tasks, categories, events), M0431 (recurrences and files) |
| Numbering | `TSK-{year}-{sequence}` in the department's local year |
| Signatures | `SignatureSubjectKinds.DepartmentTaskCompletion` (30); L2 needs a fresh step-up (Signatures area); verified by recomputing the completion artifact |
| Report | `ReportTypes.DepartmentTaskCompletion` (18); scheduled delivery from Profile (`DepartmentTaskScheduledReportService`, Manage tasks only) |
| Sources | `DepartmentTaskSourceKinds` Manual, ChecklistItem, RecordRow, InspectionViolation, Call, Recurrence. Checklist item options `CreateTaskOnFail`, `TaskCategoryId`, `TaskAudience` (Submitter, ChecklistAssignee, Role), `TaskAudienceRoleId`. Records field `RmsFieldType.TaskReference` (25) |
| Calendar | The Calendar's **My tasks** layer (`IDepartmentTasksService.GetCalendarAsync`, up to 93 days) |
| Dashboard | Widgets `tasks.mine`, `tasks.overdue`; access check `WorkforceTasksUsable` |
| Workflow triggers | 307–311 `task_event.*` (Task assigned, overdue, completed, verified, cancelled). See [Workflows](../workflows.md#workforce-pro-triggers). |
| Audit | *Task Category Changed*, *Task Reassigned*, *Task Cancelled By Manager*, *Task Reopened*, *Recurring Task Changed*, *Task Promoted To Work Order*. Routine steps are timeline events, not audit rows. |
| ADP | Catalog version 40 (task free text and files) |
