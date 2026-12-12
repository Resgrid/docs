---
sidebar_position: 28
title: Fire Protection (Impairments & Fire Watches)
---

# Fire Protection: Impairments & Fire Watches

**Readiness → Fire protection** keeps the record a site's fire protection program needs between inspections: which sprinkler, alarm, pump, standpipe or other systems are out of service and for how long, who was told, and the fire watches that cover hot work, impairments and standby duty — with timed rounds and an escalation ladder when a round is missed.

:::info Readiness Pro add-on
Fire protection is part of the paid **Readiness Pro** add-on, and it is switched on per server with the **Readiness.FireWatch** feature (self-hosted installs: the `fire-protection` question in setup). History stays readable after the add-on lapses, and **a fire watch that is already running keeps taking rounds and escalating** — that part is life safety. On self-hosted installs every add-on feature stays off until self-hosted add-on entitlement ships.
:::

## The board

The board shows open impairments (with their out-of-service hours in the last 24 hours), active fire watches with their watchers and next round, and your own watches. A red row needs attention: an impairment over its threshold with no measure recorded, or a watch with a round overdue. From here a department administrator can also download the [ERT management report](reports#ert-management-report) and add the **Industrial response** [dashboard template](dashboard-templates).

![Fire protection board with two open impairments, one over its threshold with no measure, and two fire watches, one with a round overdue](/img/web-app/fire-protection/board.png)

## Impairments {#impairments}

An impairment records fire protection systems that are out of service. **Impairments** lists the open ones (**Show all** adds the closed ones; **Export CSV** exports the register); **New impairment** plans one and **Emergency impairment** records one that is already out of service.

![Impairments list](/img/web-app/fire-protection/impairments.png)

| Field | Meaning |
|---|---|
| **Kind** | *Planned* (authorized in advance, as NFPA 25 asks) or *Emergency* (out of service from the moment it is saved). |
| **Systems out of service** | Each impaired system as it is named on site (sprinkler zone or riser, fire alarm, fire pump, standpipe, special suppression, detection, fire doors, water supply), optionally linked to its Inventory asset. |
| **Coordinator** | The impairment coordinator, responsible until the system is back in service. |
| **Tag number** | The red-tag (or insurer permit) number on the tags at each control valve and fire department connection. |
| **Threshold** | Hours out of service in any rolling 24 hours that require a fire watch or another recorded measure (preset **10 hours**). |
| **Precautions** | Hot work prohibited, extra extinguishers, standby hose, occupants notified, area patrolled, valves tagged, combustibles limited. |

:::warning Not legal advice
The 10-hour threshold follows NFPA 25 and is a suggestion, not legal advice. Your adopted code, authority having jurisdiction (AHJ) or insurer may set a different number: confirm it with them and change the threshold on each impairment if it differs.
:::

![Editing a planned impairment: coordinator, tag number, planned times, threshold, precautions and the systems out of service](/img/web-app/fire-protection/impairment-edit.png)

Each row under **Systems out of service** is one system: choose its type, give the name used on site and, when the system is tracked in Inventory, pick its asset. Rows left empty are ignored.

**Life cycle.** A planned impairment is **authorized**, then **taken out of service**. **Back in service for now** stops the out-of-service clock between work periods (the system really is back in service); take it out again to restart the clock. **Restore** closes it, with a tick for the restoration tests. A planned impairment that never starts can be cancelled.

**The clock.** Resgrid adds up every out-of-service period inside the last 24 hours. The page warns when the total will reach the threshold if nothing changes. When it does reach it, the coordinator and the managers are alerted once (push, text and email, as each member has them on) and the impairment is marked **Measure required** until a **fire watch**, an **evacuation** or **another approved measure** is recorded. Starting an impairment watch from the impairment records the fire watch as its measure.

![An emergency impairment over its 10-hour threshold with no measure recorded](/img/web-app/fire-protection/impairment-measure-required.png)

**Notifications.** The checklist on the right lists the fire department or AHJ, the alarm monitoring company, the insurer and internal contacts, at shut-off and again at restoration; record each call or email with who you reached and any reference number. The log cannot be edited.

![A planned impairment out of service with its fire watch as the measure, the systems, the out-of-service period and every shut-off notification recorded](/img/web-app/fire-protection/impairment.png)

**Repair work order.** *Create repair work order* opens a corrective work order on the first impaired asset, linked both ways. Restoring the impairment closes nothing on its own.

**Evidence and exports.** *Evidence PDF* on an impairment gives the insurer or AHJ the systems, tag, authorization, out-of-service periods and totals, precautions, measure and the notification log. *Export CSV* on the impairments list exports the register.

## Fire watches {#fire-watches}

A fire watch has a **watch type**, one or more **watchers**, optional **checkpoints**, and a clock.

### Watch types

**Add presets** creates three types you can then adjust:

| Preset | Watch | Monitoring | Rounds | Notes |
|---|---|---|---|---|
| Post hot work | 60 min | 180 min | every 15 min | NFPA 51B (2019) asks for at least 60 minutes after hot work ends; insurers such as FM Global add 3 hours of monitoring. |
| Impairment | open-ended | — | every 60 min | Runs until a person closes it (normally when the impairment is restored). |
| Standby | 120 min | — | every 30 min | Special hazards, construction, failed detection. |

:::warning Not legal advice
Preset watch and monitoring times are suggestions taken from published standards and insurer guidance, not legal advice. Confirm them with your adopted code, authority having jurisdiction (AHJ) and insurer, and adjust each watch type before you rely on it.
:::

Each type also sets the **grace** (how late a round can be before it counts as missed), the **minutes between escalation steps**, the **escalation ladder** and whether every labelled checkpoint must be **scanned** on each round.

![Watch types after Add presets](/img/web-app/fire-protection/watch-types.png)

### Starting a watch

Start a watch from a **hot work permit** (after recording *work completed*, see below), from an **impairment**, from a **call** (post-fire watch) or on its own. Choose the watchers — the hot work operator can never be the watcher — and the checkpoints: labelled ones from [Checkpoint labels](#checkpoint-labels), in route order, plus any unlabelled ones confirmed by hand. Each watcher gets an alert and **accepts** the watch on the phone or the web.

![Starting an impairment fire watch with two watchers](/img/web-app/fire-protection/start-watch.png)

### Rounds

On each round the watcher checks every checkpoint — by scanning its label in the Resgrid app, or ticking it here — and records **all clear** or **issue found**. Rounds recorded offline in the app keep the time they were done and sync later, marked *recorded offline*. A round after its grace is marked *late*. An *issue found* alerts the supervisor at once.

![An impairment watch with ten hourly rounds, one recorded late, its watchers, checkpoints and the watch log](/img/web-app/fire-protection/watch.png)

### Missed rounds and escalation

When a round is still not recorded when its grace ends, the round is **missed**: the watchers are alerted first, then — one step every *minutes between steps* while it stays missed — the **supervisor** (person and role), the **lead or control room** (person, or the admins of a group), and finally the **page group** (every member of a group, such as the on-duty platoon). Steps with nobody to reach are skipped. Every step is written to the watch log. The next round recorded stops the ladder.

![A post hot work watch with a round overdue and the first escalation step sent](/img/web-app/fire-protection/watch-missed-round.png)

### Hand over and close

A watcher can **hand over** to another member; the giver keeps watching until the taker accepts. When the monitoring period is over, a watcher or a manager **closes** the watch (a manager can also cancel one). *Evidence PDF* gives the full round log — watchers, every round with method and checkpoints, missed rounds and each escalation step, and the sign-off; *Export CSV* exports the rounds.

## Checkpoint labels {#checkpoint-labels}

Checkpoint labels are QR codes for the points along a watch route ("Boiler room door"). Create them under **Fire protection → Checkpoint labels**, print the page and fix one at each checkpoint. A label holds a link of the form `https://<your Resgrid>/r/<code>`; it opens only for signed-in members of your department, and a retired label stops working. The 10-character code printed under each QR can also be typed in.

![Checkpoint labels with their QR codes and printed codes](/img/web-app/fire-protection/checkpoint-labels.png)

## Hot work permits

In [Records → Prevention → Permits](records/permits), a permit type can be marked as **hot work** by choosing its fire watch type (Records must be active for the department).

![A hot work permit type with its post hot work fire watch](/img/web-app/fire-protection/hot-work-permit-type.png)

Hot work permits carry the **work area**, the **hot work operator** and the **permit authorizing individual**. When the work ends, record **Work completed at** on the issued permit.

![An issued hot work permit with the work area, operator, authorizing individual and the Record work completed form](/img/web-app/fire-protection/hot-work-permit.png)

With fire protection on, you go straight to starting the post hot work watch. The title, area and operator come from the permit, and the watch clock starts at the completion time. Pick the watchers (not the operator) and start the watch. Without Readiness Pro the completion time is still recorded on the permit.

![Starting the post hot work watch from the permit](/img/web-app/fire-protection/hot-work-start-watch.png)

## Permissions

| Right | Who |
|---|---|
| Read the board, impairments and watches | Every active member |
| **Manage Fire Protection** (permission 137) | Impairments, watch types, checkpoint labels, starting, assigning, closing or cancelling any watch. With no saved rule: department admins. |
| Record rounds, hand over, close | Accepted watchers on their own watch |

Every change is written to the audit log (*Fire Protection Impairment Changed*, *Fire Watch Type Changed*, *Fire Watch Changed*, *Scan Label Changed*). Impairment and watch data is operational (names, places, times) and is not part of Advanced Data Protection.

## Workflow triggers

*Fire protection impairment out of service*, *Impairment over its out-of-service threshold*, *Fire protection impairment restored*, *Fire watch started*, *Fire watch round missed* and *Fire watch closed* are available in [Workflows](workflows). They carry ids, states, counts, minutes, the tag number and times only.

## Admin Assist

Admin Assist flags **Impairment over its threshold without a measure** and **Fire watch with no watcher**.
