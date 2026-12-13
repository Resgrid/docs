---
sidebar_position: 27
title: Work Orders & Maintenance
---

# Work Orders & Maintenance

Work Orders track repairs, inspections and preventive maintenance for your apparatus, stations, facilities and equipment — from the moment somebody reports a problem to the moment an authorized person verifies the fix and (where needed) releases a safety hold. It sits alongside [Checklists](checklists) (which *find* the problems) and [Inventory](inventory) (which holds the parts and serialized assets).

:::info Readiness Pro add-on
Work Orders and the preventive-maintenance engine are part of the paid **Readiness Pro** add-on. History always remains readable; *creating new* work requires an active Readiness Pro subscription and the Maintenance module enabled under **Department Settings → Module Settings**. Subscribe from **Work Orders → Readiness Pro** or **Department → Subscription & Billing**.
:::

![Work orders list](/img/web-app/work-orders/index.png)

<AcademyVideo id="12-maintenance" />

## Where to find it

**Left menu → Work Orders.** The landing page is the filterable list. The toolbar links to **New work order**, **Preventive maintenance** (recurring schedules, and **Set up asset service** for many assets at once), **Operations policy**, **Bulk operations**, **Failure review** (older checklist failures waiting for a decision), **Maintenance reports** and **Service history**.

Filters: **number**, status, priority, type, target (unit / group / equipment), **Assigned to me**. The number filter finds part of a work order number in the department's own [format](department-settings#document-numbering), however it is typed: `MNT-26-0007`, `mnt26 0007` and `0007` all find `MNT26-0007`.

## Lifecycle of a work order

```
Requested → Accepted → Assigned → In progress → Completed → Closed
                 ↘ Rejected / Duplicate / Cancelled          ↕ On hold
```

| Status | Meaning |
|---|---|
| **Requested** | Somebody submitted a request. Anyone with department membership can request. |
| **Accepted** | A manager triaged it and agreed it is real work. Acceptance stops the *response* clock. |
| **Assigned** | Given to a specific member or personnel role. The assignee must **Accept assignment** before work can start. |
| **In progress** | Work is being done. Labor, parts and files are usually added here. |
| **On hold** | Waiting for parts, vendor, weather, approval … |
| **Completed** | The technician says the work is done and confirms all task steps are complete. Completion stops the *repair* clock. |
| **Closed** | Verified. Safety-critical work must be verified by a *different* authorized person. |
| **Rejected / Duplicate / Cancelled** | Terminal states. Duplicate records the canonical work-order ID. |

Every status change asks for a **reason** and is written to the **Activity** timeline.

## Creating a work order

**Work Orders → New work order** is a four-step form.

![New work order](/img/web-app/work-orders/new.png)

**1 · Describe the work**

| Field | Notes |
|---|---|
| **Title / Description** | What needs doing. Be specific — this is what the technician reads. |
| **Type** | Corrective, Preventive, Inspection, Facility, Other. |
| **Priority** | Low, Normal, High, Emergency. Priority drives the service-level clocks (see *Operations policy*). |
| **Due date** | Drives the overdue flag and escalation. |

**2 · What it is for**

| Field | Notes |
|---|---|
| **Maintenance target** | A **Unit** (apparatus), a **Group / station**, or a serialized **Equipment** asset from Inventory. |
| **Site, building or location** | Free text: `Station 2 bay 3`, `Roof, north side`. |

**3 · Cost and vendor**

| Field | Notes |
|---|---|
| **Estimated cost / Approved cost / Currency / Cost center** | Used by the spending-approval policy and the cost reports. |
| **Vendor details / Warranty reference** | Who is doing outside work and whether it is under warranty. |

**4 · Safety and procedure**

| Field | Notes |
|---|---|
| **Safety-critical work** | Requires independent verification before closure and enables safety holds. |
| **Hazardous work** | Requires procedure reference, version, permit, isolation reference and qualified-personnel details before work can start. |
| **Task steps** | The checklist the technician works down. All steps must be confirmed before *Completed*. |

:::caution
Resgrid records procedure and isolation references; it does **not** perform physical isolation (lock-out / tag-out) or authorize return to service. Your written safety procedures still govern.
:::

## Working a work order

The detail page has tabs for **Activity**, **Comments**, **Labor**, **Parts**, **Files**, **Safety holds** and (Readiness Pro operations) **Spending approvals**, **Vendor charges** and **Parts allocation**.

![Work order detail](/img/web-app/work-orders/detail.png)

- **Labor** — work date, hours, hourly rate, note. The person defaults to the current user.
- **Parts** — either **free-text parts** (recorded for cost only; Inventory stock is not changed) or **Inventory-linked parts** (item, source stock location, lot). Inventory parts use ledger costs and, for controlled stock, still require an independent witness in Inventory.
- **Files** — PDF, PNG or JPEG up to 10 MB, virus-scanned. Files can be **withdrawn** but never deleted.
- **Resolution / Cause / Verification and test evidence / Verified by** — filled in at completion and closure.
- **Export** produces a printable record with the revision reference.

### Safety holds

When a work order places a **unit out of service** or **equipment out for repair** (manually via **Apply safety hold**, or automatically from a failed [checklist](checklists)), the unit's status is changed and the hold is recorded. Releasing a hold requires an **independent authorized reviewer** who records their qualification and release evidence. **Closing a work order never restores service by itself** — the hold must be released, and the previous state is only restored if it is unchanged and no other holds remain.

### Older checklist failures (Failure review) {#failure-review}

A checklist item set to **create a work order on failure** records the failure when the check is submitted. If Readiness Pro is active, the maintenance job turns it into a work order (and the configured unit or equipment hold) within a few minutes. That only happens while the failure is **less than 72 hours old**. Older failures are never turned into work orders or holds on their own: they wait in **Work Orders → Failure review**.

This matters most when Readiness Pro is switched on for the first time. A department that ran checklists with failure routing for months would otherwise get every old failure back as a work order, and every affected unit taken out of service, within minutes of activation.

![Failure review: three older engine-check failures waiting for a decision](/img/web-app/work-orders/failure-review.png)

For each waiting failure the list shows when it was recorded, the unit or equipment, the priority the item was set to, a **Hold not applied** label when the item was set to take the unit or equipment out of service, and **View check** (the original checklist run).

- **Create work order** opens a work order for the failure, routed by your rights, and takes you to it. **No hold is applied**, even if the item was set to apply one. If the unit or equipment should still be out of service, add the hold from the work order.
- **Dismiss** closes the failure without a work order (it was fixed, or it no longer matters).
- A failure whose checklist run was reopened or moved to another version can only be dismissed.

Both actions are recorded in the audit log as *Work Order Failure Review Resolved* and raise the [workflow](workflows#trigger-event-types) trigger **Older checklist failure resolved**, so a workflow can tell the shop or post to a channel when an old failure becomes a work order. The page needs Readiness Pro and **Manage work orders** for the whole department. Self-hosted operators can change the 72-hour window with `ReadinessProConfig.FailureIntentMaxAgeHours` (`0` turns it off and replays every failure, as before).

### Parts allocation (Readiness Pro operations)

Reserve stock → issue it to a work location → consume it, or return unused parts to the source. Reserved and issued balances cannot be used by other orders. Only *consumption* is charged as a parts expense. Outstanding reservations must be released before the order can be completed.

## Preventive maintenance (recurrences)

**Work Orders → Preventive maintenance → New preventive schedule** creates a schedule that generates work orders automatically.

![Preventive schedule](/img/web-app/work-orders/new-recurrence.png)

| Trigger | Options |
|---|---|
| **Calendar frequency** | None, Daily, Weekly, Monthly, Quarterly, Yearly, with **first due date and local time**, **time zone**, optional **service window** (e.g. only on weekdays 08:00–16:00) and **blackout** dates. |
| **Meter trigger** | Operating hours, operating cycles, miles or kilometres, with an **interval** and **baseline**. Record readings from the schedule page (**Record reading**) or let the [Unit app](../apps/unit) / API feed them. A **meter reset** (replacement) is an audited action with a required reason. |
| **Condition trigger** | A threshold on a recorded measurement (at or above / at or below), e.g. tyre tread depth, battery voltage, pressure. |
| **Lead time in days** | Create the work order this many days before it is due. |
| **Completion-based** | Measure the next interval from verified closure instead of from the previous due date. |
| **Assignment and escalation** | Who the generated order goes to; **escalate after N overdue minutes** to an **escalation role**. |

Calendar, meter and condition triggers use whichever is reached first. One pending order is allowed per schedule; cancelling a generated order pauses the schedule for review. Use **Approve deferral** to move a due date with an audited reason rather than editing it.

### Service schedules for many assets (fire extinguishers) {#asset-service-setup}

Portable fire extinguishers and similar equipment need technician service on long intervals: annual maintenance, 6-year maintenance for some types, and a hydrostatic test every 5 or 12 years depending on the type. Setting those up one schedule at a time for dozens or hundreds of extinguishers is impractical, so **Work Orders → Preventive maintenance → Set up asset service** does it for every unit of one inventory item at once.

Before you start, keep each extinguisher type as its own [Inventory](inventory) item with **Serialized** tracking (for example *Fire extinguisher, 5 lb ABC*), and add each extinguisher as an asset with its serial number and asset tag.

1. Open **Work Orders → Preventive maintenance** and select **Set up asset service**.
2. Choose the **Inventory item**, the **First due** date, the **Lead time in days** (when the work order is created ahead of the due date) and, optionally, the **Role** the work goes to.
3. Tick the **Services** this type needs: **Annual maintenance by a qualified technician**, **6-year maintenance**, **Hydrostatic test (5-year)** or **Hydrostatic test (12-year)**. Confirm each interval against the manufacturer's label and the standard your jurisdiction adopts; Resgrid never guesses it.
4. Select **Create schedules**.

![Set up asset service for the 5 lb ABC extinguishers: annual maintenance and the 12-year hydrostatic test, assigned to the Engineer role](/img/web-app/work-orders/asset-service.png)

The result line says how many assets were found, how many schedules were created, how many were already set up, and how many assets were left out because they are retired, lost or consumed.

![Result: 6 assets, 12 schedules created](/img/web-app/work-orders/asset-service-result.png)

Each schedule is **completion-based** (the next due date counts from the day the work is closed), yearly with the service's interval, and named after the service and the asset's tag (or serial number when there is no tag), so the list shows which extinguisher each one belongs to.

![Preventive maintenance list with one annual and one hydrostatic schedule per extinguisher](/img/web-app/work-orders/asset-service-schedules.png)

Running the setup again for the same item and service only adds schedules for extinguishers added since; existing schedules are left alone. Up to 1,000 assets are handled per run; if an item has more, the result says so and you run it again. Keep the **monthly visual inspection** as a [checklist](checklists) on each extinguisher, with *Create a work order on failure* on the critical items, so a failed monthly check opens a work order and can take the extinguisher out of service.

## Operations policy

**Work Orders → Operations policy** (administrators) sets department-wide rules:

![Operations policy](/img/web-app/work-orders/policy.png)

| Section | What it controls |
|---|---|
| **Spending approvals** | Require independent approval when estimated cost, or the running total of labor + vendor charges + committed parts, exceeds a **threshold** (per currency). The requester can never approve their own request. |
| **Business calendar** | Working days, hours and holidays used for the service-level clocks. |
| **Service targets** | Per-priority **response target** and **repair target** in working minutes. Deadlines start at creation; acceptance stops the response clock; completion stops the repair clock. Set both to zero to disable a priority. |

## Bulk operations and import

- **Bulk operations** — preview up to 200 rows of assignment or status changes, then apply the valid rows. Each row is applied independently; errors stay visible and successful rows are not duplicated on retry.
- **Import work orders** — paste CSV using the **downloaded template** (keep the column names; numeric `type` 0–4, `priority` 0–3, UTC dates such as `2026-09-09T12:00:00Z`).

## Reports and history

- **Maintenance reports** — for a UTC date range (up to 366 days): total / open / overdue orders, open by priority and age bucket, mean repair time, active vs waiting vs downtime hours, preventive-maintenance compliance, repeated failures, missed response / repair targets, and costs by currency. Export CSV.
- **Service history** — one row per order and currency, all-time unless filtered.
- A work-order snapshot is also included in the Checklists **Readiness packet** for a call.

![Maintenance reports](/img/web-app/work-orders/reports.png)

## Permissions

| Permission | Default | Grants |
|---|---|---|
| **Manage work orders** | Department admins | Triage, assign, change status, verify, apply/release holds, edit policy, run bulk operations. **Failure review** and **Set up asset service** need this right for the whole department (not only a group), because they act across every unit and asset. |
| **View other members' work orders** | Department admins | See work orders raised by others in the permitted group or department. Requesters always see their own. |

Spending approvals and safety-hold releases additionally require the approver to be a *different* person from the requester / completer.

## Setup examples

| Department type | How to use it |
|---|---|
| **Fire (any size)** | Preventive schedules per apparatus: annual pump test (calendar), oil change every 250 engine hours (meter), ladder inspection yearly. Enable *Create a work order on failure* on the daily apparatus checklist so a bad brake light becomes a ticket automatically. |
| **EMS** | Ambulance mileage-based service (meter, miles), stretcher and monitor preventive inspections (equipment target), *Hazardous work* off, spending approval above $500 with the operations manager as approver. |
| **SAR / wildland** | ATV/UTV hour-meter service, rope and hardware retirement schedules (condition trigger on inspection count), chainsaw service. |
| **Emergency management** | Generator monthly run (calendar) and annual load test, radio cache inspection, trailer registration/inspection. |
| **Security / facilities** | Facility type work orders for door, camera and lighting faults raised from patrol checklists; business calendar Monday–Friday with response targets; vendor charges for outsourced repairs. |
| **Industrial ERT / plant** | *Hazardous work* and *Safety-critical* used routinely; permit, isolation and qualified-personnel fields mandatory; independent verification and safety-hold release enforced by policy. **Set up asset service** for every extinguisher type (annual maintenance for all; 6-year and hydrostatic intervals from each type's label), with the monthly visual as a checklist on each extinguisher. After turning on Readiness Pro, work through **Failure review** once. |
| **Any department turning on Readiness Pro** | Open **Failure review** right after activation: create work orders for older failures that still matter and dismiss the rest. Nothing older than 72 hours is turned into a work order or a hold on its own. |

## Technical reference

| Item | Value |
|---|---|
| Controller | `WorkOrdersController` (partials `WorkOrderMaintenanceController`, `WorkOrderOperationsController`, `WorkOrderReportingController`) |
| Routes | `/User/WorkOrders/{Index,New,Detail,Edit,Evidence,Recurrences,NewRecurrence,EditRecurrence,Recurrence,AssetService,FailureReview,Operations,Policy,Bulk,ImportTemplate,Reports,History}`; POST `SetupAssetService`, `ResolveFailureReview`; `/User/ReadinessProBilling/Index` |
| Failure review | Failure intents older than `ReadinessProConfig.FailureIntentMaxAgeHours` (default 72; `0` = never expire) are skipped by the maintenance sweep (worker) and listed by `IWorkOrderMaintenanceService.FailureReviewAsync`; `ResolveFailureReviewAsync` creates the order (no hold) or dismisses. Audit type `WorkOrderFailureReviewResolved`. |
| Asset service setup | `IWorkOrderMaintenanceService.SetupAssetServiceAsync`; presets `AssetServicePreset` (annual ×1, 6-year ×6, hydrostatic ×5, ×12 years), completion-based yearly `WorkOrderRecurrence` per serialized asset and preset, idempotent per department, asset and preset; 1,000 assets per run. |
| Feature flag | `Maintenance.WorkOrders` (seeded off by M0189) **and** an active Readiness Pro addon payment (`PlanAddonTypes.ReadinessPro`) — see `ReadinessAccessService.CanUseMaintenanceAsync` |
| Module switch | `DepartmentModuleSettings.MaintenanceDisabled` |
| Permissions | `PermissionTypes.ManageWorkOrders` (114), `PermissionTypes.ViewAllWorkOrders` (115) |
| Workflow events | `WorkOrderCreated`, `WorkOrderStatusChanged`, `WorkOrderAssigned`, `WorkOrderRecurrenceChanged`, `WorkOrderThresholdReached`, `WorkOrderOverdue`, `WorkOrderSafetyHoldApplied`, `WorkOrderSafetyHoldReleased`, `WorkOrderDeferred`, `WorkOrderPartChanged`, `WorkOrderApprovalChanged`, `WorkOrderSlaBreached`, `WorkOrderVendorChargeChanged`, `WorkOrderPolicyChanged`, `WorkOrderFailureReviewResolved` (298, Failure review: created or dismissed). Set up asset service raises `WorkOrderRecurrenceChanged` per schedule. See [Workflows](workflows#trigger-event-types). |
| Protected data | Work-order text and files are protected-data classified when the department is enrolled in [ADP](data-protection). |
| Audit | Failure review decisions (*Work Order Failure Review Resolved*: failure, check, item, work order, outcome) and each Set up asset service run (*Work Order Asset Service Set Up*: item, services, first due, role, counts, and whether the run finished) are written to the department audit log. Like all work-order audit details, they are sealed when the department is enrolled in [ADP](data-protection); they hold identifiers and counts only, never checklist answers or work-order text. |
