---
name: pricing-engine
description: "How to work with the Pricing Engine lending platform through its MCP tools: organizations, confirmations, ids, the input catalog, and which focused skill to load. Use when the user mentions Pricing Engine, deals, loans, borrowers, pricing, term sheets, conditions or Template Studio, or before the first Pricing Engine tool call in a conversation."
---

# Using Pricing Engine

> **Profile:** the default endpoint covers most work. Each section names its module: `?profile=crm` (CRM), `?profile=studio` (Template Studio), `?profile=extended` (policies, web search), `?profile=sheets`, `?profile=automations`, `?profile=settings`. The table below says what each adds, and `tool_search` tells the model what a connection is missing.

Pricing Engine is a lending platform. A **deal** is a loan file: it carries inputs (fields), documents, conditions, tasks, a pipeline stage, and linked records (borrowers, entities, guarantors). A deal links to a **loan**, which holds pricing **scenarios**; a priced scenario produces **term sheets**. **Template Studio** holds the document templates, landing pages and email templates the platform sends.

## Ground rules

- **You act as the signed-in user.** Every tool runs with their permissions, and every edit is attributed to them. A refusal (for example a field in `skipped`, or "only internal organizations") is a permission, not an error to work around.
- **One organization at a time.** Call `org_list` to see the user's organizations and which one is active; `org_switch` switches. Ask before switching when the user belongs to several and has not said which.
- **Confirm before consequential actions.** Tools that spend money, send email, fire automations, delete data or create records take a `confirm` argument. Call without it (or with `confirm: false`) and the tool answers `needs_confirmation` without doing anything. Describe exactly what will happen, ask the user, and call again with `confirm: true` only once they agree.
- **Look ids up; never guess them.** Deal ids come from `deal_search`, people from `member_search`, scenario and loan ids from the pricing tools. When the user names something, search for it first.
- **Links expire.** Download links from documents, term sheets, previews and exports are valid for one hour. Give them to the user; do not store them.
- **Template Studio writes return a `studio_url`.** Offer it so the user can keep editing by hand.

## Ids you will see

| Id | Looks like | Comes from |
|----|------------|------------|
| `deal_id` | uuid | `deal_search` |
| `deal_document_id` | integer | `document_list` |
| `condition_id` | integer | `condition_list` |
| `task_id` | uuid | `deal_task_list` |
| `loan_id` | uuid | `pricing_form_prepare`, `term_sheet_list` |
| `scenario_id` | uuid | `scenario_list`, `scenario_create` |
| `quote_id`, `option_id` | strings, valid 15 minutes, single use | `pricing_run` |
| document `template_id` | uuid | `template_list` |
| `landing_page_id` | integer | `template_list` (kind: 'landing_page') |
| email `template_id` | uuid | `template_list` (kind: 'email') |

## Inputs and the input catalog

Deals and scenarios are made of inputs addressed by `input_code` (for example `loan_amount`, `fico_score`, `subject_state`). Call `input_catalog_get` before reading or writing values you do not already understand.

> Read this before reading or writing inputs. Without filters you get categories; narrow with scope, category, q (searches code, label and meaning) or codes to get full entries. Use input_code as the key when creating or updating deals (scope 'deal') and scenarios (scope 'scenario'). 'meaning' explains what the value represents; when it is null, do not guess beyond the label. 'sources' says how the value is filled: 'extracted' comes from the listed document types, 'calculated' is computed by logic rules from 'depends_on' and should not be sent, 'linked' references a record in record_table, and 'manual' is entered by a person.

Values must match the input's type: numbers for currency, number and percentage; `YYYY-MM-DD` for dates; `true`/`false` for booleans.

## Profiles: which tools this connection can see

The server publishes one tool list per connection, chosen by the `?profile=` query parameter on the MCP URL. Ask for the smallest profile that covers the work; a tool you cannot see is usually a module that is not loaded, not a missing feature.

| Profile | Adds |
|---------|------|
| *(none)* | Everyday lending: organizations, deals, tasks, assignments, conditions, documents, chat, applications, borrowers, entities, pricing, scenarios, term sheets, deal templates, signature requests, credit/background/appraisal records, vendor runs, email |
| `extended` | Less frequent lending actions: SQL evaluation, document reprocessing and extraction review, chat edits, signature draft editing, term sheet template configuration, integrations, application upload/download, borrower and entity creation, web search, org policies |
| `crm` | The CRM workspace (users with CRM access) |
| `sheets` | The Sheets workspace (users with Sheets access) |
| `automations` | The Automations workspace (users with Automations access) |
| `studio` | Template Studio: document templates, email templates, landing pages, Studio forms |
| `settings` | The Application builder and Request forms (Settings access) |
| `full` | Everything |

Combine modules with commas (`?profile=crm,sheets`). A profile only NARROWS: the connection still acts as the signed-in user, with their organization, policies and workspace access, and a module the user cannot open contributes nothing even when it is requested.

### Finding a tool this connection cannot see

Do not conclude a capability is missing just because it is not in the tool list — it is probably a module that is not loaded. Two tools answer that question directly, on every profile:

- `tool_search` with a `query` (for example "crm contact" or "term sheet") searches every tool the user may use, including modules this connection is not loaded with. Each result says its `module`, whether it `served` here, and the answer carries a `hint` naming the `?profile=` that would add it. Tell the user that one thing rather than saying the feature does not exist.
- `tool_describe` with a `name` returns the full JSON schema, its `kind`, whether it `requires_confirmation`, and its `served` flag. When `served` is false the tool is NOT callable from this connection: describing it does not grant it. Ask the user to reconnect with the profile the `served_hint` names.

Neither one widens access. They read the same permissions the tools do: a user without CRM access gets no CRM results at all, not a hint that would confirm the workspace exists.

### One tool, several variants

Names are `<domain>_<resource>_<verb>` in snake_case, and one tool often covers several actions through an argument. Read the argument list in the tool's schema before concluding a capability is missing:

- `action` picks the operation (`document_update` with `change`, `condition_update` with `action`, `deal_task_update` with `action`).
- `record_type`, `kind`, `channel`, `scope` and `status` pick the object or surface (`crm_record_list`, `template_list`, `crm_message_send`, `chat_message_list`).
- `include` folds a second read into one answer (`deal_get` with `include: ['provenance']`, `document_list` with `include: ['requirements']`).

The old camelCase names (`findDeals`, `getDeal`, `updateDealFields`) still work for one release and answer with the name that replaced them, but they are not in the tool list. Prefer the snake_case name.

## Which skill to load

| Task | Skill |
|------|-------|
| Find or edit a deal; where a value came from; stages, tasks, conditions, assignments, vendor integrations; anything on a deal's Documents tab | `pricing-engine-deals-documents` |
| A field calculated by SQL: reading, explaining or debugging a SQL rule, or proposing SQL for a deal, scenario or record (credit, background, appraisal) input | `pricing-engine-logic-sql` |
| Quotes, pricing, rates, scenarios, term sheets | `pricing-engine-pricing-term-sheets` |
| A deal's Templates tab (edit merge tags, download), sending a document for e-signature, signature request status, reminders, downloads, cancelling | `pricing-engine-templates-signatures` |
| Document templates, landing pages, email templates, merge tags | `pricing-engine-template-studio` |
| The CRM workspace: people, contact lists, opportunities, tasks, notes, call logs, inbox, sequences, CRM workflows (users with CRM access) | `pricing-engine-crm` |
| The Sheets workspace: folders, spreadsheets and lender sizers, importing Excel workbooks, tabs, tables, cells and formulas, pricing against a sheet (users with Sheets access) | `pricing-engine-sheets` |
| Request forms (Settings > Requests): what each input means, creating a form type, sections and inputs, activating it (users with Requests settings access) | `pricing-engine-request-forms` |
| The Automations workspace: scheduled integration jobs (Nadlan, FastApp, AmeriMac, Class Valuation, Clear Capital), node graphs, runs and per-node output, Environments (users with Automations access) | `pricing-engine-automations` |

## Other tools

### Organization and research
- `org_policies_get` - the organization's active policies, optionally filtered by a topic such as 'credit' or 'flood'.
- `web_search` - search the web (FEMA zones, state rules, lender requirements); returns a summary with citations.

### Studio forms
Forms that task buttons and links open.
1. `template_list` (kind: 'form') to find the form, `template_get` (kind: 'form') for its `definition` (pages and blocks) and `graph` (page flow).
2. Edit both and pass them back together to `template_save` (kind: 'form'); it saves a new draft version.
3. `template_publish` (kind: 'form') (confirm) makes the draft live for every deal that opens it. Do not publish unless asked.
4. `template_save` (kind: 'form') starts a blank draft.

### Settlement widgets
The settlement canvas (escrow analysis, HUD-1) is an in-app surface: its widget tools are not published over MCP. Point the user at the Settlement page instead of trying to drive it here.

## Best practices

- Read before you write: fetch the current record, change only what the user asked for, and say what changed.
- Show the user exact values before writes that are hard to undo (field values, comments, emails, overrides).
- When a tool returns guidance (for example "no linked loan" or `missing_required`), relay it and ask; do not invent values to get past it.
- Background work (agent runs, stacks, condition evaluation, vendor orders) finishes later. Poll the matching status tool instead of assuming it is done.

## Quick reference

| Task | Tool |
|------|------|
| See or switch organization | `org_list`, `org_switch` |
| A tool is not in the list | `tool_search` (query), then `tool_describe` (name) |
| What an input means and how it is filled | `input_catalog_get` |
| Org policies | `org_policies_get` |
| Web research | `web_search` |
| Studio forms | `template_list` (kind: 'form'), `template_get` (kind: 'form'), `template_save` (kind: 'form'), `template_publish` (kind: 'form') |
| Request forms (Settings > Requests): read input meanings, build or edit a form | load `pricing-engine-request-forms` |
| Settlement widgets | in-app only; not published over MCP |
