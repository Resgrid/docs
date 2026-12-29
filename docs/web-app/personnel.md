---
sidebar_position: 7
title: Personnel
---

# Personnel

The **Personnel** page is your roster: every member of the department with their current **status** (Standing by, Responding, On scene …), **staffing level** (Available, Unavailable, On shift …), station, roles and contact details. From here you add members, edit their details, set their status, and manage **roles** and **ranks**.

![Personnel](/img/web-app/personnel/index.png)

<AcademyVideo id="01-people" />

## Where to find it

**Left menu → Personnel.** The page lists members grouped by station/group (or sorted by first/last name — see *Department Settings → Sorting*). Use the group tree on the left to filter, the search box to find someone, and the checkboxes to **set status** or **set staffing** for several people at once.

Each row shows name, status, staffing, roles and ID number, with buttons to **View**, **Edit** (via the profile page), **Events** and **Delete**. Hidden members are only shown to administrators.

## Adding people

Two ways:

- **Add a Person** — create one account now.
- **Manage Invites** — send email invitations; the person creates their own login and lands in your department (see [Department Settings → Invites](department-settings#invites)).

![Add person](/img/web-app/personnel/add-person.png)

| Field | Notes |
|---|---|
| **First / Last name** | Required. |
| **Email address** | Required and unique across all of Resgrid. If somebody already has a Resgrid account with this address, you [invite that account](#invite-an-existing-account) instead of making a new one. Once they accept, the person switches departments from *Your Departments*. |
| **Username / Password** | Username unique; password ≥ 8 characters with a digit, an uppercase and a lowercase letter. **Require password change** forces a new password at first login. |
| **ID number** | Your own badge / employee number. |
| **Mobile number / carrier** | For SMS. Carrier is needed for email-to-SMS gateways; UK numbers must match the carrier's prefix rules. |
| **Group** | Station or group; **Is group admin?** grants group-level administration. |
| **Roles** | Tick the [roles](#roles) the person holds. |
| **Notify user** | Send the welcome email with login details. |

New accounts start with every contact method **pending verification**; the member verifies email and phone from their profile before dispatches and messages are sent to those channels ([contact verification](contact-verification)). Adding is blocked when the plan's personnel limit is reached.

:::tip Have a spreadsheet?
To bring in a whole roster at once — from a spreadsheet or the system you are leaving — use [Import & Migration](import-and-migration/overview) (**Department menu → Import & Migration**, department administrators, where it is turned on). Every row is checked before anything is saved, and imported people stay dormant until you invite them. See the [People field reference](import-and-migration/people).
:::

### Invite an existing account {#invite-an-existing-account}

Somebody who already uses Resgrid in another department keeps one account for both. You cannot add that account yourself, because it belongs to the person:

1. Click **Add a Person** and enter their email address, or use **Manage Invites**.
2. Resgrid recognizes the address and opens **Invite an Existing Account**. Click **Send Invitation**.

   ![Invite an Existing Account page](/img/web-app/personnel/invite-existing-account.png)

3. The person gets an email, signs in to their account and accepts. They now appear in your personnel list, and in the group you manage when you are a group administrator.
4. Give them their group, roles and ID number.

Until they accept, you do not see their name, phone numbers or other profile details. If the invitation is not answered, send it again from **Manage Invites**.

Afterwards their name, email, phone numbers, language and notification settings stay theirs: only they can change them, and you cannot set their password. Everything your department keeps about them is yours to edit. See [One account, several departments](profile-account#shared-accounts).

| Department type | Typical case |
|---|---|
| **Volunteer and career fire, EMS** | A career medic who also volunteers in the next town. |
| **SAR, CERT, IMT** | Members whose home agency already uses Resgrid. |
| **Event medical, contract services** | Freelancers who work for several companies. |

## Viewing and editing a person

**View** shows the profile, group, roles, department flags (admin, disabled, hidden), current staffing and status, [certifications](business-ops/certifications) (with expiry, verification and credits), events and — where enabled — the equipment issued to them. **Edit** (or the person's profile page) changes:

| Section | Fields |
|---|---|
| **Account** | Name, email, username, password reset, language, time zone. |
| **Contact details** | Mobile, home and work numbers, mobile carrier, home and mailing addresses (home address is used for proximity / ETA). |
| **Department** | Group, group admin, roles, **administrator**, **disabled** (cannot log in), **hidden** (kept for history but not shown on lists). |
| **Notification options** | Which channels (push, SMS, email, voice) the person receives calls, messages, notifications and chat on. |
| **Call / message options** | Per-priority call alerting, quiet hours, message digest settings. |

![View person](/img/web-app/personnel/view-person.png)

### Status and staffing

From the personnel list (or the [Dashboard](dashboard)) you can set a member's **status** and **staffing** with an optional note and, for statuses that need one, a **destination** (station or call). Bulk-select rows to update many at once. Members set their own from the apps.

### Events

**Events** lists every status, staffing and location change for the person; **Generate report** prints it. Administrators can **clear all statuses** for a person (used when a test account has polluted reports).

### Removing someone

**Delete** removes the member from the department. Resgrid recommends **disabling** instead of deleting so history, logs and reports stay intact; underlying data is retained, so clear personal details first if you must delete. A member who still owns unfinished [Records](records/authoring) must have them reassigned first. Deleted members can be **reactivated** by adding them again with the same email.

## Roles

**Manage Roles** (`/User/Personnel/Roles`). A role is a qualification, position or team membership you dispatch by and report on: *Firefighter*, *EMT*, *Paramedic*, *Driver/Operator*, *Officer*, *Chief*, *Team Leader*, *K9 Handler*, *Safety Officer*, *Security Officer*, *Dispatcher*.

![Roles](/img/web-app/personnel/roles.png)

- **Add Role** — name, description, initial members and an optional [map icon](mapping#personnel-role-icons-and-role-order).
- **Role order** — department administrators drag the rows or use the arrows and click **Save order**. A person's map pin uses the icon of the first role they hold, in this order, that has one.
- **Edit / View Role** — members in role; **Delete** removes the role (assignments are dropped).
- **Required certifications** — which [certification](business-ops/certifications) types a member must hold for the role, with any-of groups and a grace period; enforcement (off / warn / enforce) is set under Certifications → Settings.

Roles are used by call dispatch (dispatch to a role), [run cards](run-cards) (role requirements), [notifications](notifications) (low-availability alerts), [shifts](shifts) (role quotas), [checklists](checklists) and [work orders](work-orders) (assignment), [certification requirements](business-ops/certifications#3-role-requirements), deployment seats, security permissions (*Admins + selected roles*) and reports.

### Role order and map icons {#role-order-and-map-icons}

Give a role a **custom map icon** on **Personnel → Manage Roles → Add Role** (or **Edit**). The picker shows the image rules and previews the icon on a light map, dark map, and list before saving (same image rules as [unit and call type icons](mapping#choosing-an-image)).

![Role icon picker](/img/web-app/personnel/role-icon.png)

Because a member can hold multiple roles, their map pin uses the icon of **the first role they hold, in role order, that has an icon**. On **Personnel → Manage Roles**, drag rows or click the order arrows and click **Save order**. Put the highest-priority visibility roles first (for example *Chief Officer* above *Paramedic* above *Firefighter*) so an officer who is also a paramedic displays the officer icon on the map and in the apps.

You can also assign status-specific icons per role (**Edit** → **Status map icons**): while a member is in that status, their pin shows that status icon; otherwise it shows the role icon with a status-colored badge. Role order and icons sync automatically across the web map and the Responder, Unit, IC, and Dispatch apps.

### Roles vs. Groups

| Concept | Purpose | Membership | Example |
|---|---|---|---|
| **Role** | Functional capability, qualification, or permission tier | A person can hold **multiple** roles | *Firefighter*, *Paramedic*, *Driver/Operator*, *Dispatcher* |
| **Group / Station** | Physical location or organizational unit | A person belongs to **one** primary group | *Station 1*, *B Platoon*, *Client Site A* |

## Ranks

**Personnel Ranks** are display titles (Chief, Captain, Lieutenant, Firefighter) shown with names and in the apps; unlike roles they carry no dispatch meaning.

## Setup examples

| Department | Roles to create | Tips |
|---|---|---|
| **Volunteer fire** | Firefighter, Interior firefighter, Driver/Operator, Officer, Chief, EMT | Use group admin for station captains; hide inactive members instead of deleting. |
| **Career fire** | By rank *and* qualification: Engineer, Paramedic, Hazmat tech, Rescue tech | Import via [SCIM](../enterprise/scim-provisioning) if you have an HR directory. |
| **EMS** | EMT, AEMT, Paramedic, Supervisor, Dispatcher | Certifications with expiry dates on each person. |
| **SAR** | Ground team, Team leader, K9 handler, Technical rope, Swiftwater, Medical, Drone pilot | Roles are what you dispatch by. |
| **Emergency management** | EOC manager, Operations, Planning, Logistics, Finance, ESF-1 … ESF-15 leads, PIO | One group per EOC section. |
| **CERT** | CERT member, Team leader, Program coordinator | Keep contact verification strict — many volunteers. |
| **Security** | Security officer, Supervisor, Dispatcher, Site lead | Group per client site; hidden members for former contractors. |
| **Industrial ERT** | Fire brigade, Hazmat, Confined space, First aid, Incident commander | Certifications for every qualification with expiry reminders. |

## Technical reference

| Item | Value |
|---|---|
| Controller | `PersonnelController`; profile editing in `HomeController.EditUserProfile` |
| Routes | `/User/Personnel/{Index,AddPerson,ViewPerson,DeletePerson,ViewEvents,Roles,AddRole,EditRole,ViewRole,DeleteRole}` (`?userId=` / `?roleId=`) |
| Policies | `Personnel_View/Create/Delete`, `Role_View/Create/Update/Delete` + `CanUserViewUser`, `CanUserRemoveUser`, `CanUserEditRole` |
| Permissions | `AddPersonnel`, `RemovePersonnel`, `ViewPersonalInfo` (PII), `ViewGroupUsers`; department settings `CanGroupAdminsAddUsers` / `CanGroupAdminsRemoveUsers` |
| Data endpoints | `GetPersonnelForGrid`, `GetPersonnelForCallGrid?callLat=&callLong=` (with ETA), `GetPersonnelList`, `GetPersonnelListPaged`, `GetRoles`, `GetMembersForRole?id=`, `GetPersonnelEvents?userId=`, `SetActionForUser`, `SetStaffingForUser`, `SetUserActionForMultiple`, `SetUserStaffingForMultiple` |
| Events | `UserCreatedEvent`, `UserAssignedToGroupEvent`, `PersonnelRoleChangedEvent`, `UserStaffingEvent`, `UserStatusEvent`, `AuditEvent` |
| Plan limits | `CanUserAddNewUser` — cached 14 days; see [Subscription & Billing](subscription-billing) |
| Protected data | Contact details and personal info are ADP-protected fields |
