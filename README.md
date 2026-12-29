# Pricing Engine plugin

Work in Pricing Engine from your AI client: deals, documents, conditions, pricing, term sheets and Template Studio, as the signed-in user with their permissions.

Generated from the Pricing Engine monorepo (`pnpm generate:mcp-plugin`); edits made here are overwritten.

## Install

**Claude Code**

```
/plugin marketplace add lender-dev/os2-mcp
/plugin install pricing-engine@pricing-engine-mcp
```

Then run `/mcp` and sign in to pricing-engine.

**Cursor**: either

- copy this repository into `~/.cursor/plugins/local/pricing-engine` and run Developer: Reload Window, or
- on a Teams or Enterprise plan, add it to a team marketplace: Dashboard, then Plugins & MCPs, then Team Marketplaces, then Import from Repo.

Then click Connect next to pricing-engine in Cursor Settings, MCP, to sign in.

The first connection opens a Pricing Engine sign-in and asks you to approve access.

## Tools and profiles

The server publishes a curated set of tools named `<domain>_<resource>_<verb>` in snake_case (`deal_get`, `document_update`, `crm_record_list`). One tool often covers several actions through an argument — `action`, `kind`, `record_type`, `channel`, `scope`, `status` — and `include` folds a related read into the same answer. Read a tool's schema before assuming a capability is missing.

What a connection sees depends on the `?profile=` query parameter on the MCP URL:

| Profile | Adds |
|---------|------|
| *(none)* | Everyday lending: deals, tasks, conditions, documents, chat, applications, pricing, term sheets, templates, signatures, records, email |
| `extended` | Less frequent lending actions: SQL evaluation, document reprocessing, chat edits, signature drafts, term sheet configuration, integrations, application upload/download, borrower and entity creation, web search |
| `crm` | The CRM workspace |
| `sheets` | The Sheets workspace |
| `automations` | The Automations workspace |
| `studio` | Template Studio: document templates, email templates, landing pages, Studio forms |
| `settings` | The Application builder and Request forms |
| `full` | Everything |

Combine modules with commas. For example, to add the CRM and Sheets workspaces, set the server URL to:

```
https://api.lender.dev/api/mcp?profile=crm,sheets
```

A profile only narrows what the signed-in user may do: their organization, policies and workspace access still apply, and a module they cannot open contributes nothing even when it is requested.

The camelCase tool names from 1.x (`findDeals`, `getDeal`, `updateDealFields`) still work for one release and answer with the name that replaced them, but they are not listed. Update saved prompts and workflows to the snake_case names.

## Skills

- **pricing-engine**: How to work with the Pricing Engine lending platform through its MCP tools: organizations, confirmations, ids, the input catalog, and which focused skill to load. Use when the user mentions Pricing Engine, deals, loans, borrowers, pricing, term sheets, conditions or Template Studio, or before the first Pricing Engine tool call in a conversation.
- **pricing-engine-deals-documents**: Working on Pricing Engine deals through MCP: finding deals, reading and editing fields, where a value came from, stages and step buttons, tasks, conditions, assignments, the deal Chat panel and Messages (External and Internal rooms, mentions, attachments, reactions), vendor integrations (credit, appraisal, flood), the Appraisals, Credit and Background pages, and the Documents tab (upload, labels, types, extractions, requirements, zip export, stacked PDFs), and loan applications (link, borrowing entity, guarantors, signed and unsigned downloads, uploading a completed application). Use when the user names a deal, borrower, property, loan file, appraisal, credit report, background check or application, or asks about its documents, conditions, chat or application.
- **pricing-engine-logic-sql**: Use when a Pricing Engine field is calculated by SQL, when explaining or debugging a SQL rule, or when proposing SQL for a deal, loan scenario or record (credit, background, appraisal) input. Covers placeholders, source tables and joins, jsonb credit data, and output shape.
- **pricing-engine-pricing-term-sheets**: Pricing loans in Pricing Engine through MCP: quick quotes, pricing inputs and their defaults, running pricing, saving a rate onto a scenario, and previewing, generating, editing and emailing term sheets. Use when the user asks for rates, a quote, a payment, LTV or DSCR, a scenario, or a term sheet.
- **pricing-engine-templates-signatures**: A deal's Templates and Signature Requests tabs through MCP: reading and editing the merge tags a deal template fills, downloading it as a PDF, turning it into a signature request with its saved e-sign fields, sending any PDF out for e-signature by email or for in-app signing (placing fields, sender, subject, message, cc/bcc, the document slot it returns to), and reminding, refreshing, downloading and cancelling signature requests. Use when the user asks for a deal's document, template, PDF, letter, LOI or term letter, or wants something signed, e-signed, sent for signature, or asks where a signature request stands.
- **pricing-engine-template-studio**: Creating and editing Pricing Engine Template Studio content through MCP: document templates (the PDFs deals generate, including term sheets), landing pages, and email templates, with merge tags, versions, previews and publishing; and composing and sending email with templates, merge tags and attachments. Use when the user asks to write, design, restyle, preview or undo a template, letter, PDF layout, landing page or email, or to send an email.
- **pricing-engine-crm**: Ground rules for the Pricing Engine CRM workspace through MCP: who can see which records, CRM admins, field codes and the field catalog, assignees, confirmations, and which CRM skill to load. Use when the user mentions the CRM, People, contacts, leads, contact lists, opportunities, CRM tasks, CRM notes, call logs, the CRM inbox, sequences or CRM workflows.
- **pricing-engine-crm-people**: CRM People and contact lists through MCP: searching and filtering contacts, reading and editing their fields, assigning them, archiving and restoring, linking a contact to opportunities, tasks, notes and call logs, and building manual, dynamic and smart contact lists with rules. Use when the user asks about a contact, person, lead, borrower in the CRM, the People table, who is assigned to someone, or a contact list or segment.
- **pricing-engine-crm-records**: CRM opportunities, tasks, notes and call logs through MCP: the pipeline board and its stages, moving deals between stages, opportunity fields and contacts; creating, assigning, starring, completing and archiving tasks and their subtasks; writing markdown notes, organizing them in folders, sharing them and linking them to contacts, opportunities and tasks; logging calls. Use when the user asks about a CRM opportunity, deal stage or pipeline, a CRM task or to-do, a CRM note, or a call with a contact.
- **pricing-engine-crm-inbox**: The CRM inbox through MCP: reading and sending SMS, iMessage and email from the user's own or shared lines and mailboxes, replies and forwards, tapbacks, merge tags, HTML and rich-text email templates and SMS text templates (writing, publishing, sharing), the Do Not Email list, and connecting Resend, Twilio and BlueBubbles integrations through a one-time secure link. Use when the user asks to text, message, iMessage or email someone from the CRM, read a CRM conversation or mailbox, write or share a CRM template, unsubscribe or re-subscribe an address, or connect a CRM phone line, iMessage server or email sender.
- **pricing-engine-crm-sequences**: CRM email sequences through MCP: building multi-step drips (templates, delays, threading), choosing Resend senders, send windows, limits and stop rules, enrolling contact lists or contacts, launching, pausing and archiving, and reading enrollment and engagement data. Use when the user asks about a sequence, drip, cadence or campaign in the CRM, who is enrolled, or to start, stop or change one.
- **pricing-engine-crm-workflows**: CRM workflow automations through MCP: reading workflows and their graphs, building and editing a draft (trigger, steps, branches, step settings), publishing it live, running it, and reading runs step by step. Use when the user asks to automate something in the CRM, build or change a workflow, trigger, or automation, run one, or find out why a run failed.
- **pricing-engine-sheets**: Build, import, edit and price lender sizers in the Pricing Engine Sheets workspace through MCP: folders, spreadsheets, tabs, tables, cell values and formulas, formats and input widgets, form tables, and running a computation with inputs in and outputs back. Use when the user mentions Sheets, a sizer or rate sheet workbook, importing an Excel file, rebuilding a lender program (like Constructive Surge) as a sheet, or pricing against a spreadsheet.
- **pricing-engine-automations**: Build, fix, run and schedule automations in the Pricing Engine Automations workspace through MCP: the integration builder's node graphs (triggers, schedules, Code, Condition, Loop Over Batches, database, browser, AI and integration nodes for Nadlan, FastApp, AmeriMac, Class Valuation, Clear Capital and other providers), their runs and per-node output, and the integration catalog called Environments. Use when the user mentions automations, a scheduled job, a sync (order IDs, order statuses, AMC comments), a cron, a node, a run that failed, or an environment or connection in the Automations workspace. Not for CRM workflows (use pricing-engine-crm).
- **pricing-engine-application-builder**: Configure the borrower loan application's documents through MCP: upload a PDF as a Documenso template with signer roles, import its AcroForm fields, place and code ~150 fields in bulk, create missing application inputs, bind document fields to inputs (with dropdown value maps), and set up the unsigned Download document, options and fill rules. Use when the user mentions Settings > Application, the Application builder, the Documenso tab, application documents or fields, binding PDF fields to the application, or Download Unsigned Version.
- **pricing-engine-request-forms**: Read and author Request forms (Settings > Requests, the exception forms people fill on /exceptions and the borrower portal) through MCP: every input's AI meaning, creating a form type from a document template, its sections and inputs, and activating it. Use when the user mentions Requests, Request forms, exception forms, adding inputs to a request, or what a request input is for.
