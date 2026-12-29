---
sidebar_position: 3
title: Multilingual dispatch intake
---

# Multilingual dispatch intake

Multilingual dispatch intake is a planned hosted capability for private site reporting. Availability depends on your number, deployment region and approved capabilities. For immediate threats to life or property, use your site's emergency procedure and the appropriate emergency services. Keep your staffed telephone or radio route posted where workers can see it.

The [Private Inbound Dispatch Number](dedicated-number) supports direct language matching and **Request Reporter Location** on eligible deployments. Optional processing also requires Enhanced AI. Deepgram recognizes speech. Microsoft Azure translates text and turns reviewed dispatcher replies into speech. These services can be unavailable or produce errors. Keep a dispatcher in control of incident details and routing.

## Set up the department

1. Under **Shifts → Dispatcher Desk → Dispatcher Desk Settings**, configure the private voice route and its staffed alternate. Verify coverage during shift changes.
2. If the number serves several sites, open **Private number site routing** in those settings. Assign a keypad digit and primary team to each site. A site can also have a backup team and a staffed phone number. Upload a reviewed menu recording that reads the assigned keys and tells callers to press 0 for dispatch.
3. List each dispatcher's **spoken** languages for listening and speaking, and **written** languages for reading and writing. One list can differ from the other.
4. A managing member opens **Private Inbound Dispatch Number → Languages and intake** to review and approve the applicable purposes after they become available. Processing starts off. The approval names the providers and records the notice and who acknowledged it.

![Multilingual dispatch intake settings showing language processing approvals, site directory, and voice profiles](/img/web-app/intake-channels/multilingual-settings.png)
5. For guided voice, prepare reviewed prompts, questions, keypad choices and department recognition keywords. A branch can continue to a later question, finish the report or go straight to a dispatcher. Preview the profile and review its draft before publishing it for the approved site. Restore a previous publication as a draft when it needs another review.
6. Add approved posted site codes. Keep the incident point, responder entrance and meeting point distinct. Review entries when construction access or plant routes change.

An approved voice profile can offer live captions or spoken replies on calls that go directly to a dispatcher. You can also include those features in a guided profile. The reporter chooses separately for each feature and can continue to a dispatcher without accepting either. The managing member can withdraw translation approval or delegate it to a current department administrator from the same settings page. Revoking the delegation suspends approvals issued under it. Keep the direct route and original-language reporting available. A dispatcher can also stop assistance for an individual report.

## External phone availability

Under **Shifts → Dispatcher Desk → Dispatcher Desk Settings → External phone availability**, enter the feed ID provided by the integration administrator and map each phone extension or endpoint ID to an active dispatcher. A dispatcher can have several mapped endpoints. Current ringing, active or held calls on those endpoints pause new voice offers. Text and other intake continue through the ordinary Desk rules. If the feed stops updating, the external busy status expires within 90 seconds. Clear the feed ID to disable the department’s integration.

## On Dispatcher Desk

- **Route by site.** On a shared private number the site menu plays first. Offers stay within the selected site’s teams. A dispatcher who speaks the caller’s language gets priority among those teams. Where the language score is the same, the primary team goes first. If nobody connects through the Desk, the system can try the staffed site phone and then the department alternate. A caller can press 0 for the department dispatcher.
- **Prefer a direct match.** A caller can choose a language on the reviewed voice menu. A texter on a participating number can start with `ES:` or `EN:` to declare a preference. The Desk ranks available dispatchers by the appropriate language skill. Use the original audio or text when a matching dispatcher is available. A dispatcher can set temporary skill exclusions in **Dispatcher Languages** for their current scheduled shift. Supervisors can see available and scheduled language coverage on the Team board.
- **Transfer a connected call or private SMS thread.** If a matching colleague becomes free, the Desk shows the ranked available match alongside **Request transfer** and **Keep this call** (which dismisses the notice for that item). On a connected private voice call, stay on the line until the colleague joins and the handoff is confirmed. On an accepted private SMS thread, requesting a transfer keeps the current dispatcher as owner until the invited colleague accepts, declines, or the invitation times out.
- **Keep reports separate.** Where separate SMS conversations are enabled, ask a reporter to start a new report on the private line with `NEW:` or `NUEVO:`. Follow-up messages start with the `THREAD` reference included in the messages for that report. Translation requires separate permission for each report.
- **Translate only with permission.** Follow the prompts for reporter and dispatcher permission. For text replies, review the exact outbound SMS before sending; the preview shows the recipient, channel, GSM-7/UCS-2 SMS segment estimate, and deterministic conflict warnings (altered or dropped numbers, equipment/unit/gate identifiers, negation polarity reversals, or missing department glossary terms). Manual phrases fill the ordinary reply draft for the dispatcher to review and send. For captions (capped at 30 minutes by default, with live assistance consent expiring after 60 minutes), treat provisional text as incomplete and check identifiers, incident types and locations with the reporter. For spoken replies, review the translation and press **Speak**. If playback is uncertain, continue by voice and confirm what the reporter heard.
- **Request Reporter Location.** Send the short-lived link only after confirming permission. The reporter can share a fix, type a landmark or site code, supply a separate incident point or decline. Check timestamp, accuracy and relevance before accepting. Verify gateways and meeting points separately. The Desk can compare the received points and position uncertainty without sending the coordinates to a map provider. Apply an incident point only when it describes where help is needed and there is no confirmed authoritative location.
- **Continue in the original language during an outage.** Use the dispatcher, staffed alternate and existing reporting controls. Do not wait for translation or assume a queued report or accepted SMS reached its recipient.

## Review evidence

On an eligible call in Core, authorized reviewers can see original and translated text, guided answers, final captions, available original audio and SMS send and delivery evidence. Access is audited. Audio availability depends on permission and capture. Check the original before treating a translation as an incident fact. When an archived SMS belongs to another verified report, the managing member can record the reporter’s confirmation and link the original to that call’s evidence. Use **Export hosted dispatch evidence** on the call to export available originals, translations and observations together. Use the call’s evidence controls to place or release a retention hold where your role permits it.

## Review a report and hand it off

Open **Call → Intake history** in Core, or open **Intake history** from the Dispatcher Desk item in Omni. Filter by channel, speaker, question, or open discrepancy. Select **Play source audio** where the original is available. Use **Flag for review** to record a discrepancy. Assign a bilingual reviewer and preserve the original when recording a correction. Mark a correction that changes a fact used for dispatch so the current owner receives a review notice. Use the separate redacted export when only the evidence inventory is appropriate.

Use the site handoff brief to record verified facts, uncertainty, recipient, and outstanding questions. Record who acknowledged receipt. Location-code aliases point to the same site and can’t be reassigned to another location. A temporary access change can replace an entrance until its expiry. Authorized dispatchers can see the access instructions and escort contact.

Reviewers can verify quarantined attachments against an authoritative recording reference on the originating call. If that reference cannot be established, the file stays restricted. The recording recovery journal preserves holds, deletions, and processing withdrawals independently of ordinary database backups.

## Review guided intake changes

Use the glossary to record approved language-specific terms, aliases, and effective dates. Run the guided intake simulator with the reviewed choices, including timeouts, retries and an immediate transfer to dispatch. Review the changes from the published version and any phrases excluded by the recognition budget, then approve the draft separately for each included language before publication. The application records the glossary used for recognition alongside the affected audio interval.

## Review usage

Open the **Private dispatch usage** tab to see report counts, direct language matches, time to human contact, handoffs, pending reviews and provider units. Historical months may contain only the reports still on file when durable counting began.

During the 90-day pilot period, Resgrid monitors monthly department usage against four review thresholds (300 guided voice recognition minutes, 200 live caption recognition minutes, 300,000 translation characters, and 25,000 speech synthesis characters per UTC month) and raises deduplicated review alerts at 80% and 100% of each threshold without automatically suspending active intake.

## Exercise the site procedures

- At a construction site, test a posted zone code and a temporarily closed responder entrance. Ask the reporter to distinguish their location from where help is needed.
- At a processing facility, test noisy English and Spanish audio with approved unit names and equipment identifiers. Confirm the original and route to the intended entrance.
- Test a bilingual dispatcher going on break, a transfer that fails to connect, both language providers being unavailable, and a location request with GPS denied. Confirm that the staffed route and an original-language report remain available.

See [Dispatcher Desk](../dispatcher-desk) for duty setup and [Subscription and Billing](../subscription-billing) for eligibility and renewal.
