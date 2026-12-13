---
sidebar_position: 8
title: Incident Management Team (IMT)
---

# Empty-to-Live Guide: Incident Management Team (IMT)

This step-by-step guide takes an empty Resgrid department and configures it for a **Type 3 All-Hazards IMT, Wildland IMT, Regional Command Team, or Large-Event Incident Management Team** that deploys for multi-day or multi-week operations — often onto another agency's incident — with formal ICS command boards, IAP packages, position task qualifications, and IROC/EMAC deployment finance.

---

## How Resgrid Maps to an Incident Management Team

| Your IMT Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **ICS Sections (Command, Ops, Plan, Logs, Fin)** | **Organizational Groups** (`Groups`) | Organizes team roster by section so you can page or poll one section at a time. |
| **ICS Position Qualifications (ICT3, OSC3, DIVS…)** | **Personnel Roles + Certifications** | Drives role-based callouts and tracks NWCG / NIMS position task books and Red Card / WCT expiration dates. |
| **Standard ICS Organization Templates** | **Command Definitions** (`Department → Commands`) | Pre-built Type 3 Wildland, All-Hazards, and Planned Event command trees ready to instantiate on any incident. |
| **Live Command Board & Accountability** | **Incident Command (IC) App** | Runs tactical divisions/groups, PAR check-in timers, objectives, outside mutual-aid resources, and command transfers. |
| **IAP Forms (ICS 202–221) & Activity Logs (214)** | **Records + Incident Back Office** | Produces per-incident numbered ICS forms, compiled IAP packets, Planning periods, Logistics requests, and Demob checklists. |
| **IROC / EMAC Resource Orders & Time Reports** | **Deployment Finance** (`Business Ops`) | Links external resource orders to team rosters, captures daily time reports (DTRs) in Responder, and exports finance cost packages. |

---

## Step 1 — Core Department Foundation & Module Setup

Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)):

| Setting | Recommended Value | What It Does & How It Impacts Your IMT |
|---|---|---|
| **Organization Type** | *Incident Management Team* | Tailors Admin Assist suggestions to ICS/IMT workflows. |
| **Time Zone & 24-Hour Time** | Home jurisdiction + **24-Hour On** | Matches IAP operational period conventions (`0600–1800`, `1800–0600`). |
| **Disable Auto-Available** | **On** | Essential for multi-day deployments so assigned overhead never resets to *Available* automatically. |
| **Personnel Staffing Reset** | **Off** | Availability for mobilization is updated intentionally by team members. |
| **Modules** | Enable Calls, Mapping, Records, Incident Back Office, Documents, Calendar, Checklists, Inventory, Shifts (for operational periods), and Business Ops. | Activates the full IMT/ICS toolset. |

---

## Step 2 — ICS Sections, Position Roles, Types & Mobilization Statuses

1. **Types (`Department Menu → Types`):**
   - **Unit Types:** *Overhead Team*, *Command Trailer*, *Support Vehicle*, *Engine / Crew* (if apparatus deploy with your team).
   - **Call Types:** *Incident Assignment*, *Planned Event*, *Exercise*, *Standby*, *Mutual Aid*.
   - **Call Priorities:** *Immediate Mobilization* (Critical Alert), *Standard Assignment*, *Planned Event*.
   - **Certification Types:** Add NWCG/NIMS qualifications (*ICT3*, *OSC3*, *PSC3*, *LSC3*, *FSC3*, *SOF3*, *PIO3*, *DIVS*, *STEN*, *Red Card*, *RT-130*, *Work Capacity Test*, *ICS-300/400*).
2. **Groups (`Groups → New Group`):** Create Organizational groups for *Command*, *Operations*, *Planning*, *Logistics*, and *Finance/Admin* plus a Station group for your *Team Cache / Mobilization Point*.
3. **Roles (`Personnel → Manage Roles`):** Create one capability role per ICS position plus *Trainee* so mobilisation callouts can target exact open seats.
4. **Custom Statuses (`Department Menu → Custom Statuses`):** Assign clear **Meanings (Base Types)**:
   - **Personnel:** *Available for Assignment* (`Available`), *En Route to Incident* (`Responding`), *Checked In / Assigned* (`On Scene`), *Demobilized* (`Returning`), *Unavailable* (`Unavailable`).

---

## Step 3 — Build Reusable Command Definitions & Roll Out Apps

### 3.1 Pre-Build ICS Command Templates

Open **Department Menu → Commands** ([Command Definitions](../web-app/command-definitions)) and create reusable templates for *Type 3 Wildland*, *Type 3 All-Hazards*, and *Large Planned Event* with standard sections, divisions, and required position roles.

![Command Definitions page in the Web App showing reusable ICS command structures](/img/setup-guides/tricounty-em-command.png)

### 3.2 Deploy Apps to Overhead & Field Staff

- **IC, Deputy IC & Section Chiefs → [Incident Command (IC) App](../apps/ic):** Primary tablet workspace for managing tactical lanes, mutual-aid/outside resources, PAR check-in timers, incident objectives, tactical maps, and shift-change command transfers.
- **All Team Overhead & Trainees → [Responder App](../apps/responder):** Receive mobilization polls and dispatches, file daily ICS-214 activity logs offline, submit daily time reports (DTRs), and check team cache/go-kit checklists.
- **ICP / Command Trailer Wall → [Big Board](../apps/big-board):** Displays active incident status, checked-in personnel by section, and operational map.
- **Planning / Logistics / Finance Desks → Web System ([Incident Back Office](../web-app/incident-back-office/overview)):** Run formal operational periods, check-in/demobilization, lodging/feeding, resource requests, procurement, and cost closeout from laptops.

![Incident Command board displaying ICS lanes, Accountability (PAR) status, and Incident Objectives](/img/apps/ic/command-board.png)

---

## Step 4 — Mobilizations, IAP Forms & Incident Back Office

- **Mobilization Polls & Dispatch:** Send **Messages with Responses** (*Available for a 14-day assignment departing 0600? Yes / No / Limited*) before launching an *Incident Assignment* call targeting required ICS position roles.
- **ICS Form Definitions (`Records`):** From the **Incident Support (ICS Logistics, Finance & Administration)** pack, enable per-incident numbering and publish:
  - *Objectives & Org:* ICS 202, 203, 204, 207 (*Review Required* — Planning Section Chief reviews)
  - *Comms, Medical & Safety:* ICS 205, 205A, 206, 208, 215A
  - *Status & Logistics:* ICS 209, 210, 211, 213, 213RR, 215, 221, 260
  - *Activity & Finance:* ICS 214 (*Quick Entry* — every member per operational period), OF-286, OF-288, OF-296, SF-261.
- **Compile IAP Packets & AARs:** Compile approved forms directly into each operational period's **IAP Package**, and publish the *Exercise / AAR* pack after demobilization.

---

## Step 5 — Go-Kit Readiness, Qualification Tracking & Deployment Finance

- **Cache & Go-Kit Readiness (`Checklists` & `Inventory`):** Schedule monthly *Personal Go-Kit* checks (Personnel target), quarterly *Team Cache* audits (Group), and *Command Trailer Pre-Trip* checks (Unit). Track cache radios, laptops, printers, and satellite phones as serialized assets issued per assignment.
- **Qualification Compliance (Free — `Business Ops → Certifications`):** Map NWCG/NIMS certifications as requirements on each ICS position role in **Warn Only** mode and run the compliance report before each season.
- **External Resource Orders & Cost Recovery (Free — `Business Ops → Deployment Finance`):** Record IROC/EMAC orders under **Deployments → External Orders** to prefill the deployment roster; overhead members submit daily time reports from **Responder**; the Finance Unit Leader approves DTRs and exports PDFs + CSVs (plus [Cal OES MARS](../web-app/business-ops/cal-oes-mars) F-42 packets in California and [Field Costing](../web-app/business-ops/field-costing) after-action summaries).
- **Resgrid Relay (Optional):** Run a go-kit laptop with [Resgrid Relay](../apps/relay/use-cases.md#incident-management-teams) to bridge the host incident's command radio channel or LTE PTT talk group to Resgrid PTT and record all command traffic for the official incident log.

---

## Go-Live Verification Checklist

- [ ] **Admin Assist → Setup Report** shows zero missing status meanings and **Disable Auto-Available** is **On**.
- [ ] Every ICS position exists as a Role with NWCG/NIMS certifications linked.
- [ ] Standard *Command Definition* templates instantiate cleanly on the **Incident Command (IC)** tablet.
- [ ] ICS 202, 204, 205, 206, and 214 definitions are published with per-incident numbering.
- [ ] One tabletop exercise runs end-to-end: mobilization poll → Incident Call → IC Board → IBO Check-In → IAP Packet → DTR Approval → AAR.

Need help with offline form sync, IC board handoffs, or radio PTT? See the [Troubleshooting Hub](../troubleshooting/overview).
