---
sidebar_position: 2
title: Notifications & Alerts
---

# Troubleshooting Notifications & Alerts

Use this guide when a member is missing dispatch pages, push notifications, SMS text alerts, emails, or voice callouts.

---

## Member is not receiving push notifications on their phone

### 30-Second Check
Have the member open **Responder → Settings → Notifications**. Look at the push registration status: does it show **Permission granted** and a **Registered** token timestamp?

![Responder Settings screen showing the Push Notifications registration section](/img/apps/responder/settings.png)

### Step-by-Step Fix
1. **Check the member's staffing level (most common cause):**
   - In the Web System, open **Department → Settings** and check **Suppress (Mute) For These Staffing Levels**.
   - If the member's current staffing (for example *Off Duty* or *Unavailable*) is muted there, Resgrid intentionally suppresses **all** dispatch notifications for them until their staffing changes.
2. **Check the member's own notification preferences:**
   - Open **Personnel → [Member] → Edit** (or have the member open **Profile** in the Web System) and confirm **Send Push** is turned on for Calls, Messages, and Notifications.
3. **Check Quiet Hours / Do Not Disturb on the device:**
   - **iOS:** Open iPhone **Settings → Notifications → Resgrid Responder** and enable **Allow Notifications** and **Critical Alerts** (so Emergency/High priority calls break through Silent mode and Focus / Do Not Disturb).
   - **Android:** Open Android **Settings → Apps → Resgrid Responder → Notifications**, confirm every priority channel is enabled, and set **Battery** to **Unrestricted** so Android does not kill background push delivery.
4. **Re-register the device push token:**
   - In **Responder → Settings → Notifications**, tap **Register again**. If the member recently restored their phone from a backup or changed devices, sign out and sign back in to refresh the token.
5. **Confirm they were actually targeted by the call:**
   - Open the call in **Calls → View Call → Dispatched** tab. If the call was created with **nobody selected** in the dispatch list, Resgrid treats it as an informational call and sends **zero** alerts (to alert the entire department, choose **Everyone**).
   - If the call dispatched a **Station/Group**, check **Department → Settings → Call & Dispatch Settings → Use shift for group dispatch**: when enabled, only members scheduled on today's shift receive the page.
6. **Check whether they belong to an external group:**
   - Units and people in an [external group](../web-app/groups-stations#external-resources) are not paged about calls unless **Page external resources** is on in **Department → Dispatch Settings**. Move your own people out of that group, or [turn paging on](../how-tos/external-resources#paging).

### How to Prevent It
- Run a quarterly [Communication Test](../web-app/communication-tests) to surface members with dead tokens, unverified phones, or muted devices before an emergency.
- During onboarding, verify push delivery with a test call before finishing setup.

---

## Member is not receiving emails

### 30-Second Check
Does the member see a yellow bar on the website that says their email address or mobile number is not verified? Then Resgrid sends nothing there. Since December 2026 this also applies to addresses that were entered years ago and never verified.

### Step-by-Step Fix
1. Have the member click **Verify them on your profile** in the bar, then **Verify** under the email address, and enter the 6-digit code. See [Contact Method Verification](../web-app/contact-verification).
2. No code? Look in the spam folder, and check the address that is saved on the profile.
3. Verified, but still nothing: check **Email** under the member's notification options for calls, messages and notifications.
4. Your organization's mail filter may hold the emails back. Ask your mail administrator to allow Resgrid's sending address.

### How to Prevent It
Run a [Communication Test](../web-app/communication-tests) on the email channel. The report lists every member whose address is unverified.

---

## Member is not receiving SMS text or voice call alerts

### 30-Second Check
Open **Personnel → [Member]** in the Web System and check whether their **Mobile Number** shows a **Verified** badge.

### Step-by-Step Fix
1. **Verify the phone number (required for SMS and voice):**
   - A new or changed phone number receives **no** texts or voice dispatches until it is verified. A number that was entered before verification existed still works for now.
   - Have the member open **Profile** in the Web System and click **Verify** beside their mobile number, then enter the 6-digit code sent to their phone. See [Contact Method Verification](../web-app/contact-verification).
2. **Confirm SMS / Voice toggles are on:**
   - Check the member's profile under **Notifications**: **Send SMS** and/or **Voice for Call** must be enabled.
3. **Check carrier opt-out (`STOP`):**
   - If the member previously replied `STOP` to a Resgrid SMS number, their mobile carrier blocks further texts automatically. Have them text **`START`** (or **`UNSTOP`**) to the Resgrid number their texts came from.
4. **Check the department's plan:**
   - Free-plan departments have SMS/voice restrictions; check **Department → Subscription & Billing**. Any paid plan removes them, even one for 10 entities.

### How to Prevent It
- Include phone and email verification as a mandatory step in your onboarding checklist. Remind members that changing their phone number resets its verification status until they re-verify it.

---

## Calls arrive silently or play the wrong alert sound

### 30-Second Check
Check the call's **Priority** under **Calls → View Call**, then check that priority's sound configuration under **Department → Types → Call Priorities**.

### Step-by-Step Fix
1. Open **Department → Types → Call Priorities** ([Types Configuration](../web-app/types-configuration)).
2. Edit the priority (e.g., *Routine*, *Urgent*, *Emergency*) and confirm:
   - **Alert Sound / Tone** is set to the sound you expect (low/routine priorities are often set to silent).
   - **Push / Alert Everyone** (force notify) is checked only for priorities that should alert all members regardless of dispatch selection.
3. On **Android**, each Resgrid call priority maps to its own OS notification channel — open **Android Settings → Apps → Resgrid Responder → Notifications** and confirm the priority channel is not set to **Silent** or **Minimized**.
4. In **Department → Settings**, check **Enable Modern Notifications** if you want the modern alert sound set department-wide.

---

## Dispatchers aren't seeing or getting alerted for incoming Pending Calls

### 30-Second Check
Open **Shifts → Dispatcher Desk → Dispatcher Desk Settings** and check **Send to the desk** and **Route work to on-duty dispatchers**.

### Step-by-Step Fix
1. Pending calls (saved without dispatching, or held by an intake channel / email rule) **never appear in the Responder or Unit apps** — they only appear in the **Dispatch app** and the Web System's **Pending Calls** queue until a dispatcher sends them.
2. Make sure at least one dispatcher is signed in to the **Dispatcher Desk** in the **Dispatch app** (and if **Dispatchers must be on a shift** is checked, confirm they are assigned to an active shift marked **This shift takes dispatchers**).
3. If you want emailed CAD dispatches to page crews immediately without waiting for a dispatcher to review them, set **Emailed calls** to **Dispatch immediately** under **Dispatcher Desk** settings. See [Dispatcher Desk](../web-app/dispatcher-desk).
