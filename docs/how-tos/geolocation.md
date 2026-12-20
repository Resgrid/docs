---
sidebar_position: 13
title: Geolocation and AVL
---

# Geolocation and AVL

Resgrid uses the **Responder** and **Unit** mobile apps on phones and tablets to send live GPS coordinates back to your department map, Big Board, and Dispatch Console.

## Personnel (Responder App)

The [Resgrid Responder app](../apps/responder) reports individual member locations when geolocation is enabled.

:::tip Device Geolocation Permissions
To send continuous GPS updates, allow **Location** access (set to **Always** for background updates) in your device settings for Resgrid Responder. See [Troubleshooting Maps, GPS & Routes](../troubleshooting/maps-gps-and-routes) if pins are not moving.
:::

![Resgrid Responder Settings screen showing geolocation, preferences, and notification options](/img/apps/responder/settings.png)

### Responder Realtime Location Updates

When **Realtime Geolocation** is enabled and the app is open, Resgrid sends updated coordinates automatically at regular intervals. If realtime updates are disabled but location permission is granted, Resgrid still attaches your current GPS coordinates whenever you submit a status change (such as *Responding*).

### Responder Background Geolocation

Enabling **Background Geolocation** allows Resgrid Responder to keep updating your position on the map while the app is minimized or your screen is locked.

:::danger Battery Usage
Background Geolocation increases battery consumption. Disable it on personal phones when you are off duty or operating away from chargers for extended periods.
:::

## Units, Apparatus, and Teams (Unit App)

Mount a tablet running the [Resgrid Unit app](../apps/unit) in each vehicle or apparatus to broadcast continuous AVL telemetry for the unit. Administrators can configure how long unit and personnel pins remain visible on the map under **Department Settings → Mapping Settings** ([Department Settings → Mapping & Big Board settings](../web-app/department-settings#mapping--big-board-settings)).
