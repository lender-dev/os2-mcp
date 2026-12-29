---
name: pricing-engine-crm-people
description: "CRM People and contact lists through MCP: searching and filtering contacts, reading and editing their fields, assigning them, archiving and restoring, linking a contact to opportunities, tasks, notes and call logs, and building manual, dynamic and smart contact lists with rules. Use when the user asks about a contact, person, lead, borrower in the CRM, the People table, who is assigned to someone, or a contact list or segment."
---

# CRM people and contact lists

> **Profile:** `?profile=crm`. Without it none of these tools are in the list.

Load `pricing-engine-crm` first for the ground rules.

## Finding and reading contacts

1. `crm_contact_search` - `search` matches names, email, phone and other table fields word by word. `filters` take a starred field code (or `assigned_to`, `created_at`, `updated_at`) with an operator. `view: mine` limits to contacts assigned to the user. Results show only the table's starred fields; `total` and `page` page through.
2. `crm_record_get` - every field value, keyed by code, and the assignee ids. SSNs come back masked. File fields are also listed under `files`; `crm_field_file` reads one.
3. `crm_link_update` - what the contact is linked to: opportunities (and whether it is their primary contact), tasks, notes and note folders, and call logs.

## Changing contacts

- `crm_record_create` - `values` by field code; check `crm_schema_get` first. Search before creating so you do not duplicate someone.
- `crm_record_update` (action: 'update') - only the codes you pass change; `null` clears a value.
- `crm_record_update` (action: 'set_assignees') - replace the assignees on several contacts at once (CRM admin). `crm_record_update` (action: 'update') with `assigned_to_user_ids` does it for one.
- `crm_record_archive` (confirm) - takes contacts out of the People table and every list. `restore: true` brings them back without confirmation.

## Links

- `crm_link_update` (action: 'link') - link a contact to an opportunity (as a secondary contact), a task, a note (`note_kind`: a markdown `document`, a quick-note `record`, or a `folder`, which links every note in it) or a call log. A task or call log belongs to one contact, so linking moves it.
- `crm_link_update` (action: 'unlink') - remove the link; both records stay. A call log cannot be unlinked, only moved to another contact or archived.

## Contact lists

- **manual**: hand-picked contacts. **dynamic**: whoever matches the rules, kept up to date. **smart**: the rules plus hand-picked additions, with exclusions for rule matches removed by hand.
- `crm_list_list` and `crm_list_get` (rules and members, each marked `manual`, `dynamic` or `excluded`).
- `crm_list_save` - a rule is `{ field, operator, value }` with a contact field code or `assigned_to_user_id` / `created_at` / `updated_at`. `compare_to_field` compares against another field instead of a value. `rules_match` is `ALL` or `ANY`. Dynamic and smart lists need at least one rule.
- `crm_list_save` - passing `rules` replaces them all; membership is recomputed.
- `crm_list_members_update` and `crm_list_members_update` (action: 'remove') - hand-edit a manual or smart list. Removing a rule match from a smart list excludes it.
- `crm_list_members_update` (action: 'refresh') - re-run the rules now.
- `crm_list_delete` (confirm) - deletes the list for good; the contacts stay. Sequences sending to it stop picking people up, so check first.
