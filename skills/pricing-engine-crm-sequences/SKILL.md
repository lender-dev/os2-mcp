---
name: pricing-engine-crm-sequences
description: "CRM email sequences through MCP: building multi-step drips (templates, delays, threading), choosing Resend senders, send windows, limits and stop rules, enrolling contact lists or contacts, launching, pausing and archiving, and reading enrollment and engagement data. Use when the user asks about a sequence, drip, cadence or campaign in the CRM, who is enrolled, or to start, stop or change one."
---

# CRM email sequences

> **Profile:** `?profile=crm`. Without it none of these tools are in the list.

Load `pricing-engine-crm` first for the ground rules.

A sequence emails each enrolled contact a series of steps. Each step sends an email template after a delay, inside the sequence's sending window (days, hours and timezone), within its hourly and daily limits, from one of its senders. Replies, opt-outs, bounces and out-of-office replies stop a contact when those stop rules are on. Contacts on the Do Not Email list are never enrolled.

## Reading

- `crm_sequence_list`; `crm_sequence_get` for settings, steps, senders, counts, emails sent, launch problems and the newest enrollments; `crm_sequence_get` (include: ['enrollments']) to page through them.

## Building

1. `crm_sequence_save` (action: 'save', the default) makes a draft with one empty step. `crm_sequence_save` (action: 'update', with `id`) changes settings later; only what you pass changes.
2. Steps: `crm_sequence_save` (action: 'add_step'), `crm_sequence_save` (action: 'update_step') (delay, `delay_unit`, threading, `template_id`), `crm_sequence_save` (action: 'remove_step'), `crm_sequence_save` (action: 'reorder_steps'). Templates are email templates (`crm_template_list` kind=email); write one first with `crm_template_save` (action: 'save') if needed. Step 1 needs a subject.
3. Senders: `crm_sequence_get` (include: ['sender_options']) for the Resend connections the user may use, then `crm_sequence_save` (action: 'set_senders') (replaces the list). A Reply-To that is one of the synced mailboxes lets replies stop the contact.
4. Contacts: `crm_sequence_enrollment_update` (confirm) enrolls lists and/or contacts. On a draft nothing sends yet; on an active sequence they start receiving emails.

## Launching (confirm)

1. `crm_sequence_get` (include: ['launch_preview']): whether it can launch and what blocks it, how many contacts will be emailed, and the estimated first send time in the sequence's timezone.
2. Tell the user those numbers and ask.
3. `crm_sequence_status_set` with the `recipients` and `first_send_at` from the preview. If enrollment changed in between, it refuses and returns the new preview; ask again.

The same applies to resuming a paused sequence. `crm_sequence_status_set` (status: 'paused') stops sending without losing anyone's place. `crm_sequence_enrollment_update` (action: 'stop') takes one contact out. `crm_sequence_status_set` (status: 'archived') (confirm) stops everyone and freezes the sequence.
