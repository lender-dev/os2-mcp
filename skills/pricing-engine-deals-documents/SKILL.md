---
name: pricing-engine-deals-documents
description: "Working on Pricing Engine deals through MCP: finding deals, reading and editing fields, where a value came from, stages and step buttons, tasks, conditions, assignments, the deal Chat panel and Messages (External and Internal rooms, mentions, attachments, reactions), vendor integrations (credit, appraisal, flood), the Appraisals, Credit and Background pages, and the Documents tab (upload, labels, types, extractions, requirements, zip export, stacked PDFs), and loan applications (link, borrowing entity, guarantors, signed and unsigned downloads, uploading a completed application). Use when the user names a deal, borrower, property, loan file, appraisal, credit report, background check or application, or asks about its documents, conditions, chat or application."
---

# Deals and documents

Every deal tool takes a `deal_id`. When the user names a deal by address, borrower or loan number, call `findDeals` first and confirm the match if there is more than one.

## Reading a deal

- `findDeals` - search by display name; omit `query` for every deal, newest first.
- `getDeal` - stored fields keyed by `input_code`, with labels. Pass `field_codes` to narrow it.
- `getDealInputsExpanded` - every visible field with calculated values applied, and each linked record (borrower, entity, guarantor, program) resolved into its full row. Use it when you need the linked party's details.
- `getDealActivity` - the activity feed: field edits with from/to values, uploads, stage changes, tasks, signatures, and chat messages posted through these tools.

## Where a value came from

1. `getDealInputProvenance` - for each field: value, source (calculated, extracted, linked, manual, empty), the formula, the extracted value and whether it matches, and who last edited it. Pass `explain_code` for one field's full formula tree and every document extraction behind it.
2. `getInputLogic` - the rules behind one field: when it is hidden, required or locked, and how it is calculated (fixed value, copy, formula, automation or SQL, with the full SQL text).
3. `evaluateInputSql` - run that field's configured SQL for this deal and see what it returns. You cannot pass your own SQL. A result that differs from the stored value usually means a rule condition chose another action.
4. `getInputExtractionSources` - which document agents can fill each field, on which document types, in priority order (lowest number wins when documents disagree).

## Editing a deal

- `updateDealFields` - write fields by `input_code`. The change is applied as soon as you call it: there is no approval step. A deal this caller cannot open is refused, and fields they may not edit come back in `skipped`. A table is an array of row objects; pass only the rows to keep. Do not write fields whose catalog `sources` say `calculated`.
- `createDeal` (confirm) - only when the user asks for a new deal, never as a step toward pricing. Run `findDeals` first to avoid duplicates.

## Deal chat and Messages

The deal page's Chat panel has two rooms. **External** is seen by everyone on the deal, including borrowers, brokers and partner organizations. **Internal** is seen only by the internal organization; it exists for the user only when the active organization is internal. Conversations > Messages shows the same rooms' threads across deals. The app has no separate comment thread: `listDealComments` and `addDealComment` are older names for this chat.

1. `listDealChatRooms` - the rooms the user can open, whether they can post, and unread counts.
2. `listChatMessages` - a room's messages oldest first, with authors and their organizations, @mentions, attachments with download links, reactions and reply counts. `next_before_cursor` pages back. `listThreadReplies` reads one message's thread.
3. `findMentionableUsers` - who the room's @ menu offers. `ai-agent` asks the deal AI Agent, which replies in the thread.
4. Files: `uploadChatAttachment` stages one for a room (base64, a public https link such as `getDocumentUrl` or `getTermSheetDownloadUrl` returns, or a `deal_document_id`) and returns a `file_id`. A file staged for one room can't be sent in the other.
5. `sendChatMessage` (confirm) posts a new message; `replyInThread` (confirm) answers one. Without confirm both return a preview: the exact text, the room, who is mentioned, which deal members are notified. Show it and say which room it goes to, especially External.
6. `addReaction` / `removeReaction` take a unicode emoji. `editChatMessage` and `deleteChatMessage` (confirm) work on the user's own messages only.
7. Messages: `listConversations` (filter by room, deal, search text or unread), `getConversation` for one thread, `sendConversationMessage` (confirm) to reply in it or start one on a deal.

Messages appear live in open Chat panels and are logged in the Activity Log; an Internal message's log entry carries no text.

## Stages

Prefer step buttons: they check the stage rules, then send the stage's emails and fire its automations, as clicking the step does.
1. `listStepButtons` - current stage, and for each stage whether its button can be pressed and why not.
2. `clickStepButton` (confirm) - press it. A blocked press returns the reason and changes nothing.

`getDealStepper` and `moveDealStage` (confirm) move the stage directly, skipping the step rules. Use them only when the user explicitly asks for a raw stage move.

## Tasks and buttons

- `listDealTasks` returns each task's `meaning`: what that template is for, when it counts as done, and when to press its button. `meaning` is the template's AI Description (Settings > Deals > Tasks > AI Descriptions), shared by every copy of the template, including the per-person rows. When `meaning` is null, do not guess past the title. The description people see on the deal page is separate and is not `meaning`.
- `listTaskStatuses`, then `setTaskStatus` to mark a task done, skipped or to do.
- `runTaskButton` (confirm) - run a task's automation button.
- Form buttons: `getTaskForm` for the fields and known values, then `submitTaskForm` (confirm) with `answers` keyed by field key. Validation errors come back per field and nothing is saved.
- Details section buttons, such as Pull from Loan: `listDealSectionButtons`, then `runDealSectionButton` (confirm). It saves nothing. `review` is each changed field and each changed table row, with the current value and the returned value. `unchanged` already matched. Show that list. Then `decideDealSectionButtonReview` with the `review_id`: `accept_all` saves every pending item, and `accept` / `reject` take item ids (a field code, or a table row such as `schedule_a_entity_ownership:0`). Rejected items are not written. Ids you leave out stay pending. This does not run the button again. Report the result lists as they are: `saved` were written, `unchanged` already held that value, `skipped` are locked or calculated fields, and `not_linked` returned a name that matched no single record, so the deal kept its link. Pass `apply_returned_inputs: true` only when the user already said to keep every result.

## Conditions

1. `listConditions` - open conditions by default, with status, who set it (ai/human), AI reasoning and the satisfying documents. `getCondition` has the full reasoning, agent findings, rule trace and history.
2. Decide one with `decideCondition`: `approved`; `overridden_satisfied`, `overridden_unsatisfied` or `overridden_na` (overrides the AI; `reason` required); `waived` (internal users; `reason` required); `revert`. `lock_ai` keeps later AI runs from changing it. Confirm overrides and waivers with the user.
3. Or set a status by hand with `setConditionStatus` (codes from `listConditionStatuses`).
4. `snoozeCondition` - until a date, a document type arriving, or a stage; `release: true` ends it.
5. `evaluateConditions` (confirm) re-runs the AI in the background; read results with `listConditions` a minute or two later.

The broker-facing condition list: `getConditionReport` reads it, `generateConditionReport` (confirm) writes it with AI (`mode: 'missing'` only adds sections; `'all'` replaces people's edits), `exportConditionReport` gives a PDF or Word link, and `emailConditionReport` (confirm) sends it.

## Assignments

1. `listAssignments` - who holds which role on a deal, loan, borrower, entity or broker.
2. `findOrgMembers` for the person's `user_id`, `listAssignableRoles` for the `role_type_id`.
3. `assignRole` - admins only. The assignee is notified and gains access, so confirm the person and role first.

## Vendor integrations (credit, background, appraisal, flood, documents, exports)

1. `listDealTools` - integrations and their ids. Pass a real `tool_id` from it.
2. To run one, use the tool's form: `clickPageToolButton` with `page` `deal` and the `deal_id` (see Running a tool from a page). It applies the form's defaults, the deal's prefill, logic rules and connection, like the button on the deal. `runDealTool` (confirm) sends no form values; use it only for a tool `getPageToolInputs` says has no form layout. Most runs place a **billable vendor order**. State the vendor and cost implication before asking.
3. Vendor work is asynchronous: poll `getDealToolRun` with the submission id, or `listDealToolRuns` for the deal's history. `refreshDealToolRuns` asks the vendor for fresh status.
4. `listDealToolRunDocuments` - the reports a run produced. `cancelDealToolRun` (confirm) cancels an open order where the vendor supports it.

## Appraisals, Credit, and Background pages

These are the org-wide pages, not the button that places a new order. A credit pull, background check or new appraisal is the page's run sheet (next section).

1. `getRecordInputCatalog` before you interpret a column. `meaning` is what the org wrote in AI Descriptions. When `meaning` is null, do not guess past the label.
2. `listRecords` with `record_type` `appraisal`, `credit`, or `background`. Values are keyed by `input_code`, and `input_meanings` explains them. Credit and background include logic-driven inputs the detail sheet computes (guideline checks, mid FICO), not only the starred table columns. `q` searches; `archived` lists archived credit and background rows.
3. `getAppraisal` — one order's values, statuses, documents, and comments. `updateAppraisal` saves the edit sheet (deal, status, due date, borrowers). `sendAppraisalComment` posts to the order chat.
4. The row's three-dot menu: `getRecordRowMenu` lists each item (`action`, `label`, `type`) and every file or report a download offers (`options`). `clickRecordRowMenu` presses one: Download (credit, background) and View Reports (appraisal) return one-hour links for the `option_ids` you pass, or for every option when you omit them. When the user asks for the report and there is more than one, give them all the links, each with its label. Payment Link returns the borrower's link. Archive (confirm) and Restore. Items typed `app_only` (Assigned To, Organization) only work in the app.
5. Direct downloads: `downloadCreditReport` and `downloadBackgroundReport` return every file on the report, `downloadAppraisalReport` (omit `report_number` to list reports, then pass one), `downloadAppraisalDocument` for a file attached to the order.
6. `getCreditReport` and `getBackgroundReport` are the detail sheets: their `values` match the sheet, including logic-driven inputs. `syncAppraisalOrders` (confirm) is the Sync Orders button. `archiveRecord` (confirm) and `restoreRecord` do the same as the row menu's Archive and Restore.

## Running a tool from a page

The run sheets' forms, button for button: `page` is `credit` (Run Credit), `background` (Run Background), `appraisal` (New Appraisal), `third_party` (3rd Party Orders) or `deal` (a tool on a deal). Credit and background run with or without a deal; appraisal and deal need one; for 3rd Party Orders each tool says (`deal`, `subjects`). A `deal_id` prefills the form from the deal, as picking the deal in the sheet does.

1. `listPageTools` - the page's tools (e.g. Xactus, CLEAR, the AMCs), each with its `tool_id`, whether it takes a deal, and this org's connections: name, production or test, and which credentials are filled in.
2. `getPageToolInputs` - the form's inputs: options, required or required only when another input has a value, defaults, where each value comes from (the deal, the tool's logic rules, a default), and `meaning` (the org's AI description). When `meaning` is null, do not guess past the label. `default` already holds what the deal and the tool's logic rules set, and `clickPageToolButton` applies it without you sending it. Those values are the org's settings: don't override a logic or deal value unless the user explicitly asks. Send `values` only for inputs the user named or that `missing_required` asks for.
3. `getPageToolButtons` - the buttons (e.g. Pull credit report, Reissue report), when each shows, whether it needs a connection, and the inputs it needs.
4. `clickPageToolButton` (confirm) - press a button with the `deal_id` if any, the `borrower` or `entity` the form asks for (id, display id, or exact name), the `connection` the user chose, and only the `values` the user gave. It is a **billed vendor run**: name the tool, subject, connection and key choices when asking. `missing_required` lists what to ask for; `preview: true` checks without running.
5. `getPageToolRun` - poll the run. Once completed, `record.source_id` is the new row: the `report_id` for `getCreditReport` / `downloadCreditReport` or `getBackgroundReport` / `downloadBackgroundReport`, or the order for `getAppraisal`.

## Integration connections

Settings > Integrations holds the vendor accounts the tools run on. These reads show what the user would see there: their personal connections plus those shared with the organization or globally. Secrets read `configured` (set) or empty and are never returned; identifiers such as client ids and usernames come back as stored. Nothing here creates, edits or tests a connection — that happens in Settings.

- `listIntegrations` - every visible connection with its `category` (credit, background, appraisal, flood, entity, title, docs, other), provider, scope (`personal`, `org`, `global`), owner, `environment` (production or sandbox), `enabled` (the on/off switch, null when the provider has none), `configured` and `missing_required`. Filter by `category`, `provider` (case-insensitive) or `scope`. Use it when a run has no connection or the user asks which vendor accounts exist.
- `getIntegration` - one connection, plus `used_by`: workflows whose steps pick it and the step buttons and task buttons that run those workflows. Deal tools choose a connection per run, so they are not listed.
- `listIntegrationProviders` - the supported providers by category, each with the fields a connection needs (`secret`, `required`) and how many connections the user can see.
- Connection test results are not stored, so `last_test` is null; the user runs Test connection in Settings.

## Documents

### Finding and opening
- `listDealDocuments` - every document with its `deal_document_id`, type, review and parse status, whether it is the active one for its type, and any pending AI type suggestion.
- `getDocumentUrl` - a one-hour link to open it, or download it with `download: true`.
- `uploadDealDocument` (confirm) - from a public https `url` or `base64` (25 MB). Pass `document_type` so it is filed and its agents run.

### What is required
- `getDocumentRequirements` - the checklist: each type, whether it is required, uploaded and active counts, and whether it is missing. Its `document_type_id`s feed the tools below.
- `setDocumentRequirementOverride` - for this deal only, force a type required or not, shown or hidden; `null` returns to the rules.

### Types, labels and statuses
- The AI labeler's suggestions: `listDocumentClassifications`, then `resolveDocumentClassification` (confirm) with `accept` or `reject`. Accepting moves the document, **deletes its extractions and reviews**, and re-runs its agents in the background.
- `setDocumentType` (confirm) - move a document to another type by hand. Also deletes its extractions and reviews; follow with `reprocessDocument` to extract it as the new type.
- `setActiveDocument` - only active documents feed the deal's values and condition checks. `exclusive: true` deactivates the type's other documents.
- `autoLabelDocuments` - proposes names from each type's label format. Without `apply: true` nothing changes: show the proposals first. `renameDocument` sets one name by hand; keep the extension.
- `listDocumentStatuses`, then `setDocumentStatus` (internal organizations only).

### Extractions and AI
1. `getDocumentExtractions` - each extracted value with confidence, quotes, the deal's current value and whether they conflict, plus the document's validation checks. `only_conflicts` narrows it.
2. `reviewExtraction` - `accept` the AI value, `edit` with a corrected `value`, or `reject`; `type: 'check'` for validation checks. An accepted value is written to the deal when the document is the active one. Confirm before overriding a deal value.
3. Re-running, cheapest first:
   - `reExtractDocumentField` (confirm) - one field on one document, by input code.
   - `runCrossReferences` - re-compare values across documents without re-extracting.
   - `reprocessDocument` (confirm) - restart from `analyze` (cheapest), `embed`, `chunks` or `parse`. Deletes the document's extractions and reviews first.
   - `runAllAgents` (confirm) - every document, or `deal_document_ids`. Follow with `getAgentRunProgress`.

### Exporting
- `exportDealDocumentsZip` - a one-hour zip link. `scope: 'active'`, `status_ids` and `deal_document_ids` narrow it.
- `stackDocuments` (confirm) - merge documents in the given order into one PDF with a cover page, saved on the deal. Runs in the background: poll `getStackStatus` with the returned `document_file_id` until it is ready or failed.

A deal's Templates and Signature Requests tabs — editing and downloading a deal template, sending any document for e-signature, reminders and cancelling — are in the `pricing-engine-templates-signatures` skill.

## Loan applications

Application tools take `application`: the APP-#### id, the loan's LOAN-#### id, or the loan uuid.
- `listApplications` / `getApplication` - the Applications page row: borrower-facing `application_link`, borrowing entity, guarantors and who has signed, signing progress, and any uploaded document with its parse status. `getApplication` also lists the unsigned download options.
- `searchApplicants` - what the entity (`kind: 'entity'`) or guarantor (`kind: 'borrower'`) dropdown offers, matched the same way.
- `createBorrower` (confirm) - create an individual (a borrower). Required `first_name` and `last_name`; optional contact, address, citizenship and experience fields, plus `ssn` (stored encrypted, only the last 4 comes back). If that full name is already in the dropdown it returns the existing record instead of creating a duplicate; `create_anyway` overrides that. Optional `application` appends them as the next guarantor.
- `getBorrower` - one individual: contact, address, citizenship, experience, and SSN last 4. Pass the borrower id, its BRW-##### id, or the exact full name.
- `updateBorrower` - edit that individual's own fields. Only the fields you pass change. A new `ssn` must be 9 digits.
- `createEntity` (confirm) - create an entity. Required `entity_name`; optional type, EIN, formation, address, and `owners` (the Schedule A members). Each owner is an Individual or an Entity, by id or name: one dropdown match links it, no match creates it, several matches come back as `candidates` and nothing is created. Ownership percentages must total 100. A duplicate entity name is returned instead of created unless `create_anyway` is set. Optional `application` sets it as the borrowing entity.
- `listEntityMembers` - an entity's members: name, title, individual or entity, ownership percent, and the linked record. Pass the entity id, its ENT-##### id, or its exact name.
- `setEntityMembers` (confirm) - replace the whole member list, which is how the entity form saves it. Read it with `listEntityMembers`, change it, send it back. Matching works like `createEntity`'s owners. An empty list removes every member.
- `updateEntity` - edit the entity's own fields (name, type, EIN, formation, address, member count). It does not change members.
- `setApplicationEntity` - pass `entity_id`, or just the `name`: one exact match in the dropdown links it, no match adds it unlinked, several matches come back as `candidates` to choose from.
- `setApplicationGuarantors` - replaces the whole list (up to 4), in order. Read it with `getApplication`, change it, send it back. Each guarantor is a `borrower_id` or a `name` (plus optional `email`), matched like the entity. The result says which were linked and which were added unlinked.
- The row's Download dialog is `getApplication` → `download_dialog`: `completed_document` (signed; `available` only once every party has signed) and `unsigned_version` (`available` when Settings → Application → Download has a document chosen, plus `checkboxes` with their labels and defaults). Read it before downloading and tell the user what the boxes are when they ask. If `available` is false, pass on its `note` as written; the unsigned version only uses the document from that settings tab, never a deal or term-sheet template.
- `downloadApplication` - a one-hour PDF link. `version: 'signed'` is Download Completed Document. `version: 'unsigned'` is Download Unsigned Version: `options` is the exact set of boxes to tick (e.g. `['entity', 'loan']`, `[]` for none), omitted means the defaults; `uncheck` unticks from there (e.g. `['guarantor']` for everything but guarantor information). The result lists `checked` and `unchecked`; tell the user which were included.
- `uploadApplication` (confirm) - the row's Upload button: a completed application from a public https `url` or `base64` (PDF, DOC, DOCX, JPG, PNG, TIFF; 25 MB). When the user attaches a file in chat, pass its link or its content. It is parsed and the application filled in the background; poll `getApplication` for `parse_status`.

## Best practices

- Warn before anything that deletes extractions or reviews people made: accepting a classification, `setDocumentType`, `reprocessDocument`, `reExtractDocumentField`.
- Use `getDealInputProvenance` before overwriting a value that came from a document or formula; the next extraction or calculation may change it back.
- Prefer the narrowest re-run that answers the question.
- Never place a vendor order, send an email, or press a step button as a side effect of another request.

## Guides and share links

- `howToGuide` - a title and ordered steps, each with an optional app URL, for how to do something in the product. Use it when the user asks "how do I...". The steps render as a guide; do not repeat them as prose.
- `shareDealLink` - the shareable `/messages?channel=deal:<id>` link for a deal, so the user can paste it wherever they want. Nothing is sent: reply with it as a markdown link.

## Quick reference

| Task | Tool |
|------|------|
| Find a deal | `findDeals` |
| How do I do X | `howToGuide` |
| Share a deal's conversation | `shareDealLink` |
| Read fields / with linked records | `getDeal` / `getDealInputsExpanded` |
| Edit fields | `updateDealFields` |
| Create a deal | `createDeal` |
| Where a value came from | `getDealInputProvenance` |
| Field rules and SQL | `getInputLogic`, `evaluateInputSql` |
| Which documents fill a field | `getInputExtractionSources` |
| Activity | `getDealActivity` |
| Deal chat | `listDealChatRooms`, `listChatMessages`, `listThreadReplies`, `findMentionableUsers`, `uploadChatAttachment`, `sendChatMessage`, `replyInThread`, `addReaction`, `removeReaction`, `editChatMessage`, `deleteChatMessage` (old names: `listDealComments`, `addDealComment`) |
| Messages | `listConversations`, `getConversation`, `sendConversationMessage` |
| Move stage | `listStepButtons`, `clickStepButton` (raw: `getDealStepper`, `moveDealStage`) |
| Tasks | `listDealTasks`, `listTaskStatuses`, `setTaskStatus`, `runTaskButton`, `getTaskForm`, `submitTaskForm` |
| Section buttons | `listDealSectionButtons`, `runDealSectionButton`, `decideDealSectionButtonReview` |
| Conditions | `listConditions`, `getCondition`, `listConditionStatuses`, `decideCondition`, `setConditionStatus`, `snoozeCondition`, `evaluateConditions` |
| Condition list | `getConditionReport`, `generateConditionReport`, `exportConditionReport`, `emailConditionReport` |
| Assignments | `listAssignments`, `listAssignableRoles`, `findOrgMembers`, `assignRole` |
| Vendor integrations | `listDealTools`, `runDealTool`, `getDealToolRun`, `listDealToolRuns`, `refreshDealToolRuns`, `listDealToolRunDocuments`, `cancelDealToolRun` |
| Run sheets (Credit, Background, Appraisals, 3rd Party Orders, deal tools) | `listPageTools`, `getPageToolInputs`, `getPageToolButtons`, `clickPageToolButton`, `getPageToolRun` |
| Integration connections (Settings > Integrations, read-only, secrets masked) | `listIntegrations`, `getIntegration`, `listIntegrationProviders` |
| List, open, upload documents | `listDealDocuments`, `getDocumentUrl`, `uploadDealDocument` |
| Required documents | `getDocumentRequirements`, `setDocumentRequirementOverride` |
| Types and labels | `listDocumentClassifications`, `resolveDocumentClassification`, `setDocumentType`, `setActiveDocument`, `autoLabelDocuments`, `renameDocument` |
| Document statuses | `listDocumentStatuses`, `setDocumentStatus` |
| Extractions | `getDocumentExtractions`, `reviewExtraction` |
| Re-run AI | `reExtractDocumentField`, `runCrossReferences`, `reprocessDocument`, `runAllAgents`, `getAgentRunProgress` |
| Zip / one PDF | `exportDealDocumentsZip` / `stackDocuments`, `getStackStatus` |
| Applications | `listApplications`, `getApplication` |
| Application entity and guarantors | `searchApplicants`, `createEntity`, `createBorrower`, `getBorrower`, `updateBorrower`, `listEntityMembers`, `setEntityMembers`, `updateEntity`, `setApplicationEntity`, `setApplicationGuarantors` |
| Download / upload an application | `downloadApplication` / `uploadApplication` |
