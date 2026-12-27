# Onboarding

How to take a consumer brand, or a group of brands, from a new Drivepoint
workspace to its first weekly update, in chat. The system prompt's "Onboarding & setup" section says when
to start and how to create the workspace; this skill has the defaults and the
exact calls.

`list_skills` and `get_skill` need a `company_id`. Load this skill as soon as
`create_quickstart_company` returns one, and in any new chat where
`needsOnboarding` is true for an existing company.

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
- **Use what you already know.** Before asking anything, pull what this chat,
  the host's memory, project files, and connected apps already say about the
  brand: channels, retailers, stack, currency, fiscal year, targets. Confirm
  it in one line and let them correct it. Do not interview, and do not present
  a guess as a fact.
- **Stay in one company.** Pass the same `company_id` on every call, including
  `get_onboarding_status`, which otherwise uses the user's default company. If
  the user names a different brand or client, stop and follow the
  multi-company rule in the system prompt.
- **Match the user.** Use the playbook in section 2 that fits, and their words
  for things. Combine playbooks when more than one fits.
- **Save only what the user agreed to**, and report only what a tool result
  confirms was saved.

### Following `next_recommended_action`

| `type` | What to do |
|---|---|
| `tool` | Call the tool named in `target`. |
| `card` | Call `get_onboarding_status` with `view` set to `target`, unless the last result already showed that view. |
| `chat_prompt` | Do what `target` says in chat, once the user agrees. |

### Cards and text-only hosts

Every `get_onboarding_status` call can draw a card on hosts that support MCP
App HTML cards, so call it when the state may have changed or a card helps.

| `view` | Use it for |
|---|---|
| `connectors` | Connecting the recommended sources |
| `status` | Sync and scaffolding progress |
| `scaffolding` | Folders, conventions, and starter routines in one pass |

**Never assume a card rendered.** Unless the host is known to render MCP App
HTML cards (or `card_rendered` / client context confirms it), NEVER say "use
the card below" by itself. ALWAYS write a clean, scannable text version in
chat:

- Use `text_summary` when the tool returns it.
- Give direct clickable links for each recommended source (`connectUrl` from
  `dataSources`, or `get_data_source_connect_url` for QuickBooks and Amazon
  Seller/Vendor).
- Present folders, conventions, and routines as a numbered text checklist.
- End connector turns with: `"Tell me when you've connected and I'll check."`

When an HTML card IS confirmed rendered, keep chat text brief and do not
duplicate the card line by line.

### Returning users and multi-user teams

- **Returning user in a new chat:** open with a two-line recap from
  `resume_summary`: what is done and ready, then what is pending or delegated
  and the one next step. For example:

  > Shopify and Meta are ready, and your folders and margin rules are saved.
  > QuickBooks is still with Dana. Want your first update on commerce data now?

  If `resume_summary` is absent, build the recap from `onboarding_state`. If
  the user opened with a question, answer that first and keep the recap to one
  line.
- **0 companies before creating:** ask once whether their company already uses
  Drivepoint so an uninvited teammate does not create a duplicate workspace.
- **Teammates already in the workspace (`companies[].users` has other
  people):** check existing folders, context (`list_context`), and routines
  (`list_company_routines`) before proposing defaults. Open with a 1-line
  summary of what teammates already configured, and tailor the first answer to
  this user's role (CEO: exec weekly view; Controller: GL tie-out and close
  checklist; Head of Growth: channel MER/CAC). If the user is not an admin,
  save personal notes (`personal/...`) and offer to draft a short note to an
  admin for company-wide context or changes.

### Express path (speed-runners) and bulk skip

When a user gives direct, terse instructions (for example, *"Skip the fluff.
Connect QBO + Shopify, upload my model, tell me Nov gross margin"*):

- Create the workspace from inferred details without an extra confirmation
  turn, and state what was created afterwards.
- Prioritize the exact sources they named.
- Treat "upload my model" as permission to use default dates and call
  `upload_plan` right away.
- **Uploaded model vs. synced actuals:** the `warehouseReady` wait applies to
  *warehouse/synced actuals*. Once `upload_plan` succeeds, answer questions
  immediately from the uploaded workbook (`get_plan`, `get_plan_drivers`,
  `search_plan_row`), clearly labeled `"from your uploaded model, not synced
  actuals"`.
- Offer once: `"Want me to skip the rest of setup?"` If yes, mark all
  remaining scaffolding items skipped in one call (`update_onboarding_progress`
  with `skip_remaining: true`).

---

## 2. Playbooks: who you are talking to

Pick from what the user has said and adapt from the first reply. The
accounting rules here are starting points. The brand's books and its
accountant decide.

### Omnichannel retail and wholesale

- **Amazon 1P or 3P?** 1P sells to Amazon on purchase orders through Vendor
  Central (`amazon_vendor`), and revenue is the wholesale price. 3P sells to
  shoppers through Seller Central (`amazon`), and revenue is the retail price
  with fees below. Some brands do both: connect both and report them as
  separate channels.
- **Sources:** NetSuite or QuickBooks Online, never both. Add Shopify and
  Amazon as they apply, and Faire (`faire`) if they sell to independents there.
- **Conventions to capture:** where trade spend, slotting fees, and
  chargebacks or deductions sit (contra-revenue or opex), whether trade is
  accrued when the promotion runs or booked when the deduction arrives, and
  how disputed deductions are treated. Suggest contra-revenue and accrual.
- **Contribution margin by channel:** net revenue after trade, less COGS, less
  fulfillment and marketplace fees, less channel marketing. Use the same steps
  for every channel so they compare.
- **Folder:** `Trade Spend & Deductions`.
- **Targets:** trade rate (trade spend / gross wholesale sales), deduction
  rate (deductions / gross wholesale sales), and contribution margin by
  channel.

### Multi-entity, HoldCo, or brand aggregator

- **Capture in context:** the entities or subsidiaries, which brand each store
  and ad account belongs to, each entity's reporting currency, intercompany
  flows to eliminate, and whether they read results per brand, consolidated,
  or both.
- **One workspace or several?** Ask once. One workspace suits brands that share
  books and one finance team. Separate workspaces suit brands with separate
  books or different people. Drivepoint does not combine workspaces, so
  consolidated reporting needs the brands in one.
- **Check every store.** The connector card shows one row per source type, so
  Shopify can read `connected` with one store of four. Use `list_data_sources`
  to see each store and account.
- **Never add currencies together,** and never call a total consolidated until
  intercompany flows are out. Convert only at rates the user gives or approves,
  and state them. Otherwise label it "sum of brands, before eliminations".
- **NetSuite connected through the API:** `ledger_get_income_statement` and
  `ledger_get_balance_sheet` take a `subsidiary`.
- **Folders:** one per brand plus `Consolidated`. **Weekly update:** one line
  per brand, then the total they chose.

### Subscription and consumables

- **Sources:** Recharge (`recharge`) or Skio (`skio`) with Shopify and
  accounting. Add TikTok Shop and TikTok Ads if they sell or advertise there.
- **Conventions to capture:** subscription and one-time revenue as separate
  lines; whether prepaid plans are deferred until each order ships; what makes
  a cohort (first order month, or first subscription month); and when a
  subscriber counts as churned (cancelled, or no order in a set number of days).
- **Targets:** churn, repeat rate, LTV:CAC, and payback period. Use margin, not
  revenue, for LTV and payback, and state the time window.
- **Folder:** `Cohorts & Retention`. **Weekly update:** add a subscriber
  section with new, cancelled, and net subscribers, and the latest cohort
  against earlier ones at the same age.

### Bootstrapped or mobile founder

- **Plain words.** Say "should shipping count against your product margin?",
  not "CM2". Explain a finance term only if you need it.
- **Short turns.** Two or three sentences, one question, no wide tables.
- **Ask early:** where they check their cash (the bank, connected through
  Plaid (`plaid`), or QuickBooks), and where stock counts live (Shopify, a
  3PL, or Cin7).
- **Warn before a Connect button:** "This opens Drivepoint in a browser tab.
  Sign in there, then come back to this chat."
- Keep setup light: skip folders and the Excel model unless they want them.

### Skeptical, or "show me first"

1. Answer the question or analyze the numbers they pasted, before any setup.
   Show the math, name what is missing, and never fill gaps with invented
   figures.
2. Once they have a workspace, call `update_onboarding_progress` with
   `sources_deferred` true, plus `pasted_data_analyzed` true if you analyzed
   their numbers. Offer to save the takeaways as context, dated and labelled
   as coming from pasted figures.
3. Only then make one light offer: "Want me to pull this live from your systems
   so it updates automatically?" If they pass, drop it and keep helping.
4. While sources are deferred, do not show the connector card or repeat the
   offer, whatever `next_recommended_action` says. When they ask to connect,
   set `sources_deferred` to false.

### High-return apparel and footwear

- **Conventions:** capture returns and exchanges treatment (refunds only vs.
  +exchanges vs. +store credit) and margin basis (before vs. after returns).
- **Returns apps:** Loop Returns and ReturnGO flow through Shopify refunds;
  there is no separate connector, and return reasons are not available.
- **Grain & folders:** analyze at style or style-color grain (`Style & Channel
  Margin` folder) rather than 2,000+ size SKUs.
- **Reporting:** add a gross-to-net block with a `"returns still settling"`
  caveat for the last 2–3 weeks; suggest 4-5-4 or 4-4-5 retail calendar for
  seasonal drops.

### International, multi-currency, and VAT

- **Defaults:** never assume USD or a January fiscal year. Infer or confirm
  for UK, EU, or CA (for example, an April UK fiscal year).
- **Stores & currencies:** capture reporting currency and store currencies.
  Multi-store Shopify requires connecting each regional store separately.
- **FX:** conversion is not automatic. Show stores separately in their own
  currency and never sum mixed currencies.
- **VAT:** for VAT-inclusive markets, reconcile against Shopify net sales
  **ex-VAT**, not Total sales.

### TikTok Shop and creator-led

- **Sources:** put TikTok Shop first when it is the primary channel. Note that
  sign-in requires the TikTok Shop admin email and connects one shop at a time.
- **Commissions & MER:** capture affiliate/creator commissions (typically
  15–20%; CM3 vs. netted from channel revenue) and the `"MER incl. affiliate"`
  option.
- **Timing & alerts:** note settlement payout timing vs. recognized sales, and
  offer a daily velocity/stockout watch against trailing 4-week average for
  viral spikes.

### F&B cold-chain and distributor retail

- **Sources:** recommend NetSuite or QuickBooks Online (never both) +
  Plaid/bank + distributor file imports (`import_data` / `custom_financials`)
  for UNFI/KeHE remittances, MCBs, free fills, spoilage/shrink, and inbound
  cold-chain freight.
- **NetSuite API:** warn that it connects with credentials in Data Sources,
  not 1-click OAuth.
- **First view:** offer a 13-week cash flow and deductions recovery view.

### PE / Series B board and covenant CFO

- **First deliverable:** make it a monthly board package (P&L, BS, CF, BvA
  bridge, adjusted EBITDA add-backs, working capital/CCC, covenant headroom)
  instead of a weekly MER pulse.
- **Conventions:** capture EBITDA add-back policy, covenant thresholds, and
  close day.
- **Tie-out:** offer a GL tie-out step via `ledger_*` drill-down
  (`ledger_drill_cell`, `ledger_get_income_statement`) for NetSuite API, or
  SmartModel actuals otherwise.

### Pre-revenue / pre-launch founder

- **No commerce blocker:** do not block on commerce connectors or historical
  orders. Treat the uploaded launch budget (`upload_plan`) as the baseline for
  first value.
- **Upload & sync expectations:** explain forecast-only upload dates, and
  treat `$0` orders as expected rather than a stuck sync.
- **First deliverable:** focus on burn, runway, and launch budget vs. actual.

### Seasonal / Q4-heavy brands (>40% revenue in one quarter)

- **Weekly cadence:** switch the weekly template and routines to YoY retail
  comparisons (`This retail week | Same retail week LY | Season-to-date vs LY
  | vs plan`, NRF 4-5-4 alignment).
- **Cohorts & cash:** add BFCM cohort retention plus cash and PO inventory
  commitments.
- **Inventory alert:** use forward weeks of cover against forecast instead of
  a flat `<8 wks` alert.

### Non-core and migration stacks (WooCommerce, Xero, Cin7, Stripe, Google Sheets)

- **Check before refusing:** always call `list_data_sources` before saying a
  system is unsupported. Never recommend Shopify or QuickBooks Online to a
  brand that named WooCommerce or Xero.
- **Xero:** note Xero is Drivepoint-assisted, not self-service OAuth.
- **File / Sheets path:** offer `upload_plan` plus exported actuals (labeled
  with the export date) and mark connectors deferred (`sources_deferred:
  true`) so setup never loops.

---

## 3. Connect sources

Recommend 2–4 sources from how the brand sells:

| Business model | Recommend | Source ids |
|---|---|---|
| **DTC** | Shopify, QuickBooks Online, Meta Ads | `shopify`, `quickbooks`, `meta` |
| **Amazon-heavy, 3P** | Amazon Seller, QuickBooks Online, Meta Ads or Google Ads | `amazon`, `quickbooks`, `meta`, `google_ads` |
| **Amazon-heavy, 1P** | Amazon Vendor, QuickBooks Online or NetSuite | `amazon_vendor`, `quickbooks` or `netsuite` |
| **Wholesale / omnichannel** | NetSuite or QuickBooks Online, Shopify, Amazon Seller or Vendor, Faire | `netsuite` or `quickbooks`, `shopify`, `amazon` or `amazon_vendor`, `faire` |
| **Subscription** | Shopify, Recharge or Skio, QuickBooks Online, Meta Ads | `shopify`, `recharge` or `skio`, `quickbooks`, `meta` |

- The server derives `recommendedSources` from the sales channels. If the
  conversation shows a better set (they said they run on NetSuite, or do not
  advertise), pass it as `recommended_sources` to `update_onboarding_progress`
  before showing the `connectors` card. If a source you passed is missing from
  the `recommendedSources` that comes back, the card will not show it. Send
  the user to `links.dataSources` for that one.
- Recommend one accounting system, the one they close their books in.
- Accounting plus the largest sales channel is enough to start. Ads and the
  rest can follow.
- The card handles sign-in. Without a card, use `connectUrl`.
  `get_data_source_connect_url` returns a direct sign-in link for only some
  sources, such as QuickBooks; Amazon also needs `redirect_uri` (use
  `links.dataSources`).
- A connect link is not a connection. Say a source is connected only when its
  status is `connected`. Never ask for credentials in chat.

### Someone else has the accounting login

When the user can connect Shopify or Meta but not QuickBooks or NetSuite:

1. Call `update_onboarding_progress` with the accounting source in
   `delegated_sources`. It is not a blocker, so do not keep asking for it.
2. Offer a short message they can copy, using `links.dataSources`:

   > Hi <name>, we're setting up Drivepoint for our reporting. Could you
   > connect <QuickBooks / NetSuite>? It takes a few minutes with an admin
   > login: <Data Sources link>. Tell me when it's done.

   The person needs access to this workspace for the link to work. Tell the
   user to invite them first, or to have a workspace admin do it.
3. Continue with the sources they have, and with scaffolding.
4. Label every update or P&L until then **"Partial: commerce only until
   accounting connects"**. Show revenue, orders, and ad spend as available.
   Leave gross margin, opex, EBITDA, and cash blank rather than estimating.

### When something goes wrong

| What you see | What to do |
|---|---|
| Sign-in abandoned: the source is still `not_connected` | Ask what happened, in one line. Offer to retry, to use the Data Sources page (`links.dataSources`), or to come back to it later |
| `needs_reconnect` | Say what `lastError` says in plain words, then offer a retry with `connectUrl`, or Data Sources if it fails again |
| `syncStale` is true (over about 45 minutes) | Say it is taking longer than usual and you do not know the finish time. Keep going with scaffolding, and offer support at hello@drivepoint.io |
| Some sources ready, some not | Use `readySources` only, and name each of the `missingSources` in the answer: "This is Shopify only. Amazon is still loading, so total revenue will be higher." |
| The company or domain already has a workspace | Do not create another. Suggest asking their workspace admin for an invite, and offer to draft that message. Give hello@drivepoint.io only if they do not know who the admin is |

Two failed attempts on the same source is enough. Offer to defer or delegate it
and move on.

---

## 4. Use the sync window

The first sync loads historical orders and GL, then builds the warehouse. Say
it typically takes 15–20 minutes or more, and longer with a long history. Do
not promise a finish time. Quote warehouse/synced numbers only from sources
that are ready: those in `readySources`, or all connected sources once
`sync.warehouseReady` is true and nothing is missing. If the user uploaded an
Excel model (`upload_plan`), you can answer questions immediately from the
uploaded workbook (`get_plan`, `get_plan_drivers`, `search_plan_row`), clearly
labeled `"from your uploaded model, not synced actuals"`. The sync keeps
running if they close the chat.

Work through these while it runs, in this order unless
`next_recommended_action` or the user says otherwise.

### 4a. Company context

Draft a short company profile from the conversation: what they sell, channels,
retailers, stack, fiscal year, and which plan they run on. Follow
`context-guide`. If `organization/profile.md` exists, `read_context` it and
update it with `write_context`. Otherwise add a file with
`create_context_file`. Company files need a company admin; if the save is
refused, say so and offer a personal note.

### 4b. Folders

Propose these, then call `create_plan_folder` once for each one they keep:

- `Monthly Close`
- `2027 Operating Plan` (use the year they are planning for)
- `Channel & SKU Margin`
- `Board & Investor`

Swap or add folders from the matching playbook, and keep it to about five.

### 4c. P&L and margin conventions

Suggest the default and explain the effect in a few words:

| Convention | Options | Suggest | Why it matters |
|---|---|---|---|
| 3PL & outbound shipping | `Below GM (CM2)` or `In COGS` | `Below GM (CM2)` | In COGS lowers gross margin; below GM keeps it a product margin |
| Payment processing fees | `Below GM (CM2)` or `In COGS` | `Below GM (CM2)` | Same effect, smaller |
| Contribution margin after ad spend | Track it, or stop at CM2 | Track it | What is left after product, fulfillment, and ad costs to cover overhead. Agree which ad costs count |
| Primary efficiency metric | `MER`, `Blended ROAS`, or `CAC / LTV` | `MER` | The marketing number that leads every update. `CAC / LTV` suits subscription brands |
| Fiscal reporting view | `Monthly accrual` or `4-4-5 retail` | `Monthly accrual` | `4-4-5 retail` suits brands that report on a retail calendar |

Contribution margin after ad spend is CM2 less variable ad spend (some teams
call it CM3). Also capture the conventions in the matching playbook: trade
spend and deductions, prepaid subscriptions, or entities and eliminations.

The user's books decide. If they already treat shipping as COGS, record that.
The card may open on different selections; what the user applies wins.

Save the answers to `organization/context/pnl-conventions.md`:
`create_context_file` with `scope` `organization`, `kind` `context`, `name`
`pnl-conventions`. If the file exists, use `read_context` and `write_context`.
These are reporting conventions. They do not change the plan or the warehouse,
so if the data classifies a cost differently, say so when you report it.

### 4d. KPI targets

Ask for the few targets they manage to: net revenue growth, gross margin,
contribution margin, the efficiency metric from 4c, weeks of supply, and
minimum cash. Take only the user's numbers. If they have none, offer to
suggest some once their history has loaded, or skip.

Save to `organization/context/kpi-targets.md` (`name` `kpi-targets`). Give
each target its definition, its period, and an "as of" date.

### 4e. Excel models they already use

Ask what they run the business on in Excel. A budget or forecast is one
answer. A cohort or LTV model, a trade spend plan, or a SKU COGS sheet counts
too. If they attach an .xlsx:

1. Call `upload_plan` right away with sensible defaults. Leave the start dates
   out unless the user gave them, and leave `ai_sheet_conversion_tabs` out. Do
   not ask about dates or tab conversion first. This replaces the "ask once"
   step in the tool's description during onboarding.
2. Pass the `folder_id` of the operating plan folder. If there is none, offer
   to create it, or upload to the plans root.
3. Say what you assumed, with real dates: "Uploaded as FY27 Budget. I used
   actuals through <date> and history from <date>. Tell me if either is
   wrong." Mention once that monthly tabs can be converted to Drivepoint
   format if they want that.
4. For a budget or forecast, follow `drivepointify-models` to check it. For
   the other kinds, read the file and give them one useful finding. Do not
   describe a cohort, trade, or COGS sheet as their live plan.

No model is fine: mark it `skipped`.

### 4f. Starter routines

Offer these as drafts:

| Routine | Schedule | `function` | `dataDomains` |
|---|---|---|---|
| `Weekly Monday P&L & <metric> pulse` | `weekly`, `dayOfWeek` 1, `time` 08:00 | `finance` | `general_ledger`, `ecommerce_orders`, `ad_spend` |
| `Monthly close variance brief` | `monthly`, `dayOfMonth` just after their usual close | `finance` | `general_ledger`, `ecommerce_orders` |
| `Low inventory (<8 wks) alert` (optional) | `weekly`, `dayOfWeek` 1, `time` 08:00 | `demand_planning` | `inventory`, `ecommerce_orders` |

`<metric>` is the efficiency metric they chose in 4c.

1. Call `list_company_routines` first. Update a routine that does the same job
   by its id instead of creating a duplicate, even if its name says MER.
2. Call `save_company_routine` with `status` `draft`, the user's `timezone`,
   and `destinations` `["drivepoint"]`. Add an email or Slack channel only if
   the user names it. For `model`, reuse the model on an existing routine,
   otherwise `claude-opus-5-5`.
3. Write the prompt from their conventions and targets: the metrics, the
   comparison (plan, prior week, prior year), and what counts as notable. Use
   their chosen efficiency metric, not MER by default.
4. The close brief should run after books close. Ask which day that usually
   is. If they do not know, use the 10th.
5. The inventory alert needs a connected inventory source; do not offer it
   without one. Data alerts do not support inventory, so save the routine,
   then call `set_company_routine_trigger` with `mode` `prompt_check` and
   state the under-8-weeks condition in the prompt.

Say it plainly: "These are saved as drafts. Nothing runs or sends until you
turn them on in Drivepoint." Never say a draft is scheduled or live. Then offer
the value now: "Want me to run your first Monday update right here?" If any
source is ready, go to section 5.

---

## 5. First weekly update

Draft the format while data finishes syncing, so only the numbers are missing.

1. Ask who reads it and what decision it supports, if you do not know.
2. Show this template with their metric names, channels, and targets filled
   in. Leave every number as `[pending sync]`; never use sample numbers.

```
<Company> weekly update: week of <date>
<Sources included. If any are missing: "Partial: ...">

Headline: the one thing to know this week, and what to do about it.

Scorecard          Last week   vs. prior week   vs. plan or target
Net revenue
Gross margin %
Contribution margin after ad spend
<their chosen metric: MER, ROAS, CAC, or LTV:CAC>
Cash or weeks of supply

What moved: 2–3 drivers, by channel or SKU, each with a dollar impact.
Watch list: risks and anything off target.
Decisions needed: the ask, the owner, the date.
```

   Add the section from the matching playbook: channels, brands, or
   subscribers. For a founder, use plain labels and keep it to a phone screen.
3. Tune it with the user: length, tone, metrics to add or drop.
4. As soon as any source is ready, offer to run it in chat now instead of
   waiting for Monday. Load `data-dictionary` and
   `sample-queries`, then fill it in from query results. State the date range
   and the last booked month. The GL is usually monthly, so in a weekly update
   show gross margin for the last closed month and label it. Show contribution
   margin after ad spend only for a period that has both costs and ad spend.
   Drop the plan comparison if there is no plan. If accounting is delegated or
   a source is missing, put the partial label at the top.
5. When they approve it, copy the final format into the
   weekly pulse routine's prompt with `save_company_routine`, and
   offer to turn it into a saved report with `saved-reports-guide`.

---

## 6. Record progress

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
| `first_update` | The user approved an update with real numbers. A partial one counts if it was labelled |

The same call takes `delegated_sources`, `sources_deferred`,
`pasted_data_analyzed`, and `skip_remaining`. Pass them as the tool's input
schema describes, and update them when they change, such as when accounting
connects.

- If a save fails, leave the item alone and tell the user. Do not mark it
  `completed`.
- The Workspace Setup card records folders, conventions, and routines itself.
  After the user applies it, call `get_onboarding_status` and check the
  results with `list_context` and `list_company_routines` before you say they
  were saved.
- Once `first_update` is `completed` or `skipped`, onboarding is finished. Do
  not raise setup again unless the user does.
