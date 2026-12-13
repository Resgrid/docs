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
