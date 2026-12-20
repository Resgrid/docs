---
sidebar_position: 10
title: Bids and seniority
slug: /web-app/workforce-pro/shift-bids/
---

# Bids and seniority

**Bids and seniority** lets members choose, in seniority order, the vacation days, shift assignments, relief days or positions your department offers. You keep a **seniority list** (each member's seniority date, rank and list number), set up a **bid round**, and open it. Resgrid gives each member a turn in order, sends them a notice when it is their turn, and applies every pick as soon as it is made: vacation picks book approved time off, shift picks move the member on the standing roster, relief picks set their relief group, and position picks seat them in the position. A turn that runs out passes to the next member, and every pick, skip and void is kept in an append-only ledger.

:::note Workforce Pro add-on
Bids and seniority is part of the [Workforce Pro add-on](./index.md). Running rounds and editing the seniority list needs a [Workforce Pro seat](./seats.md); members bid in the rounds they are part of without one.
:::

:::caution Resgrid orders; your department confirms
Resgrid orders members and applies picks from the dates, ranks and rules **your department** enters. It does not decide what seniority means under your contract, labor agreement or policy. Check the seniority list and each round's setup before you open it.
:::

Operators roll the feature out with the flag `Workforce.Bids` (seeded off; it needs `Workforce.Pro`). While it is off its pages and API routes answer *not found* and nothing is deleted. See [Feature flags](../../reference/feature-flags.md).

## Who can do what

| Action | Who |
|---|---|
| See **My bids**, open a round you are in, pick on your turn, finish your turn | Any active member who is a bidder in the round |
| See **Rounds**, a round's board and the **Seniority list** | Members with **Manage bids and seniority** (department admins by default) |
| Set up, open, pause, resume, close or cancel rounds; skip a bidder, extend a turn, record a pick for a bidder, void a pick; edit the seniority list, ranks and tie-breaks | **Manage bids and seniority** *and* the acting member's own Workforce Pro seat |

Set who holds **Manage bids and seniority** under **Department → Security**. See [Permissions](../security-permissions.md).

## Seniority list {#seniority-list}

Open **Shift bids → Seniority list** in the left menu. Members are listed most senior first, in the order a round that puts rank first would use.

![Shift Bids dashboard showing active bid rounds and member bidding controls](/img/web-app/workforce-pro/shift-bids.png)

![Seniority list ordered by rank, seniority date, and tie-break rules](/img/web-app/workforce-pro/shift-bids-seniority.png)

- **Seniority date**: enter it for each member. When it is blank and **Use the employment start date** is on, Resgrid uses the member's employment start from [Business Ops workforce records](../business-ops/workforce.md) when your department uses them, otherwise the service start date from [Time and pay](./time-and-pay.md#members-and-rates). The list shows where a default date came from.
- **Rank**: the member's rank. Ranks have an **order** (1 is the highest); rounds ordered by *rank, then seniority* bid every rank 1 member before any rank 2 member, and so on. Members without a rank come after every rank.
- **List number**: an optional number your department uses to break ties (lower first).
- **Tie-breaks**: when two members have the same rank and seniority date, the tie-breaks decide, first to last: list number, employment start (earlier first) and name. A full tie falls back to a fixed internal order so the list never changes between views.

Every change to a date, rank, list number, rank definition or the tie-breaks is written to the audit log with the before and after values.

Other Workforce Pro features read the same order. The [Hiring Assistant](./hiring-assistant.md) seniority ranking lists use it too.

## Bid rounds {#rounds}

Open **Shift bids → Rounds** and choose **New round**.

| Setting | What it does |
|---|---|
| **Kind** | **Vacation** (days off), **Shift assignment** (a standing shift, or a group on it), **Relief day** (a relief group on one of your [relief rules](../shifts.md#relief-kelly-days)) or **Position** (a seat in a shift position). |
| **Who bids** | Everyone in the department, or members of chosen groups, shifts (on the standing roster) or roles. Only active members get a turn. |
| **Order by** | **Seniority**, or **Rank, then seniority**. |
| **Separate orders** | **One order for everyone**, or a separate order **within each shift** or **within each group**. Separate orders run side by side: each has its own member on turn. |
| **Opens** | When the round opens by itself. Leave it blank to open by hand. |
| **Deadline** | When the round closes. Anyone who has not finished is skipped with the reason *round closed*. |
| **Turn length** | How long each member has (5 minutes to 7 days). A turn never runs past the deadline. |
| **When a turn runs out** | **Skip the member**, or **Move the member to the end** once (a second timeout skips them). |
| **Picks per member** | How many picks each member makes in the round. |
| **Notify members** | Sends a notice when the round opens and when each member's turn starts or runs out. |

**Vacation** rounds also have a **period** (the first and last day members can pick), the **time off type** each pick books, the **fewest and most days per pick**, the **most days per member** across the round, and **places per day**: how many members can be off on the same day, counted across the department, each group or each shift. Turn on **Count approved time off already booked** to include time off approved outside the round.

**Shift assignment** and **Position** rounds have an **applies from** date and the **choices**: the shifts (and groups on them) or the positions offered, each with an optional number of places. A member can take a position seat when they are on that shift's standing roster on the applies-from day and hold a role the position accepts.

**Relief day** rounds offer the relief groups of one relief rule.

A draft can be edited freely and deleted. Once it is open, only the name, the deadline, the turn length (for turns not yet started) and notices can change.

### Running a round {#running}

Open the round from **Rounds**. The board shows:

- **Order preview** (draft) or **Bidders** (open): each member's place, seniority date, rank order, status and picks, with the member on turn and when their turn ends. The order is fixed when the round opens.
- **Choices**: places taken and left.
- **Ledger**: every pick, finish, skip and void in order, with who made it and whether it was made on a member's behalf. Entries are never changed.

Commands: **Open round** (or **Schedule round** when it has an opening time), **Pause** (the turn clock stops; resuming adds the paused time back to the current turn and the deadline), **Resume**, **Close round**, **Cancel round** (nobody else gets a turn; picks already made stay unless you void them), and for each bidder **Skip**, **+1 hour** and **Finish turn**. **Record a pick** enters a pick for the member on turn, for example one given by phone; it is marked *on behalf*.

**Void** undoes a pick's change (cancels the booked time off, moves the member back to their previous shift or group, removes the position seat, or restores their previous relief group) and adds a void entry. While the round runs, the member gets another turn at the end of their order.

The board refreshes by itself while the round runs.

## Bidding {#bidding}

Members open **Shift bids** in the left menu (or the **Bids** tab of the Shifts workspace). **My bids** lists the rounds they are in, their place, and whether it is their turn. On their turn:

- **Vacation**: choose a first and last day. The page shows places left on each day of the period; a full day cannot be picked. The pick is checked against the round's limits and the member's leave balance, then booked as approved time off.
- **Shift assignment, Relief day, Position**: choose one of the offered choices with places left. A shift pick is checked against your [labor rules](../shifts.md#labor-rules): a rule that blocks stops the pick; warnings are shown.

A pick uses one of the member's picks. When they have used them all, or choose **Finish my turn**, the next member's turn starts. Submitting the same form twice records the pick once.

In the Resgrid **Responder** app, the notice opens the member's turn and they can pick there. See [Responder](../../apps/responder.md).

## Fairness {#fairness}

Nobody is passed over silently. Every member who does not pick on their turn has a ledger entry saying why: *turn timed out*, *turn timed out, moved to the end*, *skipped by a manager*, *round closed*, *round cancelled* or *no longer an active member*. A member who leaves the department while waiting is skipped when their turn comes.

## Read-only after a lapse {#read-only-after-a-lapse}

While Workforce Pro is **not licensed**, rounds and the seniority list are read-only: everything can be opened, nobody can pick, and turn timers, scheduled openings and deadlines wait. When the add-on comes back, timers resume from where they are: a turn that ran out in the meantime passes to the next member on the next sweep.

## Workflow triggers

Prefix `bid_event`, `user.*` = the member whose turn or pick it is. **Bid round opened**, **Bid turn started**, **Bid picked** and **Bid round closed**. See [Workflows](../workflows.md#workforce-pro-triggers).

## Setup examples

- **Annual vacation round**: kind Vacation, period 1 June to 31 August, one pick of 1 to 14 days, at most 2 members off per day within each shift, separate orders within each shift, 24-hour turns, skip on timeout, deadline two weeks after opening.
- **Shift re-bid**: kind Shift assignment, who bids: members of the shifts being re-bid, order by rank then seniority, applies from the first day of the next schedule, each shift offered with its number of places.
- **Relief group pick**: kind Relief day, the relief rule for one shift, one order for everyone on that shift, move to the end once on timeout.

## Technical reference

| Item | Value |
|---|---|
| Migration | M0460 (the seniority, round, option, bidder, pick-ledger and position-holder tables, the time-off source key, the flag seeded off) |
| Feature flag | `Workforce.Bids` (needs `Workforce.Pro`) |
| Permission | `ManageShiftBids` (153) |
| Web pages | `ShiftBidsController`: `/User/ShiftBids/{Index,Turn,Rounds,Round,Edit,Seniority}` |
| v4 API | `api/v4/ShiftBids/`: member `GetAccess`, `GetMyRounds`, `GetTurn/{roundId}`, `Pick`, `FinishTurn`; manager `GetRounds`, `GetRound/{id}`, `SaveRound`, `DeleteDraft/{id}`, `OpenRound/{id}`, `PauseRound/{id}`, `ResumeRound/{id}`, `CloseRound/{id}`, `CancelRound/{id}`, `SkipBidder`, `ExtendTurn`, `VoidPick`, `GetSeniority`, `SaveSeniority`, `SaveSeniorityPolicy`, `SaveRank`, `DeleteRank/{rankId}`. Errors are ProblemDetails with `code` (`BidsUnavailable` 404, `WorkforceProRequired` 402, `SeatRequired` / `PermissionRequired` / `MembershipRequired` 403, `NotYourTurn` / `SlotsFull` (with `fullDays`) / `Conflict` 409, `InvalidInput` 400). `Pick` takes a `requestId` so a retry records once. |
| Worker | 103 *Workforce Pro Sweep*, every tick: opens scheduled rounds, passes on turns that ran out, starts next turns and closes rounds at the deadline or when everyone has finished |
| Push | Event code prefix `BT:` on the notifications channel; the Responder app opens the round's turn page |
| Audit | `WorkforceSeniorityChanged`, `WorkforceBidRoundChanged`, `WorkforceBidRoundOpened`, `WorkforceBidRoundClosed`, `WorkforceBidPickOverridden` |
| Workflow triggers | 358–361 `bid_event` |
| Data export | Each member's seniority entry, rounds, own ledger entries and seats are in the GDPR export (`bids_and_seniority.json`) |
