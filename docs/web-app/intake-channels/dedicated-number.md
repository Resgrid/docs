---
sidebar_position: 2
title: Private Inbound Dispatch Number
---

# Private Inbound Dispatch Number

The **Private Inbound Dispatch Number** add-on gives your department **its own phone numbers**, chosen by you, for the public and partner agencies to text and call. Take one number, or several, for example one for each site. Each number works like this:

- **Texts** to it become pending calls for a dispatcher to review, and open a [text conversation](#text-conversations) with the texter that Enhanced AI or a dispatcher carries on.
- **Phone calls** from people who are not members go through [voice intake](#voice-intake): spoken questions whose answers become a pending call (needs Enhanced AI).
- **Members** who call the number reach the usual voice menu.
- **Inbound only.** The number receives texts and calls. Every reply comes from the main Resgrid number, so your department needs no text-message registration of its own.

| Billing provider | Number availability |
|---|---|
| Stripe | US and Canadian numbers. |
| Paddle | A number in your department's country, where available. |

Check the [current list price](https://resgrid.com/features/private-inbound-dispatch-number) for your region. The amount shown before you confirm checkout applies to that purchase. If your department already subscribes, open **Manage the add-on** to check its paid-through date and current period payment when available. Existing uninterrupted renewals keep their contracted price.

The add-on is billed monthly **per number**, even on an annual plan, and needs an **active paid entity plan**. Like every other intake, it never dispatches anyone by itself: a dispatcher reviews and sends each call.

![Private Inbound Dispatch Number page: the add-on with the number of numbers paid for, and the table of numbers with their text and phone channels](/img/web-app/intake-channels/dedicated-number.png)

:::tip Setting it up for the first time?
Follow [Set up a private inbound dispatch number and intake channels](../../how-tos/inbound-dispatch-number). This page is the full reference.
:::

## Multilingual intake preview

[Multilingual Dispatch Intake](https://resgrid.com/features/multilingual-dispatch-intake) is planned for hosted Resgrid. It will prefer a dispatcher who can listen and speak the caller's language on eligible voice lines, or read and write the language for texts. If a colleague with the requested language becomes available during an active report, the assigned dispatcher will be able to request a handoff.

Optional translation will require both this add-on and Enhanced AI. It will be off by default. Deepgram will provide speech recognition. Microsoft Azure will translate text and generate speech. This assistance can be unavailable or inaccurate. Follow your site emergency procedure for any immediate threat to life or property.

See the [multilingual dispatch intake guide](multilingual-dispatch-intake) for availability, language routing, location requests and recommended site drills.

## Where to find it

- **Department menu → Call Settings**, then the **Private Inbound Dispatch Number** tab (department admins), once it is offered to your department.
- The **Private inbound dispatch number** box on **Department menu → Text Messaging**, with **Manage private inbound dispatch number**, whatever the menu shows.
- The add-on's card on **Subscription and Billing**, which opens the add-on's billing page.

## Buying and lifecycle

### Buying the add-on

The **Add-on** box at the top of the page says where your department stands:

| The page says | What to do |
|---|---|
| *Your department holds the Private Inbound Dispatch Number add-on.* | Choose a number (below). **Manage the add-on** opens its billing page. |
| *Buy the Private Inbound Dispatch Number add-on to choose and provision a number.* | The price is shown with **Buy Private Inbound Dispatch Number**. Checkout runs on Stripe or Paddle and brings you back to this page. Only the department's **managing member** can buy (*Only your department's managing member can buy or cancel add-ons.*). |
| *The Private Inbound Dispatch Number add-on is available with an active entity plan.* | Change your plan first: **View plans** opens the Subscription page. |
| *The Private Inbound Dispatch Number add-on is not available for your department yet.* | It has not been offered to your department yet. |

![Add-on box with the price, Numbers to pay for and the Buy Private Inbound Dispatch Number button](/img/web-app/intake-channels/number-buy.png)

### Choosing a number

Once the add-on is active, **Choose a number** searches the phone carrier:

| Filter | Use it for |
|---|---|
| **Country** | Only the countries offered to your department. |
| **Area code** | United States and Canada. Up to 6 digits. |
| **Contains** | 2 to 10 digits the number should include; `*` matches any digit. |
| **City** | Numbers in one city, in any country. |
| **State / province**, **Postal code** | Narrow to a place (United States and Canada). |
| **Near the department's address**, **Within** 10 to 250 miles (25 by default) | Numbers close to your department (United States and Canada). Uses your map center, or the department's address when none is set. |

![Choose a number: search filters and a list of numbers with their city, state and postal code](/img/web-app/intake-channels/number-search.png)

Up to 20 results list each **Number**, its **Number type** (*Local number* or *Mobile number*), **City**, **State / province** and **Postal code**. Every result can receive both texts and calls. **Provision** asks *Provision +1… as your department's number?*; the purchase takes a moment (*Refresh this page in a minute.*), then *… is now your department's number.* If the carrier cannot provide it, choose another.

You can hold **as many numbers as the add-on pays for**. When you hold them all, the search is hidden until the managing member [adds more](#how-many-numbers).

Your **first** number replaces the one your department used for [text-to-call](../text-messaging), and texts to it always become pending calls. Numbers you add later don't change that: the number you have held longest stays the main one.

### How many numbers you pay for {#how-many-numbers}

The managing member chooses how many numbers to buy at checkout (**Numbers to pay for**), and can change it later on this page. The page shows the price per number and *Your department holds 2 of the 3 numbers its add-on pays for.*

| Change | What happens |
|---|---|
| **More numbers** | Charged now for the rest of the billing period, then monthly. You can choose the new numbers straight away. |
| **Fewer numbers** | Takes effect on the next billing date, and nothing is refunded. Until then the page says *From* (date) *the add-on pays for* (count) *numbers.*, and you can change it back. |

If you hold more numbers than you pay for after that date, the **newest** ones are no longer covered. They follow the same steps as [a number whose payment stopped](#if-payment-stops). To choose which number goes, release it yourself before the billing date.

The quantity can't be changed while the subscription is set to end.

<a id="your-number"></a>

### Your numbers and their channels {#your-numbers}

**Your numbers and their intake channels** lists every number your department holds:

![Your numbers and their intake channels: three numbers in service, each with its own text channel and phone channel](/img/web-app/intake-channels/number-list.png)

| Column | What it shows |
|---|---|
| **Number** | The number. |
| **Status** | *In service*, *On hold* or *Being set up*. |
| **Text channel** | The [text message channel](overview#channel-types) that uses the number, with its description, linked to its settings. *Off* is shown when the channel is turned off. |
| **Phone channel** | The phone call channel that uses the number, the same way. |

Where a number has no channel of a type, **Set up a channel** opens a new one. Each number feeds **at most one text channel and one phone channel**.

### Settings of each number

Each number has its own box:

![One number's box: switches for texts, voice reports and recording](/img/web-app/intake-channels/number-intake-switches.png)

| Setting | What it does |
|---|---|
| **Create pending calls from texts** | Texts sent to this number become pending calls (and [text conversations](#text-conversations)). The number only receives texts; any reply comes from the main Resgrid number. |
| **Take incident reports by voice** | Callers who are not members answer guided questions and a pending call is created ([Voice intake](#voice-intake)). Needs the Enhanced AI add-on with AI voice intake; without it the page says *AI voice intake is not available for your department yet. This setting takes effect once it is.* |
| **Record voice intake calls** | Off by default. Callers are told the call is recorded and must press 1 to accept; the recording is added to the pending call as a file when the call ends ([Call recording](#call-recording)). Call recording and consent laws differ by country and state: check what applies where you operate before turning it on. |

Press **Save** in that number's box. A new number starts with texts on, voice off and recording off. It has its own [intake channels](overview#channel-types) (*Dispatch number SMS +1…*, *Dispatch number voice +1…*) on **Intake Channels**, where you can set its default priority and call type and its **Allowed senders**. **Processing** is only the SMS channel's to choose: it starts on **Call template**, and **Enhanced AI** lets Enhanced AI read the texts and talk with texters. The voice channel always uses Enhanced AI, which is what takes the caller through the questions. Give both channels a name your dispatchers will recognize, such as *Public report line*: it shows on every call.

![Edit Channel page for the number's voice channel](/img/web-app/intake-channels/edit-voice-channel.png)

**Release the number** returns that number to the carrier at once; your other numbers keep working. You keep paying for the same quantity until the managing member lowers it, so you can choose another number in its place. Texts and calls stop and the number **cannot be recovered**: tick *I understand the number cannot be recovered* and press **Release number**.

### If payment stops

A number is held while your department pays for it **and** keeps an active paid plan. Cancelling the plan also cancels paid add-ons. When payment stops (the add-on or plan is cancelled or unpaid):

1. **The same day:** the department's administrators are warned (in-app notification and email, push when enabled), and the page shows *Payment for this number has stopped*, with the dates below.
2. **After 3 days** (a grace period for renewal invoices and card retries): texts and calls to the number stop. The number's status changes to *On hold*. Texters get a short note from the main Resgrid number, and callers hear *This number is no longer in service for the department.*
3. **15, 5 and 1 days before release:** the administrators are warned again. The page lists which warnings were sent.
4. **30 days after payment stopped:** the number is released to the carrier.

![A number on hold: when payment stopped, when texts and calls stopped and when the number is released](/img/web-app/intake-channels/number-on-hold.png)

Paying again before the release keeps the number (when you hold too many, pay for more numbers, or release another one): **Put the number back in service** on the page brings it back. **Release it now** releases a held number straight away.

### Audit log

Provisioning, changing, holding, returning to service and releasing a number are recorded in the [audit log](../security-permissions#audit-logs), and so is every intake channel that is created, changed, turned on or off, or deleted. Each entry has who did it and the values before and after. Changes Resgrid makes by itself, such as putting an unpaid number on hold, are recorded too.

### The other tabs

The managing member also sees tabs for languages and recordings. They matter only if you use [multilingual intake](multilingual-dispatch-intake) or guided voice. A department has one guided voice profile, for one of its numbers:

| Tab | For |
|---|---|
| **Languages and intake** | Approving language processing. |
| **Guided voice profile**, **Recognition glossary** | The questions callers hear, and local words to recognize. Shown when the number takes calls. |
| **Reporter site directory** | Posted site codes, entrances and meeting points. |
| **Language approval delegates** | Administrators who may approve in the managing member's place. |
| **Private dispatch usage** | Report counts and language processing units. |
| **Language processing history** | Who approved or withdrew what. |
| **Carrier recording recovery** | Recordings that could not be added to a call by themselves. |

### Monthly limits

The limits are for the whole department, however many numbers it holds.

The monthly SMS fair-use alert counts **2,000 inbound texts that create calls**. The department is alerted when it goes over the allowance. Texts can still create calls. The monthly guided voice allowance is **100 starts**. When the allowance is exhausted, eligible hosted lines use the configured staffed route. Legacy voice intake may direct callers to text.

## Text conversations

When someone texts your number:

1. **A pending call is created** straight away, and a **text conversation** opens with the texter (one open conversation per texter).
2. **The welcome** is sent from the main Resgrid number: (department name)*: You texted the dispatch number for* (department name)*. We'll continue on this number — reply here. If this is a life-threatening emergency, call 911.* When nobody automated will answer, it adds *A dispatcher will reply here.* The welcome takes the place of the channel's **Reply to the sender** receipt.
3. **The texter replies to the main Resgrid number.** For up to 24 hours after the last message, the reply can be matched to an open conversation. If the main number cannot tell which incident a reply belongs to, it can ask the texter to contact the intended private number. Where recovery codes are enabled, the texter can send the code to that number within 24 hours from the same phone. This creates a separate pending report with the original text. Ordinary follow-up texts to a private number can join an open conversation. Where separate SMS reports are enabled, a text beginning `NEW:` or `NUEVO:` creates a separate pending report with that original message. Participating sites can also give that report its own conversation. Use the `THREAD` reference shown in the reply and add your message after it. Use the reference for the report you want to update. A reply without a reference can require recovery when there is more than one possible report. Reply `STOP` on its own to stop texts.
4. **Who answers:**

| Who | When |
|---|---|
| **Enhanced AI** (*The AI assistant is asking the texter questions*) | The SMS channel's **Processing** is **Enhanced AI** and your department has AI intake. It asks one question per text, at most 8, then says *dispatch has your information. A dispatcher may text you here.* It never promises a response or an arrival time. |
| **Nobody yet** (*Waiting for a dispatcher to reply*) | Call template processing, no Enhanced AI, or the AI has finished its questions. |
| **A dispatcher** (*Connected with* the dispatcher's name) | A dispatcher takes the conversation, on the call's page or on the [dispatcher desk](../dispatcher-desk#texts-and-calls-to-the-desk). The texter gets *You are now connected with* (first name)*. Please describe the situation you are having and your location.* and Enhanced AI goes quiet. |

5. **It ends** when a dispatcher ends it, the texter texts **STOP** (they are opted out and nothing more can be sent), the call is closed, or nobody writes for 4 hours. The pending call stays.

Ordinary conversation messages are added to the call’s notes. An enabled legacy Enhanced AI SMS assistant can use those messages to fill call details. When a texter explicitly declares a language on an eligible hosted private line, their message follows the human language-routing path. Approved translated replies and their delivery evidence are available through restricted review.

### On the call's page

**View Call** and **Update Call** show a **Text conversation** panel on calls that have one:

- the state (**Open** or **Ended**, with the reason: *The texter opted out*, *No messages for a while*, *The call was closed*), who is answering, and the texter's number;
- every message, labeled **Caller**, **AI assistant**, **Automatic message** or **Dispatcher**, with **Sending**, **Sent** or **Not delivered**;
- **Take conversation** connects you (*Another dispatcher is connected to this conversation. Take it over?* when someone else has it); **Release** hands it back; **End** closes it (*End this text conversation? The call stays open.*), with **Tell the texter** to send a closing text;
- a send box (*Text the caller…*, up to 640 characters; *Enter sends, Shift+Enter adds a line.*). *Texts go to the caller from the Resgrid number, not from the department's number.*

The panel works with or without the dispatcher desk; taking or releasing a conversation here also moves it on the desk.

![View Call Text conversation panel: the texter's messages, the automatic welcome, a dispatcher reply marked Sent and the Take conversation, Release and End buttons](/img/web-app/intake-channels/view-call-text-thread.png)

The pending call itself shows where it came from:

![View Call for a pending call that came in by text, with the Pending and via banners and the text conversation](/img/web-app/intake-channels/pending-call-from-text.png)

### On the dispatcher desk

With the [dispatcher desk](../dispatcher-desk) routing **Text messages**, each new conversation is offered to an on-duty dispatcher as a **Text message** item linked to its pending call. The dispatcher works it in the Dispatch app: **Accept** connects them, the reply box texts the texter, **Return to queue** hands it back, and **Complete** ends it with **Tell the texter** on or off. See [Dispatch app → Dispatcher desk](../../apps/dispatch#dispatcher-desk).

## Voice intake

When **Take incident reports by voice** is on and your department has AI voice intake:

1. **Members** who call the number reach the usual voice menu.
2. **Everyone else** first hears *Thank you for calling. To leave a request for the dispatcher, press 1 now.* Callers who do not press 1 within 8 seconds hear *We did not hear a request. Please call back or text this number.* and the call ends.
3. After pressing 1, the caller hears *This automated line records your request, and a dispatcher will review it. If this is a life-threatening emergency, hang up and dial 911.* and answers four questions:
   - *Please tell us the emergency or request, then pause.*
   - *Please say the address or location, including the city.*
   - *Please say your name.*
   - *Please say or key in the best number to call you back on, then press pound. To use the number you are calling from, press star.*
4. Each question is asked again if nothing usable was heard. The caller hears *Your request has been recorded and a dispatcher will review it.*
5. A **pending call** is created from the answers, and Enhanced AI fills in the call's type, priority and address for a dispatcher to review.

When voice intake is off or not available, or the monthly voice limit is used up, callers who are not members hear *This line takes text messages. Please text this number.* Blocked callers hear *This line cannot take your call.*

### Who answers a phone call to this number {#who-answers}

| Caller | What they get |
|---|---|
| A **member** calling from the verified mobile or home number on their profile | The voice menu |
| **Anyone else**, with voice intake on | The recorded questions, then a pending call |
| **Anyone else**, with voice intake off or its monthly allowance used up | *This line takes text messages. Please text this number.* |
| A **blocked** sender | *This line cannot take your call.* |

**Calls to this number are not held for a dispatcher** unless Resgrid has enabled private desk voice on your server. Where it is enabled, tick **Route public callers to the dispatcher** and enter a **Staffed alternate number** in the desk settings ([Private number voice](../dispatcher-desk#private-number-voice)). Post a staffed phone number for people who must speak to somebody now.

### Call recording

With **Record voice intake calls** on, the press-1 step becomes the caller's consent to the recording:

1. Callers who are not members hear *This is an emergency dispatch number for* (department name)*, and this conversation will be recorded. To accept and proceed, press 1 now.* This happens even where the press-1 step is otherwise turned off.
2. **Recording starts only after the caller presses 1.** A caller who does not press 1 is not recorded and leaves no request.
3. The guided questions continue as usual. The recording covers both sides of the call: the questions and the caller's answers.
4. **When the call ends**, the recording is added to the pending call as a file, *Caller recording (2:41)* (`caller-recording-<date>-<time>Z.mp3`), listed with the call's other files. Departments with Advanced Data Protection store it protected, like any other call file.
5. If the caller hangs up before the pending call is created, the recording is not kept.

The file usually appears within a few seconds of the hang-up. If it can't be added straight away, Resgrid retries every 15 minutes. Once the file is on the call, the carrier's copy is deleted, so the call file is the only copy. Members who call the number (the voice menu) and calls to the department's text-to-call number are never recorded.

Calls to your **department's text-to-call number** are different: with the dispatcher desk taking **Phone calls**, a dispatcher answers them live ([Dispatcher desk → Phone calls](../dispatcher-desk#phone-calls)).

## Spam screening

The number is public, so it gets [spam screening](overview#spam-screening):

- **Dismiss as spam** on a pending call from the number cancels it, ends its conversation without texting the sender, and blocks the sender's number (texts and calls) for 30 days.
- **Press 1** keeps robocalls out of voice intake and off your monthly limit.
- **3 calls an hour** per sender: more texts from the same number are added as notes to their open call.
- Texts from **short codes** and **alphanumeric senders** are refused.
- **Enhanced AI** labels likely spam *Enhanced AI: likely not an incident*, and the dispatcher desk never offers a labeled call (it waits for a dispatcher to take it).

## Setup examples

| Organization | How to set it up |
|---|---|
| **Volunteer fire** | A local number for non-emergency texts (burn permits, smoke reports). Texts on, voice off; SMS channel on **Call template**; the duty officer takes conversations from the call's page. |
| **Multi-agency dispatch center** | One number for partner agencies and the public's non-emergency texts; SMS channel on **Enhanced AI** so the assistant collects the location before a dispatcher connects; the [dispatcher desk](../dispatcher-desk) offers every conversation to the dispatchers on duty. |
| **Campus security** | A number printed on parking permits and residence hall doors for students to text; **Allowed senders** blank; dispatchers on the desk answer; dismiss pranks as spam. |
| **Emergency management** | A number for residents to report damage after a storm; texts and voice intake on, so callers without a smartphone can leave a report by voice; Enhanced AI fills in the addresses. |
| **Search and rescue** | A number for overdue-hiker reports from families and trailhead signs; voice intake on; the on-call coordinator takes the conversation. |

## Technical reference

| Item | Value |
|---|---|
| Pages | `DedicatedNumberController` (policy `Department_Update`): `GET /User/DedicatedNumber/Index` (search: `country`, `areaCode`, `contains`, `region`, `city`, `postalCode`, near the department), `POST Provision` (`phoneNumber`), `POST UpdateIntake` (`departmentPhoneNumberId`, `smsIntakeEnabled`, `voiceIntakeEnabled`, `voiceRecordingEnabled`), `POST Release` (`departmentPhoneNumberId`, `confirmRelease`), `POST Reactivate` (`departmentPhoneNumberId`). `DedicatedNumberBillingController` (`Index`, `Checkout` with `quantity` and `returnTo` 0 billing page / 1 number page, `ChangeQuantity` with `quantity` and `expectedQuantity`; managing member only). `IntakeConversationsController`: `GET Thread?callId=` (`Call_View`), `POST Connect` (`conversationId`, `takeOver`), `Send`, `Release`, `Close` (`reason`, `notify`) (`Call_Update`) |
| Strings | `Resgrid.Localization.Areas.User.Department.DedicatedNumber`, `.Dispatch.IntakeConversation`, add-on card in `.Addons.Addons`. The product name stays *Private Inbound Dispatch Number* in English in every language; code identifiers keep *DedicatedNumber* |
| Add-on | `PlanAddonTypes.DedicatedNumber` = 7 (PlanAddons row `3b1c7f0e-5d2a-4c86-9a4e-7f2d1e6b8c40`). `DedicatedNumberAddonConfig`: `StripeMonthlyAmount` 15 (USD), `PaddleMonthlyAmount` 20 (EUR), `StripeCountries` `US,CA`, `PaddleCountries` (operator-configured, each needs a Twilio regulatory bundle in `RegulatoryBundles`), `MonthlyVoiceIntakeLimit` 100, `MonthlySmsIntakeLimit` 2000, `LapseDelayHours` 72, `ReleaseGraceDays` 30, `ReleaseWarningDays` `15,5,1`, `ProvisioningTimeoutMinutes` 30, `MaximumNumbers` 50. The amounts are per number. Needs an active paid entity plan; cancelling the entity plan cancels paid add-ons |
| Storage | M0323 `DepartmentPhoneNumbers` (`DepartmentPhoneNumberStatuses`), `DedicatedNumberBillingAccounts`; M0515 drops the one-number-per-department index and adds `DedicatedNumberBillingAccounts.CheckoutQuantity` and `ScheduledQuantity`; M0325 `DepartmentPhoneNumbers.ReleaseWarningsSent` (flags 1 stopped, 2/4/8 the warning stages), `LastReleaseWarningOn`, `IntakeConversations`, `IntakeConversationMessages` (delivery log only; message text lives in call notes) |
| Conversations | `IntakeConfig.ConversationsEnabled` true, `EmergencyNumber` `911`, `ConversationReplyWindowHours` 24, `ConversationIdleCloseMinutes` 240, `ConversationMaxAssistantTurns` 8, `ConversationMaxOutboundLength` 640. Replies go from `NumberProviderConfig.TwilioResgridNumber`. `IntakeConversationStates` 1 Open, 2 Closed; `IntakeConversationHandlers` 1 Assistant, 2 Unassisted, 3 Dispatcher; `IntakeConversationAuthors` 1–4; `IntakeConversationMessageStatuses` 1–4. Realtime `EventingTypes` 21 `IntakeConversationUpdated` (hub `intakeConversationUpdated(callId, {conversationId, state, handler})`). Desk seam `IIntakeConversationRouter` (`DispatcherIntakeConversationRouter`) |
| Voice | `VoiceIntakeSteps` 0 Greeting, 1 Nature, 2 Location, 3 CallerName, 4 Callback, 5 Completed, 6 Abandoned; prompts in `TwilioVoicePromptCatalog` (Piper TTS); speech via Twilio `<Gather input="speech">` (`VoiceSpeechModel` `phone_call`, `VoiceMaxRetries` 2); gate `api/Twilio/VoiceIntakeGate` (`VoiceGateEnabled`, `VoiceGateTimeoutSeconds` 8); sessions kept 48 h. Flag `Ai.VoiceIntake` |
| Call recording | M0332 `DepartmentPhoneNumbers.VoiceRecordingEnabled` (default off) and `VoiceIntakeSessions.Recording*`. The gate's action carries `rec=1` when its prompt announced the recording; after "1" the recording is started with the Twilio REST API (`Calls/{CallSid}/Recordings`, both tracks, mono, silence trimmed). Status callback `POST api/Twilio/VoiceIntakeRecording` (`completed` attaches, `absent` keeps nothing) saves the MP3 as `CallAttachmentTypes.File` with the call's reporting user. `VoiceIntakeRecordingStates` 0 None, 1 Requested, 2 Completed, 3 Attached, 4 Discarded, 5 Failed. `IntakeConfig.VoiceRecordingEnabled` true (host switch), `VoiceRecordingStartTimeoutSeconds` 4, `VoiceRecordingWaitMinutes` 30, `VoiceRecordingMaxAttempts` 5, `VoiceRecordingMaxBytes` 20 MB, `VoiceRecordingDeleteCarrierCopy` true (a Failed recording's carrier copy is deleted with the session after 48 h) |
| v4 API | `api/v4/IntakeConversations`: `GET GetForCall?callId=` (`Call_View`; the texter's number is masked without `Call_Update`), `POST Connect {ConversationId, TakeOver?}`, `POST Send {ConversationId, Text}`, `POST Release {ConversationId}`, `POST Close {ConversationId, Reason?, Notify?}` (`Call_Update`). `POST api/v4/IntakeScreening/DismissAsSpam` |
| Worker | 80 `IntakeMaintenance`: call recordings (attach retries, discards, carrier copy deletes), idle conversation close, lapse (after 72 h) and release (after 30 days) with the admin warnings, provisioning timeouts, purges |
| Audit | `DedicatedNumberProvisioned`, `DedicatedNumberUpdated`, `DedicatedNumberReleased` |
| Flags | `Intake.DedicatedNumber` (menu entry, add-on card and checkout), `Intake.Channels`, `Ai.Intake`, `Ai.VoiceIntake` |
| Admin Assist | Links here (`/web-app/intake-channels/dedicated-number/`, `#voice-intake`) |
