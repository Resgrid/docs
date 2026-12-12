---
sidebar_position: 9
title: Hiring Assistant
slug: /web-app/workforce-pro/hiring-assistant/
---

# Hiring Assistant

The **Hiring Assistant** fills open seats in the order your department's rules set, instead of first come, first served. You keep **ranking lists** (often called callback, overtime or hiring lists): who is asked first for voluntary overtime, who is ordered in or held over when nobody volunteers, and how each offer, refusal and shift worked moves people on the list. A [callback](../shifts.md#callbacks) then offers the vacancy down the list one member at a time, posts it for bids, or force-hires the next member of a mandatory list. Every step is charged on a ledger that can be replayed if anyone questions a fill.

:::note Workforce Pro add-on
The Hiring Assistant is part of the [Workforce Pro add-on](./index.md). Managing lists, starting ranked callbacks and postings, and forced hire need the acting member's own [Workforce Pro seat](./seats.md). Members on a list need no seat: they are offered seats, bid and see their own place without one.
:::

:::caution Your rules, your confirmation
Resgrid ranks and charges by the rules **your department** enters. It does not decide what a contract, a labor agreement or the law requires. These are examples, not legal or contract advice; confirm with your agreement and jurisdiction.
:::

Operators roll the Hiring Assistant out with the flag `Workforce.HiringAssistant`, a child of `Workforce.Pro` (seeded **off**). While it is off, the list pages and API routes answer *not found*, every callback is first come, first served, and the lists and the ledger are kept. See [Feature flags](../../reference/feature-flags.md).

**Where to find it:** managers open **Callback lists** from **Shifts → Callbacks**. Ranked callbacks, overtime postings and forced hire start from a vacancy on **Callbacks**. Every member sees their own place under **My lists**, next to **My offers**.

<!-- Screenshots pending for this page: list index, list editor, ranking, ranked start preview, forced hire preview, replay, My lists, metrics. -->

## Who can do what {#who-can-do-what}

| Who | What they can do |
|---|---|
| **Manage callback lists** (156). With no saved rule: department admins. | Create, edit, archive and restore lists; set tiers and exemptions; move members on rotating and static lists; reset a list; correct a charge (never one of their own); read every list's ranking and charges, replay snapshots, verify the ledger and read the metrics. With **Manage vacancies** on the vacancy too, [force-hire](#forced-hire) from a mandatory list. |
| **Manage vacancies** (150) | Start ranked callbacks and overtime postings, for the vacancies they manage (with **Group only**, their own group's). See [Callbacks](../shifts.md#callbacks). Forced hire needs **Manage callback lists** as well. |
| **Every member** | See their own place, hours and charges on each list they are on, and their offer history, under **My lists**. Answer offers and bid on postings under **My offers**. |

Department admins always hold **Manage callback lists**. The permission has no group lock (lists are department-wide), and *Everyone* is never offered. Every change and every start also needs the add-on licensed and the acting member's own seat. Reading lists needs the permission only, so managers can still read them after a lapse.

Set the permission on the [Security page](../security-permissions.md).

## Ranking lists {#ranking-lists}

A list is a named ranking of members with its own rules:

- **Style**: how it orders members ([Styles](#styles)).
- **Seed**: most senior first or least senior first ([Seed and seniority](#seed-and-seniority)).
- **Fills**: voluntary, mandatory or both ([Voluntary and mandatory lists](#voluntary-and-mandatory-lists)).
- **Priority** (lower first, when several lists match a vacancy) and, optionally, the **shift** (platoon) the list belongs to.
- Who is on it, the charge policy, resets, new member placement, the fallback chain, escalation and automation, each described below.

Every saved change gives the list a new version. Snapshots and ledger rows record the version they used.

<!-- SHOT: /img/web-app/workforce-pro/hiring-list-editor.png | List editor with style, seed, fills, eligibility, charge policy, resets and fallback chain | /User/CallbackLists | not taken: screenshots pending -->

### Styles {#styles}

| Style | Order | What moves a member |
|---|---|---|
| **Rotating** | The rotation order: the member at the top has waited longest since they were last moved. | An outcome the charge policy's **Move if** includes sends the member to the bottom. A manager can also move a member, with a reason. |
| **Hours-based** | Fewest hours since the last reset first. Ties go by the seed, then by rotation order. | Hours, not places: every hour charged moves the member down. |
| **Seniority** | Seniority, read live: most or least senior first, by the seed. | Nothing. Outcomes and hours are recorded; places never change. |
| **Static** | A fixed order that managers set. | Only a manager's move, with a reason. Outcomes and hours are recorded and never move anyone. |

Any tie left after these is broken the same way every time, so the order never shuffles between reads.

**Hours basis** (hours-based lists):

- **Charged** (the default): the hours on the ledger: accepted hours plus charged refusals and corrections.
- **Charged plus worked**: charged refusals plus the callback and holdover hours worked on [timecards](./time-and-pay.md). Accepted hours are not counted twice. If the timecards cannot be read, the ranking goes on from the ledger alone, and the snapshot records that no worked hours were used.

### Seed and seniority {#seed-and-seniority}

The **seed** sets the first order of a new list, re-orders a rotation at a reset that does not keep its order, places members **by seniority**, and breaks ties:

- **Most senior first**.
- **Least senior first** (inverse seniority, as many forced-hire rules use).

**Seed by rank first, then seniority date** puts higher ranks ahead of lower ranks and orders each rank by seniority date. It applies to the seed order and to seniority-style lists. Off (the default), seniority date decides and rank is not used.

**Where seniority comes from.** Lists read the department's [seniority list](./shift-bids.md#seniority-list) from Bids and seniority: the seniority date entered there, else the member's employment start from [Business Ops](../business-ops/workforce.md) or the service start date in [Time and pay](./time-and-pay.md#members-and-rates) when that default is on, then the list's tie-breaks (list number, employment start, name). Rank order is the order set on the department's ranks (1 is the highest). A member with no date counts as least senior. When the seniority list changes, each ranking list takes the new order at its next membership sync.

When a member's seniority changes (a corrected start date, a new rank), seniority and hours-based lists use it at once. A rotation keeps its order and uses the new seniority at its next reset that does not keep order.

### Who is on a list {#eligibility}

Only current members of the department are on a list. Each filter left empty matches everyone:

- **Roles**: members who hold one of the roles, or a role that covers one under [role coverage](../shifts.md#role-coverage). A member who holds several of the roles is ranked once: one global ranking across the qualifiers.
- **Groups**: members of these groups.
- **Labor classes**: members in one of these [labor classes](../shifts.md#labor-classes) today.
- **Probation (days)**: members whose seniority date is fewer than this many days ago are left off (0 to 3,650; 0 means no probation). While probation is set, members with no seniority date are left off too.

Membership is brought up to date every 10 minutes and whenever a manager opens the list. A newly eligible member is placed by the list's [new member placement](#new-member-placement). A member who is no longer eligible leaves the list, with their place and this period's hours; coming back is a new placement. Exempt members stay on the list.

### Tiers {#tiers}

For tiered call shifts, turn on **Use tiers** and give members a tier from 1 to 9. Tier 1 is offered before tier 2, whatever the order inside each tier, and each tier starts a new wave. For example, a department can offer full-time staff (tier 1) before part-time staff (tier 2).

### Exemptions {#exemptions}

Exempt a member for now, with a reason: *Leave*, *Light duty*, *Training*, *Member request* or *Other*. They keep their place. Ranked callbacks and forced hire pass them over, recorded as *Exempt* on the ledger. Lift the exemption and they are offered again from where they stand.

## Charge policy ("move if") {#charge-policy}

Every outcome of an offer is written to the list's ledger. The **charge policy** decides which outcomes move a member and how many hours each one charges.

**Move if** (any of): *Offered*, *Accepted*, *Declined*, *No answer*, *Contact error* (the member could not be reached on any channel) and *Forced hire*. The default is *Accepted* and *Declined*. A move matters on rotating lists only.

**Hours charged**, per outcome:

| Outcome | Choices | Default |
|---|---|---|
| **Accepted** | Actual or None | Actual |
| **Declined** | None, Actual or Highest offered | None |
| **No answer** | None, Actual or Highest offered | None |
| **Contact error** | None, Actual or Highest offered | None |
| **Forced hire** | None, Actual or Highest offered | None |

- **Actual** is the hours of the seat offered (from its start to its end, to two decimals).
- **Highest offered** is the longest seat offered to the member in that callback. With [several vacancies offered together](#several-vacancies-at-once), a refusal is charged at the longest one.

Skips and bypasses never move anyone and charge nothing. Seniority and static lists record every outcome and its hours but never move anyone.

**Example.** A department that equalizes voluntary overtime by hours uses an **Hours-based** list with **Move if** *Accepted* and *Declined*, **Accepted** *Actual*, **Declined** *Highest offered* and **No answer** *None*. A member who takes a 12-hour seat is charged 12 hours; a member who refuses a 24-hour seat is charged 24 hours, so a refusal counts as if it had been worked; a member who does not answer is charged nothing.

:::caution
These are examples, not legal or contract advice; confirm with your agreement and jurisdiction.
:::

## Resets {#resets}

**Reset**: **Never**, **Monthly** (the first day of each month) or **Yearly** (the first day of the month you choose), at midnight department time. A reset sets every member's hours back to zero for the new period.

- **Keep order** on: the rotation stays as it is.
- **Keep order** off: the list is re-ordered by its seed (seniority).

Before every reset Resgrid seals a [snapshot](#snapshots-and-replay) of the order, as evidence of where everyone stood. Managers can also **Reset** a list by hand. Resets are audited (*Callback list reset*) and raise **Ranking list reset** (363).

**Example.** A voluntary overtime list resets every January and starts the year re-ordered by seniority; a holdover order resets every January but keeps its rotation.

:::caution
These are examples, not legal or contract advice; confirm with your agreement and jurisdiction.
:::

## New member placement {#new-member-placement}

| Placement | Where a newly eligible member goes |
|---|---|
| **Bottom** (the default) | Last. |
| **Top** | First. |
| **By seniority** | At their seniority place among the members already on the list. |
| **Average hours** | Hours-based lists only: the member is credited with the list's average hours this period, so they neither jump the list nor start far behind. |

Several members who join at the same time keep their seniority order among themselves.

## Voluntary and mandatory lists {#voluntary-and-mandatory-lists}

**Fills** says what a list ranks for:

- **Voluntary**: overtime and callbacks a member may refuse.
- **Mandatory**: mandatory overtime, holdover order and forced hire.
- **Both**: one ranking serves voluntary and mandatory fills.

Keep separate lists when your rules rank them differently, for example voluntary overtime by fewest hours and mandatory overtime by inverse seniority.

**Which list a vacancy uses.** Resgrid matches the department's active lists of the fill kind: a list bound to a shift matches only that shift's vacancies, and when a list has roles or groups, the vacancy's role (or a role that covers it) and group must be among them. The lowest **Priority** wins. The start form can pick another matching list.

## Fallback chains {#fallback-chains}

A list's **fallback chain** says where to go when the list runs out of members. Up to 5 steps, in order:

- **Next list**: carry on with another list.
- **Oncoming shift's list**: the list bound to the shift whose day starts next after the vacancy ends (the oncoming crew), with the same fills.
- **Forced hire**: force the seat from the **Mandatory list** of this list's policy, or from this list when it ranks mandatory fills too. Forced hire must be the last step.

The chain is ranked when the callback starts. Members of the next list are offered after the first list's, in new waves, and a member on several lists of the chain is offered once, from their first list. When a voluntary ranked callback or posting runs out and its chain ends in **Forced hire**, Resgrid forces the seat at once, as long as the seat has not started.

A list that uses forced hire or [escalation](#escalation) needs a mandatory list.

## Ranked callbacks {#ranked-callbacks}

From a vacancy on **Callbacks**, start a **ranked callback** instead of a first-come one. Choose:

- the **fill**: voluntary or mandatory;
- the **list**: the best match, or another matching list;
- the **mode**: **Ranked** or **Overtime posting** (the list's default).

The preview shows the chain, the members in offer order with their list place and wave, and who is passed over and why. Nothing is sent until you start.

- **One member at a time.** A ranked callback offers one member per wave unless you ask for more. Each new list of the chain and each new tier starts a new wave.
- **The usual checks apply.** Members a [callback skips](../shifts.md#starting-a-callback) (not qualified, on leave, already rostered, said unavailable, cannot be reached, not enough rest, or the member the vacancy replaces) are passed over with that reason, and exempt members with *Exempt*. Each is charged on the ledger as *Skipped* with the reason, and never moves.
- **Offers and answers** work as for any callback ([Waves and answers](../shifts.md#waves-and-answers)): the first valid accept fills the seat.
- **Evidence first.** At the start Resgrid seals a [snapshot](#snapshots-and-replay) of each chain list's ranking as used. Every offer records its list, its place on the list and its snapshot.
- Every offer, answer, no answer and contact error is charged under the list's [charge policy](#charge-policy).

<!-- SHOT: /img/web-app/workforce-pro/hiring-ranked-preview.png | Ranked callback preview with the chain, members in list order with their wave, and members passed over with the reason | /User/ShiftCallbacks | not taken: screenshots pending -->

### Several vacancies at once {#several-vacancies-at-once}

Start one ranked callback for up to 10 vacancies, for example several seats on the same day at different stations. Each member hears once, with one message for the whole batch, and picks the seat (work site or position) they want under **My offers**. Accepting one seat withdraws the member's other offers of the batch; declining declines them all. A refusal is charged once, when the member's last open offer of the batch closes, at the most hours offered to them across it.

### Overtime posting {#overtime-posting}

Post the overtime and let members bid. Every eligible list member is offered at once, and **Accept** records a bid: *Your bid is in; list order awards the seat when bidding closes.* Bidding stays open for the list's **Posting minutes** (15 to 10,080; 240 by default) and closes no later than the seat's start.

When bidding closes, Resgrid takes the bidders in list order, checks each again (already rostered, on leave, a Block labor rule) and awards the seat to the first who passes. How early a member bids makes no difference. Bidders who fail the check are recorded as skipped, with the reason; the others are told they were not awarded. If no bid wins, the posting ends unfilled and the fallback chain's forced hire, if there is one, applies.

**Example.** A department that posts voluntary overtime for a day before awarding it sets **Posting minutes** to 1,440 on an hours-based list (the *Overtime posting* preset).

:::caution
These are examples, not legal or contract advice; confirm with your agreement and jurisdiction.
:::

## Forced hire, mandatory overtime and holdover order {#forced-hire}

A **mandatory list** (Fills: Mandatory) orders who is ordered in, or held over, when nobody volunteers. Forcing a seat needs both **Manage callback lists** and **Manage vacancies** on the vacancy, the add-on licensed and your own seat (see [Who can do what](#who-can-do-what)). To force-hire on a vacancy:

1. Choose **Force hire**, then the mandatory list (or leave the vacancy's best match) and **Preview**: the member who would be forced, and everyone passed over with the reason.
2. By default the next member in list order is chosen. Members who cannot take the seat are passed over with the reason: exempt, not qualified, on leave, already rostered, said unavailable, or no longer an active member. Being unreachable never passes anyone over: a forced hire is an assignment, not an offer.
3. To choose someone else, pick the member and an **override reason**: *Supervisor choice*, *Qualification need*, *Continuity of assignment*, *Member request*, *Contract requirement* or *Other*. Every eligible member above them is recorded as *Bypassed* with that reason, and the override is audited (*Callback order overridden*).
4. [Labor rules](../shifts.md#labor-rules) are checked as for an assignment: a finding may need a reason or an override first.
5. **Force hire** fills the seat, puts the member on the shift day, ends a running callback as filled and tells the member: *You have been assigned a shift*.

A forced hire charges no hours unless the list's **Forced hire** hours say otherwise, and moves the member only when **Move if** includes *Forced hire*. Use that for a holdover or mandatory overtime rotation, where being forced sends you to the bottom.

**Holdover.** Mark the forced hire as a holdover to keep a member past the end of their shift. A holdover can be forced after the seat has started; any other forced hire must come before the start.

When the system forces a seat (an [escalation](#escalation) or the last step of a fallback chain), it takes the next member and passes over anyone a labor rule would stop.

Forced hire is audited (*Forced hire assigned*) and raises **Vacancy filled** (347, with `filled_via` *ForcedHire*) and **Forced hire assigned** (364).

<!-- SHOT: /img/web-app/workforce-pro/hiring-forced-hire.png | Forced hire preview with the next member on the mandatory list and the members passed over | /User/ShiftCallbacks | not taken: screenshots pending -->

## Escalation {#escalation}

A voluntary ranked callback can turn mandatory when the seat is still empty close to its start. On the voluntary list:

- **Escalation**: **None**, **Notify** (department admins and the admins of the seat's group get *A callback needs a forced hire*) or **Automatic** (the running callback stops and Resgrid force-hires from the mandatory list; if that cannot be done, managers are told instead).
- **Escalation lead (hours)**: how long before the seat starts (0 to 336; 4 by default).

A vacancy escalates once. The escalation is written to its [offer log](../shifts.md#offer-log) as *Escalated*.

**Example.** A department whose agreement orders in a member when overtime is still unfilled 4 hours before the shift sets **Automatic** with a lead of 4 hours.

:::caution
These are examples, not legal or contract advice; confirm with your agreement and jurisdiction.
:::

## Auto-start {#auto-start}

**Start automatically for** lets a voluntary list start ranked callbacks by itself, for:

- vacancies the [coverage look-ahead](../shifts.md#coverage-look-ahead) opens (*Staffing alert*), and
- vacancies opened from approved [time off](../time-off.md) (*Time off*).

Every 10 minutes, an open vacancy of those sources with no callback yet, starting more than 15 minutes and at most 14 days ahead, starts a ranked callback (or a posting, by the list's **Auto-start mode**) on the first matching voluntary list that auto-starts its source. A vacancy that a manager already started or stopped a callback for never restarts by itself.

The vacancies themselves still open under the [delivery settings](../shifts.md#automatic-vacancies): *Open a vacancy from staffing alerts* is off by default.

## The charge ledger {#charge-ledger}

Every placement, offer, answer, skip, bypass, forced hire, reset, manual move, removal and correction on every list is one row of the department's **charge ledger**. Places and hours are never stored: they are worked out from the ledger and the list's rules, so the same ledger always gives the same order.

- **Append only.** No row is ever changed or deleted. Each row's hash covers its content and the hash of the row before it (SHA-256), so a changed or removed row is found. The worker checks each department's ledger once a week, and **Verify** checks it on demand. Admin Assist shows a critical finding when the check fails.
- **Codes, not text.** Reasons are codes (skip, override, exemption, reset and correction reasons). Nothing on the ledger is free text.
- **Corrections.** A manager corrects a charge by adding a row that compensates for it: **Void** (the row counts for nothing: no move, no hours) or an **hours adjustment** (plus or minus; the corrected hours cannot go below zero), with a reason: *Recorded in error*, *Wrong hours*, *Grievance settlement* or *Other*. A correction applies to the period of the row it corrects, so fixing last year's charge never changes this year's hours. Nobody can correct a charge made to themself, and resets and corrections cannot be corrected. Corrections are audited (*Callback charge corrected*).
- **Manual moves.** On rotating and static lists, a manager can move a member to a place, with an override reason. Hours-based and seniority lists are ordered by their numbers and take no manual place.

## Snapshots and replay {#snapshots-and-replay}

Resgrid seals a **snapshot** of a list's ranking at every ranked or posting start, every forced hire and before every reset. It holds each member's place and every input the ordering used (tier, hours compared, hours charged, hours worked, seniority, rotation place), the list's rules as they were, and the point on the ledger it read. A snapshot is never changed, and its hash covers its content.

**Replay** answers the question a grievance asks: was this seat offered in the right order? It shows:

- whether the snapshot's hash still matches;
- whether sorting the stored inputs again under the stored rules gives the same places;
- whether reading the ledger up to the snapshot gives the same rotation places and hours;
- the **fairness check**: every member ranked above the member who got the seat must have a recorded outcome for this callback or forced hire (offered, skipped with a reason, or bypassed with a reason). Anyone without one is listed.

A member who is not in the snapshot filled the seat from another list or by hand.

## My lists {#my-lists}

Every member sees, for each list they are on:

- their place among the members who are not exempt, and how many are ranked;
- their tier, their hours this period and when the period started;
- whether they are exempt;
- their own ledger rows: offers, answers, skips, charges and corrections.

**Offer history** lists their callback offers with the list, the vacancy and the outcome. Members never see another member's place or charges. **My lists** stays readable after a lapse. A member's own data download always includes their list settings and ledger rows (`callback_lists.json`), whatever the flag or the add-on's state.

<!-- SHOT: /img/web-app/workforce-pro/hiring-my-lists.png | My lists with the member's place, hours this period and their own charges | /User/CallbackLists | not taken: screenshots pending -->

## Metrics {#metrics}

**Fill**, for a date range and one list or all of them:

- vacancies worked; filled (voluntary, by posting, by forced hire); unfilled; fill rate (filled out of filled and unfilled);
- median hours to fill, offers per fill and median minutes to answer;
- offers, accepted, declined, no answer, contact errors, skipped and bypassed;
- hours offered and hours charged by rank.

Voided rows count for nothing.

**Equalization**, for one list: each member's hours this period, the average, the spread between the most and the least, and the standard deviation. For overtime **worked** compared within each rank, see [Labor analytics → Equalization](./labor-analytics.md#equalization).

## Presets {#presets}

A new list can start from a neutral preset, then be changed. None is a named contract.

| Preset | Style and seed | Fills | Move if | Hours charged | Reset and placement |
|---|---|---|---|---|---|
| **Lowest hours** | Hours-based, most senior first | Voluntary | Accepted, Declined | Accepted actual; Declined highest offered; No answer none | Yearly in January; Average hours |
| **Seniority rotation** | Rotating, most senior first | Voluntary | Accepted, Declined, No answer | Accepted actual | Never; By seniority |
| **Holdover order** | Rotating, least senior first | Mandatory | Forced hire | Forced hire none | Yearly in January, keep order; Top |
| **Inverse seniority forced hire** | Seniority, least senior first | Mandatory | Nothing | Forced hire none | Never; Bottom |
| **Overtime posting** | Hours-based, most senior first | Voluntary | Accepted | Accepted actual | Yearly in January; Average hours; posting open 1,440 minutes |

:::caution
These are examples, not legal or contract advice; confirm with your agreement and jurisdiction.
:::

## Setup examples {#setup-examples}

- **A department that equalizes voluntary overtime by hours.** Start from **Lowest hours**, limit the list to the roles that fill overtime seats, and set **Escalation** to **Notify** 12 hours ahead with the **Inverse seniority forced hire** list as the mandatory list.
- **A department with a callback rotation per platoon.** One **Seniority rotation** list per shift, each bound to its shift, with the fallback chain **Oncoming shift's list**, then **Forced hire** from a **Holdover order** list.
- **An emergency communications center that holds dispatchers over.** A **Holdover order** list limited to the dispatcher roles; force-hire with **Holdover** marked when the next shift is short.
- **A department with tiered call shifts.** **Use tiers** on a voluntary list: tier 1 for full-time staff, tier 2 for part-time staff.

:::caution
These are examples, not legal or contract advice; confirm with your agreement and jurisdiction.
:::

## Read-only after a lapse {#read-only-after-a-lapse}

While Workforce Pro is **not licensed**, the Hiring Assistant is read-only:

- Lists, rankings, charges, snapshots, replays, metrics and **My lists** can be opened and read.
- Nothing changes: no list edits, tiers, exemptions, moves, resets or corrections, and no ranked callbacks, postings or forced hire. No charges are written, membership is not synced, nothing escalates or starts by itself, and no workflow triggers are raised.
- Scheduled resets wait and run once the add-on is back in force.
- **First-come callbacks keep working**: they are part of Shifts and free.

When the add-on comes back, nothing is replayed for the time in between.

## Audit and workflow triggers {#audit-and-workflow-triggers}

Audited in the [audit log](../security-permissions.md#audit-logs): *Callback list changed* (a list created, edited, archived or restored, or a member's tier, exemption or place changed), *Callback list reset*, *Callback charge corrected*, *Forced hire assigned* and *Callback order overridden*.

Workflow triggers: prefix `callback_event`, `user.*` = the member forced (`member_user_id`; empty for 362 and 363). See [Workflows](../workflows.md#workforce-pro-triggers).

| Trigger | When |
|---|---|
| 362 Ranking list changed | A list is created, edited, archived or restored. Tier, exemption and manual move changes are audited only. |
| 363 Ranking list reset | A list is reset, on schedule or by hand (`members_reset`). |
| 364 Forced hire assigned | A forced hire fills a vacancy: by a manager, an escalation or a fallback chain (`vacancy_id`, `member_user_id`). |

The payload carries ids, the list version and ordering, counts and times only: never a reason, hours, places or a note.

## Technical reference {#technical-reference}

| Item | Value |
|---|---|
| Migration | M0463: `CallbackLists`, `CallbackListMembers`, `CallbackListCharges` (the ledger), `CallbackChargeChainCheckpoints`, `CallbackListSnapshots`; list, snapshot, batch and posting columns on `VacancyCampaigns` and `VacancyOffers`; the flag, seeded off |
| Feature flag | `Workforce.HiringAssistant`, child of `Workforce.Pro` |
| Permissions | `ManageCallbackLists` (156) for lists; ranked starts and postings use `ManageVacancies` (150); forced hire (preview and confirm) needs both 156 and 150 on the vacancy. Refusal order: Unavailable, WorkforceProRequired, NotAllowed, SeatRequired, then the vacancy checks |
| Worker | 106 (the callbacks worker): scheduled resets every pass, membership sync every 10 minutes, posting awards when bidding closes, escalation every 5 minutes, auto-start every 10 minutes, and the ledger check once a week per department |
| Campaign modes | `FirstValidAccept` (free), `Ranked` and `Posting` (Workforce Pro) |
| Limits | 10 vacancies per batch; 5 fallback steps; tiers 1–9; probation 0–3,650 days; escalation lead 0–336 hours; posting 15–10,080 minutes; list name 100 characters |
| Audit | `CallbackListChanged`, `CallbackListReset`, `CallbackChargeCorrected`, `ForcedHireAssigned`, `CallbackOrderOverridden` |
| Workflow triggers | 362–364 `callback_event` |
| Data download | `callback_lists.json`: the member's own list settings and ledger rows |
