---
sidebar_position: 14
title: Contract Services Provider
---

# Empty-to-Live Guide: Contract Services Provider

This step-by-step guide takes a brand-new, empty Resgrid department and sets up the **complete commercial & government contracting workflow** for organizations that deploy crews and apparatus under contract and bill for their work — including **wildland fire contractors (engines, hand crews, water tenders, dozers), private fire-protection/standby companies, contract ambulance/event-medical operators, and specialized industrial rescue contractors**.

*(For your operational dispatch, apparatus, and checklist setup, pair this guide with [Career & Combination Fire](fire-department), [Private EMS & IFT](private-ems-transport), or [Security & Facilities](security-and-facilities).)*

---

## How Resgrid Maps to Contract Services Operations

| Your Contracting Term | Where It Lives in Resgrid | What It Does |
|---|---|---|
| **Client / Agency (USFS, VIPR, Event Promoter)** | **Contact + Billing Profile** (`Contacts`, `Invoicing`) | Holds AP email, payment terms (Net 30/45), tax rules (incl. multi-component GST/PST), and default rate schedule. |
| **Season Rate Agreement / VIPR Schedule** | **Rate Schedule** (`Business Ops → Rate Schedules`) | Encodes explicit hourly/daily/mileage rates, OT bands (0–8h, 8–14h, 14h+), rounding, minimums, and night/hazard premiums. |
| **Standing Agreement & COI / Bond / SAM** | **Contracts & Compliance** (`Business Ops → Contracts`) | Links each client contract to its rate schedule, submission email, and required compliance documents with expiry warnings. |
| **Quote / Resource Order** | **Bids → Deployment Wizard** (`Business Ops → Bids`) | Turns an accepted quote into the Dispatch Call, Deployment, Roster (checking certifications!), and Calendar entry in one step. |
| **Daily Time Report (DTR) & Receipts** | **Responder / Unit App → Deployments** | Field crews log daily hours, breaks, mileage, and expenses with receipts; crew bosses sign and operations managers approve. |
| **Billing Packet & Job Margin** | **Invoicing + Field Costing** | Previews billable charges, generates PDF invoices + backup packets, accepts Stripe/ACH/check payments, and compares cost vs. revenue. |

---

## Step 1 — Activate Business Ops, Permissions & Billing Identity

1. Open **Department Menu → Subscription & Billing** ([Subscription & Billing](../web-app/subscription-billing)) and ensure the **Business Ops** add-on is active. *(Note: **Certifications** and **Deployment Finance** are included free on every plan; Rate Schedules, Contracts, Bids, Invoicing, Online Payments, and Labor & Costing require Business Ops.)*
2. Open **Department Menu → Department Modules** and verify **Business Ops**, **Shifts**, **Checklists**, **Inventory**, and **Records** are switched **On**.
3. Open **Department Menu → Security & Permissions** ([Security & Permissions](../web-app/security-permissions)) and separate duties cleanly:
   - **Manage Deployments & Approve Time Reports** → Operations Managers
   - **Manage Bids, Contracts & Invoicing** → Office / Billing Staff
   - **View Invoicing** → Company Owners / Executives
4. Open **Business Ops → Invoicing → Settings** ([Invoicing](../web-app/business-ops/invoicing)) and enter your legal company name, remit-to address, tax registration numbers, SAM UEI / CAGE / workers' compensation account, and invoice footer.

![Invoicing Settings screen showing company billing details, tax configuration, and online payment integration](/img/web-app/business-ops/online-payments.png)

---

## Step 2 — Enforce Crew & Equipment Certifications (Free)

An agency inspector will reject an unqualified crew seat on arrival. Lock down compliance upfront under **Business Ops → Certifications** ([Certifications](../web-app/business-ops/certifications)):

- **Load Certification Types from the Template Gallery:**
  - *Wildland:* NWCG FFT2/FFT1/CRWB/ENGB/DIVS, Red Card, RT-130, Work Capacity Test (WCT), First Aid/CPR.
  - *Private Fire / EMS:* FF1/FF2, DO-Pumper, Hazmat Ops, NREMT + State Licenses, BLS/ACLS.
  - *Fleet & Drivers:* CDL, DOT Medical Card, MVR Review, DOT Annual Inspection, Registration, Insurance, NFPA Pump Test.
- **Set Role Requirements & Enforce:** Map required credentials to each seat role (*Crew Member* = FFT2 + RT-130 + WCT; *Engine Boss* = ENGB; *Paramedic* = NREMT-P + State License) and set enforcement to **Enforce** so the **Deployment Wizard** flags unqualified personnel in red before mobilization.
- **Automated Expiry Alerts:** Enable holder notifications at **60 / 30 / 14 / 7 days** plus a nightly office digest and a *Certification Expiring* workflow to your training coordinator.

---

## Step 3 — Clients, Compliance Documents, Contracts & Rate Schedules

1. **Client Contacts & Billing Profiles (`Contacts` + `Invoicing`):** Create each agency or commercial customer as a *Location or Company* contact with their Accounts Payable email, then set up their **Billing Profile** (Net 30/45, tax rules, default ad-hoc rate card, and default Rate Schedule).
2. **Company Compliance Vault (`Contracts → Compliance`):** Upload your Certificate of Insurance (COI), Workers' Comp clearance, SAM registration/CAGE, business licenses, and bonds with 30-day renewal alerts so contracts warn automatically before anything lapses.
3. **Rate Schedules (`Business Ops → Rate Schedules`):** Build one schedule per agency/season (next season, simply **Clone** and update the effective date):
   - **Policy Rules:** 30-minute rounding, consecutive-hours OT basis, 4-hour cancellation minimum, 8-hour unsafe stand-down, 12-hour travel cap, no-clear-8 carryover, and agency-supplied fuel deductions.
   - **Premiums:** Flat hourly adders for *Night*, *Hazard*, and *Lead*.
   - **Rate Entries:** Personnel by certification code (`FFT2`, `ENGB`, `PARAMEDIC`) across regular/OT1/OT2 bands, crew family daily tiers, vehicle daily + mileage (with free miles/km), equipment daily rates, and mobilization fees.
4. **Standing Contracts (`Business Ops → Contracts`):** Create and activate one *Standing Arrangement* contract per agency/client tying together its Rate Schedule, invoice submission email, max deployment days, response window, and required milestone documents (COI at start, signed DTR daily, full packet at invoice).

---

## Step 4 — Quotes (Bids) → Mobilization Wizard → Field Time & Expenses

### 4.1 Quote and Mobilize in One Workflow

1. Open **Business Ops → Bids → New** ([Bids & Deployment Wizard](../web-app/business-ops/bids-and-deployment-wizard)), pick the customer and contract, add lines straight from the Rate Schedule (crew × hours/day × days, engine, mileage, mobilization fee), and click **Send Bid** as a branded PDF.
2. When awarded, click **Mark as Accepted → Schedule Deployment Call**. The **Deployment Wizard** verifies every crew member's certifications and overlapping assignments, seats apparatus and personnel, locks in rates/premiums, and creates the **Dispatch Call**, **Deployment**, **Roster**, and **Calendar Event** in one shot.
3. For agency resource orders without a prior quote (IROC, VIPR, EMAC), open **Business Ops → Deployments → External Orders → New External Order** to generate the linked deployment automatically.

### 4.2 Field Daily Time Reports (DTRs), Usage & Receipts

- Roll out **[Resgrid Responder](../apps/responder)** (individual crew rows) and **[Resgrid Unit](../apps/unit)** (whole-crew apparatus DTRs) so crews file daily *Deployment / Standby / Travel* hours, unpaid breaks, mileage, no-clear-8 flags, vehicle odometer/engine-hour/fuel usage, and receipt photos directly from the incident — even offline.
- Crew bosses sign as contractor and capture the customer/agency signer name; operations managers review and approve (or void with reason) from the Web System. Generate the **File Manifest PDF** at mobilization from the deployment's **Files** tab.

---

## Step 5 — Charge Preview, Invoice Packets, Online Payments & Margin

1. **Billing Tab → Charge Preview:** Weekly (or at demobilization), open the deployment's **Billing** tab to inspect calculated charges and resolve any unpriced lines, then click **Generate Invoice**.
2. **Send Invoice with Full Packet:** Review the draft invoice and click **Send with Packet** to deliver the invoice plus signed DTR PDFs, receipts, and required contract attachments straight to the contract's AP submission email.
3. **Collect Payments & Monitor Aging:** Record checks/ACH payments or connect **Stripe** under **Invoicing → Settings** so private clients pay directly from emailed links; review **Invoicing → Aging** weekly and enable an *Invoice Overdue* workflow to the owner.
4. **Track True Job Margin (`Labor & Costing`):** Enter employee compensation profiles and vehicle cost profiles under [Labor & Costing](../web-app/business-ops/workforce) / [Field Costing](../web-app/business-ops/field-costing). Run *Estimate Bid Cost* before sending quotes and *Calculate Deployment Cost* against revenue before invoicing to compare estimated vs. actual profit.
5. **Resgrid Relay (Optional):** Connect company LTE push-to-talk radios to Resgrid PTT and record field transmissions for contract compliance ([Relay for Contract Services](../apps/relay/use-cases.md#contract-services)).

---

## Go-Live Verification Checklist

- [ ] **Business Ops** add-on active and **Invoicing → Settings** filled in with legal entity, remit-to, and tax info.
- [ ] All crew & unit certification types enforced on seat roles; company COI/WCB/SAM uploaded under **Contracts → Compliance**.
- [ ] At least one **Rate Schedule** and **Standing Contract** active and linked to a client Billing Profile.
- [ ] Full dry run completed: **Bid → Accepted → Deployment Wizard → Responder/Unit DTR → Manager Approval → Charge Preview → Invoice PDF with Packet**.
- [ ] **Stripe** test payment link verified (if collecting online payments).

Need help resolving unpriced billing lines, offline DTR sync, or certification blocks? Visit the [Troubleshooting Hub](../troubleshooting/overview).
