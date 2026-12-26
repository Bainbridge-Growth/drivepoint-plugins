# Onboarding

How to take a CPG brand from a new Drivepoint workspace to its first weekly
update, in chat. The system prompt's "Onboarding & setup" section says when
to start and how to create the workspace; this skill has the defaults and the
exact calls.

`list_skills` and `get_skill` need a `company_id`, so load this skill as soon
as `create_quickstart_company` returns one.

---

## 1. Ground rules

- **The server holds the state.** `get_onboarding_status` returns
  `onboarding_state`, `recommendedSources`, `sync`, and
  `next_recommended_action`. Read it at the start of every onboarding thread
  and continue from there. Do not restart, and do not reopen an item that is
  `completed` or `skipped`.
- **Propose, then confirm.** Offer the default below and let the user correct
  it. One topic per message, one question at most.
- **The user's question comes first.** If they ask something, answer it, then
  return to setup. Every scaffolding item can be skipped.
- **Save only what the user agreed to**, and report only what a tool result
  confirms was saved.

### Following `next_recommended_action`

| `type` | What to do |
|---|---|
| `tool` | Call the tool named in `target`. |
| `card` | Call `get_onboarding_status` with `view` set to `target`, unless the last result already showed that view. |
| `chat_prompt` | Do what `target` says in chat, once the user agrees. |

### Cards

Every `get_onboarding_status` call can draw a card, so call it when the state
may have changed or a card helps. Do not repeat a card's contents in text.

| `view` | Use it for |
|---|---|
| `connectors` | Connecting the recommended sources |
| `status` | Sync and scaffolding progress |
| `scaffolding` | Folders, conventions, and starter routines in one pass |

If the host does not draw cards, do the same steps in chat: give each source's
`connectUrl` from the `dataSources` list as a link, and confirm folders,
conventions, and routines in one short message each.

---

## 2. Connect sources

Recommend 2–4 sources from how the brand sells:

| Business model | Recommend | Source ids |
|---|---|---|
| **DTC** | Shopify, QuickBooks Online, Meta Ads | `shopify`, `quickbooks`, `meta` |
| **Amazon-heavy** | Amazon Seller, QuickBooks Online, Meta Ads or Google Ads | `amazon`, `quickbooks`, `meta`, `google_ads` |
| **Wholesale / omnichannel** | NetSuite or QuickBooks Online, Shopify, Amazon Seller | `netsuite` or `quickbooks`, `shopify`, `amazon` |

- The server derives `recommendedSources` from the sales channels. If the
  conversation shows a better set (they said they run on NetSuite, or do not
  advertise), pass it as `recommended_sources` to `update_onboarding_progress`
  before showing the `connectors` card.
- Recommend one accounting system, the one they close their books in.
- Accounting plus the largest sales channel is enough to start. Ads and the
  rest can follow.
- The card handles sign-in. Without a card, use `connectUrl`.
  `get_data_source_connect_url` returns a direct sign-in link for only some
  sources, such as QuickBooks; Amazon also needs `redirect_uri` (use
  `links.dataSources`).
- A connect link is not a connection. Say a source is connected only when its
  status is `connected`. For `needs_reconnect`, show `lastError` and offer to
  reconnect. Never ask for credentials in chat.

---

## 3. Use the sync window

The first sync loads historical orders and GL, then builds the warehouse. Say
it typically takes 15–20 minutes or more, and longer with a long history. Do
not promise a finish time, and do not quote numbers until
`sync.warehouseReady` is true. The sync keeps running if they close the chat.

Work through these while it runs, in this order unless
`next_recommended_action` or the user says otherwise.

### 3a. Company context

Draft a short company profile from the conversation: what they sell, channels,
retailers, stack, fiscal year, and which plan they run on. Follow
`context-guide`. If `organization/profile.md` exists, `read_context` it and
update it with `write_context`. Otherwise add a file with
`create_context_file`. Company files need a company admin; if the save is
refused, say so and offer a personal note.

### 3b. Folders

Propose these, then call `create_plan_folder` once for each one they keep:

- `Monthly Close`
- `2027 Operating Plan` (use the year they are planning for)
- `Channel & SKU Margin`
- `Board & Investor`

### 3c. P&L and margin conventions

Suggest the default and explain the effect in a few words:

| Convention | Options | Suggest | Why it matters |
|---|---|---|---|
| 3PL & outbound shipping | `Below GM (CM2)` or `In COGS` | `Below GM (CM2)` | In COGS lowers gross margin; below GM keeps it a product margin |
| Payment processing fees | `Below GM (CM2)` or `In COGS` | `Below GM (CM2)` | Same effect, smaller |
| Primary efficiency metric | `MER`, `Blended ROAS`, or `CAC / LTV` | `MER` | The marketing number that leads every update. `CAC / LTV` suits subscription brands |
| Fiscal reporting view | `Monthly accrual` or `4-4-5 retail` | `Monthly accrual` | `4-4-5 retail` suits brands that report on a retail calendar |

The user's books decide. If they already treat shipping as COGS, record that.
The card may open on different selections; what the user applies wins.

Save the answers to `organization/context/pnl-conventions.md`:
`create_context_file` with `scope` `organization`, `kind` `context`, `name`
`pnl-conventions`. If the file exists, use `read_context` and `write_context`.
These are reporting conventions. They do not change the plan or the warehouse,
so if the data classifies a cost differently, say so when you report it.

### 3d. KPI targets

Ask for the few targets they manage to: net revenue growth, gross margin,
contribution margin, the efficiency metric from 3c, weeks of supply, and
minimum cash. Take only the user's numbers. If they have none, offer to
suggest some once their history has loaded, or skip.

Save to `organization/context/kpi-targets.md` (`name` `kpi-targets`). Give
each target its definition, its period, and an "as of" date.

### 3e. Baseline model

Ask whether they have a budget or forecast in Excel. If so, have them attach
the .xlsx, and call `upload_plan` following its description for start dates and
tab conversion. Pass the `folder_id` of the operating plan folder if you
created one. After the upload, follow `drivepointify-models` to check it. No
model is fine: mark it `skipped`.

### 3f. Starter routines

Offer these as drafts:

| Routine | Schedule | `function` | `dataDomains` |
|---|---|---|---|
| `Weekly Monday P&L & MER pulse` | `weekly`, `dayOfWeek` 1, `time` 08:00 | `finance` | `general_ledger`, `ecommerce_orders`, `ad_spend` |
| `Monthly close variance brief` | `monthly`, `dayOfMonth` just after their usual close | `finance` | `general_ledger`, `ecommerce_orders` |
| `Low inventory (<8 wks) alert` (optional) | `weekly`, `dayOfWeek` 1, `time` 08:00 | `demand_planning` | `inventory`, `ecommerce_orders` |

1. Call `list_company_routines` first. Update an existing match by its id
   instead of creating a duplicate.
2. Call `save_company_routine` with `status` `draft`, the user's `timezone`,
   and `destinations` `["drivepoint"]`. Add an email or Slack channel only if
   the user names it. For `model`, reuse the model on an existing routine,
   otherwise `claude-opus-5-5`.
3. Write the prompt from their conventions and targets: the metrics, the
   comparison (plan, prior week, prior year), and what counts as notable. Name
   the MER or other metric they picked in place of MER where it differs.
4. The close brief should run after books close. Ask which day that usually
   is. If they do not know, use the 10th.
5. The inventory alert needs a connected inventory source; do not offer it
   without one. Data alerts do not support inventory, so save the routine,
   then call `set_company_routine_trigger` with `mode` `prompt_check` and
   state the under-8-weeks condition in the prompt.

Drafts do not run. Tell the user to turn them on from the routine page in
Drivepoint. Never say a draft is scheduled or live.

---

## 4. First weekly update

Draft the format while data finishes syncing, so only the numbers are missing.

1. Ask who reads it and what decision it supports, if you do not know.
2. Show this template with their metric names, channels, and targets filled
   in. Leave every number as `[pending sync]`; never use sample numbers.

```
<Company> weekly update: week of <date>

Headline: the one thing to know this week, and what to do about it.

Scorecard          Last week   vs. prior week   vs. plan or target
Net revenue
Gross margin %
<MER / ROAS / CAC>
Cash or weeks of supply

What moved: 2–3 drivers, by channel or SKU, each with a dollar impact.
Watch list: risks and anything off target.
Decisions needed: the ask, the owner, the date.
```

3. Tune it with the user: length, tone, metrics to add or drop.
4. When `sync.warehouseReady` is true, load `data-dictionary` and
   `sample-queries`, then fill it in from query results. State the date range
   and the last booked month. The GL is usually monthly, so in a weekly update
   show gross margin for the last closed month and label it. Drop the plan
   comparison if there is no plan.
5. When they approve it, copy the final format into the
   `Weekly Monday P&L & MER pulse` prompt with `save_company_routine`, and
   offer to turn it into a saved report with `saved-reports-guide`.

---

## 5. Record progress

After each item is saved or skipped, call `update_onboarding_progress` with
`scaffolding` set for that item to `completed` or `skipped`:

| Item | Completed when |
|---|---|
| `company_context` | The company profile or context file is saved |
| `folders` | The folders they picked exist |
| `margin_conventions` | `pnl-conventions.md` is saved. Also pass the choices as `conventions` |
| `kpi_targets` | `kpi-targets.md` is saved |
| `baseline_model` | `upload_plan` returned a plan id |
| `routines` | The drafts are saved |
| `first_update` | The user approved an update with real numbers |

- If a save fails, leave the item alone and tell the user. Do not mark it
  `completed`.
- The Workspace Setup card records folders, conventions, and routines itself.
  After the user applies it, call `get_onboarding_status` and check the
  results with `list_context` and `list_company_routines` before you say they
  were saved.
- Once `first_update` is `completed` or `skipped`, onboarding is finished. Do
  not raise setup again unless the user does.
