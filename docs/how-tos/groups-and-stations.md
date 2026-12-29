---
sidebar_position: 2
title: Creating Groups & Stations
---

# How-To: Creating Groups & Stations

Groups are the structural backbone of Resgrid. They organize where your people and vehicles live, who administers each location, which units belong to which station, and how station-based dispatches and permissions work.

This guide explains the **critical difference between Resgrid's two group types** and walks you step-by-step through creating groups, assigning Group Admins, and drawing response geofences.

![Stations and Groups list showing Station groups, Organizational groups, member counts, and Edit/Geofence actions](/img/web-app/groups/index.png)

---

## Station Group vs. Organizational Group: What Is the Difference?

Before clicking **Add New Group**, choose the right group type. You **cannot change the type later**, and picking the wrong one is the most common setup mistake for new administrators.

| Feature | **Station Group** | **Organizational Group** |
|---|---|---|
| **What it represents** | A **physical place** with a real-world address or GPS coordinates. | A **logical, functional, or administrative bucket** with no physical address. |
| **Examples** | *Station 1 - Headquarters*, *Base 2 - South*, *Main Plant*, *Client Site: Riverfront Mall*, *Central Depot*, *EOC*. | *Battalion 1*, *Operations Division*, *Hazmat Team*, *K9 Unit*, *Client Account: Acme Corp*, *Day Shift ERT*. |
| **Has an address?** | **Yes** (street address, decimal lat/long, or what3words). | **No**. |
| **Can hold Units (Vehicles / Apparatus)?** | **Yes** — Units are assigned to Station Groups so closest-unit dispatch knows where they live. | No (assign units to the Station Group nested under it). |
| **Can have a Geofence?** | **Yes** — its first-due area. Station-based Run Cards use it. | **Yes** — a service area for group-scoped dispatch and the map. Run Cards don't use it. |
| **Appears in "Responding to Station" destination list?** | **Yes** — responders can mark themselves responding to this physical station. | No. |
| **Can act as an Inventory Stockroom Location?** | **Yes** — store consumables and station equipment here. | **Yes**. |
| **Can be marked as External resources?** | **Yes** — a partner with one base. | **Yes** — a partner with several bases. The groups under it follow. |
| **Has its own dispatch email address?** | **Yes**, created automatically. | **Yes**, created automatically. |
| **Can be a Parent Group to nest other groups?** | Yes (less common). | **Yes** — ideal for nesting *Battalion → Stations* or *Client Account → Client Sites*. |
| **Can scope Security Permissions & Group Admins?** | **Yes**. | **Yes**. |

:::important One Primary Group Per Person
In Resgrid, every member can belong to **one primary Group** at a time.
- If a person works at a physical location (for example, *Station 1*) **and** is also on a specialty team (for example, *Hazmat* or *Water Rescue*), put them in **Station 1** as their **Group**, and make *Hazmat* or *Water Rescue* a **[Personnel Role](roles-and-assignments)** (members can hold **unlimited roles**!).
- Use Organizational Groups as **parent containers** (for example, *Client: Acme Corp* → child Station Groups *Acme Tower* and *Acme Warehouse*) or for teams that do not have separate physical stations (such as a county SAR unit's *Ground*, *K9*, and *Technical* teams).
:::

---

## Step 1 — Open Stations and Groups

1. Click your **Department Name** in the top-right navigation bar to open the Department Menu.
2. Select **Stations and Groups**.
3. Click the **Add New Group** button in the upper-right corner. Only department administrators see it.

![New Group form for a Station Group: group type, name, parent group, address, icon, printer and external resources](/img/web-app/groups/new-group.png)

---

## Step 2 — Create a Station Group (Physical Location)

Use this path for every firehouse, ambulance base, client property, depot, lifeguard tower sector, or EOC building:

1. **Group type:** Select **Station Group**. The address fields appear.
2. **Group Name:** Enter a clear, recognizable name of up to 50 characters (for example, `Station 1 - Headquarters` or `Site A - North Campus`).
3. **Parent Group** *(optional)*: If this station belongs to a larger division, battalion, or client account, select that Organizational Group here. Create the parent first; the list offers only groups that have no parent themselves.
4. **Station Address:** Enter the physical **Street Address**, **City**, **State/Province**, **Postal Code**, and **Country** — or enter **GPS Coordinates** (decimal latitude/longitude) or a **what3words** address for rural/remote locations. Use one of the three: if you enter coordinates, the street address is not kept.
   - *Impact:* Resgrid uses these coordinates to place the station pin on maps, calculate *Responding to Station* ETAs, and measure distance for *In Quarters* units on Run Cards.
5. **Group Admins:** Select the officer, site supervisor, or depot manager who should administer this group.
   - *Impact:* Group Admins can manage members, shifts, checklists, and records inside their own group when permissions are set to *Department + Group Admins* (see [Security & Permissions](security-and-permissions)).
6. **Group Users:** Select any members already in Resgrid who belong to this station. *(If you have not invited users yet, leave this blank and assign their group when you add them in [Adding & Inviting Users](adding-and-inviting-users).)*
7. **Optional Station Features:**
   - **Custom icon:** Upload a small picture (128×128 pixels works well) to use as this station's marker on the maps.
   - **PrintNode Printer:** Click **Select Printer** and choose a connected station printer if you want calls dispatched to this station to print automatically in the bay.
   - **External resources:** Leave this off for your own stations. See [Groups That Belong to Another Organization](#external-groups).
8. Click **Save Group**.

The list now shows the station with its own **Dispatch Email** and **Message Email**. Resgrid creates them for every group. An email to the dispatch address creates a call for this group only, so share it only with a sender you trust.

---

## Step 3 — Create an Organizational Group (Logical Team or Parent Container)

Use this path for battalions, divisions, specialty teams without a physical building, EOC sections/ESFs, or multi-site client accounts:

1. Click **Add New Group**.
2. **Group type:** Select **Organizational Group**. *(The address and icon fields go away.)*
3. **Group Name:** Enter the container or team name (for example, `Battalion 1`, `Operations Section`, or `Client: Mercy Health System`).
4. **Parent Group:** Leave this on **None** for a container. A group that has a parent can't be chosen as the parent of another one.
5. **Group Admins & Group Users:** Add any managers or members who belong directly to this group (or leave empty if it is purely a parent container for child Station Groups).
6. Click **Save Group**.
7. Open each station that belongs under it with **Edit**, choose it as **Parent Group** and save.

![New Group form for an Organizational Group, without address or icon fields](/img/web-app/groups/new-group-organizational.png)

:::caution Dispatching a parent does not page its stations
Sending a call to *Battalion 1* pages only the people directly in *Battalion 1*. To reach the crews at Stations 1 to 3, dispatch those stations, or use a [run card](../web-app/run-cards).
:::

---

## Step 4 — Draw a Geofence (First-Due / Service Area)

Drawing a geofence around each Station Group tells Resgrid which station "owns" any incident inside that boundary.

1. On the **Stations and Groups** list, click **Geofence** next to your group.
2. Pick a **District Color** so different stations or client sites stand out visually on the map.
3. Click around the perimeter of the station's first-due district, property line, or service zone on the map to form a closed polygon with at least three points.
4. Click **Save Geofence**.

![Station Geofence editor showing a drawn response area polygon on the street map](/img/web-app/groups/geofence.png)

To remove an area later, click **Clear Geofence** and then **Save Geofence**.

**How geofences impact your system:**
- **Station-based Run Cards** find the station whose geofence contains a new call and recommend that station's units first, then the next nearest station's. (With [**Use own resources first**](../web-app/run-cards#own-resources-first) on, your own stations go before an external one.)
- **Group-scoped dispatch** uses the geofences of both group types to find the group that covers a location.
- **Mapping & Big Board** can display shaded response zones so dispatchers and officers see boundaries at a glance.

---

## Groups That Belong to Another Organization {#external-groups}

Do you keep a mutual-aid partner's or a subcontractor's units in your department? Build their part of the tree the same way, then mark it:

1. Create an **Organizational Group** for the partner, for example `County Emergency Center`, with **External resources** ticked.
2. Create a **Station Group** for each of their bases under it, with its address. You don't need to tick these; they follow the parent.
3. Put their units, and any of their people who have accounts, in those stations. Keep your own out.

The list shows an **External** badge on the parent and on every group under it:

![Stations and Groups list with External badges on the partner organization and its two bases](/img/web-app/groups/external-list.png)

Run cards can still propose these units, but the Dispatch app and the Big Board show only your own unless someone turns the others on. Follow [External & Mutual-Aid Resources](external-resources) for the whole setup, including whether run cards use them as equals or as a backup.

## Bulk Importing Many Stations or Sites

Have 15+ stations, depots, or client sites in a spreadsheet? Use **Department Menu → Import & Migration** to upload all Stations and Groups in one validated preview before saving. See [Stations and Groups Import Reference](../web-app/import-and-migration/stations-and-groups).

## Common Pitfalls & Quick Fixes

- **Cannot delete a group?** Resgrid blocks deleting a group while it still holds active members, child groups, units, or shifts, and lists them on the **Delete** page. Reassign those people and units to another group first. A group with inventory history stays.
- **Picked the wrong group type?** The type can't be changed. Create a new group, move the people and units over, and delete the old one. The new group gets new email addresses.
- **A person is missing from Group Users?** They are already in another group. Take them out of that one first.
- **Members cannot see other stations' personnel, units, or map pins?** Check **Department Menu → Security & Permissions** — if **Group only** is set on **Who can view users**, **Who can view units**, or **Who can see the location of personnel / units**, regular members only see their own group. These settings do not filter calls. See [Troubleshooting Sign-In, Access & Permissions](../troubleshooting/sign-in-access-and-permissions).

## Full Detailed Reference

For technical details, group dispatch emails, PrintNode integration, and module interactions, see the full [Groups & Stations Reference](../web-app/groups-stations).
