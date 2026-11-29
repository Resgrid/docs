---
sidebar_position: 9
title: Permits & Plan Review
---

# Permits & Plan Review

Operational permits (open burning, fireworks, hot work, tents, hazmat storage, special events …) and construction plan review, tracked per [occupancy](occupancies) with applicant details, state transitions, conditions, fees and expiry.

Feature flag: `Records.Prevention.Permits` (requires occupancies). Menu: **Records → Permits**.

![Permits](/img/web-app/prevention/permits.png)

<AcademyVideo id="14-records" />

## Permit types

**Permits → Permit types** defines what you issue: name, **code**, **validity (days)** used to compute the expiry from the issue date, whether it **requires plan review**, a **conditions template** pre-filled on new permits and a **fee** (reference only — invoicing is recorded, not collected, here).

![Permit types](/img/web-app/prevention/permit-types.png)

## Issuing a permit

**New permit** (from the list or from an occupancy):

| Field | Notes |
|---|---|
| **Permit type / Occupancy** | What and where. |
| **Applicant, e-mail, phone, contact** | Who applied; can link a [Contact](../contacts). |
| **Conditions** | Starts from the type's template. |
| **Expires on** | Leave blank to use the type's validity from the issue date. |

**Submit application** moves it to *Applied*. From the details page an officer **changes state** — *Under review → Issued* (or *Denied* with a decision reason), later *Expired* or *Revoked* — and can **record a fee** (amount, paid on, invoice reference) and, for types that require it, **record plan review** cycles (cycle number, outcome, reviewer notes, reviewed on).

![Permit details](/img/web-app/prevention/permit-details.png)

The list filters by permit number (part of it, in the department's [format](settings#other-record-numbers), however it is typed), state, type and **expiring soon**; analytics reports issued / denied / expired / revoked counts and average days from applied to issued.

## Hot work permits

A permit type becomes a **hot work** type when you choose its **Hot work fire watch** (the choice appears once Readiness Pro [fire protection](../fire-protection) is on). Every permit can carry the **work area**, the **hot work operator** and the **permit authorizing individual**. On an issued permit, **Record work completed** stores when the work ended; with fire protection on and a fire watch type on the permit type, you go straight to starting the post hot work watch with its clock starting at that time. The operator can never be the fire watcher. Without Readiness Pro the completion time is still recorded.

![An issued hot work permit with the work area, operator, authorizing individual and the Record work completed form](/img/web-app/fire-protection/hot-work-permit.png)

## Setup examples

| Department | Permit types |
|---|---|
| **Fire marshal** | Open burn (30 days), Fireworks display (1 day, requires plan review), Tent / membrane structure (30 days), Hot work (7 days), Hazmat storage (365 days). |
| **Small volunteer department** | Burn permit only; Quick issue; expiry 3 days. |
| **Industrial / facilities** | Hot-work permit (1 day) and Confined-space entry (1 day) used as an internal permit-to-work log. |

## Technical reference

| Item | Value |
|---|---|
| Routes | `/User/RecordPermits/{Index,Details,Edit,Types}` |
| Model | `RmsPermitType`, `RmsPermit`, `RmsPermitPlanReview`, `RmsPermitFee` |
| Flag / permission | `Records.Prevention.Permits`; `RecordsPreventionAdmin` for types and state changes |
