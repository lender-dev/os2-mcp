---
name: pricing-engine-application-builder
description: "Configure the borrower loan application's documents through MCP: upload a PDF as a Documenso template with signer roles, import its AcroForm fields, place and code ~150 fields in bulk, create missing application inputs, bind document fields to inputs (with dropdown value maps), and set up the unsigned Download document, options and fill rules. Use when the user mentions Settings > Application, the Application builder, the Documenso tab, application documents or fields, binding PDF fields to the application, or Download Unsigned Version."
---

# The Application builder

> **Profile:** `?profile=settings`. The Application builder is Settings work; without the `settings` module these tools are not in the list. The builder is global — one application shared by every organization.

Settings > Developer settings > Application authors the borrower-facing loan application. These tools cover its Documenso, Logic (document bindings) and Download tabs. They exist only for users who can manage Settings > Application, and every write re-checks that.

**The builder is global.** There is one borrower application shared by every organization (by design, see migration 20260833000000_application_builder_drop_org_scope.sql). A change here changes it for everyone: confirm with the user before configuring, and never experiment on it.

## Coordinates

Field positions are Documenso's: `page` starts at 1, and `x`, `y`, `width`, `height` are percentages (0-100) of the page width and height, measured from the top-left corner. On US Letter (612 x 792 pt), 1% of the width is 6.12 pt and 1% of the height is 7.92 pt. A PDF rectangle (points, origin bottom-left) converts as x = left / pageWidth * 100 and y = (pageHeight - top) / pageHeight * 100; `application_builder_field_update` (action: 'import_acroform') does this for you.

## Configuring a document from a fillable PDF

1. `application_builder_document_list` to see the pipeline; `application_builder_document_get` for one document's fields.
2. `application_builder_document_save` (action: 'create') with the PDF (base64 or https URL), a name, and every signer role in order ("Guarantor 1", "Guarantor 2"). Roles are placeholders, not people, and cannot be changed later.
3. `application_builder_field_update` (action: 'import_acroform') with the same PDF and `document`: without `apply` it returns the proposed fields (codes from the field names, types, rectangles, dropdown options with placeholder options like "- Select -" dropped). Use `signer_role_rules` (regex on the field name, e.g. `_B2_` -> Guarantor 2) and `default_signer_role`. Review, then call again with `apply: true`, or edit the specs and pass them to `application_builder_field_update`.
4. `application_builder_field_update` places, moves and edits fields in bulk (up to 300 per call, matched by code, so re-running is safe). Use `dry_run: true` first on a big change; `delete_codes` / `replace` remove fields; `rename_codes` renames existing codes. Field types: signature, free_signature, initials, name, email, date, text, number, checkbox, radio, dropdown (alias select). Signature, initials, name and email can never take a value.
5. If someone edits the template in the browser's Documenso editor, `application_builder_field_update` (action: 'sync') pulls the changes back.
6. `application_builder_document_save` (action: 'update') renames, moves (`position`) or replaces the PDF (fields, codes and bindings carry over). `application_builder_document_save` (action: 'delete') needs the user's confirmation.

## Inputs and bindings

- `application_builder_page_list` shows pages, sections and inputs with their `input_code` (where the answer is stored) and dropdown options (`value` is stored, `label` is shown). Use `query` to search.
- When a document field has no matching input, `application_builder_input_save` adds one to a page section and places it on the page layout (required, or the next layout save in Settings deletes it). Pass `input` to edit one instead.
- `application_builder_field_update` (action: 'bind') binds field codes to input codes as Logic-tab rules. One source per binding: `input_code` (copy), `input_code` + `value_map` [{when: app option value, set: PDF option text}] (+ `default`) for dropdowns whose wording differs, `value` (constant), `expression` ({input_code} references), or `clear: true`. Choice values are checked against the PDF field's options. Re-binding replaces the field's previous rules, so it is idempotent. `application_builder_document_get` shows each field's bindings.

## The Download tab

"Download Unsigned Version" on the Applications page fills one document from the application's records.

1. `application_builder_download_get`: the chosen document, its fields, the Download options and every source path.
2. `application_builder_download_update` with `document` picks the document; with `options` it sets the dialog's checkboxes (ids are kept by id or label).
3. `application_builder_download_update`: each rule sets a `target` field code from a `source` path, optionally `when_options_checked` / `when_options_unchecked`. Paths: `en:<field>` entity, `em:<1-4>:<field>` entity member, `g:<1-4>:<field>` guarantor, `pe:<input>` primary scenario input, `po:<code>` its output, `dl:<option>` a Download option, plus `value:<text>`, `field:<code>` and `expr:<expression>` for actions. Mode `upsert` (default) replaces only the listed targets' rules. `application_builder_download_get` reads them back in the same form.

## API keys

An organization API key with `read:application_settings` and/or `write:application_settings` can call these tools over /api/mcp without a browser sign-in. It acts as the key's creator, who must also be able to manage Settings > Application. Grant both scopes for configuration work: write tools need the write scope, reads need the read scope.
