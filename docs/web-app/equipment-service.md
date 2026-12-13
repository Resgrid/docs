---
sidebar_position: 29
title: Equipment Service
---

# Equipment Service

**Readiness → Equipment service** keeps the service record of fire extinguishers and other site fire protection equipment — monthly inspections, annual maintenance, 6-year maintenance and hydrostatic tests — per asset, with the next due date worked out for you, a walk-the-route mode for monthly checks and an import for the service company's annual list.

:::info Readiness Pro add-on
Equipment service is part of the paid **Readiness Pro** add-on and uses your [Inventory](inventory) serialized assets. On self-hosted installs every add-on feature stays off until self-hosted add-on entitlement ships.
:::

## Equipment classes

A class groups the Inventory items whose serialized assets are serviced the same way. **Add equipment class** starts from a preset:

| Preset | Service requirements |
|---|---|
| Portable fire extinguishers | Monthly inspection (member); annual maintenance; 6-year maintenance (stored-pressure dry chemical); hydrostatic test at 5 or 12 years — from the manufacture or last test date |
| Hose cabinets and standpipes | Monthly inspection; annual inspection |
| Fire doors | Annual inspection |
| Emergency lighting | Monthly test; annual duration test |
| Eyewash stations and showers | Weekly activation; annual inspection |
| AEDs | Monthly readiness check |
| Spill kits | Monthly contents check |
| Portable gas detectors | Calibration every 6 months |

:::warning Not legal advice
Preset intervals are suggestions taken from common standards (such as NFPA 10 for extinguishers), not legal advice. Confirm every interval with your adopted codes, authority having jurisdiction (AHJ) and the manufacturer, and edit the requirements before you rely on them.
:::

Each requirement has an interval, a basis (**last service**, or a **fixed cycle from manufacture or last test**), who does it (a member or a contractor), the days of notice and a short **code** used by the import. Edit or add requirements on the class page.

![Equipment service main page: the equipment classes, Add equipment class and the due list](/img/web-app/equipment-service/index.png)

## Confirm, never guess

A requirement counts for an asset only once someone **confirms it applies**: tick the assets on the class page, choose the requirement and confirm — with the manufacture or last test date for a fixed-cycle requirement and, if you know it, the date of the last service from the tag. Mark a requirement *Not applicable* for assets it does not fit (a CO₂ extinguisher needs no 6-year maintenance). Unconfirmed requirements never show as due. A passed service recorded for a requirement also confirms it.

![An extinguisher class: each asset's next due date per requirement, the confirm bar, Start a route, the requirements and the contractor import](/img/web-app/equipment-service/class.png)

All dates here are your department's calendar dates: a service recorded at 6 p.m. counts for that day wherever the server is.

## Due list and the asset page

The main page lists everything **due soon**, **overdue** or **failed** (a failed or missing result). The asset page shows each requirement's next due date and the full service history: date, requirement, result, service company, technician, tag number and where it came from. **Record service** adds an entry; a failed or missing result can raise a corrective [work order](work-orders) on the asset, linked from the history. Service history cannot be edited.

![An extinguisher's requirements with their next due dates and its service history](/img/web-app/equipment-service/asset.png)

## Routes

**Start a route** walks one member requirement (such as the monthly inspection) over every asset of the class, or of the class at one Inventory location. Assets are listed in location order; record **Pass**, **Fail**, **Relocated** or **Missing** for each as you reach it, then **Complete route**.

![A monthly inspection route at one location, two assets recorded](/img/web-app/equipment-service/route.png)

## Contractor import

Upload or paste the service company's list as CSV with a header row: `asset` (tag or serial), `service` (a requirement code such as `annual`, `6-year`, `hydro-5`), `date` (`yyyy-mm-dd`), `result` (`pass`, `fail`, `serviced`, `replaced`, `missing`, or blank for serviced), `vendor`, `technician` and `tag number`. **Preview** checks every row and lists the problems (unknown or ambiguous asset, unknown code, bad date or result); **Import** writes the valid rows as one batch. A date with no time is that day in your department's time zone.

![Contractor import preview: three rows ready and three with problems](/img/web-app/equipment-service/import-preview.png)

## Equipment register

**Equipment register (CSV)** on a class gives the insurer or fire inspector one row per asset and requirement: item, tag, serial, location, requirement, whether it applies, anchor date, last service, last result, next due and status.

## Permissions, audit and workflows

Reading needs Maintenance on; setting up classes, requirements and confirmation needs **Manage Work Orders**; recording service, routes and imports needs Manage Work Orders or **Adjust Inventory**. Changes are audited (*Asset Lifecycle Changed*, *Asset Service Recorded*). The workflow triggers **Equipment service due** (once per due date, when the notice period starts) and **Equipment service failed or missing** carry ids, the requirement code, the result and dates only.
