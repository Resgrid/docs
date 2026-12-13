---
sidebar_position: 46.6
title: Marine Conditions
---

# Marine Conditions

Marine Conditions shows current NOAA marine data for each of your stations: water temperature, waves and wind from a buoy, the next high and low tides, and the National Weather Service surf zone forecast with its rip current risk. It can also show a short version on the [Public Conditions page](public-conditions.md) and fill the water temperature, air temperature and wind of a record form such as the lifeguard daily log.

The data comes from public NOAA services, so it covers **United States waters only** (coasts, the Great Lakes and the territories NOAA serves). It is free on every plan.

**Department menu → Marine Conditions.** The menu item appears for every member once a station has sources, and for department admins of a department whose [operating profile](department-settings.md) includes *Lifeguard and aquatic safety* so they can set it up.

![Marine Conditions dashboard showing NOAA buoy, tide, and surf zone forecast sources](/img/web-app/marine-conditions/index.png)

## What it shows

For each station with sources, in name order:

- **Now**, from the buoy: water temperature, wave height offshore with its period and direction, wind speed, gusts and direction, and air temperature, with the time the buoy reported. Temperatures are shown in °C and °F, waves in metres and feet, wind in m/s and knots.
- **Tides**, from the tide station: the last tide and the next four highs and lows with their heights (above mean lower low water, MLLW).
- **Surf zone forecast**, from the National Weather Service: the forecast's headline (for example *High rip current risk*), the rip current risk as a coloured label, and the forecast lines for today and the next period (surf height, weather, water temperature, UV index, tides) in the forecast office's own words.

Each part stands on its own. When one cannot be shown the page says why and the rest still shows:

| Message | What it means |
|---|---|
| *NOAA does not know the buoy station id* | The id is wrong or the station was retired. Check it under **Sources**. |
| *The buoy has not reported in the last six hours* | The buoy is out of service or adrift. Readings older than six hours are never shown. |
| *The forecast office has no surf zone forecast out right now* | Many offices issue the surf zone forecast only in season. A forecast older than 36 hours counts as not issued. |
| *The current surf zone forecast does not cover this zone* | The office's forecast does not list the zone. Check it under **Sources**. |
| *... could not be loaded right now* | NOAA did not answer. Resgrid waits two minutes before asking that service again. |

When the buoy has no water temperature sensor, the water temperature comes from the tide station if it has a current reading.

Readings refresh about every 10 minutes, tide predictions twice a day and the surf zone forecast every 20 minutes. **Check conditions on the beach before acting on them**: a buoy may be miles offshore, and its wave height is not the surf on your beach.

## Setting up sources

Department admins open **Marine Conditions → Sources**. Each [station](groups-stations.md) has one row:

| Source | What it is | Example |
|---|---|---|
| **Buoy station** | An NDBC buoy or coastal station (five letters or digits) for water temperature, waves, wind and air temperature. | `46025` |
| **Tide station** | A NOAA CO-OPS station (seven digits) for tide predictions, and for water temperature when there is no buoy. | `9410840` |
| **Forecast office** and **Surf zone** | The National Weather Service office (three letters) and the zone of its surf zone forecast (two letters, *Z*, three digits). Both or neither. | `LOX`, `CAZ364` |

Any source may be left blank; a row left completely blank means the station has no marine data.

**Suggest** (shown when the station has a map location) lists the three nearest buoys and tide stations within 150 km of the station, and the forecast office for that point with the surf zones of its current forecast. Click **Use** next to one to fill the box. If the office has no surf zone forecast out (out of season) its zones cannot be listed: enter the zone yourself from the office's forecast, or try again in season. You can also look stations up on NOAA's own maps ([ndbc.noaa.gov](https://www.ndbc.noaa.gov), [tidesandcurrents.noaa.gov](https://tidesandcurrents.noaa.gov)).

**Save** checks every row before saving any: a wrong id shape names the row's problem and nothing is changed.

## On the public conditions page

In **Public Conditions → Settings**, tick **Show marine conditions for each location**. Each location whose station has sources then shows its rip current risk, water temperature, surf height (as written in the surf zone forecast), waves offshore and the next two tides, with *Marine data: NOAA and the National Weather Service* and the time of the readings. Station and zone ids are not shown. The [JSON feed](public-conditions.md#the-link-embed-code-and-feed) carries the same values under `marine`.

A lifeguard department starts with this ticked. If NOAA does not answer, the page shows without the marine part.

## Filling a record form

A record definition with a **water_temperature** or **air_temperature** field (*Quantity*, temperature) or a **wind** field (*Single select* with the options *calm*, *light*, *moderate*, *strong*) can start from the station's readings. The lifeguard pack's daily log has all three.

- **Web app**: the form shows **Fill from marine data**. Choose the beach or station on the form first, then click it: blank fields are filled from the buoy (or the tide station's water temperature), each in the field's unit, and the form says which readings it used. Fields that already have a value are never changed. Check the values before saving.
- **Responder app**: a new record of such a definition starts with the same values for the member's station, marked as coming from NOAA.

Wind categories follow the wind speed: *calm* below 1.6 m/s (3 kn), *light* below 5.5 m/s (11 kn), *moderate* below 10.8 m/s (21 kn), *strong* above. Surf height is never filled: the buoy measures waves offshore, not the surf on your beach. Restricted fields and fields in repeating sections are never filled.

## Limits

- United States waters only; NOAA data only. Resgrid does not read your own sensors, flags or cameras.
- The data is NOAA's, shown as received. Buoys go out of service, tide predictions are predictions, and forecasts are forecasts.
- The surf zone forecast is in English as the National Weather Service writes it.

## Technical reference

| | |
|---|---|
| Screens | `/User/MarineConditions` (Index), `/User/MarineConditions/Sources` (department admins), `/User/MarineConditions/Suggest` and `/User/MarineConditions/Prefill` (JSON) |
| Sources | NDBC `data/realtime2/{station}.txt` and `activestations.xml`; CO-OPS `datagetter` (`predictions` hilo, `water_temperature`) and the station list; api.weather.gov `/products/types/SRF/locations/{office}`, `/products/{id}` and `/points/{lat},{lon}` |
| Caching | Buoy and water temperature 10 minutes, tides 12 hours, surf zone forecast 20 minutes, forecast office 30 days, station lists 7 days; two-minute back-off per NOAA service after a failed request |
| Table | `MarineConditionSources` (migration M0436, which also adds `PublicConditionBoards.ShowMarineConditions`) |
| Prefill provenance | `noaa.ndbc` (buoy id) or `noaa.coops` (tide station id), with the time of the reading |
