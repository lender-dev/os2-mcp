---
name: pricing-engine-pricing-term-sheets
description: "Pricing loans in Pricing Engine through MCP: quick quotes, pricing inputs and their defaults, running pricing, saving a rate onto a scenario, and previewing, generating, editing and emailing term sheets. Use when the user asks for rates, a quote, a payment, LTV or DSCR, a scenario, or a term sheet."
---

# Pricing and term sheets

> **Profile:** the default endpoint for quotes, pricing, scenarios, term sheets and sharing. `?profile=extended` adds `pricing_inputs_get`, `term_sheet_preview` and the term sheet template configuration; the one CRM reference (`integration_list` with `scope: 'crm'`) needs `?profile=crm`. The step says so where it applies.

## Pick the right entry point

| The user wants | Use |
|----------------|-----|
| A quote from numbers in the conversation, no deal | `pricing_form_prepare` (saves nothing) |
| Rates computed here, to compare programs | `pricing_inputs_get`, then `pricing_run` |
| To price an existing deal in the app | `pricing_form_prepare` |
| To save a scenario | `scenario_create` (confirm) |

Pricing never needs a deal or a saved scenario. Do not create one just to get numbers.

## Inputs and defaults

1. `pricing_inputs_get` - every pricing input as configured: type, options, default, min/max, whether it is visible, required or disabled, and the pricing `outputs` with their meanings. Pass the values you have to re-evaluate the conditional rules against them.
2. Send **only the values the user gave you**. A blank input takes its configured default automatically; `value` in the response shows what pricing will use.
3. `placeholder` is a display hint. Never send it as a value.
4. If a required input still has no value, ask the user for it. Do not invent one.
5. `linked_record` means the field is the pricing page's search box. Borrower Name searches entities when the borrower is an entity and borrowers when the borrower is an individual. Guarantor(s) searches borrowers. Pass the name. `pricing_run`, `scenario_create` and `scenario_update` (action: 'inputs') search that table and save the record id with the label, the same way picking a row in the search does. If `ambiguous` comes back, ask which record; then pass that record's id as `borrower_name_record_id` or `guarantors_record_id`. A name that matches nothing is stored as text and is not linked.

## Running pricing

1. `pricing_run` - pass a `scenario_id`, or `inputs` keyed by `input_code`, or both (inputs override the scenario's). It returns each program's pass or fail with reasons, loan amount, LTV and every rate option the pricing page lists (rate, price, premium, loan amount, LTV, PITIA, DSCR) with `option_id`s, plus a `quote_id`. It saves nothing. `max_options` and `option_offset` page the options; `next_option_offset` gives the next page.
2. If it returns `missing_required`, ask for those inputs.
3. Explain outputs with `output_meanings`. When a meaning is null, do not guess past the label.
If a borrower has multiple eligible options and the user did not give a target, ask whether to prioritize cash at closing, monthly payment, or another constraint. Compare the selected options and show the point cost and payment difference. Use the saved scenario only after checking that it matches the intended inputs.
4. `scenario_update` (action: 'save_rate') - put the chosen option on a saved scenario with the `quote_id` and `option_id`. Quotes last 15 minutes and are single use, so price again if it expired. Term sheets use this saved rate.

## Scenarios

- `scenario_list` - a loan's scenarios, flagging the starred (primary) one. `scenario_get` reads one; `include_outputs` adds the priced results with every saved rate option, in the same shape.
- `scenario_create` (confirm) - save inputs as a scenario. Without `loan_id` it creates a **new loan** too. It reports `defaults_applied` and `missing_required`. Saving does not price it.
- `scenario_update` (action: 'inputs', the default) - change only the inputs you pass; `null` clears one. Changing inputs invalidates pricing already run: price again and save the rate.
- `scenario_update` (action: 'set_primary') - star the scenario deals, term sheets and forms use by default.
- Pricing page section buttons (property lookups, rent estimates): `deal_button_list` (kind: 'scenario'), then `deal_button_run` (kind: 'scenario') (confirm). `apply_returned_inputs` saves what the automation returns onto the scenario.

## Term sheets

1. `term_sheet_list` - the templates the scenario qualifies for.
2. `term_sheet_preview` - every merge tag with the value it will print, and whether this organization may edit them. For an internal organization, pass proposed line items as `overrides` and verify the recalculated closing costs, cash, sources and uses before generating. Never override totals. Stop if a dependency is missing or the sheet does not balance.
3. `term_sheet_generate` - a PDF from the scenario's saved rate, with a one-hour link and a `storage_path`. `term_sheet_id` picks a template; `overrides` (keyed by merge-tag name from the preview) are re-evaluated before rendering. Use exactly the edits checked in the preview. Only internal organizations may edit.
4. `term_sheet_share` (confirm) - email it from one of the user's connected mailboxes. Pass `storage_path` to send that exact PDF, or `term_sheet_id` / `overrides` to build a fresh one. Confirm recipients, subject and message first; an unknown `from` returns the list of senders.
5. Text it: `crm_message_send` (confirm) with `term_sheet_scenario_id` appends a one-hour download link, since an SMS or MMS cannot carry the PDF. Use the CRM skill for the line and recipient.
6. `term_sheet_list` - term sheets already made for a loan; `term_sheet_generate` gets a link from a `storage_path`.

### Term sheet configuration (admins)
- `term_sheet_template_list` - which document templates are offered as term sheets, their order and merge-tag source.
- `term_sheet_template_update` (action: 'create'), `term_sheet_template_update` (action: 'update') and `term_sheet_template_update` (action: 'delete') (all confirm) - offer a template, change its status, order or source, or stop offering it. The document template itself is edited in Template Studio (see the `pricing-engine-template-studio` skill).

## Best practices

- Quote first, save later: once the user has numbers, ask whether they want them saved.
- Before generating a term sheet, check the scenario has a saved rate; if not, price it and save one.
- When showing results, lead with eligible programs and their best options, and give the fail reasons for the others.

## Quick reference

| Task | Tool |
|------|------|
| Quick quote form | `pricing_form_prepare` |
| Pricing form for a deal | `pricing_form_prepare` |
| Inputs, defaults, outputs | `pricing_inputs_get` |
| Price | `pricing_run` |
| Save the chosen rate | `scenario_update` (action: 'save_rate') |
| Scenarios | `scenario_list`, `scenario_get`, `scenario_create`, `scenario_update` (action: 'inputs'), `scenario_update` (action: 'set_primary') |
| Section buttons | `deal_button_list` (kind: 'scenario'), `deal_button_run` (kind: 'scenario') |
| Term sheet templates for a scenario | `term_sheet_list` |
| Preview / generate / email | `term_sheet_preview` / `term_sheet_generate` / `term_sheet_share` |
| Text a term sheet | `crm_message_send` with `term_sheet_scenario_id` |
| Past term sheets | `term_sheet_list`, `term_sheet_generate` |
| Term sheet configuration | `term_sheet_template_list`, `term_sheet_template_update` (action: 'create'), `term_sheet_template_update` (action: 'update'), `term_sheet_template_update` (action: 'delete') |
