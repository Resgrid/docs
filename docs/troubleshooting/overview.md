---
sidebar_position: 1
title: Troubleshooting Hub
---

# Admin & Member Troubleshooting Hub

Use this hub to diagnose and fix common Resgrid issues yourself — without waiting for support. Every guide below is written by **symptom** so you can jump straight to what a member or dispatcher is seeing, run a 30-second check, apply the fix, and prevent it from happening again.

---

## Find Your Problem in 10 Seconds

| What's Happening? | Go Here |
|---|---|
| A member is **not receiving push alerts, SMS texts, emails, or voice calls** for dispatches | [Notifications & Alerts](notifications-and-alerts) |
| Everyone's status keeps **resetting back to Available after 1 hour**, or overnight staffing changes unexpectedly | [Status, Staffing & Auto-Reset](status-staffing-and-auto-reset) |
| Closing a call **changed an Out-of-Service unit back to Available**, or a status button didn't clear a call | [Status, Staffing & Auto-Reset](status-staffing-and-auto-reset#call-close-wrong-status) |
| **CAD emails or SMS pages** aren't creating calls, or calls stay stuck in **Pending** | [Dispatch, Calls & Run Cards](dispatch-calls-and-runcards) |
| A **Run Card skipped an available unit**, or a call **refuses to close** | [Dispatch, Calls & Run Cards](dispatch-calls-and-runcards#runcard-skips-unit) |
| A **unit or person is missing** from the Dispatch app or the Big Board | [Dispatch, Calls & Run Cards](dispatch-calls-and-runcards#external-unit-missing) |
| A member **can't sign in**, is locked out, hits SSO/MFA blocks, sees `[REDACTED]`, or **can't see a menu/module** | [Sign-In, Access & Permissions](sign-in-access-and-permissions) |
| A member or unit **pin is missing on the map**, the map opens in the wrong city, or **offline maps / GPS** aren't updating | [Maps, GPS & Routes](maps-gps-and-routes) |
| The map is **covered in hydrants** or other pins | [Maps, GPS & Routes](maps-gps-and-routes#map-too-crowded) |
| An app has **stuck unsent actions offline**, **Push-to-Talk (PTT)** has no audio, or a shared tablet is locked | [Apps, Offline Sync & Voice (PTT)](apps-offline-and-voice) |
| **Shift group dispatch** paged the wrong people, a **recurring checklist didn't fire**, or a **Record is locked** | [Shifts, Readiness & Records](shifts-readiness-and-records) |

---

## Your 6 Built-In Admin Diagnostic Tools

Before changing settings, check these six built-in tools inside Resgrid — they pinpoint 90% of configuration issues immediately:

| Tool | Where to Open It | What It Tells You |
|---|---|---|
| **Setup Report** | **Help → Setup Report** (Web System) | Verifies live department configuration and flags broken settings (e.g., custom status options with no Meaning/Base Type, unverified contacts, missing map center). |
| **Audit Log** | **Department → Security → Audit Logs** (Web System) | Shows *who* changed a setting, permission, status, or user account and *when* — essential when something suddenly changed overnight. |
| **Communication Test** | **Department → Communication Tests** (Web System) | Sends a live test across Push, SMS, Email, and Voice to verify end-to-end delivery for every member and shows who responded. |
| **Push Status & Diagnostics** | **Settings → Notifications** (in Responder, Unit, IC, Dispatch, or BigBoard) | Shows OS notification permission, the last push token registration status, and lets the user tap **Register again**. |
| **Storage & Sync Queue** | **Settings → Advanced → Storage & Sync** (in any Resgrid app) | Shows pending or stuck offline writes waiting to upload to the server. |
| **Resgrid System Status** | [status page](https://oneuptime.resgrid.net/status-page/09d6b850-e50e-42e2-8497-9ab55e5be465) | Confirms whether hosted Resgrid servers, push gateways, or SMS carriers are experiencing an outage. |

![Admin Assist Setup Report showing verified checks and flagged configuration issues to fix](/img/web-app/home/setup-report.png)

---

## Quick Triage Rules for Department Admins

1. **Affects only one member?** Almost always a **member-level setting**: unverified email/phone, personal notification toggles turned off, phone Do Not Disturb / battery saver, wrong staffing level (e.g., *Unavailable* or *Off Duty*), or missing role/group assignment.
2. **Affects everyone in one station or role?** Almost always a **Group, Role, Permission, Shift, or Run Card** setting (for example, *Use shift for group dispatch* enabled without anyone signed up on today's shift, or *Lock to Group* hiding visibility).
3. **Affects the whole department?** Check **Department Settings** (Auto-Available, Staffing Suppression, Dispatch Settings, Module Settings), **Call Import**, or **Subscription / Add-On status** — and inspect the **Audit Log** to see what changed recently.
