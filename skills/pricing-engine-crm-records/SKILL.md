---
name: pricing-engine-crm-records
description: "CRM opportunities, tasks, notes and call logs through MCP: the pipeline board and its stages, moving deals between stages, opportunity fields and contacts; creating, assigning, starring, completing and archiving tasks and their subtasks; writing markdown notes, organizing them in folders, sharing them and linking them to contacts, opportunities and tasks; logging calls. Use when the user asks about a CRM opportunity, deal stage or pipeline, a CRM task or to-do, a CRM note, or a call with a contact."
---

# CRM opportunities, tasks, notes and call logs

Load `pricing-engine-crm` first for the ground rules.

## Opportunities

- `listCrmOpportunityStages` - the pipeline stages, in board order.
- `listCrmOpportunities` - cards with stage, assignees, contacts (primary first) and the fields shown on the card. Filter by `contact_id`, `stage_id`, assignee or a name `search`.
- `getCrmOpportunity` - every field value (opportunity field codes from `getCrmFieldCatalog`) and all contacts, plus `files` for file fields.
- `createCrmOpportunity` - `name`, `stage_id`, a primary `contact_id`, `values` and assignees (CRM admin).
- `updateCrmOpportunity` - rename, move to another `stage_id`, change `values`, or replace assignees (CRM admin). A stage move notifies the assignees and runs stage-change workflows, so confirm the stage with the user.
- Extra contacts are added and removed with `linkCrmRecords` / `unlinkCrmRecords` (kind `opportunity`).
- `archiveCrmOpportunity` (confirm) - takes it off the board.

## Tasks

- `getCrmTaskOptions` - the status, priority and category ids.
- `listCrmTasks` - filter by contact, opportunity, assignee, status, priority, category, `starred`, `completed` or a `search`.
- `createCrmTask` - goes to the top of the list; set `assignee_user_id` to give it to someone (they are notified), and `contact_id` / `opportunity_id` to tie it to a record.
- `updateCrmTask` - any field; `completed: true` ticks it off; an empty string clears a value. Changing the assignee needs CRM admin.
- `archiveCrmTask` (confirm).
- Subtasks are a checklist: `addCrmSubtask`, `updateCrmSubtask` (rename, `completed`), `deleteCrmSubtask` (confirm).

## Notes

Notes are markdown. Only a note's author can move, archive, link or share it; a `write` share lets someone else edit the text.

- `listCrmNotes` - notes you wrote, that are shared with you, or that are linked to records you can see. `linked_to_id` finds the notes on a contact, opportunity or task (also in `listCrmRecordLinks`).
- `getCrmNote` - the full `content_md`.
- `createCrmNote` - `title`, `content_md`, an optional `folder_id`, and `link_to` records.
- `updateCrmNote` - `content_md` replaces the whole text, so read the note and edit it rather than retyping. `folder_id` moves it; `move_to_root` takes it out of its folder.
- `linkCrmNote` - link a note or folder to a contact, opportunity or task (`remove: true` unlinks). Everyone who can see the record can then read the note.
- `archiveCrmNote` (confirm).
- Folders: `listCrmNoteFolders`, `createCrmNoteFolder`, `updateCrmNoteFolder` (rename or move), `archiveCrmNoteFolder` (confirm; your notes inside are archived, other people's are moved out).
- Sharing (assigning a note to people): `listCrmNoteShareRecipients`, `getCrmNoteShares`, `setCrmNoteShares` (replaces the whole list; each person gets `read` or `write`, or `everyone` shares with the organization). Recipients are notified.

## Call logs

A call log belongs to one contact and is visible to whoever can see that contact. It records who logged it; it has no separate assignee.

- `listCrmCallLogs` - newest first, filtered by `contact_id`; `archived: true` for archived ones.
- `getCrmCallLog` - every field (call log field codes from `getCrmFieldCatalog`), plus `files` for file fields such as a call screenshot; `getCrmFieldFile` returns the image itself.
- `createCrmCallLog` - `contact_id` and `values`.
- `updateCrmCallLog` - change `values`, or move it to another `contact_id`.
- `archiveCrmCallLog` (confirm) - `restore: true` brings one back without confirmation.
