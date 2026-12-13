---
sidebar_position: 5
title: Supervisor review
slug: /web-app/workforce-pro/supervisor-review/
---

# Supervisor review

**Supervisor review** puts a second pair of eyes on submitted [checklist](../checklists.md) runs. You choose, per checklist, which runs a supervisor reviews and who reviews them. The reviewer acknowledges or approves a run, or returns it for correction. **My reviews** gathers everything waiting on a member's review or approval in one inbox.

:::note Workforce Pro add-on
Supervisor review is part of the [Workforce Pro add-on](./index.md).

- **Reviewing** a checklist run and **setting a review policy** need your own [Workforce Pro seat](./seats.md).
- The member who submitted the run needs no seat, also to start a correction run.
- When Workforce Pro lapses, reviews stay readable and nothing can be reviewed or changed.
:::

**Where to find it:**

- **Review policy**: open a checklist and select **Edit draft**. The **Review policy** box is below the editor.
- **Supervisor review** panel: on a submitted run's page (**Checklists → run details**).
- **My reviews** in the left menu, below **Tasks**.
- **My reviews** in the [Responder app](/apps/responder). See [Responder app](#omni).

The review never changes the run. Its answers, files, state and submission hash stay exactly as submitted, and checklists keep working without Workforce Pro.

## Set a review policy {#set-a-review-policy}

1. Open the checklist, select **Edit draft** and scroll to **Review policy**.
2. Fill in the fields and select **Save review policy**. The page says *Review policy saved.*

| Field | What it does |
|---|---|
| **Review** | **No review** (the default), **Runs with a failed item**, or **Every run**. |
| **Reviewer** | Who reviews. **Roles** (*Role: Captain*): any member of the role. **Group admins** (*Admins of Station 2*): the group's admins. **People**: one member. Department admins can always review. |
| **Review due within (minutes)** | 0 means no due time. An overdue review is flagged and its reviewers are told once. Up to 30 days. |
| **Approval signature** | **None**, **Attest (L1)** (the reviewer signs with their account) or **Step-up (L2)** (the reviewer confirms who they are again first). Asked for when a run is approved, not when it is acknowledged or returned. |
| **The submitter may review their own run** | Off by default: a run is reviewed by someone other than the member who submitted it. |

- A change applies to runs submitted **after** you save it. It does not need the checklist to be published again. Open reviews keep the policy they started with.
- Saving needs **Manage checklists**, Workforce Pro and your own seat. Without them the box is read-only: *Changing the review policy needs Workforce Pro and your own Workforce Pro seat.*
- Not available yet: a crew lead as reviewer (*Crew lead reviewers are not available yet.*).

![Review policy box on a checklist: runs with a failed item, reviewed by the Captain role within 720 minutes, with an Attest (L1) approval signature](/img/web-app/workforce-pro/review-policy.png)

## When a review opens

A run is reviewed when it is **submitted** (or, with a witness, once the witness attests) and the policy applies: every run, or only runs with a failed item.

- The review starts as **Waiting for review**.
- The reviewers are told *Checklist run to review:* and the checklist's name, with a link. Only reviewers who are active and hold a seat are told. The submitter is never told to review their own run unless the policy allows it.
- Once the due time passes, the review shows **Overdue** and the reviewers are told *Checklist review overdue:* once.
- Runs submitted while Workforce Pro was not licensed are never reviewed, also after you buy it again.

## The review panel

The run's page shows **Supervisor review**:

- The state: **Waiting for review**, **Acknowledged**, **Returned for correction** or **Approved**, and **Overdue** when it is late.
- **Review policy**, **Reviewer**, **Failed items**, **Review due**, **Reviewed by**, **Approval signature** and, for a correction, links to the run it **Corrects** or its **Correction run**.
- **Review history**: when, who, what (*Review requested*, *Acknowledged*, *Returned for correction*, *Approved*, *Overdue*, *Correction run submitted*) and the comment.

**Review a run:**

1. Open the run from **My reviews** (or the notice) and read it.
2. Add a **Comment** if you want one. It is optional to acknowledge or approve and required to return. The submitter sees it.
3. Select one:
   - **Acknowledge**: you have seen it.
   - **Approve**: you sign off on it. When the policy asks for an approval signature, the panel shows *I reviewed this checklist run and approve it as submitted.* and the button reads **Sign and approve**. At **Step-up (L2)** you confirm who you are again first.
   - **Return for correction**: the run needs fixing. *Run returned for correction. The submitter has been told.*

An approval signature is an [e-Sign](../signatures/index.md) signature over the review, the run and the run's submission hash, so it can be checked like any other signature.

You see the buttons only when you may review: you match the reviewer, hold a seat, and did not submit the run (unless the policy allows it). Otherwise the panel says *Reviewing needs your own Workforce Pro seat.* or *You submitted this run, so someone else reviews it.*

![Submitted Engine daily check with a failed tire item, the task it opened, and the Supervisor review panel waiting for review with Return for correction, Acknowledge and Sign and approve](/img/web-app/workforce-pro/review-panel.png)

## Correction runs {#correction-runs}

A returned run is never edited. The submitter fixes it with a new run:

1. The submitter is told *Checklist run returned for correction:* and opens the run.
2. They select **Start correction run**. It opens a new run of the same checklist and target, with their answers filled in where the items still exist. **Continue correction run** reopens it later.
3. They fix the answers and submit. The two runs stay linked both ways, and the correction run is reviewed under the policy.

Only the member who submitted the run can start its correction.

## Batch acknowledge {#batch-acknowledge}

Runs with no failed item can be acknowledged together:

1. Open **My reviews** and go to the **Checklist runs** lane.
2. Tick the runs, or use **Show all** for the full lane.
3. Select **Acknowledge selected**. The page says, for example, *12 runs acknowledged.*

Runs with a failed item, and runs you may not review, are skipped: *Runs with a failed item are reviewed one by one, on their own page.* Up to 200 runs at a time.

## My reviews {#my-reviews}

**My reviews** shows *everything waiting on your review or approval, each linked to the page where it is handled.* Each lane shows up to 10 items; **Show all** opens the full lane. A lane appears only when you can work it, under its own module's rules:

| Lane | What is in it | Needs |
|---|---|---|
| **Checklist runs** | Submitted runs waiting on your review. Clean runs can be acknowledged together. | Workforce Pro, your seat, and being a reviewer |
| **Task verification** | Completed [tasks](./tasks.md) in categories that need verification. | Workforce Pro, your seat, and Manage tasks |
| **Records reviews** | [Records](../records/overview.md) submitted for your review. | Records (free) |
| **Work orders awaiting close** | Completed [work orders](../work-orders.md) you can close. | Readiness Pro and Manage work orders |
| **Training submissions** | Training hours to review and LMS assessment attempts to grade. | Training permissions; grading needs the LMS |
| **Shift logs** | Finalized [shift logs](./shift-logs.md#review-a-finalized-log) from the last 14 days that wait on your review. Never a log you signed off or finalized. | Workforce Pro, your seat, and being a manager of the log's group |
| **Trade approvals** | Shift trades waiting for your approval. | Shifts (free) |
| **Approval requests** | [Approval chain](../signatures/approval-chains.md) steps waiting on you. | The approval's own subject |

The inbox writes nothing: **Open** takes you to the item's own page.

Without a seat the inbox still shows the other lanes, with the notice *You do not hold a Workforce Pro seat, so checklist reviews and task verification are not shown here.* The Shift logs lane needs a seat too.

![My reviews inbox with lanes for checklist runs (one with a failed item), task verification, Records reviews, work orders awaiting close, training submissions, shift logs and trade approvals](/img/web-app/workforce-pro/my-reviews.png)

## Protected data

In a department with [Advanced Data Protection](../data-protection.md), review comments are protected. The panel shows *Comments are protected: unlock protected data to read them.* To save a comment, unlock protected data first. The state, reviewer, times and failed item count are always readable. Notices and workflow events carry the checklist's name and ids only, never a comment or an answer.

## Read-only after a lapse

| State | Supervisor review |
|---|---|
| **Not available** (`Workforce.Pro` or `Workforce.Reviews` off) | The review policy box, the review panel and **My reviews** are hidden. Nothing is deleted. |
| **Licensed**, or **payment failed** within the 7-day grace | Full. |
| **Not licensed** | **Read-only**: *Workforce Pro has lapsed: supervisor review is read-only. Reviews can still be opened and read; nothing can be reviewed or changed.* No new reviews open and no overdue notices go out. The Checklist runs, Task verification and Shift logs lanes leave My reviews; the other lanes stay. |

## Responder app {#omni}

The Responder app has **My reviews** while supervisor review is available:

- The lanes with their counts. Checklist runs open on the run sheet; tasks, work orders and trade approvals open their own screens; the other lanes say to open them on the web.
- The run sheet shows the review panel: **Acknowledge**, **Approve** and **Return** (a comment is required to return), online only. A run whose policy asks for an approval signature is approved on the web.
- Clean checklist runs can be acknowledged in one go.
- The submitter starts the correction run on the sheet.

Review policies are set on the web.

## Setup examples

| Organization | Review policy |
|---|---|
| **Career fire** | *Apparatus daily*: **Runs with a failed item**, reviewer *Admins of* each station, due within 120 minutes. *SCBA weekly*: **Every run**, reviewer the *Captain* role. |
| **EMS** | *Controlled substance count*: **Every run**, reviewer the *EMS Supervisor* role, due within 60 minutes, approval signature **Step-up (L2)**, submitter may not review. |
| **Industrial ERT** | *Rescue equipment weekly* and *Fire extinguisher monthly*: **Runs with a failed item**, reviewer the site safety lead (a person). Returned runs are corrected before the next audit. |
| **Volunteer fire** | *Station facility weekly*: **Runs with a failed item**, reviewer the *Lieutenant* role, no due time. |
| **SAR** | *Team cache inventory*: **Every run**, reviewer the logistics lead, batch-acknowledged at the monthly meeting. |

## Technical reference

| Item | Value |
|---|---|
| Routes | `/User/Reviews/{Index,Acknowledge,Approve,ApproveSigned,Return,BatchAcknowledge,StartCorrection,SavePolicy}` (`ReviewsController`; `ApproveSigned` needs a fresh step-up); view components `ChecklistReviewPolicy` (checklist edit page) and `ChecklistReviewPanel` (run page) |
| v4 API | `api/v4/Reviews/{GetInbox,GetForCompletion,Acknowledge,Approve,Return,BatchAcknowledge,StartCorrection,GetPolicy,SavePolicy}` |
| Feature flags | `Workforce.Pro` and its child `Workforce.Reviews` (seeded off by M0429) |
| Permissions | None of its own. The review policy needs **Manage checklists** (112) and the acting member's seat; reviewers come from the policy (department admins always qualify) |
| Data | `ChecklistReviewPolicies`, `ChecklistReviews`, `ChecklistReviewActions` (append-only), migration M0429. The checklist tables are never written. |
| Signature | `SignatureSubjectKinds.ChecklistReview` (31), intent Review, L1 or L2 per policy, over the approval artifact |
| Worker | 103 *Workforce Pro Sweep*, every 5 minutes: overdue reviews, once each |
| Workflow triggers | 316–320 `checklist_review.*` (requested, overdue, acknowledged, returned, approved). See [Workflows](../workflows.md#workforce-pro-triggers). |
| Audit | *Checklist Review Policy Changed*, *Checklist Run Approved*, *Checklist Run Returned For Correction*, *Checklist Runs Acknowledged* |
