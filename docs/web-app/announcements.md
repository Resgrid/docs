---
sidebar_position: 31.5
title: Announcements
description: Show every member a full-screen message the next time they open a Resgrid app, and see who has closed it.
---

# Announcements

An **announcement** is a message from the command post, dispatch or administration that each member sees **full screen the next time they open a Resgrid app**. They close it with **Tap to continue** and do not see it again. The publisher sees who has closed it and who has not.

Use it for something everyone has to see before they start: a radio channel change, a closed road, a new procedure. Use [Messages](messages) when you want an answer, and [Chat](chat) for a conversation. Never use an announcement to dispatch: create a [call](dispatch-calls).

**Department menu → Announcements.** The entry shows only for members who may publish. Announcements are part of every plan.

![Announcements list showing current, scheduled and ended announcements](/img/web-app/announcements/list.png)

| | Announcement | [Message](messages) | [Chat](chat) | [Call](dispatch-calls) |
|---|---|---|---|---|
| **Use it to** | Make sure everybody has seen something | Ask, inform, or get a yes or no | Discuss | Send people and units somewhere |
| **How it shows** | Full screen, once, until tapped away | In the inbox | In the conversation | Dispatch alert with its own tone |
| **You can see who** | Closed it, and who has not | Read and answered it | Answered in the conversation | Responded |

## Who can publish

The **Publish Announcements** permission (**Department menu → Security and Permissions**) decides who can publish, edit and withdraw announcements and see who closed them. Without a saved rule, only department administrators can. You can widen it to group administrators or to selected roles, for example a *Dispatcher* role. It cannot be given to everyone.

A member with this permission can address the whole department, not only their own group.

## Publish an announcement

1. Open **Announcements** and click **New announcement**.
2. Enter a **Title** (up to 150 characters) and a **Message** (up to 4,000 characters). The message is plain text; line breaks are kept.
3. Set the times, in department time:
   - **Starts:** leave empty to start now.
   - **Ends:** leave empty to keep it showing until someone withdraws it.
4. Choose who it is **For**: everyone in the department, or members of any group, role, shift, unit type or certification you pick. A member in **any** of the picked lists sees it.
5. To notify people as well, tick **Also send a push notification when it starts**.
6. Click **Publish**.

![New announcement form with a title, message, start and end time, groups and roles picked, and the push option ticked](/img/web-app/announcements/new.png)

A group means its own members, not those of the groups under it. Members who join the department or the picked list while the announcement is showing see it too. With no end time, that includes people who join months later, so set an end for anything that goes out of date.

A department can have up to 20 announcements scheduled or showing at a time.

### The push notification

The push is off by default. It is an ordinary notification with the ordinary sound, never a dispatch tone, and it goes to the members the announcement is for. Members see the announcement when they open the app whether or not a push was sent.

### Options, and when to use them

| Option | Leave it off or empty when | Use it when |
|---|---|---|
| **Starts** | People need to know now. | You prepare tomorrow's road closure or radio change today. |
| **Ends** | You will withdraw it yourself. | The message has a natural end: the shift, the event, the storm. Set it nearly always, so that nobody reads old news. |
| **For: picked lists** | Everyone is affected. | Only part of the department is affected: one station, the drivers, the night shift, the ladder crews. People stop reading announcements that are not for them. |
| **Also send a push notification** | It can wait until people open the app. | People should look before their next call or shift. |

## What members see

Members see announcements in all current Resgrid apps: Responder, Unit, IC, Dispatch and BigBoard.

![Full-screen announcement in the Responder app with the Tap to continue button](/img/apps/responder/announcement.png)

![The same announcement on a vehicle tablet in the Unit app](/img/apps/unit/announcement.png)

- The announcement covers the app after sign-in, when the app starts and when it comes back to the front. An app that stays open checks every five minutes.
- Several announcements show one after another, the oldest first.
- Closing it on one device closes it on the member's other devices the next time they check.
- **Calls come first.** An incoming call or other alert shows on top of the announcement. The announcement also stays away while a call is open, while a new call is being entered and while a sign-in is being approved, and shows afterwards.
- **It works offline.** An announcement the app has already loaded shows without a connection. Closing it takes effect at once, and the app sends it, with the time it was closed, when the connection returns.

### Wall displays

[BigBoard](../apps/big-board) shows an announcement for **60 seconds** and then closes it by itself, because nobody may be there to tap. That does not count as read, and the same display does not show it again. Tapping **Tap to continue** closes it sooner and counts for the signed-in account.

![Announcement covering a BigBoard wall display](/img/apps/bigboard/announcement.png)

## See who has closed it

Open an announcement from the list. **Closed** lists the members who closed it with the time, and **Not closed yet** lists the members it is for who have not. *Closed* means that the member tapped **Tap to continue**; it does not prove that they read or understood the message. For something people have to confirm or sign, use [Protocols](protocols/) with read-and-sign.

![Announcement details with the Closed and Not closed yet lists](/img/web-app/announcements/details.png)

Only members with the **Publish Announcements** permission see these lists.

## Edit or withdraw

You can edit an announcement until it ends or is withdrawn.

- For a small correction, leave **Show it again to members who already closed it** off. Members who have not closed it see the new text.
- When the change matters to everyone, tick it. Everyone the announcement is for sees it once more, and the lists start again for the new version.
- You can also send another push notification to the members who have not closed it.

![Editing an announcement with the Show it again option](/img/web-app/announcements/edit.png)

**Withdraw** stops an announcement at once, or before it starts. Each open app removes it at its next check. A withdrawn announcement cannot be started again, but it stays in the list with its record of who closed it.

Publishing, editing and withdrawing are recorded in the [audit log](security-permissions#audit-logs), without the text of the message.

## Not covered

- Members do not see announcements on the Resgrid website, only in the apps.
- Older, separate Resgrid apps do not show announcements.
- Announcements are not sent by email, text message or voice call, cannot hold attachments, and are not translated.

## Setup examples

| Department type | Example announcement | Settings that fit |
|---|---|---|
| **Volunteer fire** | *Main Street bridge closed, use Route 9 for calls east of the river* | Everyone, push on, ends when the bridge opens. Volunteers see it before their next response. |
| **Career fire** | *Hydrants on Elm Street out of service until 16:00* | For the groups whose first-due area it is, starts at shift change, ends at 16:00. |
| **911 EMS, private EMS** | *Lakeside ED on diversion for trauma from 18:00* | For the unit types *ALS Ambulance* and *BLS Ambulance*, ends with the diversion. Also set the hospital's status under [Destinations](destinations), so that crews are warned while transporting. |
| **Search and rescue** | *Command channel moves to TAC 4 at 14:00* | For the groups in the field, push on. An app that already loaded it shows it without coverage. |
| **Emergency management, IMT** | *Next operational period starts 06:00, new safety message in Documents* | For the roles of the section chiefs and unit leaders, starts 30 minutes before the briefing. |
| **CERT** | *Drill on Saturday: this is not a real activation* | Everyone, starts on the morning of the drill, ends when it does. |
| **Lifeguard** | *Rip current warning for the north beach today* | For the shift on duty, ends at closing time. |
| **Security** | *Visitor gate B closed, send visitors to gate A* | For the group of that client site only, so other clients' officers do not see it. |
| **Industrial ERT** | *Hot work in unit 3 until 17:00, sprinkler zone 7 isolated* | For the ERT shift and the control room, ends at 17:00. |
| **Delivery, transit, field service** | *Snow chains required on the mountain routes* | For the drivers' role, starts before the first departure. |
| **Dispatch center** | *CAD maintenance from 02:00 to 02:30, take calls on paper* | For the *Dispatcher* role, starts an hour before. |

## A member did not see an announcement

1. Check that its state is **Showing**, not **Scheduled**, **Ended** or **Withdrawn**.
2. Check that the member is in one of the picked lists. Members of a group *under* a picked group are not included.
3. Check that the member has the current version of the app and a connection.
4. Look for them under **Closed**: they may have closed it on another device.

## Technical reference

| Item | Value |
|---|---|
| Routes | `/User/Announcements` (`Index`, `Details`, `Edit`, `Withdraw`) |
| API | [v4](../api/information) `Announcements`: `GetActive` and `Acknowledge` for the apps, `GetAll`, `GetReceipts`, `Save` and `Withdraw` for publishers |
| Permission | 157 *Publish Announcements*. Default: department administrators |
| Storage | `DepartmentAnnouncements` and its audience and receipt tables (migration M0511) |
| Worker | Task 110 sends the push of an announcement when it starts |
| Audit log | `AnnouncementPublished`, `AnnouncementEdited`, `AnnouncementWithdrawn` |
