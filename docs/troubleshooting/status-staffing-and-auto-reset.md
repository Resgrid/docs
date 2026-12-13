---
sidebar_position: 3
title: Status, Staffing & Auto-Reset
---

# Troubleshooting Status, Staffing & Auto-Reset Issues

Almost every "weird status behavior" in Resgrid comes down to one of four department settings: **Auto-Available**, **Daily Staffing/Status Resets**, **Shift Staffing Automation**, or missing **Base Types (Meanings)** on custom statuses.

---

## Personnel statuses keep flipping back to "Available" after 1 hour

### 30-Second Check
Open **Department → Settings** and look at **Disable Auto-Available**.

### Step-by-Step Fix
1. By default, Resgrid automatically resets any member's status back to **Available** one hour after they set *Responding*, *On Scene*, or another status. This was originally built for short volunteer responses — for career fire, EMS, security, delivery, or long incidents it is usually unwanted.
2. Open **Department → Settings** ([Department Settings](../web-app/department-settings)).
3. Check **Disable Auto-Available** and click **Save**.

![Department Settings showing Disable Auto-Available on the left and Daily Personnel Staffing/Status Reset controls on the right](/img/web-app/department/settings.png)

### How to Prevent It
- Decide during initial setup whether your team wants 1-hour auto-reset (rare — mostly short volunteer calls) or manual / call-release resets (recommended for EMS, career fire, security, delivery, and industrial teams).

---

## Everyone's staffing level resets unexpectedly every morning or midnight

### 30-Second Check
Check BOTH **Department → Settings → Personnel Staffing Reset** AND **Shifts → Staffing Automation**.

### Step-by-Step Fix
1. Open **Department → Settings** and inspect **Personnel Staffing Reset** (and **Personnel Status Reset**).
   - If enabled (for example, `06:00 → Unavailable`), Resgrid resets **every member** in the department at that time every day.
   - If you run **career/assigned shifts** and also enabled [Staffing Automation](../web-app/shifts#set-staffing-from-the-schedule), running both causes them to overwrite each other! Turn **Personnel Staffing Reset OFF** when using Shift Staffing Automation.
2. Check if a **single member** configured a personal scheduled staffing change under their **Profile → Staffing Schedules** ([Profile & Account](../web-app/profile-account)).
3. If you recently edited or deleted a custom staffing level, re-check the **Reset Staffing Level To** dropdown in **Department → Settings** and pick a **Staffing Meaning** (such as *Any "Unavailable" level*) so future renames never break the reset.

---

## Closing a call put an "Out of Service" unit back to "Available" {#call-close-wrong-status}

### 30-Second Check
Open **Department → Custom Statuses** and look for any red badge saying **`N without a meaning`**.

### Step-by-Step Fix
1. Resgrid never reads your custom button text — it reads each option's **Meaning (Base Type)** ([Custom Statuses & Base Types](../web-app/custom-statuses#base-types-and-call-automation)).
2. If your *Out of Service* button has Meaning = **None**, Resgrid does not know the unit is out of service, so call-close release automation can overwrite it!
3. Open **Department → Custom Statuses**, click **Edit** on the unit status set, and assign the proper **Meaning** to every button:
   - *Out of Service / Mechanical* → **Maintenance** or **Unavailable** (protected from call-close overwrite!)
   - *In Quarters / At Station* → **In Quarters** (available, measured from station for closest-unit dispatch)
   - *Available / Radio Available* → **Available** (available on the road)
   - *Responding / En Route* → **Responding** or **En Route**
   - *Transporting* → **Transporting**
   - *At Hospital* → **At Hospital**
4. Click **Use suggested meanings** if offered, review every row, and click **Update**.
5. Check **Department → Settings → Call & Dispatch Settings → Default Call Statuses** to confirm the dispatch and release meanings match your workflow.

### How to Prevent It
- Run **Help → Setup Report** after creating or editing custom statuses — it automatically warns if any active status option is missing a Meaning.

---

## Responder or Unit app only shows 2 or 3 status buttons (missing buttons)

### 30-Second Check
Look underneath the status buttons in the Responder or Unit app for a **Show all statuses** link.

### Step-by-Step Fix
1. Your department has configured **Next Statuses (Status Flow)** on the member's or unit's current status ([Next Statuses](../web-app/custom-statuses#next-statuses)). This intentionally shows only the logical next steps (for example, *On Scene* after *Responding*) to reduce clutter and mis-taps.
2. To pick an out-of-sequence status (like *Out of Service* during a breakdown), tap **Show all statuses**.
3. If you want all buttons visible at all times, open **Department → Custom Statuses**, edit the status option, uncheck all **Next statuses** boxes, and save.

---

## Tapping a status button does nothing (must press and hold)

### 30-Second Check
Watch the button when pressing it — does a progress fill and 2-second countdown sweep across it?

### Step-by-Step Fix
- Your department enabled **Hold to Set Status** under **Department → Settings → Call & Dispatch Settings**. This prevents accidental pocket taps.
- Press and **hold** the button for 2 full seconds until the fill completes (releasing early cancels).
- Admins can turn this off under **Department → Settings → Call & Dispatch Settings → Hold to Set Status**.

---

## Newly created Custom Statuses aren't showing up in the mobile app

### Step-by-Step Fix
- Custom statuses are cached locally on devices for offline responsiveness.
- Have members **pull to refresh** on the Home screen, or sign out and sign back in under **Settings → Log Out** to force a fresh status-set download.
- If a unit still shows the default Resgrid statuses instead of your custom set, check **Department → Types → Unit Types**, edit the unit's type (e.g., *Engine*), and verify your custom status set is assigned in the **Custom Statuses** dropdown.
