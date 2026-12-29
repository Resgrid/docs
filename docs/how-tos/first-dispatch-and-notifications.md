---
sidebar_position: 9
title: Dispatch, Call Import & Alerts
---

# How-To: Setting Up Dispatch, Call Import & Notifications

Once your Groups, Roles, Users, Units, Statuses, and Call Priorities are configured, you are ready to connect **live dispatching** and verify that **every single person actually receives alerts**.

This guide walks through configuring **Call & Dispatch Settings**, connecting **CAD Call Import**, setting up **Low-Readiness Threshold Alerts**, sending your first test call, and running a **Communication Test**.

![Calls Dashboard showing active calls, dispatched units, map markers, and New Call controls](/img/web-app/dispatch/calls-dashboard.png)

---

## Step 1 — Configure Call & Dispatch Settings

Click your **Department Name** in the top-right bar → **Dispatch Settings** and **Call Settings** to control how dispatches behave automatically:

![Department Dispatch Settings screen showing group dispatch, unit dispatch, default statuses, and auto-close controls](/img/web-app/department/dispatch-settings.png)

| Setting | What It Does | Recommended Setting |
|---|---|---|
| **Use Shift for Group Dispatch** | When dispatching a Station Group, pages **only the members currently scheduled on shift** at that station instead of everyone in the station. | **On** for career 24/7 platoons; **Off** for volunteer departments where everyone at the station responds. |
| **Also Dispatch to Entire Group (on Unit Dispatch)** | When a unit (like *Engine 1*) is dispatched, also alerts all members of its assigned Station Group. | **On** for volunteer fire; **Off** if only the assigned unit's crew/tablet should alert. |
| **Default Status on Call Dispatch / Release** | Automatically moves a dispatched unit to *Responding* (or *En Route*) and moves it back to *Available* when released or closed. | Set Dispatched → *Responding*, Released → *Available*. *(Units in **Out of Service / Maintenance** Meaning are never overwritten!)* |
| **Close Call When Last Unit Clears** | Off by default. Closes an active call when the last unit working it reports a back-in-service status (*Available*, *In Quarters*) **or an out-of-service status** (*Unavailable*, *Maintenance*). Only a unit that was working the call counts (an available unit going out of service closes nothing), and the call stays open while another unit on it is still working it or has not reported a status since it was dispatched. A call with an active incident command is never closed this way. See [Closing a call automatically](../web-app/dispatch-calls#closing-a-call-automatically). | **On** for high-volume EMS/delivery/security if a final out-of-service status may close the call; **Off** if officers manually review and close calls. |
| **Order by Driving ETA** | Ranks closest-unit recommendations by actual road driving time instead of straight-line distance. | **On** for almost all agencies (especially across rivers, highways, or rural roads). |

---

## Step 2 — Connect Automated CAD Paging (Email or SMS Call Import)

If a county 911 center, alarm monitoring station, or third-party dispatch platform sends you calls via email or SMS, Resgrid can import them into live calls automatically:

1. Open **Department Menu → Call Settings** ([Call Import Guide](../web-app/call-import)).
2. Copy your department's unique **Dispatch Email Address** (for example, `dispatch-xxxx@dispatch.resgrid.com`).
3. Select the **Email Format** that matches your dispatch center (*Active911*, *IAmResponding*, a specific county CAD parser, or *Generic* — or *Generic with AI Enrichment* if you have the Enhanced AI add-on).
4. Ask your county dispatch center (or configure [Resgrid Relay SMTP Dispatch](../apps/relay/smtp-dispatch)) to forward CAD emails to that address.
5. Choose what happens when an email arrives: open **Shifts → Dispatcher Desk → Dispatcher Desk Settings** and set **Emailed calls** ([Email call mode](../web-app/dispatcher-desk#email-call-mode)). This setting works whether or not the desk routes work:
   - **Dispatch Immediately** *(default)* — creates an active call and alerts responders immediately.
   - **Save as Pending** — holds the call in **Pending Calls** (and offers it on the **Dispatcher Desk** when the desk is routing emails) so an officer or dispatcher reviews and dispatches it first (ideal for SAR, security, or agencies that receive noisy mutual-aid emails).
6. *(Optional)* If your department already has a text-to-call number and your paging gateway sends texts, add the gateway's number under **Department Menu → Text Messaging → Inbound Dispatch Numbers** ([Text Messaging](../web-app/text-messaging)). Its texts are dispatched at once. To give the **public** a number of your own, where a dispatcher reviews each request first, see [Set up a private inbound dispatch number](inbound-dispatch-number).

![Call Settings screen showing Call Import email address, parser format, and call numbering options](/img/web-app/department/call-settings.png)

---

## Step 3 — Add Low-Readiness & Event Notifications

Resgrid can automatically warn chiefs, supervisors, or dispatchers whenever staffing drops below safe minimums or critical events happen:

1. Open **Department Menu → Notifications** ([Notifications](../web-app/notifications)).
2. Click **New Notification**.
3. Pick an **Event Type**, for example:
   - **Role Staffing Below Threshold:** Alert *Chief Officer* and *Company Officer* whenever available *Driver/Operators < 2* (or *Paramedics < 1*).
   - **Unit Status Changed:** Alert *Fleet Manager* whenever any unit goes *Out of Service / Maintenance*.
   - **Personnel Staffing Changed:** Alert *Supervisor* when someone marks *Unavailable* during a shift window.
4. Choose which Roles, Groups, or Users should receive the alert and click **Save**.

![New Notification rule form showing event trigger, threshold selection, and target roles/groups](/img/web-app/notifications/new.png)

---

## Step 4 — Send Your First Manual Test Call

1. Open **Left Menu → Calls → New Call**.
2. Pick a **Call Template** (if you created one) or type:
   - **Name:** `TEST CALL — Please Disregard`
   - **Priority:** Pick a priority with **Force Notify All** turned off (start with *Routine / Low*). A priority with **Force Notify All** on alerts all personnel, whoever you select below, so test such a priority only in a separate test department.
   - **Address:** Enter a real street address in your district and click **Find Address** to verify the map pin drops in the right spot.
3. Under **Who to Dispatch**, select yourself (and 1–2 test officers) or a test Unit.
4. Click **Create and Dispatch Call**.
5. Confirm:
   - The call appears on the **Calls Dashboard**, **Big Board**, and **Responder** / **Unit** apps with the right pin and alert sound.
   - Tapping **Responding** in Responder immediately updates the web dashboard and Big Board.
6. Click **Close Call** and select a closing state (*Completed* or *Cancelled*) to clean up the test.

---

## Step 5 — Run a Department Communication Test Before Go-Live

Never guess whether everyone's push tokens, SMS carriers, and email verifications work. Run a built-in **[Communication Test](../web-app/communication-tests)** before retiring your old paging system:

1. Open **Department Menu → Communication Tests** → **New Test**.
2. Choose channels to verify (**Push**, **SMS**, **Email**, **Voice**) and target your active roster.
3. Launch the test — members confirm receipt on each channel: reply to the SMS with the run code, click the link in the email, press **1** on the voice call, or open and confirm the push notification in the Resgrid app.
4. Review the delivery report to spot anyone with an unverified mobile number, disabled phone notifications, or Android battery optimization blocking alerts, then fix them with [Troubleshooting Notifications & Alerts](../troubleshooting/notifications-and-alerts).

## Full Detailed Reference

- [Dispatch & Calls](../web-app/dispatch-calls)
- [Call Import](../web-app/call-import)
- [Run Cards & Automatic Dispatch](../web-app/run-cards)
- [Dispatcher Desk](../web-app/dispatcher-desk)
- [Notifications](../web-app/notifications)
