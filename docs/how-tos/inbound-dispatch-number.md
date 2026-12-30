---
sidebar_position: 18
title: Inbound Dispatch Number & Intake Channels
---

# How-To: Set Up a Private Inbound Dispatch Number and Intake Channels

Give the public, a hospital or an alarm company one place to send you requests: a phone number of your own to text or call, an email address, a chat channel, or a link for another computer system. Every request becomes a **pending call** that waits for one of your dispatchers. **Nothing is ever dispatched by itself.**

This guide takes you from nothing to a first dispatched call. Allow about 30 minutes, plus the time to agree with your dispatchers who answers.

The screenshots show a made-up department, *Cedar Valley Fire & Rescue*. Its number, `+1 775 555 0120`, is not a real one.

:::danger Not a replacement for the emergency number
Tell people to call 911, or your local emergency number, when life or property is in danger. Texts can arrive late, and nobody may be at the desk. Print that next to the number wherever you publish it.
:::

---

## How the pieces fit together

| Piece | What it is | Where you set it up |
|---|---|---|
| **Private Inbound Dispatch Number** | Your own phone number for texts and calls, or several, such as one for each site. A paid add-on, priced per number. | **Department Menu → Call Settings → Private Inbound Dispatch Number** |
| **Intake channels** | One entry for each way in: the number's texts, the number's calls, an email address, a chat, a webhook. Each sets who may use it and what its calls look like. | **Department Menu → Call Settings → Intake Channels** |
| **Pending calls** | Where every request lands. | **Calls** on the website, **Pending Calls** in the Dispatch app |
| **Dispatcher desk** *(optional)* | Offers each request to one dispatcher on duty, with a sound and a push notification. | **Shifts → Dispatcher Desk → Dispatcher Desk Settings** |
| **Enhanced AI** *(optional)* | Reads messages and fills in type, address and priority. Needed for phone reports. A paid add-on. | **Subscription & Billing** |

What happens to a text, from start to finish:

1. A resident texts your number.
2. Resgrid checks that the sender is allowed and not blocked.
3. A pending call is created, and the resident gets an automatic reply from the main Resgrid number.
4. Your dispatchers see the call under **Pending Calls**. With the dispatcher desk on, one of them is offered the conversation.
5. The dispatcher texts back and forth, completes the call and presses **Dispatch**. Only now are your people paged.

### Two numbers take part

Your number only **receives**. Every reply, automatic or typed by a dispatcher, comes from the **main Resgrid number**, and the resident carries on the conversation there. Mention it where you publish your number, for example: *"We will answer from a different number."*

## Before you start

| You need | Notes |
|---|---|
| An **active paid plan** | For the number. |
| The department's **managing member** | Only they can buy the add-on. |
| A **department administrator** | For everything else in this guide. |
| Dispatchers with access to the **Dispatch app** | Set by the **Dispatch app login** permission. See [Security & Permissions](security-and-permissions). |
| **Enhanced AI** | Only for phone reports, or if you want requests filled in for you. |

Numbers and channels are offered on Resgrid's hosted service and turned on for departments in stages. If the tabs in Step 1 are missing, contact Resgrid support.

:::caution Do you already use text-to-call?
Your first Private Inbound Dispatch Number **replaces** the number your dispatch center texts to create calls, and texts to the new one always wait for a dispatcher. If those pages must go out at once, first move them to your department's [dispatch import email](../web-app/call-import#configuring-call-import), check that **Emailed calls** is set to [**Dispatch immediately**](../web-app/dispatcher-desk#email-call-mode), and send a test page to make sure it reaches your crew.
:::

---

## Step 1: Buy the add-on

1. Open **Department Menu → Call Settings** and click the **Private Inbound Dispatch Number** tab. You can also use **Department Menu → Text Messaging → Manage private inbound dispatch number**.

   ![Tabs at the top of Call Settings](/img/web-app/intake-channels/call-settings-tabs.png)

2. Check the price per number, choose how many under **Numbers to pay for**, and click **Buy Private Inbound Dispatch Number**.

   ![Add-on box with the price, Numbers to pay for and the Buy button](/img/web-app/intake-channels/number-buy.png)

3. Finish the checkout. It brings you back to this page.

The add-on is billed monthly for each number. The managing member can [add or remove numbers](../web-app/intake-channels/dedicated-number#how-many-numbers) later. If the page offers **View plans** instead, your department needs a paid plan first.

*Only want email, chat or webhook channels? Skip to [Step 4](#channels).*

## Step 2: Choose your number

1. Under **Choose a number**, pick the **Country**.
2. Narrow the search. All of these are optional:

   | Filter | Example |
   |---|---|
   | **State / province**, **City**, **Postal code** | A number people recognize as local |
   | **Area code** | `775` |
   | **Contains** | Digits you want in the number, such as `1234`. `*` stands for any digit |
   | **Near the department's address** and **Within** | Numbers up to 250 miles away |

   State, postal code, area code and *near the department* work for the United States and Canada only.
3. Click **Search**.
4. Click **Provision** next to the number you want, and confirm.

![Choose a number with search filters and a list of available numbers](/img/web-app/intake-channels/number-search.png)

The purchase can take a minute. If the page says it is in progress, refresh it. If nothing is found, try another area code or fewer digits.

If you paid for several numbers, repeat this for each one. **Your numbers and their intake channels**, near the top of the page, lists them all, with the text channel and phone channel each one uses.

![Three numbers in service, each with its own text channel and phone channel](/img/web-app/intake-channels/number-list.png)

:::tip Choose carefully
Changing a number later means releasing the old one, which **cannot be undone**, and reprinting every sign.
:::

## Step 3: Decide what the number takes {#number-switches}

In the number's own box, set the switches and press **Save**. Each number has its own switches:

![One number's box with the switches for texts, voice reports and recording](/img/web-app/intake-channels/number-intake-switches.png)

| Switch | At first | Turn it on when |
|---|---|---|
| **Create pending calls from texts** | On | You want people to text you. |
| **Take incident reports by voice** | Off | You want callers to be able to leave a report. They answer four recorded questions and Resgrid makes a pending call from the answers. Needs Enhanced AI. |
| **Record voice intake calls** | Off | You want the recording kept with the call. Callers are told first and must press 1 to accept. Recording laws differ: check yours before you turn it on. |

**What a phone caller hears** depends on who they are:

| Caller | What happens |
|---|---|
| One of your **members**, from their verified phone | The usual Resgrid voice menu |
| **Anyone else**, voice reports on | *To leave a request for the dispatcher, press 1 now*, then four questions: what happened, where, their name, and a number to call back |
| **Anyone else**, voice reports off, or the monthly allowance used up | They are asked to text the number instead |

:::note Callers don't reach a live person
Calls to this number are **not** put through to your dispatchers, unless Resgrid has enabled private desk voice on your server. Always publish a staffed phone number as well. If it is enabled for you, set it up in [Private number voice](../web-app/dispatcher-desk#private-number-voice).
:::

## Step 4: Set up your intake channels {#channels}

Open the **Intake Channels** tab. Each of your numbers is already there, once for texts and once for phone calls. The phone channel takes reports only while **Take incident reports by voice** is on for that number.

![Intake Channels with an email address, a Slack channel, a webhook and the text and voice channels of three numbers](/img/web-app/intake-channels/intake-channels.png)

### Finish the number's channels

Click **Edit** on each one:

![Edit Channel page of the number's text message channel](/img/web-app/intake-channels/edit-sms-channel.png)

| Field | What to enter |
|---|---|
| **Name** | Replace *Dispatch number SMS +1…* with something your dispatchers know, such as *Public report line* or *North site texts*. No two channels can have the same name. It is shown on every call. |
| **Description** | Optional: what the channel is for. Only your administrators see it. |
| **Address** | One of your numbers. Text and phone call channels work only on your own Private Inbound Dispatch Numbers, and each number takes one channel of each type. |
| **Processing** | **Call template** saves the text as it came. **Enhanced AI** also fills in type, address, priority and a summary, and can ask the texter questions until a dispatcher takes over. Phone calls always use Enhanced AI, so the voice channel doesn't have this field. |
| **Template** | With **Call template**: how the text is read. Keep **Generic** unless the sender uses a fixed format. |
| **Allowed senders** | **Blank for the public.** For partners only, list their phone numbers with commas; `*` stands for any digit. |
| **Default priority** | The priority of new calls, until a dispatcher changes it. |
| **Default call type** | The type of new calls, or **None**. |
| **Reply to the sender** | Sends a short receipt with the call number. On your number the automatic welcome text takes its place. |
| **Enabled** | Turns the channel off without deleting it. |

:::warning Allowed senders decides who gets through
Someone who is not on the list gets no call created and **no answer**. Leave the field blank on anything you publish.
:::

### Add other ways in

Click **Add Channel** and pick a type. The fields are the same; only the **Address** differs. You can add several channels of one type, such as an email address for each partner; each address belongs to one channel.

![Add Channel menu with the channel types](/img/web-app/intake-channels/add-channel-menu.png)

| Type | Good for | Address | Also do this |
|---|---|---|---|
| **Email** | Hospitals, partner agencies | The part before the @, for example `mutualaid`; the domain is always Resgrid's. It must differ from your dispatch email address. | List the partner's `@domain` under **Allowed senders**. |
| **Signed webhook** | Alarm panels, CAD and other systems | Created for you | Copy the **signing secret** when you save. It is shown **once**. |
| **Slack** | Staff and event teams | Workspace ID, `/`, channel ID: `T012ABCDE/C034FGHIJ` | Type `/invite @Resgrid` in the channel. |
| **Microsoft Teams** | Facilities, campus staff | Tenant ID, `/`, channel ID | Add the Resgrid app to the team. People mention **@Resgrid** to send a request. |
| **Telegram** | Volunteer and partner groups | The chat ID; negative for a group | Add the Resgrid bot. People start with `/intake` or mention it. |
| **Discord** | Volunteer groups | The channel ID | Add the Resgrid app. People use `/resgrid`. |
| **Google Chat** | Staff on Google Workspace | The space, for example `spaces/AAAAbCdEfGh` | Add the Resgrid app and mention it. |
| **WhatsApp** | Regions where people prefer it | The WhatsApp sender number | Resgrid support registers the number first. |

An email channel for one partner, with only their addresses allowed:

![Edit Channel page of an email channel limited to one partner's domain](/img/web-app/intake-channels/edit-email-channel.png)

:::caution Use a chat channel only for requests
In a linked chat, new messages become calls. Create a separate channel for requests, or your dispatchers will get the small talk too.
:::

**For a webhook**, give the page below to whoever runs the other system. It has the address, the secret and an example to try. If the secret gets out, click **Rotate Secret**; the old one stops working at once.

![Webhook page with the URL, the signing secret and an example request](/img/web-app/intake-channels/webhook-page.png)

Every field and type is explained in the [Intake Channels reference](../web-app/intake-channels/overview).

## Step 5: Decide who answers {#desk}

Requests always appear under **Pending Calls**. Choose how your dispatchers find out:

| | Without the dispatcher desk | With the dispatcher desk |
|---|---|---|
| **How it works** | Dispatchers keep an eye on **Pending Calls** | Each request is offered to one dispatcher on duty, with a sound and a push notification. [Screened requests](#screened-requests) are not |
| **If nobody reacts** | It waits | It goes to the next dispatcher, then everyone on duty is alerted |
| **Good for** | A console that is always staffed | Dispatchers on their phones, several dispatchers, volunteers |

<a id="screened-requests"></a>

:::caution Some requests are never offered
On a public phone line, one sender can make 3 calls an hour. What they send after that is added as a note to their newest open call, or becomes a new call labeled *Repeat sender: over the hourly limit*. That call, like one labeled *Enhanced AI: likely not an incident*, gets no offer. It waits under **Waiting**, and everyone on duty is alerted only once it has waited too long. Look at **Waiting** and at the notes of open calls regularly. See [Automatic screening](../web-app/intake-channels/overview#automatic-screening).
:::

To use the desk, open **Shifts → Dispatcher Desk → Dispatcher Desk Settings**:

1. Tick **Route work to on-duty dispatchers**.
2. Decide who counts as on duty. Leave **Dispatchers must be on a shift** ticked if you roster dispatchers. Clear it if whoever signs in is on duty.

   ![Desk settings with routing turned on](/img/web-app/dispatcher-desk/desk-settings-desk.png)

3. Under **Send to the desk**, tick what you use:

   | Your channel | Tick |
   |---|---|
   | Texts to your number | **Text messages** and **Pending calls** |
   | Phone reports, email and webhook channels | **Pending calls** |
   | Slack, Teams, Telegram, Discord, Google Chat, WhatsApp | **Chats** |

   ![Routing settings with the kinds of work sent to the desk](/img/web-app/dispatcher-desk/desk-settings-routing.png)

4. Check the times. A dispatcher has **45 seconds** to accept an offer, and work that waits **3 minutes** alerts everyone on duty. Both can be changed.
5. Click **Save settings**.

If nobody is on duty, a text to your number still becomes a pending call and waits. The settings under **When every dispatcher is busy** don't affect it.

Shifts, breaks and supervisors are covered in [Dispatcher Desk](../web-app/dispatcher-desk).

## Step 6: Test it {#test}

Use a phone that does **not** belong to a member for the call, because members get the voice menu.

1. Text your number: *TEST. Tree down on Alder Creek Rd.*
2. Check that the phone gets a reply from the main Resgrid number.
3. Open **Calls** on the website. The request is under **Pending Calls**, with your channel's name:

   ![Pending Calls on the website with calls from the text line and a webhook](/img/web-app/intake-channels/pending-calls-web.png)

4. Reply to the text from the phone, and check that the answer is added to the same call.
5. If voice is on, call the number, press 1 and answer the questions.
6. Send one message through every other channel.
7. Close the test calls. Don't use **Dismiss as spam** on them: it blocks your own phone for 30 days.

---

## Working a request in the Dispatch app

### From Pending Calls

1. Open **Calls → Pending Calls**. The label shows how the request came in.

   ![Pending Calls in the Dispatch app](/img/apps/dispatch/pending-calls-intake.png)

2. Tap the call to read it. Check the address on the map and correct the type and priority.

   ![A pending call in the Dispatch app](/img/apps/dispatch/pending-call-from-text.png)

3. Tap **Dispatch**, choose who goes, and confirm. Your people are paged now.

| Button | Use it when |
|---|---|
| **Dispatch** | Somebody has to go. |
| **Cancel Call** | It was real, but nobody is needed. Nobody is told. |
| **Dismiss as Spam** | It is junk. The call is cancelled, and the sender is blocked for 30 days unless you turn that off. |

### From the dispatcher desk

1. In **Dispatcher Desk**, tap **Sign in to the desk** and make sure you are **Available**.
2. When a request arrives, you see it on whatever screen you are on. Tap **Accept** before the time runs out.

   ![Work offered to you: a text message with Accept, Decline and the time left](/img/apps/dispatch/desk-offer.png)

3. The texter is told your first name and that you are connected. Write under **Reply**; use **Add note** for remarks the texter must not see.

   ![A text conversation at the desk with the texter's messages and the dispatcher's replies](/img/apps/dispatch/desk-text-thread.png)

4. Tap **Open call**, correct the details and **Dispatch** it.
5. Tap **Complete** when you are finished. The texter gets a closing text unless you turn that off. Accepting or completing the conversation does **not** dispatch the call.

Need to step away? **Return to queue** gives the conversation to another dispatcher, and **Hand over** sends it to someone you choose. All the buttons are described in [Dispatch app → Dispatcher desk](../apps/dispatch#dispatcher-desk).

### On the website

Open the pending call. **Text conversation** shows the same messages. Click **Take conversation** to answer, and **Dispatch Now** to send the call.

![A pending call on the website with the text conversation](/img/web-app/intake-channels/pending-call-from-text.png)

---

## Keeping out spam

- **Dismiss as spam** cancels the call and blocks the sender. Nobody is told, not even the sender.

  ![Dismiss as spam with Also block the sender for 30 days ticked](/img/web-app/intake-channels/dismiss-as-spam.png)

- **Blocked senders**, at the bottom of **Intake Channels**, lists them. **Unblock** lets one through again.
- Phone callers must press 1 first, which stops most robocalls.
- Someone who keeps texting does not create call after call. Their messages are added to the open one.

## If you stop paying, or want to stop

| What you do | What happens |
|---|---|
| Turn a channel off | Edit it and clear **Enabled**. Messages to it create no calls. Everything stays as it was for later. |
| The add-on or plan is cancelled or unpaid | Administrators are warned. Texts and calls stop after 3 days. The number goes back to the carrier after 30 days. |
| Pay again within those 30 days | Click **Put the number back in service**. |
| The managing member pays for fewer numbers | From the next billing date, the newest numbers you hold above that count go the same way: warning, 3 days, 30 days. To choose which one goes, release it yourself first. |
| **Release number** | The number is gone at once, and **cannot be recovered**. |

![A number on hold with the dates on which service stopped and the number will be released](/img/web-app/intake-channels/number-on-hold.png)

## What suits your organization?

| Organization | Number | Other channels | Who answers |
|---|---|---|---|
| **Volunteer fire** | Texts for burn permits and smoke reports | None | Duty officer, from their phone. **Dispatchers must be on a shift** off |
| **Career and combination fire** | Texts for non-emergency reports | Webhook for the alarm company, with **Default call type** *Alarm* | Dispatchers on a shift, desk on |
| **911 EMS, private ambulance** | Texts and phone reports for transfer requests | Email for hospitals, **Allowed senders** `@hospital.example`, **Reply to the sender** on | Desk on, several items per dispatcher |
| **Search and rescue** | Texts and phone reports, printed on trailhead signs | Email or Telegram for partner agencies | On-call coordinator |
| **Emergency management** | Texts and phone reports for storm damage | Email for partner agencies, Teams or Slack for the EOC | Desk on during an activation |
| **Security, campus, facilities** | Texts, printed on permits and doors | Teams for facilities requests, **Default priority** low | Whoever carries the desk phone |
| **Industrial ERT** | Texts for near misses and spills. Keep the plant's emergency line for emergencies | Webhook from the alarm or permit system | Control room, desk on |
| **Lifeguard, event medical** | Texts from the crowd | Slack or Discord for event staff | Event control |
| **CERT, community response** | Texts from residents | Google Chat or Discord for team leaders | Desk on, **Allow duty without a shift** on |
| **Multi-agency dispatch center** | Texts with **Enhanced AI** to collect the location | Email and webhook for each agency, named after it | Desk on, supervisors on every shift |

## Questions that come up

**We don't see the tabs under Call Settings.**
You need to be a department administrator, and the feature has to be turned on for your department. Try the buttons on **Department Menu → Text Messaging**, then contact Resgrid support.

**Someone texted us and no call was created.**
Check, in this order: **Create pending calls from texts** is on; the channel is **Enabled**; **Allowed senders** is blank or includes them; they are not under **Blocked senders**; and the number is not on hold.

**The call exists, but no dispatcher was told.**
Without the dispatcher desk nobody is alerted. With it, check that a dispatcher is signed in and **Available**, on a shift if you require that, and that the right boxes under **Send to the desk** are ticked. A request marked as likely spam, or from someone who already made 3 calls in the past hour, is [never offered](../web-app/intake-channels/overview#automatic-screening): it waits under **Waiting**, or is added as a note to that sender's open call.

**Can a request page our crews straight away?**
No. A dispatcher always sends it. For messages from a source you trust completely, use [email import](../web-app/call-import) with **Emailed calls** set to **Dispatch immediately**.

**Will our run cards be used?**
Not while the call is waiting. Give it the right type, priority and location first, because that is what a [run card](../web-app/run-cards) matches on. Then:

- With **automatic dispatch** on, the card's resources are added to whoever you picked at the moment you press **Dispatch**. [External units](../web-app/run-cards#external-resources) stay off the call unless you page them.
- With automatic dispatch off, open **Update Call** on the website to see what the card recommends, and choose from there.

**Do our crews see pending calls?**
Not in the Responder and Unit apps. They see a call once it is dispatched.

**Can each site have its own number or email address?**
Yes. Pay for one number per site, and add an email channel for each site with its own address. Name each channel after its site, so dispatchers see on the call where the request came in.

**Can our members text the number to set their status?**
No. A text to it always becomes a request, whoever sends it. Members text commands to the main Resgrid number. See [Text Messaging](../web-app/text-messaging).

**Someone texted STOP. Can we still reach them?**
Not by text. Phone them. The call stays open.

**Can people report in another language?**
See [Multilingual dispatch intake](../web-app/intake-channels/multilingual-dispatch-intake).

## Related pages

- [Private Inbound Dispatch Number](../web-app/intake-channels/dedicated-number) and [Intake Channels](../web-app/intake-channels/overview), the full references
- [Dispatcher Desk](../web-app/dispatcher-desk) and [Dispatcher Desk walkthroughs](../setup-guides/dispatcher-desk-scenarios)
- [Dispatch app](../apps/dispatch)
- [Text Messaging](../web-app/text-messaging) for members' text commands and text-to-call
