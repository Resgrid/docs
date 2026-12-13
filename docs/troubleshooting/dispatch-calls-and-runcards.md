---
sidebar_position: 4
title: Dispatch, Calls & Run Cards
---

# Troubleshooting Dispatch, Calls & Run Cards

Use this guide when emailed CAD calls aren't importing, run cards aren't selecting the expected apparatus, or active calls refuse to close.

---

## Emailed CAD pages are not creating calls in Resgrid

### 30-Second Check
Check two places:
1. Open **Calls → Pending Calls** — did the email arrive as a **Pending** call waiting for Dispatcher Desk review?
2. Open **Department → Settings → Call & Dispatch Settings → Call Import** and verify the exact **Dispatch Email Address** your CAD/dispatch center is emailing.

### Step-by-Step Fix
1. **Verify the email format setting:**
   - Under **Department → Settings → Call Import** ([Call Import](../web-app/call-import)), check the selected **Email Format** (Active911, IAmResponding, county-specific format, Resgrid Format, or Generic). If the format does not match the CAD email layout, Resgrid may fail to parse the address or nature.
2. **Check Dispatcher Desk hold setting:**
   - Under **Department → Settings → Dispatcher Desk**, if **Emailed calls** is set to **Hold as pending for the desk**, emailed dispatches sit in Pending Calls until a dispatcher sends them. Change it to **Dispatch immediately** if CAD pages should alert crews automatically.
3. **Verify what your CAD is actually sending:**
   - Forward a copy of the CAD email to a personal inbox to confirm it is actually leaving the dispatch center and not being caught by a spam filter or bounce rule.
   - Check whether the CAD sends calls to a **Group-specific dispatch email** (configured on **Groups → Edit Group**) vs. the department-wide dispatch email.
4. **Using Resgrid Relay for local SMTP/IMAP?**
   - Check **Relay → Logs** on the PC/server running Relay. See [Relay Troubleshooting](../apps/relay/troubleshooting).

### How to Prevent It
- Send a test email from a personal address formatted like your CAD template after any email-format change and verify the resulting call's title, address, coordinates, and dispatched targets.

---

## A Run Card skipped a unit that looked available {#runcard-skips-unit}

### 30-Second Check
Open **Department → Run Cards**, open the run card, and click **Run Test** with the same call type, priority, and location. Resgrid lists **why** each unit was selected or passed over.

### Step-by-Step Fix
Run cards check six strict criteria before recommending or auto-dispatching a unit. Check each one:
1. **Unit Status Meaning (Base Type):**
   - Only units whose current status has Meaning **Available**, **Cleared**, **On Patrol**, **Completed**, or **In Quarters** (or **On Break** as delayed) count as available.
   - A unit in **Returning** counts as **busy**! If returning units should be eligible, give that status the **Available** meaning instead ([Custom Statuses](../web-app/custom-statuses#base-types-and-call-automation)).
2. **Station Geofence / Station Location:**
   - In **Station-based** mode, the call's location must fall inside the station's drawn **Geofence** (**Groups → Edit Station → Geofence**).
   - In **Closest-unit** mode, a unit in **In Quarters** is measured from its **station's coordinates** (plus in-quarters turnout seconds); a unit in **Available** is measured from its **live GPS position** (plus mobile turnout seconds). If the station has no coordinates or the unit has no recent GPS fix, it may be skipped or ranked last.
3. **Minimum Staffing Requirement:**
   - If the run card requires **Fully staffed** (or minimum crew), check **Units → Unit Staffing** to verify enough required unit roles are filled on that apparatus.
4. **Rest Period:**
   - If your dispatch settings configure a **Rest period** (for example, 10 minutes after clearing a call), units that just cleared within that window are skipped until the rest period expires.
5. **Enforced Expired Certifications:**
   - Under **Business Ops → Certifications → Settings**, if enforcement is set to **Enforce** (0-day grace), a unit with an expired mandatory unit certification (e.g., ambulance permit or DOT inspection) or a crew member with an expired required role license is excluded.
6. **Auto-Dispatch vs. Recommend Only:**
   - Check whether the run card has **Auto-Dispatch** turned on or off (when off, dispatchers must accept the recommendation manually).

---

## A call refuses to close

### 30-Second Check
Read the message shown when clicking **Close Call** — does it mention an **active Incident Command**?

### Step-by-Step Fix
1. **Active Incident Command lock:**
   - Resgrid refuses to close a call while an **Incident Command** is still active on that incident (to protect accountability, PAR records, and command logs).
   - Open the incident in the **Incident Command (IC) app** (or **Calls → View Call → Incident Command**), release assigned resources, and **End / Close Incident Command** first. Then close the call.
2. **Missing Close Call permission:**
   - Open **Department → Security → Permissions** and check who holds the **Close Call** permission (often restricted to Department Admins, Officers, or Dispatchers).
3. **Expecting automatic call close?**
   - If you want calls to close automatically when the final unit clears, enable **Close call when last unit clears** under **Department → Settings → Call & Dispatch Settings** — and verify every "clear/available/out-of-service" unit status has a proper **Meaning (Base Type)**.

---

## Units or people aren't getting paged when dispatching a Unit

### Step-by-Step Fix
Open **Department → Settings → Call & Dispatch Settings → Unit Dispatch** ([Department Settings](../web-app/department-settings)):
- **Also dispatch to assigned personnel:** Turn this **On** if dispatching an apparatus (e.g., *Engine 1*) should also page the crew currently staffed in its unit roles.
- **Also dispatch to entire group:** Turn this **On** (common for volunteer fire) if dispatching *Engine 1* should page everyone assigned to *Station 1*.
- Keep both **Off** if only the vehicle's **Unit app** tablet should be alerted.
