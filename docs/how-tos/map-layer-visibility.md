---
sidebar_position: 17
title: Choose What Your Maps Show
---

# How-To: Clear a Crowded Map

You upload the county's hydrants, the water mains and the district boundaries, and every map in Resgrid gets richer. Then someone looks up at the station display and sees a solid block of red pins, with the calls and engines somewhere underneath.

![Big Board with hundreds of red hydrant pins covering the calls and units on the map](/img/apps/bigboard/map-crowded.png)

You do not have to delete anything. Each map can show a different selection: hydrants on the engine's tablet, where the crew needs them, and off on the wall display, where nobody does. This guide takes about ten minutes.

| Map | Who chooses | Where | Kept |
|---|---|---|---|
| **Call maps** (New Call, Update Call, Add Archived Call, and picking a location in the apps) | A department administrator, for everyone | **Mapping → Layers → Layers on call maps** | For the whole department, until changed |
| **Big Board** | Whoever sets up the display | **Configure Dashboard → Map** | On that display |
| **Dispatch console** and its full-screen map | Each dispatcher | **Layers** button on the map | On that device |
| **Unit, Responder and IC** main map | Each user | **Layers** button on the map | On that device |

The screenshots show a made-up department, *Cedar Valley Fire & Rescue*, with 775 hydrants, a water main layer and two first-due areas.

---

## Know what you are switching off

"The hydrants" can be three different things in Resgrid, and each has its own switch. If you turn off one and the pins stay, they come from another.

| How the data got in | What it is | Its switch is called |
|---|---|---|
| **Records → Hydrants**, added or imported there | Hydrant records with flow tests and service status | **Hydrants** |
| **Mapping → Manage POIs**, imported as points of interest | Pins of a type you named, such as *Dry Hydrants* or *Knox Boxes* | The name of that type, under **Points of interest** |
| **Mapping → Layers**, drawn or imported from KML, KMZ or GeoJSON | One map layer | The name of the layer |

:::tip Keep your hydrants in Records
Hydrant records are the only one of the three that knows flow class, test dates and which hydrants are out of service. If yours are in a layer or a POI type today, [import them into Records](../web-app/records/hydrants#adding-hydrants) and remove the old copy, so that crews do not see every hydrant twice.
:::

---

## Step 1: Decide what each map is for

Start from the question the person in front of the map is asking.

| Map | The question | Usually on | Usually off |
|---|---|---|---|
| **Call maps** | Where exactly is this, and whose area is it? | District or first-due boundaries, gates, mile markers | Hydrants, water mains, anything dense |
| **Big Board** | What is happening, and who is where? | Calls, units, stations, hospitals, district boundaries | Hydrants, water mains, past events |
| **Dispatch console** | Who do I send, and what is in the way? | Calls, units, personnel, districts | Hydrants, until a working fire |
| **Unit app** | What do I need when I arrive? | Hydrants, Knox boxes, staging areas, pre-plan zones | Layers about somewhere else |

## Step 2: Set the default for each layer

Every layer has one switch that decides how it starts on maps where nobody has chosen anything. It is called **On by default** on the layer's **Details** page and **Is Visible By Default** when you create a layer.

1. Open **Mapping → Layers**.
2. Click **Details** next to the layer.
3. Tick **On by default** if most people need the layer most of the time. Clear it for anything dense or occasional.
4. Save.

A layer with event dates is switched on by itself while the event runs, whatever this box says, and goes back afterwards.

## Step 3: Choose the layers on call maps

This is the one setting that covers the whole department. It decides what the map looks like at the moment someone is entering a call.

You must be a **department administrator** to see this page.

1. Open **Mapping → Layers** and scroll to **Layers on call maps**.
2. For **Hydrants** and for each layer, pick one of the choices below.
3. Click **Save**. The page confirms with *The layers on call maps were saved.*

![Layers on call maps with Hydrants and Water Mains set to Hide, First-Due Areas set to Show, and Riverfront 5K Course left on Same as other maps](/img/web-app/mapping/call-map-layers.png)

| Choice | What it does | Pick it when |
|---|---|---|
| **Same as other maps** | Follows the layer's own default. The words in brackets, *now shown* or *now hidden*, tell you what that means today. | The default suits you. Best for **event layers**, because they switch on by themselves while the event runs. |
| **Show** | The layer is on every time a call map opens, even if it is off elsewhere. | The layer helps place a call: district boundaries, gates, mile markers, trail names. |
| **Hide** | The layer is off every time a call map opens, even while its event is running. | The layer gets in the way of the pin: hydrants, water mains, parcels. |

The same New Call map, before and after:

![New Call map covered in colored hydrant dots and water main lines, with all boxes ticked](/img/web-app/mapping/call-map-crowded.png)

![New Call map with only the first-due boundary and the call's pin, and the Hydrants and Water Mains boxes cleared](/img/web-app/mapping/call-map-clear.png)

**Hidden does not mean gone.** Whoever is entering the call can tick **Hydrants**, or open **Map layers** and tick a layer, in the corner of the map. That lasts for the call in front of them. The next call starts from your choices again, so nobody inherits the last person's map.

### Which maps follow this setting

| Map | Hydrants | Your layers |
|---|---|---|
| **New Call** (scheduled calls too), **Update Call**, **Add Archived Call** on the website | Yes | Yes |
| A call's own page on the website | Yes | Not drawn there |
| **Select Location on Map** in the apps' call form | Not drawn there | Yes |
| Every other map | No | No |

In the apps, open the call form, tap to pick the location on the map, then tap the **Layers** button in the corner:

![Select Location on Map in the Dispatch app with the Map layers sheet open: First-Due Areas on, Water Mains and Riverfront 5K Course off](/img/apps/dispatch/call-location-layers.png)

:::note The "Hydrants" row is missing?
It appears only when your department uses hydrant records. If your hydrants are a map layer, look for that layer's name in the list. Points of interest are never drawn on call maps, so they are not listed.
:::

## Step 4: Set up each Big Board

Do this on the display itself, signed in to Big Board.

1. Tap the **gear** icon at the top of the dashboard to open **Configure Dashboard**.
2. Open the **Map** tab.
3. Under **Visible Pins**, switch off **Hydrants**. **Points of interest** turns every type on or off together; the switches below it do the same for one type at a time.
4. Under **Map layers**, switch each of your layers on or off.
5. Tap **Done**.

![Configure Dashboard, Map tab, with Hydrants off, points of interest on, and the Map layers section with First-Due Areas on and Water Mains off](/img/apps/bigboard/map-layer-switches.png)

The board now shows what it is there for:

![The same Big Board with calls, units, hospitals and the first-due areas clearly visible](/img/apps/bigboard/map-clear.png)

The choices are saved on that display and survive a restart. Another display keeps its own, so the apparatus bay can show hydrants while the day room does not.

:::tip Too many names?
**Hide Labels**, on the same tab, keeps the pins and removes the text under them. It helps on a small screen or a board people read from far away.
:::

## Step 5: Set up the Dispatch console

1. On the **Map** panel, tap the round **Layers** button in the lower-right corner.
2. Switch each kind of pin, type of point of interest and layer on or off. The map changes as you tap.
3. Close the sheet.

![Dispatch console with the Map layers sheet open: Hydrants and Water Mains off, points of interest and First-Due Areas on](/img/apps/dispatch/map-layer-switches.png)

The choices are remembered on that workstation, also after signing out, and the full-screen map uses the same ones. If several dispatchers share a console, they share its map.

Two things always stay visible, so a hidden kind can never hide the thing you are working on: the call the console is filtered to, and the unit or person you selected.

:::note The list only shows what is there
A kind of pin appears in the list when there is at least one on the map. If you cannot find **Personnel**, for example, nobody is sharing a location right now, or you are not allowed to see personnel locations.
:::

## Step 6: Set up the crew's tablet

In the **Unit** app, tap the **Layers** button in the lower-left corner of the map. It works like the one in Dispatch.

![Unit app map with the Map layers sheet open over the current call](/img/apps/unit/map-layer-switches.png)

Most crews want the opposite of the wall display: leave **Hydrants** on. At street level there are only a handful of them on the screen, and they are what the driver is looking for.

![Unit app map zoomed in on a structure fire, with the nearest hydrants, Knox boxes and staging area around it](/img/apps/unit/map-crowded.png)

The **Responder** and **IC** apps have the same button and remember your choices in the same way.

---

## Which departments benefit?

| Department type | What crowds the map | A good starting point |
|---|---|---|
| **Career, combination and volunteer fire** | Hydrants, water mains | Call maps: first-due areas **Show**, hydrants and mains **Hide**. Hydrants on in the Unit app, off on the bay display. |
| **EMS and private ambulance** | Nursing homes and clinics imported as points of interest | Big Board: only **Hospitals** on. Call maps: posting or contract zones **Show**. |
| **Search and rescue** | Trail systems and search segments from past missions | Call maps: trail names and mile markers **Show**, old segments **Hide**. Keep the current segments on in the IC app. |
| **Emergency management, EOC, disaster response** | Flood zones, evacuation zones, shelters, all at once | Leave the zones off by default. Turn on the hazard you are working on the EOC's Big Board, and give each screen a different one. |
| **Incident management team** | Divisions, drop points and helispots | Call maps: division boundaries **Show**. One display for operations, one for logistics. |
| **Multi-agency dispatch center** | Every member agency's hydrants and districts | Call maps: agency boundaries **Show**, everything else **Hide**. Each console then adds what that dispatcher covers. |
| **Security and facilities** | Cameras, doors and patrol checkpoints | Call maps: buildings and gates **Show**, cameras **Hide**. Cameras on at the operations desk only. |
| **Industrial and plant ERT** | Fire water mains, monitors, pipe racks | Call maps: process units and gates **Show**, fire water **Hide**. Fire water on in the Unit app. |
| **Lifeguard and aquatic safety** | Buoys, access points, rip current zones | Call maps: beach zones and tower areas **Show**, so a caller's "near tower 5" is easy to place. |
| **CERT and community response** | Block captain areas, event courses | Leave event layers on **Same as other maps**. They appear on the day of the event and disappear after it. |
| **Delivery, transit and field service** | Every customer site and stop | Big Board: depots on, customer sites off. Call maps: service zones **Show**. |
| **Contract services** | Clients' site maps | Call maps: the active contracts' areas **Show**, finished ones **Hide**. |

---

## Questions that come up

**We hid hydrants on call maps, but the wall display is still red.**
The two are separate. **Layers on call maps** covers call maps only. Set the display itself as in [Step 4](#step-4-set-up-each-big-board).

**We switched off Hydrants and some pins stayed.**
They are probably a type of point of interest or a layer. See [Know what you are switching off](#know-what-you-are-switching-off).

**A layer we hid came back.**
On a map where nobody has touched its switch, a layer with event dates turns on while the event runs. Switch it off on that map, or choose **Hide** for call maps.

**Can I set the Big Board or the consoles for everyone from one place?**
No. Each display and device keeps its own choices. What you can set for everyone is the starting point: **On by default** on the layer ([Step 2](#step-2-set-the-default-for-each-layer)).

**One dispatcher sees hydrants and another does not.**
Hydrant records are shown only to members who may view Records. Check the role under [Security & Permissions](security-and-permissions).

**Does hiding a layer protect it?**
No. It is a matter of tidiness, not security. Anyone looking at the map can switch the layer back on.

## Undo it

On the website, set every row of **Layers on call maps** back to **Same as other maps** and save. In the apps, turn the switches back on. No map data is changed or removed by any of these settings.

## Related pages

- [Mapping: Layers on call maps](../web-app/mapping#layers-on-call-maps), the full rules
- [Mapping: Map layers](../web-app/mapping#map-layers), to draw or import a layer
- [Hydrants & Water Sources](../web-app/records/hydrants)
- [Big Board](../apps/big-board#map-widget), [Dispatch](../apps/dispatch#map-widget) and [Unit](../apps/unit) apps
