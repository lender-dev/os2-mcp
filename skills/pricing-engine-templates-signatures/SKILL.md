---
name: pricing-engine-templates-signatures
description: "A deal's Templates and Signature Requests tabs through MCP: reading and editing the merge tags a deal template fills, downloading it as a PDF, turning it into a signature request with its saved e-sign fields, sending any PDF out for e-signature by email or for in-app signing (placing fields, sender, subject, message, cc/bcc, the document slot it returns to), and reminding, refreshing, downloading and cancelling signature requests. Use when the user asks for a deal's document, template, PDF, letter, LOI or term letter, or wants something signed, e-signed, sent for signature, or asks where a signature request stands."
---

# Deal templates and signature requests

> **Profile:** the default endpoint for a deal's Templates tab, preparing and sending a signature request, and listing requests. `?profile=extended` adds signature draft field editing, reminders, cancellation and downloads; the step says so where it applies.

## Templates tab

1. `deal_template_list` - the documents this deal's templates produce, after logic rules hide or lock them. `editable` says whether merge tags can be changed; `esign_ready` means it has a saved signature layout.
2. `deal_template_get` - every merge tag: `value`, `shows_as` (formatted as printed), `type`, the `formula` when a logic rule computes it, and `overridden`. Values already include every rule, so read them; do not recompute.
3. `deal_template_update` - type into the template's Variables panel: `values` keyed by merge tag name are saved as overrides on this deal and the rules re-run, so dependent tags change too (`changed` lists them). `reset` returns tags to their logic value. Refused when `editable` is false. Only change what the user asked for.
4. `deal_template_download` - the PDF with its current values, as a one-hour link.

## Sending something for signature

1. `signature_request_prepare` (include: ['options']) - `suggested_signers` (borrowers, guarantors, owners), `deal_team` (who can also sign in the app), `senders`, `return_to` slots, and `esign_templates`.
2. `signature_request_prepare` - an unsent draft. Exactly one source: `template` (a deal template; with `esign_ready` its saved fields are placed automatically — this is 'convert to signature request'), `deal_document_id`, `url`, or `file_base64`. Each recipient has `delivery`: `email` (gets a link) or `in_app` (deal-team members only, sign from the tab). Nobody is notified yet.
3. Fields, unless the template placed them:
   - `signature_draft_update` - AI reads the PDF and suggests where each recipient signs, initials and dates; `place: true` puts them on. Pass `roles` (email → Borrower, Guarantor…) when there are several signers.
   - `signature_draft_update` (action: 'place') - at `page`, `x`, `y`, `width`, `height` (percent of the page, 0,0 is top-left), or on `anchor_text` in the PDF.
   - `signature_request_prepare` (include: ['draft']) shows what is placed and `signers_missing_signature`; `signature_draft_update` (action: 'remove') takes fields off. `signature_draft_update` (action: 'discard') throws the draft away.
4. `signature_request_send` (confirm) - pass `in_app_signers` from step 2, `from` (one of the senders), `subject`, `message`, `cc`, `bcc`, and `return_to` (the slot the signed PDF is filed into). Confirm the recipients, how each signs, the sender and the slot with the user first. Every signer needs a SIGNATURE field.

## Signature Requests tab

- `signature_request_list` - each request's status and every recipient's progress, refreshed from Documenso first (the Refresh button); a newly completed request is filed into its return-to slot.
- `signature_request_list` - the Activity Log: sent, opened, signed, declined.
- `signature_request_update` (action: 'remind') (confirm) - email pending email signers their link again, from a sender you choose, with an optional subject and message. In-app signers are listed as waiting instead.
- `signature_request_download` - the signed PDF once complete, else the original.
- `signature_request_update` (confirm) - `cancel` keeps it on the tab as cancelled, `cancel-delete` removes it, `delete` removes one already finished.

In-app signers sign in Pricing Engine itself; the MCP cannot sign for anyone.
