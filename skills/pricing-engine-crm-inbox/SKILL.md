---
name: pricing-engine-crm-inbox
description: "The CRM inbox through MCP: reading and sending SMS, iMessage and email from the user's own or shared lines and mailboxes, replies and forwards, tapbacks, merge tags, HTML and rich-text email templates and SMS text templates (writing, publishing, sharing), the Do Not Email list, and connecting Resend, Twilio and BlueBubbles integrations through a one-time secure link. Use when the user asks to text, message, iMessage or email someone from the CRM, read a CRM conversation or mailbox, write or share a CRM template, unsubscribe or re-subscribe an address, or connect a CRM phone line, iMessage server or email sender."
---

# CRM inbox, templates, Do Not Email and integrations

Load `pricing-engine-crm` first for the ground rules.

## Where messages come from

`listCrmSendingAccounts` lists what the user can send from: their own email accounts and phone lines plus the ones shared with the organization. A Twilio line sends SMS; a BlueBubbles line sends iMessage. Use the line or mailbox the user names; if they don't, ask, or use the email account marked `preferred`. With nothing to send from, offer to connect one (Integrations below).

## Sending (every send asks for approval)

Before any send, tell the user exactly what goes out, from which line or mailbox, to whom. Merge tags are `{{code}}` (`getCrmMergeTags`) and fill from the recipient's contact record; a tag with no value comes out blank, so check with `previewCrmMergeTags` (it lists the blank ones) before sending to someone new.

- SMS / iMessage: `sendCrmText` with `conversation_id`, or `line_id` + `to` to start a thread (`startCrmConversation` opens one without sending). `template_id` sends a text template. `term_sheet_scenario_id` appends a one-hour term sheet download link, because an SMS or MMS carries text and photos but not a PDF. `reactToCrmMessage` sends an iMessage tapback.
- Email: `sendCrmEmail` (new thread) and `replyToCrmEmail` (`mode: reply`, `mode: replyAll` or `mode: forward`). The body is plain `body`, formatted `blocks`, raw `html`, or an email `template_id` (its subject too; explicit fields win). `merge_email` picks whose contact fills the tags.
- `searchCrmRecipients` finds a contact's email or mobile number.
- One-off emails are not checked against the Do Not Email list. Check `listCrmEmailSuppressions` before emailing someone who may have unsubscribed.

## Reading

- `listCrmConversations` and `getCrmConversation` (SMS/iMessage). Opening a thread marks it read, as in the inbox; `markCrmConversationRead` clears the badge without reading. `archiveCrmConversation` (confirm) hides one.
- `listCrmEmailThreads` (by folder, with `search`) and `getCrmEmailThread`, read live from the mailbox. `updateCrmEmailThread` stars or marks read/unread.

## Templates

Templates are `kind: email` or `kind: text` (SMS/iMessage). Email templates are either rich text (body `blocks`) or `html` (body `html`, a full email). Only published templates show in the composer's picker.

- `listCrmTemplates`, `getCrmTemplate` (body outline and the merge tags it uses; `include_html` for the HTML).
- `createCrmTemplate` (a draft; content optional) and `updateCrmTemplate` (body replaced whole; `status: published` to publish). Anyone with the template open in the editor sees the change.
- `duplicateCrmTemplate`; `deleteCrmTemplate` (confirm; permanent, and sequences or workflows using it lose their content).
- Sharing works as in the editor: `getCrmTemplateShares`, `setCrmTemplateShares` (people from `listCrmNoteShareRecipients`, or `everyone`; `read` to use, `write` to edit). Only the author shares.

## Do Not Email

- `listCrmEmailSuppressions` - every address sequences skip, and why.
- `addCrmEmailSuppressions` - stops their active sequence enrollments.
- `removeCrmEmailSuppression` (confirm) - by entry `id` or `email`; sequences can email them again. Never remove an address that unsubscribed or complained unless the person asked.

## Integrations

Never ask for an API key, auth token or password in the chat, and never accept one pasted there; if the user pastes one anyway, tell them to rotate it.

- `listCrmIntegrations` - the connections the user can use (secrets masked).
- `getCrmIntegrationRequirements` - each provider's fields and the scopes this user may create. Organization and global connections are for CRM admins; anyone can add a personal one. Gmail and Outlook connect by signing in from CRM Settings › Integrations, not by link.
- `startCrmIntegrationSetup` - returns a one-time `url` (15 minutes). Give it to the user to open while signed in to the CRM as themselves, in the same organization; they type the credentials there.
- `getCrmIntegrationSetupStatus` - after they say they're done: `open`, `expired` (start a new one) or `used`, with the new connection and its live connection test. Report a failed test plainly; the connection is saved either way and can be fixed in Settings.
