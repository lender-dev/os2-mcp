---
name: pricing-engine-request-forms
description: "Read and author Request forms (Settings > Requests, the exception forms people fill on /exceptions and the borrower portal) through MCP: every input's AI meaning, creating a form type from a document template, its sections and inputs, and activating it. Use when the user mentions Requests, Request forms, exception forms, adding inputs to a request, or what a request input is for."
---

# Request forms

> **Profile:** `?profile=settings`. Without the `settings` module these tools are not in the list. A form's document template lives in Template Studio, so `?profile=studio` is needed to read or change that template (`template_get`, `template_list`).

Settings > Requests defines the Request form types: each one is a document template plus its own input catalog. A filled-in form renders into that template as a PDF (optionally sent for e-signature). These tools exist only for users who can manage Settings > Requests, and every write re-checks that.

**Form types are global.** Every organization fills the same forms, so a change reaches everyone. Confirm with the user before changing a form, and never experiment on a live one.

## Meaning: the AI Description

Each input carries `meaning`, its AI Description: what the value represents, units, and how it should be filled or used. It is never shown to the person filling the form; `tooltip` is the hint they see. When `meaning` is null, do not guess beyond the label. Settings > Requests > a form > Inputs > AI Descriptions edits the same text.

## Reading

1. `request_form_list` - every form type with status (`active` forms are offered; `inactive` ones are not), its template and input count.
2. `request_form_get` - sections and every input: code, label, type, section, `meaning`, required, tooltip, placeholder, default, dropdown options and layout. Read it before choosing values or adding inputs.

## Building a form

1. Pick a document template with `template_list`. A template backs at most one Request form.
2. `request_form_save` (action: 'create', the default) (confirm) with `document_template_id` and an optional `name`. The form starts inactive with no sections.
3. `request_form_save` (action: 'set_categories') (confirm) to add sections; entries without `category_id` are created, others renamed, reordered or archived (archiving a section archives its inputs).
4. `request_form_save` (action: 'set_inputs') (confirm) to add or edit inputs by `input_code`. A new code needs `label`, `type` and a section (`category_id` or `category` name). Write a `meaning` for every input you create, so later agents know what it is for. Only the fields you send change; `archived: true` archives. Every entry is validated before anything is written.
5. `request_form_save` (action: 'update') renames it, moves it in the list or sets the download file name (`download_label_expression`, with `@input_code` and `{{$now:...}}` tokens). Setting `status` to `active` (confirm) offers the form to everyone; do it only once the user agrees the form is ready.

Logic rules (visibility, conditional required, merge tag values) and the e-sign layout are edited in Settings > Requests, not here.
