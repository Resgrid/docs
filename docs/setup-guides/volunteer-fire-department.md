---
sidebar_position: 2
title: Volunteer Fire Department
---

# Empty-to-Live Guide: Volunteer Fire Department

This step-by-step guide takes a brand-new, empty Resgrid department and configures it for a **volunteer or paid-on-call fire department** — whether you operate one firehouse with 15 members or a multi-station rural district with 80+ volunteers.

*(Running a career or combination department with 24/48 or Kelly career platoons? Use [Career & Combination Fire Department](fire-department) instead.)*

---

## How Resgrid Maps to a Volunteer Fire Company

| Your Volunteer Fire Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Firehouse / Substation** | **Station Group** (`Groups`) | Holds the station's physical address, first-due geofence, and assigned members/apparatus. |
| **Qualification / Skill** | **Personnel Role** (`Personnel → Manage Roles`) | What you dispatch by and monitor readiness for (*Interior Firefighter*, *Driver/Operator*, *EMT*, *Chief Officer*). |
| **Apparatus** | **Unit** (`Units`) | Each Engine, Tanker/Tender, Brush Truck, Rescue, or Command vehicle with crew seats. |
| **County CAD Page / Alert** | **Call** (`Calls` + `Call Import`) | Created automatically from your dispatch center's email/SMS page (or manually) and pushed to phones with critical alerts. |
| **Who Is Coming / ETA** | **Personnel Status + Responder App** | Members tap *Responding to Station* or *Responding to Scene*; everyone sees live headcount, qualifications, and ETAs on the station Big Board. |
| **Who Is Available Today** | **Personnel Staffing** | Tracks *Available*, *Delayed*, *Unavailable*, or *On Duty Crew* — and lets you mute pages for unavailable members if desired. |

---

## Before You Start (10-Minute Prep)

Gather these details before opening Settings:
- Your firehouse street address(es) and the center point of your response district.
- A list of your apparatus names and types (e.g., *Engine 1*, *Tanker 1*, *Brush 1*, *Rescue 1*).
- Your member roster (names + email addresses + mobile numbers).
- Your county dispatch center's CAD paging email/text format (Active911, IAmResponding, county CAD email, or Resgrid Relay).

---

## Step 1 — Core Department Foundation

### 1.1 Configure General Department Settings
Open **Department → Settings** ([Department Settings](../web-app/department-settings)).

| Setting | Recommended Value | What It Does & How It Impacts Your Department |
|---|---|---|
| **Organization Type** | *Volunteer Fire* | Describes your agency for setup suggestions and `{{ department.type }}` workflow templates (never restricts any module). |
| **Time Zone** | Your local time zone | Controls every timestamp across call logs, schedules, daily resets, and mobile apps. |
| **Use 24-Hour Time** | **On** | Displays military time (`14:30`) consistently across alerts, logs, and station boards. |
| **Disable Auto-Available** | **Off** (or **On** if you hold long incidents) | When **Off**, a volunteer's status automatically returns to *Available* 1 hour after they tap *Responding* — helpful if volunteers forget to clear after short calls. Turn **On** if your calls routinely exceed 1 hour and you want members to stay *On Scene* until cleared. |
| **Personnel Staffing Reset** | **On** — Daily `06:00` → Meaning **Available** | Automatically clears forgotten *Unavailable* flags every morning so members don't miss daytime calls because they forgot to mark themselves back available after work or travel. |
| **Suppress (Mute) For These Staffing Levels** | Tick **Unavailable** (or leave off if you want everyone paged regardless) | When ticked, members set to *Unavailable* receive **zero** dispatch notifications — great for preventing alert fatigue when volunteers are out of town. |
| **Enable Modern Notifications** | **On** | Uses high-visibility modern emergency tones across everyone's Responder app. |
| **Default Map Center GPS Coordinates** | Decimal lat/long of your district center | Centers every map in the web system, Responder, Unit, IC, and Big Board on your first-due area. |

Click **Save** at the bottom of the page.

![Department Settings showing Organization Type, Time Zone, Disable Auto-Available, and Daily Staffing/Status Reset controls](/img/web-app/department/settings.png)

### 1.2 Turn On Only the Modules You Need First
Open **Department → Settings → Department Modules**.
- **Turn On now:** Calls/Dispatch, Mapping, Personnel, Units, Messages, Calendar, Notes, Documents, Trainings, Checklists, Records/Logs, Reports.
- **Keep Off until ready (or add-on active):** Maintenance/Work Orders (Readiness Pro), Business Ops (if you don't bill), Shifts (turn on only if you run volunteer duty-crew signups). Turning unused modules off keeps the menu clean and uncluttered for non-technical volunteers.

### 1.3 Tighten Key Security & Permissions
Open **Department → Security → Permissions** ([Security & Permissions](../web-app/security-permissions)).

| Permission | Volunteer Recommendation | Impact |
|---|---|---|
| **Create Call** | *Department Admins & Select Roles* (*Officer*, *Chief*) | Prevents accidental test dispatches by probationary members while letting officers create calls anytime. |
| **Close / Delete Call** | *Department Admins & Officers* (Delete: *Dept Admins only*) | Preserves incident history for state/NERIS reporting. |
| **View Personal Info** | *Everyone* (or *Admins & Officers* for larger districts) | Controls whether volunteers can see each other's phone numbers and addresses in Responder. |
| **Dispatch App Login / Command App Login** | *Department Admins & Officers* | Limits command board and dispatch console access to trained officers. |

---

## Step 2 — Stations, Roles, Types & Custom Statuses

### 2.1 Create Your Stations & Draw First-Due Geofences
Open **Groups → New Group** ([Groups & Stations](../web-app/groups-stations)):
1. Create one **Station** group per firehouse (e.g., *Station 1 - Main*, *Station 2 - West*), enter the street address, and assign your station captain as **Group Admin**.
2. Click **Geofence** on each station and draw its first-due response polygon on the map — this powers station-based run cards and map visibility.

### 2.2 Create Capability-Based Personnel Roles
Open **Personnel → Manage Roles → Add Role** ([Personnel & Roles](../web-app/personnel)):
- Create roles by **capability** (not rank — ranks live separately under **Department → Types → Ranks**):
  - *Chief Officer*, *Company Officer*, *Interior Firefighter*, *Exterior Firefighter*, *Driver/Operator*, *EMT / EMR*, *Fire Police / Support*, *Probationary*.
- Drag roles into priority order (**Save order**) and optionally upload role map icons so Chief and Officer pins stand out immediately on the map.

### 2.3 Configure Types & Priorities
Open **Department → Types** ([Types Configuration](../web-app/types-configuration)):
- **Unit Types:** *Engine*, *Ladder / Truck*, *Tanker / Tender*, *Brush*, *Rescue*, *Command*, *Utility*.
- **Call Types:** *Structure Fire*, *Brush / Wildland Fire*, *Vehicle Fire*, *Fire Alarm*, *Motor Vehicle Accident*, *Medical Assist*, *Gas Leak / Hazmat*, *Mutual Aid*, *Public Assist*.
- **Call Priorities:** Keep or customize four tiers — set **Emergency** and **High** to loud/critical alert tones and **Low / Routine** to gentle/non-critical alerts so routine work details don't wake the whole department at 02:00.
- **Certification Types:** *Firefighter I*, *Firefighter II*, *EVOC / Pump Operator*, *EMT / EMR*, *CPR/AED*, *Hazmat Operations*, *SCBA Annual Fit Test*.

### 2.4 Set Up Custom Statuses & Assign Meanings (Base Types)
Open **Department → Custom Statuses** ([Custom Statuses](../web-app/custom-statuses)) and load the **Fire** template, then verify every single option has a **Meaning (Base Type)**:

- **Personnel Statuses:**
  - *Standing By* (Meaning: **Available**)
  - *Responding to Station* (Meaning: **Responding**, Destination: *Stations*)
  - *Responding to Scene* (Meaning: **Responding**, Destination: *Calls*)
  - *On Scene* (Meaning: **On Scene**)
  - *Not Responding* (Meaning: **Not Responding**)
- **Unit Statuses (assigned to Engine, Ladder, Tanker, Brush, Rescue):**
  - *In Quarters* (Meaning: **In Quarters** — closest-unit dispatch measures from the firehouse)
  - *Available* (Meaning: **Available** — available on the road)
  - *Responding* (Meaning: **Responding**, Destination: *Calls*)
  - *On Scene* (Meaning: **On Scene**)
  - *Returning* (Meaning: **Returning** — counts as busy until back in service)
  - *Out of Service* (Meaning: **Maintenance** or **Unavailable** — **never** overwritten when a call closes!)

:::warning Why Meanings Matter
Never leave a custom status option on **None**. Resgrid uses the Meaning (not the button text) to count available drivers/interior firefighters, trigger low-availability alerts, prevent closing a call from putting an Out-of-Service engine back in service, and highlight units on the Big Board.
:::

![Custom Statuses list showing Personnel, Staffing, and Unit status sets with meanings configured](/img/web-app/custom-statuses/index.png)

---

## Step 3 — Apparatus, Volunteers & App Rollout

### 3.1 Add Your Apparatus (Units)
Open **Units → New Unit** ([Units](../web-app/units)):
1. Enter each unit's name, Unit Type, and assigned Station.
2. Add **Unit Roles** (crew positions), e.g., on *Engine 1*: *Officer*, *Driver/Operator*, *Firefighter 1*, *Firefighter 2* — mark *Officer* and *Driver/Operator* as required so officers immediately see when a truck is missing a driver.

### 3.2 Invite Your Members
Open **Department → Invites** (or bulk-import your roster via [Import & Migration](../web-app/import-and-migration/overview)):
1. Send email invites (or add accounts under **Personnel → Add Person**), assigning each volunteer their Station, Roles, and Rank.
2. Have every volunteer complete this **3-minute onboarding checklist**:
   - Install **Resgrid Responder** on iOS or Android and sign in ([Responder App Guide](../apps/responder)).
   - Allow **Notifications** and **Critical Alerts** (iOS) / set **Battery → Unrestricted** (Android) so emergency pages break through Do Not Disturb.
   - Open **Profile** in the Web System and **verify both Email and Mobile Number** ([Contact Verification](../web-app/contact-verification)) so backup SMS/email alerts deliver.
   - Enter their home street address (optional — enables accurate response ETAs when responding from home).

### 3.3 Mount Vehicle Tablets & Station Wall Display
- **Station Bay TV:** Run **[Resgrid Big Board](../apps/big-board)** on a monitor/TV in the apparatus bay showing Active Calls, Responding Personnel (sorted to top with roles & ETAs), Unit Statuses, and Live Map.
- **Apparatus Tablets:** Install **[Resgrid Unit](../apps/unit)** on cab tablets so crews tap *Responding* / *On Scene* / *In Quarters*, view hydrants, and run apparatus checklists.
- **Chief / Command Vehicle:** Install **[Resgrid Incident Command (IC)](../apps/ic)** on the Chief's tablet for working fires (ICS divisions, PAR accountability timers, objectives).

![Responder mobile app Home screen used by volunteers to tap Responding to Station or Responding to Scene when tones drop](/img/apps/responder/home.png)

![Big Board station wall display showing live Active Calls, Units, Personnel, and district Map](/img/apps/bigboard/home.png)

---

## Step 4 — Dispatch, CAD Import & Operations

### 4.1 Connect County CAD Paging (Call Import)
Open **Department → Settings → Call Import** ([Call Import](../web-app/call-import)):
1. Copy your department's unique **Dispatch Email Address** and ask your county dispatch center (or configure [Resgrid Relay](../apps/relay/smtp-dispatch)) to forward CAD dispatches there.
2. Select the matching **Email Format** (Active911, IAmResponding, county-specific, or Generic).
3. Under **Department → Settings → Call & Dispatch Settings**:
   - **Use shift for group dispatch:** Keep **Off** for volunteer departments (so station dispatches alert *all* members of that station, not just a scheduled shift).
   - **Unit Dispatch → Also dispatch to entire group:** Turn **On** if paging *Engine 1* should page everyone at *Station 1*.
   - **Default Call Statuses:** Dispatched → *Responding*, Released → *Available*.

### 4.2 Configure Hydrants, Check-In Timers & Protocols
- **Hydrants & Target Hazards:** Bulk-import your hydrant CSV/KML under **Mapping → Manage POIs → Import** ([Mapping](../web-app/mapping#importing-pois)) so every truck and volunteer sees hydrant locations and flow notes on their phone map.
- **Check-In Timers:** Open **Department → Settings → Check-In Timers** ([Check-In Timers](../web-app/call-checkin-timers)) and set a **20-minute PAR timer** for *Structure Fire* calls and a **45-minute Rehab timer**.
- **Run Cards (Optional):** Start with **Auto-Dispatch Off** on [Run Cards](../web-app/run-cards) until your officers trust the station geofences and unit statuses.
- **Low-Readiness Alerts:** Under **Department → Notifications** ([Notifications](../web-app/notifications)), add a rule: *Driver/Operator available < 2* → notify *Chief Officer* and *Company Officer* roles so you know immediately when driver coverage drops thin.

![Calls Dashboard showing live unit statuses, district map with hydrants and pins, and pending calls](/img/web-app/dispatch/calls-dashboard.png)

---

## Step 5 — Checklists, Training, Records & Volunteer Engagement

- **Apparatus & SCBA Checklists (Free):** Under **Readiness → Checklists** ([Checklists](../web-app/checklists)), load the *Fire Apparatus Weekly* and *SCBA Monthly* templates. If you add **Readiness Pro**, enable *Create a work order on failure* so broken lights, pump leaks, or low air cylinders open tracked repair tickets automatically ([Work Orders](../web-app/work-orders)).
- **Duty Crew Shifts (Optional):** If volunteers cover evening or weekend duty crews, create **Signup Shifts** under **Shifts** ([Shifts](../web-app/shifts)) so members claim open nights from Responder.
- **Calendar & Drills:** Schedule monthly trainings and business meetings with **RSVP enabled** under **Calendar** ([Calendar](../web-app/calendar)) so training officers see who is attending.
- **Records & NERIS Reporting:** Activate **Records** ([Records Overview](../web-app/records/overview)) with the **Quick Entry** preset (keeps incident reporting fast for volunteers) and map your call types for **NERIS** incident reporting ([Incident Reports](../web-app/records/incident-reports)).
- **Certifications & Training:** Track firefighter certs and annual SCBA fit tests under **Business Ops → Certifications** (free) with 60-day expiry reminders ([Certifications](../web-app/business-ops/certifications)), and assign the free **Member / Responder** role path in [Resgrid Academy](../web-app/trainings/academy).

---

## Go-Live Verification Checklist

Run these five checks before switching your whole volunteer roster onto Resgrid:

- [ ] Open **Help → Setup Report** — verify zero missing status meanings and valid map center coordinates.
- [ ] Send a test CAD email to your Call Import address (or create a test call manually) and confirm it appears in **Responder** with sound, map pin, and address.
- [ ] Have two officers tap *Responding to Station* and *Responding to Scene* in **Responder** and confirm they sort to the top of **Big Board**.
- [ ] Run a department [Communication Test](../web-app/communication-tests) to confirm push + SMS + email delivery across all active volunteers.
- [ ] Close the test call while *Utility 1* (or another apparatus) is *Out of Service* and verify the out-of-service truck **stays** *Out of Service*.

Need to fix a member's missing alert or status reset? Jump straight to the [Troubleshooting Hub](../troubleshooting/overview).
