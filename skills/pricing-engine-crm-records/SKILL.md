---
name: pricing-engine-crm-records
description: "CRM opportunities, tasks, notes and call logs through MCP: the pipeline board and its stages, moving deals between stages, opportunity fields and contacts; creating, assigning, starring, completing and archiving tasks and their subtasks; writing markdown notes, organizing them in folders, sharing them and linking them to contacts, opportunities and tasks; logging calls. Use when the user asks about a CRM opportunity, deal stage or pipeline, a CRM task or to-do, a CRM note, or a call with a contact."
---

# CRM opportunities, tasks, notes and call logs

> **Profile:** `?profile=crm`. Without it none of these tools are in the list.

Load `pricing-engine-crm` first for the ground rules.

## Opportunities

- `crm_schema_get` (include: ['stages']) - the pipeline stages, in board order.
- `crm_record_list` - cards with stage, assignees, contacts (primary first) and the fields shown on the card. Filter by `contact_id`, `stage_id`, assignee or a name `search`.
- `crm_record_get` (record_type: 'opportunity') - every field value (opportunity field codes from `crm_schema_get`) and all contacts, plus `files` for file fields.
- `crm_record_create` (record_type: 'opportunity') - `name`, `stage_id`, a primary `contact_id`, `values` and assignees (CRM admin).
- `crm_record_update` (record_type: 'opportunity') - rename, move to another `stage_id`, change `values`, or replace assignees (CRM admin). A stage move notifies the assignees and runs stage-change workflows, so confirm the stage with the user.
- Extra contacts are added and removed with `crm_link_update` (action: 'link') / `crm_link_update` (action: 'unlink') (kind `opportunity`).
- `crm_record_archive` (record_type: 'opportunity') (confirm) - takes it off the board.

## Tasks

- `crm_schema_get` (include: ['task_options']) - the status, priority and category ids.
- `crm_record_list` (record_type: 'task') - filter by contact, opportunity, assignee, status, priority, category, `starred`, `completed` or a `search`.
- `crm_record_create` (record_type: 'task') - goes to the top of the list; set `assignee_user_id` to give it to someone (they are notified), and `contact_id` / `opportunity_id` to tie it to a record.
- `crm_record_update` (record_type: 'task') - any field; `completed: true` ticks it off; an empty string clears a value. Changing the assignee needs CRM admin.
- `crm_record_archive` (record_type: 'task') (confirm).
- Subtasks are a checklist: `crm_record_update` (action: 'add_subtask'), `crm_record_update` (action: 'update_subtask') (rename, `completed`), `crm_record_update` (action: 'delete_subtask') (confirm).

## Notes

Notes are markdown. Only a note's author can move, archive, link or share it; a `write` share lets someone else edit the text.

- `crm_record_list` (record_type: 'note') - notes you wrote, that are shared with you, or that are linked to records you can see. `linked_to_id` finds the notes on a contact, opportunity or task (also in `crm_link_update`).
- `crm_record_get` (record_type: 'note') - the full `content_md`.
- `crm_record_create` (record_type: 'note') - `title`, `content_md`, an optional `folder_id`, and `link_to` records.
- `crm_record_update` (record_type: 'note') - `content_md` replaces the whole text, so read the note and edit it rather than retyping. `folder_id` moves it; `move_to_root` takes it out of its folder.
- `crm_record_update` (action: 'link_note') - link a note or folder to a contact, opportunity or task (`remove: true` unlinks). Everyone who can see the record can then read the note.
- `crm_record_archive` (record_type: 'note') (confirm).
- Folders: `crm_record_list` (record_type: 'note_folder'), `crm_record_create` (record_type: 'note_folder'), `crm_record_update` (record_type: 'note_folder') (rename or move), `crm_record_archive` (record_type: 'note_folder') (confirm; your notes inside are archived, other people's are moved out).
- Sharing (assigning a note to people): `member_search` (scope: 'crm'), `crm_record_get` (include: ['shares']), `crm_record_update` (action: 'set_shares') (replaces the whole list; each person gets `read` or `write`, or `everyone` shares with the organization). Recipients are notified.

## Call logs

A call log belongs to one contact and is visible to whoever can see that contact. It records who logged it; it has no separate assignee.

- `crm_record_list` (record_type: 'call_log') - newest first, filtered by `contact_id`; `archived: true` for archived ones.
- `crm_record_get` (record_type: 'call_log') - every field (call log field codes from `crm_schema_get`), plus `files` for file fields such as a call screenshot; `crm_field_file` returns the image itself.
- `crm_record_create` (record_type: 'call_log') - `contact_id` and `values`.
- `crm_record_update` (record_type: 'call_log') - change `values`, or move it to another `contact_id`.
- `crm_record_archive` (record_type: 'call_log') (confirm) - `restore: true` brings one back without confirmation.
