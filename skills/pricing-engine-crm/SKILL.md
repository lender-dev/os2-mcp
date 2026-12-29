---
name: pricing-engine-crm
description: "Ground rules for the Pricing Engine CRM workspace through MCP: who can see which records, CRM admins, field codes and the field catalog, assignees, confirmations, and which CRM skill to load. Use when the user mentions the CRM, People, contacts, leads, contact lists, opportunities, CRM tasks, CRM notes, call logs, the CRM inbox, sequences or CRM workflows."
---

# The CRM workspace

> **Profile:** `?profile=crm`. Without it none of these tools are in the list. The CRM also needs the user to have CRM workspace access; if the tools are still missing after adding the profile, an admin grants access.

The CRM is a separate workspace of Pricing Engine. Its tools exist only for users with CRM access. When they are missing, the user has no CRM access in this organization; an admin grants it.

## Ground rules

- **Visibility follows assignment.** CRM admins (CRM Owner or Admin) see every contact, opportunity and task. Everyone else sees only records assigned to them. A record you cannot see answers `NOT_FOUND`, exactly like one that does not exist.
- **Only CRM admins change assignment.** `member_search` (scope: 'crm') says whether the user is an admin and lists who records can be assigned to. A non-admin's new contact is assigned to them.
- **Values are keyed by field code.** Contacts, opportunities and call logs have org-configured fields. Call `crm_schema_get` for the entity before writing: each field's `code`, `type`, dropdown `options` and `ai_description` (what it means and how to fill it). Fields described as computed or hidden are filled by the CRM; leave them alone.
- **File fields take a file, not text.** A `file` field (its catalog entry carries `value_format`) takes a public https URL, a data: URI, `{ content_base64, filename, mime_type }` or `{ source_url, filename }` in `values`; the CRM uploads it and stores it like a file picked in the UI. PDF, DOC, DOCX, JPG, PNG or TIFF, up to 25 MB. Any other text is refused. `crm_field_file` (action: 'upload') attaches a file to an existing record's field. Reads return the file's storage path in `values`; pass it back unchanged to keep the file.
- **Reading a file field.** `crm_record_get`, `crm_record_get` (record_type: 'opportunity') and `crm_record_get` (record_type: 'call_log') add a `files` object beside `values`: for each file field with a value, its `file_name`, `mime_type` and a `download_url` that works for 10 minutes (a value that was never a real file shows as `unreadable`). To read the file itself, call `crm_field_file` with `entity`, `record_id` and the field code: you get the metadata, a fresh `download_url` and `file_content` - base64 for images, PDFs, DOC and TIFF (images and PDFs come through as files you can look at), or extracted text for DOCX. Files over 3 MB come back as the link only; share it with the user rather than retrying. The same visibility rules apply: a record you cannot see answers `NOT_FOUND`.
- **Archive, don't delete.** Archiving a record (with `confirm`) hides it everywhere and can be undone with `restore: true`. Removing a link deletes only the link.
- **Writes have consequences.** Creating or editing a contact runs the org's CRM workflows and re-evaluates dynamic contact lists. Say what you will change before you change it.

## Ids you will see

| Id | Looks like | Comes from |
|----|------------|------------|
| contact `id` | uuid | `crm_contact_search` |
| contact list `id` | integer | `crm_list_list` |
| `user_id` | Clerk id (`user_…`) | `member_search` (scope: 'crm') |
| opportunity `id` | uuid | `crm_record_list` |
| `stage_id` | integer | `crm_schema_get` (include: ['stages']) |
| task `id` | uuid | `crm_record_list` (record_type: 'task') |
| status, priority, category ids | integer | `crm_schema_get` (include: ['task_options']) |
| note and folder `id` | uuid | `crm_record_list` (record_type: 'note'), `crm_record_list` (record_type: 'note_folder') |
| call log `id` | uuid | `crm_record_list` (record_type: 'call_log') |
| email `account_id`, phone `line_id` | uuid | `crm_inbox_account_list` |
| conversation `id` (SMS/iMessage) | uuid | `crm_conversation_list` |
| email `thread_id` | Gmail/Outlook id | `crm_conversation_list` (channel: 'email') |
| template `id` | uuid, with its `kind` | `crm_template_list` |
| sequence `id`, step `step_id` | uuid | `crm_sequence_list`, `crm_sequence_get` |
| workflow `id`, run `id` | uuid | `crm_workflow_list`, `crm_workflow_list` (include: ['runs']) |

## Which CRM skill to load

| Task | Skill |
|------|-------|
| Find, create, edit, assign or archive contacts; what a contact is linked to; contact lists | `pricing-engine-crm-people` |
| Opportunities and the pipeline, tasks and subtasks, notes and note folders (sharing, links), call logs | `pricing-engine-crm-records` |
| The inbox (SMS, iMessage, email), sending, merge tags, email and text templates, Do Not Email, connecting integrations | `pricing-engine-crm-inbox` |
| Email sequences: steps, senders, enrolling lists, launching and pausing | `pricing-engine-crm-sequences` |
| Workflows: building and editing the graph, publishing, running, reading runs | `pricing-engine-crm-workflows` |
