---
sidebar_position: 43
title: Contact Method Verification
---

# Contact Method Verification

Before Resgrid sends dispatches, messages or notifications to an email address or a phone number, the member it belongs to has to prove that it is theirs. They receive a 6-digit code there and type it into their profile. It takes about a minute per contact method and has to be done once.

A mistyped digit in a phone number means a member who is never paged, and a stranger who is. Verification catches that on the first day instead of on the first call.

:::warning An email address that was never verified gets nothing
Until December 2026, Resgrid still sent email to addresses that were on file before verification existed. It no longer does. **Every member needs a verified email address to receive email from Resgrid**, however long ago the address was entered. Push notifications are not affected.
:::

<a id="verification-states"></a><a id="impact-on-communications"></a>

## What is sent, and what is not

| State on the profile | How it gets there | Email | Text messages and voice calls |
|---|---|---|---|
| **Verified** | The member entered the code. | Sent | Sent |
| **Unverified** | The contact method is new or was changed, or it is an email address that was never verified. | **Nothing is sent** | **Nothing is sent** |
| **Recommended to verify** | A mobile or home number from before verification existed that nobody has changed since. | Not possible for email | Still sent for now. Verify it anyway: this exception will not stay. |

- This covers call dispatches, messages, notifications, calendar and shift reminders, trouble alerts and chat, on every channel that uses the address or number.
- Resgrid **skips** an unverified channel without an error. The call is still dispatched, and the member's other channels still work.
- **Push notifications do not need verification.** They work as soon as the member signs in to a Resgrid app and allows notifications.
- Password reset emails, invitations and the verification code itself are still sent to an unverified address.

<a id="how-verification-works"></a><a id="email-verification"></a><a id="mobile-number-verification"></a><a id="home-number-verification"></a>

## Verify your email address and phone numbers

A yellow bar at the top of every web page tells you when something is not verified: *Your email address or mobile number is not verified, so Resgrid is not sending you messages, dispatches or notifications there.*

![Yellow bar on the web dashboard with the Verify them on your profile link](/img/web-app/contact-verification/bar.png)

1. Click **Verify them on your profile** in the bar, or click your name at the top left and choose **Profile**.
2. Find the yellow box under **Email**, **Mobile Number** or **Home Number**, and click **Verify**.

   ![Profile page with an unverified email address, its warning and the Verify button](/img/web-app/contact-verification/unverified.png)

3. Open your mailbox, or wait for the text message, and copy the 6-digit code. The code for a home number also arrives as a **text message**, so a landline that cannot receive texts cannot be verified. Use a mobile number for voice callouts instead.
4. Type the code into the small box that opened and click the **Save** button next to it.

   ![Code entry box under the email address on the profile page](/img/web-app/contact-verification/code.png)

5. A green check mark shows that the contact method is verified. Repeat the steps for the others.

   ![Profile page with a verified email address](/img/web-app/contact-verification/verified.png)

:::tip Correct the address first
If the address or number is wrong, correct it and click **Save** before you ask for a code. The code goes to the value that is saved, not to the one you are typing.
:::

<a id="verification-code-rules"></a>

### Limits on codes

| Rule | Value |
|---|---|
| A code is valid for | 30 minutes |
| Codes you can request | 3 per contact method per hour |
| Codes you can try | 5 per contact method per day (the count starts again at midnight UTC) |

<a id="what-happens-when-contact-information-changes"></a><a id="admin-created-personnel"></a>

## When verification starts over

| What happened | Result |
|---|---|
| A member or an administrator changes the email address or a number | That contact method is unverified and stops working until the member enters a new code. |
| An administrator adds a person, or a person is imported or accepts an invitation | Every contact method starts unverified. |
| The profile is saved without changing the contact method | Nothing changes. |

An administrator cannot verify for somebody else. The code goes to the member, and that is the point of it.

## For administrators: get everyone verified

1. Send a [communication test](communication-tests) on the email and text channels. The report marks each member whose channel was skipped because the contact method is not verified.
2. Tell those members by push notification, in person or with an [announcement](announcements) in the apps. An email will not reach them.
3. Ask them to follow [the steps above](#verify-your-email-address-and-phone-numbers).
4. Repeat the test until the list is empty, and then once a quarter.

## A new department has to verify first

A department made through sign up is **not active** until the person who registered it verifies their email address. This keeps people from creating departments with somebody else's address.

1. Sign up. Resgrid emails you a 6-digit code.
2. Your profile opens with the message *Your department isn't active yet.* Enter the code under the email address and click the **Save** button next to it.
3. Continue to your dashboard. The welcome email arrives now.

Until then the web app shows only your profile, the plan pages and sign out, and the mobile apps cannot be used. If the address has a typing mistake, correct it, save, and send a new code. Departments that existed before this rule are not affected.

## Setup examples

| Department type | How to use it |
|---|---|
| **Volunteer fire, CERT** | Make verification part of the welcome evening: everyone verifies email and mobile number on the spot. Volunteers are paged on their own phones, so an unverified number is a member who does not come. |
| **Career fire, 911 EMS** | Verify during onboarding, before the first shift. Include the home number only if you use voice callouts to a line that can receive texts. |
| **Search and rescue** | Check with a communication test before the season starts. Callouts are rare, so nobody notices a changed number until it matters. |
| **Emergency management, IMT** | Partner liaisons are rarely signed in. Verify their email address when you invite them, because email is often their only channel. |
| **Security, transport, delivery** | People change often. Add "verify mobile number" to the hiring checklist, and run a test after every group of new starters. |
| **Industrial ERT** | Members may not carry a phone in the process area. Verify email for the control room and team leaders, and rely on push on the shared devices. |

<a id="common-errors-and-resolutions"></a>

## Troubleshooting

| What you see | What to do |
|---|---|
| Emails stopped in December 2026 for a long-standing member | Their address was never verified. They verify it once and email resumes at once. Emails from before are not sent again. |
| No code arrives by email | Look in the spam folder, and check the saved address. Ask your mail administrator to allow the address Resgrid sends from. |
| No code arrives by text message | Check the number and that the line can receive texts. If you ever replied `STOP` to a Resgrid number, text `START` to it. |
| *Verification failed. Please check the code and try again.* | Use the newest code. A new code replaces the one before it. |
| *Too many verification attempts. Please try again later.* | You reached a limit from the [table above](#limits-on-codes). Wait an hour for a new code, or until the next day for more tries. |
| A verified member still gets nothing | Check their notification options and the staffing levels your department mutes: [Notifications & Alerts](../troubleshooting/notifications-and-alerts). |

## Technical reference

| Item | Value |
|---|---|
| Stored state | `UserProfile.EmailVerified`, `MobileNumberVerified`, `HomeNumberVerified`: `true` verified, `false` pending, `null` never verified |
| Rules | `ContactVerificationExtensions`: `IsContactMethodAllowedForSending` (email) and `IsPhoneNumberAllowedForSending` (text and voice) |
| API | [`/api/v4/ContactVerification`](../api/contact-verification): `SendVerificationCode`, `ConfirmVerificationCode` |
| New departments | Department setting 159 `PendingEmailActivation`. The API refuses requests for a pending department with `department_pending_activation` |

Self-hosted servers can change the rules in `VerificationConfig` (environment variables `RESGRID__VerificationConfig__<name>`):

| Setting | Default | What it does |
|---|---|---|
| `AllowLegacyUnverifiedPhoneNumbers` | `true` | Texts and calls numbers from before verification existed. Set it to `false` once your members have verified, so that every text needs a verified number. |
| `AllowLegacyUnverifiedContacts` | `false` | Sends to every contact method that was never verified, email included. Only meant as an emergency way back: turn it on and anyone can point a member's account at an address that is not theirs. |
| `RequireVerifiedEmailToActivateNewDepartments` | `true` | New departments wait for the code. **Set it to `false` on a server that cannot send email**, or nobody can activate a new department. |
| `VerificationCodeExpiryMinutes`, `VerificationCodeLength` | `30`, `6` | How long a code is valid, and how many digits it has. |
| `MaxVerificationSendsPerHour`, `MaxVerificationAttemptsPerDay` | `3`, `5` | The limits above. |
