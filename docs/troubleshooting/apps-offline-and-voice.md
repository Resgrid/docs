---
sidebar_position: 7
title: Apps, Offline Sync & Voice (PTT)
---

# Troubleshooting Apps, Offline Sync & Voice (PTT)

Use this guide to resolve offline sync issues, Push-to-Talk (PTT) audio problems, Bluetooth PTT button pairing, and shared-device session issues in the Resgrid Responder, Unit, IC, Dispatch, and BigBoard apps.

---

## Actions taken offline haven't synced (or the offline queue looks stuck)

### 30-Second Check
Open **Settings → Advanced → Storage & Sync** in the app and look at the **Pending** and **Failed / Attention needed** counts.

![Responder Storage and Sync screen displaying local database size, pending offline changes, and sync timestamps](/img/apps/responder/storage-sync.png)

### Step-by-Step Fix
1. **Normal offline behavior:** Status changes, staffing updates, call notes, checklists, fire watch rounds, tasks, and IC events are encrypted and queued on the device when connectivity drops, then sent in order once signal returns.
2. **Item waiting for Step-Up Verification:**
   - Certain actions (such as read-and-sign protocol acknowledgments when your department requires Step-Up) pause in the queue until the member verifies their identity. Tap the prompt or complete Step-Up Verification while online and the queued write submits immediately.
3. **Item rejected by the server (conflict or expired permission):**
   - Tap the failed item in **Settings → Advanced → Storage & Sync** to read the exact server reason (for example, a call was already closed or a shift trade was decided by someone else). Retry or discard the stuck item so newer actions aren't blocked.
4. **Last resort — refresh local cache:**
   - Never clear local data while important unsent actions are waiting. Once the queue is empty (`0 pending`), use **Clear local cache** under **Settings → Advanced → Storage & Sync** (or sign out and back in) to resolve stale lists or outdated department settings.

---

## Push-to-Talk (PTT) connects, but nobody can hear me (or I hear nothing)

### 30-Second Check
Check **Department → Voice & Audio** in the Web System to confirm the voice channel exists and the member is included, then verify the device's **Microphone** permission.

### Step-by-Step Fix
1. **Check Voice add-on & channel membership:**
   - PTT requires the **Push-to-Talk** add-on (or self-hosted LiveKit configuration) and at least one channel under **Department → Voice** ([Voice & Audio](../web-app/voice-audio)).
   - If a member was added after the channel was created, open **Department → Voice** and click **Resync Users**.
2. **Check OS Microphone permission:**
   - **iOS:** **Settings → Resgrid [App] → Microphone → On**.
   - **Android:** **Settings → Apps → Resgrid [App] → Permissions → Microphone → Allow while using the app**.
   - **Web / Desktop:** Click the lock/camera icon in the browser address bar (or macOS **System Settings → Privacy & Security → Microphone**) and allow microphone access.
3. **Check Audio Output routing:**
   - Inside the app's Voice panel, switch the output selector between **Speaker**, **Bluetooth**, and **Earpiece** — audio routed to an idle Bluetooth vehicle stereo or headset is the most common reason for "no sound".
4. **iOS background audio drops when screen locks:**
   - Confirm CallKeep / VoIP audio is active (do not force-swipe the app closed from the iOS app switcher). When a call or phone call interrupts audio, the app automatically rejoins the channel once the interruption ends.

---

## Bluetooth PTT button or wired headset button isn't triggering transmit

### Step-by-Step Fix
1. Open **Settings → Bluetooth / PTT Devices** inside the Responder, Unit, IC, or Dispatch app.
2. Confirm Bluetooth is enabled on the phone/tablet and the app has **Bluetooth / Nearby Devices** permission (Android 12+ requires **Nearby Devices** permission explicitly).
3. Supported BLE PTT buttons (such as AINA PTT, Inrico B01, and HYS) pair **inside the Resgrid app's scanner**, not only in the phone's system Bluetooth menu. Disconnect it from other apps that may be holding the BLE GATT connection, scan again inside Resgrid, and press the PTT button once to wake it.
4. For wired headsets or AirPods media-button PTT, confirm **Headset Media Button PTT** is enabled in the app's Voice settings.

---

## Shared tablet (Unit, IC, or Dispatch) is locked or signed in as the wrong crew

### Step-by-Step Fix
- Vehicle tablets (**Unit**), command tablets (**IC**), and workstation consoles (**Dispatch**) support **Shared Device** sessions so crews don't share personal passwords.
- If a workstation is locked by **Personal Lock** (Dispatch app), tap **Switch User / Unlock** to sign in with the oncoming dispatcher's credentials.
- In the **Unit app**, crews do not need to log out of the shared apparatus account at shift change — simply open the **Roles / Crew** card in the sidebar to unassign the outgoing crew and assign the oncoming Driver, Officer, and Firefighters.
- In **BigBoard**, the app is designed to stay signed in indefinitely on station wall displays (never logs out on brief network outages). If it drops back to the login screen, check whether an admin revoked the display account's session under **Security → Active Sessions** or changed its password.
