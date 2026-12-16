---
sidebar_position: 5
title: Adding Units & Crew Roles
---

# How-To: Adding Units, Unit Types & Crew Roles

In Resgrid, a **Unit** is any operational resource you dispatch, track on the map, inspect with checklists, or staff with a crew. Depending on your organization, Units might be **fire engines, ambulances, wheelchair vans, patrol cruisers, fixed guard posts, delivery trucks, lifeguard towers, rescue boats, or SAR field teams**.

This guide walks step-by-step through creating **Unit Types**, adding **Units**, defining **Crew Roles (Seats)**, and connecting them to the **Unit app** or **hardware GPS trackers**.

![Units roster showing Cedar Valley apparatus grouped by Station with live statuses, unit types, and crew role indicators](/img/web-app/units/index.png)

---

## Step 1 — Create Your Unit Types First

Always create your **Unit Types** *before* adding individual Units. Each Unit Type lets you bind a shared **Custom Unit Status set**, a **Unit Class** (for analytics & NERIS), and a **custom map icon**.

1. Click your **Department Name** in the top-right bar → **Types** (or **Department Settings → Types**).
2. Open the **Unit Types** tab and click **New Unit Type**.
3. Configure these fields:

| Field | What It Does & Why It Matters |
|---|---|
| **Unit Type Name** | Category name (for example, `Engine`, `ALS Ambulance`, `Patrol Cruiser`, `Fixed Post`, `Delivery Van`, `Rescue Boat`). |
| **Unit Class** | Standard classification used for analytics, Run Cards, and NERIS reporting (for example, *Engine*, *Ambulance*, *Command*, *Support*). |
| **Custom Status Set** | Selects which status buttons appear for units of this type (for example, *Medic Unit Statuses* with *Transporting* and *At Hospital* vs. *Fire Apparatus Statuses*). Leave default now and update after completing [Custom Statuses & Meanings](custom-statuses-and-meanings). |
| **Custom Map Icon** | Optional icon displayed on maps and Big Board for every unit of this type. |

4. Click **Save**.

![New Unit Type dialog showing Unit Type name, Unit Class, and Custom Status Set binding](/img/web-app/types/new-unit-type.png)

---

## Step 2 — Add Each Unit and Define Its Crew Roles (Seats)

1. Open **Left Menu → Units**.
2. Click **New Unit** in the top-right corner.
3. Fill in the Unit details:
   - **Unit Name:** Unique call sign or identifier (for example, `Engine 1`, `Medic 12`, `Patrol 4`, `North Gate Post`, `Van 14`).
   - **Unit Type:** Select the type you created in Step 1.
   - **Station Group:** Select the physical **Station Group** where this unit is housed or based. *(Closest-unit dispatch uses this station's coordinates whenever the unit is in **In Quarters** status.)*
   - **VIN / Plate / Four-Wheel Drive / Special Permit:** Optional vehicle metadata shown on the Unit profile and maintenance logs.
4. **Add Unit Crew Roles (Seats):**
   - Click **Add Role** to define the seats assigned to this unit (for example, on *Engine 1*: `Officer`, `Driver/Operator`, `Firefighter 1`, `Firefighter 2`; on *Medic 2*: `Paramedic`, `EMT`; on *Van 14*: `Driver`).
   - Mark each seat the unit cannot run without (such as `Driver` or `Paramedic`) as **required**. Only required seats make the unit show as partially staffed while they are empty; adding a role alone does not.
   - **Why Crew Roles matter:** Crews sign into their specific seat from the **Unit app** or **Units → Unit Staffing** on the web. Dispatchers, officers, and Big Board immediately see who is riding on every rig (`3 of 3 Roles`) — and on Run Cards or Deployments, Resgrid can flag when a required seat (like *Driver* or *Paramedic*) is empty.
5. Click **Save Unit**.

![New Unit form showing unit name, unit type, station group, vehicle details, and crew role seats](/img/web-app/units/new-unit.png)

---

## Step 3 — Assign Crew Seats (Active Unit Staffing)

Crews can sign into seats two ways:
- **In the Vehicle Cab:** Open the **[Resgrid Unit app](../apps/unit)** on the cab tablet, tap the **Roles** card in the sidebar, and assign the shift's crew to each seat.
- **From the Web System:** Open **Left Menu → Units → Unit Staffing**, pick the crew members for each unit's seats, and click **Save**.

![Unit Staffing screen allowing officers and dispatchers to assign personnel to unit crew seats](/img/web-app/units/unit-staffing.png)

---

## Step 4 — Connect Live Vehicle Tracking (Unit App or Hardware GPS)

To show real-time unit positions on maps, Dispatch Console, and Big Board, choose one (or both) of these options:

1. **In-Cab Tablet (`Unit App`):** Install **[Resgrid Unit](../apps/unit)** on an iPad, Android tablet, or Windows MDT, sign in, open **Settings → Active Unit**, and select this unit. While running, crews can update statuses with one tap, follow Routes, run checklists, and stream live GPS.
2. **Hardwired Vehicle GPS Trackers (`Units → Tracking`):** If your fleet already uses commercial OBD/hardwired GPS trackers (such as Teltonika, Digital Matter, or Traccar), bind each device IMEI under **Units → Tracking** ([Hardware GPS Tracking](../web-app/unit-tracking)) and give hardware GPS higher priority than tablet GPS so vehicles report continuously even when tablets are turned off.

![Hardware GPS Tracking device list bound to department units](/img/web-app/units/tracking-index.png)

---

## Step 5 — Optional: Add Custom Vehicle Fields (UDFs)

Need to store fleet-specific fields on every Unit (such as *Pump GPM*, *Tank Gallons*, *Oxygen Capacity*, *Wheelchair Lift*, *License Plate Expiration*, or *Radio ID*)?
- Open **Department Menu → User Defined Fields** ([User Defined Fields](../web-app/user-defined-fields)), select **Units**, and add custom fields that appear right on every Unit page and inside the mobile apps.

## Full Detailed Reference

For unit events history, unit certifications, unit checklists, and technical details, see [Units](../web-app/units) and [Unit App Guide](../apps/unit).
