---
sidebar_position: 1
title: Workforce Pro add-on
slug: /web-app/workforce-pro/
---

# Workforce Pro add-on

**Workforce Pro** is a paid add-on for the people side of your organization. Today it holds:

- **Member wellness and workplace exposure**: the exposure log, exposure cases, injuries with duty status and return to duty, medical clearance and the OSHA log. See [Wellness & Exposures](./wellness.md).
- **Tasks**: follow-up work for people, roles, groups and units, with categories, verification, reminders, escalation, recurring tasks, a calendar layer and a supervisor board. See [Tasks](./tasks.md).
- **Supervisor review**: a review policy per checklist, the review of submitted runs (acknowledge, approve with an optional signature, return for correction) and the **My reviews** inbox. See [Supervisor review](./supervisor-review.md).
- **Shift logs**: a log per crew per shift that opens on its own, with an activity summary, entries, a signed handover and a manager's review. See [Shift logs](./shift-logs.md).

You pay per **pack of 25 members** and choose which members it covers, by switching Workforce Pro on for them ([Workforce Pro seats](./seats.md)). A combination department that keeps health records for its 30 career staff but not its 60 volunteers pays for two packs, not four.

Wellness and exposure tracking is not free, and it is not part of Training or the [LMS add-on](/web-app/trainings/lms/).

**Where to find it:**

- **Subscription and Billing → Workforce Pro** (*Member wellness and workplace exposure records, for the members you choose*) opens the add-on's billing page. Only the department's **managing member** can buy, change packs or cancel. Members who can manage the subscription see the prices and quantities.
- **Workforce Pro seats** (the **Manage Workforce Pro seats** link on the billing page): department admins switch Workforce Pro on per member.
- The wellness pages themselves: **Personnel → My exposures**, **Wellness follow-up** on a call, and the **Duty status board** on the Personnel page.
- **Tasks**, **My reviews** and **Shift logs** in the left menu, below **Shifts**. The review policy is on each checklist's editor.

![Workforce Pro billing page: what is included (tasks, supervisor review, shift logs, exposure, injuries and clearances, seats), the add-on active, and 2 packs with 18 of 50 seats in use, the price tiers and next month's price of $238](/img/web-app/workforce-pro/billing.png)

## What it includes

- An exposure log for carcinogens, bloodborne pathogens, hazardous substances and critical incidents, with entries suggested after a flagged call.
- Exposure cases with a designated officer workflow and post-exposure follow-up.
- Injuries with duty status, return to duty and the OSHA injury log exports.
- Medical clearances with restriction status, and wellness roles your organization names.
- Tasks with categories, verification by a different member, completion photos and signatures, an escalation ladder, recurring tasks (daily to yearly, or every shift), tasks from calls, inspection violations, failed checklist items and Records corrective-action rows, a scheduled completion report, and promotion to a Readiness Pro work order.
- Supervisor review of checklist runs with signed approvals, correction runs, batch acknowledge and one **My reviews** inbox across modules.
- Shift logs with a frozen activity summary, crew entries, handover sign-off and acknowledgement and a manager's review, stored as Records records. In Omni too.
- Seats only for the members you switch on. Records stay readable if you stop.

Scheduling, time and pay features for Workforce Pro are planned. They are not built yet.

## Who needs a seat

A [seat](./seats.md) works differently for wellness than for tasks, reviews and shift logs:

| Feature | Whose seat counts | Rule |
|---|---|---|
| **Wellness and exposures** | The member the record is **about** | A record about a member can be added or changed only while that member holds a seat. Officers acting on a seated member need no seat of their own. |
| **Tasks, supervisor review, shift logs** | The member **acting** | A seat is needed to **manage**: assign tasks to others, use the task board, recurring tasks and reports, verify tasks, review checklist runs, set review policies, finalize, review or reopen a shift log, and set the log schedule. **Anyone completes**: every active member can create tasks for themselves, claim and complete the tasks given to them, start a correction run, add shift-log entries, and sign or acknowledge a handover, without a seat. |

So a corrective action given to a volunteer without a seat can still be done and closed by that volunteer. The officer who assigns and verifies it needs the seat.

## Prices

Workforce Pro is billed **monthly** per department, with no setup fee and no annual term. It is sold only with a **paid Resgrid plan**; on a free plan the page says *Workforce Pro is sold with a paid Resgrid plan. Choose a plan on the subscription page first.*

Packs are priced in tiers. Each pack is billed at the price of its own tier, so adding packs never makes earlier packs cheaper or dearer.

| Packs | Per pack per month (Stripe, USD) | Per pack per month (Paddle, EUR) |
|---|---|---|
| 1–4 | $119 | €139 |
| 5–20 | $79 | €95 |
| 21 and up | $49 | €59 |

For example, 6 packs (150 members) cost 4 × $119 + 2 × $79 = **$634** a month. The billing page sells up to 400 packs (10,000 members) online; a larger organization is quoted by hand.

## Buy Workforce Pro

1. Open **Subscription and Billing** and select the **Workforce Pro** card.
2. As the managing member, choose the number of packs and select **Buy**. Checkout runs on Stripe Checkout or Paddle, never on this page.
3. Back in Resgrid, select **Manage Workforce Pro seats** and switch Workforce Pro on for the members whose records you keep. See [Workforce Pro seats](./seats.md).

## Change packs or cancel

- **Preview first.** The billing page shows the price of a new pack count against the packs you have before anything changes.
- **Adding packs** is charged at once, prorated to your billing date.
- **Removing packs** takes effect at the next billing date, and only down to the packs that seat the members who have Workforce Pro switched on. Switch members off first if you want fewer packs.
- **Cancel renewal** stops the add-on at the end of the paid month.

Every pack change is in the [audit log](../security-permissions.md#audit-logs) (*Workforce Pro Packs Changed*).

## What works when

| State | What members and officers can do |
|---|---|
| **Not available** (the `Workforce.Pro` flag is off for your department) | Wellness is hidden. There is no **My exposures** button, no **Wellness follow-up** on calls and no duty status board, and the wellness pages and API answer *not found*. Nothing is deleted. |
| **Not licensed** (never bought, cancelled, or lapsed) | **Read-only.** Every member can still see and export their own records, and officers can still see and export what their wellness role opens. Nothing new can be recorded and nothing can be changed, including **Wellness settings** and call flags. No suggestions, reminders, due notices or alerts are sent. The pages show *Workforce Pro required.* |
| **Payment failed** (a renewal payment failed and is being retried) | **Full, for 7 days** after the end of the paid month, with the packs last paid for. Department admins see *A Workforce Pro payment failed. Everything keeps working until* the date the grace ends, on the wellness pages and the seats page. After the 7 days, wellness is **Not licensed** (read-only). |
| **Licensed** | **Full.** A record about a member can be created or changed only while that member holds a Workforce Pro seat. Officers acting on a seated member need their wellness role, not a seat of their own. Records of a member without a seat stay read-only, and the page says *Workforce Pro is not switched on for* that member. Suggestions after flagged calls and anniversary reminders go to seat holders only. |

**Tasks, supervisor review and shift logs** follow the same states. Each also has its own rollout flag (`Workforce.Tasks`, `Workforce.Reviews`, `Workforce.ShiftLog`); with it off, that feature is hidden and its data kept. While **not licensed**, they are read-only: everything can be opened and read, nothing can be added or changed, and no reminders, escalation, recurring tasks, review requests or new shift logs are created. When the add-on comes back nothing is replayed: no tasks for missed occurrences, no reviews for runs submitted meanwhile, no logs for past windows. See [Tasks](./tasks.md#read-only-after-a-lapse), [Supervisor review](./supervisor-review.md#read-only-after-a-lapse) and [Shift logs](./shift-logs.md#read-only-after-a-lapse).

Two things are never blocked, whatever the state: a member's own **data download** (the GDPR archive includes their exposure and health records), and **retention**, which still erases records when their retention period ends.

**When the add-on ends:** a renewal you cancelled ends at the end of the paid month, and wellness becomes read-only then. A refunded or charged-back month ends at once. A renewal **payment that fails** keeps Workforce Pro working for a **7-day grace period** while the payment is retried, as for the LMS; if it is still unpaid after that, wellness becomes read-only. Nothing is deleted. Buying Workforce Pro again (or the retried payment going through) makes the records editable again for the members who hold a seat.

**More members switched on than seats:** if you buy fewer packs than the members still switched on from before (for example after a lapse), members are licensed in the order they were switched on. The rest show **On, not licensed** on the seats page and their records stay read-only until you add a pack.

**Self-hosted:** Workforce Pro cannot be bought on a self-hosted server. Like Resgrid's other paid add-ons, it depends on Resgrid's hosted billing service.

## Technical reference

| Item | Value |
|---|---|
| Add-on | `PlanAddonTypes.WorkforcePro = 8`, PlanAddons row `65516545-bf65-47ce-9e3a-abaf18409d88`, migrations M0422 (add-on, flag, seats) and M0423 (`WorkforceProAddonStates`, for the grace period) |
| Feature flag | `Workforce.Pro` (operator rollout and kill switch, seeded off). Off: wellness pages, the v4 wellness and health endpoints, the call's **Wellness follow-up** and the duty status board answer 404 or are hidden; data kept. See [Feature flags](../../reference/feature-flags.md). |
| Billing page | `WorkforceProBillingController`: `/User/WorkforceProBilling/{Index,Checkout,PreviewPacks,ChangePacks,CancelRenewal}`. Checkout and the pack quantity live in the Billing API (`WorkforceProBilling`); Core relays. |
| Seats page | `WorkforceProSeatsController`: `/User/WorkforceProSeats/{Index,SetSeat}` (department admins) |
| Prices | The Billing API owns every price: `api/WorkforceProBilling/Status` sends the tiers, pack size, minimum and maximum packs (400) and the monthly totals, and `api/WorkforceProBilling/Quote` prices a pack change before it is made. The page shows no price without them. `WorkforceProAddonConfig` keeps only entitlement: the catalog row, 25 seats per pack, the one-pack floor and the 7-day dunning grace |
| Entitlement | `WorkforceProAccessService`: the flag (fresh), then a live add-on payment window with its pack quantity, no entitlement cache; fails closed to read-only. A failed renewal stays licensed for `WorkforceProAddonConfig.DunningGraceDays` (7) after its paid-through date, judged from the last interval seen (`WorkforceProAddonStates`); a cancelled renewal ends at its paid-through date and a revoked one at once |
| Refusal codes | `workforce_pro_required` (not licensed), `workforce_pro_seat_required` (the member holds no seat); the v4 API answers 400 with the code |
| Audit | `WorkforceProPacksChanged` (*Workforce Pro Packs Changed*), `WorkforceProSeatsChanged` (*Workforce Pro Seats Changed*), `WorkforceProStateChanged` (*Workforce Pro State Changed*: grace started, lapsed, reactivated; system actor) |
| Child flags | `Workforce.Tasks` (M0428), `Workforce.Reviews` (M0429), `Workforce.ShiftLog` (M0430), all seeded off; each needs `Workforce.Pro` too |
| Tasks, reviews, shift logs | Migrations M0428–M0431. Permission `ManageTasks` (139). Gate `WorkforceProAccess.EnsureSeatedActor` (the acting member's seat, D33) beside wellness's `EnsureWritableFor` (the subject's seat) |
| Worker | 103 *Workforce Pro Sweep*, every 5 minutes: task reminders and escalation, recurring tasks, overdue reviews, opening shift logs, and the add-on state events |
| Workflow triggers | 307–311 `task_event`, 312–315 `workforce_pro_admin`, 316–320 `checklist_review`, 321–323 `shift_log_event`. See [Workflows](../workflows.md#workforce-pro-triggers). |
