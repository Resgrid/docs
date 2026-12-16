---
sidebar_position: 8
title: Security, Permissions & Access
---

# How-To: Configuring Security, Permissions & Access

Out of the box, Resgrid keeps setup fast by leaving many permissions open to *Everyone*. Before you invite your whole team, spend 5 minutes setting up **Security & Permissions** so regular members can do their jobs smoothly without accidentally creating false emergency dispatches, deleting incident records, or seeing sensitive data that belongs only to officers or other client sites.

![Security & Permissions matrix showing granular role, group admin, and visibility controls](/img/web-app/security/index.png)

---

## Understanding Resgrid's 4 Administrative Tiers

| Tier | How It Is Assigned | What They Can Do |
|---|---|---|
| **Managing Member (Owner)** | One person per department (set in **Department Settings**). | Everything a Department Admin can do, **plus** managing Subscription & Billing, purchasing/cancelling paid add-ons, and scheduling department deletion. |
| **Department Admin** | Tick **Department Admin** on the member's Personnel profile. | Full access to Department Settings, Security & Permissions, Groups, Roles, Personnel, Units, Call Import, Workflows, and all modules. |
| **Group Admin** | Added to **Group Admins** on a Station or Organizational Group. | Administers **their own group/station only** (members, shifts, checklists, group records) wherever a permission is set to *Department + Group Admins*. |
| **Role-Based Access** | Member holds a specific [Role](roles-and-assignments) (e.g., *Officer*, *Dispatcher*). | Granted specific capabilities wherever a permission is set to *Department Admins + Selected Roles* — without making them a full Department Admin! |

**Golden Rule:** Keep the number of **Department Admins** small (typically 2–4 trusted leaders). Use **Group Admins** for station captains/site supervisors and **Admins + Selected Roles** for dispatchers, officers, and training coordinators.

---

## Step 1 — Configure Core Operational Permissions

1. Click your **Department Name** in the top-right bar → **Security & Permissions**.
2. Review and adjust these high-impact settings first:

| Permission | Default | Recommended for Most Organizations | Impact of Changing |
|---|---|---|---|
| **Create Call** | Everyone | **Admins + Selected Roles** (*Officers*, *Dispatchers*, *Supervisors*) | Prevents probationary members or volunteers from accidentally paging the entire department while testing the app. |
| **Close / Delete Call** | Everyone | Close: **Admins + Officers / Dispatchers**; Delete: **Department Admins only** | Preserves an intact audit trail for NERIS, legal holds, and billing. |
| **View Personal Info (PII)** | Everyone | *Everyone* (small volunteer teams) or **Admins + Group Admins** (large agencies, CERT, security firms) | Controls whether members can see each other's home addresses, personal mobile numbers, and private emails. |
| **Dispatch App Login** | Everyone | **Admins + Selected Roles** (*Dispatcher*, *Supervisor*) | **Critical if using Dispatcher Desk!** Anyone with Dispatch app login counts as a dispatcher in desk roster pickers. |
| **Command (IC) App Login** | Everyone | **Admins + Selected Roles** (*Chief Officer*, *Company Officer*, *IC*) | Limits Incident Command board editing to trained officers. |
| **Create / Edit Shifts** | Dept Admins | **Department + Group Admins** (or *Shift Managers* role) | Lets station officers and supervisors publish schedules without full admin access. |
| **View / Manage Records** | Role/Group | Match your bureau or QA workflow | Keeps confidential incident reports and investigations restricted to authorized reviewers. |

3. Click **Save** at the bottom of the page.

---

## Step 2 — Optional: Enforce Group-Only Visibility (Client & Multi-Site Isolation)

Running a **security company serving multiple clients**, a **multi-campus facilities team**, or a **large regional department** where Station A should not see Station B's units or members?

1. On **Department Menu → Security & Permissions**, choose **Group only** where it is offered for **Who can view users**, **Who can view units**, and **Who can see the location of personnel / units**.
2. Sign in as a member of one site and as a central dispatcher to check what each can see, including call details. These **Group only** options limit the roster, unit list, and map locations; they are not a general filter on calls. If clients require their call records to be kept apart, use a separate department for each client.

---

## Step 3 — Set a Department Security Policy (2FA & Password Hygiene)

1. On **Department Menu → Security & Permissions**, set **Require 2FA for admins** to *Department admins + managing user* (or *… + group admins*) — recommended for every agency. You and the managing user must both have 2FA on your own accounts before you can turn it on.
2. To require it of every member (recommended for EMS/HIPAA, enterprise, and government organizations), open **Security Policy** and turn on **Require MFA for all members**. Members without MFA are prompted to enroll at their next login.
3. On the same **Security Policy** page, set session timeout, concurrent sessions, allowed IP ranges, and password rules if your agency's IT standards require them.

![Department Security Policy screen showing 2FA enforcement and authentication policy controls](/img/web-app/security/security-policy.png)

*(On an **Enterprise** plan, you can also enforce corporate sign-in and automated user provisioning/deprovisioning via [Enterprise SSO & SCIM](../enterprise/sso-overview) with Microsoft Entra ID, Okta, or Google Workspace.)*

---

## Step 4 — Know Where to Check Audit Logs

Every permission change, user addition, deleted record, login event, and settings update is recorded automatically under **Department Menu → Security & Permissions → Audit Logs**. Use Audit Logs whenever you need to verify who changed a setting or closed a call.

![Department Audit Logs showing chronological security and administrative events](/img/web-app/security/audits.png)

## Full Detailed Reference & Troubleshooting

- Full reference: [Security & Permissions](../web-app/security-permissions) and [Account Security & 2FA](../web-app/account-security).
- Someone getting "Access Denied" or missing a menu item? See [Troubleshooting Sign-In, Access & Permissions](../troubleshooting/sign-in-access-and-permissions).
