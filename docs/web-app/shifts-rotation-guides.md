---
sidebar_position: 17.1
title: Rotation guides
---

# Rotation guides

Three step-by-step setups for [Shifts → Rotations](shifts.md#rotations), one per kind of department:

- [Fire: 24/48 with Kelly days](#fire): three platoons, with a relief day every few tours.
- [ECC / dispatch: Pitman 2-2-3](#ecc): four 12-hour crews, two on days and two on nights, with console seats by time of day.
- [Industrial ERT: DuPont](#ert): four 12-hour crews on the plant's rotation, with a minimum complement by qualification.

Each guide follows the same order: the pattern, one shift per crew with its anchor date, relief days, positions, role coverage and a check on a shift day's **Seats** page. What each setting does is described on [Shifts → Rotations](shifts.md#rotations).

## Before you start {#before-you-start}

| What | Where | Why |
|---|---|---|
| **Manage rotations** (147) | Department menu → Security and Permissions | Patterns, a shift's rotation, relief days and positions. With no saved rule, department admins only. Patterns and role coverage need someone not limited to a group ([Permissions](security-permissions)). |
| A role for every seat | Personnel → Roles | Positions are filled by role. Give each role its **Required certifications** ([role requirements](business-ops/certifications.md#3-role-requirements)): the seat check reads them. |
| Each crew's members on its shift | The shift's groups | Seats are filled from the shift day's roster: the members on the shift's groups, sign-ups and trades. |
| **Certification checks** | Shifts → Roster Settings | *Warn* (default) lets each position choose Warn or Block. *Block* makes every seat Block. *Off* skips the check ([Roster settings](shifts.md#roster-settings)). |
| A time-off type for relief days (optional) | Shifts → Time off → Time-off types | A type with the category *Relief/Kelly*, for example *Kelly day*, turns relief days into approved time off ([Relief days as time off](shifts.md#relief-days-as-time-off)). |

Rotations are on for every department (feature flag `Shifts.Rotations`).

## Fire: 24/48 with Kelly days {#fire}

**For** career fire departments with three platoons (A, B and C) working 24 hours on and 48 off, where each member also gets a relief (Kelly) day every few tours.

### 1. Pattern {#fire-pattern}

On **Shifts → Rotations**, under **Presets**, press **Use** beside **24/48 with Kelly days**. It fills in a 3-day cycle, crews **A, B, C** and one 24-hour tour (`W`, from 07:00) per crew: A on cycle day 1, B on day 2 and C on day 3. Rename the crews if you call your platoons something else (for example *Red, Black, Gold*). **Check** should show one crew on every day and no gap days. Then **Save pattern**.

![Shift Rotations screen showing rotation presets including 24/48 with Kelly days, Pitman 2-2-3, and DuPont](/img/web-app/shifts/rotations.png)

The plain **24/48** preset generates the same days. The Kelly preset's help reminds you to add the relief rule, which you set on each shift in step 3.

### 2. One shift per platoon {#fire-shifts}

Create **A Shift**, **B Shift** and **C Shift** ([Creating shifts](shifts.md#creating-shifts)): start and end time both 07:00, or your change-of-shift time (equal times run 24 hours), assignment type **Assigned**, and the stations the platoon staffs as groups, with the platoon's members on them.

Open each shift's **Rotation** page (the **Rotation** button beside the shift on the Shifts list, or **Set up a rotation for** on the Rotations overview) and bind it:

| Field | A Shift | B Shift | C Shift |
|---|---|---|---|
| **Pattern** | Your 24/48 pattern | Same | Same |
| **Crew** | A | B | C |
| **Code** | Blank | Blank | Blank |
| **Anchor date** | A date A platoon works | The same date | The same date |
| **Days ahead** | 400 | 400 | 400 |

Use **the same anchor date on all three shifts**. It is day 1 of the cycle, and the pattern already puts B one day later and C two days later. **Preview** lists the first days added; compare them with your platoon calendar, then **Apply**.

### 3. Kelly days {#fire-kelly}

On each shift's Rotation page, fill in **Relief (Kelly) days**:

| Field | Value |
|---|---|
| **Name** | Kelly days |
| **Every Nth tour** | 7, the preset's suggestion: one tour off in seven, so a Kelly day every 21 days on a 24/48 |
| **Relief groups** | A group from 1 to 7 for each member, spread evenly |
| **Time-off type** | Optional. A *Kelly day* type makes each Kelly day approved time off that timecards and time off lists see ([Relief days as time off](shifts.md#relief-days-as-time-off)) |

On each tour the members of one relief group take their Kelly day, so the platoon is short by at most one group. Spread the groups so that one tour never takes two people from the same seat: put the captain, the lieutenant and each engineer in different groups, then share the firefighters out over the rest. **Save relief rule** writes the relief days. They are listed under **Relief days ahead**, and you can cancel each one before it starts.

:::warning Not legal advice
How often a Kelly day falls is set by your labor agreement and the working-time rules that apply to you. Seven is the preset's example, not a rule. Confirm your own number before you save.
:::

### 4. Positions {#fire-positions}

On each shift's **Positions** page add the seats every tour must fill. Add one set per company and choose its unit:

| Position | Role | Unit | Minimum | Required | If not qualified |
|---|---|---|---|---|---|
| Captain | Captain | Engine 1 | 1 | Yes | Block |
| Engineer/Driver | Engineer | Engine 1 | 1 | Yes | Block |
| Firefighter | Firefighter | Engine 1 | 2 | Yes | Warn |
| Lieutenant | Lieutenant | Ladder 1 | 1 | Yes | Block |
| Engineer/Driver | Engineer | Ladder 1 | 1 | Yes | Block |
| Firefighter | Firefighter | Ladder 1 | 1 | Yes | Warn |

Leave **Active hours** blank: the seats count for the whole 24-hour tour.

- **Block** keeps a member whose certification has lapsed out of the seat. Use it where a lapsed certification must keep someone off, such as officers and drivers.
- **Warn** seats them and flags the gap. Use it where the member should still ride.
- The check reads the certification requirements of the role the member sits through: the seat's role when they hold it, or their own role when they fill the seat through role coverage. A seat with **Any role** is not checked.

### 5. Role coverage {#fire-coverage}

On **Shifts → Rotations → Role coverage**:

| Role | Can fill | Acting | Pay code |
|---|---|---|---|
| Captain | Lieutenant | No | |
| Lieutenant | Captain | Yes | Your acting code, for example ACT-CPT |
| Acting Engineer | Engineer | Yes | For example ACT-ENG |
| Engineer | Firefighter | No | |

Coverage is role to role: everyone who holds the covering role can then fill the seat. If only some firefighters may drive, do not let *Firefighter* fill *Engineer*. Give those firefighters an extra role such as *Acting Engineer*, with the driver/operator certification as its requirement, and let that role fill Engineer, as in the table. Coverage also chains, so check what a new link adds: a link letting engineers fill Lieutenant would also let them act as captain. An acting seat shows **Acting** with its pay code, which [Workforce Pro timecards](workforce-pro/time-and-pay.md) read.

### 6. Check a tour on the Seats page {#fire-check}

Open a shift day and press **Seats** (or choose a day under **Seats on upcoming days** on the shift's Positions page):

- On a Kelly tour, the members of that tour's relief group are off. Their seats are filled through coverage, for example the lieutenant in the Captain seat marked **Acting · ACT-CPT**, or they show as short.
- A short seat shows **Suggestions**: who could move up from another seat (and who could backfill behind them), and off-duty members who could come in. Nothing is assigned; put the member on the day yourself or start a [callback](shifts.md#callbacks).
- A member named under **Kept out (not qualified)** needs their certification renewed. A supervisor can **Seat anyway** for that day only; the seat shows **Overridden** and the audit log records it.
- At change of shift, **Handover** starts the Records shift handover for the day.

The [coverage look-ahead](shifts.md#coverage-look-ahead) flags short seats on the days ahead, so a Kelly tour that leaves a seat empty is flagged before the day.

## ECC / dispatch: Pitman 2-2-3 {#ecc}

**For** 911 centres, PSAPs and dispatch centres staffed around the clock on 12-hour shifts: two crews on days and two on nights. Each crew works 2 on, 2 off, 3 on, 2 off, 2 on, 3 off over 14 days.

### 1. Pattern {#ecc-pattern}

On **Shifts → Rotations → Presets** press **Use** beside **Pitman 2-2-3 (12-hour)**. It fills in a 14-day cycle with crews **A** and **B** on day tours (`D`, from 07:00) and **C** and **D** on night tours (`N`, from 19:00). **Check** should show one day crew and one night crew on every day, with no gap days and no overlap.

Some centres call this rotation *Panama* or simply *2-2-3*; compare the grid with your own schedule. If your crews swap between days and nights, lengthen the cycle and write each crew's day and night tours into its row. Then use a day shift and a night shift for each crew, as in the [DuPont guide](#ert-shifts).

### 2. One shift per crew {#ecc-shifts}

Create four shifts, each with its crew's telecommunicators on your communications group, and bind each one on its Rotation page:

| Shift | Start / end | Crew | Code | Anchor date |
|---|---|---|---|---|
| A Days | 07:00 / 19:00 | A | D | Cycle day 1 |
| B Days | 07:00 / 19:00 | B | D | The same date |
| C Nights | 19:00 / 07:00 | C | N | The same date |
| D Nights | 19:00 / 07:00 | D | N | The same date |

Cycle day 1 is the first day of crew A's two-day stretch. With a Monday as the anchor date, each crew works every other weekend. **Preview**, compare the first days with your schedule, then **Apply**.

The [Dispatcher Desk](shifts.md#dispatchers-on-duty) keeps its own dispatch roster on each shift. Set it up as well if you use it.

### 3. Relief days {#ecc-relief}

Most 2-2-3 centres do not use relief days. If your agreement gives them, add a relief rule on each shift as in the [fire guide](#fire-kelly), with a time-off type so the days count as time off.

### 4. Console positions {#ecc-positions}

Positions on each shift. **Active hours** count from the start of the shift day: 00:00 is the shift's start time.

| Position | Role | Minimum | Required | If not qualified | Active hours |
|---|---|---|---|---|---|
| Console Supervisor | Console Supervisor | 1 | Yes | Block | Blank (whole shift) |
| Telecommunicator | Telecommunicator | 2 | Yes | Block | Blank (whole shift) |
| Peak console | Telecommunicator | 1 | Yes | Warn | Day shifts 04:00 to 12:00 (11:00 to 19:00 on the clock). Night shifts 00:00 to 06:00 (19:00 to 01:00) |

Give the console seats a role rather than **Any role**, so that only members holding the role count toward the minimum.

:::warning Not legal advice
The seat counts are examples. Your minimum console staffing comes from your call volume, your agreements and the standards that apply where you operate. Confirm it before you rely on these alerts.
:::

**Communications training officers (CTOs).** Positions do not pair a trainee with a CTO. Give trainees their own role and do not let it fill *Telecommunicator*, so a trainee never counts toward the console minimum. To see that a CTO is on whenever a trainee works, add an optional **CTO** position with the CTO role. Each member sits in one seat only, so a CTO seated there does not also fill a console seat.

### 5. Role coverage {#ecc-coverage}

| Role | Can fill | Acting | Pay code |
|---|---|---|---|
| Console Supervisor | Telecommunicator | No | |
| Senior Telecommunicator | Console Supervisor | Yes | For example ACT-SUP |

With these links, a supervisor can take a console when the floor is short, and a senior telecommunicator acting up shows **Acting** with its pay code.

### 6. Check the Seats page {#ecc-check}

The **Seats** page shows the day as it stands at the shift's start. Opened from the [coverage look-ahead](shifts.md#coverage-look-ahead), it shows the moment of the shortage instead. A seat whose hours do not include that moment shows **Outside its hours** and does not count as short. The look-ahead checks every seat each time a window opens or closes, so a peak console nobody can fill is flagged before the shift. Use **Suggestions** for a short console: a supervisor moving up, or an off-duty telecommunicator to call in.

## Industrial ERT: DuPont {#ert}

**For** plant and site emergency response teams whose members work the plant's 12-hour, four-crew rotation and respond from their own jobs. Over 28 days each crew works 4 nights, 3 off, 3 days, 1 off, 3 nights, 3 off and 4 days, then has 7 days off.

### 1. Pattern and the host rotation {#ert-pattern}

On **Shifts → Rotations → Presets** press **Use** beside **DuPont (12-hour)**: a 28-day cycle, crews **A–D**, day tours `D` from 07:00 and night tours `N` from 19:00, each crew seven days behind the one before. **Check** should show exactly one day crew and one night crew on every day.

**Match the plant.** The ERT crews must be the plant's crews:

- Rename the crew labels to the plant's crew names.
- Use the date the plant's A crew starts its four nights as the anchor date (cycle day 1).
- If the plant starts its cycle at a different point, move the anchor date, or edit the grid, until **Preview** matches the plant's published schedule. Check this before you **Apply**.

### 2. A day shift and a night shift per crew {#ert-shifts}

DuPont crews work both days and nights, and a shift has one start time. Create **two shifts per crew**, both bound to the same crew with the same anchor date:

| Shift | Start / end | Crew | Code |
|---|---|---|---|
| A Days | 07:00 / 19:00 | A | D |
| A Nights | 19:00 / 07:00 | A | N |
| B Days / B Nights | As above | B | D / N |
| C Days / C Nights | As above | C | D / N |
| D Days / D Nights | As above | D | D / N |

Put each crew's ERT members on both of its shifts. If you only need to know which days a crew works, not the hours, one shift per crew with **Code** blank also works.

### 3. Relief days {#ert-relief}

The DuPont cycle has its seven-day break built in, so ERTs usually add no relief rule. If your site gives relief days, add a rule as in the [fire guide](#fire-kelly), on both of the crew's shifts.

### 4. Minimum complement by qualification {#ert-positions}

ERT seats are counts of qualified people, not seats on a unit. Leave **Unit** empty. Add the same positions to every shift (both shifts of each crew):

| Position | Role | Minimum | Required | If not qualified |
|---|---|---|---|---|
| ERT Leader | ERT Leader | 1 | Yes | Block |
| Interior structural | Interior Structural Brigade Member | 4 | Yes | Warn |
| Medical | ERT Medical Responder | 2 | Yes | Warn |
| Hazmat technician | Hazmat Technician | 1 | No | Warn |

- **Each qualification is a role.** Give the role the certifications your site requires (interior structural training, the medical certification, HAZWOPER) under [role requirements](business-ops/certifications.md#3-role-requirements). A seat with **Any role** is not checked, so do not use it for a qualification minimum.
- **Each member sits in one seat**, scarcest seats first. A member holding both the interior structural and the medical role counts once, so the example needs seven qualified people on duty.
- **Warn** (the default) counts members whose training has lapsed and flags them. Choose **Block** where your emergency plan says a lapsed member does not count.

:::warning Not legal advice
The minimums are examples. Your site's emergency response plan, insurer and the regulations that apply to your site set the real numbers and the training each one needs. Confirm them before you rely on the seat check.
:::

### 5. Role coverage {#ert-coverage}

Add coverage only where one role really includes another role's qualification. For example, *ERT Leader* can fill *Interior Structural Brigade Member* if every leader holds that training, and *Assistant ERT Leader* can fill *ERT Leader* (acting). The seat check reads the covering role's certifications, so a role you let cover a seat should require the training that seat needs.

### 6. Crews as an audience {#ert-audience}

Where a checklist, message or fire watch can be sent to a crew, you can choose a crew label (*A crew*) or **the on-duty crew**. Resgrid works out the members at the moment the item is sent or falls due, so it follows the rotation, relief days and time off. Examples:

- A start-of-shift readiness [checklist](checklists.md) for the on-duty crew.
- The [fire watch](fire-protection.md#fire-watches) escalation reaching the crew on duty.

### 7. Check the roster day and hand over {#ert-check}

- **Shifts → Rotations** shows each crew **On duty now**, **Works today** or **Off today**. Compare it with the plant's board on the first days.
- A shift day's **Seats** page shows the complement. A short seat lists **Suggestions**, such as an off-duty interior-qualified member who is not rostered and not marked Unavailable. **Seat anyway** lets a supervisor count a lapsed member in a Block seat for that day; the override is audited.
- At change of shift, **Handover** on the Seats page starts the Records shift handover for the day: the outgoing crew fills it in and the incoming crew reads it. A handover definition such as *Operator / Control-Room Shift Handover* comes from the **Industrial Operations and Process Safety Pack** ([template packs](records/definitions.md#template-packs)). With Workforce Pro, [shift logs](workforce-pro/shift-logs.md) add a signed handover and acknowledgement.
- The [coverage look-ahead](shifts.md#coverage-look-ahead) flags a crew that will be short of qualified members on the days ahead.
