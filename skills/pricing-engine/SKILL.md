---
name: pricing-engine
description: "How to work with the Pricing Engine lending platform through its MCP tools: organizations, confirmations, ids, the input catalog, and which focused skill to load. Use when the user mentions Pricing Engine, deals, loans, borrowers, pricing, term sheets, conditions or Template Studio, or before the first Pricing Engine tool call in a conversation."
---

# Using Pricing Engine

Pricing Engine is a lending platform. A **deal** is a loan file: it carries inputs (fields), documents, conditions, tasks, a pipeline stage, and linked records (borrowers, entities, guarantors). A deal links to a **loan**, which holds pricing **scenarios**; a priced scenario produces **term sheets**. **Template Studio** holds the document templates, landing pages and email templates the platform sends.

## Ground rules

- **You act as the signed-in user.** Every tool runs with their permissions, and every edit is attributed to them. A refusal (for example a field in `skipped`, or "only internal organizations") is a permission, not an error to work around.
- **One organization at a time.** Call `listMyOrganizations` to see the user's organizations and which one is active; `useOrganization` switches. Ask before switching when the user belongs to several and has not said which.
- **Confirm before consequential actions.** Tools that spend money, send email, fire automations, delete data or create records take a `confirm` argument. Call without it (or with `confirm: false`) and the tool answers `needs_confirmation` without doing anything. Describe exactly what will happen, ask the user, and call again with `confirm: true` only once they agree.
- **Look ids up; never guess them.** Deal ids come from `findDeals`, people from `findOrgMembers`, scenario and loan ids from the pricing tools. When the user names something, search for it first.
- **Links expire.** Download links from documents, term sheets, previews and exports are valid for one hour. Give them to the user; do not store them.
- **Template Studio writes return a `studio_url`.** Offer it so the user can keep editing by hand.

## Ids you will see

| Id | Looks like | Comes from |
|----|------------|------------|
| `deal_id` | uuid | `findDeals` |
| `deal_document_id` | integer | `listDealDocuments` |
| `condition_id` | integer | `listConditions` |
| `task_id` | uuid | `listDealTasks` |
| `loan_id` | uuid | `preparePricingForm`, `listTermSheetHistory` |
| `scenario_id` | uuid | `listScenarios`, `createScenario` |
| `quote_id`, `option_id` | strings, valid 15 minutes, single use | `priceScenario` |
| document `template_id` | uuid | `listDocumentTemplates` |
| `landing_page_id` | integer | `listLandingPages` |
| email `template_id` | uuid | `listEmailTemplates` |

## Inputs and the input catalog

Deals and scenarios are made of inputs addressed by `input_code` (for example `loan_amount`, `fico_score`, `subject_state`). Call `getInputCatalog` before reading or writing values you do not already understand.

> Read this before reading or writing inputs. Without filters you get categories; narrow with scope, category, q (searches code, label and meaning) or codes to get full entries. Use input_code as the key when creating or updating deals (scope 'deal') and scenarios (scope 'scenario'). 'meaning' explains what the value represents; when it is null, do not guess beyond the label. 'sources' says how the value is filled: 'extracted' comes from the listed document types, 'calculated' is computed by logic rules from 'depends_on' and should not be sent, 'linked' references a record in record_table, and 'manual' is entered by a person.

Values must match the input's type: numbers for currency, number and percentage; `YYYY-MM-DD` for dates; `true`/`false` for booleans.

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
- `getOrgPolicies` - the organization's active policies, optionally filtered by a topic such as 'credit' or 'flood'.
- `searchWeb` - search the web (FEMA zones, state rules, lender requirements); returns a summary with citations.

### Studio forms
Forms that task buttons and links open.
1. `listForms` to find the form, `getForm` for its `definition` (pages and blocks) and `graph` (page flow).
2. Edit both and pass them back together to `updateForm`; it saves a new draft version.
3. `publishForm` (confirm) makes the draft live for every deal that opens it. Do not publish unless asked.
4. `createForm` starts a blank draft.

### Settlement widgets
- `listSettlementWidgetConfigs` - the escrow analysis and HUD-1 settlement widget configs.
- `getSettlementWidgetCanvasLayout` - the settlement canvas flow graph the widgets bind variables to.

## Best practices

- Read before you write: fetch the current record, change only what the user asked for, and say what changed.
- Show the user exact values before writes that are hard to undo (field values, comments, emails, overrides).
- When a tool returns guidance (for example "no linked loan" or `missing_required`), relay it and ask; do not invent values to get past it.
- Background work (agent runs, stacks, condition evaluation, vendor orders) finishes later. Poll the matching status tool instead of assuming it is done.

## Quick reference

| Task | Tool |
|------|------|
| See or switch organization | `listMyOrganizations`, `useOrganization` |
| What an input means and how it is filled | `getInputCatalog` |
| Org policies | `getOrgPolicies` |
| Web research | `searchWeb` |
| Studio forms | `listForms`, `getForm`, `createForm`, `updateForm`, `publishForm` |
| Request forms (Settings > Requests): read input meanings, build or edit a form | load `pricing-engine-request-forms` |
| Settlement widgets | `listSettlementWidgetConfigs`, `getSettlementWidgetCanvasLayout` |
