---
sidebar_position: 3
title: Adding & Inviting Users
---

# How-To: Adding & Inviting Users (Personnel)

Adding your team to Resgrid takes just a few minutes, and you have **three ways** to do it depending on your team size and how much control you want over usernames and passwords.

This guide walks through all three methods, explains what every profile setting does, and covers the **one step every new user must complete** so they receive SMS and email alerts.

![Personnel roster showing department members grouped by station with current status, staffing, roles, and View/Edit actions](/img/web-app/personnel/index.png)

---

## Which Method Should You Use?

| Method | Best For | How the User Gets Their Login |
|---|---|---|
| **Option A — Email Invites** *(Recommended for most teams)* | Volunteer teams, medium/large departments, or any user with their own email address. | Resgrid emails an invite link; the member chooses their own username and password and lands directly in your department. |
| **Option B — Add a Person Directly** | Small teams, immediate day-one setup, shared apparatus/kiosk accounts, or non-technical members who want you to hand them a login. | You create the username, temporary password, Group, and Roles immediately; optionally email them their credentials. |
| **Option C — Bulk CSV Import** | Onboarding 25+ people or migrating from another system (IAmResponding, Active911, spreadsheets). | Upload a validated spreadsheet under **Import & Migration**, then send invites when ready to go live. |

*(Enterprise plans can also automate user creation and deactivation from Microsoft Entra ID, Okta, or Google Workspace via [SSO & SCIM Provisioning](../enterprise/scim-provisioning).)*

---

## Option A — Invite Users by Email (Fastest Self-Onboarding)

1. Click your **Department Name** in the top-right bar and select **Invites**.
2. Enter one or more email addresses separated by commas (for example: `mrivera@agency.org, praman@agency.org`).
3. Click **Send Invites**.
4. Pending invites appear in the table below with **Resend** and **Delete** buttons so you can see who has not accepted yet.
5. Once a member accepts their invite and registers, open **Left Menu → Personnel**, click **Edit** next to their name, and assign their **Group**, **Roles**, and **Rank**.

![Department Invites screen showing comma-separated email invite input and pending invitations list](/img/web-app/department/invites.png)

:::tip What If Someone Already Has a Resgrid Account?
Email addresses are unique across all of Resgrid (for example, a firefighter or EMT who works for two agencies). Their account belongs to them, so you invite it and they accept. Invite them on the **Invites** page, or type their email address in **Add a Person**: Resgrid recognizes it, opens **Invite an Existing Account** and you click **Send Invitation**. They sign in with their usual login, accept, and appear in your personnel list. They switch departments anytime from **Your Departments** without needing a second login. See [Invite an existing account](../web-app/personnel#invite-an-existing-account).
:::

---

## Option B — Add a Person Directly (Full Admin Control)

Use this when you want to set someone's Group, Roles, and credentials before their first day:

1. Open **Left Menu → Personnel**.
2. Click **Add a Person** in the top-right corner.
3. Fill in the key fields:

| Field | What to Enter & Why It Matters |
|---|---|
| **First Name / Last Name** | Required. Displayed on dashboards, dispatch lists, chat, and reports. |
| **Email Address** | Required. Used for password resets, email dispatches, and account linking. |
| **Username & Password** | Must be unique across Resgrid; password requires at least 8 characters with uppercase, lowercase, and a number. Tick **Require password change** so they pick a private password on first login. |
| **ID Number** | Optional badge, payroll, radio, or employee ID number (searchable and included in reports). |
| **Mobile Number & Carrier** | Used for SMS dispatch alerts and text-to-status commands. |
| **Group** | Select their primary **Station** or **Organizational Group** (see [Creating Groups & Stations](groups-and-stations)). Tick **Is Group Admin?** only if they manage that station/site. |
| **Roles** | Tick every capability or position this person holds (see [Creating & Assigning Roles](roles-and-assignments)). |
| **Department Admin** | Tick **only** for full administrators who should be able to edit department settings, users, and permissions. |
| **Notify User** | Tick to immediately email the new member their username and sign-in link. |

4. Click **Add Person**.

![Add a Person form showing account credentials, contact details, Group assignment, Group Admin checkbox, and Roles selector](/img/web-app/personnel/add-person.png)

---

## Option C — Bulk Import a Roster from a Spreadsheet

1. Open **Department Menu → Import & Migration**. *(Import & Migration is a **Preview** feature: it is off by default and Resgrid turns it on per department during rollout. If the menu item is missing, ask Resgrid support to enable it, or use Option A or B instead.)*
2. Upload your CSV/Excel roster (names, emails, phone numbers, station names, roles, ID numbers).
3. Review the validation preview — Resgrid highlights missing columns or duplicates before saving anything.
4. Commit the import; imported members remain dormant until you send their invites so nobody gets surprise emails during setup.

See the full [Import & Migration Overview](../web-app/import-and-migration/overview) and [People Import Reference](../web-app/import-and-migration/people).

---

## Step 4 — Have Every New Member Complete Contact Verification (Critical!)

To prevent spam and carrier blocks, every newly added email address and phone number starts as **Pending Verification**. Until verified, Resgrid **will not send texts, voice calls or emails** to that channel (mobile app Push notifications work as soon as they sign in to Responder).

Have every member do this right after signing in for the first time:
1. Sign in to the Resgrid Web System (or open **Profile**).
2. Click their **Name** in the top-left sidebar → **Edit Profile**.
3. Click **Verify** under their **Email Address**, enter the code sent to their inbox and click **Save** next to it.
4. Do the same under their **Mobile Number** with the code sent by text message.
5. *(Recommended)* Enter their **Home Address** if they respond from home (enables ETA calculations) and verify their notification preferences (Push, SMS, Email, Voice).

For step-by-step screenshots and troubleshooting verification codes, see [Contact Verification](../web-app/contact-verification).

---

## Editing, Disabling, or Removing a User Later

Open **Left Menu → Personnel** and click **View** or **Edit** on any person:

![View Person profile showing status, staffing, group, roles, contact details, and administrative flags](/img/web-app/personnel/view-person.png)

- **Disable instead of Delete:** When someone leaves your organization, tick **Disabled** (and optionally **Hidden** so they drop off active rosters) instead of deleting them. Disabling immediately blocks login and stops all alerts while preserving their historical calls, shift hours, certifications, and incident records for audits.
- **Hidden Users:** Useful for shared station tablets, Big Board kiosk logins, or administrative-only accounts that should never show up on the active response board.
- **Plan Limits:** If **Add a Person** is blocked, check **Department Menu → Subscription & Billing** to verify you have available entity/personnel seats on your plan.

## Full Detailed Reference

For bulk status updates, personnel events reports, and complete profile fields, see [Personnel](../web-app/personnel) and [Profile & Account](../web-app/profile-account).
