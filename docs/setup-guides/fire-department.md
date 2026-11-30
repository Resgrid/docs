---
sidebar_position: 2
title: Fire Department
---

# Setting Up a Fire Department

This recipe covers volunteer, combination and career fire departments — from a single-station volunteer company to a multi-battalion career department. Differences between the two ends are called out as you go.

## What you will end up with

- Calls arriving from your dispatch centre (email or SMS page) or created by your own dispatcher, alerting the right stations, roles and units by push, SMS, email and voice.
- Live status of every member and apparatus on the dashboard, the Big Board and the apps.
- Run cards that fill the assignment automatically.
- Daily apparatus and SCBA checks, with failures turning into work orders.
- Run, training and work records with NERIS incident reports (US).
- Hydrants, occupancies, inspections and permits if you run prevention.

## 1 — Department settings

| Setting | Value |
|---|---|
| Time zone / 24-hour time | Your zone; most fire departments use 24-hour time. |
| Department address | Station 1 or the administration office. |
| Default map centre | The middle of your first-due area. |
| Staffing reset | Volunteer: **On**, daily 06:00 → *Available* (clears forgotten *Unavailable* flags). Career: off. |
| Modern notification sounds | On. |
| Modules | All on except *Maintenance* until you have Readiness Pro. |

## 2 — Types

| Type | Values |
|---|---|
| **Unit types** | Engine, Ladder / Truck, Rescue, Tender / Tanker, Brush, Command, Utility, Ambulance (if you run EMS). |
| **Call types** | Structure fire, Vehicle fire, Brush / wildland fire, Fire alarm, MVA, MVA with entrapment, Medical, Hazmat, Gas leak, Water rescue, Public assist, Mutual aid, Standby. |
| **Call priorities** | Low (routine, no sound at night), Medium, High, Emergency (full alert, overrides quiet hours). Keep the four defaults and set colours. |
| **Certification types** | Firefighter I, Firefighter II, Driver/Operator, Fire Officer I, EMT, EMR, Hazmat Ops, CPR. |
| **Document categories** | SOG/SOP, Bylaws, Apparatus manuals, Training, Forms. |
| **Note categories** | Standing orders, Road closures, Hydrants OOS, Minutes. |

## 3 — Groups & stations

- One **Station** group per firehouse with the street address; draw the **geofence** for its first-due area.
- Multi-station: an **Organisational** group per battalion or district as the parent.
- Make each station's captain a **group admin**.

## 4 — Roles

Firefighter, Interior firefighter, Driver/Operator, Officer, Chief officer, EMT/EMR, Support/Fire police, Probationary. Roles are what run cards and dispatch-by-role use — keep them about *capability*, not rank (ranks are separate).

## 5 — Custom statuses

Load the **Fire** template under Custom Statuses and trim:

- **Personnel**: Standing by · Responding to station · Responding to scene · On scene · Available at station · Not responding · Off duty.
- **Staffing**: Available · Unavailable · On call · On shift.
- **Units** (Engine/Ladder/Rescue/Tender/Brush): In quarters · Responding · On scene · Available · Returning · Out of service.

## 6 — Units

Create every apparatus with its type and station, and add **unit roles** — Engine: Driver, Officer, Firefighter ×2 (mark Driver and Officer *required*). Utility and command vehicles: a single Officer/Driver role.

## 7 — Personnel

Use **Department Settings → Invites** to invite everyone by email. Ask members to:

1. Install **Responder**, sign in, verify email and mobile number.
2. Set notification preferences (push for calls; SMS as backup).
3. Fill in their home address (ETA and closest-member logic).

Assign roles and stations; enter certifications with expiry dates.

## 8 — Security & permissions

| Permission | Volunteer | Career |
|---|---|---|
| Create calls | Admins + Officers | Admins + Dispatcher role |
| Close / delete calls | Officers / Dept admins | Dispatcher / Dept admins |
| View personal info | Everyone | Admins + Officers |
| Create shifts | Dept admins | Dept admins |
| Manage checklists / work orders | Admins + Apparatus officer role | Same |
| 2FA for admins | Dept admins | All admins |

## 9 — Dispatch

- **Call import**: forward CAD pages to the dispatch import email; choose the matching **email format** (Active911, IAmResponding, county-specific formats, or Generic).
- **Text messaging**: provision a number if members will text `responding` / `available`.
- **Dispatch settings**: *Also dispatch to entire group* on unit dispatch (volunteer); *Use shift for group dispatch* (career); default statuses dispatched → *Responding*, released → *Available*.
- **Run cards** (`Dispatch.RunCards`): *Structure fire* (High + Structure fire): L1 Engine ×2, Ladder ×1, Rescue ×1, Chief officer ×1; L2 adds Engine ×1, Tender ×1. *Brush fire*: Brush ×2, Engine ×1. *Medical*: Rescue ×1 + EMT ×2. Station-based mode; auto-dispatch **off** for volunteers until confident, **on** for career.
- **Check-in timers**: PAR 20 min on Structure fire; Rehab 45 min.
- **Protocols**: structure-fire and gas-leak protocols with questions and attachments.

### Dispatcher desk

If your members handle non-emergency work themselves (residents' texts, service calls, standbys), the free [dispatcher desk](../web-app/dispatcher-desk) offers it to whoever is covering the desk in the Dispatch app, on a phone or a console.

- **Volunteer**: sign-up *Desk* shifts with **This shift takes dispatchers**; volunteers sign in from home on their phones; keep **Emailed calls** on **Dispatch immediately** so county pages still go straight out. See [Volunteer fire walkthrough](dispatcher-desk-scenarios#volunteer-fire).
- **Career**: dispatch-only A–D shifts with a desk supervisor, **Minimum on desk** 2 and staggered lunches with **Plan breaks**. See [Career fire / EMS walkthrough](dispatcher-desk-scenarios#career-fire-ems).

## 10 — Readiness: checklists, work orders, inventory

- **Checklists** (free): from templates — *Fire apparatus daily* (Unit, each shift or daily 07:00, window 120 min, critical items brakes/lights/pump), *Fire apparatus weekly*, *SCBA weekly* (Serialized equipment, witness required), *Station facility monthly*.
- **Work orders** (Readiness Pro): enable Maintenance; preventive schedules per apparatus (annual pump test, ladder test, oil change every 250 hours by meter); *Create a work order on failure* on the daily checklist; operations policy with a $500 approval threshold.
- **Inventory**: SCBA packs, cylinders, TICs, radios and gas meters as serialized assets; foam, absorbent, medical supplies as bulk with reorder points; turnout gear kits issued to members.

## 11 — Records

- Enable `Records.System` and **activate**. Locked types cover Run, Training, Work, Meeting. Preset: *Quick entry* for volunteers, *Review required* for career (officer reviews).
- **NERIS** (US): enter entity ID and credentials, map every call type in the crosswalk, auto-submit after the first few are checked.
- **Prevention**: hydrants (import from the water utility), occupancies for target hazards, inspection programs if you have a bureau, permits (burn, fireworks), CRR activities for accreditation.
- **Analytics**: set turnout target 80 s and travel target 240 s (NFPA 1710) or your standard of cover.

## 12 — Communication and engagement

- **Shifts**: signup *duty crew* shifts (volunteer) or assigned platoon shifts (career).
- **Calendar**: trainings with RSVP; business meetings.
- **Trainings**: annual refreshers with quizzes.
- **Notifications**: *Driver/Operator available < 2* → officers; *Unit out of service* → chief.
- **Workflows**: *High/Emergency call* → email chief + Discord; *Certification expiring* → member + training officer.
- **Communication tests**: monthly all-call page test.
- **Chat**: department and station channels; incident channels are automatic.

## 13 — Business Ops

- **Certifications** (free): add FF1/FF2, Driver/Operator, Hazmat Ops, FO1, NREMT/state EMT and BLS from the template gallery plus NFPA 1911 pump and aerial tests for apparatus; role requirements *Firefighter* = FF1 + Hazmat Ops + (EMT **or** Paramedic), *Engineer* = DO-Pumper; start in **Warn only**, notify 60/30/14/7 days, move to **Enforce** after a year.
- **Deployment Finance** (free): every strike team or mutual-aid assignment as a deployment (*Cost recovery*), created by recording the resource order under **Deployments → External orders** (accepted fills seat the roster); crews file daily time reports in the Responder / Unit apps, an officer approves them, the DTR PDFs and time CSV go into the reimbursement package.
- **Cal OES MARS** (Business Ops, California): agency profile verified each January, F-5 drafted from units, Salary Survey and Administrative Rate submissions, agreements per classification, one F-42 per request after each assignment, expense claims for lodging and meals, reconcile every MARS invoice.
- **Invoicing** (Business Ops): a rate card for cost recovery — *Hazmat response* (hourly unit, hazmat units, 2-hour minimum), *False alarm fee*, *Standby* — billing profiles for businesses and property managers; online payments if the treasury allows.
- **Field costing** (Business Ops): resource cost profiles for apparatus, role-default compensation per rank; a cost run after each deployment to compare with the reimbursement.

See the [Business Ops overview](../web-app/business-ops/overview) for what is free and what needs the add-on.

## 14 — Workforce Pro

- **Seats** ([Workforce Pro seats](../web-app/workforce-pro/seats.md)): every officer who assigns or verifies work, reviews apparatus checks or signs off shift logs, plus the career and part-time members whose exposures you track. Firefighters who only complete their own tasks and write in the log need no seat.
- **Tasks** ([Tasks](../web-app/workforce-pro/tasks.md)): a *Station duties* category next to the built-in ones; *Corrective action* needs verification by a different member, a signature and escalates to the Captain role after 4 hours overdue. A weekly recurring *SCBA bottle and mask check* for each station group, and *Open a Workforce Pro task on failure* on the critical items of the apparatus daily check.
- **Supervisor review** ([Supervisor review](../web-app/workforce-pro/supervisor-review.md)): on the apparatus daily check, review *Runs with a failed item* by the Captain role within 720 minutes with an *Attest (L1)* approval; captains work the **My reviews** inbox each morning.
- **Shift logs** ([Shift logs](../web-app/workforce-pro/shift-logs.md)): one log per station per shift day of the platoon shift (career) or daily at 07:00 (volunteer); the crew lead signs the handover, the incoming crew acknowledges it, and the battalion chief marks finalized logs reviewed.
- **Wellness** ([Wellness & Exposures](../web-app/workforce-pro/wellness.md)): carcinogen and critical-incident entries suggested after calls flagged for exposure (structure fires, vehicle fires), with exposure cases for bloodborne-pathogen exposures.

See the [Workforce Pro add-on](../web-app/workforce-pro/index.md) for prices (per pack of 25 members) and [who needs a seat](../web-app/workforce-pro/index.md#who-needs-a-seat).

## Using Resgrid Relay

Relay connects the equipment your county already uses to Resgrid. **Tone detect** listens to a scanner for each station's paging tones and creates a call with the voice dispatch attached; **SMTP dispatch** turns CAD email sent to addresses on your own domain into calls for the department or one station; a **radio bridge** puts your fireground channel on Resgrid PTT so officers on the apps hear and talk with crews; and **dispatch tone-out** reads each new call aloud on a PTT channel. Give each station one call-creating source: tone detect where the county does not email that station, SMTP dispatch where it does. Both covering the same station means each page creates its own call. See [Relay for fire departments](../apps/relay/use-cases.md#fire-departments).

## First-week checklist

- [ ] Every member verified email + mobile and installed Responder
- [ ] Every apparatus created with roles; Unit app on each tablet
- [ ] A test call dispatched to a test group and received on all channels
- [ ] Run card test/simulate matches expectations
- [ ] Daily apparatus checklist scheduled and running
- [ ] Records activated; one Run record finalized end-to-end
- [ ] Security permissions reviewed; 2FA on for admins
- [ ] Certification types added and role requirements set (Warn only)
- [ ] One external order recorded under Deployments → External orders, with a test time report approved on its deployment
