---
name: pricing-engine-crm-workflows
description: "CRM workflow automations through MCP: reading workflows and their graphs, building and editing a draft (trigger, steps, branches, step settings), publishing it live, running it, and reading runs step by step. Use when the user asks to automate something in the CRM, build or change a workflow, trigger, or automation, run one, or find out why a run failed."
---

# CRM workflows

> **Profile:** `?profile=crm`. Without it none of these tools are in the list.

Load `pricing-engine-crm` first for the ground rules.

A workflow is a trigger (a record event, a schedule, a webhook, an inbound message, or a manual launch) and a graph of steps. Each workflow has at most one draft and one live version. Edits always go to the draft; the live version keeps running until the draft is published.

## Before building

Read `crm_workflow_catalog_get` once. It lists every trigger (`catalog_id`, default settings, settings schema) and every step type with the JSON schema of its input. Step inputs take variables: `{{trigger.record.email}}` for what the trigger produced, and `{{<step id>.<path>}}` for an earlier step's output. Steps marked CRM-admin only (database queries) are refused for anyone else.

## Reading

- `crm_workflow_list`; `crm_workflow_get` for versions and the draft's (or live version's) graph: the trigger, each step's type, input, `valid` flag and next steps, plus what blocks publishing.

## Building and editing

`crm_workflow_save` (action: 'save', the default) (optionally with operations) and `crm_workflow_save` (action: 'edit') take a batch of operations, applied in order, all or nothing:

- `set_trigger` with a `catalog_id` (and `settings` overrides), or `delete_trigger`.
- `add_step` (`type`, optional `ref`, `name`, `after`, `branch` for an if/else arm, `input`). With no `after` it follows the end of a linear workflow. `insert_step_between` splices into one edge.
- `connect`, `disconnect`, `delete_step` (the graph heals around it), `change_step_type`.
- `configure_step` merges `input` over the step's settings (`replace_input` to replace), and sets `name` or `continue_on_failure`.

Address nodes by step id, `trigger`, or a `ref` given earlier in the same batch, so one call can build a whole chain. The response has the new step ids by ref, the graph, and `publish_issues`. `crm_workflow_save` (action: 'rename') renames.

## Going live and running (confirm)

- `crm_workflow_action`: say what the trigger is and what the steps do. Refused while `publish_issues` is not empty.
- `crm_workflow_action` (action: 'run') runs the live version, or the draft with `draft: true`. It really executes: emails and texts go out, records change. Pass `record_id` to run it on one record.
- `crm_workflow_action` (action: 'archive') turns it off and hides it; runs are kept.

## Runs

`crm_workflow_list` and `crm_workflow_get`, which shows each step's status, output and error. To fix a failed run, edit the draft, publish, and run again.
