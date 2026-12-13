---
sidebar_position: 8
title: Labor analytics
slug: /web-app/workforce-pro/labor-analytics/
---

# Labor analytics

**Labor analytics** answers the questions a chief or a finance officer asks about overtime and leave: where the overtime hours go and roughly what they cost, whether the year will stay inside the budget, what the department owes in banked leave, which weeks ahead will be short, whether overtime is spread fairly within each rank, and which hours a grant or a reimbursement claim should pay for. It reads the timecards, pay setup and leave banks of [Time and pay](./time-and-pay.md), the shift schedule and time off, so there is nothing new to keep up apart from budgets and funding sources.

:::note Workforce Pro add-on
Labor analytics is part of the [Workforce Pro add-on](./index.md) and needs [Time and pay](./time-and-pay.md). Changing budgets, funding sources, tags and shared reports needs the acting member's [Workforce Pro seat](./seats.md).
:::

:::caution Resgrid calculates; your department confirms
Every figure is a calculation from your own timecards, rates and balances: a forecast is a straight-line projection, and a liability is a balance times a rate. Money figures are **estimates**: hours × (the member's base hourly rate × the pay code's multiplier). Resgrid does not calculate pay, taxes, withholdings, dues, deductions or benefits; your payroll system does. Review them before they go into a budget, a grant claim or a statement, and keep your finance office's figures as the ones of record.
:::

Operators roll labor analytics out with the flag `Workforce.LaborAnalytics`, a child of `Workforce.Timecards` (seeded **off**). While it is off the tab and the API routes answer *not found* and nothing is deleted. See [Feature flags](../../reference/feature-flags.md).

**Where to find it:** open **Shifts** and choose the **Labor analytics** tab (next to **Time and pay**). Each view has its own tab: **Overtime**, **Overtime forecast**, **Estimated leave liability**, **Leave forecast**, **Vacancy forecast**, **Equalization** and **Funding**, plus **Budgets and funding** (budgets, funding sources and **Tag hours**) and **Saved reports**.

![Labor Analytics workspace showing Overtime, Leave Liability, Vacancy Forecast, Equalization, and Budgets tabs](/img/web-app/workforce-pro/labor-analytics.png)

## Who can do what {#who-can-do-what}

Estimated costs come from pay rates, so they are shown only to the people who may see pay.

| Who | What they can do |
|---|---|
| **View labor analytics** (155). With no saved rule: department admins. | Every view with estimated costs, for the whole department; enter budgets and funding sources, tag hours, keep shared reports, export. |
| **Manage pay setup** (143) | The same as View labor analytics: they already see every rate. |
| **Lock and export payroll** (145) | Every view, in **hours only** (no estimated costs), for the whole department, and exports. |
| **Approve timecards** (144) | Every view, in **hours only**, for the members of the groups their approval covers. |

Changes (budgets, funding sources, tags, shared reports) also need the add-on licensed and the acting member's own seat. If the add-on lapses, the views and exports stay readable and nothing can be changed until it is renewed.

Set the permission on the [Security page](../security-permissions.md).

## Overtime {#overtime-spend}

Overtime hours and their estimated cost for a date range, grouped by one of:

- **Member**, **Rank**, **Position** (the shift seat the hours were worked on), **Station** (the member's group), **Cause**, **Pay code**, **Month** or **Funding source**.

**Cause** is why the seat was open when the overtime filled a vacancy: an absence, understaffing, upstaffing, an event, a deployment or another vacancy; overtime that did not fill a vacancy shows as *Not from a vacancy*. Ranks show by number (*Rank 2*) until rank names are set up.

Overtime is the overtime, double time and comp time earned in place of overtime pay lines of the timecards. Each row shows the overtime, double-time and comp hours, the total, the members and, for readers who may see pay, the **estimated cost**: hours × (base hourly rate × the pay code's multiplier), or units × the per-unit amount for a per-unit pay code. A line without a rate (unpaid time, comp time, or an amount an approver fixed by hand) adds no cost. Ranges can be absolute dates or relative ("the last 90 days"), so a saved report stays current.

## Overtime forecast and budgets {#overtime-forecast}

Enter a **budget** for a period (a fiscal year, a quarter, a grant period): the overtime amount, optionally the overtime hours, and whether it covers the whole department or one station or group. Budget amounts are protected data, sealed like pay rates under [Advanced Data Protection](../data-protection.md): in a department that uses it, the figures are compared only after you verify and reveal them. When you edit a budget, leave the amount blank to keep the current figures.

The **forecast** takes the estimated overtime cost so far in the budget's period, works out the daily run rate (cost so far ÷ days elapsed) and projects it over the days left. It shows the estimated cost to date, the projected estimated cost, the budget, the projected share of the budget and the variance (negative means over budget), month by month. With estimated costs hidden, or a budget with hours only, it works in hours. A straight line does not know about a fire season or a contract change ahead: read it as "if the rest of the period goes like the part so far".

Budget changes are audited as *Labor Budget Changed*.

## Estimated leave liability {#leave-liability}

An estimate of what the department would owe if every positive leave balance were paid out today: each member's balance in each bank (vacation, comp time, holiday…) times their base hourly rate, with no premiums, taxes or benefits, with bank and department totals. The rate comes from the member's Workforce Pro pay setup (or their Business Operations rate where that is what you keep). A negative balance is owed to the department and is not counted. Members with no known rate show their hours without an estimated cost. Choose an **as of** date to see the liability at the end of a past period.

## Leave and vacancy forecasts {#leave-and-vacancy-forecasts}

Week by week for the weeks ahead:

- **Leave forecast**: approved time-off hours already booked, next to what the same calendar week looked like in past years with data.
- **Vacancy forecast**: the seats approved time off will open on scheduled shifts, next to the department's vacancy history for the same weeks.

Each week shows **known**, **pattern** (the mean of the same week over up to the last 3 years with data) and the **forecast** to plan for, the larger of the two. Weeks that usually fill up late (holidays, summer) show up before the requests arrive.

## Equalization {#equalization}

Overtime hours worked by each member, compared **within their rank**: the rank's mean, each member's difference from it, and the spread between the most and the least. Members more than the threshold you choose (for example 25%) above their rank's mean are flagged. This view counts hours worked; it does not count overtime offered or refused, which belongs to the callback lists of the Hiring Assistant.

## Funding sources and tagging {#funding}

A **funding source** is who should pay for some hours: a **grant**, a **deployment** (linked to a Shifts deployment), a **mutual-aid or reimbursement claim**, or **other**, with its reference (grant number, claim or incident order number) and dates. Sources hold names and references, never money.

**Tag hours** to a source: pick a date range, optionally only untagged overtime, select the entries (up to 500 at a time) and choose **Tag selected entries to** a source. An entry has at most one source; tagging it to another source moves it, and a tag can be removed. The **Funding** view then shows the hours and, for readers who may see pay, the estimated cost per source, a starting point for a claim. The Overtime view can also be grouped by funding source.

A source with tags cannot be deleted: archive it instead. Changes are audited as *Labor Funding Source Changed* and *Labor Funding Tags Changed*.

## Saved reports and exports {#saved-reports-and-exports}

Every view can be saved with **Save as report**: the view and its filters (range, grouping, group, budget, threshold; rank and funding-source filters through the API). Use a *last N days* range to keep it current. A saved report stores no figures; each time it opens it is worked out again, so it never holds money. Reports are private to their author unless **shared with everyone who can view labor analytics**; sharing, and changing a shared report, needs View labor analytics or Manage pay setup and a seat. Changes are audited as *Labor Saved Report Changed*.

Every view can be exported with **Export CSV** with the same columns the reader sees (estimated costs only for readers who may see pay). Exports are audited as *Labor Report Exported*, with the view and the number of rows only.

## API {#api}

The v4 API carries the same views, budgets, funding sources, tags, saved reports and exports, under the same permissions.
