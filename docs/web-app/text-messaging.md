---
sidebar_position: 44
---

# Text Messaging

Resgrid can work with your department over ordinary text messages in three ways. They use different numbers and behave differently, so start here:

| | **Text commands** | **Text-to-call** | **Private Inbound Dispatch Number** |
|---|---|---|---|
| **For** | Your members | A dispatch center or paging gateway you trust | The public and partner agencies |
| **They text** | The main Resgrid number | The department's text-to-call number | Your department's own number (add-on) |
| **What happens** | Their status or staffing changes, or they get a list of calls or units | A call is created and **dispatched at once** | A **pending call** is created for a dispatcher to review, and a text conversation starts |
| **Set up under** | Nothing to set up. The member needs a mobile number on their profile | **Inbound Dispatch Numbers**, on this page | [Set up a private inbound dispatch number](../how-tos/inbound-dispatch-number) |

<AcademyVideo id="05-calls" />

## Where to find it

**Department menu → Text Messaging** (department administrators). The page is titled **Text Messaging Settings**.

![Text Messaging Settings page with the private inbound dispatch number, intake channels, inbound dispatch numbers and text format](/img/web-app/department/text-settings.png)

| On the page | What it does |
|---|---|
| **Private inbound dispatch number** | Shows the number that takes texts for your department. **Manage private inbound dispatch number** opens the page where you buy, choose and configure it. |
| **Intake Channels** | **Manage Intake Channels** opens the list of emails, chats, webhooks and numbers that create pending calls. |
| **Inbound Dispatch Numbers** | The phone numbers that may create calls by text. Separate several with commas; `*` stands for any digit, as in `1(210)100-***`. |
| **SMS/Text Dispatch Format** | How such a text is read. **Generic** takes any text and is the only choice at present. |
| **Update Text Settings** | Saves the two fields above. |

## How text-to-call works

1. Your dispatch center or paging gateway texts the department's text-to-call number from a number listed under **Inbound Dispatch Numbers**.
2. Resgrid creates a call with the text as its nature.
3. The call is dispatched straight away. If [run cards](run-cards) are on and one matches with automatic dispatch, its resources are added.

:::warning List only numbers you trust
A text from a listed number pages your members without anyone checking it. Don't use a wide wildcard. For anyone else, use a [Private Inbound Dispatch Number](intake-channels/dedicated-number), where a dispatcher reviews every request.
:::

Without **Inbound Dispatch Numbers**, no text creates a call this way: a member's text is read as a command.

:::caution Choosing a private number replaces the text-to-call number
Your **first** Private Inbound Dispatch Number takes the place of the number you used for text-to-call, and texts to it become **pending** calls, whoever sends them. If your dispatch center pages you by text today, decide first whether its calls may wait for a dispatcher.

If they must go out at once, move them to email **before** you provision the number:

1. Have the pages sent to your department's [dispatch import email](call-import#configuring-call-import). Don't use an email intake channel: its calls always wait too.
2. Check that **Emailed calls** is set to **Dispatch immediately** in [Dispatcher Desk Settings](dispatcher-desk#email-call-mode). The other choices hold the call, and nobody is paged.
3. Send a test page and check that it reaches the right crew.
:::

## How text commands work

Members text a command to the Resgrid number their alerts come from. Resgrid recognizes them by the **mobile number on their profile**.

| Text | Result |
|---|---|
| `HELP` | The list of commands, including your department's own statuses |
| `CALLS` | The active calls |
| `C1445` | The details of call 1445 |
| `UNITS` | The unit statuses |
| `responding`, `notresponding`, `onscene`, `standingby`, or `1` to `4` | Sets the member's status. With [custom statuses](custom-statuses), use your own names without spaces, or their number in the list |
| `available`, `delayed`, `unavailable`, `committed`, `onshift`, or `S1` to `S5` | Sets the member's staffing. With custom staffing levels, use your own names |
| `SWITCH` and a department name or number | Changes the member's active department |
| `STOP` | Turns off all text messages from Resgrid |

Replying to a dispatch text to respond to the call (or to a station) sets the person's status to your department's own personnel status with the meaning **Responding** (the first by order). Without custom personnel statuses, or when none of them has that meaning, it sets the built-in *Responding to Scene* or *Responding to Station*. Give your responding status that [meaning](custom-statuses#status-meanings) so SMS replies set it.

## Texts and Calls to the Dispatcher Desk

When your department's [dispatcher desk](dispatcher-desk#texts-and-calls-to-the-desk) routes **Text messages** and **Phone calls** (Shifts → Dispatcher Desk → Dispatcher Desk Settings), the department's **text-to-call number** also takes requests from the public. (A Private Inbound Dispatch Number [works differently](#your-own-number-and-intake-channels).)

- A text from **someone who is not a member** becomes a conversation offered to a dispatcher on duty in the Dispatch app. The dispatcher replies from the same number. More texts from the same person within the conversation window (30 minutes by default) join it. With **Acknowledge texts automatically**, the texter is told a dispatcher has their message.
- A call from someone who is not a member is held for a dispatcher, who answers it from their own phone.
- **Members keep their text commands** and the voice menu, and texts from the **Inbound Dispatch Numbers** still create calls as described above.
- When no dispatcher is free, a text becomes a pending call that waits for one (optionally filled in by Enhanced AI), and a caller can leave a voicemail that becomes a pending call.

## Your Own Number and Intake Channels

Text Messaging also links to two related pages:

- **Private Inbound Dispatch Number** (*Private inbound dispatch number* box): an add-on that gives your department its own number for the public. Every text to it becomes a pending call and opens a text conversation answered from the main Resgrid number; members can call it to reach the voice menu; callers who are not members can leave a report by voice with Enhanced AI. Follow [Set up a private inbound dispatch number](../how-tos/inbound-dispatch-number) step by step. *Department numbers only receive texts; replies come from the main Resgrid number.* See [Private Inbound Dispatch Number](intake-channels/dedicated-number).
- **Manage Intake Channels**: email addresses, chat channels and signed webhooks that turn requests into pending calls, with spam screening. See [Intake Channels](intake-channels/overview).

Text-to-call creates calls that are dispatched at once; intake channels and the Private Inbound Dispatch Number always create **pending** calls for a dispatcher to review.

## Contact Verification and SMS

Outbound SMS notifications and text message delivery are gated by each user's mobile number verification status. Users whose mobile number is in the **Pending** verification state will not receive SMS dispatches, notifications, or text message delivery. Users with a **Verified** number receive them. A number that was entered before verification existed, and has not been changed since, still receives texts for now; ask those members to verify it.

If personnel report not receiving text messages, verify that their mobile number is verified on their profile page. See [Contact Method Verification](contact-verification) for details.

## Common Errors and Resolutions

| Problem | What to do |
|---|---|
| Text commands are not recognized | Check that the mobile number on the member's profile is the one they text from. Text `HELP` for the commands your department uses. |
| A text from our dispatch center does not create a call | Add its number under **Inbound Dispatch Numbers** and press **Update Text Settings**. Check the number's format and wildcards. |
| Our dispatch center's texts are pending instead of dispatched | They arrive on your Private Inbound Dispatch Number, which never dispatches by itself. Send them to the [dispatch import email](call-import) with **Emailed calls** set to **Dispatch immediately**, or dispatch them from **Pending Calls**. |
| There is no option to add a number | Department numbers come with the [Private Inbound Dispatch Number](intake-channels/dedicated-number) add-on, which needs an active paid plan. |
| Members don't receive texts | Check that the person's mobile number is **verified** on their profile. See [Contact Verification](contact-verification). |
