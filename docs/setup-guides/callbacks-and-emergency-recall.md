---
sidebar_position: 17
title: Callbacks and Emergency Recall
---

# Callbacks and Emergency Recall

This runbook sets up two Shifts features that reach members who are off duty:

- **[Callbacks](../web-app/shifts#callbacks)** fill an open seat. Resgrid offers the seat to members in waves, and the first member to accept gets it.
- **[Emergency recall](../web-app/shifts#emergency-recall)** calls off-duty members back to duty now. They answer *Coming*, with an ETA, or *Can't come*.

Both are free, part of Shifts, and on for every department. Text messages and voice calls are metered. Do the steps in order, and test before you need them.

## 1 — Decide who runs them {#permissions}

On **Department menu → Security and Permissions**, set:

| Permission | Default | Give it to |
|---|---|---|
| **Manage vacancies** (150) | Dept and Group Admins | The people who fill open seats, for example shift officers. With **Group only**, they manage their own groups' vacancies. Delivery settings, **Check offer log** and vacancies with no group need someone not limited to a group. |
| **Start recall** (151) | Dept Admins | The people allowed to call everyone back, for example duty chiefs and dispatch supervisors. They also send deployment availability polls. |
| **Override labor rules** (149) | Dept Admins | Only if you use [labor rules](../web-app/shifts#labor-rules) that block. It lets a manager fill a seat past a Block rule, with a reason. |

Every member answers their own offers and recalls. No permission is needed for that. The full list is in [Permissions](../web-app/security-permissions).

## 2 — Set the delivery policy {#delivery-policy}

Open **Shifts → Callbacks → Delivery settings** as a department admin. The defaults are safe: push and email only, 10 members per wave, quiet hours from 22:00 to 07:00. Change what you need:

| Setting | Default | What to decide |
|---|---|---|
| **Allow text messages (SMS)** | Off | Turn it on if members should get offers and recalls by text and answer by reply. The recall form only offers text messages when this is on. |
| **Allow voice calls** | Off | Turn it on if a recall must ring phones. The recall form only offers voice calls when this is on. |
| **Default channels** | Push | The channels a new callback starts with. Push is always used. Add text message here if most callbacks should text. |
| **Members per wave** / **Minutes between waves** / **Minutes to answer an offer** | 10 / 15 / 60 | How fast a callback works through the list. The next wave goes whether or not anyone answered. |
| **Use quiet hours** | On, 22:00 to 07:00 | During quiet hours a callback offer goes by push and email only. An offer the member can only get by text or voice waits until quiet hours end. Recalls ignore quiet hours. |
| **Text messages per callback** / **Voice calls per callback** | 50 / 20 | Stops one callback from using the month. 0 means no cap. |
| **Text messages per month** / **Voice calls per month** | 500 / 200 | Your monthly budget. It counts callbacks and recalls together. A recall is never blocked by it. |
| **Open a vacancy when time off is approved** | On | Approved [time off](../web-app/time-off) opens a vacancy for each seat it empties. A manager still starts the callback. |
| **Open a vacancy from staffing alerts** | Off | Turn it on to open a vacancy for each [coverage look-ahead](../web-app/shifts#coverage-look-ahead) alert in the next 7 days. |
| **Open backfill vacancies for deployed members** | On | Holds deployed members off their home rosters and opens vacancies for their seats. Off: nobody is held. |
| **Alert managers this many hours before an unfilled seat starts** | 12 | When managers get *Vacancy still open*. |

Every save is audited as *Vacancy delivery policy changed*. All settings are explained in [Delivery settings](../web-app/shifts#delivery-settings).

## 3 — Make members reachable {#reachable}

Resgrid only sends on a channel a member can get. Check each member who should get offers or recalls:

1. **Push**: the Resgrid app installed and signed in, with notifications allowed. On **Edit Profile**, **Notification Options → Push** is on. A recall also uses **Call Options → Push**. On a phone, allow critical alerts too: a recall's push uses the emergency sound.
2. **Mobile number verified**: on **Edit Profile**, the member presses **Verify** next to their mobile number and enters the code. A number that was on file before verification came in still gets dispatch texts, but **not** offers or recalls. See [Contact Method Verification](../web-app/contact-verification).
3. **Text messages**:
   - Offers need the member's text notification option. It is set under **Notification Options → Text** on **Add Person** or on the member's **Edit Profile** page (paid plans).
   - A recall also goes by text with **Call Options → Text** on Edit Profile.
   - A reply must come from the verified number. A member who replies **STOP** turns off every text message option on their profile.
4. **Voice calls**: **Telephone (Voice) Options → Enabled** on Edit Profile, with **Call Mobile**, or **Call Home** with a verified home number. These options show only when your plan includes telephone alerting.
5. **Email**: an address that is verified, or was on file before verification came in, with **Notification Options → Email** on. A recall also uses **Call Options → Email**.

Text messages go out from your department's text-to-call number (see [Text Messaging](../web-app/text-messaging)), so a reply comes back to Resgrid.

:::tip Find who cannot be reached
The callback preview lists anyone no channel reaches under **Skipped**, as *Cannot be reached*. A recall console shows *Not reached* for members nothing could be delivered to.
:::

Optional: ask members to fill in **Shifts → Availability**. A callback offers seats first to members who said they are available, and skips anyone with an *Unavailable* window over the seat. See [Availability](../web-app/shifts#availability).

## 4 — Test a callback {#test-callback}

Use a seat that is not on any roster, so the test changes nobody's schedule.

1. Pick two members who agreed to help. Ask each to add an **Available** window on **Shifts → Availability** that covers tomorrow afternoon, so they come first in the offer order.
2. As a department admin (a seat with no group needs department-wide rights), open **Shifts → Callbacks → New vacancy**. Choose *No shift day (enter a window)* and enter tomorrow, 14:00 to 16:00. **Open vacancy**.
3. On the vacancy, **Start callback**. In the preview set **Members per wave** to 2 and **Minutes between waves** to 60. Tick text message and voice call under **Channels** if you allowed them.
4. Check the preview:
   - **Offer order** starts with your two testers, marked *Said available*.
   - **Skipped** lists the members who cannot be offered, with the reason.
   - **Messages (estimate)** fits under your caps.
5. **Start callback**. The first wave goes at once.
6. One tester replies **YES** to the text message, or presses **1** on the call, or presses **Accept** on **Shifts → Callbacks → My offers**. The other tester answers a moment later.
7. Check the result:
   - The first tester gets *Shift confirmed*. The second is told *Someone else took the seat first*.
   - The vacancy shows *Filled*, and the callback has ended.
   - The **Offer log** lists each offer and answer.
8. If nobody answered, press **Stop callback** before the next wave goes, then **Cancel vacancy** with the reason *Created in error*.

A test sends real messages: its text messages and voice calls count toward this month's caps, it is audited, and it raises the **Vacancy** workflow triggers (345–347).

## 5 — Run an emergency recall {#run-recall}

### Before the real one: a drill

1. Choose a small group or role whose members agreed to take part.
2. **Shifts → Recall → Start a recall**:
   - **Message**: *TEST — recall drill. Please answer.*
   - **Group** or **Roles**: the drill members.
   - **Also ask members who are on duty now**: ticked, so nobody in the drill is left out.
   - **Answers close after**: 15 minutes.
3. **Count recipients** to check how many members would be asked, then **Start recall**.
4. Watch the **Recall console**, and ask the drill members to answer by text reply (*YES 10*), by pressing **1** on the call, or on the answer page.
5. **Close recall**. Leave **Send a stand-down to members who are coming** unticked, or tick it to test the *Stand down* notice.

A drill ignores quiet hours like a real recall, so run it in the daytime. Its texts and calls count toward the month.

### The real one

1. **Shifts → Recall → Start a recall**.
2. **Message**: what members read, like a dispatch nature, at most 250 characters. **Report to**: the station or staging area.
3. **Group** and **Roles**: who to call. Leave both open for the whole department.
4. **Number needed**: how many people you need. The console counts down to it.
5. **Send by**: push always; tick text message, voice call and email.
6. **Answers close after**: how long to take answers, for example 1 hour.
7. **Count recipients**, then **Start recall** and confirm *Send this emergency recall now?*
8. Watch the **Recall console**. It refreshes every 10 seconds and shows who is coming, with ETAs, who cannot, and who has not answered.
9. When you have enough people, **Close recall**. Tick **Send a stand-down to members who are coming** if the ones still on their way should turn back.

Members on leave or held by a deployment are never asked. Members on duty now are asked only when you tick **Also ask members who are on duty now**.

## 6 — What members see {#what-members-see}

| Channel | Callback offer | Emergency recall |
|---|---|---|
| **Push** | *Open shift offered* | *Emergency recall*, with the emergency sound |
| **Text message** | *Resgrid: open shift (seat and time). Reply YES to take it, NO to pass. Open until (time).* | *Resgrid RECALL: (message) Reply YES (and minutes) if coming, NO if not.* |
| **Voice call** | Press 1 to take it, 2 to pass, 9 to repeat | Press 1 if coming, then the minutes until you arrive and #; 2 if you cannot come; 9 to repeat |
| **Email** | A link to **My offers** (sign in) | A link to the recall's answer page (sign in) |
| **Web** | **Shifts → Callbacks → My offers**: **Accept** or **Decline** | **Shifts → Recall**: *Waiting for your answer* → **Answer** |

Text replies understand *yes*, *no*, *ok*, *pass*, *on my way*, *can't* and more, in English and in the member's profile language. *YES 15* means coming in 15 minutes. The full list is in [Notifications → Shift offers and recalls](../web-app/notifications#shift-offers-and-recalls).

After answering:

- The member who gets a seat is told *Shift confirmed*, by push, text and email. A member who accepted too late is told *Someone else took the seat first*.
- A recall answer can be changed while the recall is open.
- When a recall closes with a stand-down, the members who were coming get *Stand down*.

## Troubleshooting

| Problem | What to check |
|---|---|
| A member is skipped as *Cannot be reached* | Step 3: verified mobile number, the member's options, the app's notifications. |
| The recall form says *not allowed by the delivery policy* next to text message or voice call | Turn on **Allow text messages (SMS)** or **Allow voice calls** in Delivery settings. |
| An offer at night arrived only as a push | Quiet hours: by design. Untick **Hold text messages and voice calls during quiet hours** on the callback to text anyway. |
| Text offers stopped in the middle of the month | A cap was reached. Delivery settings shows this month's use and what is left. |
| A text reply did nothing | It must come from the verified number and be at most 8 words. A member who sent STOP gets no more text messages. |
| A member's accept says *You are rostered or on leave during this seat* | They went on another shift or on leave after the offer went out. |
| A member's accept says *A labor rule stops you from taking this seat* | A Block [labor rule](../web-app/shifts#labor-rules). A manager with **Override labor rules** can fill the seat by hand, with a reason. |
| Nobody filled the seat | Managers get *Vacancy still open* before it starts. Start another callback with bigger waves, or **Fill by hand**. |

For general push, SMS, and delivery troubleshooting, see [Troubleshooting: Notifications & Alerts](../troubleshooting/notifications-and-alerts).
