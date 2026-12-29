---
sidebar_position: 5
title: Languages
---

# Languages

The Resgrid website and the Resgrid apps can be used in **11 languages**. Each member picks their own, so a crew can share one department and still each work in the language they read fastest.

| Language | Website | Apps | Notes |
|---|---|---|---|
| English (United States) | Yes | Yes | The default |
| Spanish (Latin America) | Yes | Yes | |
| French | Yes | Yes | |
| German | Yes | Yes | |
| Italian | Yes | Yes | |
| **Dutch** | Yes | Yes | New in December 2026. The wording has not been reviewed by a native speaker yet. |
| Swedish | Yes | Yes | |
| Polish | Yes | Yes | |
| Ukrainian | Yes | Yes | |
| Greek | Yes | Yes | |
| Arabic | Yes | Yes | The layout runs from right to left |

A text that has no translation yet shows in English. If you see one, or a translation that is wrong, [tell us](../get-started/support) which page and language it was on.

## Change your language on the website

1. Click the **flag** in the bar at the top right of any page. The sign-in page has the same flag.
2. Pick your language. The page reloads in that language.

![Language menu opened from the flag in the top bar](/img/web-app/home/language-menu.png)

![Web dashboard in Dutch](/img/web-app/home/dashboard-dutch.png)

The website remembers the choice **in that browser** for a year. In another browser, or on another computer, it starts in that browser's own language.

Set **Language** on your profile too: click your name at the top left, choose **Profile**, pick the language and click **Save**. Your profile's language decides the language of a few notices Resgrid writes for you, such as [staffing and shift notices](../web-app/notifications).

## Change your language in the apps

1. Open the app's menu and tap **Settings**.
2. Under **Preferences**, tap **Language** and pick one. The app changes at once.

![Settings in the Responder app with the Language option](/img/apps/responder/settings-language.png)

![Responder home screen in Dutch](/img/apps/responder/home-dutch.png)

An app starts in the language of the phone, tablet or computer it runs on, or in English when Resgrid does not have that language. The choice you make belongs to **that device**, not to your account, and stays after you sign out. A tablet in a vehicle can keep the department's language while its crew use their own phones in another.

## What is not translated

| Part | Language |
|---|---|
| Call names, notes, messages, announcements, station and unit names | As your members typed them. Resgrid does not translate them. |
| Custom statuses, call types, priorities and roles | As you named them. Name them in the language your radio traffic uses. The apps make one exception: a status or staffing level that still has a standard English name, such as *Available* or *On Scene*, shows in the member's language. The website shows the name as it is. |
| Dispatch emails, text messages and voice callouts | The surrounding text is English. The call's own text is in the language it was entered in. |
| Documentation, Resgrid Academy and support | English |

The website uses your department's settings, not your language, for the 12- or 24-hour clock and the time zone.

## Where it helps

| Department type | Use |
|---|---|
| **Fire and EMS in bilingual regions** | Dispatchers work in one language and crews in another, for example Dutch and French in Belgium. Agree on one language for status and unit names, because those are the same for everyone. |
| **Security, delivery, cleaning and field service** | Staff often read another language best. Let each person set their own phone when they are hired. |
| **Industrial ERT, contract services** | International contractors use the app in their own language. Keep procedures in both languages in [Documents](../web-app/documents) or [Protocols](../web-app/protocols/). |
| **Emergency management, IMT** | International teams share one incident in their own languages. Put the agreed working language in the first note of the incident. |

For callers who report an emergency in another language, see [Multilingual Dispatch and Intake](../web-app/intake-channels/multilingual-dispatch-intake).

## Technical reference

| Item | Value |
|---|---|
| Languages | `SupportedLocales.SupportedLanguagesMap` in `Resgrid.Localization`: `en`, `es`, `sv`, `de`, `fr`, `it`, `nl`, `pl`, `uk`, `ar`, `el` |
| Website texts | `.resx` files per area and view, for example `Areas/User/Home/EditProfile.en.resx` and `EditProfile.nl.resx`. A marker class next to them names the set |
| App texts | One JSON file per language in the Omni repository's `i18n` package |
| Stored choice | Website: a browser cookie, set by the flag menu and when the member saves their own profile (`UserProfile.Language`). Apps: on the device |
| Missing text | English is used |
