---
sidebar_position: 5
title: Sign-In, Access & Permissions
---

# Troubleshooting Sign-In, Access & Permissions

Use this guide when a member cannot log in, gets locked out, sees `[REDACTED]` fields, or is missing menus and buttons they expect to see.

---

## Member cannot sign in (wrong password or locked out)

### 30-Second Check
Ask whether the member sees **"Account locked"** or **"Invalid username or password"** — and check whether your department requires **SSO** or **MFA**.

### Step-by-Step Fix
1. **15-minute failed-attempt lockout:**
   - After 5 failed password or 2FA code attempts, Resgrid automatically locks the account for **15 minutes** to prevent brute-force attacks. Wait 15 minutes or verify the username (Resgrid signs in with **username**, not always email).
2. **Password reset:**
   - If **Department → Settings → Require password resets by email** is **On**, admins cannot type a password for the member — click **Send Password Reset** on their profile so they receive a single-use reset link by email (make sure their email is verified and check spam).
   - If that setting is **Off**, a department admin can set a temporary password under **Personnel → [Member] → Edit**.
3. **Self-hosted server URL:**
   - If your department runs a self-hosted Resgrid server, the member must tap **Change Server URL** on the app's sign-in screen and enter your server's exact `https://` URL before entering their username and password.
4. **Disabled or deleted member:**
   - Open **Personnel** (and toggle **Show disabled**) to confirm the account was not accidentally disabled.

---

## "Organization sign-in is required" (SSO) or MFA / Authenticator code errors

### Step-by-Step Fix
1. **SSO Required policy:**
   - Under **Department → Security → Security Policy** ([Enterprise SSO](../enterprise/sso-overview)), if **Require SSO** is enabled, members **cannot** sign in with a Resgrid username/password — they must click **Sign in with SSO** and authenticate with your organization's identity provider (Microsoft Entra ID, Okta, Google Workspace, etc.).
   - Admins who need break-glass access should follow your SSO security policy's admin exception or recovery procedure.
2. **Lost authenticator app / MFA code rejected:**
   - Check that the member's phone clock is set to **Set Automatically** — TOTP codes expire every 30 seconds and fail if the device clock drifts by more than 1 minute.
   - The member can use one of their saved **Recovery Codes** at sign-in.
   - If they lost both their authenticator and recovery codes, a department admin can reset their 2FA enrollment under **Personnel → [Member]** (audited in the Audit Log).

---

## Member can sign in, but can't open the Dispatch or Incident Command (IC) app

### 30-Second Check
Open **Department → Security → Permissions** and check **Dispatch App Login** and **Command App Login**.

### Step-by-Step Fix
- Unlike the Responder and Unit apps, access to the **Dispatch** and **Incident Command (IC)** apps can be restricted by role (`CanLoginToDispatchApp` / `CanLoginToCommandApp`).
- Open **Department → Security → Permissions** ([Security & Permissions](../web-app/security-permissions)):
  - Set **Dispatch App Login** to include your *Dispatcher* / *Officer* roles (or *Everyone* if appropriate).
  - Set **Command App Login** to include your *Chief Officer* / *Incident Commander* roles.
- Have the member sign out and sign back in to the app (or restart it) to pick up the updated rights.

---

## A menu item, module, or tab is missing completely

### 30-Second Check
Check **Department → Settings → Department Modules** first — then check **Department → Subscription & Billing** for add-on modules.

### Step-by-Step Fix
1. **Module switched off:**
   - Open **Department → Settings → Department Modules** ([Department Settings](../web-app/department-settings#module-settings)). If a module (Shifts, Checklists, Inventory, Maintenance/Work Orders, Mapping, Records, Business Ops, etc.) is unchecked, it is hidden across the web app and all Resgrid apps (no data is deleted).
2. **Paid add-on or per-member seat required:**
   - **Work Orders / Fire Protection / Equipment Service** require **Readiness Pro**.
   - **Invoicing / Contracts / Bids / Cal OES MARS / Labor & Costing** require **Business Operations**.
   - **Tasks / Supervisor Review / Shift Logs / Time & Pay / Shift Bids / Hiring Assistant / Wellness** require **Workforce Pro** AND the acting member must hold an active **Workforce Pro Seat** (**Workforce Pro → Seats**).
   - **Department Courses / Learning Paths / Classes** require the **LMS** add-on AND an **LMS Seat** (**Trainings → Seats**).
3. **Group-only visibility hiding other stations' people or units:**
   - Open **Department → Security → Permissions** and check **View Group Users**, **View Group Units**, **Can See Personnel Locations**, and **Can See Unit Locations**. If **Lock to Group** is checked, members only see people assigned to their own group/station, and units assigned to it or to a station beneath it. One exception for people: when the permission is set to **Department + group admins**, group admins also see the people in the groups beneath theirs. See [Permission levels](../web-app/security-permissions#permission-levels).
4. **Hidden member flag:**
   - If one specific person does not show on boards or lists, open **Personnel → [Member] → Edit** and check whether **Hide User** is checked (commonly used for non-responding administrative or dispatch-only accounts).

---

## Fields show `[REDACTED]` or "Protected data hidden — Verify to reveal"

### 30-Second Check
Look at the top header bar for the **Protected data hidden** chip — your department has **Advanced Data Protection (ADP)** enabled.

### Step-by-Step Fix
1. With [Advanced Data Protection](../web-app/data-protection) enabled, sensitive fields (call nature, notes, caller contact, personal info, pay rates, protected records) are encrypted and hidden until an authorized user confirms their identity via **Step-Up Verification** (authenticator code, passkey, Responder approval, or SSO re-auth).
2. Confirm the member holds the required protected-data permission under **Department → Security → Permissions** (`View Protected Call Data`, `View Protected Personnel Data`, `View Protected Contact Data`, or `View Protected Operational Data`).
3. Have the member click **Verify to reveal** (web) or tap the unlock prompt (apps) and complete their verification factor. The reveal grant automatically expires after your department's configured ADP session timeout (for example, 15 minutes).
