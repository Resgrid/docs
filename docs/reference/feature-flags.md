---
sidebar_position: 8
title: Feature Flags & Module Gates
---

# Feature Flags & Module Gates

Some Resgrid modules are behind **feature flags** so they can be rolled out gradually. On the hosted service Resgrid staff switch them on; on a self-hosted installation the operator does it with the tools console. Flags are stored in the database (`FeatureFlags`, `FeatureFlagOverrides`, `FeatureFlagTargetingRules`, `FeatureFlagPrerequisites`), cached, and evaluated per department: a **department override** wins over a **percentage rollout** and **targeting rules**, which win over the **global default**.

## Managing flags (self-hosted)

```bash
# list flags and what a department resolves to
dotnet Resgrid.Console.dll --FeatureFlags --DepartmentId=1

# turn a flag on for one department (department override)
dotnet Resgrid.Console.dll --FeatureFlags --Key=Records.System --DepartmentId=1 --On

# turn a flag on globally (default for every department without an override)
dotnet Resgrid.Console.dll --FeatureFlags --Key=Checklists.System --On

# remove an override, staged rollout, list keys the code gates on
dotnet Resgrid.Console.dll --FeatureFlags --Key=Chat.System --DepartmentId=1 --Clear
dotnet Resgrid.Console.dll --FeatureFlags --Key=Chat.System --Rollout=25
dotnet Resgrid.Console.dll --FeatureFlags --Keys
```

Writes go through the feature-toggle service, so caches are invalidated and an audit event is written; web, API and workers pick up the change on their next read. `FeatureFlagsConfig.FeatureFlagsEnabled=false` turns the whole subsystem off (every flag reads as disabled).

## Flags

| Key | Gates | Depends on | Seeded |
|---|---|---|---|
| `Chat.System` | Realtime chat, incident channels, Assistant conversation, moderation (web + apps). Free for all plans. | — | M0108 |
| `Chatbot.TwilioTextIntegration` | Routes inbound SMS through the Assistant pipeline instead of the legacy text commands. | — | — |
| `Dispatch.RunCards` | Run cards, station-based / closest-unit selection, move-ups, alarm levels. | — | M0116 |
| `Checklists.System` | Checklists module (free). | — | M0189 (off) |
| `Maintenance.WorkOrders` | Work orders and preventive maintenance. Also needs the Readiness Pro add-on and the Maintenance module switch. | — | M0189 (off) |
| `Dashboard.Modern` | The widget-based [home dashboard](../web-app/dashboard): per-member boards saved to the account, [department templates](../web-app/dashboard-templates), widgets for every module and add-on. Off = everyone sees the classic dashboard; while on, members can still choose the classic page. Free. | — | M0307 (off) |
| `Maps.MapLibreWeb` | MapLibre maps on the website: the department's [map style](../web-app/mapping#base-map) on every map, Terra Draw drawing tools, [live traffic](../web-app/mapping#live-traffic). Off = the standard raster web map. | — | M0308 (off) |
| `Maps.Offline` | [Offline map packs](../web-app/department-settings#offline-maps) for the apps. Also needs offline pack storage on the installation ([Maps & Routing](../self-hosted/maps-and-routing#offline-map-packs)). | — | M0308 (off) |
| `Navigation.InApp` | Turn-by-turn navigation in the Unit app and the live ETAs it shares with Dispatch, Big Board and View Call. Also needs a Valhalla or Mapbox routing provider ([Maps & Routing](../self-hosted/maps-and-routing#routing)). | — | M0308 (off) |
| `Records.System` | The Records module; replaces Logs in the sidebar. A department must also **activate** Records. | — | M0152 (off) |
| `Records.Field.Responder` / `.Unit` / `.IncidentCommand` / `.Dispatch` | Field Records surfaces in each app. | `Records.System` | M0152 |
| `Records.Prevention.Occupancy` | Occupancies and the pre-plan crosswalk. | `Records.System` | M0186 |
| `Records.Prevention.Inspections` | Inspection programs, code sets, inspections, violations. | `Records.Prevention.Occupancy` | M0186 |
| `Records.Prevention.Hydrants` | Hydrants and water sources. | `Records.System` | M0186 |
| `Records.Prevention.Permits` | Permits and plan review. | `Records.Prevention.Occupancy` | M0186 |
| `Records.Prevention.Crr` | Community risk reduction activities, smoke / CO alarm counts and alarm requests (M0284). | `Records.System` | M0186 |
| `Records.Investigations` | Investigation cases. | `Records.System` | M0186 |
| `Records.QualityReview` | Quality review rubrics and sampling. | `Records.System` | M0186 |
| `Records.Analytics` | Records analytics dashboards. | `Records.System` | M0187 |
| `Search.Unified` | [Search](../web-app/search): the Search page and search results in the top-bar box (the **Go to** shortcuts work without it). The installation must also run the search host (`SearchConfig.Enabled`). | — | M0208 (off) |
| `Training.Lms` | The [LMS add-on](../web-app/trainings/lms/index.md): operator rollout and kill switch for every LMS feature (courses and Course Studio, learning requirements and paths, classes, skills and task books, formal ISO FSRS and NREMT NCCP reports, certificate verification codes and the public verify page, custom certificate templates). Off: those pages are hidden and their routes return 404. On: a department also needs the Training module switch and the LMS add-on purchase. Baseline trainings, most of Training records and the free Academy course set work without it. | — | M0346 (off) |
| `Ai.Knowledge` | Knowledge answers with citations on [Protocols](../web-app/protocols/index.md), on calls and in the course tutor; the drafting aids; protocol AI tools (drafts, translations, suggestions). With `Training.Lms`, also AI course drafts and flashcards. Needs the Enhanced AI add-on. Off whenever the department uses Advanced Data Protection. | `Ai.Enhanced` | M0238 (off) |
| `Ai.ScheduleAssistant` | The [schedule assistant](../web-app/shift-packs.md#schedule-assistant): AI-drafted callback order and offer message, and coverage proposals (move-ups, swaps, fills), advisory only, and its v4 routes. Needs the Enhanced AI add-on. | `Ai.Enhanced` | M0462 (off) |
| `Security.DepartmentProtectedDataEnrollment` | Platform-wide admission gate for **new** Advanced Data Protection enrollments (operator-managed; never affects departments already enrolled). | — | M0126 |
| `Business.Operations` | Master switch for every paid [Business Ops](../web-app/business-ops/overview) surface; the purchase itself is the Business Ops add-on. | — | M0211 (off) |
| `Invoicing.CustomerInvoicing` | Invoicing: billing profiles, rate cards, invoices, payments, aging. Also needs the Business Ops module switch and the add-on. | `Business.Operations` | M0211 (off) |
| `Payments.StripeConnect` | Operator-only per-region kill switch for online payment collection (on in the US cluster, off in the EU cluster at launch). Departments cannot override it. | — | M0212 (off, permanent) |
| `Invoicing.OnlinePayments` | Customers pay invoices through the department's own Stripe account. | `Invoicing.CustomerInvoicing`, `Payments.StripeConnect` | M0212 (off) |
| `Operations.Deployments` | Deployment Finance (**Business Ops → Deployments**): deployments, rosters, daily time reports, expenses, files, external orders (which also need `Records.System`). **Free** — no add-on. Read-only [deployment reports](../web-app/records/deployments) need only `Records.System`. | — | M0219 (off) |
| `Invoicing.ContractorBilling` | Rate schedules, contracts, bids, the deployment wizard and invoice generation from time reports. | `Business.Operations` | M0219 (off) |
| `CostRecovery.CalOesMars` | Cal OES MARS cost recovery. | `Business.Operations` | M0219 (off) |
| `Workforce.InternalCosting` | Workforce compensation, work entries, resource costing and cost runs. | `Business.Operations` | M0224 (off) |
| `Workforce.Pro` | The [Workforce Pro add-on](../web-app/workforce-pro/index.md): operator rollout and kill switch for member [wellness and workplace exposure](../web-app/workforce-pro/wellness.md) (exposure log, exposure cases, injuries, medical clearance, OSHA log), the [seats page](../web-app/workforce-pro/seats.md) and the add-on's billing page. Off = wellness is hidden and its routes answer 404; data kept. On = read-only until the add-on is bought. | — | M0422 (off) |
| `Workforce.Tasks` | Workforce Pro [tasks](../web-app/workforce-pro/tasks.md): the Tasks module, its dashboard widgets, the task panels on calls and inspections, the v4 Tasks routes and the task sweep. Off = hidden and 404; data kept. | `Workforce.Pro` | M0428 (off) |
| `Workforce.Reviews` | Workforce Pro [supervisor review](../web-app/workforce-pro/supervisor-review.md): checklist review policies, the review panel on runs and **My reviews**. Off = hidden; no new reviews are requested; data kept. | `Workforce.Pro` | M0429 (off) |
| `Workforce.ShiftLog` | Workforce Pro [shift logs](../web-app/workforce-pro/shift-logs.md): the shift log pages, the log schedule, the v4 routes and opening logs. Off = hidden and no logs open; the logs stay in Records. | `Workforce.Pro` | M0430 (off) |
| `Workforce.Timecards` | Workforce Pro [time and pay](../web-app/workforce-pro/time-and-pay.md): pay setup, timecards, the labor cost report, their v4 routes and the hourly pay sweep. Off = hidden; the data is kept. | `Workforce.Pro` | M0443 (off) |
| `Workforce.TimeClock` | The web [time clock](../web-app/workforce-pro/time-and-pay.md#time-clock). Off = hidden and punches refused. | `Workforce.Timecards` | M0443 (off) |
| `Workforce.Accruals` | Leave and comp-time [banks](../web-app/workforce-pro/time-and-pay.md#balances-and-comp-time). Off = balances hidden and no grants posted. | `Workforce.Timecards` | M0443 (off) |
| `Shifts.Rotations` | Shifts [rotations and positions](../web-app/shifts.md#rotations): patterns and presets, a shift's rotation, relief (Kelly) days, positions, role coverage, the v4 Rotations routes and the nightly generation (worker 104). **Free.** Off = hidden and 404; generated days stay. | — | M0447 (on) |
| `Shifts.Availability` | Shifts [availability](../web-app/shifts.md#availability): members' availability and stand-by, labor classes, segment adjustments and the v4 Availability routes. **Free.** Off = hidden and 404; data kept. | — | M0449 (on) |
| `Shifts.LaborRules` | Shifts [labor rules](../web-app/shifts.md#labor-rules): rule sets and packs, the checks at sign-up, assignment, trades and offers, overrides and opt-outs, and the v4 LaborRules routes. **Free.** Off = hidden and no rule is checked; data kept. | — | M0450 (on) |
| `Shifts.Coverage` | Shifts [coverage look-ahead](../web-app/shifts.md#coverage-look-ahead): the hourly analyzer (worker 105), coverage alerts and the v4 Coverage routes. **Free.** Off = hidden and no alerts raised; data kept. | — | M0451 (on) |
| `Shifts.Vacancies` | Shifts [vacancies and callbacks](../web-app/shifts.md#callbacks): vacancies, callback waves (worker 106), the offer log, the delivery policy and the v4 Vacancies routes. **Free; SMS and voice metered.** Off = hidden, no waves sent and no vacancy opens by itself; data kept. | — | M0452 (on) |
| `Shifts.Recall` | Shifts [emergency recall](../web-app/shifts.md#emergency-recall), deployment availability polls and deployment backfill, and the v4 Recalls routes. **Free; SMS and voice metered.** Off = hidden and no recall can start; data kept. | — | M0453 (on) |
| `Shifts.Workspace` | The [Shifts workspace](../web-app/shifts.md#shifts-workspace): the tabs and settings hub, the roster board, calendar, sign-ups with the waitlist, My schedule, the approvals inbox, the day view and shift editor, templates, copy and bulk changes, live roster links and station displays, and the v4 `ShiftBoard` and `ShiftRosterChanges` routes. **Free.** A staged rollout and kill switch: off = the Shifts menu entry opens the shift list, and those pages and routes return 404; data kept. Calendar feeds and shift notifications do not depend on it. | — | M0455 (on) |
| `Shifts.ActivityPoints` | [Activity points](../web-app/shift-packs.md#activity-points): the points program, the ledger, corrections, the service-credit report (report type 22) and their v4 routes. **Free.** Off = hidden; data kept. | — | M0461 (on) |
| `Shifts.ResponseObjectives` | [Response objectives](../web-app/shift-packs.md#response-objectives) and their report (report type 23). **Free.** Off = hidden; data kept. | — | M0461 (on) |
| `Shifts.EccPack` | The [ECC pack](../web-app/shift-packs.md#ecc-pack): console position presets, CTO/trainee pairing and the net available hours calculator. **Free.** Off = hidden; data kept. | — | M0461 (on) |
| `Shifts.EmsDemand` | [EMS demand](../web-app/shift-packs.md#ems-demand) curves and unit hour utilization. **Free.** Off = hidden; data kept. | — | M0461 (on) |
| `Shifts.EocPack` | The [EOC pack](../web-app/shift-packs.md#eoc-pack): activation levels, depth and operational periods. **Free.** Off = hidden; data kept. | — | M0461 (on) |
| `Shifts.DeploymentAlerts` | [Deployment rotation alerts](../web-app/shift-packs.md#deployment-alerts) for long deployments, sent by worker 106. **Free.** Off = hidden and no alert sent; data kept. | — | M0461 (on) |
| `Workforce.PayrollExport` | [Payroll export](../web-app/workforce-pro/time-and-pay.md#payroll-export) profiles and batches. Off = hidden and refused. | `Workforce.Timecards` | M0443 (off) |
| `Workforce.LaborAnalytics` | Workforce Pro [labor analytics](../web-app/workforce-pro/labor-analytics.md): overtime hours and estimated cost, forecast, budgets, estimated leave liability, leave and vacancy forecasts, equalization, funding sources and tags, saved reports, exports and their v4 routes. Off = hidden; the data is kept. | `Workforce.Timecards` | M0462 (off) |
| `Workforce.Bids` | Workforce Pro [bids and seniority](../web-app/workforce-pro/shift-bids.md): the seniority list, bid rounds, the member's turn page, their v4 routes, the round timers in the sweep and the Responder app's bid screens. Off = hidden and 404, no timers run; the data is kept and position seats won in a round stay. | `Workforce.Pro` | M0460 (off) |
| `Workforce.HiringAssistant` | Workforce Pro [Hiring Assistant](../web-app/workforce-pro/hiring-assistant.md): ranking lists and their charge ledger, ranked callbacks, overtime postings, multi-vacancy batches, forced hire, escalation and auto-start, My lists, the metrics and their v4 routes. Off = hidden and 404, callbacks stay first-come; the lists and ledger are kept. | `Workforce.Pro` | M0463 (off) |
| `Compliance.CaliforniaPayDataReporting` | California CRD pay data report wizard and demographic self-identification; the department's Advanced Data Protection state must also be *Enabled*. | `Business.Operations` | M0224 (off) |
| <a id="onboarding-flags"></a>`Onboarding.MigrationWizard` | [Import & Migration](../web-app/import-and-migration/overview): the self-service import of configuration, people and apparatus. Master switch; department administrators only. | — | M0277 (off) |
| `Onboarding.OperationsData` | Import & Migration wave 2B: dispatch configuration, shifts, calendar, geography, contacts and Records prevention data. Not used by the current release. | `Onboarding.MigrationWizard` | M0277 (off) |
| `Onboarding.ReadinessData` | Import & Migration wave 2C: inventory, checklists, maintenance plans, open work orders and Business Ops profiles. Not used by the current release. | `Onboarding.MigrationWizard` | M0277 (off) |
| `Onboarding.OperationalHistory` | Import & Migration phase 3: closed calls, training results and certification history. Not used by the current release. | `Onboarding.MigrationWizard` | M0277 (off) |
| `Onboarding.HistoricalRecords` | Import & Migration phase 3R: third-party incident history into Records. Not used by the current release. | `Onboarding.MigrationWizard`, `Records.System` | M0277 (off) |
| `Onboarding.VendorPacks` | Import & Migration phase 3B: sample-validated vendor export packs. Not used by the current release. | `Onboarding.MigrationWizard` | M0277 (off) |
| `Onboarding.DepartmentPackage` | Import & Migration phase 4: Resgrid department package export, cluster moves and configuration cloning. Not used by the current release. | `Onboarding.MigrationWizard` | M0277 (off) |
| `Onboarding.ManagedMigration` | Operator-only: offers the **Operate** support access level (Resgrid staff run an import with two-person control) and the *Please do the migration for us* request, for a department with an agreed managed migration. Never enabled globally; set per department. | `Onboarding.MigrationWizard` | M0277 (off, permanent) |

Protocols, protocol acknowledgments, dispatch case review, e-Sign and approval chains have no feature flag of their own: they are available to every department (LMS-only and AI-only parts follow `Training.Lms` and `Ai.Knowledge`). [Wellness and exposure tracking](../web-app/workforce-pro/wellness.md) follows `Workforce.Pro` and the Workforce Pro add-on. Tasks, supervisor review and shift logs need `Workforce.Pro` **and** their own child flag. Migrations M0336–M0412 seed only `Training.Lms`.

## Other gates

Besides flags, a page can be hidden by:

| Gate | Where |
|---|---|
| **Module switches** (Messaging, Mapping, Shifts, Logs/Records, Reports, Documents, Calendar, Notes, Training, Inventory, Checklists, Maintenance, Business Ops) | Department Settings → Module Settings (`DepartmentModuleSettings`) |
| **Plan and add-ons** (PTT, ADP, Readiness Pro, Business Ops, LMS, Enhanced AI, Enterprise SSO) | Subscription & Billing; entitlement checked against the billing API (`SubscriptionsService`, `ReadinessAccessService`, `BusinessOperationsAccessService`, `LmsAccessService`, `EnhancedAiAccessService`) |
| **Permissions** | Security & Permissions |
| **Records activation** | Records → Activate (`RmsDepartmentCutover`) |
| **Installation config** | e.g. NERIS submission switched off system-wide, external connectors off, tracker gateway disabled |

## Environments

A flag can be restricted to an environment (`SystemBehaviorConfig.Environment`: Dev, QA, Staging, Production); a flag pinned to another environment evaluates as its off value.
