---
sidebar_position: 8
title: Shifts, Readiness & Records
---

# Troubleshooting Shifts, Readiness & Records

Use this guide when shift dispatches hit the wrong crew, recurring checklists don't appear, failed inspections don't open work orders, or Records and Inventory actions are blocked.

---

## Dispatching a Station/Group paged the wrong people (or nobody at all)

### 30-Second Check
Open **Department → Settings → Call & Dispatch Settings → Group Dispatch** and check **Use shift for group dispatch**.

### Step-by-Step Fix
1. When **Use shift for group dispatch** is **On**, dispatching a group (like *Station 1*) **only alerts members assigned or signed up on today's shift for that group**.
   - If nobody is scheduled on today's shift for *Station 1*, **nobody gets paged**!
   - Verify today's roster under **Shifts → Schedule / Day Board** ([Shifts](../web-app/shifts)).
2. For **volunteer departments** where everyone in a station should be alerted regardless of shifts, keep **Use shift for group dispatch** **Off**.

---

## A shift sign-up, trade, or vacancy fill was blocked

### Step-by-Step Fix
1. **Labor / Rest Rule block:**
   - Read the finding banner shown on screen (for example, exceeding maximum consecutive hours or insufficient rest between shifts).
   - If the rule is set to **Require reason**, type a clear explanation and submit again.
   - If the rule is set to **Block**, only a supervisor holding **Override labor rules** (**Department → Security → Permissions**) can override it with an audited reason ([Shifts → Labor Rules](../web-app/shifts#labor-rules)).
2. **Enforced expired certification:**
   - If a shift position requires a role whose mandatory certification is expired under **Enforce** mode, update the member's certification under **Business Ops → Certifications** before assigning them.
3. **Shift trade requires supervisor approval:**
   - Check **Shifts → Trades** — trades stay pending until an administrator or shift supervisor approves them (and check **Trade Ledger** rules if maximum owed hours are capped).

---

## "Each Shift" checklists aren't generating due runs

### 30-Second Check
Open **Shifts → Workshifts** ([Workshifts](../web-app/workshifts)) and check whether an active **Workshift** is configured for that station/unit.

### Step-by-Step Fix
1. Checklists scheduled to run **Each Shift** (like daily ambulance narcotics checks or apparatus shift checks) rely on **Workshifts** to know when each shift starts and ends.
2. Create a matching Workshift for each platoon/shift boundary, then open **Readiness → Checklists → Schedules** ([Checklists](../web-app/checklists)) and confirm the checklist schedule is **Active** and linked to the right targets (Units, Groups, or Serialized Equipment).

---

## A failed checklist item didn't create a Work Order or place the unit Out of Service

### Step-by-Step Fix
1. **Readiness Pro required for Work Orders:**
   - Automatic work-order creation requires the **Readiness Pro** add-on AND the **Maintenance** module turned on under **Department → Settings → Department Modules**.
2. **Check the checklist definition switches:**
   - Open **Readiness → Checklists → Edit** on the checklist and confirm **Create a work order on failure** and/or **Place unit out of service on critical failure** are ticked, AND that the specific failed question is marked as a **Critical** item.
3. **Supervisor Review hold (Workforce Pro):**
   - If a **Supervisor Review** policy requires review on failed runs, check **My Reviews** to acknowledge or trigger corrective action.

---

## Controlled-substance inventory move or count is blocked

### Step-by-Step Fix
- Items flagged as **Controlled Substances** under **Inventory** require a **second member (witness)** to attest every movement, issuance, or count ([Inventory](../web-app/inventory)).
- Make sure the acting user holds the **Adjust Inventory** (or **Manage Controlled Substances**) permission and that a second active member signs the witness step (a user cannot witness their own transaction).

---

## A Record is missing, read-only, or cannot be edited

### Step-by-Step Fix
1. **Draft vs. Under Review vs. Finalized:**
   - Once a record is **Submitted for Review** or **Finalized**, regular authors cannot edit it directly. Reviewers can **Return** a submitted record for revision; finalized records require an **Amendment** by someone holding **Amend Finalized Records** ([Records Overview](../web-app/records/overview)).
2. **Group-scoped Records:**
   - If your department enabled **Group Scoping** in **Records → Settings**, members can only view records belonging to their own group unless they hold **View records from other groups**.
3. **Legal Hold:**
   - A record under an active **Legal Hold** cannot be modified or deleted until an authorized administrator lifts the hold under **Records → Legal Holds**.
4. **Restricted / ADP sections:**
   - Narrative or involved-person sections marked **Restricted** require **View restricted sections** permission (and **Step-Up Verification** if Advanced Data Protection is enabled).
