---
sidebar_position: 1
title: Choosing a Setup Guide
---

# Setting Up Resgrid for Your Organization

Resgrid started as computer-aided dispatch for fire departments, but the same building blocks — **calls, people, units, groups, statuses, schedules, records, checklists, inventory, maps and notifications** — configure into very different organizations. These guides give you a recipe for each kind, with concrete values to enter, which modules to switch on or off, and which mobile app each person should use.

Every guide assumes you have already created your department (hosted at [resgrid.com](https://resgrid.com) or [self-hosted](../self-hosted/installation)) and are signed in as its administrator. The generic, screen-by-screen walk-through is in [How-tos → Setup department](../how-tos/setup-department); the guides below tell you *what to put in*.

## Pick the guide closest to you

Nothing in Resgrid is locked to one kind of organization. The organization type you chose at sign-up (change it under [Department Settings](../web-app/department-settings#organization-types)) only describes you; every template pack, module and suggestion is open to every department. If you run several kinds of teams, combine the guides that match them and tick each sector in the [operating profile](../web-app/help-setup#operating-profile).

| Organization | Guide | Typical modules |
|---|---|---|
| Volunteer, combination or career fire department | [Fire department](fire-department) | Dispatch, run cards, personnel/units, shifts, checklists, work orders, inventory, Records + NERIS, prevention |
| Ambulance service, fire-based EMS, community paramedicine | [EMS agency](ems-agency) | Dispatch, units, shifts, checklists (narcotics), inventory (lots/expiry), records, ADP |
| Search and rescue team, mountain / cave / swiftwater / K9 | [Search & rescue](search-and-rescue) | Dispatch to roles, mapping & custom maps, routes, records (SAR pack), calendar, inventory |
| County / city emergency management, EOC | [Emergency management](emergency-management) | Calls as activations, groups per section/ESF, records (EOC pack, ICS forms), weather alerts, links, resource orders |
| Incident management team, wildland / all-hazards | [Incident management team](incident-management-team) | Command definitions, records (ICS 201–225, OF/SF forms), deployments, IC app |
| CERT / community response / auxiliary | [CERT & community response](cert-community-response) | Personnel, calendar, trainings, messages, records (CERT pack), simple dispatch |
| Beach, open-water, waterfront or pool lifeguard agency | [Lifeguard & aquatic safety](lifeguard-and-aquatic-safety) | Towers as units, beaches as station groups, dispatch, custom statuses (tower), shifts and rosters, records (lifeguard pack, USLA statistics), weather alerts, certifications (aquatic), checklists |
| Private security, campus / healthcare security, facilities | [Security & facilities](security-and-facilities) | Calls by client site, custom statuses, patrol routes, indoor maps, records (patrol log / incident report), checklists |
| Industrial fire brigade, plant emergency response team | [Industrial emergency response](industrial-emergency-response) | Dispatch, units, hazmat protocols, checklists, work orders with safety holds, inventory (serialized), records (industrial pack), indoor maps |
| Delivery, courier, field service, bus / transit operator | [Delivery, transit & field service](delivery-transit-field-service) | Units as vehicles, routes, calls as jobs, records (delivery run / route EOD), hardware GPS tracking |
| Central dispatch centre serving several agencies | [Multi-agency dispatch centre](multi-agency-dispatch-center) | Department links, resource orders, run cards, Dispatch app, Big Board |
| Wildland fire contractor, private fire protection, private ambulance / event medical, rescue or safety contractor | [Contract services provider](contract-services-provider) | Certifications, rate schedules, contracts, bids → deployments, daily time reports, contractor billing, invoicing, online payments, field costing |

Running a **dispatcher desk** (dispatchers on shifts, or on their phones, taking pending calls, texts and phone calls in the Dispatch app)? [Dispatcher Desk Walkthroughs](dispatcher-desk-scenarios) covers eight kinds of organization step by step.

Filling open seats or calling off-duty members back? [Callbacks and Emergency Recall](callbacks-and-emergency-recall) sets up callback offers and emergency recalls step by step: permissions, the delivery policy, members' verified numbers, a test callback and a recall drill.

## The order that works for everyone

Whatever the guide, this order avoids rework:

1. **Department settings** — name, time zone, address, map centre, 24-hour time.
2. **Types** — unit types, call types, call priorities, certification types (guides list them).
3. **Groups & stations** — the physical places first, organisational groups second; draw geofences.
4. **Roles** — what you dispatch by and report on.
5. **Custom statuses** — from a template; adjust wording.
6. **Units** — with unit roles (seats).
7. **Personnel** — invite in bulk; ask everyone to verify email and phone and install the app.
8. **Security & permissions** — tighten what the defaults leave open (delete calls, view PII).
9. **Dispatch settings** — how groups/units/shifts dispatch; email/SMS import; run cards.
10. **Everything else** — records, checklists, inventory, shifts, calendar, workflows, notifications — one module at a time, with a champion for each.
11. **Business Ops** — certifications first (free), then deployments, and — with the Business Ops add-on — invoicing, contracts and bids, Cal OES MARS, labor and field costing; every guide ends with a section on it.
12. **Workforce Pro** — with the Workforce Pro add-on: seats for the members who manage, then task categories and recurring tasks, review policies on your checklists, and the shift-log schedule; most guides have a section on it.

## Which app for whom

| App | Who uses it |
|---|---|
| **Responder** | Every member: receive calls, set status and staffing, chat, checklists, records in the field. |
| **Unit** | The apparatus / vehicle / team tablet: unit status, crew, AVL, checklists, unit records. |
| **Dispatch** | Dispatchers and duty officers: create and manage calls, see everything. |
| **Incident Command** | Incident commanders: command boards, accountability, incident channels, ICS records. |
| **Big Board** | Station and EOC wall displays. |
| **Relay** | A PC or server that connects dispatch email, radios, LTE push-to-talk radios and paging tones to Resgrid. See [Relay use cases](../apps/relay/use-cases.md). |

## Getting help

The [support portal](https://resgrid.zohodesk.com/portal/en/home), the community Discord and GitHub issues are linked under **Help** in the System.
