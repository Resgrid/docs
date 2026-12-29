---
sidebar_position: 42
---

# Call Import

Call Import creates calls in Resgrid from dispatch emails. Your county or regional dispatch center, CAD system, paging service or alerting platform sends its dispatch email to your department's **dispatch import email** address. Resgrid reads each email with the format you choose, creates a call and dispatches it, the same as a call entered by hand. Calls can also come in by text message, set up separately under [Text messaging](text-messaging).

<AcademyVideo id="05-calls" />

## Why Call Import Matters

Many departments receive dispatch alerts from a county or regional dispatch center via email or pager. Without Call Import, someone would need to enter each call into Resgrid by hand. With it, dispatches flow into Resgrid on their own and trigger notifications, mapping and every other call feature with no manual step.

## Scope

Call Import settings are department-wide. Every email sent to the department's dispatch import email becomes a call for the whole department. Groups and stations can also have their own dispatch addresses; see [Group dispatch addresses](#group-dispatch-addresses).

## How It Works

1. Your department has a **dispatch import email** address, shown at the top of **Call Settings**.
2. Your CAD, paging system or a mail rule sends or forwards dispatch emails to that address. Resgrid does not sign in to or check any other mailbox, so the email has to be sent to this address.
3. Resgrid reads the email with the **Email Type** selected on Call Settings (**Generic** until you choose one).
4. A new call is created from the parsed details (name, nature, address and so on). An address without coordinates is looked up on the map. An `.mp3` or `.amr` attachment is kept as the call's dispatch audio.
5. The call is dispatched to everyone in the department, and members with call notifications on are alerted. If your department set [emailed calls](#emailed-calls-dispatch-now-or-hold-for-a-dispatcher) to be held, it is saved as a pending call for a dispatcher instead.
6. A few email types recognise a follow-up email about a call that is still open and update that call instead of creating another. See [Email types](#email-types).

An email the selected type cannot read creates no call, and the sender is not told. You can see these emails and test them: [Emails that did not become a call](#dropped-emails). If a call has no nature or name after parsing, Resgrid uses the email's subject or body so the dispatch is not lost.

## Configuring Call Import

Navigate to **Department → Call Settings** (`/User/Department/CallSettings`). Only department administrators can open it.

![Call import settings](/img/web-app/department/call-settings.png)

| Setting | What it does |
|---|---|
| **Dispatch Import Email** | Your department's all-call address. Give it to your dispatch center or set your CAD or mail server to send dispatch emails to it. It cannot be changed on this page. |
| **Prune (Auto Close) Calls** | Closes imported calls automatically after the time below. See [Auto-close imported calls](#auto-close-imported-calls). |
| **Minutes to keep call open** | How long an imported call stays open before it is closed, 0 to 10080 minutes (7 days). Only used when **Prune** is ticked. |
| **Email Type** | The format of the emails you receive. Pick the one matching your dispatch center's email. See [Email types](#email-types). |
| **Call Numbering** | How every new call is numbered, imported or not. See [Call numbering](department-settings#call-numbering). |

Press **Update** to save. Saving keeps any other call settings you are not changing.

### Email types

Each type reads a specific email layout. Choose the one that matches what your dispatch center sends; if none does, try **Generic** first.

| Email type | What it expects | Fills in | Call ID it reads |
|---|---|---|---|
| **Generic** | Any email. | Name from the subject, nature from the body, both in the notes. Attached dispatch audio. | None: use a label or pattern |
| **Generic with AI enrichment** | Any email (only offered when your department has Enhanced AI). | The same call as Generic, then queued for AI enrichment. See [below](#generic-with-ai-enrichment). | None: use a label or pattern |
| **Labeled fields** | A body of `Label: value` lines in your CAD's own words. See [Labeled fields](#labeled-fields). | Whatever you map: call ID, name, nature, address and city, cross streets, coordinates, type, priority, units, notes. | The **Call ID** label |
| **Resgrid** | A body of seven fields separated by `\|`. See [Resgrid format](#resgrid-format). | Incident number, type, priority, address, map page, nature, notes. | Incident number |
| **Generic Page** | A subject containing `page`. | Name from the subject, nature from the subject and body. | None |
| **Connect** | The body's first two lines. | Name from the subject, nature from the first lines. | None |
| **Four Part Pipe** | A body of `\|`-separated parts, with `[LONGLAT:..]` coordinates in the third. | Name, coordinates, nature. | None |
| **Active911** | A body of `KEY: value` lines (`CALL`, `ADDR1`, `ID`, `MAP`, `NARR` …; any case) with a `CALL:` line, under any subject; or any email whose subject contains `active`. Plain-text or HTML. A subject that says the call is closed, cancelled or cleared never creates a call. | Name, address, incident number, coordinates, nature. | `ID` line (built-in updates) |
| **R&R** | A plain-text body with `Address:`, `Call Type:` and `Incident Numbers:` lines. | Name, address, type, priority (matched by name), incident number. | Incident number (built-in updates) |
| **OttawaCounty** | A subject containing `active` and a plain-text body with `CFS#`, `Address`, `CallType` and `Details` lines. | CFS number, address, type (when it matches one of your call types), nature. | CFS number |
| **OttawaKingstonToronto** | A plain-text, one-line-space-separated page with an `ALPHA 512` marker. | Incident number, name, nature. | Incident number (built-in updates) |
| **Parkland Cty** | A subject containing `Parkland County Incident` or `Incident Message`, with `Type:` and `Location:` lines. | Name, address, coordinates. | None |
| **Parkland Cty2** | As Parkland Cty, plus a `Date:` line and a priority letter (E, D, C, B, O or A). | Name, address, coordinates, logged time, priority. Also dispatches every unit. | Name and call time (built-in updates) |
| **CAL FIRE ECC** | A `;`-separated body starting with `Inc#`. | Incident number, type, address, coordinates, name, nature. | Incident number |
| **CAL FIRE SCU** | A `;`-separated body with `Inc#`, `?q=` coordinates and `Map:` lines. Close notices are ignored. | Type, address, incident number, coordinates, map page, nature. | Incident number |
| **Brockport** | `B:`, `L:`, `T:` and `X:` sections. | Incident number, address, type, name, nature. | Incident number |
| **Hancock Cty** | A `,`-separated body: `(code), type, address or coordinates, // nature`. | Incident number, type, address, coordinates, nature. | Incident number |
| **Carencro** | A subject containing `300` and `ALERT`. | Name from the subject, nature from the subject and body. | None |
| **Grand Blanc** | A subject containing `Page Received`. | Name from the subject, nature from the subject and body. | None |
| **Union Fire** | A subject containing `Perform Page`, with the address on the body's second and third lines. | Name, address, nature. | None |
| **Lowestoft** | A `,`-separated body: priority, nature, place, then any instructions, such as `3, Persons in water, Southwold, Muster at CRE`. | Priority (one of your priorities by name or number, else your default), nature, address (`, United Kingdom` is added when missing). | None |
| **Spotted Dog** | Any email with a subject. | Address from the subject, nature from the body. | None |
| **PortJervis** | Any email. A `La = … Lo = …` line becomes the call's coordinates. | Nature, coordinates. | None |
| **Yellowhead** | A `/`-separated body: name in the third part, address in the fourth. | Name, address. | None |

"Call ID it reads" is what [Updates from your CAD](#updates-from-your-cad) uses to recognise a later email about the same call. For a type that reads none, give the label your CAD writes in front of its call ID instead. "Built-in updates" means the type already updated open calls before that page existed: until you save the page, a later email for an open call replaces its notes and changes nothing else.

**Priority when the email names none.** A call gets your department's default call priority. With custom call priorities and none marked as the default, it gets your priority whose **Meaning** is *High* (see [Types](types-configuration#classes-and-meanings)); with neither, it gets the built-in High priority. Text message and voice imports use the same rule.

:::tip Choosing a Format
If your dispatch provider is not listed, try **Generic** first: it accepts any email. If you control the email your system sends, use the **Resgrid** format for the most complete calls. If neither produces usable calls, contact Resgrid support to request a format for your dispatch system.
:::

### Resgrid format

Use this format when you can control the email your CAD or alerting system sends. The body is seven values separated by the pipe (`|`) character:

```
ID | TYPE | PRIORITY | ADDRESS | MAPPAGE | NATURE | NOTES
```

| Value | Meaning |
|---|---|
| **ID** | The incident number from your CAD. Can be empty or `0000`. |
| **TYPE** | The incident type, such as `MEDICAL` or `FIRE`. When it matches one of your [call types](types-configuration), case aside, the call is tagged with that type; other text is kept as sent. Can be empty. |
| **PRIORITY** | With custom call priorities, the priority's name, such as `Structure Fire` (case does not matter). With the built-in priorities, the name or number: Low = 0, Medium = 1, High = 2, Emergency = 3. Anything else uses your department's default priority. Can be empty. |
| **ADDRESS** | The full address (street, city, state, zip). Required. |
| **MAPPAGE** | Your map book page. Can be empty. |
| **NATURE** | Why the call exists, such as `Fully involved 2 story residential structure`. Required. |
| **NOTES** | Anything else. Can be empty. |

Leave a value empty with a space between the pipes:

```
| MEDICAL | 3 | 155 Main St. Carson City, NV 89701 |  | 55 Y/O Male, Chest Pain, Diaphoretic, Conscious and abnormal breathing |
```

If fewer than six values arrive, the call is still created from the whole body, with a warning in its notes. Every Resgrid-format email creates a new call.

### Generic with AI enrichment

Departments with the Enhanced AI add-on see this extra type and an **AI Dispatch settings** link under the list. The call is created exactly as with **Generic**, so dispatch is never delayed. The new call is then queued for AI enrichment, which can fill in details from the email according to your AI Dispatch settings. Follow-up emails are not enriched. A department that loses Enhanced AI keeps importing, because the call is built the same way as Generic.

### Labeled fields

For CAD emails made of `Label: value` lines that no other type reads, choose **Labeled fields** and enter your CAD's labels on **Department → Call Settings → Updates from your CAD** (separate alternatives with `|`, for example `Address|Location`). A value runs to the end of its line, or to the next known label on the same line, so `Call ID: 26-1234   Type: Structure Fire` reads both. Call types and priorities are matched to yours by name, units by unit name (unknown units are skipped), and a `City` value is added to the address. Fields with no label fall back to Generic: the subject becomes the name and the body the nature. Use **Test with an email** on the same page to see what Resgrid reads before you switch.

### Auto-close imported calls

With **Prune (Auto Close) Calls** ticked, an open call that came in by email, text message or audio import is closed once it has been open longer than **Minutes to keep call open**. Calls entered by hand are never closed this way.

- The check runs every hour, so a call can stay open up to an hour past its time.
- The closed call gets the note *Call automatically closed by the system.* and is recorded as closed by the department's managing user.
- Leave **Prune** unticked if your members close imported calls themselves.

## Updates from your CAD

A CAD often sends a second email for the same call: a corrected address, an upgrade, more units, a close. With **Department → Call Settings → Updates from your CAD** on, Resgrid recognises the call by the CAD's call ID and updates the call it already made instead of creating a second one and paging everyone again.

| Setting | What it does |
|---|---|
| **Read the call ID** | From the email type (see the table above), after a label such as `Call ID:`, or with a pattern (a regular expression with one capture group). |
| **What an update may change** | Address and map location, priority, call type and call name: **Update** or **Note only**. Nature and notes: **Replace**, **Add to the end** or **Note only**. Note only keeps the call's value and writes the CAD's value in the update note. |
| **Keep changes made in Resgrid** | On by default: a field someone changed in Resgrid is not overwritten by a later CAD email; the CAD's value goes in the note. |
| **Page everyone on the call again when** | The address or priority changed (default), anything changed, every update (sent as the next alarm), or never. Units and groups an update adds are paged on their own. A pending call is never paged. |
| **Minutes a closed call still matches** | An email for a call closed within this time (60 by default) is written on that call as a note; it is not reopened. |
| **Close / cancel phrases** | Optional, one per line. An email containing one closes or cancels the call with the same ID, through the normal close rules (a call under active incident command stays open, with a note). A close email for a call Resgrid never had creates nothing. |

What else to know:

- Every update adds a **CAD update** note to the call listing what changed, and refreshes dispatch screens and the apps.
- Emails that arrive out of order are put in order by their sent time: an older email is only noted.
- Any open or pending call with the same ID in its incident number matches, including a call a dispatcher entered by hand.
- Units an update no longer lists are not removed; the note names them.
- An email with no call ID always creates a new call, as before.
- **Test with an email** on the page shows the call ID and fields Resgrid reads from a pasted email, using the page's settings, without creating anything.

## Emails that did not become a call {#dropped-emails}

The worst dispatch email is the one that disappears without a trace. **Department → Call Settings → Updates from your CAD** lists the last **25 emails from the past 14 days** that reached your dispatch address, or the address of one of your groups, but in which your email type found no call. Look here first when somebody says "the CAD sent it, but we got nothing".

![Emails that did not become a call, with the Test this email button](/img/web-app/department/cad-dropped-emails.png)

| Column | What it tells you |
|---|---|
| **Received** | When it arrived, in department time. |
| **From** | Who sent it. An unknown sender here is often spam, and nothing to repair. |
| **Subject** | Compare it with what your email type expects: several types need a word in the subject. See [Email types](#email-types). |
| **Sent to** | The department's dispatch address, or the group whose address was used. |
| **Email format** | The email type that was selected at that moment. |

### Repair a format that misses calls

1. Open **Department → Call Settings → Updates from your CAD** and scroll to **Emails that did not become a call**.
2. Click **Test this email** next to the email. Resgrid copies its subject and body into **Test with an email** and shows what your email type reads. Nothing is created and nobody is paged.

   ![Test result for an email that did not become a call](/img/web-app/department/cad-dropped-test.png)

3. If the result is *Your email format found no call in this email*, compare the email with the [email types](#email-types). Usually the CAD changed its subject or a label, or the email type was never set.
4. Change the **Email Type** in Call Settings, or adjust the labels when you use [Labeled fields](#labeled-fields), and save.
5. Click **Test this email** again. When it shows the right call ID, name and address, the next email will create a call.
6. The missed emails are not dispatched afterwards. Enter a call by hand if one is still running.

- With [Advanced Data Protection](data-protection) the body is not kept, because it can hold patient details. The row still shows that an email was missed. Paste the body from your CAD's own copy into the test.
- Of very long emails only the beginning is kept, so a test may read less than the real email had.
- An email sent to an address that does not exist is not in the list, because Resgrid cannot tell which department it was for. If an email you know was sent is missing here, compare the address with **Dispatch Import Email** letter by letter.

## Emailed calls: dispatch now or hold for a dispatcher

By default every call emailed to the dispatch import email goes out at once. To have a person check emailed calls first (pages for another district, duplicate pages, calls your members should not all be paged for), change **Emailed calls** on **Shifts → Dispatcher Desk → Dispatcher Desk Settings** ([Email call mode](dispatcher-desk#email-call-mode)):

| Choice | What an emailed call becomes |
|---|---|
| **Dispatch immediately** (default) | Sent out at once, as described above. |
| **Save as pending** | A [pending call](dispatch-calls#pending-and-scheduled-calls): numbered and saved, nobody notified until a dispatcher dispatches it. |
| **Enhanced AI into pending** | A pending call that Enhanced AI also reads, filling in the type, priority and address for the dispatcher to check. Needs Enhanced AI. |

The setting works whether or not the dispatcher desk routes work. With the desk on and **Emails (calls saved as pending)** ticked, each held call is offered to a dispatcher on duty in the Dispatch app; otherwise it waits on **Pending calls**. It applies to the department's dispatch import email only: [group dispatch addresses](#group-dispatch-addresses) still dispatch at once. A follow-up email updates a held call without sending it.

## Intake email channels

The dispatch import email is for **dispatches**: pages from a dispatch center or CAD that should become calls. For **requests** from other people (a hospital asking for a transfer, a facilities help desk, a partner agency), set up an **email intake channel** instead: a name of your own choosing at the same Resgrid domain (it must differ from the dispatch import email) whose emails always become pending calls for a dispatcher to review, read with one of these email types or by Enhanced AI, optionally limited to allowed senders and answered with a receipt. See [Intake Channels](intake-channels/overview).

| | Dispatch import email | Email intake channel |
|---|---|---|
| **Meant for** | Dispatches from your CAD or dispatch center | Requests from people and partner systems |
| **The call** | Dispatched at once, or held as pending per **Emailed calls** | Always pending |
| **Reading** | The department's **Email Type** | The channel's template or Enhanced AI |
| **Senders** | Anyone who sends to it | Anyone, or only **Allowed senders** |
| **Reply** | None | Optional receipt with the call number |

An email intake channel can also take follow-ups from a CAD: tick **Accept CAD updates** on the channel (email channels only, once [Updates from your CAD](#updates-from-your-cad) is on) and an email carrying the call ID of a call you already have updates that call instead of creating another pending call.

## Group dispatch addresses

Each group or station can have its own **dispatch email** and **message email**, set on the group (see [Groups & stations](groups-stations)):

- Email to a group's **dispatch email** creates a call dispatched only to that group and its sub-groups. It is read with the department's **Email Type**, the same way as the department address, and a follow-up email updates the open call as set in [Updates from your CAD](#updates-from-your-cad).
- Email to a group's **message email** sends a message, not a call, to that group and its sub-groups.

## Mailbox (POP3) monitoring

Resgrid does not sign in to an outside mailbox to collect dispatch emails. If your dispatch emails arrive in a mailbox you own, set a forwarding rule in that mailbox to send them to your dispatch import email. A mailbox your department configured with Resgrid in the past is kept on record but is not checked.

## Setup examples

| Department type | Email type and options | Check |
|---|---|---|
| **Volunteer fire** | The type your county's CAD uses, or **Active911** when your pages come in that layout. Dispatch at once. | Look at [Emails that did not become a call](#dropped-emails) in the first week, and after every CAD upgrade at the county. |
| **Career fire, 911 EMS** | A type that reads a call ID, with **Updates from your CAD** on, so that a corrected address updates the call instead of paging everyone twice. | Test one first dispatch, one update and one close email. |
| **Private EMS** | **Labeled fields** for request emails from hospitals and care homes. | Hold for a dispatcher, because these requests need a decision first. |
| **Security** | **Labeled fields** or **Generic** for alarm company emails, with one dispatch address per client site (a group address). | The **Sent to** column shows which site's emails are missed. |
| **Industrial ERT** | **Resgrid** format sent by the fire panel or control system, because you decide what it writes. | Send a test alarm from every panel once a quarter. |
| **Dispatch center** | One department per agency, each with the type of its own feed. | Give the duty lead access to this page: the list tells a CAD failure from a quiet night. |

## How Imported Calls Are Used

Once a call is imported, it behaves like a call entered by hand:

- It appears on the dispatch dashboard and maps.
- Notifications are sent to dispatched personnel.
- It gets the next call number from your department's [call numbering](department-settings#call-numbering).
- It can be updated, closed or deleted like any other call, and closes on its own if auto-close is on.
- It shows up in reports and logs.

## Common Errors and Resolutions

| Problem | Resolution |
|---|---|
| No calls are created | Check that the email is sent (or forwarded) to the exact dispatch import email shown on Call Settings, not to another mailbox. Then open [Emails that did not become a call](#dropped-emails): an email listed there arrived, but your **Email Type** found no call in it. If it is not listed either, it never reached Resgrid. |
| Calls are created with missing or wrong details | Select the email type that matches your dispatch emails. For an address without coordinates, check that the address is complete enough to find on the map. |
| Every page creates a new call (duplicates) | Most email types create a call for each email. If your CAD sends updates, use a type that updates an open call (Active911, R&R, OttawaKingstonToronto, Parkland Cty2), or have your CAD send only the first page. **Prune (Auto Close) Calls** closes the extra calls after the set time. |
| Imported calls stay open | Tick **Prune (Auto Close) Calls** and set **Minutes to keep call open**. Calls close within an hour after that time. |
| The priority or type is not set | For the Resgrid format, send the name of one of your call priorities and call types. A priority number (0 to 3) only works with the built-in priorities. |
