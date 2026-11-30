---
sidebar_position: 47
title: Security & Permissions
---

# Security & Permissions

**Department menu → Security and Permissions** is where administrators decide *who can do what*: create calls, add people, see phone numbers, see locations on the map, manage records, adjust inventory … It also hosts the **audit log**, **2FA enforcement**, the **department security policy**, **SSO / SCIM** and **Advanced Data Protection**.

![Security and permissions](/img/web-app/security/index.png)

<AcademyVideo id="02-security" />

## Permission levels

Every permission is set to one of four levels. Changes take effect at the member's next login.

| Level | Who is allowed |
|---|---|
| **Everyone** | All department members. |
| **Department admins** | Department administrators and the managing user. |
| **Department + group admins** | Also group/station administrators — usually limited to their own group (e.g. adding users to their group only). |
| **Admins + selected roles** | Administrators plus members holding the roles you tick. |

Some visibility permissions have a **Group only** option that restricts what a member sees to their own group.

## The permissions

### People, calls and everyday modules

| Permission | Default | Controls |
|---|---|---|
| Who can add users / remove users | Dept admins | Adding and removing personnel; group admins are limited to their group. |
| Who can create / delete / close calls | Everyone | Manual call creation, deletion and closing. |
| Who can add data to calls | Everyone | Notes, images and files on calls. |
| Who can create trainings | Dept admins | Training module authoring. |
| Who can add documents / create calendar entries / create notes | Everyone | Content creation in those modules. |
| Who can add log entries / delete log entries | Everyone / Dept admins | Legacy Logs module (until Records activation). |
| Who can create shifts | Dept admins | Shift creation and editing. |
| Who can view personal info | Everyone | Email addresses, phone numbers and other PII of other members. |
| Who can see the location of personnel / units | Everyone | Map markers and app locations; use *Group only* to limit to the viewer's group. |
| Who can send messages | Everyone | In-system mail. |
| Who can view users / view units | Everyone | Restrict the roster and unit list to the viewer's group. |
| Who can view / edit / delete contacts | Everyone | The Contacts module (members who cannot view contacts cannot attach them to calls). |
| Use calendar sync | Everyone | Subscribe to the department calendar from an external calendar app. |
| Dispatch app login / Command app login | Everyone | Who may sign in to the Dispatch and Incident Command apps. **Dispatch app login** also decides who is a **dispatcher** on the [dispatcher desk](dispatcher-desk#who-can-do-what): only these members can be put on a dispatch roster, sign in to the desk and get work offered. Set it to *Admins + selected roles* with your dispatcher role before turning the desk on. |

### Dispatcher desk and intake

The [dispatcher desk](dispatcher-desk) and [intake channels](intake-channels/overview) add no permissions of their own; they follow these rules:

| Who | Can |
|---|---|
| **Dispatchers** (Dispatch app login) | Sign in to the desk, take and work routed work, take breaks, plan their own breaks on shifts that allow it, see the desk board, break planner and team. |
| **Desk supervisors** (marked on a shift's dispatch roster, while that shift day runs) | Also end others' breaks, set others away or available, return or hand over anyone's work, plan anyone's breaks, run **Plan breaks**, and open **Dispatcher Activity**. |
| **Shift managers** (*Who can create shifts*) | Put dispatchers on shifts and days, approve dispatcher sign-ups, see the board and planner. With department-wide shift management they also supervise the desk. |
| **Department admins** | Everything above, **Dispatcher Desk Settings**, **Intake Channels** (including lifting blocked senders) and the **Private Inbound Dispatch Number** page. Only the managing member buys or cancels the add-on. |
| **Members who can edit and close a call** | **Dismiss as spam** on a pending intake call; members who can edit a call can take, reply to, release and end its text conversation. |

### Workflows

| Permission | Default |
|---|---|
| Create / edit workflows | Dept admins |
| Manage workflow credentials | Dept admins |
| View workflow runs | Dept admins |

### Protocols and training

These rows sit with **Who can Create Trainings** in the permission list. Each one starts at the default shown until you save a rule for it. Department administrators can always do all of it.

| Permission (id) | Default | Controls |
|---|---|---|
| **Who can Assign Trainings and see Reports** (126) | Follows *Who can Create Trainings* | Assign trainings, set due dates, extensions and exemptions, read the training report and attempt history. Group admins act only on their own group's members. Also makes a member a reviewer of [training hours submissions](trainings/records/training-reviews.md). |
| **Who can Archive and Delete Trainings** (127) | Follows *Who can Create Trainings* | Archive, restore and delete trainings. A training someone has completed is archived, never deleted. |
| **Author Protocols** (128) | Dept admins | Create [protocols](/web-app/protocols/), change their details, triggers and questions, write and submit drafts, and import protocols. |
| **Approve and Publish Protocols** (129) | Dept admins | Approve versions (each approval is signed with an identity check), publish or schedule them, record reviews, retire and delete protocols. |
| **Manage Protocol Acknowledgments** (130) | Dept admins | Assign read-and-sign acknowledgments, grant exemptions and see who has acknowledged. |
| **Manage Courses** (132) | Dept admins | Build LMS courses and question banks, upload course video, submit and publish course versions (approving is signed with an identity check), assign courses and see course results. Needs the [LMS add-on](/web-app/trainings/lms/) to act. |
| **Grade Assessments** (133) | Dept admins | Grade free-text answers in the grading queue and see assessment item analysis. Nobody grades their own attempt. |
| **Review Dispatch Cases** (134) | Dept admins | Sample calls for dispatch case review, score the recorded case against a rubric, send the review to the dispatcher and read the compliance report. Nobody reviews their own calls. |
| **Manage Fire Protection** (137) | Dept admins | Readiness Pro [fire protection](fire-protection): run impairments (authorize, take out of service, restore, notifications, measures), manage watch types and checkpoint labels, and start, assign, close or cancel any fire watch. Accepted watchers record rounds, hand over and close their own watch without it. |
| **Record Inventory Usage** (138) | Everyone | Record consumables used from a location the member can reach, on the web or in the Resgrid app. Adjust Inventory also covers it; controlled substances keep their own permission and witness. |
| **Record Training Completions** (135) | Dept admins | Record that members completed a training or course they took together (from a class roster, a course's enrolment list or a training's assignee list), and void a recorded completion with a reason. Group admins record only for their own group. Also makes a member a reviewer of training hours submissions. |

Id 131 is not used.

**Areas without a permission of their own:**

| Area | Who |
|---|---|
| [e-Sign](/web-app/signatures/) | Asking for a signature follows your right to the item being signed (a time report, a bid, a skill evaluation …). Each signer signs their own step. The e-signature provider connection, approval chains and mutual aid agreements are department admins only; approvers are the members or roles named on a chain step, and anyone can set a delegate for their own approvals. |
| [Wellness and exposure tracking](workforce-pro/wellness.md) | Roles chosen in **Wellness settings** (wellness officer, designated officer). Department admins manage the settings but cannot read the logs unless they hold one of those roles. Changes also need the [Workforce Pro add-on](workforce-pro/index.md), and a record about a member can be changed only while that member holds a seat. Department admins switch [Workforce Pro seats](workforce-pro/seats.md). |

### Inventory, checklists, work orders

| Permission | Default |
|---|---|
| Adjust inventory | Everyone |
| Transfer inventory / Issue and return inventory | Same as *Adjust inventory* |
| Manage controlled substances | Dept admins |
| Manage checklists / View checklist results | Dept admins |
| Manage work orders / View other members' work orders | Dept admins |

### Workforce Pro

| Permission (id) | Default | Controls |
|---|---|---|
| **Manage tasks** (139) | Department + group admins | Create [tasks](workforce-pro/tasks.md) for others, reassign, cancel or reopen others' tasks, verify completed tasks, and use the task board, recurring tasks and reports. The member also needs their own [Workforce Pro seat](workforce-pro/seats.md) and a licensed add-on. Levels: *Department Admins*, *Department and Group Admins*, *Department Admins and Select Roles* or *Department, Group Admins and Select Roles*; *Everyone* is not offered. With **Group only**, a member manages only the tasks of their own groups. Members create tasks for themselves and complete tasks given to them without it. |

**Workforce Pro areas without a permission of their own:**

| Area | Who |
|---|---|
| [Supervisor review](workforce-pro/supervisor-review.md) | The review policy needs **Manage checklists** and a seat. Reviewers are the role, group admins or person the policy names, plus department admins, each with their own seat. |
| [Shift logs](workforce-pro/shift-logs.md) | The log's crew, the next crew, group members and managers (department admins, and group admins for their groups). Finalizing, reviewing (**Mark reviewed**, never by the member who signed the handover or finalized the log) and reopening need a seat. The log schedule is for department admins with a seat. |

### Records

| Permission | Default |
|---|---|
| Create records · Void or cancel records · Review · Approve · Finalize · Amend finalized · Submit externally · Print and export · Share | Varies (see [Records → Permissions](records/overview#permissions)) |
| View restricted sections · View legacy logs · View records from other groups | |
| Manage record definitions · Publish record definitions · Manage record reports · Manage record disclosures · Manage legal holds · Reassign draft records · Manage prevention data | Dept admins |

### Business Ops

All default to *department administrators*. See the [Business Ops overview](business-ops/overview).

| Permission | Controls |
|---|---|
| Manage invoicing / View invoicing | Create, edit, send and void invoices, record payments, rate cards and billing profiles / read-only invoices, aging and PDFs. |
| Manage certifications / View certifications / Manage certification setup | Other members' certification records, credits and unit records / the expiry dashboard / types, role requirements and settings. Members always see their own records. |
| Manage deployments / Approve time reports | Deployments, rosters, equipment, expenses, files and status, and external orders (which also need *Create records*); see every deployment / approve and void submitted daily time reports. Rostered members always see their own deployments and file time. |
| Manage bids / Manage contracts | Bids and the deployment wizard / service contracts, document requirements and compliance documents. |
| Manage Cal OES MARS reimbursement | Agency, F-5, annual rates, agreements, handoff, observed statuses, invoice approval and payment reconciliation. Rostered members prepare their own F-42 and expense drafts without it. |
| View internal costs | Aggregate field-cost summaries, resource cost profiles and usage readings (never a person's rate). |
| Manage labor and compensation / View compensation | Employer, establishments, workers, employments, compensation profiles, work entries and pay-fact imports / read-only. Values also need a Protected Data Grant. |
| Manage California pay data reporting / Export California pay data reports | The CRD report wizard and demographic records / freezing a run and downloading its files. Members always answer their own demographic response. |

### Advanced Data Protection

| Permission | Purpose |
|---|---|
| Manage data protection settings · View / edit protected call data · View protected personnel / contact / operational data · Export protected data · Configure protected data delivery · Emergency break-glass access | See [Advanced Data Protection](data-protection). |

### Home dashboard

The [home dashboard](dashboard) has no permission of its own: each widget follows the permission of the module it summarizes (a member who cannot view units never sees the Unit Status Board). [Dashboard templates](dashboard-templates) — the department default boards targeted at everyone, a personnel role or a group — are managed by **department administrators** only; there is no permission to delegate them.

### Import & Migration

These two are fixed to **department administrators** (and the managing user). They are not listed on this screen and cannot be widened to other members or roles.

| Permission | Controls |
|---|---|
| **Manage Department Import** (72, `ManageDepartmentImport`) | Everything in [Import & Migration](import-and-migration/overview): upload files, match columns and values, fix issues, approve and run imports, roll them back, activate and invite imported people, and grant or revoke Resgrid support access. |
| **Manage Record Imports** (73, `ManageRecordImports`) | Reserved for importing third-party incident history into [Records](records/overview) and deleting such an import. Kept separate so a configuration import never implies the right to write history into Records; not used by the current release. |

## Two-factor enforcement

**Require 2FA for admins**: *Disabled*, *Department admins + managing user*, or *… + group admins*. You cannot enable it until you and the managing user both have 2FA on your own accounts. Affected members are sent to the setup page at next login.

## Audit logs

**Audit Logs** lists every significant operation: timestamp, type (`DepartmentSettingsChanged`, `CallAdded`, `PersonnelRemoved`, `PermissionChanged` …), a description, the acting member, IP address and user agent. Open an entry (**View**) to see the **before / after** snapshots. Department admins only.

- **Paging**: the server reads one page at a time, newest first: 25, 50 (the default) or 100 entries.
- **Filter by audit type**: one type, or *All audit types*. Types are listed by name, for example *Task Reassigned* or *Workforce Pro Seats Changed*.
- **From** / **To**: a date range in department time. Both ends are included; leave one empty to leave that side open.
- **Export CSV** downloads the entries that match the filters, newest first, up to 50,000. Narrow the filters to reach older entries. Columns: Audit ID, Timestamp, Timestamp (UTC), Type, Logged By, User ID, Affected user ID, Result, Message, IP address, Data.

The table does not sort or search by column; use the type and date filters.

![Audit logs](/img/web-app/security/audits.png)

## Department security policy

`/User/Security/SecurityPolicy` — compliance controls for the whole department. **Quick presets**: *Government / CUI*, *Standard enterprise*, *Minimal*.

![Security policy](/img/web-app/security/security-policy.png)

| Setting | Notes |
|---|---|
| **Require MFA for all members** | Members without MFA are prompted to enrol at next login. |
| **Require SSO — disable password login** | Needs an active SSO configuration and at least one admin who has tested SSO login. |
| **Session timeout (minutes)** | 0 = system default; 480 = 8 h. |
| **Max concurrent sessions per user** | 0 = unlimited; government environments typically use 1. |
| **Allowed IP ranges (CIDR)** | Logins from outside are denied. Empty = allow all. |
| **Data classification level** | Unclassified / CUI / Confidential — for compliance reporting and audit logs. |
| **Password expiration (days) / minimum length** | Local logins only. Minimum 8; NIST recommends 12+; CUI requires 14+. Complexity (upper, digit, special) is always enforced. |

## SSO and SCIM

`/User/Security/Sso` — add **OIDC** (Entra ID, Okta, Auth0, Google) or **SAML 2.0** configurations, enable **SCIM 2.0** provisioning (auto-create, auto-disable, keep names/emails in sync) and copy the **mobile app discovery URL**. Full guides: [SSO overview](../enterprise/sso-overview), [SSO setup](../enterprise/sso-setup), [SCIM provisioning](../enterprise/scim-provisioning).

![SSO](/img/web-app/security/sso.png)

## API keys

`/User/Security/ApiKeys` (the **API Keys** button on the Security page) — keys that let another system call the Resgrid API for the department without a member's login. Department admins only; creating or revoking a key asks for a fresh second factor, so the admin needs [two-factor sign-in](account-security) set up first.

![API keys](/img/web-app/security/api-keys.png)

- **Create a key**: a name (what it is for), what it may do (**scopes**: read calls, create calls including pending and scheduled ones, update and dispatch calls, close calls, read reference data, read units), when it expires (30 days to 2 years) and, optionally, the IP addresses or CIDR ranges it may be used from.
- The key (`rgk_…`) is shown **once**, right after it is created. Copy it into the other system then; it cannot be shown again.
- The list shows each key's prefix, scopes, created, expiry and **last used** time, and its status (*Active*, *Expired*, *Revoked*). **Revoke** stops a key at once.
- A department can hold up to 25 active keys. Creating and revoking keys is audit-logged.

How an integration uses a key, the endpoints each scope opens and the error codes: [API authentication → Department API keys](../api/authentication#department-api-keys).

## Setup examples

| Department | Recommended permission changes |
|---|---|
| **Volunteer fire** | Create calls → *Admins + Officers*; Delete calls → Dept admins; View personal info → Everyone (members need each other's numbers); 2FA for admins. |
| **Career fire / EMS** | Create/close calls → *Admins + Dispatcher role*; View personal info → *Admins + Officers*; personnel locations *Group only*; MFA for all; session timeout 720. |
| **SAR / CERT** | Create calls → Team leaders; Add documents → Everyone; View unit locations → Everyone. |
| **Emergency management** | Create calls → EOC manager + Operations role; Manage workflows → IT role; data classification CUI; IP ranges for the EOC network if desired. |
| **Security company** | View users / units → *Group only* (clients must not see each other); View contacts → *Admins + Site leads*; SSO with the corporate IdP; Require SSO. |
| **Industrial** | Government/CUI preset if regulated; Manage controlled substances → Safety role; audit log reviewed monthly. |
| **Training and protocols** (e.g. Cedar Valley Fire & Rescue) | Author Protocols → *Admins + Captain* (Marcus Ellery drafts SOGs); Approve and Publish Protocols → Dept admins (Dana Whitlock); Manage Protocol Acknowledgments → *Admins + Training Officer*; Assign Trainings and Manage Courses → *Admins + Training Officer*; Grade Assessments and Record Training Completions → *Admins + Instructor* (Ben Adair); Review Dispatch Cases → *Admins + Dispatch Supervisor*. |

## Technical reference

| Item | Value |
|---|---|
| Controller | `SecurityController` (`Index`, `Audits`, `ViewAudit`, `Sso`, `SsoNew`, `SsoEdit`, `ScimSetup`, `SecurityPolicy`, `ApiKeys`, `CreateApiKey`, `RevokeApiKey`) |
| API keys | Table `DepartmentApiKeys` (migration M0265): name, key prefix, keyed HMAC-SHA256 hash of the key (never the key), scopes, allowed IP ranges, created, expires, last used, revoked. `IDepartmentApiKeysService`; API scheme `DepartmentApiKey` (header `X-Resgrid-ApiKey`) runs only on actions marked `[DepartmentApiKeyScope]`. Config: `SecurityConfig.DepartmentApiKeyPepper` (blank = derived from the encryption key), `DepartmentApiKeyMaxLifetimeDays` (730), `DepartmentApiKeyMaxActivePerDepartment` (25), `DepartmentApiKeyMaxFailuresPerAddress` / `DepartmentApiKeyFailureWindowMinutes` (20 per 10 min). Audit types `DepartmentApiKeyCreated`, `DepartmentApiKeyRevoked`. |
| Actions | `SetPermission?type=&level=`, `SetPermissionData?type=` (role ids), `GetRolesForPermission?type=`, `GetAuditLogsList` (server-side paging: `start`, `length` up to 100, `type`, `from`, `to` as department-local `yyyy-MM-dd`), `ExportAuditLogs` (same filters, CSV, at most 50,000 rows) |
| Model | `Permission` (`PermissionType`, `Action` 0–3, `LockToGroup`, `Data` = role ids); `PermissionTypes` enum; `AuditLog` |
| Cache | Permission changes raise `SecurityRefreshEvent` to invalidate the authorization matrix; `Resgrid.Console --SecurityRefresh` refreshes it manually |
| Policies | Everything here requires `IsUserDepartmentAdmin()` |
