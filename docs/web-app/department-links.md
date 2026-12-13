---
sidebar_position: 46
title: Department Links
---

# Department Links

Department Links enable inter-department data sharing, allowing linked departments to view each other's calls, units, and personnel. The module is managed by the `LinksController`.

![Department links](/img/web-app/links/index.png)

## Overview

Department linking is a **plan-gated feature** — departments on the Free Plan cannot use links.

Each department has a unique **Link Code** that other departments use to initiate a link request.

## Link Lifecycle

```
Request Link → Target Enables → Data Sharing Active → Disable/Delete
```

### Bidirectional Consent

1. **Requesting department** creates the link using the target's link code
2. **Target department** reviews and enables the link
3. Both departments can then view shared data

## Creating Links

### Validation
- The link code must resolve to a valid department
- Departments cannot link to themselves
- Both departments' plans must support links

### Process
1. Link created with `LinkEnabled = false`
2. Email notification sent to the target department
3. Target department can view and accept the link

## Enabling Links

Only the **target (linked) department** can enable a link:
- Set a `DepartmentColor` for visual identification
- `LinkEnabled` set to `true`
- `LinkAccepted` timestamp recorded

## Disabling Links

Only the target department can disable:
- `LinkEnabled` set to `false`
- `LinkAccepted` cleared

## Shared Data

When a link is enabled and the linked department has sharing configured, the following data is available:

### Active Calls
Returns active calls from the linked department:
- Call name and nature
- State and priority with colors
- Timestamps
- Location data

### Units
Returns all units from the linked department:
- Unit name, type, and station
- Current state (with custom state resolution)
- State colors and timestamps

### Personnel
Comprehensive personnel view from the linked department:
- User name and group assignment
- Current action status (with responding-to-call info)
- Staffing level
- Role assignments
- Sorted by action weight then name

### Shift roster {#shift-roster}
When a department ticks **Shift roster** in a link's sharing settings, the other department gets **View roster** on the link. It shows, for the next 7 days:
- Who is on duty, with their groups and roles
- The open positions
- Names only, never contact details; members hidden from personnel lists are counted but not named

The sharing department must have Shifts turned on. The link is checked again on every read, so turning the share off or disabling the link stops it at once. See [Sharing the roster](shifts.md#sharing-the-roster).

## Setup examples

| Department type | How to set it up |
|---|---|
| **Mutual aid** | Link neighbouring departments to share active calls and unit statuses both ways. |
| **Central dispatch centre** | A dispatch department links to every agency it dispatches for; agencies share personnel/unit status back. |
| **County EM** | Links to every fire/EMS agency for the EOC map. |

## Technical reference

### Data Endpoints
| Endpoint | Purpose |
|----------|---------|
| `GetActiveCallsList` | Active calls from linked department |
| `GetUnitsList` | Units from linked department |
| `GetPersonnelList` | Personnel from linked department |
| `/User/ShiftSharing/LinkedRoster?linkId=` | The linked department's shift roster (share type 6 `Roster`; `DepartmentLinks.DepartmentShareRoster` / `LinkedDepartmentShareRoster`, M0456) |

### Interactions with Other Modules
| Module | Interaction |
|--------|-------------|
| **Subscription** | Plan limits control link availability |
| **Calls** | Shared call data from linked departments |
| **Units** | Shared unit data from linked departments |
| **Personnel** | Shared personnel data from linked departments |
| **Custom Statuses** | Status resolution for linked department data |
| **Groups** | Group data included in personnel view |
| **Resource Orders** | Links can be used for resource order visibility |
