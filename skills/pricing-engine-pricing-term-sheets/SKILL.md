---
name: pricing-engine-pricing-term-sheets
description: "Pricing loans in Pricing Engine through MCP: quick quotes, pricing inputs and their defaults, running pricing, saving a rate onto a scenario, and previewing, generating, editing and emailing term sheets. Use when the user asks for rates, a quote, a payment, LTV or DSCR, a scenario, or a term sheet."
---

# Pricing and term sheets

## Pick the right entry point

| The user wants | Use |
|----------------|-----|
| A quote from numbers in the conversation, no deal | `preparePricingQuote` (saves nothing) |
| Rates computed here, to compare programs | `getScenarioInputs`, then `priceScenario` |
| To price an existing deal in the app | `preparePricingForm` |
| To save a scenario | `createScenario` (confirm) |

Pricing never needs a deal or a saved scenario. Do not create one just to get numbers.

## Inputs and defaults

1. `getScenarioInputs` - every pricing input as configured: type, options, default, min/max, whether it is visible, required or disabled, and the pricing `outputs` with their meanings. Pass the values you have to re-evaluate the conditional rules against them.
2. Send **only the values the user gave you**. A blank input takes its configured default automatically; `value` in the response shows what pricing will use.
3. `placeholder` is a display hint. Never send it as a value.
4. If a required input still has no value, ask the user for it. Do not invent one.
5. `linked_record` means the field is the pricing page's search box. Borrower Name searches entities when the borrower is an entity and borrowers when the borrower is an individual. Guarantor(s) searches borrowers. Pass the name. `priceScenario`, `createScenario` and `updateScenario` search that table and save the record id with the label, the same way picking a row in the search does. If `ambiguous` comes back, ask which record; then pass that record's id as `borrower_name_record_id` or `guarantors_record_id`. A name that matches nothing is stored as text and is not linked.

## Running pricing

1. `priceScenario` - pass a `scenario_id`, or `inputs` keyed by `input_code`, or both (inputs override the scenario's). It returns each program's pass or fail with reasons, loan amount, LTV and every rate option the pricing page lists (rate, price, premium, loan amount, LTV, PITIA, DSCR) with `option_id`s, plus a `quote_id`. It saves nothing. `max_options` and `option_offset` page the options; `next_option_offset` gives the next page.
2. If it returns `missing_required`, ask for those inputs.
3. Explain outputs with `output_meanings`. When a meaning is null, do not guess past the label.
If a borrower has multiple eligible options and the user did not give a target, ask whether to prioritize cash at closing, monthly payment, or another constraint. Compare the selected options and show the point cost and payment difference. Use the saved scenario only after checking that it matches the intended inputs.
4. `saveScenarioRate` - put the chosen option on a saved scenario with the `quote_id` and `option_id`. Quotes last 15 minutes and are single use, so price again if it expired. Term sheets use this saved rate.

## Scenarios

- `listScenarios` - a loan's scenarios, flagging the starred (primary) one. `getScenario` reads one; `include_outputs` adds the priced results with every saved rate option, in the same shape.
- `createScenario` (confirm) - save inputs as a scenario. Without `loan_id` it creates a **new loan** too. It reports `defaults_applied` and `missing_required`. Saving does not price it.
- `updateScenario` - change only the inputs you pass; `null` clears one. Changing inputs invalidates pricing already run: price again and save the rate.
- `setPrimaryScenario` - star the scenario deals, term sheets and forms use by default.
- Pricing page section buttons (property lookups, rent estimates): `listScenarioButtons`, then `runScenarioButton` (confirm). `apply_returned_inputs` saves what the automation returns onto the scenario.

## Term sheets

1. `listTermSheets` - the templates the scenario qualifies for.
2. `previewTermSheet` - every merge tag with the value it will print, and whether this organization may edit them. For an internal organization, pass proposed line items as `overrides` and verify the recalculated closing costs, cash, sources and uses before generating. Never override totals. Stop if a dependency is missing or the sheet does not balance.
3. `generateTermSheet` - a PDF from the scenario's saved rate, with a one-hour link and a `storage_path`. `term_sheet_id` picks a template; `overrides` (keyed by merge-tag name from the preview) are re-evaluated before rendering. Use exactly the edits checked in the preview. Only internal organizations may edit.
4. `shareTermSheet` (confirm) - email it from one of the user's connected mailboxes. Pass `storage_path` to send that exact PDF, or `term_sheet_id` / `overrides` to build a fresh one. Confirm recipients, subject and message first; an unknown `from` returns the list of senders.
5. Text it: `sendCrmText` (confirm) with `term_sheet_scenario_id` appends a one-hour download link, since an SMS or MMS cannot carry the PDF. Use the CRM skill for the line and recipient.
6. `listTermSheetHistory` - term sheets already made for a loan; `getTermSheetDownloadUrl` gets a link from a `storage_path`.

### Term sheet configuration (admins)
- `listTermSheetTemplates` - which document templates are offered as term sheets, their order and merge-tag source.
- `createTermSheetTemplate`, `updateTermSheetTemplate` and `deleteTermSheetTemplate` (all confirm) - offer a template, change its status, order or source, or stop offering it. The document template itself is edited in Template Studio (see the `pricing-engine-template-studio` skill).

## Best practices

- Quote first, save later: once the user has numbers, ask whether they want them saved.
- Before generating a term sheet, check the scenario has a saved rate; if not, price it and save one.
- When showing results, lead with eligible programs and their best options, and give the fail reasons for the others.

## Quick reference

| Task | Tool |
|------|------|
| Quick quote form | `preparePricingQuote` |
| Pricing form for a deal | `preparePricingForm` |
| Inputs, defaults, outputs | `getScenarioInputs` |
| Price | `priceScenario` |
| Save the chosen rate | `saveScenarioRate` |
| Scenarios | `listScenarios`, `getScenario`, `createScenario`, `updateScenario`, `setPrimaryScenario` |
| Section buttons | `listScenarioButtons`, `runScenarioButton` |
| Term sheet templates for a scenario | `listTermSheets` |
| Preview / generate / email | `previewTermSheet` / `generateTermSheet` / `shareTermSheet` |
| Text a term sheet | `sendCrmText` with `term_sheet_scenario_id` |
| Past term sheets | `listTermSheetHistory`, `getTermSheetDownloadUrl` |
| Term sheet configuration | `listTermSheetTemplates`, `createTermSheetTemplate`, `updateTermSheetTemplate`, `deleteTermSheetTemplate` |
