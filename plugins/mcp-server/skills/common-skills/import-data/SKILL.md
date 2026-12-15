# Data Imports

How to run, build, and manage Drivepoint data imports (Shopify, Amazon,
TikTok, Cin7, finance, custom BigQuery pulls, etc.) that write into a
customer plan's Excel workbook via the MCP tools.

Reading this skill is required any time the user asks to "import",
"refresh", "pull", "sync", or "update the model", asks to build, change,
share, or audit an import, or names one of the stock imports (e.g. "DTC
Retention", "Shopify raw pivot", "Amazon monthly", "Wholesale DC",
"TikTok retention").

Two kinds of import exist:

- `system` — shipped by Drivepoint. Read-only. To change one, fork it.
- `company` — authored by this company with `save_import`. Plain
  `SELECT` SQL, one destination tab. A saved import is a standard
  Drivepoint import: it shows up in the Excel add-in's import list as
  soon as it is saved, and `import_data` runs it like any other. Note:
  `get_import_definition` marks saved custom imports with
  `origin: "company"`, while `list_import_definitions` lists them with
  `sourceId: "custom"` (and `origin: "system"` alongside other standard
  definitions).

A model (plan) keeps its own list of imports. **Update model** runs every
required import in that list, in order, with the inputs saved for that
model.

The import tools:

- `list_import_definitions` — read-only. Every import available to the
  company. Pass `plan_id` to also get `model` (including `model.entries`
  with a status per import) when model features are enabled; `model` is
  omitted when the feature flag is off, and `model.entries` may be empty
  if no imports have been added to or inferred for that plan yet.
- `import_data` — runs one import (pass `definition_id`) or Update model
  (omit it). Runs in the background on the server.
- `get_import_status` — checks on a running import by `import_id`.
- `import_data_to_plans` — runs one import or Update model on several
  plans in the background (see "Several plans at once").
- `get_plan_imports_status` — the state of an `import_data_to_plans` or
  `refresh_plan_chain` batch by `batch_id`.
- `import_plan_data` — imports from one plan into another, like the
  add-in's Import Data → Drivepoint Model (see "From another plan").
- `refresh_plan_chain` — reruns every plan-to-plan import that feeds the
  given plans, bottom-up (see "From another plan").
- `get_import_definition` — read-only. An import's SQL, source tables,
  columns, tab, revision and history.
- `preview_import` — read-only. Dry-runs SQL and returns columns and the
  first rows. Writes nothing.
- `save_import` — creates, updates, or forks a company import.
- `delete_import` — deletes an import that was created with `save_import`.
- `add_import_to_model` / `remove_import_from_model` — edit the model's
  list of imports. Neither runs anything.
- `list_import_runs` / `get_import_run` — the import log.

Exploring data to build an import is the one case where `get_schema` and
`run_query` are in scope (see "Building or changing an import"). For
*running* an import, do not use them: the server has already resolved the
inputs and the query.

---

## Running an import (the one workflow)

Follow these steps in order. Never skip a step, never reorder them.

1. **Pick the plan.** Call `list_company_plans` and select the target
   plan. You need its `plan_id` for `import_data`. If the user already
   named the plan, match by name; if not, ask.
2. **List the imports.** Call `list_import_definitions` for the same
   `company_id`. The response is the single source of truth for what
   imports exist and what values each one accepts. It is cached
   server-side for five minutes.
3. **Pick the definition.** Match the user's intent to one
   definition's `id` / `displayName` / `sourceId` / `tabName`. If
   ambiguous, ask.
4. **Read the inputs.** For the chosen definition, look at
   `definition.inputs[]`. Every input carries:
   - `key` (or `name`) — the field name you must pass in
     `field_values`.
   - `display_name` — the human label to show the user.
   - `input_type` (or `type`) — `bigquery`, `javascript`, `select`,
     `multiselect`, `text`, `date`, `checkbox`, etc.
   - `resolvedDefault` — the concrete default the server computed by
     evaluating that input's `default_value` (or the literal value if
     `default_value` is not JS). Present in most cases; absent when the
     definition doesn't declare a default.
   - `possibleValues` — the resolved list of legal values, when the
     server can compute one:
     - `input_type: "bigquery"` → the distinct column values pulled
       from the customer's warehouse.
     - `input_type: "javascript"` → the array the JS expression
       evaluates to.
     - Any input carrying a literal array in `values` / `options` /
       `enum` / `choices` → that array.
   - `possibleValuesTruncated: true` — set when the list was capped
     (currently at 1000 values). Tell the user the list is truncated
     if you show it.
5. **Confirm with the user.** For every input the definition declares,
   surface the label, the default (if any), and the legal choices (if
   any). Ask the user to accept the default or pick a specific value.
   Skip this step only when the definition has zero inputs.
6. **Import.** Call `import_data` with:
   - `company_id`
   - `plan_id`
   - `definition_id`
   - `field_values` — an object keyed by the input's `key` (or
     `name`), containing the user's picks. Inputs the user does not
     explicitly override fall back to `resolvedDefault` on the server;
     you do **not** need to re-send unchanged defaults.
   - `historical_start_date` — only when the template requires it
     (rare; the field will be referenced in the definition or the
     server will tell you it is missing).

`import_data` waits up to `wait_seconds` (default 20) and then returns one
of two results:

- `{status: "success", import_id, tabName, rowCount}` — finished. Report
  `tabName` and `rowCount` so the user knows where the data landed.
- `{status: "running", import_id}` — still in progress. The import keeps
  running on the server no matter what happens to this call. Call
  `get_import_status({company_id, import_id})` repeatedly until it returns
  `success` or an error. Tell the user it is still importing between polls.

**Never call `import_data` again because an import is still running, took
long, or a call timed out.** The previous call may have already finished or
may still be running. Re-running replaces the tab again. Always check
`get_import_status` with the `import_id` first. If you lost the
`import_id`, check the tab's contents with the read tools before retrying.
Calling `import_data` with identical arguments while one is running attaches
to the running import instead of starting another.

If `get_import_status` reports `failed` or `interrupted`, the destination
tab may be empty or only partly written. Tell the user, include the error
verbatim, and only then offer to re-run `import_data`.

---

## Never do

These are the mistakes that cause the import path to fail or misfire.
Every one of them is already prevented by the tool contract; if you
find yourself about to do one, stop and re-read this section.

- **Never guess values.** If an input's `resolvedDefault` /
  `possibleValues` is not enough to decide, ask the user. The user is
  always the source of truth for input choices.
- **Never invent values that are not in `possibleValues`.** If the
  server returned a list, it is exhaustive (or truncated with
  `possibleValuesTruncated: true`, in which case the user can also
  type a value they know exists). Do not pass a value that isn't in
  the list unless the user typed it themselves.
- **Never call `run_query`, `list_datasets`, `list_tables`, or
  `describe_table` to figure out an input's legal values.** The server
  has already run the equivalent query and returned the result on
  `possibleValues`. Calling a catalog tool is redundant, slower, and
  usually rejected by the allowlist.
- **Never send raw SQL to `import_data`.** Running an import only takes
  declared `field_values`. SQL goes through `preview_import` and
  `save_import`, which validate it against the user's own data access.
- **Never auto-select a value silently.** If you decide to use a
  default, say so ("I'll use the default: `retention_type = actuals`")
  so the user has a chance to override.
- **Never bypass `list_import_definitions`.** Even if you remember the
  definition from an earlier turn, re-read the inputs — company
  configuration and dynamic `possibleValues` change over time.
- **Never fabricate a `plan_id`.** Always resolve it via
  `list_company_plans`. Plan ids are SharePoint drive-item ids and are
  not guessable.

---

## Update model (refresh everything in a model)

When the user says "update the model", "refresh all imports", or "push
everything into the model":

1. `list_company_plans` for the `plan_id`.
2. `list_import_definitions({company_id, plan_id})`. Check whether `model`
   is present in the response and whether `model.entries` has items:
   - If `model` is absent, model-scoped views and Update model are not
     enabled for this user or company. Tell the user and offer to run
     individual imports with `definition_id` from `definitions` instead.
   - If `model.entries` is empty (or has no `required: true` entries),
     this model has no saved or inferred imports to update yet. Do not
     call `import_data` without `definition_id`; tell the user and offer
     to add imports with `add_import_to_model` (list the catalog with
     `scope: "all"` first) or run a single import with `definition_id`.
   - When `model.entries` has entries, each has a `status`:
     - `current` — nothing to do.
     - `stale` — the import changed or a source table has newer data
       (`reasons` says which).
     - `failed` / `blocked` — the last run did not finish. `blocked` means
       the runner lacks access to a source table.
     - `never_run` — added but not run yet.
     - `unavailable` — removed, or not available to this user.
3. Tell the user what will run and which entries need attention.
4. `import_data({company_id, plan_id})` with no `definition_id`.

Update model runs only entries with `required: true`, in `order`, with each
entry's saved inputs (`field_values` is ignored). One import failing or
being blocked never stops the rest. When it finishes with at least one
updated import, the structured result has `status: "success"` or
`"partial"` (some imports updated, others blocked or failed), a `results`
list showing what happened to each import, `summary`, and a `batch_id`.
While still in progress it returns `status: "running"` with `import_id`
(and any `results` completed so far, without `batch_id`). If every import
fails or the job is interrupted, the tool returns an error (`isError: true`)
with the failure message and per-sheet summary lines rather than structured
JSON. Report every blocked or failed import with its reason; do not
describe a `partial` result as success. Polling works as for a single
import: use `get_import_status`, never call `import_data` again.

An import saved with `save_import` was checked against the data access of
the person who saved it, and it then runs the same way for anyone in the
company who can use data imports. Only save SQL the user is comfortable
sharing with their company.

---

## Several plans at once

When the user wants the same import, or Update model, on more than one
plan ("refresh Shopify orders in all our models", "update every model"),
use `import_data_to_plans`. For a single plan, use `import_data`.

1. **Pick the plans.** Call `list_company_plans` and match the plans the
   user named. At most 25 plans per call; for more, make several calls.
2. **Pick what to run.**
   - One import: follow steps 2 to 5 of "Running an import" once. The
     same `definition_id`, `field_values` and `historical_start_date` are
     used for every plan in the call. When the user wants different
     inputs for different plans, make one call per group of plans that
     share the same inputs.
   - Update model: omit `definition_id`. Each plan runs its own list of
     imports with its own saved inputs. A plan with no imports in its
     list comes back failed with that reason. If the tool says Update
     model is not enabled, offer a single import instead.
3. **Preview.** Call `import_data_to_plans` without `confirm`. Nothing
   runs. Show the user each plan as `ready`, `skipped` or `failed` with
   its reason, along with what will run, and ask them to confirm.
4. **Start.** After the user confirms, call it again with the same
   arguments and `confirm: true`. Plans come back `started`, `skipped`
   or `failed`, with a `batch_id`.
5. **Tell the user how they will get the result.** The imports run in the
   background and can take 20 minutes or more for many plans. In a Neo
   chat, say that one message with each plan's result will appear in this
   chat, update as plans finish, and say when every plan is done or
   failed. Do not call `get_plan_imports_status` over and over. Outside
   Neo, call `get_plan_imports_status` with the `batch_id` once when the
   user asks how it is going.

**Skipped plans and refused requests.** The user must be able to edit
every plan in the call. If any plan does not exist or is not editable,
the whole request is refused, including the preview, and nothing runs.
The error lists those plans; offer to run the rest without them. A plan
that is being rolled forward or back is skipped, both at the start and
again right before its import begins. The other plans still run.

**While a batch runs.** Three plans import at a time and the rest wait
their turn. Imports on the same plan never write at the same time: if the
plan already has an import running, this one waits up to 15 minutes for
it and then fails for that plan. Every plan's run is recorded in the
import log, the same as `import_data`.

**Results.** Each plan ends as `success` (rows written, or imports
updated for Update model), `partial` (Update model where some imports
were blocked or failed; report each one with its reason), `failed` (with
the error), `skipped`, or `interrupted`. `interrupted` means the server
restarted before that plan finished: its tab may be empty or partly
written. Tell the user and offer to run it again for those plans only.

**Never** call `import_data_to_plans` or `import_data` again for plans in
a batch that is still running. Check the chat message or
`get_plan_imports_status` first.

---

## From another plan

A plan can import data from another plan, like the add-in's Import Data →
Drivepoint Model. The plan that sends the data needs view access, and the
plan that receives it needs edit access.

**One link: `import_plan_data`.** Pass the receiving `plan_id`, the
sending `source_plan_id`, and a `mode`:

- `key_drivers_results` — the Key Driver and Key Result rows from the
  sending plan's monthly tabs, written to `destination_tab` (required, at
  most 31 characters). `tab_filter` keeps rows from sending tabs whose
  name contains the text; `row_filter` keeps rows whose label or id
  contains it.
- `m_monthly` — the sending plan's whole M - Monthly, copied into a hidden
  tab. The filters and `destination_tab` do not apply.

It runs in the background like `import_data`: if it returns `running`,
poll `get_import_status` with the `import_id`. Do not call it again.

**A whole chain: `refresh_plan_chain`.** When the user wants linked plans
refreshed ("refresh everything that feeds the 3-Statement"), pass the plans
at the top of the chain. The server finds every plan that feeds them from
the plan-to-plan imports recorded on each plan, and reruns each one with
the same settings, bottom-up.

1. **Preview.** Call it without `confirm`. Show the user `order`: each
   plan, its level (level 0 runs first), and what it imports from. List
   `unlinked` plans as having nothing to refresh. A link that was never run
   (in the add-in or with `import_plan_data`) is not in the order; run it
   once with `import_plan_data` first.
2. **Start.** After the user confirms, call it again with `confirm: true`.
3. **Results.** Same as "Several plans at once": one chat message in Neo,
   or `get_plan_imports_status` with the `batch_id`. Plans on the same
   level run together; a level starts only after the previous one has
   finished and Excel has saved each plan. A plan whose source failed or
   was skipped is skipped too, so nothing is built on stale numbers.

The whole request is refused if the user lacks edit access to any plan
that would be refreshed, or view access to any plan it imports from. It is
also refused if the plans import from each other in a loop.

---

## Building or changing an import

Use this when the user asks to create an import, change what one pulls, or
fork a system import. A company import is one `SELECT` that fills one tab.

1. **Check for an existing import.** `list_import_definitions` with
   `scope: "all"`. If one already serves the purpose, offer to update it
   instead of creating a duplicate.
2. **Read the starting point.** For a change, `get_import_definition`
   (for company imports: `sql`, `params`, `columns`, `version`, and
   `history`). For a system import it returns `inputs` and, when the
   server can render the template with default inputs, `default_sql` (as
   well as `query_template` when present). Fork from `default_sql` when
   it is present, not from the JavaScript `query_template`; if
   `default_sql` is absent, inspect `query_template` or the warehouse
   schema directly.
3. **Explore the data.** `get_schema` and `run_query` to find the tables,
   columns, and a few sample rows. Only tables the user can access are
   visible; that is also what they can import.
4. **Draft the SQL.** One `SELECT`, no DDL or DML. Write every table as
   `project.dataset.table` (the `cloudProjectId` from the company), in
   backticks: the Excel add-in runs the query on its own, so a bare
   `dataset.table` is rejected on save. Use literal values: imports do not
   support `@params` yet, so to vary a value, update the import.
5. **Choose the tab.** `sheet` must start with `R - `, be at most 31
   characters, and contain none of `\ / ? * [ ] :`. Every run clears and
   rewrites that tab. If another import already writes it, say so;
   `save_import` warns, and a model can list only one import per tab.
6. **Preview.** `preview_import` with the draft `sql`. Show the user the columns and first rows and
   confirm they are what the tab needs. If it fails with missing access,
   report the tables named; do not rewrite the query to dodge the access
   check.
7. **Save only on request.** Call `save_import` only when the user's
   latest message asks to save, and pass `user_requested_save: true`.
   - New import: omit `import_id`.
   - Change: pass `import_id`. A new revision is stored; the old one stays
     in the history. Add a one-sentence `change_summary`.
   - Fork a system import, or one not created with `save_import`: omit
     `import_id` and pass `forked_from_import_id`.
   - Remove: `delete_import` with `user_requested_delete: true`, only when
     the user's latest message asks to delete it. The tab already in a
     workbook is untouched, and a model that lists the import shows it as
     `unavailable` until you run `remove_import_from_model`.
   Saving, deleting and previewing drafts are behind a feature flag and limited to superAdmin users for now; if the tool says it is not enabled, tell the user and stop. Relay `warnings`
   verbatim.
8. **Put it in the model.** `add_import_to_model({company_id, plan_id,
   import_id, inputs})`. If it reports a `replaced_import_id`, tell the
   user which import it displaced from that tab. Use `pinned_revision` to
   hold a model on one revision instead of following the latest.
9. **Run it.** `import_data` with the `definition_id` (or Update model),
   confirm the user wants to overwrite the tab first.

Saving does not change any workbook, and adding to a model does not run
anything. Only `import_data` writes to the workbook.

To take an import out of a model, `remove_import_from_model`. The tab
keeps what it last held; nothing is cleared. The import itself is not
deleted.

Who can use it: every user in the company who can use data imports sees a
saved import in the add-in and can run it. There are no per-import grants.

---

## The import log

Every run is logged, including failed and blocked ones.

- `list_import_runs({company_id, plan_id, import_id?, batch_id?})` — who
  ran what, when, the outcome, the revision (may be `null`), and
  `row_count` (present when rows were written; absent on failed/blocked
  runs). Use `batch_id` (from a completed Update model result) for one
  update.
- `get_import_run({company_id, plan_id, run_id})` — the SQL that ran, the
  inputs, the source tables and when each was last modified, what changed
  since the previous run of that import (revision, SQL, inputs, source
  data), and `newer_data_available` for tables refreshed since.

Use these for "why doesn't this number match" and "why did this tab
change". If `newer_data_available` is non-empty, say another push would
load newer data; do not re-run on your own.

## Handling common errors from `import_data`

The server returns actionable error strings. Map them to a next step:

- **`missing field_values for inputs: <name1>, <name2>, ...`** — one
  or more inputs have no user pick and no default. Re-read
  `list_import_definitions` for those inputs and ask the user. Do not
  retry with empty strings, empty arrays, or invented values.
- **`import type "<type>" is not supported over MCP (only
  "bigquery")`** — the chosen definition is a client-side sentinel
  (e.g. `r_gl_replace`, `get_data_from_warehouse`, `financial`) that
  the MCP server cannot execute. Tell the user to run the import from
  the Excel add-in, and offer a suitable `bigquery` alternative if one
  exists in the listing.
- **`import definition "<id>" not found`** — the id is wrong or gated
  off for this company. List again and pick from the fresh response.
- **`company "<id>" has no sharepoint_site_id`** — the company is not
  wired to a SharePoint site. Escalate; MCP cannot fix this.
- **`You need access to \`<table>\` to run "<import>". Nothing was
  written ...`** — the runner lacks access to a source table. Relay it
  as written, including the table names, and stop. Do not retry or
  substitute another import.
- **Any BigQuery syntax error** — a template referenced a variable
  the user's `field_values` didn't set (defaults resolved, but the
  variable name in the template is different from the input key).
  Report the raw error verbatim, do not retry the import against
  guesses. This is a Firestore-config bug, not a user-input bug.

---

## Presenting inputs to the user (recipe)

For a definition with inputs, produce a compact confirmation before
calling `import_data`. One line per input, in the order the definition
lists them.

Format:

```
- <display_name> (`<key>`, <input_type>) — default: <resolvedDefault>
  options: <first 5 possibleValues>[, … N more]
```

When `possibleValuesTruncated: true`, add "(list truncated at 1000)"
after the options. When there are no `possibleValues`, drop the
"options:" line.

Do not include this scaffolding for definitions with `inputs: []` —
just call `import_data` and report the result.

---

## Examples

### Zero-input definition (Shopify raw pivot)

```
list_company_plans({company_id: "…"}) → pick plan_id
list_import_definitions({company_id: "…"}) → find definition_id = "shopifyRawDataPivoted"
import_data({company_id, plan_id, definition_id: "shopifyRawDataPivoted"})
```

Report back: `Wrote 1,240 rows to "R - Monthly Shopify Data Pivot"`.

### BigQuery-typed input (DTC Retention → `retention_type`)

`list_import_definitions` returns something like:

```json
{
  "id": "dtc_retention",
  "displayName": "DTC Retention",
  "tabName": "R - DTC Retention",
  "type": "bigquery",
  "inputs": [
    {"key": "created_at", "input_type": "date", "display_name": "Prediction Created At", "resolvedDefault": "2026-06-01T00:00:00"},
    {"key": "forecast_length", "input_type": "text", "display_name": "Forecast Years", "resolvedDefault": "5"},
    {"key": "retention_type", "input_type": "bigquery",
     "display_name": "Retention Type",
     "resolvedDefault": ["actuals", "prediction"],
     "possibleValues": ["actuals", "prediction"]}
  ]
}
```

Confirm with the user:

```
- Prediction Created At (`created_at`, date) — default: 2026-06-01T00:00:00
- Forecast Years (`forecast_length`, text) — default: 5
- Retention Type (`retention_type`, bigquery) — default: ["actuals", "prediction"]
  options: actuals, prediction
```

User picks `retention_type: ["actuals"]`. Import:

```
import_data({
  company_id, plan_id,
  definition_id: "dtc_retention",
  field_values: {retention_type: ["actuals"]}
})
```

`created_at` and `forecast_length` fall back to their defaults.

### Multiselect / dimensional import

Financial dimensional imports declare a single multiselect input,
usually `key: "dimensions"`, with `possibleValues` such as
`[{"key":"class","label":"Class"}, {"key":"dimension1","label":"Dimension 1"}, {"key":"channel","label":"Drivepoint Channel"}]`.
Preserve the objects (do not flatten to strings) when the user picks a
subset — the template consumes them as objects.

---

## Caching

The system import catalog in `list_import_definitions` is cached
server-side per `(company_id, cloudProjectId)` for five minutes. Imports
saved with `save_import`, the model's list, and statuses are read live,
and `save_import` and `delete_import` clear the cache. That is usually fine:
input `possibleValues` don't churn faster than that, and defaults are
recomputed on every call anyway. If the user just changed a Firestore
definition or expects a newly-added value in `possibleValues` and does
not see it, wait 5 minutes and try again — there is no cache-bust tool
exposed over MCP.

---

## Out of scope

The MCP import path runs `bigquery`-type imports and company imports
end-to-end into a plan's workbook. It does not:

- Run "Import All Default Tables" — that is an add-in feature. Update
  model covers the imports in the model's own list.
- Support the FAM v2 R-GL replace sentinel (`r_gl_replace`) — run
  from the add-in.
- Return the imported rows themselves — the tool writes them to
  Excel and reports `rowCount` only. If the user wants to see the
  rows in chat, run the equivalent analytical query via the read
  tools, or `preview_import` for a draft.
- Edit a system import in place. Fork it with `save_import`.
- Parameterize a saved import with `@params`, or share one with a subset
  of users.

If a request lands outside those boundaries, tell the user and stop —
do not synthesize a workaround.
