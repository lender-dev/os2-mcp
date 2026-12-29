---
name: pricing-engine-automations
description: "Build, fix, run and schedule automations in the Pricing Engine Automations workspace through MCP: the integration builder's node graphs (triggers, schedules, Code, Condition, Loop Over Batches, database, browser, AI and integration nodes for Nadlan, FastApp, AmeriMac, Class Valuation, Clear Capital and other providers), their runs and per-node output, and the integration catalog called Environments. Use when the user mentions automations, a scheduled job, a sync (order IDs, order statuses, AMC comments), a cron, a node, a run that failed, or an environment or connection in the Automations workspace. Not for CRM workflows (use pricing-engine-crm)."
---

# The Automations workspace

> **Profile:** `?profile=automations` for the automations and environments, plus `?profile=extended` for `integration_get` and `?profile=crm` for `integration_list` (scope: 'crm'). Without `automations` these tools are not in the list.

Automations is a separate workspace of Pricing Engine. Its tools exist only for users with Automations access; when they are missing, an admin has not granted it. These automations are not CRM workflows: they live in their own table, run on Pricing Engine's workflow engine and scheduler, and log their runs per node.

## Ground rules

- **Read the catalog before building.** `automation_catalog_get` with no arguments gives the builder guide (triggers, schedules, `{{@node:Label.path}}` variables, items, branching, loops, Code helpers, connections) and every node type. Call it again with `types` for the settings, output, handles and an example of the ones you will use. Do not guess settings keys.
- **Visibility.** You see your organization's automations and the shared ones (no organization). Runs are your organization's. Something you can't see answers `NOT_FOUND`.
- **Live means live.** An active automation fires on its own. `automation_save` (action: 'edit'), `automation_save` (action: 'restore_version') and `automation_save` (action: 'assign_environment') on an active automation change what its next run does, so they wait for `confirm`. On an inactive one they don't. `automation_save` (action: 'save', the default) and `automation_save` (action: 'duplicate') make inactive automations.
- **Runs really execute.** `automation_run` and `automation_run` (action: 'rerun') write data, call vendors and scrape portals, on the same engine the scheduler uses. They wait for `confirm`.
- **No secrets in nodes.** Credentials live on connections. Bind a node to one with `connection_id`; integration nodes default to the run's connection. Pasting a password, token or key into node settings is refused, and run payloads come back with credentials replaced by `[redacted]`.

## API keys

An organization API key reaches these tools over /api/mcp only when two things are true: the key holds the scope, and the organization has an active API Access policy for that pair. read:automations is the reads (list and get automations, runs, environments, and the node catalog). write:automations is the writes (create, edit, activate, run, archive, and the rest). The write scope does not include the reads, and no other family's scope stands in for either one. A key issued before these scopes existed does not have them, so it loses the tools until someone edits the key and adds them. The key still acts as its creator, who must have Automations workspace access. Environment catalog writes stay limited to internal admins. The approval gates are unchanged.

## Ids you will see

| Id | Looks like | Comes from |
|----|------------|------------|
| automation `id` | uuid | `automation_list` |
| node id | string such as `find` or `node-…` | `automation_get` (`graph.nodes[].id`) |
| run `id` | uuid | `automation_run_list`, `automation_run` |
| environment `slug` / `id` | `nadlan` / integer | `automation_environment_list` |
| connection id | uuid | `automation_environment_get` (`connections[].id`), `integration_list` |

## Editing a graph

`automation_save` (action: 'edit') (and `automation_save` (action: 'save') for a new one, and `automation_run` for a draft test) take `operations`, applied in order, all or nothing:

- `set_trigger` - `trigger_type` (Manual, Schedule, Webhook, Execute Workflow) and `settings` such as scheduleCron, scheduleTimezone.
- `add_node` - `type` from the catalog, `after` a node (default: the only leaf), `handle` for a branching predecessor, `config`, `connection_id`, and a `ref` so later operations can address it.
- `insert_node_between` - put a node on an existing connection (`source` → `target`); `out_handle` says which of the new node's outputs leads on (e.g. `true` for a Condition guard).
- `connect` / `disconnect` - with `handle` for branching nodes: Condition true/false, Loop Over Batches batch/done, Filter kept/rejected, Switch a rule's output or default.
- `delete_node` - what pointed at it then points at what it pointed at.
- `change_node_type`, `configure_node` - settings merge unless `replace_config`; also `label`, `enabled`, `continue_on_fail`, `connection_id`.

Every edit returns the new graph and `issues`. Errors block `automation_status_set`; warnings point at hazards, such as `unguarded_loop_write` (a loop writing straight to the database, which sends empty values when its input is empty).

## Changing a live job safely

1. `automation_get` and read its recent runs; `automation_run_get` on a failed one shows which node failed and what each node received and returned.
2. Try the fix without saving: `automation_run` with `operations` (a draft test run), then `automation_run_get` until it finishes.
3. Save it with `automation_save` (action: 'edit') (this asks for confirmation on a live automation). The replaced graph is kept as a version; `automation_save` (action: 'restore_version') puts it back.
4. For bigger changes: `automation_save` (action: 'duplicate'), build and test the copy, then `automation_status_set` the copy and `automation_status_set` (status: 'inactive') the original.

## Lifecycle

`automation_save` (action: 'rename') changes the name or description. `automation_status_set` (status: 'archived') (with `confirm`) stops it and hides it; `automation_status_set` (status: 'restored') brings it back with the active flag it had. `automation_status_set` (status: 'deleted') (with `confirm`) permanently removes an archived automation of your organization, and is refused while a button, input logic rule or AI tool still runs it.

## Building a scheduled integration job

1. Find the environment: `automation_environment_list`, then `automation_environment_get` for its integration nodes and this organization's connections. The scheduler runs a tools automation once per organization-scope connection.
2. `automation_save` (action: 'save') with operations: `set_trigger` Schedule with scheduleCron and scheduleTimezone, then the nodes.
3. `automation_save` (action: 'assign_environment') to make it that environment's tools job. Each run's trigger then outputs `integration_setup_id`, which integration nodes use and other nodes read as `{{@trigger-1:Trigger.integration_setup_id}}` (use your trigger's id).
4. Test with `automation_run` (pass `connection_id` when there are several connections), check `automation_run_get`, then `automation_status_set`.

Typical shapes: an order-status or comment sync reads rows (`database/get-many`), loops (`Loop Over Batches`, handle batch), calls the vendor per row (an integration node such as `Nadlan: SOAP` with operation get-comments), guards with a `Condition`, then writes (`database/update` or `database/insert`).

## Pitfalls the scheduler has hit

- **Empty lists still flow.** A node that returns `[]` hands the next node one empty item. A `Loop Over Batches` then runs its batch path once with every `{{@loop:…}}` resolving to `""`, and a write filtered on a bigint id fails with `invalid input syntax for type bigint: ""`. Put a `Condition` (`is_not_empty`) between the loop and the write, or use `Split Out` with whenEmpty none.
- **`$node['Label']` in Code nodes.** For a direct predecessor it is that node's first item. For any other node it is the raw output, and a Code node's raw output is `{ items: [{ json: … }], logs }`: read `$node['Build'].json.items[0].json.ids`, not `$node['Build'].json.ids` (which is undefined).
- **Unordered batches starve.** A `database/get-many` with a `limit` and no orderBy can return the same never-resolvable rows every day. Order it (orderBy, orderDirection) so new rows are reached.

## Runs

`automation_run_list` filters by automation, status (running, success, error, cancelled) and start time. `automation_run_get` returns each node's status, error, timing, input and output; pass `node_id` for one node's full payload. `automation_run` (action: 'rerun') repeats a run's trigger input on the current graph. `automation_run` (action: 'cancel') stops a running run after its current node.

## Environments

The builder calls the integration catalog Environments: one entry per integration, holding the variables a connection to it stores. Every organization shares the catalog, so only internal admins change it: `automation_environment_save` (action: 'save', the default), `automation_environment_save` (action: 'update', with `id`), and `automation_environment_save` (action: 'archive') (it is deactivated, never deleted, because connections and nodes reference it). Connections, the per-organization credentials for an environment, are created and their secrets entered on Settings > Integrations; read them with `automation_environment_get` or `integration_get`.
