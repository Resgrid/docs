---
sidebar_position: 17.7
title: Shift packs
---

# Shift packs

**Shift packs** are optional tools for particular kinds of service, built on the shift schedule, calls, trainings and the calendar you already keep in Resgrid. Every pack is **free**: volunteer activity points, response-objective reports, an emergency communications (ECC) pack, EMS demand curves, an EOC pack and deployment rotation alerts for SAR and wildland teams.

**Where to find it:** open **Shifts** and choose the **Packs** tab. The hub lists the packs your department has turned on; each card opens the pack. Members see a pack only when it is on and they may use it.

![Shift Packs hub displaying Activity Points, Response Objectives, ECC, EMS Demand, EOC, and Deployment Alerts packs](/img/web-app/shift-packs/index.png)

Each pack has its own feature flag, seeded **on**: `Shifts.ActivityPoints`, `Shifts.ResponseObjectives`, `Shifts.EccPack`, `Shifts.EmsDemand`, `Shifts.EocPack` and `Shifts.DeploymentAlerts`. Turning a flag off hides that pack and its API routes (they answer *not found*); nothing is deleted. Packs also follow the Shifts module: with Shifts turned off in [Department settings](./department-settings.md), every pack is off. See [Feature flags](../reference/feature-flags.md).

:::warning Not legal advice
Several packs start from published numbers: a state's service-award point schedule, NFPA response-time standards, an APCO staffing method, NWCG assignment lengths. They are suggested starting points with their source and edition. They are not legal advice, they can be out of date, and they may not be what your jurisdiction, your plan document or your authority having jurisdiction adopted. Confirm every number before you rely on it, and change any of them to your own. Resgrid shows the same notice wherever a preset is chosen or edited.
:::

**Who sets them up:** department admins configure the ECC, EMS demand, EOC and deployment alert packs and the response objectives. The activity points program has its own permission, **Manage activity points** (see [below](#activity-points-permissions)).

## Activity points {#activity-points}

Open **Shifts → Packs → Activity points**. The tabs are **My points**, **Credits**, **Corrections**, **Service credit report** and **Program**; each member sees the tabs they may use.

Volunteer departments often credit members with **points** for calls, drills, training, stand-by and meetings, and a member who reaches the year's threshold earns a year of **service credit**, for example in a length-of-service award program (LOSAP). Activity points keep that ledger from the records Resgrid already has, and produce the annual service-credit report.

### The program

A department has one points program, set up on the **Program** tab from a preset. It has:

- **A program year**: the month the year starts (January by default). A year is named by the calendar year it starts in.
- **A threshold**: the points that earn one year of service credit.
- **Categories**: what earns points. Each category has a kind, a unit (per occurrence, per hour, or a flat amount once any credit exists), the points per unit and an optional yearly cap.
- **Members see their own points**: on by default. Members then see their own points and can ask for a correction.

| Category kind | Credited from |
|---|---|
| **Call responses** | Calls the member responded to (a status on the call's record). One credit per call. |
| **On scene** | Calls the member was on scene at. One credit per call. |
| **Training** | Completed trainings in [Trainings](./trainings/index.md). Per training, or per training hour. |
| **Drills**, **Stand-by**, **Meetings**, **Events** | [Calendar](./calendar.md) items of the types you choose for the category that the member attended. |
| **Duty shifts** | Shift days the member was on the roster for. |
| **Office**, **Other** | Manual credits only (an elected or appointed office, a disability month, anything else). |

A **call response** category can also be scored by the **share of the department's calls** the member answered instead of per call: you list tiers ("10% of the year's calls earns 25 points"), and tiers can be banded by the department's call volume ("10% below 500 calls a year, 7.5% from 500, 5% from 1,000, 2.5% from 1,500").

### Presets

- **LOSAP-style point system** is modelled on the point schedule of New York General Municipal Law §217(c) (service award programs). It credits training at 1 point an hour up to 25 (the statute scores courses by their length), drills, sleep-in or stand-by and meetings at 1 point each up to 20, an elected or appointed position 25, department responses 25 points for a share of the year's calls that depends on the call volume (10% up to 500 calls, 7.5% from 500, 5% from 1,000, 2.5% from 1,500), miscellaneous activities 1 each up to 15, fire-prevention classes 1 each up to 5, and line-of-duty disability 5 points a month (a manual credit), with a 50-point year.
- **Custom** starts with a single "call responses" category for you to build on.

:::warning Not legal advice
The LOSAP-style preset follows one state's statute as read on 2026-12-08. Your plan document, your sponsor's resolution and the current law decide what counts and how many points it earns, and a sponsor may set lower caps. Confirm every category, cap and the threshold before you use the report for service credit.
:::

### The ledger

Resgrid builds the ledger for you: **Sync credits** brings the credits for calls, trainings, calendar check-ins and shift days up to date for the year and never credits the same record twice. If a source cannot be read, or a large year reaches the run's limit, sync again to finish. Points are worked out from the program when a report is built, so changing a category's points re-prices the whole year.

- **Manual credits**: a points manager adds a credit for a member (an office, a disability month, a class Resgrid does not track) with a short label. Audited as *Activity Points Manual Credit*.
- **Corrections**: a member who thinks a credit is missing or wrong asks for a correction with a reason. A points manager approves or denies it. The ledger is never edited: an approval adds a reversal of the disputed entry and, when needed, a new credit. Audited as *Activity Points Correction Decided*.
- Program changes are audited as *Activity Points Program Changed*.

### Reports

- **My points**: a member's own points by category for the year, against the threshold.
- **Department points**: every member's points for a year, by category, with who reached the threshold.
- **Annual service credit report**: one line per member with their points after each category's cap and whether the year counts as a year of service credit. Download it as CSV, or schedule it from your profile's scheduled reports as *Annual service credit (activity points)*: it is emailed as a PDF to members who may read it.

### Who can do what {#activity-points-permissions}

**Manage activity points** (154) on the [Security page](./security-permissions.md): set up the program, sync, add manual credits, decide corrections, and read everyone's points and the service-credit report. With no saved setting, department admins only. Members read their own points when the program allows it.

Activity point credits are part of a member's data export (`activity_points.json`).

## Response objectives {#response-objectives}

Response objectives measure how quickly your department handled and answered calls against the times **you** set, and report how often each objective was met. The report never says a department "complies" with a standard: it counts calls against your own objectives.

Each objective measures one interval, in seconds, from the call's own times and its units' and members' statuses:

| Interval | From → to |
|---|---|
| **Alarm handling** | Call logged → first dispatch |
| **Turnout** | First dispatch → first unit en route |
| **Travel** | First unit en route → first unit on scene |
| **Dispatch to arrival** | First dispatch → first unit on scene |
| **Call to arrival** | Call logged → first unit on scene |
| **Staff assembled** | First dispatch → the moment the objective's minimum number of members is on scene |

An objective also has a **target share** of calls (90 means "90% of the time") and can be narrowed to call types, call priorities or the station groups dispatched (a demand zone's first-due stations).

### Presets

- **NFPA 1710 style** (career): alarm processing 64 seconds, turnout 60 seconds (EMS) and 80 seconds (fire and special operations), travel 240 seconds for the first arriving unit, and travel 480 seconds for an ALS unit (off by default), each 90% of the time.
- **NFPA 1720 style** (volunteer and combination): staff assembled by demand zone: urban 15 members in 9 minutes 90% of the time, suburban 10 in 10 minutes 80%, rural 6 in 14 minutes 80%, and remote 4 in 30 minutes 90% (off by default).
- **Custom**: a single turnout objective to build on.

:::warning Not legal advice
The presets are values in the style of the 2020 editions of NFPA 1710 and NFPA 1720; NFPA 1750 (2026) consolidates the two. Your authority having jurisdiction decides which edition, if any, applies to you, and how its times are measured. Confirm every time, share and staffing number against the edition you adopted, and change them to your own.
:::

### The report

Open **Shifts → Packs → Response objectives**. Department admins set the objectives on the **Objectives** tab (starting from a preset) and read the **Report**. Pick a date range and run the report. For each objective it shows the calls in scope, the calls with the times the interval needs, the calls left out because a time is missing, the share of calls within the time, the time at the target share (the 90th-percentile time for a 90% objective), and whether the objective was met for the period. For **staff assembled**, a call where fewer than the minimum ever arrived counts as not meeting the objective.

Download it as CSV, or schedule it from your profile's scheduled reports as *Response objectives* (the last 30 days, emailed as a PDF).

## ECC pack {#ecc-pack}

For emergency communications centers (PSAPs and dispatch centers).

- **Console positions**: adds the console positions a typical center staffs to a shift as [positions](./shifts.md#positions): call taker, fire/EMS dispatcher, law enforcement dispatcher, tactical/radio (optional), communications supervisor and communications training officer (optional). Rename or remove any of them.
- **CTO and trainee pairing**: choose the roles that mark a trainee and a communications training officer (CTO). **Pairing findings** then list every shift day ahead where a trainee is scheduled with no CTO on the same day, or on the same console position when you ask for that.
- **Staffing calculator (net available hours)**: works out how many full-time members a set of console positions takes, by the net available work hours method of the APCO Project RETAINS staffing workbook. A member's scheduled hours a year (2,080 for a 40-hour week) less vacation and holidays, sick, personal, training, military and family leave, meals and breaks give the hours each member really covers. A position's coverage hours a year (hours a day × days a week × 52 weeks × staff at once; a 24×7 seat is 8,736 hours) divided by that gives the base FTE, a turnover allowance is added on top, and the total is rounded up to whole members to hire. The deduction lines start at zero: fill them from your own leave and break history.

:::warning Not legal advice
The calculator follows the arithmetic of the APCO Project RETAINS staffing workbook (2005). It is a planning aid, not a staffing standard, and the result is only as good as the hours you enter.
:::

**Holdovers:** when a seat goes empty at shift change, a callback list of the Workforce Pro Hiring Assistant finds who can stay; the holdover list is not part of this pack.

## EMS demand {#ems-demand}

Hourly and weekday **demand curves** for EMS: how many calls start in each hour of the week on average (and the most in any one week), and how many unit-hours are committed to calls in each hour.

- Choose the weeks of history the curve averages, and optionally the call types and unit types that count.
- Enter the **units you plan to staff** in each hour of the week (or start from a flat plan with a peak-hours block). Resgrid then shows the **unit hour utilization** (UHU: committed unit-hours ÷ planned unit-hours) for every hour and for the whole week, flags hours above your high-water UHU, and suggests the units that hour would need to stay under it.

The page shows the demand curve and the UHU as charts and every hour of the week as a table; **Download CSV** exports the table. Set the history, filters and the planned units under **EMS demand settings** (with a **Quick fill** for a flat plan with a peak block).

UHU targets differ between systems; the high-water mark is yours to set.

## EOC pack {#eoc-pack}

For emergency operations centers.

- **Activation levels**: each level (for example 3 monitoring, 2 partial, 1 full activation) lists the positions it needs, the seats at once and how many **deep** you want to be in qualified people per seat (two-deep, three-deep). A position can name the role that qualifies a member.
- **Depth report**: for each level, the qualified members you have against the people the level wants, how many deep you are, the gap, and whether your people can staff every operational period of a day.
- **Operational periods**: period templates (12-hour periods at 07:00 and 19:00, 24-hour periods at 07:00) to plan the day around.

The starting structure follows the NIMS EOC style (an ICS-like section structure with three activation levels). Level names, numbers, positions and depth are yours to change.

## Deployment rotation alerts {#deployment-alerts}

For SAR and wildland teams on long [deployments](./shifts.md#emergency-recall). Resgrid counts each deployed member's days on assignment (day 1 is the first day) and sends an alert on the days you list, once per member and day. Under **Alert settings** choose who hears: **the member**, and **department admins and Manage deployments holders**. **Members on deployment** lists everyone deployed with their day count.

Alerts go out once a day, after 08:00 department time. Travel days count as assignment days, because a deployment does not record travel separately.

- The **NWCG** preset alerts on day 14 (the standard assignment length), day 21 (the days-off point of an extension) and day 28 (the end of an extension). Add earlier days if you want warning ahead.
- If several alert days are due at once (a late start, an outage), only the latest is sent.

:::warning Not legal advice
The NWCG preset follows the Standards for Interagency Incident Business Management (PMS 902, May 2025 edition), chapter 10: 14-day assignments, extensions and mandatory days off. Confirm against the current edition, your geographic-area guide and your agency's rules.
:::

## Schedule assistant (Enhanced AI) {#schedule-assistant}

With the [Enhanced AI add-on](./subscription-billing.md), the **schedule assistant** drafts suggestions where shift officers fill seats. It is advisory only: it never fills a seat, sends an offer or changes the roster. A person reads the draft and decides.

- **On an open callback** (a vacancy that is open and not started yet): **Ask the assistant** takes the members the [callback](./shifts.md#callbacks) would offer the seat to (qualification, time off, the roster, availability, contact details and labor rules already checked), orders the first 15 by how much they worked in the last two weeks and other facts, gives a one-line reason for each, and drafts the offer message. **Fill by hand** fills the seat through the usual fill step, with its own checks; *Start callback* is only a link.
- **On the coverage look-ahead** ([Shifts → Coverage](./shifts.md#coverage-look-ahead)): for up to 8 gaps ahead, it proposes move-ups and swaps from groups that stay covered and members who could fill, each checked against time off, availability, role coverage, certifications and labor rules, with links to the shift day, the vacancy or a new callback.

The model sees anonymous keys (C1, P1, G1), role names and operational facts such as hours on duty, never a member's name, ID, contact details or protected data; names are put back in Resgrid. If the model is not available, busy, out of budget or answers with something that does not check out, you get the plain order without it and a note saying so. Every result is labelled *AI draft, advisory only*. Use is metered on the department's Enhanced AI budget; a failed answer is not charged.

Turn it on with the flag `Ai.ScheduleAssistant` (a child of `Ai.Enhanced`, seeded off). Using it needs the same rights as the page it is on: managing vacancies for a callback, viewing coverage for the look-ahead.

## Canada and Ontario rule packs {#canada-and-ontario}

Canadian services have two rule packs:

- **Labor rules** (free): the *Canada Labour Code (federal)* and *Ontario Employment Standards Act* packs check rest between shifts, weekly rest, weekly hours, shift length and eating periods at sign-up, assignment and trades. See [Labor rules](./shifts.md#labor-rules).
- **Overtime** (Workforce Pro): the *Canada Labour Code (federal)* and *Ontario Employment Standards Act* presets in [Time and pay](./workforce-pro/time-and-pay.md#set-up-pay).

Ontario's hours-of-work and overtime rules do not apply to firefighters under the Fire Protection and Prevention Act, 1997; the Ontario packs are for other staff, such as communications centers or industrial emergency response teams.

:::warning Not legal advice
The Canadian packs are starting points taken from the published statutes. Provincial rules, averaging agreements, exemptions and collective agreements change what applies. Confirm every number with your jurisdiction's current law and your agreements before you activate a pack.
:::
