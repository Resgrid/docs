---
sidebar_position: 7
title: Time and pay
slug: /web-app/workforce-pro/time-and-pay/
---

# Time and pay

**Time and pay** turns your shift schedule into timecards and the hours your payroll system pays. Each member's timecard is built from the shift roster, their approved time off and the time clock. Resgrid works out regular, overtime and premium hours under your pay rules and checks the card against your compliance rules: overtime work periods, rest between shifts, maximum hours and consecutive days, and the terms of a contract or union agreement. The member signs the card, a supervisor approves it, and the pay period is locked. Leave and comp-time banks build up and are paid out, the **Labor cost** report estimates what the hours cost, and **Payroll export** writes the locked period as a file your payroll provider imports. Resgrid sends hours and rates to your payroll system, which calculates pay, taxes and deductions.

:::note Workforce Pro add-on
Time and pay is part of the [Workforce Pro add-on](./index.md). Timecards are for members who hold a [Workforce Pro seat](./seats.md).
:::

:::info Your payroll system calculates pay
Resgrid never calculates withholding, taxes (employee or employer), dues, deductions, benefits, pension, workers' compensation, garnishments, net pay or any other part of pay. It sends your payroll system the hours (or units) of each pay code at the rate for those hours, and your payroll system does everything else.

- **The rate for an hour** is the member's base rate times the pay code's multiplier (overtime, double time, acting). The base rate is the member's own rate on [Members](#members-and-rates), else their Business Ops compensation profile's base rate, else their role's default rate, else the department default.
- **A flat-per-unit pay code** goes out as units at the unit rate.
- **Specialty, longevity, education, incentive and differential pay** are your payroll system's job; Resgrid does not add them.

Where Resgrid multiplies hours by rates (on a timecard, the **Timecard board** and the **Labor cost** report), the figure is labelled **Estimated labor cost**: an estimate for planning, not pay. It has no pay components, no employer costs and no loaded cost, and it is never written to a payroll export file.
:::

:::caution Resgrid calculates hours; your department confirms
Resgrid calculates hours, rates and findings from the rules **your department** enters. It does not decide what the law, your contract or your labor agreement requires, and a preset is only a starting point. Your department reviews and confirms every figure before payroll; your payroll system calculates the pay, and your payroll provider and your own advisers remain responsible for it.
:::

Operators roll time and pay out with the flag `Workforce.Timecards` (seeded off). Three child flags switch parts of it: `Workforce.TimeClock` (the web time clock), `Workforce.Accruals` (leave and comp-time banks) and `Workforce.PayrollExport` (export profiles and batches). While a flag is off its pages and API routes answer *not found* and nothing is deleted. See [Feature flags](../../reference/feature-flags.md).

**Where to find it:** **Time and Pay** in the left menu, below **Shift logs**. The tabs are **My timecard**, **Time clock**, **Balances**, **Timecard board**, **Labor cost**, **Payroll export**, **Members** and **Pay setup**. Each member sees only the tabs their permissions open.

## Who can do what

Three permissions on the [Security page](../security-permissions.md) split the work. Every one of them also needs the acting member's own Workforce Pro seat.

| Who | What they can do |
|---|---|
| **Every member with a seat** | See and fix their own open timecard, clock in and out, choose comp time where the rule set allows it, sign and submit their card, and see their own rates, estimated labor cost and balances. |
| **Manage pay setup** (143). With no saved rule: department admins. | Pay codes, pay calendars, rule sets, leave banks and accrual rules, export profiles, and each member's pay setup and rate. Can change any open or submitted card. |
| **Approve timecards** (144). With no saved rule: department and group admins, each for their own group. | Approve or return submitted cards, add and change lines, correct time clock punches, override a finding with a reason, adjust leave balances. Nobody approves their own card except a department admin, and that approval is audited. |
| **Export payroll** (145). With no saved rule: department admins. | Lock a period's approved cards, reopen a locked card that was not exported, and create and download payroll export batches. |

Holders of any of the three can open the **Timecard board**, **Labor cost** and **Pay setup** (read only without Manage pay setup).

## Set up pay {#set-up-pay}

Open **Time and Pay → Pay setup**.

**Quick start** creates a starting setup in one step: the standard pay codes, a pay calendar, a rule set from a preset and an export profile. Nothing that already exists is overwritten. Choose:

- **Preset**: *Fire protection 7(k) (US FLSA)* (28-day work period), *Law enforcement 7(k) (US FLSA)* (28 days), *40-hour week (US FLSA)*, *24-hour shifts, private EMS (US)*, *EU Working Time Directive*, *UK Working Time Regulations*, *Canada Labour Code (federal)* (overtime after 8 hours a day and 40 a week), *Ontario Employment Standards Act* (overtime after 44 hours a week; firefighters are exempt in Ontario) or *Custom*.
- **Pay frequency** and the first period's start date: weekly, biweekly, semi-monthly or monthly.
- **Export profile**: a generic layout or a payroll provider's import layout. See [Starting layouts](#export-layouts) and [Provider layouts](#export-provider-layouts).

:::warning Not legal advice
Presets are suggested starting points written from published rules, and they carry their citations. They are not legal advice. Overtime thresholds, work periods and averaging limits differ by country, state, province and labor agreement, and change over time. Confirm every number with the laws of your own jurisdiction, your agreements and your legal or payroll counsel before you pay from a rule set, and set your own labels and citations. Resgrid shows the same notice on **Pay setup** and on a rule set made from a preset.
:::

Then adjust each part:

- **Pay codes**: the kinds of pay (regular, overtime, double time, holiday, holiday premium, leave, callback, holdover, standby, training, travel, acting, premium, stipend, per call, comp earned, court, adjustment). Each has a multiplier of the member's base rate or a flat rate per unit, whether it counts as hours worked and whether it is paid, and the **payroll code** your provider uses.
- **Pay calendars**: the pay frequency, when periods start, and the **work period** overtime is counted over (7 to 28 days for 7(k)). A department can run more than one calendar.
- **Rule sets**: the pay rules and compliance checks, as a list. A member is paid under the rule set for their role (highest priority first), else the default rule set. See [Pay and compliance rules](#pay-and-compliance-rules).
- **Leave banks** and **accrual rules**: vacation, sick, holiday, comp and personal banks, how they accrue (per hour worked, per pay period, monthly or yearly, by role and years of service), the most a member can hold and what carries over at year end.
- **Export profiles**: see [Payroll export](#payroll-export).

![Pay setup after Quick start: the standard pay codes, a biweekly Payroll calendar, a Fire protection 7(k) rule set on a 28-day work period, a comp time bank and a CSV export profile](/img/web-app/workforce-pro/time-pay-setup.png)

## Members and rates {#members-and-rates}

On **Members** (Manage pay setup), set for each member: their rule set (or leave it to their role), a cost center, their service start date (for accrual tiers), the **payroll employee ID** your provider knows them by, and their pay basis and rate with the date it takes effect. This is the member's **base rate**: each hour is rated at the base rate times its pay code's multiplier, and a member with no rate of their own takes their Business Ops compensation profile's base rate, their role's default rate or the department default. Specialty, longevity, education, incentive and differential pay are not part of the rate: your payroll system adds them.

Rates and payroll employee IDs are [protected data](../data-protection.md): they show only after you verify, and every change is audited (*Workforce Member Pay Changed*). Rates are stored once. When your department also has **Business Ops**, its costing and bids read the same rates and the hours of locked timecards, so rates are never entered twice. See [Business Ops compensation](#business-ops).

![Members with each member's group, rule set, cost center, hourly rate and seat](/img/web-app/workforce-pro/time-pay-members.png)

![A member's pay: rule set, cost center, service start date, payroll employee ID and an hourly rate from a date](/img/web-app/workforce-pro/time-pay-member.png)

## Timecards

A timecard covers one member and one pay period. Resgrid builds the cards of a period from:

- the **shift roster** (the approved staffing of each shift day, or the automatic staffing where nobody approved it);
- **approved time off**, as leave lines on the bank the time-off type is tied to;
- the **time clock**, depending on the rule set's clock mode: *roster only* (punches are checked against the roster), *roster with punch extensions* (a punch out after the rostered end adds holdover time) or *punches only* (the punched time is paid, for hourly staff).

Open cards are rebuilt every hour, and on **Rebuild**. Lines you add by hand are kept.

**Add line** adds what the roster does not know: a **callback**, a **holdover**, a **stipend**, **training**, a **call response** (with the call number) or an **adjustment**. Members add lines to their own open card; approvers and pay setup managers to any open or submitted card. A note on a line is protected.

Each card shows its **time lines**, the **pay lines** Resgrid calculated (pay code, hours or units, the rate and an estimated cost), the **findings**, the member's **balances** and the card's **history**. The card's **Estimated labor cost** is hours × rate summed over the card, with the note *Hours × rate, an estimate for planning. Your payroll system calculates pay.* It is not gross pay: the card shows no employer cost, no loaded cost and no pay components. Rates and estimated costs show to the member themself and to pay setup managers after they verify.

![An open timecard for a two-week period: totals and estimated labor cost, a rest-between-tours finding, pay lines with a callback, and time lines from the roster](/img/web-app/workforce-pro/time-pay-timecard.png)

### Pay and compliance rules {#pay-and-compliance-rules}

A rule set holds pay rules, which change the pay lines, and compliance checks, which raise findings on the card.

| Pay rules | Compliance checks |
|---|---|
| Work period overtime (FLSA 7(k) or a weekly threshold) | Maximum continuous hours |
| Daily overtime and daily double time | Minimum rest between shifts |
| Callback minimum | Maximum hours in the work period |
| Rounding | Maximum hours in a rolling number of days |
| Sleep time exclusion on long tours (only with an agreement; off in the presets) | Maximum consecutive days |
| Holiday premium | Rolling average weekly hours |
| Comp time instead of overtime pay | Maximum shift length |
| Traded time: pay the scheduled member or the member who worked ([traded shifts](#traded-shifts)) | |

Every check has a severity: **Info** and **Warn** only show; **Require reason** and **Block** stop approval until a supervisor overrides the finding with a reason. Use the checks for contract and union terms as well as for the law: a minimum rest your agreement sets, a cap on consecutive tours, a limit on hours in 24.

### Traded shifts {#traded-shifts}

When members trade shifts ([trade ledger](../shifts.md#trade-ledger)), the rule set's **Traded time** rule decides whose card pays the shift:

- **Scheduled member** (the default, and the 7(k) presets): the member who was scheduled is paid as if they worked it, on a **Trade credit** line. The member who worked it has a **Trade worked** line that is not hours worked and not overtime, noted on the card as *Traded shift excluded from hours worked*. This is the trade-time treatment in 29 CFR 553.31.
- **Worker** (the private EMS preset): the member who worked the shift is paid on their **Trade worked** line, and the scheduled member gets no credit.

Compliance checks (shift length, rest, hours in the work period) always count the time the member was actually on duty, whichever card pays it. Trade credit lines are never matched to time clock punches. Resgrid calculates; your department confirms the treatment with its payroll and legal advisers.

### Sign, approve and lock {#sign-approve-and-lock}

1. **Open**: the member checks their card, adds what is missing and, where the rule set allows it, takes some overtime as **comp time** instead of pay.
2. **Sign and submit**: the member signs. The card goes to **Submitted**.
3. **Approve** or **Return**: an approver checks the findings, overrides the ones that need it with a reason, and approves. **Return** sends the card back to the member with a reason.
4. **Lock approved**: on the **Timecard board**, an Export payroll holder locks every approved card of the period. Locking posts the card's leave and comp time to the banks and publishes its hours to Business Ops costing. Locked cards never change: a later correction is an adjustment line on a later card.
5. **Exported**: a payroll export batch includes the card.

**Reopen** brings a locked card that was not exported back to **Open**, with a reason. Every step is in the card's history and the [audit log](../security-permissions.md#audit-logs) (*Workforce Timecard Decided*).

The **Timecard board** lists every seated member for a period with their hours, findings and state; pay setup managers also see an **Estimated labor cost** column. **Build timecards** creates the cards of a period that has none yet.

![Timecard board for a pay period with each member's hours by kind, findings, estimated labor cost and state, Build timecards and Lock approved](/img/web-app/workforce-pro/time-pay-board.png)

## Time clock

With `Workforce.TimeClock` on, members **Clock in** and **Clock out** on **Time and Pay → Time clock**, with their location when the browser shares it. The page shows today's punches. Approvers correct a member's punches (add a missing punch, replace one or void it) with a reason; each correction is audited (*Workforce Time Punch Corrected*) and the original punch is kept.

![Time clock: clocked in, with the station code box, Clock out and the member's punches](/img/web-app/workforce-pro/time-pay-clock.png)

## Balances and comp time

With `Workforce.Accruals` on, **Balances** shows each bank's balance and its ledger: grants, hours used, comp time earned, payouts, year-end carry-over and expiry, and adjustments. Grants run on their own (per pay period when a card locks, monthly and yearly by the hourly sweep); each is posted once.

![Balances with the member's comp time bank and its ledger](/img/web-app/workforce-pro/time-pay-balances.png)

Approvers **adjust** a balance with a reason (*Workforce Accrual Adjusted*). **Import opening balances** loads the balances you carry over from your old system: one line per member and bank with the member's payroll employee ID or e-mail, the bank code, the hours and the as-of date. **Check** first shows what would be imported.

## Labor cost {#labor-cost}

**Labor cost** totals the timecards of a date range (up to 400 days) by **member**, **group**, **pay code** or **cost center**: regular, overtime, double time and leave hours, and the overtime share of the hours. Pay setup managers also see **Estimated labor cost** (hours × rate) and **Estimated overtime and premium cost**. Use it for overtime tracking and budgets. The figures are estimates, not pay: there is no loaded cost and no employer cost, and your payroll system calculates the pay.

## Payroll export {#payroll-export}

With `Workforce.PayrollExport` on, an **export profile** is the file layout your payroll provider imports: the format (comma, semicolon, tab or pipe separated, fixed width or JSON), the rows, the columns and their order (employee ID, names, e-mail, period and work dates, pay code and name, hours, units, rate, cost center, group, timecard ID or a constant), the header row, the date format, **Include rates**, and the **pay code map** that turns each Resgrid pay code into your provider's earning code. Match the columns and the map to your provider's import specification.

The file carries hours, units, the pay code and, when the profile has **Include rates** on, the rate. It never carries an amount: Resgrid exports the hours and rates, and your payroll system calculates the pay, taxes and deductions and runs payroll. An older profile that still has an amount column writes that column empty, and **Preview** warns that your payroll system calculates amounts.

The rows are one of:

- **One row per pay line**: every line of every card.
- **One row per day and pay code**: each member's hours added up per day and code.
- **One row per period and pay code**: each member's hours added up per period and code.
- **One row per member and period (pay codes in columns)**: one row per member, with each pay code's hours in the column that takes it (for example *Regular Hours* takes `REG`, *Overtime Hours* takes `OT`). This layout cannot use the work date, pay code or pay code name columns.

### Column options {#export-column-options}

Besides its heading, field and width, a column can set:

| Option | What it does |
| --- | --- |
| `PayCodes` | The column takes only these pay codes (the codes after the pay code map). On a row of another code the cell is empty. |
| `ExceptPayCodes` | The column takes every pay code except these. |
| `DateFormat` | The date format of this column (for example `MM/dd/yyyy`, `yyyy`, or `%M` for the month number) instead of the profile's. |
| `Decimals` | Decimal places of this column, 0 to 6. |
| `DecimalSeparator` | `.` or `,` (the decimal comma most European payroll packages expect). |
| `Quote` | Always put this column in quotes. |
| `Sort` | Sort the rows by this column (`1` first, then `2`); numbers sort as numbers. |

A column with the field `fileLine` is not a column: its constant is written on its own line above the header, in the order the lines appear. Use it for a provider file that starts with a version or settings line. JSON profiles cannot use it.

### Starting layouts {#export-layouts}

On **Pay setup → Export profiles**, choose a layout and **New**, or choose one in **Quick start**. A starting layout fills in the format, rows, columns and header; change any of it before you save. These layouts are not tied to any provider:

| Layout | Format and rows |
| --- | --- |
| *CSV, one row per member, day and pay code* | CSV, per day: employee ID, names, date, pay code, hours, units, cost center |
| *CSV, one row per member and pay code* | CSV, per period |
| *Fixed width, one row per member and pay code* | Fixed width, per period |
| *JSON, every pay line* | JSON, per pay line |
| *CSV, one row per member and earning code, with rate* | CSV, per period: employee ID, names, period dates, earning code and name, hours, rate (with **Include rates** on) |
| *Tab separated timesheet, one row per member, day and earning code* | Tab separated, per day: employee ID, name, work date, earning code, hours, cost center, group |
| *CSV, one row per member, regular, overtime, double time and other hours in their own columns* | CSV, per member: `REG`, `OT` and `DT` in their own columns, every other code in *Other Hours*, and the total |
| *Semicolon separated with decimal comma, one row per member and pay code* | Semicolon separated, per period, dates as `dd.MM.yyyy`, hours with a decimal comma |

### Provider layouts {#export-provider-layouts}

Each of these layouts, named *&lt;provider&gt; &lt;product&gt; import layout (verify against your provider)*, follows the import format the provider publishes; the table links the specification it was built from (December 2026). Providers change their formats and every account has its own settings, so before you rely on one:

1. Replace every `SET-ME` value: a company, client or component code only your provider knows. The layout leaves it as `SET-ME` so an unfinished file is easy to spot.
2. Map your pay codes to the provider's earning codes in the pay code map. Columns that take certain pay codes (`PayCodes`) match the codes after the map: if your map turns `REG`, `OT` or `DT` into other codes, change the column's `PayCodes` to match.
3. Run a test import with your provider and check the result.

| Layout | Built from | Notes |
| --- | --- | --- |
| ADP RUN Time Sheet | [ADP: Time Sheet Import and RUN Powered by ADP (PDF)](https://support.adp.com/adp_payroll/content/hybrid/@runcomplete/doc/pdf/GTS_payroll_guide.pdf) | First line `##GENERIC## V1.0`, then the column titles. Set *Company Code* and *Pay Frequency* (B, W, S, M or Q). *Rate Code* is `BASE`. Dates `MM/dd/yyyy`. |
| ADP Workforce Now Paydata (EPI) | [ADP Marketplace listing](https://apps.adp.com/en-US/apps/372723/automated-paydata-integration-for-adp-workforce-now/features); column titles as [Deltek](https://help.deltek.com/PRODUCT/COSTPOINT/8.1/GA/aopadpts_Processing_Details.html) and [Connecteam](https://help.connecteam.com/en/articles/9296467-how-to-use-adp-workforce-now-export-template) document them | Set *Co Code*. *Batch ID* is `RESGRID`. `REG` goes in *Reg Hours*, `OT` in *O/T Hours*, any other code in *Hours 3 Code* and *Hours 3 Amount* (its hours). ADP expects the file name `EPI<co code><nn>.csv`. ADP's own file specification is not public. |
| Paychex Flex SPI | The 16 Standard Payroll Import fields as [Deltek](https://help.deltek.com/PRODUCT/COSTPOINT/8.2/GA/ldx_AOPPCXTS_Export_File_Specifications.html) and [Sundial](https://sundialtimesystems.freshdesk.com/support/solutions/articles/1000329791-paychex-flex-importing-time) document them | Set *CLIENT ID*. Map pay codes to your Paychex pay components. Only the worker ID, pay component and hours are filled. Paychex's own specification page is no longer public. |
| BrightPay (UK) Hourly Payments | [BrightPay: importing hourly payments using a CSV file](https://www.brightpay.co.uk/docs/25-26/importing-pay-data-using-csv-file/importing-hourly-payments-using-csv-file/) | One row per member, matched on works number (the payroll employee ID) and name. `REG`, `CB`, `HO` and `TRN` go in normal hours, `OT` in time and a half, `DT` in double time. Use *Match Header Row* in BrightPay. |
| Staffology Payroll | [Staffology: import payments fields](https://help.staffology.co.uk/payroll/administration/import-export/payments/import-payments-felds.htm) | One payment per row. Map pay codes to your Staffology pay codes. |
| IRIS Payroll CLOCKIN file (CSV) | [IRIS knowledge base 11674](https://www.iris.co.uk/support/knowledgebase/kb/11674/) | No header row; rows in employee code order. Map pay codes to the IRIS payment type identifiers (`01` to `12`). Save the file as `CLOCKIN.<company number>`. |
| DATEV LODAS Bewegungsdaten | [DATEV: Schnittstellen in den DATEV-Programmen (document 1080789)](https://apps.datev.de/help-center/documents/1080789) | Writes the `[Allgemein]`, `[Satzbeschreibung]` and `[Bewegungsdaten]` sections. Set *BeraterNr* and *MandantenNr*. Use a monthly pay calendar: the file carries one month. Map pay codes to your Lohnart numbers; hours use Bearbeitungsschlüssel 1. |
| Lexware lohn+gehalt Lohndaten | [Lexware: Lohndaten importieren](https://www.lexware.de/support/faq/produkt/lohn-gehalt/faq-beitrag/000006512-lohndaten-importieren/) and its [field list (PDF)](https://tsp.haufe-lexware.com/tsp_wm_get_attachment.php?att=8ad4fb7cdf_Lohndaten_importieren.pdf) | *Jahr*, *Monat*, *Personalnummer*, *Lohnartnummer*, *Wert*, semicolon separated with a decimal comma. Use a monthly pay calendar. Map pay codes to your Lohnart numbers. |
| Loket.nl Variabele gegevens | [Loket.nl: variabele gegevens importeren](https://helpdesk.loket.nl/hc/nl/articles/41142441900434-Variabele-gegevens-importeren-het-bestand-maken) | One row per member. Set *aanslnr*, and replace the headings `SET-ME-REG` and `SET-ME-OT` with your wage component numbers. *ploeg* is `1` and must exist for the employer. |

Where a provider publishes no import specification, offers only its own template download or in-app mapping, or maps any file you upload, there is no ready layout: start from a generic layout and match it to your provider's template.

### Writing a batch {#export-batches}

On **Payroll export**:

1. Choose the pay calendar, the profile and a day in the period.
2. **Preview** shows the row count, warnings and the first rows. A warning names a member without a payroll employee ID, a pay code without a mapped code, pay codes that no column of the layout takes (their hours would not be in the file), or an amount column left from an older profile (written empty: your payroll system calculates amounts).
3. **Write export batch** writes the file from the period's **locked** cards and marks them **Exported**.
4. **Download** the batch and import it at your payroll provider.

Where the department has an [approval chain](../signatures/approval-chains.md) for **Payroll runs**, the newest batch shows an **Approvals** panel: submit it, and **Download** refuses the file (*This payroll run needs its approval before the file can be downloaded. Submit it from the export list.*) until the chain approves that batch. The approval covers the file's checksum, so a batch written again needs its own approval. Without a chain, nothing changes.

A batch is kept as written, with its checksum, and can be downloaded again. Exporting a period again supersedes the earlier batch. Every batch written or downloaded is audited (*Workforce Payroll Exported*).

## Business Ops compensation {#business-ops}

[Business Ops](../business-ops/workforce.md#compensation) has its own compensation layer for departments that cost their work and bids without Workforce Pro. When a department has both, Business Ops takes member rates and hours from Workforce Pro instead:

- the member rates you set on **Members** are the rates Business Ops costs with; there is nothing to enter in Business Ops;
- the hours of every locked timecard are published to Business Ops costing;
- Business Ops' compensation page says the rates are managed in Workforce Pro and links to **Members**.

Business Ops cost runs and bids keep their own pay components, employer cost components and loaded cost for cost recovery. None of that reaches a timecard or a payroll export file.

## Protected data

Pay rates, payroll employee IDs, estimated labor costs and the notes and reasons on lines, findings and decisions are protected. They show after you verify (**View protected personnel data**), and only to the people who may see that member's pay: the member, pay setup managers, payroll exporters and the approvers who cover them. Workflow triggers never carry notes, rates or costs.

## Read-only after a lapse

While Workforce Pro is **not licensed**, time and pay is read-only: cards, balances, batches and reports can be opened and downloaded, nothing can be changed, and the hourly sweep builds no cards and posts no grants. When the add-on comes back nothing is replayed for the months in between: rebuild the open cards and post any missed grants by hand.

## Workflow triggers

Prefix `timecard_event`, `user.*` = the member the card belongs to. See [Workflows](../workflows.md#workforce-pro-triggers).

| Trigger | When |
|---|---|
| 330 Timecard submitted | The member signs their card. |
| 331 Timecard approved | A supervisor approves a card. |
| 332 Timecard returned | A supervisor returns a card to the member. |
| 333 Timecard locked | A period's approved card is locked. |
| 334 Timecard reopened | A locked card is reopened. |
| 335 Timecard compliance flagged | A card gains a finding that needs a reason or blocks approval. |
| 336 Payroll exported | An export batch is written (`timecard_count`, `export_batch_id`). |

## Setup examples

- **Career fire department, 24/48 schedule.** Quick start with *Fire protection 7(k) (US FLSA)* and a biweekly calendar whose 28-day work period spans two pay periods. Add a **Minimum rest between shifts** check at **Require reason** for the agreement's rest rule and a **Callback minimum** of the agreement's hours.
- **Private EMS with hourly staff.** Quick start with *24-hour shifts, private EMS (US)*, set the rule set's clock mode to *punches only*, and turn on the time clock.
- **Combination department.** Seat only the paid staff; volunteers keep using Shifts without timecards.

## Technical reference

| Item | Value |
|---|---|
| Migration | M0443 (the time and pay tables, the four flags, seeded off) |
| Feature flags | `Workforce.Timecards`, children `Workforce.TimeClock`, `Workforce.Accruals`, `Workforce.PayrollExport`; all need `Workforce.Pro` |
| Permissions | `ManagePaySetup` (143), `ApproveTimecards` (144), `ExportPayroll` (145) |
| Web pages | `TimePayController`: `/User/TimePay/{Index,Timecard,Board,Clock,Balances,ImportBalances,Members,Member,Setup,Export,Report}` and the setup editors |
| v4 API | `api/v4/TimePay/`: `GetAccess`, `GetSetup`, `GetMyTimecard`, `GetTimecard/{id}`, `GetBoard`, `GenerateTimecards`, `RefreshTimecard/{id}`, `SaveEntry`, `SubmitTimecard`, `ApproveTimecard`, `ReturnTimecard`, `LockPeriod`, `ReopenTimecard`, `GetPunchStatus`, `Punch`, `GetPunches`, `GetBalances`, `GetExportBatches`, `PreviewExport`, `CreateExportBatch`, `DownloadExportBatch/{id}`, `GetLaborCost`. Protected values need the `X-Resgrid-Protected-Grant` header. Errors are ProblemDetails with `code` (`PayUnavailable` 404, `WorkforceProRequired` 402, `SeatRequired` / `PermissionRequired` 403, `Conflict` 409, `InvalidInput` 400 with `errors`). |
| Worker | 103 *Workforce Pro Sweep*: on the first tick of each hour, rebuilds the open cards of the current and previous period and posts monthly and yearly grants and year-end expiry |
| Audit | `WorkforcePaySetupChanged`, `WorkforceMemberPayChanged`, `WorkforceTimecardDecided`, `WorkforceTimePunchCorrected`, `WorkforceAccrualAdjusted`, `WorkforcePayrollExported` |
| Workflow triggers | 330–336 `timecard_event` |
