---
sidebar_position: 14
title: Contract Services Provider
---

# Empty-to-Live Guide: Contract Services Provider

This step-by-step guide takes a brand-new, empty Resgrid department and sets up the **complete operational and commercial contracting workflow** for organizations that deploy crews, engines, or specialized teams under contract and bill for their work — including **wildland fire contractors (engines, hand crews, water tenders, dozers, fallers), private fire-protection and standby companies, contract ambulance and event-medical operators, and specialized industrial rescue contractors**.

Every relevant core module (included free on every Resgrid plan) and optional **Paid Add-On** — especially **Business Ops** (Rate Schedules, Contracts, Quotes/Bids, Deployment Wizard, Invoicing, Online Payments, Cal OES MARS, and Labor & Field Costing), **Readiness Pro**, **Workforce Pro**, **LMS**, and **Push-to-Talk (PTT) / Relay** — has its own dedicated section explaining **why it is valuable for a contracting company**, **how to configure it**, and where to read the full setup & usage guide.

*(For specialized fire, ambulance, or site-security dispatch details, pair this guide with [Career & Combination Fire](fire-department), [Private EMS & IFT](private-ems-transport), or [Security & Facilities](security-and-facilities).)*

---

## How Resgrid Maps to Contract Services Operations

| Your Contracting Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Home Base / Equipment Yard / Staging Base** | **Station Groups** (`Groups`) | Stores physical yard/shop addresses, geofences, station apparatus, and stockrooms. |
| **Crew Division / Hand Crew / Strike Team** | **Organizational Groups** (`Groups`) | Organizes logical crew divisions (*Engine Division*, *Type 2 IA Hand Crew*, *Event Medics*) without requiring a physical address. |
| **Agency / Client (USFS, VIPR, Utility, Promoter)** | **Contact + Billing Profile** (`Contacts`, `Invoicing`) | Holds AP email, payment terms (Net 30/45), tax rules (including multi-component GST/PST), and default rate schedule. |
| **Season Rate Agreement / VIPR / EERA Schedule** | **Rate Schedule** (`Business Ops → Rate Schedules`) | Encodes explicit hourly/daily/mileage rates, OT bands (0–8h, 8–14h, 14h+), rounding, minimums, and night/hazard premiums. |
| **Standing Agreement & COI / Bond / SAM Vault** | **Contracts & Compliance** (`Business Ops → Contracts`) | Links each agency/client contract to its rate schedule, submission email, and required compliance documents with expiry warnings. |
| **Quote / Resource Order (IROC, VIPR, EMAC)** | **Bids → Deployment Wizard** or **External Orders** | Turns an accepted quote or agency order into the Dispatch Call, Deployment, Certified Roster, and Calendar entry in one step. |
| **Daily Time Report (DTR), Mileage & Receipts** | **Responder / Unit App → Deployments** | Field crews log daily hours, unpaid breaks, odometer/engine hours, and receipt photos — even offline in remote fire camps — with dual signatures. |
| **Billing Packet & True Job Margin** | **Invoicing + Field Costing** | Previews billable charges, sends PDF invoices + backup packets, accepts Stripe/ACH/check payments, and compares actual crew/fleet cost against revenue. |

---

## Step 1 — Department Identity, Modules, Terminology & Role Separation

### 1.1 Configure Department Settings & Operating Defaults
Open **Department Menu → Department Settings** ([Department Settings](../web-app/department-settings)):

| Setting | Recommended Value | What It Does & How It Impacts Your Company |
|---|---|---|
| **Organization Type** | *Contract Services* (or *Wildland Fire*, *Private EMS*) | Tailors Admin Assist checks and starter templates to contracting workflows. |
| **Time Zone & 24-Hour Time** | Home office zone + **24-Hour On** | Standardizes shift tickets, Daily Time Reports (DTRs), and IROC/VIPR dispatch timestamps in 24-hour military time. |
| **Disable Auto-Available** | **On** | Critical for contractors: prevents deployed crews on 14-day assignments from resetting back to *Available* after 1 hour. |
| **Security Policy** | Require **2FA / MFA** for Operations Managers & Billing Staff | Protects client contracts, employee pay rates, invoicing data, and Stripe payout configuration. |

### 1.2 Modules, Terminology & Clean Duty Separation
Follow **[Customizing Terminology & Modules](../how-tos/terminology-and-modules)** and **[Configuring Security, Permissions & Access](../how-tos/security-and-permissions)**:
- **Modules:** Turn **On** Dispatch, Units, Personnel, Shifts, Mapping, Checklists, Inventory, Records, Business Ops, Documents, and Calendar.
- **Terminology (Optional):** Rename *Stations* → **Yards / Bases**, *Calls* → **Deployments / Assignments**, or *Members* → **Crew**.
- **Security & Permissions (Separate Field Ops from Office Billing):**
  - **Operations Managers / Superintendents:** Grant *Manage Deployments*, *Approve Time Reports*, *Create Call*, and *Manage Shifts*.
  - **Office / Billing Administrators:** Grant *Manage Bids, Contracts & Invoicing* and *Manage Certifications*.
  - **Company Owners / Executives:** Grant *Department Admin* + *View Invoicing* + *View Labor & Field Costing*.
  - **Crew Bosses / Engine Bosses:** Grant *Group Admin* for their assigned crew/yard and *Log Unit Status*.

---

## Step 2 — Yards, Crew Divisions, Roles, Apparatus & Mobile Apps

### 2.1 Create Yards (Station Groups) & Crew Divisions (Organizational Groups)
Follow **[Creating Groups & Stations](../how-tos/groups-and-stations)**:
1. Create a **Station Group** for each physical equipment yard, shop, or regional base (*Main Yard — Medford*, *Northern Base — Missoula*) with its street address and geofence. Assign apparatus and stockroom inventory to the yard where they stage.
2. Create **Organizational Groups** for mobile divisions that move from incident to incident (*Type 6 Engine Division*, *Water Tender Division*, *20-Person Hand Crew*, *Event Standby Medics*), naming each division superintendent as **Group Admin**.
3. **Subcontractors and agency resources:** Put engines or medics you do not own in a separate group with **External resources** ticked, and turn on **Use own resources first**. Your boards then show the fleet you can bill for, and run cards use the others only when your own runs out. See [External & Mutual-Aid Resources](../how-tos/external-resources).

### 2.2 Set Up Qualification Roles, Unit Types, Call Types & Custom Statuses
Follow **[Creating & Assigning Personnel Roles](../how-tos/roles-and-assignments)**, **[Configuring Call Types, Priorities & Templates](../how-tos/types-priorities-and-templates)**, and **[Setting Up Custom Statuses & Meanings](../how-tos/custom-statuses-and-meanings)**:
- **Personnel Roles (used both for mobilization and mandatory certification checks!):**
  - *Wildland:* `ENGB` (Engine Boss), `CRWB` (Crew Boss), `FFT1` (Squad Boss), `FFT2` (Firefighter), `Tender Operator`, `EMT-F`, `Operations Manager`, `Billing Admin`.
  - *Private Standby / Medical / Rescue:* `Lead Paramedic`, `EMT`, `Safety Standby Tech`, `Rescue Tech`, `Site Supervisor`.
- **Unit Types:** *Type 3 Engine*, *Type 6 Engine*, *Tactical Water Tender*, *Crew Carrier*, *Support Pickup*, *Event Ambulance*, *Rescue Trailer*.
- **Call Types:** *Wildland Resource Order*, *Prescribed Burn / Rx*, *Standby / Event Protection*, *Industrial Turnaround Standby*, *Emergency Mobilization*, *Pre-Season Inspection*.
- **Custom Statuses (with Exact Base Types):**
  - **Personnel:** *Available for Dispatch* (`Available`), *Mobilizing* (`Responding`, Destination: *Calls*), *Deployed / On Assignment* (`On Scene`), *R&R / Mandatory Rest* (`Unavailable`), *Off-Season* (`Unavailable`).
  - **Units:** *Available (Ready in Yard)* (`Available`), *En Route to Incident* (`Responding`, Destination: *Calls*), *Assigned / On Fireline* (`On Scene`), *Demobilizing* (`Returning`), *Out of Service / Red-Tagged* (`Maintenance`, Note **Required**).

### 2.3 Add Apparatus, Invite Seasonal/Core Crews & Roll Out Apps
Follow **[Adding Units & Crew Roles](../how-tos/units-and-crew-roles)** and **[Adding & Inviting Users](../how-tos/adding-and-inviting-users)**:
- Add every engine, tender, crew carrier, and support truck with exact seat roles (*Engine Boss*, *Driver/Operator*, *FFT2*) so crew staffing and billing tie directly to each vehicle.
- Use **Bulk CSV Import** at the start of fire/event season to onboard dozens of seasonal crew members in minutes, and verify every member's mobile number and email ([Contact Verification](../web-app/contact-verification)).
- **Deploy the right apps to every role:**
  - **Every Crew Member → [Responder App](../apps/responder):** Availability toggles, mobilization alerts, personal certifications, and individual Daily Time Reports (DTRs) — works offline in remote camps.
  - **Every Engine / Tender / Crew Carrier → [Unit App](../apps/unit):** Whole-crew apparatus DTRs, vehicle odometer/engine-hour/fuel usage, pre-trip mobilization checklists, and live GPS tracking.
  - **Strike Team / Task Force Leaders → [Incident Command (IC) App](../apps/ic):** Multi-crew field accountability and tactical board on large contract assignments.
  - **Home Office Dispatch & Yard Wall → [Dispatch App](../apps/dispatch) + [Big Board](../apps/big-board):** Live board showing every deployed engine, crew assignment, remaining 14-day assignment countdown, and yard availability.
    - *Show the work you have now:* on **Mapping → Layers**, set the areas of active contracts to **Show** on call maps and finished ones to **Hide**. See [Clear a crowded map](../how-tos/map-layer-visibility).

---

## Step 3 — Core Operational Features for Contractors (Included Free)

These essential contracting tools are **included free on every Resgrid plan** (no paid add-on required):

### 3.1 Enforced Crew & Apparatus Certifications (Included Free)
**Why it matters for Contractors:** An agency inspector at fire camp or an industrial site gate will reject an engine or hand crew on arrival if even one person's Red Card, RT-130, Work Capacity Test, CDL, or vehicle DOT inspection has expired — costing you thousands in lost mobilization and daily guarantee revenue.

**How to configure it:** Open **Business Ops → Certifications** ([Certifications](../web-app/business-ops/certifications)):
1. **Load from the Template Gallery:** Pick pre-built regional certification templates:
   - *Wildland:* NWCG `FFT2`, `FFT1`, `CRWB`, `ENGB`, `DIVS`, Red Card, Annual `RT-130`, Work Capacity Test (Pack Test), First Aid/CPR.
   - *Private Fire / EMS / Standby:* FF1/FF2, Driver/Operator, NREMT + State Licenses, BLS/ACLS, Confined-Space/HAZWOPER.
   - *Fleet & Drivers:* CDL Class A/B, DOT Medical Card, Annual MVR Review, DOT Vehicle Inspection, Registration, Insurance, NFPA Pump Test.
2. **Enforce on Seat Roles & Units:** Map required credentials to each Personnel Role (e.g., *Engine Boss* = `ENGB` + `RT-130` + `WCT` + `CDL`) and each Unit Type (*Type 6 Engine* = `DOT Annual` + `Insurance` + `Pump Test`) and set enforcement to **Enforce** so mobilization workflows flag unqualified seats in red *before* trucks roll out of the yard.
3. **Automate Expiry Alerts:** Turn on holder warnings at **60 / 30 / 14 / 7 days**, enable the nightly office compliance digest, and check the **Compliance Report** every Monday before dispatching crews.

![Certifications Compliance Report highlighting expiring and non-compliant crew and vehicle credentials before mobilization](/img/web-app/certifications/compliance-report.png)

*Full setup & usage guide:* [Certifications](../web-app/business-ops/certifications)

### 3.2 Free Deployment Finance, External Resource Orders & Offline Field DTRs (Included Free)
**Why it matters for Contractors:** Even before you activate automated invoicing, Resgrid includes free **Deployment Finance** so field crews can stop losing paper shift tickets (OF-288 / OF-297) and soggy gas receipts in truck cabs.

**How to configure it:** Open **Business Ops → Deployments** ([Deployment Finance](../web-app/business-ops/deployment-finance)):
1. **Create Deployments from Agency Resource Orders:** For agency resource orders without a prior quote (IROC, VIPR, EMAC, or utility standby dispatch), open **Business Ops → Deployments → External Orders → New External Order** and enter the agency order number (`E-142`), incident name, and assigned units/crew. Resgrid creates the linked Dispatch Call and Deployment automatically.
2. **Capture Daily Time Reports (DTRs), Equipment Usage & Receipts Offline:**
   - Crew members submit individual rows from **[Responder](../apps/responder)**, or Engine/Crew Bosses submit whole-crew apparatus DTRs from **[Unit](../apps/unit)** covering *Deployment*, *Standby*, and *Travel* hours, unpaid meal breaks, mileage, no-clear-8 flags, vehicle odometer/engine-hour/fuel usage, and photographed receipts — even with zero cell signal.
   - Crew bosses sign digitally as contractor and capture the agency/client supervisor's signature right on the tablet; Operations Managers review and approve (or void with reason) from the Web System.
3. **Generate the Mobilization Packet:** From the deployment's **Files** tab, export the **File Manifest PDF** containing your roster, crew qualifications, and vehicle documents for check-in at incident base.

*Full setup & usage guide:* [Deployment Finance](../web-app/business-ops/deployment-finance) · [Signatures](../web-app/signatures/index.md)

### 3.3 Mobilization Checklists, Inventory, Shifts & Pre-Deployment Readiness (Included Free)
**Why it matters for Contractors:** Ready-to-roll apparatus, complete cache kits (chainsaws, hose packs, shelters, medical bags), and accurate on-call availability rosters let you accept short-notice agency resource orders inside a 2-hour mobilization window.

**How to configure it:**
1. **Mobilization & Pre-Trip Checklists (`Checklists`):** Build a *Pre-Mobilization Truck & Equipment Inspection* (signed by Engine Boss) and a *Demobilization Restock & Damage Check* linked to every unit type.
2. **Equipment & Cache Inventory (`Inventory`):** Track fire shelters, Nomex PPE, chainsaws, Mark-3 pumps, radios, and expendable medical supplies by yard and by engine, with low-stock alerts so nothing is missing when a resource order hits.
3. **Availability Roster & Callbacks (`Shifts` & `Callbacks`):** Follow **[Shifts & On-Duty Rosters](../how-tos/shifts-and-schedules)** to run **Signup Shifts** for seasonal availability windows (e.g., *Available for 14-Day Dispatch — Week of July 15*) and use [Callbacks & Emergency Recall](callbacks-and-emergency-recall) to fill emergency crew seats in minutes.
4. **Incident & Safety Records (`Records`):** Record field incidents, vehicle near-misses, and crew debriefs under [Records](../web-app/records/overview).

*Full setup & usage guide:* [Checklists](../web-app/checklists) · [Inventory](../web-app/inventory) · [Shifts](../web-app/shifts) · [Callbacks & Emergency Recall](callbacks-and-emergency-recall)

### 3.4 Announcements & Contractor Readiness
**Why it matters:** Seasonal crews change all the time, work under other agencies' rules and live in camps without a notice board.

- **[Announcements](../web-app/announcements):** Publish *Agency requires long sleeves on all lines from today* for the crews on that contract, with an end date at demobilization.
- **[Turnout time per status](../web-app/custom-statuses#turnout-time):** Add a status such as *Standby, crew in camp* `900` for equipment that waits with its crew nearby, so that you never promise a client a faster start than you can deliver. The longest time is 1800 seconds.
- **[Contact Method Verification](../web-app/contact-verification):** Seasonal workers change numbers each year. Verification at onboarding prevents an unanswered mobilization.

---

## Step 4 — Optional Paid Add-Ons Valuable for Contract Services Providers

Manage optional add-ons under **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)). For contract services companies, **Business Ops** is the centerpiece commercial suite that turns field operations directly into fast, accurate revenue and real-time profit visibility.

### Paid Add-On: Business Ops — Rate Schedules, Standing Contracts & Compliance Vault — *Essential for Contractors*
- **Value for Contract Services Providers:** Eliminates error-prone spreadsheets, missed overtime/hazard premiums, and delayed agency payments caused by expired Certificates of Insurance (COIs) or misapplied VIPR/EERA contract rules. Every quote, shift ticket, and invoice automatically enforces the exact contract terms you signed with each agency or corporate customer.
- **How to configure it:**
  1. **Activate Business Ops:** Switch on **Business Ops** under **Department Menu → Subscription & Billing**.
  2. **Client Contacts & Billing Profiles (`Contacts` + `Invoicing`):** Create each agency, utility, or event promoter as a *Location or Company* contact with their Accounts Payable email, then configure their **Billing Profile** (Net 30/45 payment terms, tax rules including multi-component GST/PST, default ad-hoc rate card, and default Rate Schedule).
  3. **Company Compliance Vault (`Business Ops → Contracts → Compliance`):** Upload your COI, Workers' Compensation clearance, SAM registration / UEI / CAGE code, state business licenses, and surety bonds with **30-day renewal reminders** so Resgrid warns you *before* a compliance gap blocks an invoice.
  4. **Build Rate Schedules (`Business Ops → Rate Schedules`):** Create one schedule per agency/season (next year, just **Clone** and bump the effective date):
     - **Policy Rules:** 30-minute rounding, consecutive-hours OT basis, 4-hour cancellation minimum, 8-hour unsafe stand-down guarantee, 12-hour travel cap, no-clear-8 carryover, and agency-supplied fuel deductions.
     - **Premiums:** Flat hourly adders for *Night*, *Hazard*, and *Lead/Supervisor*.
     - **Rate Entries:** Personnel by certification code (`FFT2`, `ENGB`, `PARAMEDIC`) across Regular / OT1 / OT2 bands, crew family daily tiers, apparatus daily + mileage (with free miles/km), equipment daily rates, and mobilization/demobilization fees.
  5. **Activate Standing Contracts (`Business Ops → Contracts`):** Create one *Standing Arrangement* contract per agency/client tying together its Rate Schedule, AP submission email, max deployment days, mobilization response window, and required milestone documents (COI at start, signed DTR daily, full packet at invoice).
- **Full setup & usage guide:** [Business Ops Overview](../web-app/business-ops/overview) · [Rate Schedules](../web-app/business-ops/rate-schedules) · [Contracts & Compliance](../web-app/business-ops/contracts-and-compliance)

### Paid Add-On: Business Ops — Quotes (Bids) & One-Step Deployment Wizard
- **Value for Contract Services Providers:** Cuts quoting time from hours to minutes and eliminates double data entry between sales/office and dispatch. The moment a client approves your quote, one guided wizard checks every crew member's certifications and schedule conflicts, locks in agreed pricing, and builds the entire operational deployment automatically.
- **How to configure & use it:**
  1. Open **Business Ops → Bids → New**, pick the customer and standing contract, add line items straight from the Rate Schedule (crew × hours/day × days, engine, estimated mileage, mobilization fee), and click **Send Bid** as a branded PDF.
  2. When awarded, click **Mark as Accepted → Schedule Deployment Call**.
  3. Step through the **Deployment Wizard** — review automatic certification and double-booking checks, seat personnel onto units, confirm rates/premiums, and click finish to generate the **Dispatch Call**, **Deployment**, **Roster**, and **Calendar Event** simultaneously.

![Deployment Wizard turning an accepted bid into a certified roster, assigned apparatus, locked pricing, and live dispatch call](/img/web-app/bids/wizard.png)

- **Full setup & usage guide:** [Bids & Deployment Wizard](../web-app/business-ops/bids-and-deployment-wizard)

### Paid Add-On: Business Ops — Contractor Billing, Invoice Packets, Stripe Online Payments & Cal OES MARS
- **Value for Contract Services Providers:** Cuts weeks off your billing cycle and stops agencies from bouncing incomplete invoices. Instead of manually assembling 60 pages of PDFs after demobilization, Resgrid prices every approved DTR and mileage entry against the contract's Rate Schedule, bundles the invoice with signed shift tickets, receipts, and compliance docs into one packet, lets private clients pay online by card/ACH, and exports state-specific packets like **Cal OES MARS**.
- **How to configure it:**
  1. **Billing Identity & Online Payments (`Business Ops → Invoicing → Settings`):** Enter your legal entity name, remit-to address, tax registration numbers, SAM UEI/CAGE/WCB account, invoice footer, and connect **Stripe** if private/commercial customers pay by card or ACH.
  2. **Charge Preview → Generate Invoice:** Weekly (or at demobilization), open the deployment's **Billing** tab to inspect every auto-calculated charge, fix any unpriced lines, and click **Generate Invoice**.
  3. **Send with Full Backup Packet:** Review the draft invoice and click **Send with Packet** to deliver the invoice plus signed DTR PDFs, receipts, and required contract milestone attachments straight to the contract's AP email.
  4. **Aging & Cal OES MARS:** Review **Invoicing → Aging** weekly, enable an *Invoice Overdue* workflow to the owner, and — if you contract with California OES — enable the **Cal OES MARS** billing packet generator.

![Invoicing Settings screen showing company billing details, tax configuration, and Stripe online payment integration](/img/web-app/business-ops/online-payments.png)

![Invoicing list tracking draft, sent, overdue, and paid contractor invoices across active deployments](/img/web-app/invoicing/index.png)

- **Full setup & usage guide:** [Contractor Billing](../web-app/business-ops/contractor-billing) · [Invoicing](../web-app/business-ops/invoicing) · [Online Payments](../web-app/business-ops/online-payments) · [Cal OES MARS](../web-app/business-ops/cal-oes-mars)

### Paid Add-On: Business Ops — Labor & Field Costing & Pay Data Reporting (True Job Margin)
- **Value for Contract Services Providers:** Knowing what you *billed* isn't enough — you need to know whether a 14-day assignment actually made money after overtime, employer burden (taxes/workers' comp), per diem, fuel, and apparatus wear. Labor & Field Costing shows estimated margin *before* you send a bid and actual margin *before* you finalize the invoice.
- **How to configure it:**
  1. Open **Business Ops → Labor & Costing** and enter employee compensation profiles (base hourly/daily rates, overtime rules, burden percentage) and apparatus/equipment operating cost profiles (daily ownership + per-mile/hour rate).
  2. Run **Estimate Bid Cost** on quotes to protect your target margin, and run **Calculate Deployment Cost** on active/completed deployments to compare actual crew + vehicle cost side by side against billed revenue.
  3. If your business operates in jurisdictions with statutory payroll/pay-data filings, configure **Pay Data Reporting** directly from your workforce profiles.

![Deployment Cost Run comparing actual crew labor, burden, and apparatus operating costs against billed contract revenue](/img/web-app/workforce/cost-run.png)

- **Full setup & usage guide:** [Labor & Costing](../web-app/business-ops/workforce) · [Field Costing](../web-app/business-ops/field-costing) · [Pay Data Reporting](../web-app/business-ops/pay-data-reporting)

### Paid Add-On: Readiness Pro (Fleet Work Orders, Engine-Hour PM & Equipment Service)
- **Value for Contract Services Providers:** A broken pump or overdue DOT/service check on a remote incident takes an engine out of pay status immediately. Readiness Pro ties failed mobilization checklists straight to tracked **Work Orders**, schedules mileage and engine-hour preventive maintenance automatically from field DTR odometer updates, and tracks serialized equipment calibration/service routes.
- **Full setup & usage guide:** [Work Orders](../web-app/work-orders) · [Equipment Service](../web-app/equipment-service)

### Paid Add-On: Workforce Pro (Officer Check Reviews, Shift Handovers, Time & Pay & Smoke/Injury Exposures)
- **Value for Contract Services Providers:** Gives field superintendents structured **Shift Handover Logs** across multi-shift deployments, **Supervisor Review** sign-off queues for critical apparatus/safety checks, **Wellness & Exposures** logs for wildland smoke/heat/injury and OSHA reporting, and **Time & Pay** exports for payroll processing.
- **Full setup & usage guide:** [Workforce Pro Overview](../web-app/workforce-pro/index.md) · [Shift Logs](../web-app/workforce-pro/shift-logs) · [Time & Pay](../web-app/workforce-pro/time-and-pay) · [Wellness & Exposures](/web-app/personnel/my-exposures)

### Paid Add-On: LMS Add-On & Push-to-Talk (PTT) / Resgrid Relay
- **LMS Add-On:** Automates annual **RT-130 Wildland Fire Safety Refreshers**, company safety onboarding, and digital NWCG/company **Task Books** for seasonal hires — auto-granting certifications on completion so crews stay dispatch-ready. *Guide:* [LMS Add-On Overview](../web-app/trainings/lms/index.md) · [Skills & Task Books](../web-app/trainings/skills-and-task-books).
- **Push-to-Talk (PTT) & Resgrid Relay:** Connects company LTE/VHF push-to-talk radios into Resgrid PTT channels for nationwide convoy and staging communications, with full transmission recording for contract compliance and dispute resolution. *Guide:* [Voice & Audio](../web-app/voice-audio) · [Relay for Contract Services](../apps/relay/use-cases.md#contract-services).

---

## Go-Live Verification Checklist

- [ ] **Department Settings**, **Yards (Station Groups)**, **Crew Divisions (Organizational Groups)**, and **Security & Permissions** cleanly separate field ops from billing staff.
- [ ] All crew & unit **Certification Types** are set to **Enforce** on seat roles and unit types; company COI, WCB, and SAM documents are uploaded under **Contracts → Compliance**.
- [ ] **Business Ops** add-on is active, **Invoicing → Settings** has your legal entity, remit-to, and tax rules, and at least one **Rate Schedule** and **Standing Contract** are active.
- [ ] Full dry run completed: **Bid → Accepted → Deployment Wizard → Responder/Unit DTR (offline test) → Manager Approval → Charge Preview → Invoice PDF with Full Packet**.
- [ ] **Labor & Field Costing** compensation and vehicle profiles verified on a test Deployment Cost Run; **Stripe** test payment link verified (if collecting online payments).

Need help resolving unpriced billing lines, offline DTR sync, or certification blocks? Visit the [Troubleshooting Hub](../troubleshooting/overview).
