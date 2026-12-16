---
sidebar_position: 4
title: Creating & Assigning Roles
---

# How-To: Creating & Assigning Personnel Roles

**Roles** are one of the most powerful features in Resgrid — and one of the easiest to set up cleanly when you understand what they do.

A **Role** represents a **skill, qualification, function, or permission tier** that a member holds — such as *Interior Firefighter*, *Driver/Operator*, *Paramedic*, *K9 Handler*, *Site Supervisor*, *Dispatcher*, or *Chief Officer*.

Unlike Groups (where each person belongs to **only one** primary station or group), a person can hold **as many Roles as they are qualified for** (for example, *Company Officer* + *Paramedic* + *Driver/Operator*).

![Personnel Roles management screen showing department roles, member counts, drag-and-drop role priority order, and Edit actions](/img/web-app/personnel/roles.png)

---

## Roles vs. Ranks vs. Groups vs. Permissions

New administrators often mix up these four concepts. Here is how they stay cleanly separated in Resgrid:

| Concept | What It Represents | How Many Per Person? | Example |
|---|---|---|---|
| **Role** (`Personnel → Manage Roles`) | Functional skills, dispatch groups, and permission audiences. | **Multiple** (unlimited) | *Paramedic*, *Driver/Operator*, *Hazmat Tech*, *Dispatcher* |
| **Rank** (`Department → Types → Ranks`) | Organizational hierarchy / title / badge rank. | **One** | *Chief*, *Captain*, *Lieutenant*, *Sergeant*, *Lead Guard* |
| **Group / Station** (`Department → Stations & Groups`) | Physical building or primary administrative division. | **One** | *Station 1*, *South Base*, *Client Site A* |
| **Permission** (`Department → Security & Permissions`) | Rules controlling *who can do what* (often granted via *Admins + selected roles*). | Evaluated automatically | *Create Call = Admins + Chief Officer, Dispatcher* |

**Best Practice:** Create Roles around **what you dispatch by, report on, or grant permissions to** — not just job titles. If you want to page all Paramedics or receive a low-availability alert whenever fewer than 2 Driver/Operators are available, *Paramedic* and *Driver/Operator* must be **Roles**.

---

## Step 1 — Create Your Personnel Roles

1. Open **Left Menu → Personnel**.
2. Click **Manage Roles** in the top-right toolbar.
3. Click **Add Role**.
4. Enter:
   - **Role Name:** Short, unmistakable name (for example, `Driver/Operator`, `Paramedic`, `Armed Guard`, `Dispatcher`).
   - **Description:** Optional explanation of when this role should be assigned.
   - **Users in Role:** Optionally select existing department members right away to add them to this role immediately.
   - **Map Icon** *(optional)*: Upload a custom icon (for example, a star for *Chief Officer*, a Star of Life for *Paramedic*) so this role stands out on the live map and mobile apps.
5. Click **Save Role**.
6. Repeat for every core capability or function your organization tracks.

![Role custom map icon picker showing preview on light map, dark map, and roster lists](/img/web-app/personnel/role-icon.png)

---

## Step 2 — Set Role Display Order (Map Icon Priority)

Because one person can hold multiple roles (for example, *Chief Officer*, *Paramedic*, and *Firefighter*), Resgrid needs to know **which role's icon wins** on the live map and Big Board:

1. On **Personnel → Manage Roles**, drag the rows (or use the up/down arrows) to place your highest-priority command or specialty roles at the top (for example: `1. Chief Officer`, `2. Company Officer`, `3. Paramedic`, `4. Driver/Operator`, `5. Firefighter`).
2. Click **Save Order**.
3. *Impact:* Every member's map pin automatically shows the icon of the **first role they hold** in this order that has an icon configured, across the Web Map, Responder, Unit, IC, and Dispatch apps.

---

## Step 3 — Assign Roles to Users (Two Easy Ways)

You can assign roles either **one person at a time** or **in bulk across an entire role**:

### Method 1 — Bulk-Assign Many People to One Role (Fastest During Initial Setup)
1. Go to **Left Menu → Personnel → Manage Roles**.
2. Click **Edit** next to a role (for example, *Driver/Operator*).
3. Check or select every member who holds that qualification in the **Users in Role** picker.
4. Click **Save**.

### Method 2 — Edit One Person's Roles (Best for New Hires or Promotions)
1. Go to **Left Menu → Personnel**.
2. Click **Edit** next to the member's name (or open **View → Edit Profile**).
3. Scroll to the **Roles** selector and add or remove their roles.
4. Click **Save**.

---

## Step 4 — Put Your Roles to Work Across Resgrid

Once your roles are assigned, they immediately unlock automation across the entire system:

- **Targeted Call Dispatch:** When creating a call (or a Call Template), pick a Role (for example, *Hazmat Tech* or *Duty Supervisor*) to page everyone with that qualification regardless of which station they are in.
- **Role-Based Security Permissions:** Under **Department → Security & Permissions**, set permissions like *Create Call*, *Dispatch App Login*, or *Command App Login* to **Admins + Selected Roles** (for example, your *Dispatcher* and *Officer* roles) instead of making everyone a full Department Admin. See [Security & Permissions](security-and-permissions).
- **Low-Readiness Threshold Alerts:** Under **Department → Notifications**, trigger an automatic alert to leadership whenever available members in a critical role drop below your minimum (for example, *Driver/Operator available < 2* or *Paramedic available < 1*).
- **Shift Quotas & Run Cards:** Require specific role counts on shift days and Run Cards.
- **Certification Enforcement (Free):** Under **Personnel → Roles → *role* → Required certifications** (or **Certifications → Certification types → Requirements**), link required licenses or qualifications to a role (for example, *Paramedic* requires active *State Paramedic License* + *ACLS*). Linking requirements alone only informs: **Enforcement mode** in the Certifications settings defaults to **Off**. Choose **Warn only** to show warnings and send notifications on role changes, or **Enforce** to block adding an unqualified member to the role and to **remove** members from the role once a mandatory certification has lapsed for longer than the **grace period** (30 days by default; each requirement can override it). See [Certifications](../web-app/business-ops/certifications).

## Role Examples by Organization Type

- **Fire Department:** *Chief Officer*, *Company Officer*, *Interior Firefighter*, *Exterior Firefighter*, *Driver/Operator*, *EMT / Paramedic*, *Hazmat Tech*, *Probationary*.
- **EMS / Private Transport:** *Paramedic*, *AEMT*, *EMT-Basic*, *Critical Care RN*, *Wheelchair Van Driver*, *FTO*, *Field Supervisor*, *Dispatcher*.
- **Security & Facilities:** *Operations Manager*, *Site Supervisor*, *Armed Officer*, *Unarmed Officer*, *Mobile Patrol*, *SOC Dispatcher*, *Facilities Tech*.
- **Delivery / Field Service:** *Dispatcher*, *Depot Supervisor*, *CDL Driver*, *Delivery Driver*, *Field Technician*, *Fleet Mechanic*.
- **SAR / Emergency Management / IMT:** *Incident Commander*, *Ops Section Chief*, *Planning Chief*, *Logistics Chief*, *Finance Chief*, *K9 Handler*, *Swiftwater Tech*, *Drone Pilot (Part 107)*.

## Full Detailed Reference

See [Personnel & Roles](../web-app/personnel#roles) and [Custom Map Icons](../web-app/mapping#personnel-role-icons-and-role-order) for technical details and status-specific role icons.
