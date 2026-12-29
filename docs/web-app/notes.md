---
sidebar_position: 24
title: Notes
---

# Notes

**Notes** are the department's bulletin board and knowledge base: short articles with a **category**, for everyone or for administrators only, readable on the web and in the apps. Use them for standing orders, gate codes, hydrant out-of-service notices, meeting minutes, or *how do I …* answers.

**Left menu → Notes.** Categories come from **Department → Types → Note categories**.

![Notes](/img/web-app/notes/index.png)

<AcademyVideo id="10-knowledge" />

## Note List

Displays all notes for the department.

## Creating Notes

**Authorization:** `CanUserAddNoteAsync` runtime check

![New note](/img/web-app/notes/new-note.png)

### Note Fields

| Field | Required | Description |
|-------|----------|-------------|
| Title | Yes | Note title |
| Body | Yes | Note content (HTML-decoded before storage) |
| Category | No | Classification category |
| Admin Only | No | Restrict to admin view (admin-only setting) |

Non-admin users cannot set the admin-only flag (forced to `false`).

Creates `AuditEvent` (NoteAdded).

## Viewing Notes

Validates department ownership. Displays full note content with department context.

## Editing Notes

**Authorization:** `CanUserEditNoteAsync` runtime check

Modify note title, body, category, and admin-only flag. Body is HTML-decoded before storage.

Creates `AuditEvent` (NoteEdited).

## Deleting Notes

Delete a note when it is no longer true. Old gate codes and road closures are worse than none, because somebody will act on them. For something that ends by itself, an [announcement](announcements) with an end time is the better choice.

| Where | Who can delete |
|---|---|
| **Website** | Department administrators |
| **Resgrid apps** (Responder, Unit, Dispatch, BigBoard) | Department administrators: every note. Other members: the notes **they wrote** themselves, as long as they may create notes. Administrator-only notes stay with administrators. |

**On the website**

1. Open **Notes** and click the note.
2. Click **Delete Note** and confirm.

![Note page with the Edit and Delete buttons](/img/web-app/notes/view.png)

**In an app**

1. Open **Notes**. In the Dispatch console, the note is also in the **Notes** panel.
2. Tap the bin on the note's card, or open the note and tap **Delete**. You only see it on notes you may delete.
3. Confirm. The note is gone for everyone.

![Confirming the deletion of a note in the Dispatch app](/img/apps/dispatch/note-delete.png)

The apps need a connection to delete a note. A deleted note cannot be brought back; who deleted it is kept in the [audit log](security-permissions#audit-logs).

## Note Categories

Categories are managed through the [Types & Configuration](types-configuration) module:
- `GetDepartmentNotesCategories` returns distinct categories for filtering

## Setup examples

| Department type | How to set it up |
|---|---|
| **Fire** | Categories: Standing orders, Road closures (delete when open), Hydrants out of service, Meeting minutes. |
| **EMS** | Hospital contact numbers, Protocol updates, Narcotics count procedure. |
| **SAR** | Callout procedure, Radio channel plan, Cache combination (restrict who can view via permissions). |
| **Emergency management** | Situation reports during activations (delete after the event), Contact updates. |
| **Security** | Site-specific notes per client group, Alarm codes (prefer Records occupancies for gate codes). |
| **Dispatch center** | Let dispatchers create notes. They post *Road closed at mile 12* during the shift and delete it themselves when it opens, without waiting for an administrator. |
| **Industrial ERT** | Impairments and isolations of the day, written by the shift lead and deleted at hand-back. |

## Technical reference

`NotesController`; routes `/User/Notes/{Index,NewNote,View,Edit,Delete}`; permission `CreateNote`; event `NoteAddedEvent`; module switch `NotesDisabled`. v4 API: `Notes/SaveNote` and `DELETE Notes/DeleteNote?noteId=`; each note says in `CanDelete` whether the caller may delete it. Notes saved through the API can carry `StartsOn` and `ExpiresOn`; the apps hide a note outside those times. Audit events `NoteAdded`, `NoteEdited`, `NoteRemoved`.

### Interactions with Other Modules
| Module | Interaction |
|--------|-------------|
| **Types** | Note categories managed in Types controller |
| **Security** | Admin-only flag restricts access; imperative auth checks |
| **Department Settings** | Module can be enabled/disabled |
