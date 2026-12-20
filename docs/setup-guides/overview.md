---
sidebar_position: 1
title: Choosing a Setup Guide
---

# Setting Up Resgrid for Your Organization

Resgrid started as computer-aided dispatch for fire departments, but the exact same building blocks — **calls, people, units, groups, statuses, schedules, routes, records, checklists, inventory, maps, notifications, and billing** — configure cleanly into almost any response or field-operations organization.

These **Empty-to-Live Use-Case Guides** take a non-technical Department Admin from a brand-new, empty department to full daily use — with concrete values to enter, plain-English explanations of **what each setting does and how it impacts your team**, real screenshots, and which **Resgrid app** each person should install.

---

## Pick the Guide Closest to Your Operation

Nothing in Resgrid is locked to a single organization type. Your **Organization Type** (under **Department → Settings**) never hides or limits any module, template pack, or feature — you can combine guides freely if you run multi-discipline teams.

| Organization | Empty-to-Live Guide | Key Modules Configured |
|---|---|---|
| **Volunteer or paid-on-call fire department** | [Volunteer Fire Department](volunteer-fire-department) | CAD Call Import, Responder alerts, Big Board bay display, daily staffing reset, hydrants, quick-entry records & NERIS, duty-crew shifts |
| **Career or combination fire department** | [Career & Combination Fire Department](fire-department) | Assigned platoon shifts & rotations, shift-based dispatch, auto-dispatch run cards, apparatus checklists, work orders, NERIS, prevention, Workforce Pro |
| **911 EMS, fire-based EMS, community paramedicine** | [911 EMS Agency](ems-agency) | Closest-unit ETA run cards, hospital destinations & diversion, narcotics witness checklists, expiring lot inventory, ADP, run report QA |
| **Private ambulance, interfacility transport (IFT), dialysis/wheelchair** | [Private EMS & Interfacility Transport](private-ems-transport) | Recurring & scheduled transfers, Dispatcher Desk intake, hospital capabilities & diversion rules, multi-stop routes, facility invoicing, Stripe payments, standby bids |
| **County / city emergency management, EOC** | [Emergency Management & EOC](emergency-management) | Calls as EOC activations, section/ESF groups, ICS forms & EOC records, weather alerts, department links, resource orders, IC app |
| **Wildland or all-hazards Incident Management Team (IMT)** | [Incident Management Team](incident-management-team) | Command definitions, ICS 201–225 & OF/SF records, deployments, Incident Command (IC) app, Incident Back Office |
| **Search & rescue (mountain, cave, swiftwater, K9, air)** | [Search & Rescue](search-and-rescue) | Role-based dispatch, offline maps & custom maps, search routes, SAR records pack, serialized gear inventory, calendar |
| **CERT, community emergency response, auxiliary** | [CERT & Community Response](cert-community-response) | Personnel, contact verification, calendar RSVPs, free trainings & Academy, messages, CERT records, simple dispatch |
| **Beach, open-water, waterfront or pool lifeguard agency** | [Lifeguard & Aquatic Safety](lifeguard-and-aquatic-safety) | Towers as units, beaches as station groups, tower statuses, shifts, USLA lifeguard records, Public & Marine Conditions, People Counts |
| **Private security, campus/healthcare security, facilities** | [Security & Facilities](security-and-facilities) | Client org groups & site station groups, patrol routes, indoor building maps, patrol logs & incident reports, guard license enforcement, client billing |
| **Industrial fire brigade, plant ERT, oil/gas/chemical/power** | [Industrial Emergency Response](industrial-emergency-response) | Fire watches & system impairments, hazmat protocols, indoor plant maps, safety-hold work orders, serialized PPE/gas meters, industrial records |
| **Delivery, courier, bus/shuttle/paratransit, field service** | [Delivery, Transit & Field Service](delivery-transit-field-service) | Vehicles as units, jobs as calls, multi-stop routes with geofence stops, hardware GPS tracking, pre-trip checklists, meter-based PM work orders, invoicing |
| **Wildland fire, private fire, event medical, safety contractor** | [Contract Services Provider](contract-services-provider) | Enforced certifications, rate schedules, contracts & compliance docs, bids → deployments wizard, daily time reports, Cal OES MARS, invoicing & field costing |
| **Multi-agency / regional dispatch center** | [Multi-Agency Dispatch Center](multi-agency-dispatch-center) | Department links, resource orders, multi-agency run cards, Dispatch app consoles, Dispatcher Desk, Big Board displays |

### Specialized Cross-Organization Playbooks
- **Running a live Dispatcher Desk** (intake queues, texts, phone calls, breaks): [Dispatcher Desk Walkthroughs](dispatcher-desk-scenarios)
- **Filling open shifts & emergency recalls** (ranked callbacks, forced hire, recall headcount): [Callbacks & Emergency Recall](callbacks-and-emergency-recall)
- **Generic screen-by-screen admin walkthrough:** [Set Up a Department](../how-tos/setup-department) · [Setup Wizard & Setup Report](../web-app/help-setup)

---

## Mapping All 34 Resgrid Organization Types to a Guide

Not sure which guide matches the **Organization Type** you picked at sign-up? Find yours below:

| Resgrid Organization Type | Best Matching Guide |
|---|---|
| *Volunteer Fire* | [Volunteer Fire Department](volunteer-fire-department) |
| *Career Fire*, *Combination Fire* | [Career & Combination Fire Department](fire-department) |
| *Wildland Fire* | [Career & Combination Fire Department](fire-department) + [Incident Management Team](incident-management-team) (or [Contract Services Provider](contract-services-provider) if private contractor) |
| *Search and Rescue* | [Search & Rescue](search-and-rescue) |
| *HAZMAT* | [Industrial Emergency Response](industrial-emergency-response) + [Career & Combination Fire Department](fire-department) |
| *Lifeguard and Aquatic Safety* | [Lifeguard & Aquatic Safety](lifeguard-and-aquatic-safety) |
| *EMS*, *Community Paramedicine and Mobile Integrated Health*, *Crisis and Mental Health Response* | [911 EMS Agency](ems-agency) |
| *Private Ambulance and Interfacility Transport*, *Hospital and Health System* | [Private EMS & Interfacility Transport](private-ems-transport) |
| *Emergency Management*, *Public Safety*, *Disaster Response*, *Relief Organization*, *Multi-Discipline Response* | [Emergency Management & EOC](emergency-management) |
| *CERT* | [CERT & Community Response](cert-community-response) |
| *Security*, *Event and Venue Operations* | [Security & Facilities](security-and-facilities) |
| *Industrial Emergency Response*, *Oil and Gas*, *Power*, *Chemical*, *Nuclear*, *Other Industrial* | [Industrial Emergency Response](industrial-emergency-response) |
| *Emergency Response Contractor* | [Contract Services Provider](contract-services-provider) |
| *Drone and Aerial Survey* | [Search & Rescue](search-and-rescue) + [Contract Services Provider](contract-services-provider) |
| *Repair Services*, *Delivery Services*, *Bus and Shuttle* | [Delivery, Transit & Field Service](delivery-transit-field-service) |
| *Other Public*, *Other Private*, *Other* | Start with [Set Up a Department](../how-tos/setup-department) and borrow sections from the closest vertical above |

---

## Core Setup Building Blocks (Step-by-Step How-To Guides)

Every organization setup guide listed above uses Resgrid's core building blocks. If you are configuring a feature for the first time, open the matching plain-English, step-by-step guide in [Core Setup How-Tos](../how-tos/overview):

| Core Task | Easy Step-by-Step Guide |
|---|---|
| Turn off unused modules, rename labels (*Calls → Jobs*, *Units → Patrols*), upload logo | [Customizing Terminology & Modules](../how-tos/terminology-and-modules) |
| Understand **Station vs. Organizational Groups**, create stations, assign Group Admins, draw geofences | [Creating Groups & Stations](../how-tos/groups-and-stations) |
| Create capability roles (*Driver*, *Paramedic*, *Supervisor*), set icon order, assign roles to users | [Creating & Assigning Roles](../how-tos/roles-and-assignments) |
| Invite users by email, create accounts directly, bulk-import CSVs, and verify contacts for alerts | [Adding & Inviting Users](../how-tos/adding-and-inviting-users) |
| Create unit types, add apparatus/vehicles/posts, set crew seats, connect tablets or GPS trackers | [Adding Units & Crew Roles](../how-tos/units-and-crew-roles) |
| Customize status & staffing buttons and assign **Meanings (Base Types)** so automation works | [Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings) |
| Configure alert tones by priority, classify call types, and create one-click Call Templates | [Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates) |
| Lock down permissions, isolate client/station visibility, require 2FA, and review Audit Logs | [Security, Permissions & Access](../how-tos/security-and-permissions) |
| Connect CAD email/SMS Call Import, configure dispatch settings, add readiness alerts, run Comm Tests | [Dispatch, Call Import & Alerts](../how-tos/first-dispatch-and-notifications) |
| Create Assigned vs. Signup shifts, platoon rotations, automated staffing, and Dispatcher Desk rosters | [Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules) |

---

## Resgrid Paid Add-Ons at a Glance

Core Resgrid includes dispatch, maps, personnel, units, custom statuses, shifts, Dispatcher Desk, free checklists, inventory, free training & Academy, certifications, Deployment Finance, and Records (RMS) out of the box. Each organization guide also explains which **optional Paid Add-Ons** bring extra value to that specific operation:

| Paid Add-On / Plan Tier | What Value It Adds | Organizations That Benefit Most | Full Detailed Guide |
|---|---|---|---|
| **Readiness Pro** | Automated maintenance **Work Orders** triggered by failed checklists or odometer/engine-hour meters, **Equipment Service** schedules, and NFPA **Fire Protection** impairments & hot-work watches. | Career/Volunteer Fire, 911 & Private EMS, Fleet/Delivery, Industrial ERT, Security, Lifeguard, Contractors | [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service) · [Fire Protection](../web-app/fire-protection) |
| **Business Ops** | Client **Rate Schedules**, **Contracts & Compliance** vaults, **Bids & Deployment Wizard**, **Invoicing** with PDF packets & **Stripe Online Payments**, **Cal OES MARS**, and **Labor & Field Costing** margin analysis. | Contract Services, Private EMS & IFT, Security & Facilities, Delivery/Field Service, Fire/EMS Standby & Cost Recovery | [Business Ops Overview](../web-app/business-ops/overview) |
| **Workforce Pro** | **Tasks**, **Supervisor Review** (signed approvals on checks), **Shift Logs** (signed shift handovers), **Hiring Assistant** (overtime callbacks), **Shift & Vacation Bids**, **Labor Analytics**, and **Wellness & Exposures** (OSHA/carcinogen/bloodborne logs). | Career Fire, 911 & Private EMS, Industrial ERT, Security, Fleet, Lifeguard, Dispatch Centers | [Workforce Pro Overview](../web-app/workforce-pro/index.md) |
| **LMS Add-On** | Multi-lesson course builder with hosted video & quizzes, **ISO FSRS** & **NREMT NCCP** reports, verifiable QR certificates, class sessions, **Skill Sheets & Task Books**, SCORM/cmi5/LTI, and **External Learners** portals. | Career/Volunteer Fire, EMS, Industrial ERT, SAR, IMT, Lifeguard, Security, Fleet, CERT | [LMS Add-On Overview](../web-app/trainings/lms/index.md) |
| **Incident Back Office** | Extended NIMS/ICS multi-period desks (**Command, Planning, Logistics, Finance/Admin**), ICS 211 Check-In, lodging/feeding, resource requests, procurement, FEMA cost tracking, **Coordination Boards**, and Demobilization. | Emergency Management / EOC, IMTs, Career Fire (Major Incidents), SAR, Dispatch Centers, Industrial Turnarounds | [Incident Back Office Overview](../web-app/incident-back-office/overview) |
| **Push-to-Talk (PTT)** | Encrypted real-time WebRTC voice channels built directly into Responder, Unit, Dispatch, and IC apps (with Bluetooth PTT buttons and **Resgrid Relay** VHF/UHF/LTE radio bridging). | Volunteer/Career Fire, Private EMS, Security, Fleet, SAR, IMT, Industrial ERT, CERT, Lifeguard, Contractors | [Voice & Audio](../web-app/voice-audio) · [Resgrid Relay](../apps/relay/index.md) |
| **Private Inbound Dispatch Number** | Your department's own dedicated inbound phone/SMS number that turns public or client texts into tracked **Dispatcher Desk** conversations and pending calls. Guided voice intake needs **Enhanced AI**. Multi-site keypad routing and multilingual intake depend on [hosted preview availability](../web-app/intake-channels/multilingual-dispatch-intake). | Multi-Agency Dispatch, Private EMS, Security, Emergency Management, Fleet/Field Service, Volunteer Fire | [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) |
| **Enhanced AI** | Plain-language **Assistant**, **AI Call Import Enrichment**, **AI Intake Spam Screening & Overflow Triage**, multilingual voice/text intake, and **Protocol Knowledge Answers / Flashcards**. | Dispatch Centers, Fire & EMS, Emergency Management, Security, Private EMS, Fleet | [Chat & Assistant](../web-app/chat) · [Multilingual Intake](../web-app/intake-channels/multilingual-dispatch-intake) · [Knowledge Answers](../web-app/protocols/knowledge-answers) |
| **Advanced Data Protection (ADP)** | Department-key encryption of a [defined set of fields](../web-app/data-protection#what-is-protected--and-what-is-not) (call details and notes, contacts, member data, Records narratives and restricted fields, wellness and health records) with step-up verification and audited reads of protected values. Supports, but does not replace, a PHI/HIPAA compliance program. | 911 EMS, Private EMS & IFT, Career Fire, Industrial ERT, Emergency Management, SAR, Dispatch Centers | [Advanced Data Protection](../web-app/data-protection) |
| **Enterprise Plan (SSO & SCIM)** | Corporate SAML/OIDC Single Sign-On and automated user/group lifecycle provisioning from Microsoft Entra ID, Okta, or Google Workspace. | Municipal/County Fire & EMS, Emergency Management, Industrial Plants, Multi-Site Security & Fleet | [Enterprise SSO & SCIM](../enterprise/sso-overview) |

*(Manage plans and optional add-ons anytime under **Department Menu → Subscription & Billing** — see [Subscription & Billing](../web-app/subscription-billing).)*

---

## The Setup Order That Prevents Rework

Every guide follows this sequence because later screens depend on earlier ones:

1. **Department Settings** — Time zone, 24-hour clock, address, map center GPS, Auto-Available, Staffing Reset, Modules, and Terminology.
2. **Types & Priorities** — Unit types, call types, call priorities, and certification types.
3. **Groups & Stations** — Physical stations/sites first (with geofences), organizational groups second.
4. **Roles & Ranks** — Capability roles (for dispatch, run cards, permissions, and map icons) plus display ranks.
5. **Custom Statuses** — Start from a template and verify every option has the right **Meaning (Base Type)**.
6. **Units / Fleet** — Create each apparatus, vehicle, or post with required crew roles and optional GPS trackers.
7. **Personnel** — Invite or bulk-import members, assign groups/roles, verify email & phone, and roll out the right [Resgrid Apps](../apps/overview).
8. **Security & Permissions** — Lock down call creation/deletion, PII visibility, group scoping, and Dispatch/IC app login rights.
9. **Dispatch & Intake** — Call Import email, Text Messaging, Dispatcher Desk, Run Cards, Destinations, and Check-In Timers.
10. **Operational Modules** — Roll out Shifts, Checklists, Work Orders, Inventory, Records, Training, Business Ops, and Workforce Pro one module at a time.

---

## Which Resgrid App Should Each Person Install?

| App | Who Uses It |
|---|---|
| **[Responder](../apps/responder)** | Every member on their phone: receive dispatches, set status & staffing, chat, view calls & maps, manage shifts, checklists, and training. |
| **[Unit](../apps/unit)** | Vehicle/apparatus tablets (MDTs): unit status & destinations, crew seats, live AVL, multi-stop routes, checklists, and inventory. |
| **[Incident Command (IC)](../apps/ic)** | Incident commanders & EOC managers: ICS command boards, resource accountability, PAR timers, objectives, and command maps. |
| **[Dispatch](../apps/dispatch)** | Dispatchers & duty officers: full dispatch console, call creation, run cards, queues, destinations, and Dispatcher Desk. |
| **[Big Board](../apps/big-board)** | Station TVs and EOC wall displays: live customizable widgets and unit status timer alerts. |
| **[Relay](../apps/relay/index.md)** | Local PC/server bridging CAD emails, two-way/LTE radios, tone detection, and dispatch audio into Resgrid. |

---

## Need Help Diagnosing an Issue?

Once you're up and running, use the [Troubleshooting Hub](../troubleshooting/overview) to quickly solve missed alerts, auto-available resets, run-card skips, GPS pins, login/MFA lockouts, and offline app sync issues.
