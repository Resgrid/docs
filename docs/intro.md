---
sidebar_position: 1
---

# Introduction

**Resgrid: the complete open-source computer-aided dispatch, records and readiness platform**

Resgrid is computer-aided dispatch, personnel and unit management, records management and logistics for first responders, disaster response, emergency management — and for the businesses and industrial teams that dispatch people and vehicles to jobs.

Started as a hosted service in 2014, Resgrid has processed millions of calls, messages, statuses and staffing updates for thousands of departments. It is the only open-source CAD able to run at that scale, and the same code runs the hosted service and self-hosted installations.

Resgrid is written in C# on .NET with SQL Server or PostgreSQL as the primary store, Redis for caching, RabbitMQ (or Azure Service Bus) for messaging, and React Native / Expo mobile apps.

:::tip Where to start
- **New Department Admin?** Follow [Quick Start](get-started/start) and pick the step-by-step zero-to-live guide for your organization under [Setup Guides by Organization](setup-guides/overview).
- **Looking for something specific?** Use the **Search** bar at the top right (press `/` anywhere) to search every guide, setting, and troubleshooting step.
- **Using the Web System?** Start with the [System overview](web-app/overview) and [Navigation](web-app/navigation).
- **Rolling out apps to your team?** See [Apps Overview](apps/overview) for Responder, Unit, Incident Command (IC), Dispatch, Big Board, and Relay.
- **Diagnosing an issue?** Jump straight to the [Troubleshooting Hub](troubleshooting/overview).
- **Hosting it yourself?** See [Self-hosted](self-hosted/quick-start).
- **Prefer video?** [Resgrid Academy](https://academy.resgrid.com/) has short narrated lessons, learning paths by role and step-by-step configuration walkthroughs. Pages here with a matching video show it near the top.
:::

:::info Screenshots
Screenshots in this documentation were taken from the current System with sample data. The interface is updated over time; functionality stays the same even when a screen looks a little different.
:::

<AcademyVideo id="00-start" />

## What is in the box

### Operations

- **Home dashboard** — a customizable board of live widgets for every module and add-on, saved to each member's account, with department default templates by role or group (the classic roster page remains available). [Home dashboard](web-app/dashboard) · [Dashboard templates](web-app/dashboard-templates)
- **Computer-aided dispatch** — create calls by hand, from email/SMS pages, from the API or the Assistant; dispatch personnel, groups, roles and units; push, SMS, email and voice alerting; check-in timers; scheduled calls. [Dispatch & Calls](web-app/dispatch-calls)
- **Run cards and automatic dispatch** — pre-planned assignments by priority and type, station-based or closest-unit selection, alarm levels, move-ups. [Run Cards](web-app/run-cards)
- **Personnel, units, groups and statuses** — the roster, apparatus, stations with geofences, and fully customisable status and staffing vocabularies. [Personnel](web-app/personnel) · [Units](web-app/units) · [Groups & Stations](web-app/groups-stations) · [Custom Statuses](web-app/custom-statuses)
- **Mapping** — live map with layers, points of interest, custom raster/region maps, indoor floor plans, routing, hardware GPS trackers. [Mapping](web-app/mapping) · [Custom Maps](web-app/custom-maps) · [Indoor Maps](web-app/indoor-maps) · [Hardware GPS Tracking](web-app/unit-tracking)
- **Routes** — planned multi-stop routes for hydrant checks, patrols, deliveries and transit. [Routes](web-app/routes)
- **Shifts and workshifts** — assigned and signup shifts, trades, staffing views. [Shifts](web-app/shifts)
- **Chat and Assistant** — realtime channels, DMs, incident channels, moderation, and a conversational assistant that takes commands. [Chat](web-app/chat)
- **Voice** — push-to-talk channels and audio streams. [Voice & Audio](web-app/voice-audio)

### Records and reporting

- **Records (RMS)** — typed operational records, NERIS incident reporting, department-designed forms from template packs (SAR, CERT, EOC, HAZMAT, industrial, security, delivery, transit, ICS forms), prevention (occupancies, inspections, hydrants, permits, CRR), investigations, analytics, quality review, legal holds and public-records disclosure. [Records](web-app/records/overview)
- **Reports** — printable and scheduled reports across every module. [Reports](web-app/reports)
- **Documents, notes, calendar** — the department's shared knowledge. [Documents](web-app/documents) · [Notes](web-app/notes) · [Calendar](web-app/calendar)
- **Protocols and knowledge** — versioned SOGs, policies and dispatch protocols with approvals, read-and-sign acknowledgments, step-through on calls, dispatch case review and answers cited from your own sources. [Protocols](web-app/protocols/index.md)
- **Training and LMS** — trainings, training records and CE hours, Resgrid Academy, and with the LMS add-on courses, learning requirements, classes, skills and task books, and certifications kept current by training. [Training](web-app/trainings/index.md)
- **e-Sign** — signatures from members and outside parties, sealed PDFs anyone can verify, and approval chains. [e-Sign](web-app/signatures/index.md)

### Readiness and logistics

- **Checklists** — apparatus, equipment, facility and personal checks with schedules, reminders, witnesses, evidence and compliance reporting. [Checklists](web-app/checklists)
- **Work orders and preventive maintenance** — repairs, safety holds, meter- and calendar-based schedules, costs and service levels (Readiness Pro). [Work Orders](web-app/work-orders)
- **Inventory** — bulk and serialized stock, lots and expiry, issuance, kits, counts, alerts, purchasing and controlled-substance witnessing. [Inventory](web-app/inventory)
- **Resource orders and department links** — mutual aid between departments. [Resource Orders](web-app/resource-orders) · [Department Links](web-app/department-links)

### Business Ops

- **Certifications** — a typed catalog of credentials for people and units, expiry dashboard, role requirements with warn-or-enforce, continuing-education credits and a compliance report (free). [Certifications](web-app/business-ops/certifications)
- **Deployment finance** — rosters, daily time reports, expenses, files and manifests for strike teams, contract work and mutual aid, captured in the apps (free). [Deployment Finance](web-app/business-ops/deployment-finance)
- **Invoicing and online payments** — billing profiles, rate cards, invoices from calls, PDFs and e-mail, payments through your own Stripe account, AR aging (Business Ops add-on). [Invoicing](web-app/business-ops/invoicing)
- **Contractor billing** — rate schedules, contracts with compliance documents, bids that become deployments, and invoices generated from approved time reports (Business Ops add-on). [Contractor Billing](web-app/business-ops/contractor-billing)
- **Cal OES MARS** — California mutual-aid reimbursement preparation, from F-5 and annual rates to F-42s, expense claims and invoice reconciliation (Business Ops add-on). [Cal OES MARS](web-app/business-ops/cal-oes-mars)
- **Labor & Costing: field costing and pay data** — protected compensation and pay facts, resource cost profiles, cost runs with margin, and the California CRD pay data report (Business Ops add-on). [Workforce](web-app/business-ops/workforce)

### Workforce Pro

The Workforce Pro add-on is priced per pack of 25 members and covers only the members you give a seat. [Workforce Pro](web-app/workforce-pro/index.md) · [Seats](web-app/workforce-pro/seats.md)

- **Tasks** — follow-up work for people, roles, groups and units, with categories, verification, completion signatures, reminders and escalation, recurring tasks, a supervisor board, and tasks opened from calls, inspection violations, failed checklist items and Records corrective actions (Workforce Pro add-on). [Tasks](web-app/workforce-pro/tasks.md)
- **Supervisor review** — a review policy per checklist, acknowledge, signed approval or return for correction with a correction run, and one **My reviews** inbox across modules (Workforce Pro add-on). [Supervisor review](web-app/workforce-pro/supervisor-review.md)
- **Shift logs and handover** — a log per crew per shift that opens on its own, with a frozen activity summary, crew entries, a signed handover, acknowledgement by the next crew and a manager's review (Workforce Pro add-on). [Shift logs](web-app/workforce-pro/shift-logs.md)
- **Wellness and exposures** — each member's exposure log, critical incidents, exposure cases, injuries, medical clearance and the OSHA log, for the members you give a Workforce Pro seat (Workforce Pro add-on). [Wellness & Exposures](web-app/workforce-pro/wellness.md)

### Automation, security and integration

- **Workflows** — event-driven automation with email, SMS, chat, webhook, API and file actions. [Workflows](web-app/workflows)
- **Notifications** — readiness alerts on availability, status and inventory. [Notifications](web-app/notifications)
- **Security** — granular permissions, audit log, 2FA, security policy, SSO/SCIM, and Advanced Data Protection with department-owned encryption keys. [Security & Permissions](web-app/security-permissions) · [Advanced Data Protection](web-app/data-protection) · [Enterprise SSO](enterprise/sso-overview)
- **API and apps** — a documented REST API and the Responder, Unit, Dispatch, Incident Command, Big Board and Relay apps. [API](api/authentication) · [Apps](apps/responder) · [Relay](apps/relay/index.md)

## Who uses it

Fire departments (volunteer, combination, career), EMS agencies, search and rescue teams, emergency management agencies and EOCs, incident management teams, CERT and community response programs, private security and campus security, industrial fire brigades and plant ERTs, delivery, transit and field-service operators, contract service providers (wildland contractors, private fire protection, private ambulance), and the dispatch centres that serve several of them. Each has a [setup guide](setup-guides/overview).

## Contributing to the documentation

This documentation is open source at [github.com/Resgrid/docs](https://github.com/Resgrid/docs). If something is missing or wrong, open an issue or a pull request.
