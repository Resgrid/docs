---
sidebar_position: 1
title: System Overview
---

# Resgrid System — Overview

The Resgrid System (the web application) is where your department is **set up** and where officers, dispatchers, records staff and administrators do most of their day-to-day work: creating and dispatching calls, keeping the roster and units current, scheduling, writing records and reports, tracking equipment, and configuring how the mobile apps behave.

The four mobile apps — **Responder**, **Unit**, **Dispatch** and **Incident Command** — and the **Big Board** are described under [Apps](../apps/responder); everything in this section is about the web site.

![Dashboard](/img/web-app/home/dashboard.png)

<AcademyVideo id="00-start" />

## A map of the modules

| Area | Modules | Start here |
|---|---|---|
| **Operations** | [Home dashboard](dashboard) · [Dashboard templates](dashboard-templates) · [Dispatch & Calls](dispatch-calls) · [Run Cards](run-cards) · [Mapping](mapping) · [Destinations](destinations) · [Custom Maps](custom-maps) · [Indoor Maps](indoor-maps) · [Routes](routes) · [Weather Alerts](weather-alerts) · [Voice & Audio](voice-audio) · [Chat & Assistant](chat) | *Dispatch & Calls* |
| **People & apparatus** | [Personnel](personnel) · [Units](units) · [Hardware GPS Tracking](unit-tracking) · [Groups & Stations](groups-stations) · [Custom Statuses](custom-statuses) · [Contacts](contacts) · [Shifts](shifts) · [Static shifts](shifts#static-shifts) · [Calendar](calendar) | *Personnel* |
| **Records & reporting** | [Records (RMS)](records/overview) · [Logs (legacy)](logs) · [Reports](reports) · [Documents](documents) · [Notes](notes) · [Training & LMS](trainings/index.md) · [e-Sign](signatures/index.md) | *Records overview* |
| **Readiness & logistics** | [Checklists](checklists) · [Work Orders](work-orders) · [Inventory](inventory) · [Resource Orders](resource-orders) · [Communication Tests](communication-tests) | *Checklists* |
| **Business Ops** | [Overview](business-ops/overview) · [Invoicing](business-ops/invoicing) · [Online Payments](business-ops/online-payments) · [Certifications](business-ops/certifications) · [Deployments](business-ops/deployment-finance) · [Rate Schedules](business-ops/rate-schedules) · [Contracts & Compliance](business-ops/contracts-and-compliance) · [Bids & Deployment Wizard](business-ops/bids-and-deployment-wizard) · [Contractor Billing](business-ops/contractor-billing) · [Cal OES MARS](business-ops/cal-oes-mars) · [Workforce](business-ops/workforce) · [Field Costing](business-ops/field-costing) · [Pay Data Reporting](business-ops/pay-data-reporting) | *Business Ops overview* |
| **Workforce Pro** | [Overview](workforce-pro/index.md) · [Seats](workforce-pro/seats.md) · [Tasks](workforce-pro/tasks.md) · [Supervisor review](workforce-pro/supervisor-review.md) · [Shift logs](workforce-pro/shift-logs.md) · [Wellness & Exposures](workforce-pro/wellness.md) | *Workforce Pro overview* |
| **Communication** | [Messages](messages) · [Announcements](announcements) · [Chat](chat) · [Notifications](notifications) · [Distribution Lists](distribution-lists) · [Connect](connect) | *Messages* |
| **Configuration** | [Department Settings](department-settings) · [Types & Configuration](types-configuration) · [Templates](templates) · [Protocols](protocols/index.md) · [Forms](forms) · [User Defined Fields](user-defined-fields) · [Workflows](workflows) · [Command Definitions](command-definitions) · [Department Links](department-links) · [Call Check-in Timers](call-checkin-timers) | *Department Settings* |
| **Security & account** | [Security & Permissions](security-permissions) · [Advanced Data Protection](data-protection) · [Account Security](account-security) · [Profile & Account](profile-account) · [Subscription & Billing](subscription-billing) · [Help & Setup](help-setup) | *Security & Permissions* |

New to Resgrid? Read [Navigation](navigation) first, then follow the [department setup guide](../setup-guides/overview) for your kind of organization.

## Which modules you will see

Not every module appears for every department:

- **Module switches** — administrators can hide Messaging, Mapping, Shifts, Logs/Records, Reports, Documents, Calendar, Notes, Training, Inventory, Checklists, Maintenance and Business Ops under **Department Settings → Module Settings**.
- **Feature flags** — some newer modules (Records, Checklists, Work Orders, Run Cards, Chat, Deployment Finance, the Business Ops modules, the Workforce Pro modules (`Workforce.Pro`, `Workforce.Tasks`, `Workforce.Reviews`, `Workforce.ShiftLog`) and the new [home dashboard](dashboard)) are switched on per department by Resgrid (hosted) or by the operator (self-hosted) using the `Resgrid.Console --FeatureFlags` command.
- **Plan and add-ons** — Work Orders need the **Readiness Pro** add-on; invoicing, contractor billing, Cal OES MARS, labor and field costing need the **Business Ops** add-on; push-to-talk needs the **PTT** add-on; encryption (and pay data reporting) needs the **Advanced Data Protection** add-on; courses, learning requirements, classes and skills need the [LMS](trainings/lms/index.md) add-on; member wellness and workplace exposure, tasks, supervisor review and shift logs need the [Workforce Pro](workforce-pro/index.md) add-on; knowledge answers and AI drafting need **Enhanced AI**; SSO/SCIM need the Enterprise tier.
- **Permissions** — most pages check a permission (view, create, edit, delete) that administrators configure under Security & Permissions; if you cannot see something, that is usually why.

## How the pages are organised

Every page in this section follows the same pattern:

1. **What it is for** and where to find it.
2. **Screenshots and a walkthrough** of the pages and forms, with every setting explained.
3. **Setup examples** for different kinds of organization — fire, EMS, search & rescue, emergency management, incident management teams, CERT, private security, industrial emergency response, delivery and transit operators.
4. A **technical reference** (routes, permissions, feature flags, services, events) for administrators, self-hosters and developers.

## Technical reference

### Architecture

The web site is an ASP.NET Core MVC application (`Web/Resgrid.Web`). Pages for signed-in members live in the `User` area; every controller there inherits `SecureBaseController`, which exposes the current `DepartmentId`, `UserId` and claims-based authorization helpers. Newer interactive surfaces (chat, map, assistant, moderation) are React web components in `Areas/User/Apps` that call the REST API (`Web/Resgrid.Web.Services`, `api/v4`) through a same-origin **BFF** proxy (`/api/web-bff/*`), and receive realtime updates from the **Eventing** hub (`Web/Resgrid.Web.Eventing`, SignalR).

### Authorization model

Two layers:

1. **Policy-based** — `[Authorize(Policy = "...")]` attributes on actions (`Call_View`, `Personnel_Create`, `Department_Update` …).
2. **Imperative** — runtime checks through `IAuthorizationService` (`CanUserEditCall`, `CanUserViewUnit`, `CanUserRemoveUser` …) and, for Records, `IRecordsAuthorizationService`.

Each permission can be set per department to **Everyone**, **Department admins**, **Department + group admins** or **Admins + selected roles**.

### Audit trail and events

Mutating operations raise `AuditEvent`s (before/after JSON, IP, user agent, machine, timestamp, actor) through the `IEventAggregator`, and domain events (`CallAddedEvent`, `RecordFinalized`, `ChecklistCompleted`, `WorkOrderCreated`, `UnitStatusEvent` …) that drive notifications and [Workflows](workflows). Time-sensitive work (call broadcast, workflow runs, chatbot processing, NERIS submission, migrations) is queued to the worker host.

### Data scoping

Every query is scoped to the current `DepartmentId`; group-scoped permissions and Records group scoping narrow visibility further inside a department. Department **links** allow controlled sharing between departments.

### Key configuration

Configuration is not in `appsettings.json` — it is static classes under `Core/Resgrid.Config` populated from `ResgridConfig.json` or `RESGRID__Class__Field` environment variables (see [Self-hosted](../self-hosted/installation) and [Reference → Docker](../reference/docker)).
