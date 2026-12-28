---
name: pricing-engine-crm-people
description: "CRM People and contact lists through MCP: searching and filtering contacts, reading and editing their fields, assigning them, archiving and restoring, linking a contact to opportunities, tasks, notes and call logs, and building manual, dynamic and smart contact lists with rules. Use when the user asks about a contact, person, lead, borrower in the CRM, the People table, who is assigned to someone, or a contact list or segment."
---

# CRM people and contact lists

Load `pricing-engine-crm` first for the ground rules.

## Finding and reading contacts

1. `searchCrmContacts` - `search` matches names, email, phone and other table fields word by word. `filters` take a starred field code (or `assigned_to`, `created_at`, `updated_at`) with an operator. `view: mine` limits to contacts assigned to the user. Results show only the table's starred fields; `total` and `page` page through.
2. `getCrmContact` - every field value, keyed by code, and the assignee ids. SSNs come back masked. File fields are also listed under `files`; `getCrmFieldFile` reads one.
3. `listCrmRecordLinks` - what the contact is linked to: opportunities (and whether it is their primary contact), tasks, notes and note folders, and call logs.

## Changing contacts

- `createCrmContact` - `values` by field code; check `getCrmFieldCatalog` first. Search before creating so you do not duplicate someone.
- `updateCrmContact` - only the codes you pass change; `null` clears a value.
- `setCrmContactAssignees` - replace the assignees on several contacts at once (CRM admin). `updateCrmContact` with `assigned_to_user_ids` does it for one.
- `archiveCrmContacts` (confirm) - takes contacts out of the People table and every list. `restore: true` brings them back without confirmation.

## Links

- `linkCrmRecords` - link a contact to an opportunity (as a secondary contact), a task, a note (`note_kind`: a markdown `document`, a quick-note `record`, or a `folder`, which links every note in it) or a call log. A task or call log belongs to one contact, so linking moves it.
- `unlinkCrmRecords` - remove the link; both records stay. A call log cannot be unlinked, only moved to another contact or archived.

## Contact lists

- **manual**: hand-picked contacts. **dynamic**: whoever matches the rules, kept up to date. **smart**: the rules plus hand-picked additions, with exclusions for rule matches removed by hand.
- `listCrmContactLists` and `getCrmContactList` (rules and members, each marked `manual`, `dynamic` or `excluded`).
- `createCrmContactList` - a rule is `{ field, operator, value }` with a contact field code or `assigned_to_user_id` / `created_at` / `updated_at`. `compare_to_field` compares against another field instead of a value. `rules_match` is `ALL` or `ANY`. Dynamic and smart lists need at least one rule.
- `updateCrmContactList` - passing `rules` replaces them all; membership is recomputed.
- `addCrmListMembers` and `removeCrmListMembers` - hand-edit a manual or smart list. Removing a rule match from a smart list excludes it.
- `refreshCrmContactList` - re-run the rules now.
- `deleteCrmContactList` (confirm) - deletes the list for good; the contacts stay. Sequences sending to it stop picking people up, so check first.
