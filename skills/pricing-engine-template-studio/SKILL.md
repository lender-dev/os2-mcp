---
name: pricing-engine-template-studio
description: "Creating and editing Pricing Engine Template Studio content through MCP: document templates (the PDFs deals generate, including term sheets), landing pages, and email templates, with merge tags, versions, previews and publishing; and composing and sending email with templates, merge tags and attachments. Use when the user asks to write, design, restyle, preview or undo a template, letter, PDF layout, landing page or email, or to send an email."
---

# Template Studio

> **Profile:** `?profile=studio` for the template catalogs, plus `?profile=extended` for previewing a document template as a PDF. Without `studio` these tools are not in the list.

Template Studio (Tools, then AI Template Editor) has three tabs: **Documents**, **Websites** (landing pages) and **Emails**. Everything you create opens and edits there like content made by hand. Every write returns a `studio_url`; offer it so the user can keep editing.

## Merge tags first

Call `template_get` (include: ['merge_tags']) before writing merge tags, and write them as `{{name}}`.
- `kind: 'document'` with a `template_id` - the template's variables, plus any `{{tag}}` in its markup not declared yet.
- `kind: 'email'` - the catalog the email editor offers: deal fields, pricing fields, deal roles, sender and organization tags. With a `template_id` it also lists the tags that email uses.
- `search` narrows either list.

## Document templates

HTML and CSS rendered to PDF. Put body markup in `html` (no `<html>` or `<head>`) and styles in `css`.
1. Find: `template_list` (`search` by name), then `template_get` for the markup, CSS, page size and variables.
2. Create: `template_save` with `name`, `html`, `css` and `page_size` (letter, legal, a4, ...). Each `{{tag}}` becomes a String variable unless `variables` gives it a type or data path.
3. Edit: `template_save` with the **full** new `html` and/or `css`, starting from what `template_get` returned. A part you leave out is kept. New tags are added as String variables.
4. Variables: `template_save` **replaces the whole list**. Keep a variable by passing its `id`, which also keeps its merge tag rules; a variable you leave out is deleted with its rules.
5. Undo: every content change saves the previous content as a version. `template_get` (include: ['versions']), then `template_save` (action: 'restore_version'); restoring saves the replaced content as a version too, so it can be undone.
6. Check: `template_preview` renders a PDF (one-hour link). Fill tags with `values`; tags left out print blank.

Term sheets are document templates offered through term sheet configuration; see the `pricing-engine-pricing-term-sheets` skill.

## Landing pages

1. `template_list` (kind: 'landing_page'), then `template_get` (kind: 'landing_page') (ids are numbers).
2. `template_save` (kind: 'landing_page') makes a draft from `html` and `css`.
3. `template_save` (kind: 'landing_page') - name, full `html`/`css`, or slug. A part you leave out is kept.
4. `template_publish` (confirm) records a published status and slug. The app does not host landing pages at a public URL yet; tell the user to export the code from the studio to put it online. Do not publish unless asked.

## Email templates

The body is a list of `blocks`, in order:
- `heading` (`level` 1-4, `text`), `paragraph` (`text`) - both take `align` (left, center, right, justify) and a hex `color`
- `bullets` / `numbered` (`items`), `quote` (`text`)
- `button` (`label`, `url`: https or mailto, may contain merge tags)
- `image` (`src`: https, `alt`)
- `divider`
- `html` - raw HTML rendered as-is, for layouts the other blocks cannot express

In text, write merge tags as `{{name}}`, `**bold**`, `*italic*`, `__underline__`, `~~strikethrough~~`, `` `code` ``, and `[label](url)` links. The subject and preview text take merge tags too.
1. `template_list` (kind: 'email') (owned and shared with the org; `published_only` for what the compose dialog offers), then `template_get` (kind: 'email') - subject, preview text, from/reply-to, the body as an outline (`include_html` for the HTML), the tags it uses, and its attachments (`deal_id` resolves deal-document ones).
2. `template_save` (kind: 'email') - a draft with `name`, `subject` and `blocks` (plus optional `preview_text`, `from_address`, `reply_to`).
3. `template_save` (kind: 'email') - change any of those. `blocks` replaces the **whole body**, so leave it out to change only the subject or sender. Anyone with it open in the studio sees the change live.
4. `template_preview` (kind: 'email') - render it as it sends, with tags filled from a `loan_id` and from the user as sender. Returns HTML, plain text, the tags that came out blank, and a one-hour link.

## Sending email

The compose dialog, as tools. Same arguments for `email_send` (action: 'preview') and `email_send`:
- `from` - one of `email_sender_list` (the user's Gmail, Outlook and Resend mailboxes, then the app address). Defaults to the template's From when it is one of theirs.
- `to`, `cc`, `bcc` - comma separated; `Name <a@b.c>` fills the recipient tags.
- Body: `template_id` (its body, subject and attachments, as the Template picker loads it), or `blocks` (formatted as above) or `html`. Blocks or html replace the template's body but keep its attachments.
- Merge tags: `deal_id` (or `loan_id`) fills record tags; `merge_values` overrides any tag by name. Sender, organization and recipient tags fill on their own.
- Attachments: the template's (all by default; `template_attachment_keys` picks, `[]` drops them), `deal_document_ids` from `document_list`, and `files` by https URL or base64.
- `reply_thread` from `email_thread_list` replies inside a Gmail or Outlook thread; send from that mailbox.

Always `email_send` (action: 'preview') first, show the user the resolved subject, recipients, blank tags and attachments, then `email_send` (confirm).

## Best practices

- Read the current content before editing and change only what was asked. Rewriting a whole body for a small change loses the user's formatting.
- Preview after edits, and report merge tags that came out blank.
- Use tags from `template_get` (include: ['merge_tags']); a tag nothing fills prints blank.

## Quick reference

| Task | Tool |
|------|------|
| Merge tags | `template_get` (include: ['merge_tags']) |
| Find / read a document template | `template_list`, `template_get` |
| Create / edit a document template | `template_save` (no `template_id` creates, with one edits) |
| Document template variables | `template_save` |
| Undo a document template change | `template_get` (include: ['versions']), `template_save` (action: 'restore_version') |
| PDF preview | `template_preview` |
| Landing pages | `template_list` (kind: 'landing_page'), `template_get` (kind: 'landing_page'), `template_save` (kind: 'landing_page'), `template_publish` (kind: 'landing_page') |
| Email templates | `template_list` (kind: 'email'), `template_get` (kind: 'email'), `template_save` (kind: 'email') |
| Email preview | `template_preview` (kind: 'email') |
| Send an email | `email_sender_list`, `email_thread_list`, `email_send` (action: 'preview'), `email_send` |
