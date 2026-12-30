---
sidebar_position: 10
title: Groups & Stations
---

# Groups & Stations

**Groups** are how you organize people and units. There are two types:

- A **Station Group** is a physical place with an address: a fire station, an ambulance base, an EOC, a client site, a depot. Units are assigned to it, people *respond to* it, and station-based run cards use its **response area**.
- An **Organizational Group** has no address: a battalion, a division, a team, a client account, a partner organization. Use it to hold stations together, to give a team its own administrators, or to treat several stations the same way.

This page is the full reference. For a guided first setup, follow [Creating Groups & Stations](../how-tos/groups-and-stations).

![Stations and Groups list with type, parent, dispatch and message addresses, member counts and the Edit, Geofence and Delete buttons](/img/web-app/groups/index.png)

<AcademyVideo id="01-people" />

## Where to find it

**Department menu → Stations and Groups** (`/User/Groups`). The list shows each group's **Group Name**, **Type**, **Parent**, **Dispatch Email**, **Message Email** and **Members**, with **Edit**, **Geofence** and **Delete** buttons. Department administrators also get **Add New Group** and **Station icons**.

### Who can do what

| Action | Who |
|---|---|
| Create a group | Department administrators |
| Edit a group or draw its geofence | Department administrators, and the administrators of that group. A group admin sees the buttons on every row, but the other groups refuse them. |
| Delete a group | Department administrators |

## Station or Organizational?

| | **Station Group** | **Organizational Group** |
|---|---|---|
| **Address and custom map icon** | Yes | No |
| **Members, group admins, parent and child groups** | Yes | Yes |
| **Units** | Yes. The unit's **Station** list offers Station Groups only. | Not from the unit page. See the caution below. |
| **Geofence** | The response area. Station-based run cards read it. | A service area. It directs calls to the group in group-scoped dispatch. Run cards don't read it. |
| **Dispatch and message email address** | Yes, created automatically | Yes, created automatically |
| **External resources** | Yes | Yes. This is the usual choice for a partner with several bases. |
| **Coverage minimums and move-ups** | Yes | No |
| **Inventory stock location, printer** | Yes | Yes |

:::caution Units imported into an Organizational Group
[Import](import-and-migration/overview) accepts any group as a unit's station. A unit that lands in an Organizational Group is never picked by a station-based run card. Edit the unit and choose a Station Group.
:::

## Creating a group

Click **Add New Group**. The form changes with the type you pick.

![New Group page for a Station Group with address, GPS coordinates, what3words, custom icon and printer](/img/web-app/groups/new-group.png)

![New Group page for an Organizational Group, which has no address or custom icon](/img/web-app/groups/new-group-organizational.png)

| Field | Station | Organizational | Notes |
|---|---|---|---|
| **Group type** | ✔ | ✔ | Choose one; nothing is preselected. The type **can't be changed** after you save. |
| **Group Name** | ✔ | ✔ | Required, up to 50 characters. `Station 1`, `Battalion 2`, `Client: Acme HQ`. |
| **Parent Group** | ✔ | ✔ | The group this one sits under. The list offers only groups that have no parent themselves, so you build two levels: a parent and its children. |
| **Station Address** | ✔ | | Street, city, state or province, postal code and country. Used for the map, *Responding to station*, travel times and closest-unit selection. |
| **Gps Coordinates** | ✔ | | Use instead of the street address. If you enter both, the coordinates win and the street address is not kept. |
| **what3words Address** | ✔ | | Use instead of the other two, for places without a street address. |
| **Custom icon** | ✔ | | The station's map marker: PNG, JPEG, GIF or WebP, up to 1 MB, 16 to 4096 pixels a side; 128×128 works well. **Edit** adds **Remove the custom icon**. |
| **PrintNode Printer** | ✔ | ✔ | Click **Select Printer**, enter your PrintNode **Api Key**, click **Get Printers** and then **Select this Printer**. Choosing a printer here turns printing on. **Print Calls to Printer** on the **Edit** page switches it off and on. |
| **External resources** | ✔ | ✔ | The group belongs to another organization. See [External resources](#external-resources). |
| **Group Admins** / **Group Users** | ✔ | ✔ | Its administrators and its members. A person can be in **one group only**, so the lists offer only people who aren't in another group, and nobody can be in both lists. |

Click **Save Group**.

:::caution Groups nested more than two levels deep
An import, or giving a parent to a group that already has children, can create a third level. When you open a group on the third level, its **Parent Group** shows **None**, because its parent has a parent itself and is not in the list. Saving then detaches the group, and if it was external only because of its parents, it stops being external.

To leave the group where it is, close the page without saving. If you have to change it, choose a top-level group as its new parent, and tick [**External resources**](#external-resources) on the group itself if it has to stay external and that parent isn't.
:::

### Dispatch and message email addresses

Resgrid creates two addresses for **every** group of either type and shows them in the list. There is nothing to turn on.

| Address | What an email to it does |
|---|---|
| **Dispatch Email** | Creates a call and dispatches it to the group's people, including those in its child groups. It never uses run cards. |
| **Message Email** | Sends the text as a message to the people in the group and its child groups. |

Treat them like keys: anyone who knows the dispatch address can create a call.

:::tip Have a spreadsheet?
To create all your stations and groups at once, with addresses and parent groups, use [Import & Migration](import-and-migration/overview) (**Department menu → Import & Migration**, department administrators, where it is turned on). Every row is checked and previewed before anything is saved. The file has no column for **External resources**: tick that on the parent group afterwards. See the [Stations and groups field reference](import-and-migration/stations-and-groups).
:::

## Geofence (response area) {#geofence}

Both types have a **Geofence** button.

1. Click **Geofence** on the group's row.
2. Pick a **District Color**.
3. Click around the edge of the area on the map, at least three points, and close the shape. Each group has one area.
4. Click **Save Geofence**.

To remove an area, click **Clear Geofence** and then **Save Geofence**. Clearing alone only empties the map on your screen.

![Geofence page of a station with its response area drawn on the map](/img/web-app/groups/geofence.png)

![Geofence page of an Organizational Group, whose area is a service area for the whole division](/img/web-app/groups/geofence-organizational.png)

| Used by | Station Group | Organizational Group |
|---|---|---|
| [Run cards](run-cards) in *station-based* mode | Stations whose area contains the call come first, then the next nearest | Not used |
| Group-scoped dispatch | Yes | Yes |
| Map and Big Board | Shown | Shown |

[Coverage minimums](run-cards#department-wide-dispatch-settings) count the units assigned to the station, or those within a radius in closest-unit mode. They don't measure the drawn area.

## External resources

Tick **External resources** on a group, of **either type**, whose units and people belong to somebody else: a neighbouring service, a mutual-aid partner, the ambulances a national emergency centre manages. They stay in Resgrid so a run card can propose them, but they no longer crowd the overviews your dispatchers and wall displays use to see what *you* can send.

Every group nested under it follows, so one tick on the parent is enough. The group list shows an **External** badge on each of them.

| You tick it on | External are |
|---|---|
| An **Organizational** or **Station** parent | That group and every group under it |
| One child station | That station only. Its parent and the other children stay your own. |

:::note The box on a child group can be empty although the group is external
A child's **Edit** page shows only its own tick, not what it takes from its parent. Clearing it there changes nothing while the parent is ticked. Trust the **External** badge in the list. To make one child your own again, move it out from under the external parent.
:::

![Edit page of County Ambulance North: the External resources box is empty although its parent makes it external](/img/web-app/groups/external-child-edit.png)

![Stations and Groups list with External badges on the parent group and the two stations under it](/img/web-app/groups/external-list.png)

**To set it up:**

1. Check that none of your own units or people are in that group, or in a group under it. Move them out first: they would disappear from the overviews too.
2. Click **Edit** on the group, tick **External resources** and click **Save Group**.
3. Optional: turn on [**Use own resources first**](run-cards#own-resources-first) so run cards treat external units as a backup.
4. Optional: tick **Page external resources** in **Dispatch Settings** if their crews have accounts in your department and expect your page. It is off by default.

![Edit Group page with the External resources box ticked](/img/web-app/groups/external-edit-group.png)

The step-by-step guide [External & Mutual-Aid Resources](../how-tos/external-resources) covers the whole setup, with screenshots of the apps and a suggestion for each type of department.

| Where | What happens |
|---|---|
| **Dispatch app** | External units and people are left out of the unit and personnel panels, the map, the counts and the unit timers. **Show external** (next to *Available only*) brings them back on that device. |
| **Dispatch recipient picker** | External units, people and groups are hidden until **Show external** is on. One the run card proposes, or one already picked, is always listed. |
| **Big Board** | Left out of the lists, summaries, unit alerts and map. **Show external resources** in a widget's settings turns them on for the whole board. |
| **On a call** | An external unit sent to a call shows when the console is filtered to that call. |
| **Run cards** | External units still count as candidates. With **Use own resources first** on, they are picked only for what your own cannot fill. |
| **Paging** | Nothing about a call is sent to external units, people or station printers unless **Page external resources** is on. They show on the call either way. |
| **Automatic dispatch** | While they are not paged, external units a run card picks stay off the call. A call note names them, so that a dispatcher can request them. See [External resources and run cards](run-cards#external-resources). |
| **Dispatching to the group** | The group is on the call, but while paging is off its people get nothing and its printer stays silent. |
| **Calls waiting for resources** | An external unit that becomes free is never sent automatically; dispatchers are alerted instead. |
| **Move-ups** | An external unit is never suggested to cover one of your stations. |
| **Everywhere else** | The Responder, Unit and IC apps and the website's own lists keep showing everyone. |

Good to know:

- What counts is the **station set on the unit** and the **group a person is in**, not where they are right now. Units and people without a group count as your own.
- A person and the unit they ride are judged separately. One of your own medics on a county ambulance is still paged as a person; a county medic on your ambulance is not.
- It changes what the overviews show, not who may see what. To limit what members can see, use [Security & Permissions](security-permissions).
- See [Decide whether to page them](../how-tos/external-resources#paging) for what paging covers and when to turn it on.
- They count toward your plan's [entities](subscription-billing#free-and-paid-entity-plans).

## Deleting a group

Click **Delete** on the group's row. The page lists whatever still stands in the way: active members, child groups, units or shift groups. Move or delete those first.

![Delete Group page listing what must be moved out of the group before it can be deleted](/img/web-app/groups/delete-group.png)

When nothing is left, tick **Confirm Delete?** and click **Delete Group**. This is permanent, and the group's dispatch and message email addresses stop working for good. A group with stock history stays: *This group is referenced by inventory history and must be retained.*

## How groups are used elsewhere

| Module | Use |
|---|---|
| Dispatch | Dispatch to a whole group: the people **directly in it**, not those in child groups, and no units are added. So dispatching *Battalion 1* does not page Stations 1 to 3; dispatch the stations. *Dispatch shift instead of group* sends only those on duty, or the whole group when nobody is rostered. [External](#external-resources) groups are left out of the Dispatch app's overviews. |
| Run cards | Station response areas and coverage minimums; [external groups](run-cards#external-resources) as a backup. |
| Personnel / Units | Grouping on lists and the dashboard; group admins manage their own group. |
| Security | *Department + group admins* permission level; group-scoped visibility. |
| Shifts | Shift groups per station. |
| Records | Group anchor for numbering and group-scoped visibility. |
| Checklists / Work orders | Target type *Group / station*; assignment routing. |
| Inventory | Any group can be a stock location. |
| Notifications | Low-availability alerts per group. |

## Setup examples

| Department | Structure |
|---|---|
| **Single-station volunteer fire** | One station group. Everyone in it. |
| **Multi-station fire** | Organizational *Battalion 1/2* → Stations 1–6 with geofences; officers as group admins. |
| **County EMS** | Stations per base; organizational *North / South division*. |
| **SAR** | Organizational *Ground / Technical / K9 / Support* teams; one station for the cache / meeting point. |
| **Emergency management** | Station: *EOC*, *Alternate EOC*; organizational groups per section (Operations, Planning, Logistics, Finance) and per ESF. |
| **Security company** | Organizational group per **client**, station groups per **site** (with address and geofence for alarm response); site supervisors as group admins. |
| **Delivery / transit** | Station per depot; organizational groups per route region. |
| **Industrial** | Station: *Main plant*, *Tank farm*, *Warehouse*; organizational *Day / Night ERT*. |
| **Any department with mutual aid** | Organizational *Mutual aid* marked **External resources** → a station per neighbouring service. |
| **Event medical** | Stations per aid post; organizational *Emergency centre* marked **External resources** → the public ambulance bases. |

## Technical reference

| Item | Value |
|---|---|
| Controller | `GroupsController` |
| Routes | `/User/Groups/{Index,NewGroup,EditGroup,DeleteGroup,Geofence}?departmentGroupId=` |
| Policies | `Group_View/Create/Update/Delete` |
| Data endpoints | `GetAllGroups`, `GetMembersForGroup?groupId=`, `GetGroupsForCallGrid`, `SaveGeofence` |
| Model | `DepartmentGroup` (`Type` 1 = Organizational, 2 = Station, `IsExternal`), `DepartmentGroupMember`, `Address`, `Geofence` (polygon + colour) |
| External resources | `DepartmentGroup.IsExternal` (M0510), inherited by child groups. The v4 Groups, Units, Personnel, Dispatch and Mapping results carry `IsExternal` on every row; nothing is left out of the API, the apps decide what to show |
| Events | `GroupAddedEvent`, `GroupUpdatedEvent`, `UserAssignedToGroupEvent` |

:::tip Troubleshooting Group Visibility
If members cannot see units, personnel, or calls outside their station, check group visibility permissions in [Troubleshooting Sign-In, Access & Permissions](../troubleshooting/sign-in-access-and-permissions).
:::
