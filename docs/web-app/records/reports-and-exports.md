---
sidebar_position: 14
title: Saved Reports & Exports
---

# Saved Reports & Report Exports

Three ways to get data out of Records, for three audiences:

| Need | Use |
|---|---|
| A quick list of what is on screen | **Export this list** (CSV / JSON) from the work queue. |
| A repeatable tabular report over one definition's records, grouped and aggregated | **Saved reports**. |
| A file an outside agency receives on a schedule or when a record is finalized | **Report exports** (export templates) attached to a Workflow or a schedule. |

Prints, PDFs and compiled packets are covered in [Authoring](authoring) and [Dashboard & queue](dashboard-and-queue).

## Saved reports

**Records → Reports → Saved reports** (requires *Manage record reports*).

![Saved reports](/img/web-app/records/saved-reports.png)

| Setting | Notes |
|---|---|
| **Report name / Definition** | One definition per report. Pick the definition to choose columns. |
| **Columns** | Record columns (number, state, occurred, author, group, unit …) plus the definition's fields. |
| **Sort by / Descending / Group by** | Grouping produces sub-totals. |
| **Aggregates (JSON)** | Count, Sum, Average, Min, Max on aggregatable fields. |
| **Filters (JSON)** | Field filters (equals, contains, range). |
| **Version mappings (JSON)** | How fields on older definition versions map to the current columns. Unmapped versions are included with blank cells. |
| **Max rows / Include drafts / Include restricted fields** | Restricted fields still require the viewer to hold *View restricted records*. |

**Validate**, **Run** (on screen) or **Run CSV**. Results respect record visibility.

## USLA annual statistics {#usla-annual-statistics}

Departments with a *Daily Tower / Beach Activity Log* definition from the **Lifeguard and Aquatic Safety Pack** see a **Built-in reports** box on **Records → Saved reports** with **USLA annual statistics**: the year's totals in each USLA category, a breakdown by beach / station, and an *Individual reports* column counted from the water rescue, medical aid, lost and found person, boat rescue and drowning reports of the same period. Running it needs the same permission as running a saved report; **CSV** and **PDF** need *Export records*. See [Lifeguard & aquatic safety](../../setup-guides/lifeguard-and-aquatic-safety#usla-annual-statistics) for what is counted.

## Beach attendance and activity {#beach-attendance-and-activity}

The same **Built-in reports** box has **Beach attendance and activity**: attendance, rescues, preventive actions, medical aids and drownings from the finalized daily logs for a period you choose (up to two years; by default the current or most recent season from the [operating profile](../help-setup#operating-profile), or the year to date), for all beaches or one. It shows:

- **Totals** with the busiest day, beach and hour, and the rates **per 100,000 attendance** (rescues, preventive actions, medical aids, drownings) and preventive actions per rescue. Drownings are shown guarded and unguarded, as on the daily log.
- **By beach**, and a **trend** by day, week or month (depending on the length of the period), with a chart.
- **By hour of day** from the hourly attendance counts on the logs (average on the beach and in the water), with the water rescues by the hour they happened; **by day of the week**; and a **day-by-hour heat map** of the average people counted.
- **By flag flown** and **by hazard noted**: attendance, rescues and preventive actions on the days each flag or hazard was recorded.
- **Water rescue reports** broken down by cause, activity before the rescue, flag, attendance level, how the person was recognized and rescue method (reports, persons and share).
- **Time from call to water**, on the water rescue reports linked to a call: the median and 90th percentile overall, by beach and by how the person was recognized. See [below](#time-from-call-to-water).
- **Compared with a year earlier**: the same dates one year earlier, in total and by beach. See [below](#compared-with-a-year-earlier).

Drafts are not counted (the page says how many are still open), restricted values are withheld, and members whose role sees only some stations see those stations. **CSV** and **PDF** need *Export records*. See [Lifeguard & aquatic safety](../../setup-guides/lifeguard-and-aquatic-safety#beach-attendance-and-activity).

### Time from call to water {#time-from-call-to-water}

The clock starts when the call was dispatched (or when it was logged, if that is later, as for a scheduled call) and stops at the **first status with the *On Scene* base type** that a unit or a person set on the call: *In Water* in the lifeguard tower and lifeguard status templates, or *On Scene* for rescue craft and vehicles. Statuses count when they are linked to the call, or inferred for units and members dispatched to it, as in the [Call Unit Times report](../reports.md#call-unit-times-report).

- Only **finalized water rescue reports linked to a call** are timed. A call with several reports is timed once and credited to the beach and *How recognized* of its earliest report.
- The page lists what could not be timed: reports not linked to a call, calls with no *In Water* or *On Scene* status, calls where a lifeguard was already in the water before the call started (a tower lifeguard who went first, with the call entered afterwards), calls over two hours, and calls that could not be read (deleted, or past 2,000 calls in one period).
- Times show as minutes and seconds; the CSV gives seconds.

*How recognized* separates the rescues a tower spotted from those the public reported, which usually have the longer times.

### Compared with a year earlier {#compared-with-a-year-earlier}

For a period of up to 366 days, the report reads the same dates one year earlier the same way (February 29 becomes February 28) and shows, side by side with the change:

- Days logged, attendance and the average per day, rescues, preventive actions, medical aids, guarded and unguarded drownings, the rates per 100,000 attendance, water rescue reports, and the median and 90th-percentile time to water.
- **By beach**: attendance, rescues, rescues per 100,000 and the median time to water in both years.

Counts change in percent (*new* when the year before had none); times change in minutes and seconds, so `-0:25` is 25 seconds faster. The CSV gives both years' values, without the change. Choose a shorter period to see the comparison for a longer one.

## Report exports (export templates)

**Records → Manage → Report exports** designs the file an agency without an API receives — a state fire marshal, an insurer, a city finance system.

![Report exports](/img/web-app/records/export-templates.png)

| Setting | Notes |
|---|---|
| **Export name / Key** | The key (lower-case, digits, hyphens) is referenced by Workflow steps and the agency's import — it never changes once in use. |
| **Format** | CSV (with delimiter and header options), JSON, or fixed formats. |
| **Scope** | *The triggering record* (used from a Workflow on a Records trigger) or *All records finalized in a window*. |
| **Record definitions** | Leave all unchecked to export every definition. |
| **Columns** | From a fixed, reviewed catalog in three tiers: **identity, dates, codes and counts** (always allowed), **narrative and personal detail (Tier 2)** and **restricted sections (Tier 1)** — the last two need their switch *and* an **egress acknowledgement**. |
| **File name** | Tokens `{template}`, `{date}`, `{record}`. |
| **Schedule** | None (Workflow only), daily, weekly, monthly, with hour, weekday / day-of-month and a **window (days)** (0 = the schedule period). |

**Run now** renders the export for you to check before an agency sees it (every record it contains is audited as an export). **Runs** lists each generation with record count, size, whether protected fields were withheld, and a download.

Under Advanced Data Protection protected columns are written as `REDACTED` unless the egress acknowledgement is recorded.

### Attaching an export to a Workflow

In the [Workflow](../workflows) designer, an **email** or **file upload** step on a Records trigger (*Record finalized*, *Record amended*) can attach any export listed here. A scheduled export raises its own trigger when it runs, so you can email or upload the file wherever it needs to go.

## Setup examples

| Need | Configuration |
|---|---|
| Monthly run summary to the county | Saved report on *Run* grouped by call type with Count; run CSV on the 1st. |
| State fire marshal wants every finalized incident nightly | Report export, scope *window*, definitions *NERIS incident*, safe-tier columns, daily at 02:00, Workflow SFTP upload step. |
| Insurer requests one incident | Compile a packet from the queue (PDF), or a Workflow email step with a *triggering record* export. |

## Technical reference

| Item | Value |
|---|---|
| Routes | `/User/RecordSavedReports/{Index,Edit,Run,RunCsv}`, `/User/RecordsExportTemplates/{Index,Edit,Runs,Download}`, `/User/Records/ExportList` |
| Model | `RmsSavedReport`, `RmsExportTemplate`, `RmsExportRun` |
| Permissions | `ManageRecordReports` (64), `ExportRecords` (57), `ShareRecordsExternally` (58) for emailed packets |
| Workflow | Export templates are selectable on email / file actions; scheduled exports emit `RecordExportGenerated` |
