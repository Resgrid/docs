---
sidebar_position: 46.5
title: Public Conditions Page
---

# Public Conditions Page

The Public Conditions page is a public web page that shows the current condition of each of your locations: its flag or level, its hazards, whether it is staffed, a short public note, notices you publish and the weather alerts you choose. Visitors open it from a link, the page can be embedded on a city or park website, and the same data is available as a JSON feed.

It was built for lifeguard agencies (beach flags, *Lifeguard on duty*, rip current statements), but it is generic: a ski patrol, park, trail or pool can use the *Open / Caution / Closed* levels or no levels at all.

**Department menu → Public Conditions.** The page is free on every plan. It is switched on per department with the `Public.Conditions` feature flag; if the menu item is missing, ask Resgrid support (or, on a self-hosted install, your administrator) to enable it.

![Public Conditions management screen for updating location flags, hazards, and public notices](/img/web-app/public-conditions/index.png)

## What the public sees

For each location on the page, in the order you set:

- **Level**: a coloured badge with the level's name and what it means (for example *Double red flag: water closed to the public*).
- **Staffing**: *Lifeguard on duty* / *No lifeguard on duty* (or *Staffed* / *Not staffed*) with "2 of 3 posts staffed". Staffing is worked out from your units' statuses (see [Staffing](#staffing)); you can hide it.
- **Hazards**: from a fixed list (rip currents, high surf, shorebreak, strong winds, lightning, dangerous marine life, shark sighting, water quality, cold water, heat, poor visibility, debris, flooding, air quality, ice).
- **Note**: a short public note in your own words.
- **Marine conditions**, if you turn them on: rip current risk, water temperature, surf height, waves offshore and the next two tides from NOAA (see [Marine Conditions](marine-conditions.md#on-the-public-conditions-page)).
- **Notices** for that location, and when the condition was last updated.

Above the locations: notices for the whole page and the weather alerts you chose to show. The page refreshes itself every minute and carries no scripts, cookies or tracking.

The page shows **only** those fields. It never shows member names, who changed a condition, unit names, call details, coordinates or anything else from your department. Station names are shown unless you give a location a **public name**.

## Setting it up

Department admins open **Public Conditions → Settings**.

| Setting | What it does |
|---|---|
| **Public page on** | Off (the default): the link shows a plain "not found". On: anyone with the link sees the page. Your conditions and notices are kept while it is off. |
| **Title** and **Introduction** | Shown at the top of the page (for example *Beach conditions* and your guarded hours). |
| **Level set** | *Beach warning flags* (green, yellow, red, double red), *Open, caution, closed*, or *No level* (hazards and notes only). Changing the set clears levels the new set does not have. |
| **Show staffing as** | *Lifeguard on duty / No lifeguard on duty*, *Staffed / Not staffed*, or *Do not show staffing*. |
| **Unit types that count** | One per line. Blank: every unit of the location's station counts. |
| **A status counts for (hours)** | 1–72, default 12. An older status counts as off duty, so a tower left on *Guarded* overnight shows as not staffed. |
| **Show the department's weather alerts** | *Do not show*, *Severe and extreme only* or *All levels*. Alerts come from your [weather alert](weather-alerts.md) sources and zones. |
| **Alert events to show** | One per line, exactly as issued (for example *Rip Current Statement*). Blank: every event. At most 10 alerts are shown, most severe first. |
| **Show marine conditions for each location** | Rip current risk, water temperature, surf, waves and the next tides from NOAA for each location whose station has [marine data sources](marine-conditions.md). |
| **Allow embedding on other websites** and **Websites allowed to embed** | Turns the embed address on; list the https sites (at most 10) that may frame it. Blank: any https site. |

A department whose [operating profile](department-settings.md) includes *Lifeguard and aquatic safety* starts with beach flags, *Lifeguard on duty* wording, all weather alert levels and the coastal events (rip current, beach hazards, high surf, small craft, marine and thunderstorm alerts). Other departments start with *Open, caution, closed*, *Staffed* wording and no weather alerts.

**Locations**: tick the [stations](groups-stations.md) to show, give each a public name if needed and set the order. A station taken off the page keeps its condition history and comes back with it if you tick it again. Up to 100 locations.

### The link, embed code and feed

Saving the settings the first time creates the page's link. It contains a random code, never your department's number:

- **Public link**: `/public/conditions/{code}`, to share or put on signs and social media.
- **Embed code**: an `<iframe>` for the city or park website (`/public/conditions/{code}/embed`).
- **JSON feed**: `/public/conditions/{code}/feed.json` with the same data (times in UTC) for your own website or apps.

**Replace link** gives the page a new code. The old link, embed and feed stop working within a minute; update any website that uses them.

## Updating conditions

Open **Public Conditions**. Each location shows its condition as the public sees it; members who may update it get a form under it:

1. Choose the **level** (or *No level*).
2. Tick the **hazards** that apply.
3. Write a short **note** if needed. It is public: never include names, patient details or anything about a call.
4. Click **Update**. The public page shows the change within about a minute.

Every change is logged: **History** under a location lists which level and hazards were set when and by whom. This is your flag log.

### Notices

Under **Notices**, publish a notice with a **severity** (*Information*, *Advisory*, *Warning* or *Closure*), a title, an optional body, and an optional start and end in your department's time zone. A notice can be for one location or for the whole page. Blank start: now; blank end: until removed. A notice may run up to a year; up to 50 can be current or scheduled at once. **Remove** takes a notice off the page at once.

## Who can do what

| Action | Who |
|---|---|
| Settings, locations, link, embedding | Department admins |
| Update a location's condition | The **Update Public Conditions** [permission](security-permissions.md#public-conditions). Default: department and group admins, with **Group only** on, so a group admin (a beach captain) updates their own station's location only. |
| Publish and remove notices for a location | The same members, for the locations they may update |
| Publish and remove notices for the whole page | Department admins, and holders of the permission when **Group only** is off |

Changes to the settings, the station list and the link are recorded in the [audit log](security-permissions.md#audit-logs) as *Public Conditions Page Changed* (the link's code is never written to the log).

## Staffing

A location's posts are the units of its station (only the chosen unit types, if you listed any). A post is staffed while its current status means *available* or *committed* and was set within the hours you chose. With the lifeguard status templates that means *Guarded*, *Responding*, *In Water* or *Water Closed*; *Unguarded* is off duty. A location with no counted units says nothing about staffing.

## Limits

- Conditions are set by people. Resgrid does not read flag sensors or water quality feeds; the only automatic data is the optional NOAA [marine conditions](marine-conditions.md).
- Notices and notes are shown as written, in your own language; the page's own words follow the visitor's browser language where Resgrid has a translation.
- The page is the same for everyone. It has no sign-in, comments or alerts by e-mail or SMS to the public.
- Updates from the mobile apps are not available yet; use the web app.

## Technical reference

| | |
|---|---|
| Feature flag | `Public.Conditions` (seeded off by migration M0435; enable per department or globally). Off: the staff screens and every public route return 404; data is kept. |
| Staff screens | `/User/PublicConditions` (Index, Settings, History) |
| Public routes | `/public/conditions/{token}`, `/{token}/embed`, `/{token}/feed.json`; anonymous, 120 requests per minute per IP, cached 15 seconds in process and `Cache-Control: public, max-age=30` |
| Headers | Strict Content-Security-Policy with no scripts; `X-Frame-Options: DENY` except the embed route, which sends `frame-ancestors` with the listed origins; `X-Robots-Tag: noindex, nofollow`; `Referrer-Policy: no-referrer`. The feed sends `Access-Control-Allow-Origin: *`. |
| Permission | `UpdatePublicConditions` (140) |
| Audit type | `PublicConditionsBoardChanged` |
| Tables | `PublicConditionBoards`, `PublicConditionLocations`, `PublicConditionNotices`, `PublicConditionChanges` |
