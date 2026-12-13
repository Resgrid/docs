---
sidebar_position: 2
title: Navigation
---

# Finding Your Way Around

![Dashboard with navigation](/img/web-app/home/dashboard.png)

## The screen

| Region | What is there |
|---|---|
| **Left sidebar** | The modules: Home (the [home dashboard](dashboard) — the customizable widget board, or the classic roster page), Calls, Personnel, Units, Contacts, Mapping, Shifts (for dispatchers, shift managers and administrators a collapsible group that adds **Dispatcher Desk**, whose board has buttons for **Dispatcher Breaks**, **Dispatcher Activity** (department admins and desk supervisors) and **Dispatcher Desk Settings** (department admins); see [Dispatcher Desk](dispatcher-desk#where-to-find-it)), **Tasks**, **My reviews** and **Shift logs** (with the [Workforce Pro](workforce-pro/index.md) add-on; see [Tasks](workforce-pro/tasks.md), [Supervisor review](workforce-pro/supervisor-review.md) and [Shift logs](workforce-pro/shift-logs.md)), **Records** (a collapsible group, or Logs), Reports, Documents, Calendar, Notes, [Trainings](trainings/index.md), Inventory, **Readiness** (Work Orders, Checklists) and **Business Ops** (Labor & Costing, Certifications, Invoicing, Deployments, Bids, Contracts, Cal OES MARS). Groups expand in place; modules that are switched off or that you lack permission for are hidden. Collapse the sidebar with the hamburger icon on small screens. |
| **Your name (top-left)** | Profile menu: **Profile** (edit your details, contact methods, notification preferences), **Mailbox**, **Chat**, **Your Departments** (switch between departments you belong to), **Two-Factor Authentication**, **Logout**. |
| **Top bar** | Unread **messages** and **active calls** icons, the **search box**, the **Department menu**, **Help**, language flag and logout. |
| **Department menu (department name, top-right)** | Everything an administrator configures — see below. |
| **Chat / Assistant** | The floating buttons at the bottom-right of every page. |
| **Footer** | Version number. |

## The Department menu

Only administrators (and group administrators for a few items) see this menu.

| Item | Page |
|---|---|
| Department Settings | Name, time zone, address, sorting, staffing/status resets, **Module Settings**, API keys, invites. |
| Department Profile | Public profile, logo, short name (also used on record prints). |
| Stations and Groups | [Groups & Stations](groups-stations) |
| Call Import Settings | Email / SMS call import — [Call settings](department-settings#call-import-settings) |
| Custom Statuses | [Custom Statuses](custom-statuses) |
| Text Messaging | Department SMS number and inbound text handling |
| Private Inbound Dispatch Number | Your department's own number for texts and calls (add-on) — [Private Inbound Dispatch Number](intake-channels/dedicated-number). Shown once the add-on is offered to your department; Text Messaging always links to it. |
| Intake Channels | Email addresses, chats and webhooks that create pending calls, and blocked senders — [Intake Channels](intake-channels/overview). Shown once intake channels are turned on for your department; Text Messaging always links to it. |
| Templates | [Call templates and call-note templates](templates) |
| Protocols | [Protocols](protocols/index.md): the protocol library, acknowledgments, step-through and decision engine, dispatch case reviews and knowledge answers |
| Types | [Unit, call, priority, certification, document, note types](types-configuration) |
| Distribution Lists | [Distribution Lists](distribution-lists) |
| Workflows | [Workflows](workflows) |
| User Defined Fields | [User Defined Fields](user-defined-fields) |
| Security and Permissions | [Security & Permissions](security-permissions) (permissions, audit log, SSO, security policy, data protection) |
| Chat Moderation | [Chat moderation](chat#moderation) |
| Subscription and Billing | [Subscription & Billing](subscription-billing) — plan, PTT, Advanced Data Protection, Readiness Pro, [Business Ops](business-ops/overview) and Private Inbound Dispatch Number add-ons |
| Connect | [Connect](connect) |
| Audio / Push-to-Talk | [Voice & Audio](voice-audio) |
| Orders | [Resource Orders](resource-orders) |
| Links | [Department Links](department-links) |
| Notifications | [Notifications](notifications) |
| Weather Alerts | [Weather Alerts](weather-alerts) |
| Commands | [Command Definitions](command-definitions) |
| Big Board / Dispatch | Open the web versions of the Big Board and Dispatch apps |

Two modules have no menu item of their own:

- **e-Sign**: signatures waiting for you appear on the home page, and each signable item (a time report, a skill evaluation, a checklist witness …) has its own signature panel. See [e-Sign](signatures/index.md).
- **Wellness and exposures**: the **My exposures** button on the Personnel page, and **Wellness follow-up** on a call, while the [Workforce Pro add-on](workforce-pro/index.md) is available to your department. See [Wellness & Exposures](workforce-pro/wellness.md).

## Search

The search box in the top bar finds calls (and their notes), people, units, contacts, occupancies, messages, notes, documents, deployments, invoices and more by name, number, address or text, and offers **Go to** shortcuts to pages and actions (*New Call*, *Add Person* …). Press **Enter** or pick **Search all results** for the full [Search](search) page, with type and date filters, Records reports and CSV export.

![Search results](/img/web-app/home/search-results.png)

## Switching departments

Members of more than one department switch with **Profile → Your Departments**. Everything on screen — roster, calls, settings — belongs to the *current* department.

## Language

The flag in the top bar switches the interface language (English, Spanish, French, German, Italian, Polish, Swedish, Ukrainian, Greek, Arabic). Personal notification messages use the language chosen in your profile. Protocols, Training and the LMS, Academy, e-Sign and Wellness are in all ten languages, but the non-English text is a first machine translation that has not been reviewed yet, and some older pages still show English in places.

## Help

**Help** links to the support portal, video tutorials, the blog, the status page and contact form. **Help → Setup report** (administrators) shows what is still missing from your department configuration, and the **dashboard tutorial** walks through the classic home page (the new [home dashboard](dashboard) shows a short welcome note instead and is arranged with **Customize**).

![Setup report](/img/web-app/home/setup-report.png)
