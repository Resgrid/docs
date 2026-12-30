---
sidebar_position: 6
title: Maps, GPS & Routes
---

# Troubleshooting Maps, GPS & Routes

Use this guide when personnel or unit pins do not appear on the map, the map opens in the wrong area, offline map packs fail to update, or route tracking does not advance.

---

## A member or unit pin is missing from the live map

### 30-Second Check
Check two department settings: **Department → Settings → Hide Unavailable on Map** and **Department → Settings → Mapping Settings → Location TTL (expiration)**.

### Step-by-Step Fix
1. **Hidden because of staffing level:**
   - If **Hide Unavailable on Map** is checked, any member whose staffing level has meaning **Unavailable** or **Off Duty** is intentionally hidden from all maps.
2. **Location TTL expired (pin aged out):**
   - Open **Department → Settings → Mapping & BigBoard Settings** ([Mapping](../web-app/mapping)) and check the **Personnel / Unit Location TTL**. If a device hasn't transmitted a GPS update within that window, Resgrid hides the stale pin so dispatchers don't rely on old locations.
3. **Check map location permissions:**
   - Open **Department → Security → Permissions** and confirm the viewer holds **Can See Personnel Locations** and **Can See Unit Locations** (and check whether **Lock to Group** restricts them to their own station).
4. **Check device OS background location permission:**
   - Open **Responder / Unit → Settings → Location** and confirm **Background Geolocation** is enabled.
   - **Android:** Android requires **Allow all the time** (not *Only while using the app*) for live tracking while the screen is locked.
   - **iOS:** Set Location access to **Always** with **Precise Location** enabled.
5. **Hardware GPS tracker vs. app GPS priority:**
   - If a unit has a [hardware GPS tracker](../web-app/unit-tracking) bound to it (Teltonika, Digital Matter, Traccar, etc.) with higher source priority than the Unit app, verify the hardware tracker is powered on and reporting — stale hardware feeds can override or mask phone GPS depending on your priority order.

---

## The map opens in the wrong city or zoomed way out

### Step-by-Step Fix
1. Open **Department → Settings** ([Department Settings](../web-app/department-settings)).
2. Enter your exact **Default Map Center GPS Coordinates** in **decimal degrees** (for example `44.0521` and `-123.0868` — never degrees/minutes/seconds like `44°03'07"N`).
3. Open **Department → Settings → Mapping & BigBoard Settings** and set **Map Zoom Level** (typically `11`–`13` for a town/city district, `9`–`10` for a county).
4. Click **Save**. Every map across the Web System, BigBoard, Dispatch, Unit, IC, and Responder opens centered on those coordinates (unless overridden per BigBoard Map Widget).

---

## The map is covered in hydrants or other pins {#map-too-crowded}

### Step-by-Step Fix
1. **On a call map on the website** (New Call, Update Call, Add Archived Call): clear **Hydrants** or a layer in the corner of the map to help yourself now. For everyone and for good, a department administrator sets it to **Hide** under **Mapping → Layers → Layers on call maps**.
2. **On a Big Board:** open **Configure Dashboard → Map** and switch it off. The choice stays on that display.
3. **In Dispatch, Unit, Responder or IC:** tap the **layers** button on the map and switch it off. The choice stays on that device.
4. **Pins still there?** They may be a type of point of interest or a map layer instead of hydrant records. Switch those off by their own names.

The full guide is [Clear a crowded map](../how-tos/map-layer-visibility).

---

## Offline map packs aren't downloading or show an amber "Stale" badge

### Step-by-Step Fix
1. Open **Settings → Offline Maps** in any Resgrid app (Responder, Unit, IC, Dispatch, or BigBoard).
2. **Wi-Fi-only switch:** By default, large offline map pack downloads wait for a Wi-Fi connection so they don't burn cellular data. Connect the tablet/phone to station Wi-Fi (or toggle Wi-Fi-only off if your vehicles have unlimited cellular).
3. **Storage space:** Verify the device has sufficient free storage (response-area vector packs are typically tens to hundreds of MB).
4. **Amber "Offline map · updated N days ago" badge:** The app switches to offline tiles automatically when connectivity drops or base tile requests fail, and shows an amber badge once a pack ages past the department's stale threshold. Reconnect to Wi-Fi and tap **Check for updates** in **Settings → Offline Maps** to refresh the pack.

---

## A unit's route isn't auto-checking stops or showing live ETA

### Step-by-Step Fix
1. **Verify the route is actually running (not paused):**
   - In the **Unit app**, open **Routes** and check whether the run is **Active** or **Paused**. A paused route suspends stop check-ins until resumed.
2. **Check stop geofence radius:**
   - Open **Mapping → Routes → Edit Route** in the Web System and verify each stop's coordinates and geofence radius (if a stop's pin is across the highway or its radius is too small, the truck won't trigger automatic arrival — crews can always tap **Check In** manually).
3. **Route attached to a call:**
   - When a dispatcher attaches a route to a call, the route starts automatically in the **Unit app** as soon as the crew sets that call as their **Active Call**. If the unit already has another route running, the app prompts the crew to finish, cancel, or keep the existing run first.
4. **Live ETA chips not showing on Dispatch or BigBoard:**
   - Live navigation ETAs appear when a unit is actively navigating to a call or stop with live GPS fixes; ETA chips mark stale after 60 seconds without an update and hide after 120 seconds.
