---
sidebar_position: 46.7
title: People Counts
---

# People Counts

People Counts shows how many people are in each counted area right now, against its capacity, with the day's entries and exits. An area can be a beach zone, a pool deck, a convention hall, an entrance, a festival field or a stadium gate. Counts arrive two ways:

- **From a counting system**: people counters, turnstiles, or camera systems that count on the device and send only the numbers. They send counts to the Resgrid API with a department API key.
- **As head counts**: staff enter the number of people in an area on the People Counts page.

Uses include beach and pool attendance for lifeguard agencies, crowding at concerts and festivals for security and event medical teams, and hall and entrance occupancy for convention operations.

**Counts only.** Resgrid stores numbers per area and minute. The API has no field for an image, a video, a device identifier, a phone's address or anything else about a person; anything extra in a request is ignored and never stored. Choose a counting system that anonymizes at the edge, so no image ever leaves the device.

**Department menu → People Counts.** The menu item appears for department admins always (so they can set it up) and for every member once the department has an active area.

![People Counts live occupancy page showing area counts, capacities, and head-count entry](/img/web-app/people-counts/index.png)

## The live page

The page lists active areas grouped by their [station or venue](groups-stations.md), refreshing every minute. Each area shows:

| Column | What it shows |
|---|---|
| **Now** | The newest occupancy count (people in the area) and when it was counted. A count older than 30 minutes is shown as *out of date*. |
| **Capacity** | The area's capacity, a bar of how full it is, and its level: **Normal**, **Nearly full** (at or above the nearly-full percent, 85 % by default) or **Full** (at or above capacity). An area without a capacity shows *No capacity set*. Out-of-date counts show no level. |
| **Entries today / Exits today** | People who came in and went out since midnight in the department's time zone, when the counting system sends entries and exits. |
| **Highest today** | The highest single count since midnight. |
| **Head count** | A box to enter the number of people in the area now, for members allowed to [record people counts](#who-can-do-what). |

Each station's heading also shows the total of its areas' up-to-date counts.

## Setting up areas

Department admins open **People Counts → Areas** and add each area:

| Field | What it is |
|---|---|
| **Name** | What staff see, for example *Hall A* or *North Beach – Tower 4 zone*. |
| **Code** | What counting systems send with their counts: letters, digits, dots, dashes and underscores, starting with a letter or digit. Stored in lower case and unique in the department, for example `hall-a` or `north-beach`. |
| **Station or venue** | The group the area belongs to (optional). It groups the live page, filters the report and limits head counts when **Group only** is on. |
| **Capacity** | The most people the area may hold (its occupancy limit). Leave blank for no capacity, and so no levels or alerts. |
| **Nearly full at** | The percent of capacity at which the area is nearly full, 50 to 100 (default 85). |
| **Order** | Order of the area within its station on the live page and report. |
| **Active** | An inactive area refuses counts and is left off the live page; its history stays in the report. |

A department can have up to 500 areas. **Delete** removes an area with all of its counts.

Changing an area's capacity or nearly-full percent re-reads its level from the newest count without raising an alert: an alert is for a count crossing a line, not for the line moving.

## Sending counts from a counting system

1. Under **Security → API Keys**, create a key with the scope **Send people counts** (`peoplecounts.write`) for the counting system. See [API authentication → Department API keys](../api/authentication#department-api-keys).
2. Give each area a code, and set the same code in the counting system or its bridge.
3. The system posts its counts:

```bash
curl -X POST "https://api.resgrid.com/api/v4/PeopleCounts/SubmitCounts" \
  -H "X-Resgrid-ApiKey: rgk_XXXXXXXX_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX" \
  -H "Content-Type: application/json" \
  -d '{ "counts": [
        { "area": "hall-a", "time": "2026-07-04T14:15:00Z", "occupancy": 812 },
        { "area": "hall-a", "time": "2026-07-04T14:00:00Z", "minutes": 15, "entries": 120, "exits": 98 }
      ] }'
```

| Field | Meaning |
|---|---|
| `area` | The area's code (case does not matter). |
| `time` | When the count was taken, ISO 8601 with `Z` or an offset. Cut to the minute. |
| `occupancy` | The number of people in the area at `time`. |
| `entries`, `exits` | The people who came in and went out during the `minutes` starting at `time`. |
| `minutes` | The length of the entries/exits interval: 1, 5, 10, 15, 20, 30 or 60. The interval starts on a multiple of it past the hour (a 15-minute interval starts at :00, :15, :30 or :45). |

A count needs `occupancy`, `entries` or `exits`, or several of them. The rules:

- Up to **1000 counts** per request. Counts up to **30 days old** are accepted, and up to 5 minutes ahead (for clock drift).
- Values run from 0 to 1,000,000.
- **Each count is checked on its own.** The response says how many were stored and lists each refused count with its position, a code and a message: `unknown-area`, `inactive-area`, `no-time`, `too-old`, `in-future`, `no-count`, `out-of-range`, `bad-interval`, `misaligned-interval`.
- **Sending a count again replaces it** (same area and minute), so a sender can retry safely. An occupancy count replaces only the occupancy of that minute; an entries/exits count replaces only the entries and exits.

```json
{ "Data": { "Accepted": 1, "Rejected": [ { "Index": 1, "Area": "nowhere", "Code": "unknown-area", "Message": "No area of this department has this code." } ] }, "Status": "success" }
```

A display or partner dashboard can read the live numbers with a key holding **Read people counts** (`peoplecounts.read`): `GET api/v4/PeopleCounts/GetCurrentCounts` returns each active area's code, name, station, newest occupancy and its time, whether it is out of date, capacity, percent of capacity, level, and today's entries, exits and highest count.

Members' own sign-ins can also call both endpoints: sending needs department admin rights, reading needs department membership.

## Head counts

On the live page, members allowed to record people counts type the number of people in an area now and click **Save**. The count is stored for the current minute as a manual count, with the member who entered it, and moves the level like any other count.

## Capacity alerts and workflows

Only the area's **newest, fresh** occupancy count (30 minutes old or less) moves its level, so a late or backfilled count never sends an alert. Rising takes effect at once. Falling back needs the count 5 points of capacity below the line (for an area of 1,000 at 85 %, *Nearly full* starts at 850 and ends below 800; *Full* starts at 1,000 and ends below 950), so a count wavering around a line raises one alert, not one per count.

Each crossing raises one [workflow](workflows.md) trigger:

| Id | Trigger | When it fires |
|---|---|---|
| 324 | People count area nearly full | The area went from Normal to Nearly full. |
| 325 | People count area full | The area reached its capacity. |
| 326 | People count area back to normal | The area fell back below the nearly-full line. |

Falling from Full to Nearly full raises nothing. Variables (prefix `people_count_event`): `change`, `area_id`, `area_name`, `area_code`, `station_group_id`, `station_name`, `occupancy`, `capacity`, `warning_percent`, `percent_of_capacity`, `counted_on`, `occurred_on`. Use them to message the venue's supervisors, post to a chat channel or call a partner's system.

## Report

**People Counts → Report** covers up to two years ending today, for all areas, one station or venue, or one area. Hours and days are in the department's time zone.

- **Summary**: days with counts, entries and exits, the busiest hour and its occupancy.
- **By area**: capacity, days with counts, the highest count and when, average occupancy, entries, exits and hours at capacity.
- **Trend** by day (up to 62 days), week or month, with a bar for entries (or occupancy when no entries are counted).
- **By hour of day**: average occupancy and average entries per day for each hour, to plan staffing.
- **Average occupancy by day of the week and hour**, as a heat map.

Occupancy for several areas together is the sum of their hourly averages; an area's highest count is its highest single count. **Download CSV** gives the same sections in a spreadsheet.

Readings are kept 35 days; the hourly figures the report uses are kept for good.

## Who can do what {#who-can-do-what}

| Action | Who |
|---|---|
| See the live page and report | Every member, once an active area exists |
| Add, change or delete areas | Department admins |
| Create API keys for counting systems | Department admins ([API keys](security-permissions.md#api-keys)) |
| Enter head counts | [Record people counts](security-permissions.md#public-conditions) (permission 141). With no setting: department admins for every area, and group admins for their own station's or venue's areas only. |
