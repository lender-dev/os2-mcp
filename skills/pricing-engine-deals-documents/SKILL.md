---
name: pricing-engine-deals-documents
description: "Working on Pricing Engine deals through MCP: finding deals, reading and editing fields, where a value came from, stages and step buttons, tasks, conditions, assignments, the deal Chat panel and Messages (External and Internal rooms, mentions, attachments, reactions), vendor integrations (credit, appraisal, flood), the Appraisals, Credit and Background pages, and the Documents tab (upload, labels, types, extractions, requirements, zip export, stacked PDFs), and loan applications (link, borrowing entity, guarantors, signed and unsigned downloads, uploading a completed application). Use when the user names a deal, borrower, property, loan file, appraisal, credit report, background check or application, or asks about its documents, conditions, chat or application."
---

# Deals and documents

> **Profile:** the default endpoint covers this playbook. A few steps need `?profile=extended` (document reprocessing, extraction review, section buttons, chat edits, signature drafts); the step says so where it applies. The one CRM reference (`integration_list` with `scope: 'crm'`) needs `?profile=crm`.

Every deal tool takes a `deal_id`. When the user names a deal by address, borrower or loan number, call `deal_search` first and confirm the match if there is more than one.

## Reading a deal

- `deal_search` - search by display name; omit `query` for every deal, newest first.
- `deal_get` - stored fields keyed by `input_code`, with labels. Pass `field_codes` to narrow it.
- `deal_get` (include: ['expanded']) - every visible field with calculated values applied, and each linked record (borrower, entity, guarantor, program) resolved into its full row. Use it when you need the linked party's details.
- `deal_activity_list` - the activity feed: field edits with from/to values, uploads, stage changes, tasks, signatures, and chat messages posted through these tools.

## Where a value came from

1. `deal_get` (include: ['provenance']) - for each field: value, source (calculated, extracted, linked, manual, empty), the formula, the extracted value and whether it matches, and who last edited it. Pass `explain_code` for one field's full formula tree and every document extraction behind it.
2. `deal_get` (include: ['logic']) - the rules behind one field: when it is hidden, required or locked, and how it is calculated (fixed value, copy, formula, automation or SQL, with the full SQL text).
3. `deal_field_sql_evaluate` - run that field's configured SQL for this deal and see what it returns. You cannot pass your own SQL. A result that differs from the stored value usually means a rule condition chose another action.
4. `deal_get` (include: ['extraction_sources']) - which document agents can fill each field, on which document types, in priority order (lowest number wins when documents disagree).

## Editing a deal

- `deal_update` - write fields by `input_code`. The change is applied as soon as you call it: there is no approval step. A deal this caller cannot open is refused, and fields they may not edit come back in `skipped`. A table is an array of row objects; pass only the rows to keep. Do not write fields whose catalog `sources` say `calculated`.
- `deal_create` (confirm) - only when the user asks for a new deal, never as a step toward pricing. Run `deal_search` first to avoid duplicates.

## Deal chat and Messages

The deal page's Chat panel has two rooms. **External** is seen by everyone on the deal, including borrowers, brokers and partner organizations. **Internal** is seen only by the internal organization; it exists for the user only when the active organization is internal. Conversations > Messages shows the same rooms' threads across deals. The app has no separate comment thread: the old `listDealComments` and `addDealComment` names were this same chat.

1. `chat_message_list` (scope: 'rooms') - the rooms the user can open, whether they can post, and unread counts.
2. `chat_message_list` (scope: 'room') - a room's messages oldest first, with authors and their organizations, @mentions, attachments with download links, reactions and reply counts. `next_before_cursor` pages back. `chat_message_list` (scope: 'thread') reads one message's thread.
3. `member_search` (scope: 'deal') - who the room's @ menu offers. `ai-agent` asks the deal AI Agent, which replies in the thread.
4. Files: `chat_message_send` (action: 'attach') stages one for a room (base64, a public https link such as `document_get` or `term_sheet_generate` returns, or a `deal_document_id`) and returns a `file_id`. A file staged for one room can't be sent in the other.
5. `chat_message_send` (confirm) posts a new message; `chat_message_send` (action: 'reply') (confirm) answers one. Without confirm both return a preview: the exact text, the room, who is mentioned, which deal members are notified. Show it and say which room it goes to, especially External.
6. `chat_message_update` (action: 'react') / `chat_message_update` (action: 'unreact') take a unicode emoji. `chat_message_update` and `chat_message_update` (action: 'delete') (confirm) work on the user's own messages only.
7. Messages: `chat_message_list` (filter by room, deal, search text or unread), `chat_message_list` (scope: 'conversation') for one thread, `chat_message_send` (confirm) to reply in it or start one on a deal.

Messages appear live in open Chat panels and are logged in the Activity Log; an Internal message's log entry carries no text.

## Stages

Prefer step buttons: they check the stage rules, then send the stage's emails and fire its automations, as clicking the step does.
1. `deal_get` (include: ['step_buttons']) - current stage, and for each stage whether its button can be pressed and why not.
2. `deal_stage_move` (action: 'press_button') (confirm) - press it. A blocked press returns the reason and changes nothing.

`deal_get` (include: ['stages']) and `deal_stage_move` (confirm) move the stage directly, skipping the step rules. Use them only when the user explicitly asks for a raw stage move.

## Tasks and buttons

- `deal_task_list` returns each task's `meaning`: what that template is for, when it counts as done, and when to press its button. `meaning` is the template's AI Description (Settings > Deals > Tasks > AI Descriptions), shared by every copy of the template, including the per-person rows. When `meaning` is null, do not guess past the title. The description people see on the deal page is separate and is not `meaning`.
- `deal_task_list` (include: ['statuses']), then `deal_task_update` to mark a task done, skipped or to do.
- `deal_task_update` (action: 'run_button') (confirm) - run a task's automation button.
- Form buttons: `deal_task_update` (action: 'get_form') for the fields and known values, then `deal_task_update` (action: 'submit_form') (confirm) with `answers` keyed by field key. Validation errors come back per field and nothing is saved.
- Details section buttons, such as Pull from Loan: `deal_button_list`, then `deal_button_run` (which asks for `confirm`). The run saves nothing by itself. `review` is each changed field and each changed table row, with the current value and the returned value. `unchanged` already matched. Show that list. Then `deal_button_run` (action: 'accept_review') with the `review_id`: `accept_all` saves every pending item, and `accept` / `reject` take item ids (a field code, or a table row such as `schedule_a_entity_ownership:0`). Rejected items are not written. Ids you leave out stay pending. This does not run the button again. Report the result lists as they are: `saved` were written, `unchanged` already held that value, `skipped` are locked or calculated fields, and `not_linked` returned a name that matched no single record, so the deal kept its link. Pass `apply_returned_inputs: true` only when the user already said to keep every result.

## Conditions

1. `condition_list` - open conditions by default, with status, who set it (ai/human), AI reasoning and the satisfying documents. `condition_get` has the full reasoning, agent findings, rule trace and history.
2. Decide one with `condition_update`: `approved`; `overridden_satisfied`, `overridden_unsatisfied` or `overridden_na` (overrides the AI; `reason` required); `waived` (internal users; `reason` required); `revert`. `lock_ai` keeps later AI runs from changing it. Confirm overrides and waivers with the user.
3. Or set a status by hand with `condition_update` (action: 'set_status') (codes from `condition_list` (include: ['statuses'])).
4. `condition_update` (action: 'snooze') - until a date, a document type arriving, or a stage; `release: true` ends it.
5. `condition_evaluate` (confirm) re-runs the AI in the background; read results with `condition_list` a minute or two later.

The broker-facing condition list: `condition_report` reads it, `condition_report` (action: 'generate') (confirm) writes it with AI (`mode: 'missing'` only adds sections; `'all'` replaces people's edits), `condition_report` (action: 'export') gives a PDF or Word link, and `condition_report` (action: 'email') (confirm) sends it.

## Assignments

1. `assignment_list` - who holds which role on a deal, loan, borrower, entity or broker.
2. `member_search` for the person's `user_id`, `assignment_list` for the `role_type_id`.
3. `assignment_set` - admins only. The assignee is notified and gains access, so confirm the person and role first.

## Vendor integrations (credit, background, appraisal, flood, documents, exports)

1. `vendor_tool_list` - integrations and their ids. Pass a real `tool_id` from it.
2. To run one, use the tool's form: `vendor_tool_run` with `page` `deal`, the `tool` and `button`, and the `deal_id` (see Running a tool from a page). It applies the form's defaults, the deal's prefill, logic rules and connection, like the button on the deal. Most runs place a **billable vendor order**. State the vendor and cost implication before asking.
3. Vendor work is asynchronous: `vendor_run_list` with a `submission_id` polls one run, and with a `deal_id` lists the deal's history. `vendor_run_update` (action: 'refresh') asks the vendor for fresh status.
4. `vendor_run_list` (include: ['documents']) - the reports a run produced. `vendor_run_update` (confirm) cancels an open order where the vendor supports it.

## Appraisals, Credit, and Background pages

These are the org-wide pages, not the button that places a new order. A credit pull, background check or new appraisal is the page's run sheet (next section).

1. `input_catalog_get` before you interpret a column. `meaning` is what the org wrote in AI Descriptions. When `meaning` is null, do not guess past the label.
2. `record_list` with `record_type` `appraisal`, `credit`, or `background`. Values are keyed by `input_code`, and `input_meanings` explains them. Credit and background include logic-driven inputs the detail sheet computes (guideline checks, mid FICO), not only the starred table columns. `q` searches; `archived` lists archived credit and background rows.
3. `record_get` — one order's values, statuses, documents, and comments. `record_update` (action: 'update') saves the edit sheet (deal, status, due date, borrowers). `record_update` (action: 'comment') posts to the order chat.
4. The row's three-dot menu is in-app only. Over MCP, its actions are the tools themselves: `record_download` for Download and View Reports (one-hour links; when there is more than one, give them all, each with its label), `record_update` with `action: 'archive'` (confirm) or `'restore'`, and the payment link comes back on the record read. Assigned To and Organization only work in the app.
5. Direct downloads, all `record_download`: `record_type` 'credit' or 'background' returns every file on the report; for an appraisal, omit `report_number` to list the reports and then pass one, or pass `document_id` for a file attached to the order.
6. `record_get` (record_type: 'credit') and `record_get` (record_type: 'background') are the detail sheets: their `values` match the sheet, including logic-driven inputs. `record_update` (action: 'sync') (confirm) is the Sync Orders button. `record_update` (action: 'archive') (confirm) and `record_update` (action: 'restore') do the same as the row menu's Archive and Restore.

## Running a tool from a page

The run sheets' forms, button for button: `page` is `credit` (Run Credit), `background` (Run Background), `appraisal` (New Appraisal), `third_party` (3rd Party Orders) or `deal` (a tool on a deal). Credit and background run with or without a deal; appraisal and deal need one; for 3rd Party Orders each tool says (`deal`, `subjects`). A `deal_id` prefills the form from the deal, as picking the deal in the sheet does.

1. `vendor_tool_list` - the page's tools (e.g. Xactus, CLEAR, the AMCs), each with its `tool_id`, whether it takes a deal, and this org's connections: name, production or test, and which credentials are filled in.
2. `vendor_tool_get` - the form's inputs: options, required or required only when another input has a value, defaults, where each value comes from (the deal, the tool's logic rules, a default), and `meaning` (the org's AI description). When `meaning` is null, do not guess past the label. `default` already holds what the deal and the tool's logic rules set, and `vendor_tool_run` applies it without you sending it. Those values are the org's settings: don't override a logic or deal value unless the user explicitly asks. Send `values` only for inputs the user named or that `missing_required` asks for.
3. `vendor_tool_get` - the buttons (e.g. Pull credit report, Reissue report), when each shows, whether it needs a connection, and the inputs it needs.
4. `vendor_tool_run` (confirm) - press a button with the `deal_id` if any, the `borrower` or `entity` the form asks for (id, display id, or exact name), the `connection` the user chose, and only the `values` the user gave. It is a **billed vendor run**: name the tool, subject, connection and key choices when asking. `missing_required` lists what to ask for; `preview: true` checks without running.
5. `vendor_run_list` - poll the run. Once completed, `record.source_id` is the new row: the `report_id` for `record_get` (record_type: 'credit') / `record_download` (record_type: 'credit') or `record_get` (record_type: 'background') / `record_download` (record_type: 'background'), or the order for `record_get`.

## Integration connections

Settings > Integrations holds the vendor accounts the tools run on. These reads show what the user would see there: their personal connections plus those shared with the organization or globally. Secrets read `configured` (set) or empty and are never returned; identifiers such as client ids and usernames come back as stored. Nothing here creates, edits or tests a connection — that happens in Settings.

- `integration_list` - every visible connection with its `category` (credit, background, appraisal, flood, entity, title, docs, other), provider, scope (`personal`, `org`, `global`), owner, `environment` (production or sandbox), `enabled` (the on/off switch, null when the provider has none), `configured` and `missing_required`. Filter by `category`, `provider` (case-insensitive) or `scope`. Use it when a run has no connection or the user asks which vendor accounts exist.
- `integration_get` - one connection, plus `used_by`: workflows whose steps pick it and the step buttons and task buttons that run those workflows. Deal tools choose a connection per run, so they are not listed.
- `integration_list` - the supported providers by category, each with the fields a connection needs (`secret`, `required`) and how many connections the user can see.
- Connection test results are not stored, so `last_test` is null; the user runs Test connection in Settings.

## Documents

### Finding and opening
- `document_list` - every document with its `deal_document_id`, type, review and parse status, whether it is the active one for its type, and any pending AI type suggestion.
- `document_get` - a one-hour link to open it, or download it with `download: true`.
- `document_upload` (confirm) - from a public https `url` or `base64` (25 MB). Pass `document_type` so it is filed and its agents run.

### What is required
- `document_list` (include: ['requirements']) - the checklist: each type, whether it is required, uploaded and active counts, and whether it is missing. Its `document_type_id`s feed the tools below.
- `document_update` (change: 'requirement_override') - for this deal only, force a type required or not, shown or hidden; `null` returns to the rules.

### Types, labels and statuses
- The AI labeler's suggestions: `document_list` (include: ['classifications']), then `document_update` (change: 'classification') (confirm) with `accept` or `reject`. Accepting moves the document, **deletes its extractions and reviews**, and re-runs its agents in the background.
- `document_update` (change: 'type') (confirm) - move a document to another type by hand. Also deletes its extractions and reviews; follow with `document_process` (action: 'reprocess') to extract it as the new type.
- `document_update` (change: 'active') - only active documents feed the deal's values and condition checks. `exclusive: true` deactivates the type's other documents.
- `document_update` (change: 'auto_label') - proposes names from each type's label format. Without `apply: true` nothing changes: show the proposals first. `document_update` (change: 'rename') sets one name by hand; keep the extension.
- `document_list` (include: ['statuses']), then `document_update` (change: 'status') (internal organizations only).

### Extractions and AI
1. `document_get` (include: ['extractions']) - each extracted value with confidence, quotes, the deal's current value and whether they conflict, plus the document's validation checks. `only_conflicts` narrows it.
2. `document_extraction_review` - `accept` the AI value, `edit` with a corrected `value`, or `reject`; `type: 'check'` for validation checks. An accepted value is written to the deal when the document is the active one. Confirm before overriding a deal value.
3. Re-running, cheapest first:
   - `document_process` (action: 'reextract_field') (confirm) - one field on one document, by input code.
   - `document_process` (action: 'cross_references') - re-compare values across documents without re-extracting.
   - `document_process` (action: 'reprocess') (confirm) - restart from `analyze` (cheapest), `embed`, `chunks` or `parse`. Deletes the document's extractions and reviews first.
   - `document_process` (action: 'run_agents') (confirm) - every document, or `deal_document_ids`. Follow with `document_process` (action: 'progress').

### Exporting
- `document_export` - a one-hour zip link. `scope: 'active'`, `status_ids` and `deal_document_ids` narrow it.
- `document_export` (action: 'stack') (confirm) - merge documents in the given order into one PDF with a cover page, saved on the deal. Runs in the background: poll `document_export` (action: 'status') with the returned `document_file_id` until it is ready or failed.

A deal's Templates and Signature Requests tabs — editing and downloading a deal template, sending any document for e-signature, reminders and cancelling — are in the `pricing-engine-templates-signatures` skill.

## Loan applications

Application tools take `application`: the APP-#### id, the loan's LOAN-#### id, or the loan uuid.
- `application_list` lists the rows and `application_get` opens one: borrower-facing `application_link`, borrowing entity, guarantors and who has signed, signing progress, and any uploaded document with its parse status. The detail read also lists the unsigned download options.
- `borrower_search` - what the entity (`kind: 'entity'`) or guarantor (`kind: 'borrower'`) dropdown offers, matched the same way.
- `borrower_create` (confirm) - create an individual (a borrower). Required `first_name` and `last_name`; optional contact, address, citizenship and experience fields, plus `ssn` (stored encrypted, only the last 4 comes back). If that full name is already in the dropdown it returns the existing record instead of creating a duplicate; `create_anyway` overrides that. Optional `application` appends them as the next guarantor.
- `borrower_get` - one individual: contact, address, citizenship, experience, and SSN last 4. Pass the borrower id, its BRW-##### id, or the exact full name.
- `borrower_update` - edit that individual's own fields. Only the fields you pass change. A new `ssn` must be 9 digits.
- `entity_create` (confirm) - create an entity. Required `entity_name`; optional type, EIN, formation, address, and `owners` (the Schedule A members). Each owner is an Individual or an Entity, by id or name: one dropdown match links it, no match creates it, several matches come back as `candidates` and nothing is created. Ownership percentages must total 100. A duplicate entity name is returned instead of created unless `create_anyway` is set. Optional `application` sets it as the borrowing entity.
- `entity_get` - an entity's members: name, title, individual or entity, ownership percent, and the linked record. Pass the entity id, its ENT-##### id, or its exact name.
- `entity_update` (change: 'members') (confirm) - replace the whole member list, which is how the entity form saves it. Read it with `entity_get`, change it, send it back. Matching works like `entity_create`'s owners. An empty list removes every member.
- `entity_update` - edit the entity's own fields (name, type, EIN, formation, address, member count). It does not change members.
- `application_update` - pass `entity_id`, or just the `name`: one exact match in the dropdown links it, no match adds it unlinked, several matches come back as `candidates` to choose from.
- `application_update` (change: 'guarantors') - replaces the whole list (up to 4), in order. Read it with `application_get`, change it, send it back. Each guarantor is a `borrower_id` or a `name` (plus optional `email`), matched like the entity. The result says which were linked and which were added unlinked.
- The row's Download dialog is `application_get` → `download_dialog`: `completed_document` (signed; `available` only once every party has signed) and `unsigned_version` (`available` when Settings → Application → Download has a document chosen, plus `checkboxes` with their labels and defaults). Read it before downloading and tell the user what the boxes are when they ask. If `available` is false, pass on its `note` as written; the unsigned version only uses the document from that settings tab, never a deal or term-sheet template.
- `application_download` - a one-hour PDF link. `version: 'signed'` is Download Completed Document. `version: 'unsigned'` is Download Unsigned Version: `options` is the exact set of boxes to tick (e.g. `['entity', 'loan']`, `[]` for none), omitted means the defaults; `uncheck` unticks from there (e.g. `['guarantor']` for everything but guarantor information). The result lists `checked` and `unchecked`; tell the user which were included.
- `application_upload` (confirm) - the row's Upload button: a completed application from a public https `url` or `base64` (PDF, DOC, DOCX, JPG, PNG, TIFF; 25 MB). When the user attaches a file in chat, pass its link or its content. It is parsed and the application filled in the background; poll `application_get` for `parse_status`.

## Best practices

- Warn before anything that deletes extractions or reviews people made: accepting a classification, `document_update` (change: 'type'), `document_process` (action: 'reprocess'), `document_process` (action: 'reextract_field').
- Use `deal_get` (include: ['provenance']) before overwriting a value that came from a document or formula; the next extraction or calculation may change it back.
- Prefer the narrowest re-run that answers the question.
- Never place a vendor order, send an email, or press a step button as a side effect of another request.

## Guides and share links

- `help_search` - a title and ordered steps, each with an optional app URL, for how to do something in the product. Use it when the user asks "how do I...". The steps render as a guide; do not repeat them as prose.
- `deal_get` (include: ['link']) - the shareable `/messages?channel=deal:<id>` link for a deal, so the user can paste it wherever they want. Nothing is sent: reply with it as a markdown link.

## Quick reference

| Task | Tool |
|------|------|
| Find a deal | `deal_search` |
| How do I do X | `help_search` |
| Share a deal's conversation | `deal_get` (include: ['link']) |
| Read fields / with linked records | `deal_get` / `deal_get` (include: ['expanded']) |
| Edit fields | `deal_update` |
| Create a deal | `deal_create` |
| Where a value came from | `deal_get` (include: ['provenance']) |
| Field rules and SQL | `deal_get` (include: ['logic']), `deal_field_sql_evaluate` |
| Which documents fill a field | `deal_get` (include: ['extraction_sources']) |
| Activity | `deal_activity_list` |
| Deal chat | `chat_message_list` (scope: 'rooms'), (scope: 'room'), (scope: 'thread'); `member_search` (scope: 'deal'); `chat_message_send` (action: 'attach'), (action: 'send'), (action: 'reply'); `chat_message_update` (action: 'edit'), (action: 'delete'), (action: 'react'), (action: 'unreact') |
| Messages | `chat_message_list` (default scope: the feed), (scope: 'conversation') for one thread; `chat_message_send` |
| Move stage | `deal_get` (include: ['step_buttons']), `deal_stage_move` (action: 'press_button') (raw: `deal_get` (include: ['stages']), `deal_stage_move`) |
| Tasks | `deal_task_list`, `deal_task_list` (include: ['statuses']), `deal_task_update`, `deal_task_update` (action: 'run_button'), `deal_task_update` (action: 'get_form'), `deal_task_update` (action: 'submit_form') |
| Section buttons | `deal_button_list`, `deal_button_run`, then `deal_button_run` again with `action: 'accept_review'` or `'reject_review'` |
| Conditions | `condition_list`, `condition_get`, `condition_list` (include: ['statuses']), `condition_update`, `condition_update` (action: 'set_status'), `condition_update` (action: 'snooze'), `condition_evaluate` |
| Condition list | `condition_report`, `condition_report` (action: 'generate'), `condition_report` (action: 'export'), `condition_report` (action: 'email') |
| Assignments | `assignment_list`, `assignment_list` (include: ['roles']), `member_search`, `assignment_set` |
| Vendor integrations | `vendor_tool_list`, `vendor_tool_run`, `vendor_run_list` (by `submission_id` or `deal_id`), `vendor_run_list` (include: ['documents']), `vendor_run_update` (action: 'refresh' or 'cancel') |
| Run sheets (Credit, Background, Appraisals, 3rd Party Orders, deal tools) | `vendor_tool_list`, `vendor_tool_get` (include: ['inputs'] or ['buttons']), `vendor_tool_run`, `vendor_run_list` |
| Integration connections (Settings > Integrations, read-only, secrets masked) | `integration_list`, `integration_get`, `integration_list` (include: ['providers']) |
| List, open, upload documents | `document_list`, `document_get`, `document_upload` |
| Required documents | `document_list` (include: ['requirements']), `document_update` (change: 'requirement_override') |
| Types and labels | `document_list` (include: ['classifications']), `document_update` (change: 'classification'), `document_update` (change: 'type'), `document_update` (change: 'active'), `document_update` (change: 'auto_label'), `document_update` (change: 'rename') |
| Document statuses | `document_list` (include: ['statuses']), `document_update` (change: 'status') |
| Extractions | `document_get` (include: ['extractions']), `document_extraction_review` |
| Re-run AI | `document_process` (action: 'reextract_field'), `document_process` (action: 'cross_references'), `document_process` (action: 'reprocess'), `document_process` (action: 'run_agents'), `document_process` (action: 'progress') |
| Zip / one PDF | `document_export` / `document_export` (action: 'stack'), `document_export` (action: 'status') |
| Applications | `application_list`, `application_get` |
| Application entity and guarantors | `borrower_search`, `entity_create`, `borrower_create`, `borrower_get`, `borrower_update`, `entity_get`, `entity_update` (change: 'members'), `entity_update`, `application_update`, `application_update` (change: 'guarantors') |
| Download / upload an application | `application_download` / `application_upload` |
