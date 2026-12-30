---
sidebar_position: 16
title: External & Mutual-Aid Resources
---

# How-To: Keep Other Organizations' Units Out of Your Overviews

Many departments keep units in Resgrid that are not theirs: the county's ambulances, the neighboring fire district's engines, a subcontractor's vehicles. You want a run card to be able to propose them. You do not want them filling the dispatch console and the wall display all day, next to the units you actually command.

Mark their group as **External resources** and you get both. This guide takes about ten minutes.

| | Your own units | External units |
|---|---|---|
| **Dispatch console and Big Board** | Always shown | Hidden until someone turns them on |
| **Available counts** | Counted | Not counted while hidden |
| **Run cards** | Picked | Picked too, or only as a backup if you choose |
| **On a call they are sent to** | Shown | Shown, in the console when you open the call and in the Big Board's list of calls |
| **Paged about a call** | Yes | No, unless you turn it on |
| **Sent automatically to a waiting call** | Yes, if you use that option | Never |

The screenshots show a made-up event medical company, *Harborview Event Medical*. It runs three ambulances, a bike team and a supervisor car, and it can ask the county for four more ambulances.

---

## Is this the right tool?

| You want to… | Use |
|---|---|
| Keep another organization's units in **your** department, as a backup your run cards can propose | **External resources** (this guide) |
| See and share live calls, units and people with an agency that has its **own** Resgrid department | [Department Links](../web-app/department-links) |
| Note an outside crew that turned up at one incident | **Add outside resource** on the [Incident Command app](../apps/ic) board |
| Hide units from some of your **own** members | [Security & Permissions](security-and-permissions). External groups are not a security setting |

:::note Resgrid does not contact the other organization for you
Putting an external unit on a call records that it is going. By default nobody is paged about it, so your dispatcher still has to request it from the other organization by phone, radio or whatever you agreed. [Step 4](#paging) shows how to page external units as well, for partners who use Resgrid with accounts in **your** department.
:::

---

## Step 1: Put the other organization in its own group

Units belong to a **Station Group**, so give the other organization at least one. If it has several bases, put them under one **Organizational Group**. You then tick one box for all of them.

| Your partner has | Build | Tick **External resources** on |
|---|---|---|
| One base | One Station Group | That station |
| Several bases | An Organizational Group with a Station Group per base under it | The Organizational Group |
| One base that is theirs, under a division of yours | A Station Group under your division | That station only. Your division and its other stations stay your own |

Both group types can be external, and it works the same way for both.

1. Open **Department Menu → Stations and Groups** and click **Add New Group**.
2. Create the parent, for example `County Emergency Center`, with **Group type** set to **Organizational Group**.
3. Create a **Station Group** for each base, for example `County Ambulance North`. Choose the parent you just made as **Parent Group**, and enter the address. Run cards use it to work out how far away the units are. If your run cards are station based, draw its **Geofence** as well.
4. Open **Units**, edit each of their units and set its **Station** to one of these groups.
5. If any of their people have accounts in your department, move them into the **Station Groups** as well. Station-based run cards never pick a person who is directly in an Organizational Group.

Need help with the two group types? See [Creating Groups & Stations](groups-and-stations).

:::caution Check who is in the group first
Everything in the group disappears from the overviews, and so does everything in the groups under it. Before you go on, open each group and make sure none of **your own** units or people are in it. Move them out first.
:::

## Step 2: Tick External resources

1. On **Stations and Groups**, click **Edit** next to the parent group.
2. Tick **External resources**.
3. Click **Save Group**.

![Edit Group page for County Emergency Center with the External resources box ticked and its explanation underneath](/img/web-app/groups/external-edit-group.png)

The list now shows an **External** badge on that group and on every group under it. You do not need to tick the ones underneath.

:::note The box on a base looks empty
Open one of the bases and its own **External resources** box is not ticked: it shows only what was set on that group itself. It is external all the same. The **External** badge in the list is what counts, and clearing the box on the base does not exempt it. To make one base your own again, give it another **Parent Group**.

![Edit page of a base under an external parent: its own External resources box is not ticked](/img/web-app/groups/external-child-edit.png)
:::

![Stations and Groups list with External badges on County Emergency Center, County Ambulance North and County Ambulance West](/img/web-app/groups/external-list.png)

Only people who may edit the group can change this: department administrators and that group's own admins.

## Step 3: Decide when run cards may use them

A [run card](../web-app/run-cards) can always pick an external unit. What you decide is whether it has to try your own first.

1. Open **Department Menu → Dispatch Settings** and find **Closest Unit Response Tuning**.
2. Tick or clear **Use own resources first**.
3. Save the page.

![Use own resources first option in Dispatch Settings with its help text](/img/web-app/run-cards/own-first-setting.png)

| **Use own resources first** | What a run card does | Choose it when |
|---|---|---|
| **Off** (the default) | Treats every unit alike. In closest-unit mode the nearest suitable unit wins, whoever owns it. | You have an automatic-aid agreement and the patient or property gets whoever is closest. |
| **On** | Fills each requirement from your own units first. An external unit is picked only for what your own cannot fill, even if it is closer. | You must ask, or pay, before you use the other organization, or it only backs you up. |

Your own units that are still inside their **rest period** also go before external ones when the option is on. The option works for closest-unit **and** station-based run cards. In a station-based card, all your own stations are tried before an external one, even when the call is inside the external station's area.

What counts as available is the same for them as for you: the unit needs a matching type, a status the card accepts and enough crew. Keep their statuses up to date, or agree on who does; a unit nobody updates is proposed when it is not there. The exact order is in [External resources and run cards](../web-app/run-cards#external-resources).

**Example.** A run card asks for two ambulances. The call is near the county's base.

With the option **off**, the two closest ambulances are picked, and one of them, *County Medic 21*, belongs to the county:

![Run card test with Use own resources first off, picking a county ambulance because it is closest](/img/web-app/run-cards/own-first-off.png)

With the option **on**, the same test picks Harborview's own two free ambulances:

![The same run card test with Use own resources first on, picking the department's own two ambulances](/img/web-app/run-cards/own-first-on.png)

If only one of your own were free, the second place would go to the county.

:::tip Try it without sending anyone
Open the run card and go to its **Test / Simulate** tab. Choose a priority, a type and a location, then click **Run Test**. Nothing is dispatched.
:::

## Step 4: Decide whether to page them {#paging}

By default Resgrid sends external units and people **nothing** about a call: no push, text, email, phone call or station printout, and no reminder, cancellation or closing message either. They still show on the call, on the map and in the reports.

1. Open **Department Menu → Dispatch Settings** and find **Page external resources**.
2. Leave it off, or tick it.
3. Save the page. The change takes effect within about half a minute.

![Page external resources option in Dispatch Settings](/img/web-app/groups/page-external-resources.png)

| **Page external resources** | What happens | Choose it when |
|---|---|---|
| **Off** (the default) | External units can be on a call, but nobody is paged. A dispatcher requests them from their organization. | Another control room sends them, and you only want to see and record which unit is coming. |
| **On** | External units and people are paged like your own. | Their crews have accounts in your department and expect your page. |

**What a run card does while it is off.** The run card still proposes external units, so your dispatcher sees which one to ask for. In the Dispatch app's recipient picker they are marked **Not paged**. What happens next depends on who puts the resources on the call:

| How the call is dispatched | External units the run card picked |
|---|---|
| **A dispatcher** applies the proposal and saves the call | Go on the call, without a page |
| **Automatic dispatch**, or striking the next alarm | Stay **off** the call, because nobody has requested them yet. They count as something the run card could not fill, and a note on the call names them. Resgrid does not look for a replacement |

This is the note, on a call that asked for two ambulances when only one of Harborview's own was free:

![Call note: Run card Medical at event also calls for County Medic 21 (County Ambulance North), from another organization. Not added to the call and not paged: request it from that organization, then add it to the call.](/img/web-app/run-cards/external-withheld-note.png)

Dispatchers must read that note and make the request. If you dispatch automatically, make it part of your procedure.

:::tip Recording a unit you have already requested
Another control room confirms that *County Medic 21* is on its way? In the Dispatch app, open the call, choose **Add resources**, turn on **Show external**, pick the unit and save. Everyone on the call now sees that it is coming, and nobody is paged by mistake.
:::

## Step 5: Check the Dispatch app

Open [Dispatch](../apps/dispatch). The county's units are gone from the unit and personnel panels, the map, the counts at the top and the unit timers.

![Dispatch console showing only the department's own units, with the Show external switch off](/img/apps/dispatch/external-hidden.png)

Tap **Show external** at the top to bring them back, for example during a large incident. Tap it again to hide them. The choice is remembered on that device only, so each dispatcher decides for their own screen.

![Dispatch console with Show external on, listing the county ambulances as well](/img/apps/dispatch/external-shown.png)

**Three places where they show up anyway**, so nothing important is ever hidden:

- **On their call.** Tap a call to filter the console to it. An external unit working that call is listed and on the map.

  ![Dispatch console filtered to the cyclist collision, showing the county ambulance that was sent to it](/img/apps/dispatch/external-on-call.png)

- **When a run card proposes them.** On **New Call**, the recipient picker lists an external unit as soon as the run card picks it. The others stay hidden until you turn on **Show external** in the picker.

  ![New Call recipient picker with Show external off, listing the department's own units and the county ambulance the run card proposes](/img/apps/dispatch/external-picker.png)

- **When you already picked them.** A unit or person you selected stays in the list.

On the full-screen map, use **Layers → External resources**. That switch goes back to off when the app restarts.

![Layers sheet of the full-screen map with an External resources entry](/img/apps/dispatch/external-map-layers.png)

## Step 6: Check the Big Board

[Big Board](../apps/big-board) hides external units, people and stations in the Units, Unit Alerts, Personnel, Map and summary widgets, so the *Available* number on the wall is the number you can really send.

![Big Board showing only the department's own units, people and counts](/img/apps/bigboard/external-hidden.png)

To show them on a display, for example in a joint command post:

1. Tap the gear icon to open **Configure Dashboard**.
2. Open the **Units** tab. The tabs of the other widgets listed above have the same switch.
3. Under **External resources**, turn on **Show external resources**, then tap **Done**.

![Big Board widget settings with the External resources section and the Show external resources switch](/img/apps/bigboard/external-setting.png)

It is one switch for the whole board, and it is saved on that display. A wall screen in the control room can stay on your own units while the joint command post shows everyone.

---

## Which departments benefit?

| Department type | Put in an external group | Suggested **Use own resources first** |
|---|---|---|
| **911 EMS, fire-based EMS** | Private ambulance contractors, neighboring services, helicopter EMS | **Off** where the closest ambulance goes by agreement. **On** where the contractor is paid per call. |
| **Private ambulance, event and venue medical** | The public ambulance service or the national emergency center's units | **On**. You send your own crews and ask for the public service only when you run out. |
| **Career, combination and volunteer fire** | Mutual-aid engines, tenders and ladders from neighboring districts | **Off** for automatic aid (closest engine goes). **On** for mutual aid on request. |
| **Wildland fire, contract services** | Agency engines, dozers and aircraft on the same incident | **On**. You are only paid for, and responsible for, your own. |
| **Search and rescue** | Neighboring teams, K9 groups, a police or coastguard helicopter | **On**. Call your own team first, ask for the specialists after. |
| **Hazmat, industrial and plant ERT** | The municipal fire brigade, mutual-aid plants, a spill contractor | **On**. The brigade inside the fence always goes first. |
| **Lifeguard and aquatic safety** | Coastguard boats, the neighboring beach's rescue craft | **Off** where the nearest boat matters most. |
| **Emergency management, EOC, disaster response, relief organizations** | Partner agencies' units that you coordinate but do not command | **On** |
| **Multi-agency dispatch center** | Agencies outside your own coverage. Give agencies with their own Resgrid a [Department Link](../web-app/department-links) instead | Follow the regional aid agreement |
| **Security and facilities** | A subcontracted guard firm, or the police liaison car | **On**. Your guard responds, the contractor backs up. |
| **CERT and community response** | The city's fire and medical units at a joint event | **On** |
| **Delivery, transit and field service** | Subcontracted drivers and rental vehicles | **On**. Fill your own fleet first. |

---

## Questions that come up

**A unit vanished from Dispatch or the Big Board. Where is it?**
Its station is probably in an external group, or under one. See [A unit is missing from Dispatch or the Big Board](../troubleshooting/dispatch-calls-and-runcards#external-unit-missing).

**We have no "Show external" switch.**
It only appears when a group is marked external and has units or people in it (on the Big Board, when any group is marked). If you just ticked the box, refresh the app.

**Do external units disappear from the website, Responder, Unit or Incident Command?**
No. Those keep showing everyone. Only the Dispatch and Big Board overviews change.

**Can an external unit be sent without anyone asking for it?**
Not while **Page external resources** is off: automatic dispatch leaves external units off the call and adds a note asking a dispatcher to request them. With it on, a run card with automatic dispatch can send one, like any unit it picks. Turn on **Use own resources first** to make that the last resort. An external unit that becomes free is never sent by itself to a [call waiting for resources](../web-app/run-cards), and is never suggested for a move-up. Dispatchers are alerted instead.

**What happens when we dispatch the external group itself?**
The group is on the call. With **Page external resources** off, nobody in it is told and its printer stays silent. With it on, the people directly in that group are paged; those in the groups under it are not, and no units are added.

**One of our medics is riding with the county ambulance. Are they paged?**
People are judged by their own group and units by their station. Your medic is still yours and is paged as usual. A county medic on your ambulance is external, and is paged only when **Page external resources** is on.

**Can we set coverage minimums for an external station?**
You can, but don't: you would get alerts and move-up suggestions for a station you don't run.

**Can we mark groups external in the import file?**
No. Import the groups first, then tick the box on the parent.

**What happens when we dispatch Everyone?**
People in external groups who have an account in your department are on the call, but they are paged only when **Page external resources** is on.

**We already have the other organization's units as substitutes on our run cards. Does that still work?**
Yes. A substitute is used only for what the row itself could not fill, so your own units go first there anyway. **Use own resources first** also covers the case where their units have the same unit type as yours.

**Our partner was paged before this option existed. What changed?**
Tick **Page external resources** to have them paged again.

**Do they count toward our plan?**
Yes. External units and people are ordinary [entities](../web-app/subscription-billing#free-and-paid-entity-plans) in your department.

**What about units without a station?**
They count as your own.

## Undo it

Edit the group, clear **External resources** and save. Its units and people are back in the overviews as soon as the apps refresh. Nothing else changes, and no history is lost.

## Related pages

- [Groups & Stations: External resources](../web-app/groups-stations#external-resources), the full rules
- [Run Cards & Automatic Dispatch](../web-app/run-cards)
- [Dispatch app](../apps/dispatch) and [Big Board](../apps/big-board)
