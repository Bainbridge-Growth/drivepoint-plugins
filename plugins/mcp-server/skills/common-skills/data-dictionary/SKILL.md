# Drivepoint Data Dictionary

Generic contract for `{{env_prefix}}_dwh_mart`. Describes the shape every
Drivepoint customer's mart conforms to. Customer-specific values (the actual
`metric_id` inventory, channel set, plan names, currencies) come from
runtime discovery queries — see §"Discovery patterns".

---

## Dataset overview

Dataset: `{{env_prefix}}_dwh_mart` (in the customer's GCP project).

| Table | Grain | Materialization | Use for |
|---|---|---|---|
| `ecommerce_transactions_order_level` | 1 row per (order, transaction_type) | table | Order-level totals, channel comparisons, geo, fees |
| `ecommerce_transactions_line_item_level` | 1 row per (line_item, transaction_type) | table | SKU / product / category analysis |
| `ecommerce_tiktok_seller_center_tieout` | 1 row per (company, channel, store, currency, date basis, month) | table | **TikTok Shop only.** Gross sales → net sales → fees by type → settlement by month, in the layout of Seller Center's Financial Summary. Use it for TikTok fees, payouts and any figure that must tie to Seller Center. Empty for customers without TikTok Shop v2. |
| `smartmodel` | 1 row per (company, plan, tab, month, metric) | view | Forecasts, multi-plan comparisons, full model |
| `smartmodel_actuals` | 1 row per (company, month, metric) | view | Default for "how did we actually do" |
| `smartmodel_actuals_vs_forecast` | 1 row per (company, forecast plan, month, metric) | table | Budget vs. actual, variance, forecast accuracy. **Row-multiplied by # of forecast plans — always filter by `plan_id` first or queries fan out.** |
| `smartmodel_wweekly` | 1 row per (company, plan, tab, week, metric) | view | Weekly counterpart to `smartmodel`. **Only for customers with a `W - Weekly` tab — empty otherwise.** |
| `smartmodel_wweekly_actuals` | 1 row per (company, week, metric) | view | Weekly counterpart to `smartmodel_actuals`. Same per-customer caveat. |
| `smartmodel_wweekly_actuals_vs_forecast` | 1 row per (company, forecast plan, week, metric) | table | Weekly counterpart to `smartmodel_actuals_vs_forecast`. Same per-customer caveat + **row-multiplied by # of forecast plans**. |

| `financials_general_ledger` | 1 row per (company, account, class, dimension, period) | table | Full GL with Drivepoint mapping fields. Source of truth for period-level accounting detail. |
| `financials_income_statement` | 1 row per (company, account, class, dimension, period) | table | P&L filtered from the GL (`financial_statement = 'income_statement'`). Primary value: `period_net_change`. |
| `financials_balance_sheet` | 1 row per (company, account, class, dimension, period) | table | Balance sheet filtered from the GL (`financial_statement = 'balance_sheet'`). Primary value: `period_ending_balance`. |
| `financials_chart_of_accounts` | 1 row per (company, account) | table | Account dimension table. No period dimension. Hierarchy, class, type, sub-type. |
| `financials_mapping_coverage` | 1 row per (company, financial_statement) | table | Mapping audit. Account-count and value-weighted coverage rates. |
| `financials_invoices` | 1 row per invoice | table | QuickBooks AR invoice headers with aging. **QB customers only.** |
| `financials_invoice_lines` | 1 row per (invoice, line) | table | QB invoice line items with bundle components, discounts and a revenue-line flag. **QB customers only.** |
| `financials_credit_memos` | 1 row per credit memo | table | QB AR credit memo headers (trade spend, deductions, returns) with remaining credit. **QB customers only.** |
| `financials_credit_memo_lines` | 1 row per (credit memo, line) | table | QB credit memo line items, same rules as invoice lines. **QB customers only.** |
| `financials_bills` | 1 row per bill | table | QB AP bills with vendor name and aging. **QB customers only.** |
| `financials_bill_payments` | 1 row per bill payment | table | QB AP payments to vendors (checks and card payments) with the paying bank or card. **QB customers only; empty until the bill_payments stream syncs.** |
| `financials_bill_payment_lines` | 1 row per (bill payment, applied transaction) | table | What each vendor payment applies: bills, vendor credits, and other transactions. **QB customers only.** |
| `financials_vendor_credits` | 1 row per vendor credit | table | QB AP vendor credit headers (supplier credits such as lost product or damage) with balance. **QB customers only; empty until the vendor_credits stream syncs.** |
| `financials_vendor_credit_lines` | 1 row per (vendor credit, line) | table | QB vendor credit line items with description and expense account. **QB customers only.** |
| `financials_payments` | 1 row per payment | table | QB payment records. **QB customers only.** |
| `financials_purchases` | 1 row per purchase | table | QB purchase transactions with vendor name. **QB customers only.** |
| `financials_journal_entries` | 1 row per journal entry | table | QB manual journal entries with nested line items. **QB customers only.** |
| `financials_vendors` | 1 row per vendor | table | QB vendor master. **QB customers only.** |
| `financials_items` | 1 row per item | table | QB item/product master. **QB customers only.** |
| `financials_transactions` | 1 row per transaction line | table | Transaction-level drill-down with Drivepoint mappings. **QB customers only.** |
| `marketing_ad_spend_campaign_day` | 1 row per (day, ad platform, account, campaign, network, device) | table | Daily ad spend with platform-claimed purchases and revenue. **Ad-enabled customers only** (Meta, Google Ads, TikTok, Amazon Ads). |
| `marketing_spend_channel_day` | 1 row per (sales channel, day) | table | Daily ad spend beside net sales per channel: MER, nCAC, TACoS, with `ads_complete` / `currency_complete` flags. **Ad-enabled customers only.** |
| `marketing_spend_tieout_month` | 1 row per (ad platform, month) plus 1 row per ledger account, class and month | table | Monthly ad-platform spend beside the Direct Advertising ledger accounts. **Ad-enabled customers only.** |
| `marketing_offline_spend_month` | 1 row per (ledger account, class, month) | table | Monthly ledger spend for Other Advertising, Other Marketing and Marketing Agency. **Ad-enabled customers only.** |
| `marketing_feed_health_day` | 1 row per (ad product, day) | table | Daily ad-feed health flags: missing days, zero runs, tie-out drift. **Ad-enabled customers only.** |

Ignore `mart_test_model` — internal pipeline check.

**Weekly is per-tenant optional.** The `W - Weekly` worksheet exists only for
some customers, so the three `smartmodel_wweekly*` views return rows only for
those tenants and are **empty (but still queryable) for everyone else**. Only
reach for them on explicitly week-level or intra-month questions; default to
the monthly tables otherwise. See §"Weekly SmartModel" below.

**Financials marts (fourth domain).** The `financials_*` tables in this same
dataset expose the ERP general ledger, Drivepoint mapping status, and
QuickBooks sub-ledger detail. The GL tables (`financials_general_ledger`,
`financials_income_statement`, `financials_balance_sheet`,
`financials_chart_of_accounts`, `financials_mapping_coverage`) are populated for
every customer with a financial data connection. The QuickBooks-specific
tables (`financials_invoices`, `financials_invoice_lines`,
`financials_credit_memos`, `financials_credit_memo_lines`, `financials_bills`,
`financials_bill_payments`, `financials_bill_payment_lines`,
`financials_vendor_credits`, `financials_vendor_credit_lines`,
`financials_payments`, `financials_purchases`, `financials_journal_entries`,
`financials_vendors`, `financials_items`, `financials_transactions`) exist for
every tenant but are **empty for non-QB customers** (NetSuite, Xero, etc.).
Full schema in the "Financials domain" section at the bottom of this document.

**NetSuite marts (fifth domain).** Twenty `netsuite_*` tables in this same
dataset come directly from the NetSuite SuiteQL loader: posting ledger lines,
trial balance, NetSuite-native income statement and balance sheet,
reconciliation checks, bill of materials and cost, inventory, and accounts
payable. They carry no Drivepoint mapping fields and are populated only for
customers whose SuiteQL loader runs (empty otherwise). Use the `financials_*`
marts for Drivepoint-category statements; use `netsuite_*` for NetSuite-native
statements, transaction drill, cost and AP. Full schema in the "NetSuite
domain" section at the bottom of this document.

**Marketing marts (sixth domain).** Customers with ad accounts connected and
the ads marts enabled also have five `marketing_*` marts in this same dataset:
daily ad spend by platform, spend and efficiency by sales channel, a monthly
tie-out to the books, ledger-only marketing spend, and feed health. Every
tenant has the tables; they are **empty for customers where the ads marts are
not enabled**. Full schema in the "Marketing domain" section at the bottom of
this document. For ad spend, read these marts before any other table.

**Retail marts (third domain).** Brands with a retail data feed (Alloy / Muffin)
also have ten `retail_*` marts in this same dataset — POS sell-through,
inventory/distribution snapshots, and shipments, at retailer and store grain,
weekly and monthly. They are empty for brands with no retail feed. Full schema
in the "Retail domain" section at the bottom of this document.

**Inventory marts (warehouse / 3PL position).** Brands with a Trackstar WMS or
Cin7 Core connection also have three `inventory_*` tables in this same dataset:
current and daily on-hand / sellable / committed by SKU and warehouse, plus
per-connection freshness. They are empty for brands with no inventory
connection. Full schema in the "Inventory domain" section below.

**Materialization matters for cost.** The table-materialized marts above
(both ecommerce tables and the two `*_actuals_vs_forecast` tables) are
unpartitioned and unclustered: date filters help latency but do not reduce
bytes scanned. The SmartModel views (monthly and weekly) push predicates down
to their underlying physical tables, so `WHERE metric_id = …` /
`WHERE report_month = …` (or `report_week`) DO reduce work against them.

---

## Table: `ecommerce_transactions_order_level`

Order- and return-grain ecommerce. Source of truth for order-level totals.

| Column | Type | Notes |
|---|---|---|
| `company_id`, `company_name` | STRING | Provenance |
| `source_name`, `source_table` | STRING | Upstream pipeline identifiers |
| `channel` | STRING | Open-ended; varies per customer (Shopify, Amazon, TikTokShop, Drivepoint storefronts, etc.). Discover with `SELECT DISTINCT channel`. |
| `store` | STRING | Store name within a channel |
| `transaction_type` | STRING | `order` \| `return` |
| `order_id`, `order_name` | STRING | Order identifiers |
| `customer_id` | STRING | |
| `segment` | STRING | Customer segment |
| `customer_type` | STRING | `new` \| `returning` |
| `customer_type_model` | STRING | `Month 0` \| `Month 1+` (cohort flag) |
| `days_since_first_purchase` | INT64 | |
| `created_at` | TIMESTAMP | Raw timestamp; cross-channel TZ logic varies — ~24h drift around midnight is possible. |
| `created_date` | DATE | Upstream-truncated with channel-specific TZ logic. Prefer this for daily aggregates. |
| `fulfillment_at` | TIMESTAMP | |
| `fulfillment_date` | DATE | |
| `currency` | STRING | Per-row; can differ across rows for the same customer |
| `tags` | STRING | |
| `order_status` | STRING | |
| `fulfillment_channel` | STRING | |
| `discount_code` | STRING | |
| `app_id`, `app_name` | STRING | Shopify app provenance |
| `payment_gateway` | STRING | |
| `referring_site`, `landing_site` | STRING | |
| `units_sold` | INT64 | |
| `gross_sales` | FLOAT64 | |
| `discounts` | FLOAT64 | Stored as negative |
| `returns` | FLOAT64 | Stored as negative |
| `net_sales` | FLOAT64 | = `gross_sales + discounts + returns` |
| `shipping` | FLOAT64 | Shipping income |
| `taxes` | FLOAT64 | Sales tax collected. A passthrough, not revenue |
| `net_revenue` | FLOAT64 | = `net_sales + shipping`. **Excludes sales tax.** NOT after-fees |
| `net_revenue_plus_taxes_collected` | FLOAT64 | = `net_revenue + taxes`. Only for tying out to Shopify total sales; never use as revenue or a margin base |
| `retail_delivery_fee`, `referral_fee`, `shipping_fee`, `affiliate_ads_commission`, `affiliate_commission`, `affiliate_partner_commission`, `commission_fees`, `fulfillment_fees`, `other_fees` | FLOAT64 | Selling expenses. NULL on channels where they don't apply (e.g. `commission_fees` is Amazon-only; `retail_delivery_fee` and `affiliate_*` are TikTok-only). NULL means "not applicable," not "missing data." Never blanket-`COALESCE(..., 0)` across channels. |
| `total_fees` | FLOAT64 | Sum of the above |
| `adjustments`, `settlement_amount` | FLOAT64 | TikTok-style settlement detail. For TikTok fees, shipping and settlement by month, prefer `ecommerce_tiktok_seller_center_tieout`: it is dated by statement and ties to Seller Center, while this table is dated by order and its `shipping_fee` is a net shipping credit, not a fee (see that table). |
| `city`, `province`, `province_code`, `zip`, `country`, `country_code` | STRING | Shipping geo |
| `company` | STRING | Shipping address company field |

---

## Table: `ecommerce_transactions_line_item_level`

One row per line item × transaction type. Use for product-grain analysis.

Same columns as `ecommerce_transactions_order_level`, **plus**:

| Column | Type | Notes |
|---|---|---|
| `line_item_id` | STRING | |
| `product_id` | STRING | |
| `product_category` | STRING | |
| `product_title`, `product_variant_title` | STRING | |
| `sku`, `asin` | STRING | |
| `unit_price` | FLOAT64 | |
| `transaction_date` | DATE | |
| `transaction_created_at` | TIMESTAMP | |
| `discount_type` | STRING | |
| `customer_type_segment` | STRING | `First-Time` \| `Returning` (richer than `customer_type`) |
| `purchased_order`, `purchase_order_segment` | INT64 / STRING | Purchase-order cohort flags |
| `address1`, `address2` | STRING | **PII** — see warning below |
| `integration` | STRING | |

### PII warning

The line-item table exposes `address1`, `address2`, and `zip`. The
order-level table does not. **Never echo raw addresses in responses or
artifact tables.** Aggregate to city, province, or country for any geo
analysis.

### Critical line-item footgun

On `transaction_type = 'return'` rows, every money column EXCEPT `returns`
is zeroed out. To get returns at line-item grain, **use the `returns`
column** (it's `0`, not NULL, on order rows, so `SUM(returns)` across all
rows works without a `transaction_type` filter). For everything else
(gross sales, discounts, fees), filter `transaction_type = 'order'` or use
the order-level table.

---

## Table: `ecommerce_tiktok_seller_center_tieout`

TikTok Shop money by month, laid out like Seller Center's Financial Summary.
**Use this table, not `ecommerce_transactions_order_level`, for TikTok fees,
settlement/payout and any figure the customer will compare to Seller Center.**
Customers without TikTok Shop v2 have no rows.

**Grain.** One row per `company_id`, `channel`, `store`, `currency`,
`date_basis` and `period_month`. **Always filter `date_basis` to one value or
every figure is counted twice.**

| `date_basis` | `period_month` is | Use for |
|---|---|---|
| `statement_date` | Month of the statement TikTok issued (UTC). | **Default.** Ties to Seller Center and to payouts. |
| `order_created_date` | Month the order was placed, in the store's timezone. | Comparing with other order-dated tables, such as `ecommerce_transactions_order_level`. |

Both bases hold the same statement items, so their lifetime totals are equal.
Only the month a figure falls in differs, because a statement is issued days
after the order.

**Sign convention (TikTok's own).** Fees, refunds and discounts are **negative**.
`shipping_cost` can be either sign (see Shipping). For every row:

```
settlement = net_sales + shipping_cost + total_fees + adjustments
```

**Seller Center P&L, top to bottom:**

| Line | Column(s) | Notes |
|---|---|---|
| Gross Sales | `gross_sales` | Includes cancelled orders TikTok settled. |
| Gross Sales Refund | `gross_sales_refund` | Negative. Includes the reversal of cancelled orders. |
| Seller discount | `seller_discount`, `seller_discount_refund` | Negative / positive. |
| **Net Sales** | `net_sales` | = gross + refund + seller discounts. **Excludes shipping.** |
| Shipping | `shipping_cost` | Net shipping line; sign depends on the seller (see below). |
| **Revenue before fees** | `revenue_before_fees` | = `net_sales + shipping_cost`. **Some customers (DIBS) call this "net sales".** If a customer's number is higher than `net_sales` by about the shipping amount, use this column. |
| Fees | `referral_fee`, `affiliate_commission`, `affiliate_ads_commission`, `affiliate_partner_commission`, `platform_commission`, `refund_administration_fee`, `retail_delivery_fee`, `other_fees` | Negative (positive only when TikTok returns a fee on a refund). Add up to `total_fees`. |
| **Total fees** | `total_fees` | TikTok's `fee_amount`. |
| Adjustments | `adjustments` | See caveat below. |
| **Settlement** | `settlement` | What TikTok pays out for the statements. |

**Shipping.** `shipping_cost` is TikTok's net shipping line. These lines add up
to it, with `other_shipping_cost` taking what TikTok includes but does not
itemize: `customer_paid_shipping_fee` (+), `customer_paid_shipping_fee_refund` (−),
`shipping_fee_subsidy` (+), `return_shipping_fee` (−), `promo_shipping_incentive`,
`shipping_cost_discount`, `refund_shipping_cost_discount`, `fbm_shipping_cost`,
`fbt_shipping_cost`, `fbt_fulfillment_fee` (−), `fbt_fulfillment_fee_reimbursement`,
`shipping_insurance_fee` and `signature_confirmation_fee`. `actual_shipping_fee`
is TikTok's actual shipping cost and is a **memo line, not part of that sum**.
The sign depends on the seller. For a seller that ships itself (DIBS),
`shipping_cost` is usually positive: customers pay shipping and TikTok subsidizes
it. That is TikTok's own sign, not a data error. For a seller on Fulfilled by
TikTok (JoySpring, Lys), it is negative, because it includes the FBT fulfillment
fee. **Never call `shipping_cost` a fee or flip its sign.**
`ecommerce_transactions_order_level.shipping_fee` is the same figure on an
order-date basis.

**Subsidies and tax (reference only; not part of `settlement`).**
`platform_discount`, `platform_discount_refund` and `platform_refund_subsidy` are
money TikTok funds for customers. `sales_tax`, `sales_tax_payment` and
`sales_tax_refund` are tax TikTok collects and remits.

**Other columns.** `cancelled_gross_sales` and `cancelled_gross_sales_refund`
(the cancelled-order share of gross sales), `settled_orders` (distinct orders
with a settled item), `sample_orders` (free samples; filled on
`order_created_date` only, NULL on `statement_date`; they settle at $0).

**Known gaps. Say so when they matter to the answer.**

- **`adjustments` is only the order-linked adjustments, and is $0 for most
  customers.** TikTok's order-linked statement feed has no statement-level
  items such as ad-spend deductions, reimbursements and platform adjustments. A
  payout in Seller Center can therefore differ from `settlement` by those
  amounts (for DIBS, a few hundred dollars in most months and $4.9K in
  March 2026).
- **`other_fees`** is the part of `total_fees` that TikTok does not itemize. It
  is mostly a percentage-of-sales fee: about 0.5% of net sales from late 2025,
  about 4% to 5% from spring 2026 (7% to 8% for Lys since June 2026), higher in
  campaign periods. Every TikTok Shop customer shows the same pattern. It is
  money TikTok deducted and it is inside `settlement`; only its name in Seller
  Center is not available through the API. Report it as "other TikTok fees",
  not as an error, and do not drop it from a fee total.
- `net_sales` is TikTok's net sales amount. It differs from
  `ecommerce_transactions_order_level.net_sales` by a small timing amount,
  because that table uses order totals and this one uses statement items.

**Choosing between tables.**

| Question | Table | Basis |
|---|---|---|
| TikTok fees, settlement, payout, "tie to Seller Center" | `ecommerce_tiktok_seller_center_tieout` | `statement_date` |
| TikTok fees on the same month an order was placed | `ecommerce_tiktok_seller_center_tieout` | `order_created_date` |
| Order, customer, SKU or geo detail for TikTok | `ecommerce_transactions_order_level` / `_line_item_level` | order date |

`ecommerce_transactions_order_level.total_fees` for TikTok equals the tie-out's
`total_fees` less the fees on settled cancelled, sample and replacement orders
(under 0.3% for DIBS), because that table holds only orders in the orders model.
Use the tie-out as canonical for TikTok fee totals.

**Example. TikTok Shop fees and settlement by month for 2026:**

```sql
SELECT period_month,
       net_sales, shipping_cost, revenue_before_fees,
       referral_fee, affiliate_commission, affiliate_ads_commission,
       other_fees, total_fees, adjustments, settlement
FROM `{{env_prefix}}_dwh_mart.ecommerce_tiktok_seller_center_tieout`
WHERE date_basis = 'statement_date'
  AND period_month BETWEEN '2026-01-01' AND '2026-12-01'
ORDER BY period_month
```

(Add `GROUP BY` and `SUM()` when the customer has several stores or channels.)

---

## Table: `smartmodel`

Long-format three-statement financial model + KPIs. All plans, all months.

Grain: one row per `(company_id, plan_id, tab_name, report_month, metric_id)`.
Only `tab_name = 'M - Monthly'` is ingested here. The separate `W - Weekly`
worksheet — when a customer has one — lands in the `smartmodel_wweekly*` views,
not this table (see §"Weekly SmartModel").

| Column | Type | Notes |
|---|---|---|
| `company_id`, `company_name` | STRING | |
| `plan_id` | STRING | Canonical plan identifier — use this in SQL filters, not `plan_name`. |
| `plan_name` | STRING | Display name (e.g. "2025 Base Case"); editable in source, not guaranteed unique. |
| `tab_name` | STRING | Always `'M - Monthly'` in this table (weekly lives in `smartmodel_wweekly*`) |
| `is_from_live_model` | BOOL | **Plan-level**, constant within a plan. Exactly one plan per company is TRUE (the continuously-updated source of truth). |
| `is_actual` | BOOL | **Row-level**, varies by month within a plan. In the live plan, closed months are TRUE and future months are FALSE. In a frozen forecast plan, only months that had already closed at freeze time are TRUE. |
| `report_month` | DATE | First day of month |
| `metric_id` | STRING | Dot-notation path; see metric taxonomy below |
| `metric_name` | STRING | Display name |
| `metric_levels` | ARRAY\<STRING\> | `metric_id` split on `.`. Use `SAFE_OFFSET(i)`. |
| `parent_metric_id`, `parent_metric_name` | STRING | Hierarchy linkage; null if top-level |
| `depth` | INT64 | Visual hierarchy from the sheet |
| `is_leaf` | BOOL | TRUE when no other row in the same (plan, tab, month) claims this as its parent |
| `metric_sort_order` | INT64 | Display ordering within a `(plan_id, tab_name, report_month)`. Stable within a plan, not necessarily comparable across plans. |
| `metric_format` | STRING | `currency` \| `percentage` \| `number` \| **NULL**. NULL exists for rows lacking an upstream cell format. Do not use `= 'currency'` as a hard filter without also accepting NULLs. |
| `metric_value` | FLOAT64 | The value. **Mixes unlike quantities across `metric_id`s — never sum across metrics.** **Sign is metric-dependent and not documented** (`metric_sign` is deferred). Probe `MIN/MAX(metric_value)` for a known closed month before assuming expenses are positive or negative. |
| `metric_sign`, `aggregation_method`, `metric_formula` | STRING | Currently NULL; seed-file mapping planned but not shipped. Do not use. |
| `data_source` | STRING | Provenance |

---

## Table: `smartmodel_actuals`

View over `smartmodel` filtered to `is_from_live_model = TRUE AND is_actual =
TRUE`. Historical actuals only. **Default surface for "how did we actually
do" questions.**

Grain: one row per `(company_id, report_month, metric_id)`.

Same columns as `smartmodel` minus `plan_id`, `plan_name`, `tab_name`,
`is_from_live_model`, `is_actual`.

---

## Table: `smartmodel_actuals_vs_forecast`

Live-plan actuals LEFT JOINed to each forecast plan.

Grain: one row per `(company_id, forecast plan_id, report_month, metric_id)`.

**Row-multiplied by # of forecast plans** — a customer with 5 saved plans
makes this table ~5× the row count of `smartmodel_actuals`. Always filter
by `plan_id` first.

Same columns as `smartmodel_actuals` plus:

| Column | Type | Notes |
|---|---|---|
| `plan_id`, `plan_name` | STRING | Always a forecast plan (never the live plan). Filter by `plan_id`. |
| `plan_data_type` | STRING | `actual` \| `forecast` — the **forecast plan's own** label for that month at freeze time. This does NOT tell you whether the live actuals row exists for that month — use `actual_value IS NOT NULL` for that. |
| `actual_value` | FLOAT64 | From the live plan |
| `forecast_value` | FLOAT64 | From the forecast plan; NULL if the metric/month isn't in that forecast |
| `variance` | FLOAT64 | = `actual_value - forecast_value` |
| `variance_pct` | FLOAT64 | = `SAFE_DIVIDE(variance, forecast_value)`; NULL when forecast = 0 |

---

## Weekly SmartModel (`W - Weekly`)

Some customers maintain a `W - Weekly` worksheet alongside the monthly model.
When they do, it is synced to three views that **mirror the monthly SmartModel
tables one-for-one**, keyed on the week instead of the month:

| Weekly view | Mirrors | Materialization |
|---|---|---|
| `smartmodel_wweekly` | `smartmodel` | view |
| `smartmodel_wweekly_actuals` | `smartmodel_actuals` | view |
| `smartmodel_wweekly_actuals_vs_forecast` | `smartmodel_actuals_vs_forecast` | table |

**Only difference from their monthly counterparts:**

- `report_week` (DATE, the **beginning-of-week / week-starting** date) replaces
  `report_month`. There is no `report_month` column on the weekly views.
- `tab_name` is `'W - Weekly'` (on `smartmodel_wweekly`).

Everything else is identical: same column names, same `is_from_live_model` /
`is_actual` semantics, same `metric_id` taxonomy and footguns, same
`smartmodel_wweekly_actuals` = live-model actual rows, same
`smartmodel_wweekly_actuals_vs_forecast` row-multiplication by forecast plan
(**always filter by `plan_id` first**).

**When to use them:**

- Only for **explicitly week-level or intra-month** questions ("last 8 weeks
  of net sales," "which week did we cross X"). For everything monthly, use the
  monthly tables — they exist for every customer and are the default surface.
- These views **compile for every tenant but return zero rows** when the
  customer has no `W - Weekly` tab. A weekly query coming back empty usually
  means the customer doesn't have the tab, not that the metric is missing —
  fall back to the monthly tables and say so.
- Weekly actuals extend only as far as the customer keeps the weekly tab
  current; anchor with `SELECT MAX(report_week) FROM smartmodel_wweekly_actuals`
  the same way you anchor the monthly grain with `MAX(report_month)`.

```sql
-- Does this customer have weekly SmartModel data?
SELECT COUNT(*) AS weekly_rows,
       MAX(report_week) AS last_week
FROM `{{env_prefix}}_dwh_mart.smartmodel_wweekly_actuals`
```

---

## Metric taxonomy

Every `metric_id` is a dot-notation path. The **first segment** routes the
metric to its financial domain.

### Domain prefixes

| Prefix | Domain |
|---|---|
| `incomeStatement.*` | Income Statement / P&L |
| `balanceSheet.*` | Balance Sheet |
| `cashFlowStatement.*` | Cash Flow Statement (NOT `cashFlow`) |
| `metrics.*` | Business KPIs |

### Footguns (encounter these every session)

1. **`cashFlowStatement`, not `cashFlow`.** Models guess wrong constantly.
2. **Channel separator is inconsistent.** Both forms appear and refer to the
   same channel:
   - dot: `incomeStatement.grossSales.dtcOnline`
   - underscore: `incomeStatement.payroll_retail`,
     `incomeStatement.operatingIncome_marketplace`

   When filtering by channel, prefer
   `WHERE LOWER(metric_id) LIKE '%dtconline%'`. **When summing channel
   leaves, also require `is_leaf = TRUE`** — substring match alone scoops
   up parent rollups and double-counts.
3. **Casing duplicates can carry different values.** Both
   `incomeStatement.depreciation` and `incomeStatement.Depreciation` may
   exist with **disagreeing `metric_value`s** (both survived upstream
   dedup). When you find them, surface both back to the user — never pick
   one silently.
4. **Channel tokens** (`dtcOnline`, `marketplace`, `retail`, `wholesale`) are
   a convention, not a guarantee. Not every metric has a channel level; not
   every customer uses all four.

### Canonical Income Statement rollups (`incomeStatement.*`)

Most customers have these top-level metrics. Channel variants exist as
suffixes where applicable (`.dtcOnline`, `.marketplace`, `.retail`,
`.wholesale`, or underscore-suffix equivalents).

- `incomeStatement.grossSales` — Gross Sales
- `incomeStatement.discounts` — Discounts
- `incomeStatement.returns` — Returns
- `incomeStatement.netSales` — Net Sales
- `incomeStatement.netRevenue` — Net Revenue (net sales plus shipping; excludes sales tax)
- `incomeStatement.costOfGoodsSold` — COGS
- `incomeStatement.grossProfit` — Gross Profit
- `incomeStatement.contributionProfit` — Contribution Profit
- `incomeStatement.contributionProfitAfterMarketing` — Contribution Profit After Marketing
- `incomeStatement.operatingIncome` — Operating Income
- `incomeStatement.EBITDA` — EBITDA
- `incomeStatement.EBIT` — EBIT
- `incomeStatement.depreciation`, `incomeStatement.amortization`
- `incomeStatement.netIncome` — Net Income

Sub-categories that exist under the P&L (rolled up plus per-channel leaves):
variable costs, marketing spend, payroll, other operating expenses,
merchant fees.

### Canonical Balance Sheet metrics (`balanceSheet.*`)

- `balanceSheet.cash`
- `balanceSheet.accountsReceivable`
- `balanceSheet.inventory.*` (incl. `finishedGoodsInWarehouse`,
  `finishedGoodsInTransit`, `workInProgress`)
- `balanceSheet.accountsPayable`
- `balanceSheet.lineOfCredit`
- Fixed-asset categories
- `balanceSheet.totalAssets`
- `balanceSheet.totalLiabilities`
- Equity components: common stock, retained earnings, paid-in capital
- `balanceSheet.totalEquity`

### Canonical Cash Flow metrics (`cashFlowStatement.*`)

- `cashFlowStatement.netCashProvidedByOperatingActivities`
- `cashFlowStatement.netCashProvidedByInvestingActivities`
- `cashFlowStatement.netCashProvidedByFinancingActivities`
- `cashFlowStatement.capitalExpenditures`
- `cashFlowStatement.beginningOfPeriodCash`
- `cashFlowStatement.endOfPeriodCash`
- Change-in-working-capital components

### Canonical Business KPIs (`metrics.*`)

Margins (`metric_format = 'percentage'`):
- `metrics.grossMarginPercent`
- `metrics.contributionMarginPercent`
- `metrics.EBITDAMarginPercent`
- `metrics.netIncomeMarginPercent`
- `metrics.costOfGoodsSoldPercent`

Growth (`metric_format = 'percentage'`):
- `metrics.grossSalesGrowthPercent`
- `metrics.adSpendGrowthPercent`

Working capital (`metric_format = 'number'`, in days):
- `metrics.daysInventoryOutstanding`
- `metrics.daysPayableOutstanding`
- `metrics.daysSalesOutstanding`
- `metrics.cashConversionCycle`

Order / customer KPIs (channel-suffixed where applicable):
- `metrics.averageOrderValue.<channel>`
- `metrics.blendedPaidCAC.<channel>`
- New / returning / first-time / OTP / subscription order counts

**Margin denominators are customer-configurable.** Verify the formula
behind any `metrics.*MarginPercent` by reading a single closed month and
back-solving against candidate numerator / denominator pairs before
recomputing a YTD / QTD margin from underlying components.

### GL-level detail

`metrics.marketingAssumptionsGl_*` and `metrics.opexAssumptionsGl_*` expose
spend broken out by general-ledger account code (e.g. `6000`, `6020`). **The
mapping from GL code to friendly account name is known but not yet shipped
in this warehouse.** Return raw codes in answers and tell the user the
friendly-name mapping isn't yet exposed.

### Anything not listed above

Use discovery queries. The complete `metric_id` inventory varies by customer
configuration; the lists above are the universal subset.

---

## Discovery patterns

```sql
-- Find a metric by friendly-name keyword
SELECT DISTINCT metric_id, metric_name, metric_format
FROM `{{env_prefix}}_dwh_mart.smartmodel_actuals`
WHERE LOWER(metric_name) LIKE '%<keyword>%'
   OR LOWER(metric_id)   LIKE '%<keyword>%'
ORDER BY metric_id
LIMIT 50
```

```sql
-- Inventory of distinct channels (ecommerce)
SELECT DISTINCT channel
FROM `{{env_prefix}}_dwh_mart.ecommerce_transactions_order_level`
ORDER BY channel
```

```sql
-- Inventory of plans with their coverage window
SELECT plan_id,
       ANY_VALUE(plan_name)          AS plan_name,
       ANY_VALUE(is_from_live_model) AS is_live,
       MIN(report_month)             AS first_month,
       MAX(report_month)             AS last_month
FROM `{{env_prefix}}_dwh_mart.smartmodel`
GROUP BY plan_id
ORDER BY is_live DESC, plan_name
```

```sql
-- Currency inventory (ecommerce)
SELECT DISTINCT currency
FROM `{{env_prefix}}_dwh_mart.ecommerce_transactions_order_level`
WHERE currency IS NOT NULL
```

```sql
-- Last booked month for actuals (use to anchor YTD / MTD / QTD)
SELECT MAX(report_month) AS last_booked_month
FROM `{{env_prefix}}_dwh_mart.smartmodel_actuals`
```

---

## Retail domain

A third mart family (alongside ecommerce and SmartModel), present for brands
with a retail data connection (Alloy and/or Muffin). Same dataset,
`{{env_prefix}}_dwh_mart`. Covers point-of-sale sell-through, on-shelf
inventory/distribution, and shipments into the retail channel — the
physical-retail counterpart to the ecommerce tables.

**Only populated for brands with a retail feed.** dbt builds all ten tables for
every tenant, but they are empty for brands with no Alloy/Muffin connection.
Even within a retail brand a table can be empty when that brand lacks that
source's grain (see footgun 2). Probe with a `COUNT(*)` and
`SELECT DISTINCT source_name` before assuming a retail table has data.

### Tables

Three families × {retailer, location} grain × {week, month} period. The weekly
tables are the primary surface.

| Table | Grain | Use for |
|---|---|---|
| `retail_pos_sales_retailer_week` | source × retailer × product × week (Sat week-ending) | Sell-through by retailer/week. Muffin + Alloy. |
| `retail_pos_sales_location_week` | source × retailer × location × product × week | Store-level sell-through. **Muffin only.** |
| `retail_pos_sales_retailer_month` | source × retailer × product × calendar month | Monthly sell-through by retailer. Muffin + Alloy. |
| `retail_pos_sales_location_month` | source × retailer × location × product × month | Store-level monthly sell-through. **Muffin only.** |
| `retail_inventory_snapshot_retailer_week` | source × retailer × product × week | On-hand + distribution/OOS by retailer/week. Muffin + Alloy. |
| `retail_inventory_snapshot_location_week` | source × retailer × location × product × week | Store-level on-hand + in-stock. **Muffin only.** |
| `retail_inventory_snapshot_retailer_month` | source × retailer × product × month | Monthly on-hand + distribution. Muffin + Alloy. |
| `retail_inventory_snapshot_location_month` | source × retailer × location × product × month | Store-level monthly on-hand. **Muffin only.** |
| `retail_shipments_week` | source × shipment_type × ship_from × ship_to × product × week | Shipments into retail (distributor→store + inbound receipts). |
| `retail_shipments_month` | source × shipment_type × ship_from × ship_to × product × month | Monthly shipments. |

Each table's uniqueness key IS its grain — exact column tuples in "Grain keys"
below. `alloy_sales_by_product_and_partner` also lives in this dataset; it is a
legacy Alloy rollup superseded by `retail_pos_sales_retailer_*` — prefer the
retail marts.

### Cost & materialization (differs from the other two domains)

Unlike the ecommerce and SmartModel marts, the **weekly** retail tables ARE
partitioned (by `retail_week_ending_date`, DAY) and clustered (by
`source_name, retailer_id`). So `WHERE retail_week_ending_date >= …` and
`WHERE source_name = …` / `retailer_id = …` genuinely reduce bytes scanned —
use them. The **monthly** tables are not partitioned or clustered; filter for
latency but it will not cut bytes.

### Shared columns (every retail mart)

| Column | Type | Notes |
|---|---|---|
| `company_id`, `company_name` | STRING | Provenance |
| `source_name` | STRING | `muffin` \| `alloy` — the retail feed the row came from. See footgun 1. |
| `source_table`, `data_source` | STRING | Upstream identifiers |
| `source_reporting_grain` | STRING | `day` \| `week` \| `month` — granularity of the source row before rollup |
| `retailer_id`, `retailer_name`, `parent_retailer` | STRING | Retailer / banner. `parent_retailer` groups banners (e.g. all Walmart formats). |
| `reporting_channel` | STRING | Retail reporting channel |
| `product_id`, `retailer_product_id`, `product_name`, `upc`, `gtin_14`, `sku` | STRING | Product identity. `sku` is absent on the location-grain tables. |
| `retail_week_ending_date` *(week)* / `retail_month_end_date` *(month)* | DATE | Period end. Week-ending is always a Saturday; month-end is always `LAST_DAY`. |
| `source_updated_at`, `latest_source_date`, `data_complete_through_date` | TIMESTAMP / DATE | Freshness. Use `data_complete_through_date` — not `MAX(retail_week_ending_date)` — to state "data through". |
| `days_observed` | INT64 | Distinct source dates rolled into this period bucket |
| `nrf_fiscal_year`, `nrf_quarter`, `nrf_period` | INT64 | Conformed NRF 4-5-4 calendar (week and month tables) |
| `calendar_year`, `calendar_month`, `calendar_quarter` | INT64 | Gregorian calendar dims |
| `walmart_*`, `iso_*`, `walmart_week_alignable` | — | **Week tables only.** Walmart (Sat-Fri) and ISO week conformance. Absent on month tables — months do not align to retail-week boundaries. |

Location-grain tables additionally carry store descriptors: `location_id`,
`location_name`, `location_type`, `location_status_source`, `address`, `city`,
`state`, `postal_code`, `country`, `latitude`, `longitude`.

### POS-sales measures (`retail_pos_sales_*`)

Additive sell-through. Retailer grain carries the full set: `units_sold`,
`units_sold_gross`, `pos_scan_units`, `gross_sales`, `net_sales`; regular /
promo / clearance splits (`{regular,promo,clearance}_{units,sales}`); returns
(`returns_units`, `returns_sales`, `returns_cost_dollars`); margin / COGS
(`gross_margin_dollars` + regular/promo/clearance variants, `cogs_net_dollars`,
`cogs_gross_dollars`, `cogs_from_sales_dollars`, and regular/promo/clearance
COGS). All additive within the table's grain.

`forecast_*` columns (`forecast_inbound_ordered_units`,
`forecast_inbound_received_units`, `forecast_sales_units_net`,
`forecast_store_sales_units_net`) are **Alloy-native forecasts** — keep them
segregated, never sum them into the actuals measures.

Location tables carry a thinner measure set (`units_sold`, `pos_scan_units`,
`gross_sales`, `net_sales`, `regular_units`); the promo/clearance/COGS/forecast
splits are retailer-grain only.

### Inventory-snapshot measures (`retail_inventory_snapshot_*`)

Snapshot (point-in-time, **NOT additive over time**). `inventory_as_of_date` is
the day the snapshot was actually picked (≤ the period end).

Retailer grain carries the rich set: `on_hand_units`, `on_hand_dollars`,
`on_hand_cost_dollars`, `regular_on_hand_*`; pipeline `on_order_*`,
`in_transit_*`; distribution / OOS store counts `stores_carrying`,
`stores_in_stock`, `stores_carrying_target`, `stores_in_stock_target`,
`stores_observed`, `stores_oos`, `stores_below_presmin`, `stores_selling`,
`stores_active`; `presentation_units`, `presentation_minimum_units`; and
`source_in_stock_pct`. `days_observed` counts snapshot dates in the period.

Location grain is intentionally thin: `on_hand_units`, `was_in_stock` (BOOL),
`days_observed`, `days_in_stock`.

- **`on_hand_*` and `stores_*` are point-in-time — never SUM across periods.**
  Take the latest, or average deliberately. They ARE additive across products /
  retailers within one period.
- **`source_in_stock_pct` is an Alloy-native ratio for traceability only —
  never SUM or AVG it** across weeks, retailers, or products. Recompute in-stock
  rate as `stores_in_stock / stores_carrying` when you need an aggregate.

### Shipments measures (`retail_shipments_*`)

`shipment_type` splits the table into `distributor_to_store` (Muffin) and
`inbound_received` (Alloy) — different physical flows; filter to one before
analysis. Ship nodes: `ship_from_id`, `ship_to_id` plus `ship_to_*` location
descriptors. Measures (additive): `ordered_units`, `ordered_cases`,
`shipped_units`, `shipped_cases`, `shipped_gross_dollars`, `shipped_net_dollars`,
`received_units`, `received_dollars`, `received_cost_dollars`.

### Retail footguns

1. **`source_name` is `muffin` or `alloy`, and they are different lenses.**
   Muffin = store-level POS / distributor detail (has `location_id`); Alloy =
   retailer-level syndicated data (no store grain) plus forecasts, pipeline, and
   distribution / OOS. A retailer-grain table can hold BOTH sources for the same
   retailer/week — **filter by `source_name` (or aggregate deliberately) so you
   do not double-count sell-through across the two feeds.**
2. **Source × grain coverage.** Location-grain tables are **Muffin-only** (Alloy
   has no store column) and are empty for an Alloy-only brand. Retailer-grain
   tables carry both. `forecast_*`, `stores_*`, `on_order_*`, `in_transit_*`, and
   `source_in_stock_pct` are Alloy-native — NULL / absent on Muffin rows.
3. **`walmart_week_alignable`** is TRUE only for day-sourced (Muffin) rows.
   Alloy weekly rows are Saturday-boundary snapshots that cannot be re-bucketed
   into Walmart Sat-Fri weeks (FALSE). Only roll into Walmart fiscal weeks where
   this flag is TRUE.
4. **Week vs month are separate tables, not a rollup you do yourself.** The month
   tables are calendar-month grouped (Alloy month rows are its native monthly
   feed, NOT re-bucketed from weeks). Query the month table rather than SUMming
   weeks across the muffin/alloy seam.
5. **State "data through" from `data_complete_through_date`**, not the max period
   date — a partially-loaded latest week/month is still present in the table.
6. **Snapshots vs flows.** POS sales and shipments are additive flows; inventory
   is a snapshot — never SUM inventory over time.

### Grain keys (uniqueness tuple per table)

- `retail_pos_sales_retailer_{week,month}`: `source_name, company_id, retailer_id, product_id, retail_{week_ending,month_end}_date`
- `retail_pos_sales_location_{week,month}`: the above **+ `location_id`**
- `retail_inventory_snapshot_retailer_{week,month}`: `source_name, company_id, retailer_id, product_id, retail_{…}_date`
- `retail_inventory_snapshot_location_{week,month}`: the above **+ `location_id`**
- `retail_shipments_{week,month}`: `source_name, company_id, shipment_type, retailer_id, ship_from_id, ship_to_id, product_id, retail_{…}_date`

### Retail discovery patterns

```sql
-- Which retail sources / retailers does this brand have, and how fresh?
SELECT source_name, retailer_id, retailer_name,
       COUNT(*)                        AS rows,
       MAX(data_complete_through_date) AS data_through
FROM `{{env_prefix}}_dwh_mart.retail_pos_sales_retailer_week`
GROUP BY 1, 2, 3
ORDER BY 1, 2
```

```sql
-- Weekly sell-through for one retailer (partition + cluster pruned)
SELECT retail_week_ending_date,
       SUM(units_sold)  AS units,
       SUM(gross_sales) AS gross_sales
FROM `{{env_prefix}}_dwh_mart.retail_pos_sales_retailer_week`
WHERE source_name = 'muffin'                    -- pick one feed; avoid double-counting alloy
  AND retailer_id = '<retailer_id>'
  AND retail_week_ending_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 26 WEEK)
GROUP BY 1
ORDER BY 1
```

```sql
-- Latest on-shelf distribution / OOS by retailer (snapshot — take the latest week)
SELECT retailer_id, retailer_name,
       SUM(stores_carrying) AS stores_carrying,
       SUM(stores_in_stock) AS stores_in_stock,
       SAFE_DIVIDE(SUM(stores_in_stock), SUM(stores_carrying)) AS in_stock_rate
FROM `{{env_prefix}}_dwh_mart.retail_inventory_snapshot_retailer_week`
WHERE source_name = 'alloy'
  AND retail_week_ending_date = (
    SELECT MAX(retail_week_ending_date)
    FROM `{{env_prefix}}_dwh_mart.retail_inventory_snapshot_retailer_week`
    WHERE source_name = 'alloy')
GROUP BY 1, 2
ORDER BY in_stock_rate
```

---

## Inventory domain

Warehouse / 3PL inventory position, present for brands with a Trackstar WMS
connection (ShipHero, ShipBob, Deposco, FBA and other 3PLs) or Cin7 Core.
Same dataset, `{{env_prefix}}_dwh_mart`. This is the brand's **own stock in
its warehouses** — not retail on-shelf inventory (that is
`retail_inventory_snapshot_*`) and not Amazon Vendor (1P) inventory.

**Only populated for brands with an inventory connection.** dbt builds all
three tables for every tenant; they are empty otherwise. Probe with
`SELECT source_name, connection_key, wms_name, COUNT(*) … GROUP BY 1, 2, 3`
on the latest table before assuming data exists.

### Tables

| Table | Grain | Use for |
|---|---|---|
| `inventory_position_sku_warehouse_latest` | connection × inventory item × warehouse (the connection's latest snapshot day) | Default for "what do we have on hand / sellable / committed, by SKU and warehouse". |
| `inventory_position_sku_warehouse_day` | connection × inventory item × warehouse × `snapshot_date` | Position history and day-over-day change. Partitioned by `snapshot_date`, clustered by `source_name, connection_key, warehouse_id` — filter on them. |
| `inventory_source_freshness` | one row per connection | Is the feed current? Last extract per Trackstar stream, `hours_since_inventory_extract`, how many snapshot days exist. Includes configured connections whose data never landed. |

History starts the day the snapshot shipped (plus whatever raw history the
connection already held). Days before that cannot be backfilled — say so when
asked for older positions.

### Key columns

| Column | Notes |
|---|---|
| `company_id` | Provenance |
| `source_name` | `trackstar` \| `cin7core` |
| `connection_key` | One inventory connection. A brand can have several (e.g. a 3PL plus FBA). |
| `wms_name` | Readable WMS name (e.g. `ShipHero`), `Cin7 Core` for Cin7 rows. **Can be NULL** when the connection config has no name yet — fall back to `channel_store_name`. |
| `channel_store_name` | Free-text store label from the connection config. |
| `warehouse_id`, `warehouse_name`, `warehouse_code` | Warehouse. `warehouse_id = 'unassigned'` (with `has_warehouse_breakdown = FALSE`) means the WMS sent only item-level totals. For Cin7 Core, `warehouse_id` and `warehouse_name` are the location name. |
| `brand_id`, `brand_name` | Trackstar warehouse customer — the brand on a shared 3PL account. NULL when the WMS does not send it. |
| `inventory_item_id` | **The key.** Trackstar inventory item id or Cin7 product id. |
| `sku`, `product_name`, `is_active` | As the WMS reports them. `sku` is an attribute, not unique: the same sku can appear on several connections and warehouses. |
| `snapshot_date` | UTC date of the extract. |
| `data_complete_through_date` *(day table)* | The connection's latest `snapshot_date`. State "data through" from it. |
| `last_synced_at`, `days_since_sync` *(latest table)* | When the connection last extracted, and how many days old its latest snapshot is. |

### Quantity measures

| Column | Meaning | Sources |
|---|---|---|
| `on_hand_quantity` | Total units in the warehouse | both |
| `sellable_quantity` | Available to sales channels (Cin7 `Available`) | both |
| `committed_quantity` | Already assigned to orders (Cin7 `Allocated`) | both |
| `fulfillable_quantity` | Can be picked and shipped | Trackstar |
| `awaiting_quantity` | Expected to arrive (inbound) | Trackstar |
| `unfulfillable_quantity` | Damaged, quarantined, etc. | Trackstar |
| `unsellable_quantity` | Held back from channels (reserved); Trackstar marks it deprecated | Trackstar |
| `on_order_quantity`, `in_transit_quantity` | Open PO / in transit | Cin7 Core |
| `wms_unit_cost` | Unit cost as the source sends it (Trackstar `unit_cost`, Cin7 `AverageCost`) | both, where sent |

`warehouse_metrics_json` keeps the raw Trackstar per-warehouse object, in case
a WMS sends a key beyond those listed.

### Inventory footguns

1. **Snapshot, not flow — never SUM quantities across days.** Quantities add
   up across items and warehouses within one `snapshot_date`. For "now", use
   the latest table; for history, pick a day (or average deliberately).
2. **NULL is not zero.** A NULL quantity means that WMS does not send the
   metric. Do not `COALESCE(…, 0)` it into a total, and say which metrics a
   connection lacks. 0 means the WMS reported zero.
3. **One source per warehouse; don't double-count connections.** Each
   connection reports its own warehouses. The same sku on two connections
   (3PL + FBA, Deposco + FBA) is stock in two places — sum it only when the
   question is total units across locations, and break it out by
   `connection_key` / `warehouse_name` otherwise.
4. **Check freshness before calling it current.** A stale connection keeps its
   last day in the latest table. Report `snapshot_date` / `days_since_sync`
   with every position answer, and flag connections with
   `days_since_sync > 1` or a large `hours_since_inventory_extract`.
5. **`wms_unit_cost` is not a valuation.** It is the WMS's own cost field,
   often blank and not reconciled with Shopify cost or COGS. Do not present
   `on_hand_quantity × wms_unit_cost` as inventory value without that caveat.
6. **No demand or inbound PO lines here yet.** Weeks of cover, stock-out
   dates and reorder points need shipped units and open POs, which these
   tables do not carry.

### Grain keys (uniqueness tuple per table)

- `inventory_position_sku_warehouse_day`: `connection_key, inventory_item_id, warehouse_id, snapshot_date`
- `inventory_position_sku_warehouse_latest`: `connection_key, inventory_item_id, warehouse_id`
- `inventory_source_freshness`: `connection_key`

### Inventory discovery patterns

```sql
-- Which inventory connections exist, and how fresh are they?
SELECT source_name, connection_key, wms_name, channel_store_name,
       connection_status, inventory_last_extracted_at,
       hours_since_inventory_extract, last_snapshot_date, snapshot_day_count
FROM `{{env_prefix}}_dwh_mart.inventory_source_freshness`
ORDER BY hours_since_inventory_extract DESC
```

```sql
-- Which metrics does each connection actually send? (NULL = not sent)
SELECT connection_key, wms_name,
       COUNT(*)                     AS rows,
       COUNT(on_hand_quantity)      AS has_on_hand,
       COUNT(sellable_quantity)     AS has_sellable,
       COUNT(committed_quantity)    AS has_committed,
       COUNT(fulfillable_quantity)  AS has_fulfillable,
       COUNT(awaiting_quantity)     AS has_awaiting,
       COUNT(wms_unit_cost)         AS has_unit_cost,
       COUNT(brand_id)              AS has_brand
FROM `{{env_prefix}}_dwh_mart.inventory_position_sku_warehouse_latest`
GROUP BY 1, 2
```

---

## Financials domain

A fourth mart family exposing ERP general-ledger data and QuickBooks
sub-ledger detail. Same dataset, `{{env_prefix}}_dwh_mart`. All fourteen
tables exist for every tenant. The five GL tables are populated for any
customer with a financial data connection (QuickBooks, NetSuite, Xero). The
nine QuickBooks-specific tables are **empty (but queryable) for non-QB
customers**.

### GL tables (always populated)

Five tables built from the Drivepoint financial mapping pipeline.

| Table | Grain | Use for |
|---|---|---|
| `financials_general_ledger` | (company, account, class, dimension1, period) | Full GL with Drivepoint v2 mapping fields. Every GL line carries its category, sign adjustment, and mapping status. |
| `financials_income_statement` | (company, account, class, dimension1, period) | P&L only. Pre-filtered to `financial_statement = 'income_statement'`. Primary value: `period_net_change`. |
| `financials_balance_sheet` | (company, account, class, dimension1, period) | Balance sheet only. Pre-filtered to `financial_statement = 'balance_sheet'`. Primary value: `period_ending_balance`. |
| `financials_chart_of_accounts` | (company, account) | Account dimension. No period axis. Use for lookups, hierarchy navigation, filtering. |
| `financials_mapping_coverage` | (company, financial_statement) | Mapping audit. Account-count coverage and value-weighted coverage rates (0 to 1). |

### QuickBooks sub-ledger tables (QB customers only)

Eleven tables sourced from QuickBooks via Airbyte. Deduplicated to the latest
extract per entity ID.

| Table | Grain | Use for |
|---|---|---|
| `financials_invoices` | 1 row per invoice | AR invoice headers with aging (is_open, days_past_due). |
| `financials_invoice_lines` | (invoice, line) | Invoice line items (bundle components, discounts) with account, account_number_family, and is_revenue_line flag. |
| `financials_credit_memos` | 1 row per credit memo | AR credit memo headers (trade spend, distributor deductions, returns) with remaining credit. |
| `financials_credit_memo_lines` | (credit memo, line) | Credit memo line items, built with the same rules as invoice lines. |
| `financials_bills` | 1 row per bill | AP bills with vendor name and aging. |
| `financials_bill_payments` | 1 row per bill payment | AP payments to vendors with pay type and the paying bank or card account. |
| `financials_bill_payment_lines` | (bill payment, applied transaction) | What each vendor payment applies (Bill, VendorCredit, and others), with `bill_id` set for Bills. |
| `financials_vendor_credits` | 1 row per vendor credit | AP vendor credit headers (supplier credits) with balance and `is_open`. |
| `financials_vendor_credit_lines` | (vendor credit, line) | Vendor credit line items with description and expense account. |
| `financials_payments` | 1 row per payment | Payment records with customer and method. |
| `financials_purchases` | 1 row per purchase | Purchase transactions with vendor name, payment_type. |
| `financials_journal_entries` | 1 row per journal entry | Manual journal entries with nested line_items JSON. |
| `financials_vendors` | 1 row per vendor | Vendor master with name, balance, 1099 status. |
| `financials_items` | 1 row per item | Item/product master with income/expense/asset account links. |
| `financials_transactions` | 1 row per transaction line | Transaction-level drill-down joined to Drivepoint mappings. |

### Table: `financials_general_ledger`

The core financials table. LEFT JOINs the canonical GL to the v2 financial
mapping output so every GL line carries its Drivepoint category, sign
adjustment, and mapping status.

| Column | Type | Notes |
|---|---|---|
| `company_id`, `company_name` | STRING | Provenance |
| `account_id` | STRING | GL account identifier from the ERP |
| `account_name` | STRING | GL account name |
| `account_number` | STRING | GL account number |
| `full_account_name` | STRING | Full account name including parent path |
| `fully_qualified_name` | STRING | Fully qualified account name from the ERP |
| `parent_account_name` | STRING | Immediate parent account name |
| `category_account_name` | STRING | Category-level parent |
| `grand_parent_account_name` | STRING | Top-level parent |
| `account_class` | STRING | Asset, Liability, Equity, Revenue, or Expense |
| `account_type` | STRING | Type within class (e.g., Cost of Goods Sold, Other Current Asset) |
| `account_sub_type` | STRING | Sub-type |
| `account_transaction_type` | STRING | Credit or Debit |
| `financial_statement` | STRING | `income_statement` \| `balance_sheet` |
| `is_sub_account` | BOOL | Whether this is a sub-account |
| `period_first_day`, `period_last_day` | DATE | Accounting period boundaries |
| `period_net_change` | FLOAT64 | Net change during the period (raw ERP sign) |
| `period_beginning_balance` | FLOAT64 | Balance at period open |
| `period_ending_balance` | FLOAT64 | Balance at period close |
| `class` | STRING | QuickBooks class or NetSuite classification |
| `dimension1`, `dimension2`, `dimension3` | STRING | Custom dimensions (department, location, etc.) |
| `currency` | STRING | Transaction currency |
| `channel`, `vertical`, `stores` | STRING | Tags if present |
| `drivepoint_category_id` | STRING | Drivepoint v2 category ID. NULL if unmapped. |
| `drivepoint_category_name` | STRING | Human-readable Drivepoint category name. NULL if unmapped. |
| `drivepoint_type` | STRING | Category type (e.g., revenue, cogs, opex). NULL if unmapped. |
| `drivepoint_statement_type` | STRING | `income_statement` \| `balance_sheet`. NULL if unmapped. |
| `sign_convention` | STRING | `Revenue`, `Expense`, or `BalanceSheet`. NULL if unmapped. |
| `is_mapped` | BOOL | Whether this GL line has a Drivepoint v2 mapping |

### Table: `financials_income_statement`

Filtered subset of `financials_general_ledger` where
`financial_statement = 'income_statement'`. Same columns except
`financial_statement`, `account_transaction_type`, `is_sub_account`,
`period_beginning_balance`, `period_ending_balance` are dropped. Primary
value column is `period_net_change`.

### Table: `financials_balance_sheet`

Filtered subset of `financials_general_ledger` where
`financial_statement = 'balance_sheet'`. Same column set as
`financials_income_statement`. Primary value columns are
`period_ending_balance` and `period_beginning_balance` (both present here);
`period_net_change` is also available.

### Table: `financials_chart_of_accounts`

Account dimension table. One row per (company, account). No period axis.
Picks the latest period's metadata via `ROW_NUMBER() OVER (PARTITION BY
company_id, account_id ORDER BY period_last_day DESC)`.

Same account-descriptor columns as the general ledger (`account_id`,
`account_name`, `account_number`, `full_account_name`,
`fully_qualified_name`, `parent_account_name`, `category_account_name`,
`grand_parent_account_name`, `account_class`, `account_type`,
`account_sub_type`, `account_transaction_type`, `financial_statement`,
`is_sub_account`, `currency`).

### Table: `financials_mapping_coverage`

Mapping audit aggregated by company and financial statement.

| Column | Type | Notes |
|---|---|---|
| `company_id`, `company_name` | STRING | Provenance |
| `financial_statement` | STRING | `income_statement` \| `balance_sheet` |
| `total_account_periods`, `mapped_account_periods`, `unmapped_account_periods` | INT64 | Account-period counts |
| `mapping_coverage_rate` | FLOAT64 | Fraction of account-periods mapped (0 to 1) |
| `total_accounts`, `mapped_accounts`, `unmapped_accounts` | INT64 | Distinct account counts |
| `total_absolute_value`, `mapped_absolute_value`, `unmapped_absolute_value` | FLOAT64 | Value-weighted amounts |
| `value_coverage_rate` | FLOAT64 | Fraction of absolute value covered by mapped accounts (0 to 1). More meaningful than account count for assessing completeness. |

### Table: `financials_invoices`

QuickBooks AR invoice headers with computed aging fields.

| Column | Type | Notes |
|---|---|---|
| `invoice_id` | STRING | QuickBooks invoice ID |
| `transaction_date`, `due_date` | DATE | Invoice and due dates |
| `total_amount`, `balance`, `deposit` | FLOAT64 | Amounts |
| `doc_number` | STRING | Invoice document number |
| `customer_id`, `customer_name` | STRING | Customer |
| `currency` | STRING | Invoice currency |
| `exchange_rate` | FLOAT64 | FX rate |
| `home_total_amount` | FLOAT64 | Amount in home currency |
| `sales_term_id`, `sales_term_name` | STRING | Payment terms |
| `email_status`, `print_status` | STRING | Send status |
| `memo` | STRING | Private note |
| `is_open` | BOOL | TRUE when balance > 0 |
| `days_past_due` | INT64 | Days past due. NULL if not overdue or fully paid. |

### Table: `financials_invoice_lines`

Invoice line items. Explodes each invoice's Line JSON into one row per
economic line (sales items, discounts, allowances, bundle components).
SubTotal lines are excluded, so line amounts foot to the invoice total before
sales tax (tax sits on the header). A bundle is replaced by its component
items when they carry the same dollars, so a bundle is never counted twice.
`SUM(amount) WHERE is_revenue_line` is net revenue.

| Column | Type | Notes |
|---|---|---|
| `invoice_id` | STRING | Joins to `financials_invoices` |
| `doc_number` | STRING | Invoice document number |
| `transaction_date` | DATE | Invoice date |
| `customer_id`, `customer_name` | STRING | Customer (denormalized from header) |
| `currency` | STRING | Invoice currency |
| `line_id` | STRING | Line ID within the invoice |
| `line_num` | INT64 | Line sequence |
| `detail_type` | STRING | e.g. SalesItemLineDetail, DiscountLineDetail, GroupLineDetail, DescriptionOnly |
| `item_id`, `item_name` | STRING | Product/item |
| `account_id`, `account_name` | STRING | GL account the line posts to (colon-separated hierarchy). A discount line carries its discount account. Joins to `financials_chart_of_accounts` on `account_id`. |
| `tax_code` | STRING | e.g. TAX, NON |
| `quantity` | FLOAT64 | Units vary by item (cases vs eaches). For a bundle component, the extended quantity. |
| `unit_price` | FLOAT64 | Line unit price. Not scaled by bundle quantity. |
| `amount` | FLOAT64 | Line amount. Negative on a discount line. |
| `account_number` | STRING | Parsed from the leading alphanumeric prefix of `account_name` (e.g. `41310N`) |
| `account_number_family` | STRING | First digit of `account_number`. Groups into families: 4 = revenue, 5 = COGS, 6-9 = expenses, 1-3 = balance sheet. |
| `is_revenue_line` | BOOL | TRUE when the line's account is Income-type in `financials_chart_of_accounts` (`account_type = 'Income'`): sales plus contra revenue such as discounts, trade spend and returns. Other Income (interest, misc.) is excluded. Does not depend on account numbers. |
| `bundle_item_id`, `bundle_item_name` | STRING | Bundle (group) item, for a bundle component or a bundle that could not be split |
| `bundle_quantity` | FLOAT64 | Bundles on the line. NULL when the line is not part of a bundle. |
| `is_bundle_component` | BOOL | TRUE when the row is a component expanded from a bundle |

### Table: `financials_credit_memos`

QuickBooks AR credit memo headers. Credit memos carry trade spend,
distributor deductions, and returns. Line detail is in
`financials_credit_memo_lines`.

| Column | Type | Notes |
|---|---|---|
| `credit_memo_id` | STRING | QuickBooks credit memo ID |
| `transaction_date` | DATE | Credit memo date |
| `doc_number` | STRING | Credit memo document number |
| `customer_id`, `customer_name` | STRING | Customer credited |
| `currency` | STRING | Credit memo currency |
| `exchange_rate` | FLOAT64 | FX rate |
| `total_amount`, `home_total_amount` | FLOAT64 | Credit total, positive as booked |
| `remaining_credit` | FLOAT64 | Credit not yet applied to an invoice or refunded |
| `is_open` | BOOL | TRUE when `remaining_credit` > 0 |
| `customer_memo` | STRING | Message shown to the customer |
| `memo` | STRING | Private note |

### Table: `financials_credit_memo_lines`

Credit memo line items, built with the same rules as
`financials_invoice_lines` (bundle components, negative discount lines,
SubTotal lines excluded) and the same columns, with `credit_memo_id` in
place of `invoice_id`. Amounts are **positive as booked**: a credit
reduces revenue, so subtract `SUM(amount) WHERE is_revenue_line` from
invoice revenue to get revenue net of credits. Lines can also post to
non-revenue accounts such as a trade-spend clearing account, which
`is_revenue_line` correctly leaves out.

### Table: `financials_bills`

QuickBooks AP bills with vendor name and computed aging fields.

| Column | Type | Notes |
|---|---|---|
| `bill_id` | STRING | QuickBooks bill ID |
| `transaction_date`, `due_date` | DATE | Bill and due dates |
| `total_amount`, `balance` | FLOAT64 | Amounts |
| `doc_number` | STRING | Bill document number |
| `vendor_id`, `vendor_name`, `vendor_company_name` | STRING | Vendor (name resolved via vendor master) |
| `ap_account_id`, `ap_account_name` | STRING | AP posting account |
| `department_id`, `department_name` | STRING | Department |
| `sales_term_id`, `sales_term_name` | STRING | Payment terms |
| `currency` | STRING | Bill currency |
| `exchange_rate` | FLOAT64 | FX rate |
| `memo` | STRING | Private note |
| `is_open` | BOOL | TRUE when balance > 0 |
| `days_past_due` | INT64 | Days past due. NULL if not overdue or fully paid. |

### Table: `financials_bill_payments`

QuickBooks AP bill payments to vendors. Applied bills and credits are in
`financials_bill_payment_lines`.

| Column | Type | Notes |
|---|---|---|
| `bill_payment_id` | STRING | QuickBooks bill payment ID |
| `transaction_date` | DATE | Payment date |
| `doc_number` | STRING | Check or reference number |
| `vendor_id`, `vendor_name`, `vendor_company_name` | STRING | Vendor (name resolved via vendor master) |
| `total_amount` | FLOAT64 | Payment total, positive as booked |
| `pay_type` | STRING | `Check` or `CreditCard` |
| `payment_account_id`, `payment_account_name` | STRING | Bank account (Check) or credit card (CreditCard) the payment came from. NULL for zero-total checks with no bank account. |
| `ap_account_id`, `ap_account_name` | STRING | AP posting account |
| `department_id`, `department_name` | STRING | Department |
| `currency` | STRING | Payment currency |
| `exchange_rate` | FLOAT64 | FX rate |
| `memo` | STRING | Private note |

### Table: `financials_bill_payment_lines`

One row per transaction a bill payment applies. Payment header fields
(date, vendor, pay type, payment account, total) are repeated on each line.

| Column | Type | Notes |
|---|---|---|
| `bill_payment_id` | STRING | Joins to `financials_bill_payments` |
| `transaction_date`, `vendor_id`, `vendor_name` | DATE, STRING, STRING | Copied from the payment header |
| `pay_type`, `payment_account_id`, `payment_account_name` | STRING | Copied from the payment header |
| `currency` | STRING | Payment currency |
| `line_num` | INT64 | Position of the line within the payment, starting at 1 |
| `linked_txn_id` | STRING | ID of the transaction the line applies |
| `linked_txn_type` | STRING | `Bill`, `VendorCredit`, `Deposit`, `Purchase`, or `JournalEntry` |
| `bill_id` | STRING | Set only when `linked_txn_type = 'Bill'`. Joins to `financials_bills`. |
| `amount` | FLOAT64 | Amount applied, positive as booked |

### Table: `financials_vendor_credits`

QuickBooks AP vendor credits, such as supplier credits for lost product or
damage. Line detail is in `financials_vendor_credit_lines`.

| Column | Type | Notes |
|---|---|---|
| `vendor_credit_id` | STRING | QuickBooks vendor credit ID |
| `transaction_date` | DATE | Credit date |
| `doc_number` | STRING | Document number |
| `vendor_id`, `vendor_name`, `vendor_company_name` | STRING | Vendor (name resolved via vendor master) |
| `total_amount` | FLOAT64 | Credit total, positive as booked |
| `balance` | FLOAT64 | Credit not yet applied to a bill or refunded |
| `is_open` | BOOL | TRUE when `balance` > 0 |
| `ap_account_id`, `ap_account_name` | STRING | AP posting account |
| `department_id`, `department_name` | STRING | Department |
| `currency` | STRING | Credit currency |
| `exchange_rate` | FLOAT64 | FX rate |
| `memo` | STRING | Private note |

### Table: `financials_vendor_credit_lines`

Vendor credit line items, built with the same rules as `financials_bill_lines`
(SubTotal lines excluded) and the same columns, with `vendor_credit_id` in place
of `bill_id`. Amounts are **positive as booked** and foot to the credit total.

### Table: `financials_payments`

QuickBooks payment records.

| Column | Type | Notes |
|---|---|---|
| `payment_id` | STRING | QuickBooks payment ID |
| `transaction_date` | DATE | Payment date |
| `total_amount`, `unapplied_amount` | FLOAT64 | Amount and unapplied portion |
| `payment_ref_number` | STRING | Reference/check number |
| `customer_id`, `customer_name` | STRING | Customer |
| `payment_method_id`, `payment_method_name` | STRING | Method (e.g. Check, ACH, Credit Card) |
| `ar_account_id`, `ar_account_name` | STRING | AR account |
| `deposit_account_id`, `deposit_account_name` | STRING | Deposit-to account |
| `currency` | STRING | Payment currency |
| `exchange_rate` | FLOAT64 | FX rate |
| `memo` | STRING | Memo |

### Table: `financials_purchases`

QuickBooks purchase transactions with vendor name.

| Column | Type | Notes |
|---|---|---|
| `purchase_id` | STRING | QuickBooks purchase ID |
| `transaction_date` | DATE | Transaction date |
| `total_amount` | FLOAT64 | Amount |
| `doc_number` | STRING | Reference number |
| `payment_type` | STRING | Cash, Check, or CreditCard |
| `is_credit` | BOOL | TRUE if this is a credit transaction |
| `entity_id`, `entity_name` | STRING | Vendor/payee (name resolved via vendor master when entity_type = Vendor) |
| `entity_type` | STRING | Vendor, Employee, or Customer |
| `account_id`, `account_name` | STRING | GL account |
| `currency` | STRING | Transaction currency |
| `exchange_rate` | FLOAT64 | FX rate |
| `memo` | STRING | Memo |

### Table: `financials_journal_entries`

QuickBooks manual journal entries.

| Column | Type | Notes |
|---|---|---|
| `journal_entry_id` | STRING | QuickBooks journal entry ID |
| `transaction_date` | DATE | Entry date |
| `doc_number` | STRING | Document number |
| `is_adjustment` | BOOL | Whether this is an adjustment entry |
| `currency` | STRING | Entry currency |
| `exchange_rate` | FLOAT64 | FX rate |
| `memo` | STRING | Memo |
| `line_items` | JSON | Nested array of debit/credit lines. Parse with `JSON_EXTRACT_ARRAY`. |

### Table: `financials_vendors`

QuickBooks vendor master.

| Column | Type | Notes |
|---|---|---|
| `vendor_id` | STRING | QuickBooks vendor ID |
| `display_name` | STRING | Display name |
| `company_name` | STRING | Company name |
| `given_name`, `family_name` | STRING | Contact name |
| `print_on_check_name` | STRING | Check print name |
| `is_active` | BOOL | Active status |
| `balance` | FLOAT64 | Outstanding balance |
| `is_1099` | BOOL | 1099 contractor flag |
| `account_number` | STRING | Vendor account number |
| `tax_identifier` | STRING | Tax ID |
| `currency` | STRING | Default currency |
| `email`, `phone` | STRING | Contact info |

### Table: `financials_items`

QuickBooks item/product master.

| Column | Type | Notes |
|---|---|---|
| `item_id` | STRING | QuickBooks item ID |
| `item_name` | STRING | Item name |
| `fully_qualified_name` | STRING | Full hierarchy name |
| `item_type` | STRING | Service, Inventory, NonInventory, Group, Category, Bundle, Fixed Asset |
| `is_active` | BOOL | Active status |
| `unit_price` | FLOAT64 | Sales price |
| `purchase_cost` | FLOAT64 | Purchase cost |
| `description`, `purchase_description` | STRING | Sales / purchase descriptions |
| `is_taxable` | BOOL | Taxable flag |
| `tracks_quantity` | BOOL | Whether inventory is tracked |
| `quantity_on_hand` | FLOAT64 | Current inventory on hand |
| `inventory_start_date` | DATE | When inventory tracking started |
| `income_account_id`, `income_account_name` | STRING | Revenue posting account |
| `expense_account_id`, `expense_account_name` | STRING | Expense posting account |
| `asset_account_id`, `asset_account_name` | STRING | Inventory asset account |

### Table: `financials_transactions`

Transaction-level drill-down for QuickBooks customers. Joins raw transactions
to Drivepoint mappings so each line carries its category and mapping status.

| Column | Type | Notes |
|---|---|---|
| `account_name`, `account_id` | STRING | GL account |
| `amount` | FLOAT64 | Transaction amount (raw ERP sign) |
| `transaction_date` | DATE | Transaction date |
| `entity_name`, `entity_id` | STRING | Vendor, customer, or employee |
| `transaction_type` | STRING | Invoice, Bill, Journal Entry, etc. |
| `transaction_type_id` | STRING | QB type code |
| `memo` | STRING | Transaction memo |
| `split_account`, `split_account_id` | STRING | Contra/split account |
| `department`, `department_id` | STRING | Department |
| `doc_number` | STRING | Document number |
| `is_posting` | BOOL | Whether the transaction posts to the GL |
| `currency` | STRING | Transaction currency |
| `period_start`, `period_end` | DATE | Period boundaries used for mapping join |
| `company_id` | STRING | From the mapping join. NULL if unmapped. |
| `drivepoint_category_id`, `drivepoint_category_name` | STRING | Drivepoint category. NULL if unmapped. |
| `drivepoint_type`, `drivepoint_statement_type` | STRING | Category metadata. NULL if unmapped. |
| `sign_convention` | STRING | Revenue, Expense, or BalanceSheet. NULL if unmapped. |
| `is_mapped` | BOOL | Whether this transaction's account has a Drivepoint mapping |

### Financials grain keys (uniqueness tuple per table)

- `financials_general_ledger`: `company_id, account_id, class, dimension1, period_last_day`
- `financials_income_statement`: `company_id, account_id, class, dimension1, period_last_day`
- `financials_balance_sheet`: `company_id, account_id, class, dimension1, period_last_day`
- `financials_chart_of_accounts`: `company_id, account_id`
- `financials_mapping_coverage`: `company_id, financial_statement`
- `financials_invoices`: `invoice_id`
- `financials_invoice_lines`: `invoice_id, line_id`
- `financials_credit_memos`: `credit_memo_id`
- `financials_credit_memo_lines`: `credit_memo_id, line_id`
- `financials_bills`: `bill_id`
- `financials_bill_payments`: `bill_payment_id`
- `financials_bill_payment_lines`: `bill_payment_id, line_num`
- `financials_vendor_credits`: `vendor_credit_id`
- `financials_vendor_credit_lines`: `vendor_credit_id, line_id`
- `financials_payments`: `payment_id`
- `financials_purchases`: `purchase_id`
- `financials_journal_entries`: `journal_entry_id`
- `financials_vendors`: `vendor_id`
- `financials_items`: `item_id`
- `financials_transactions`: no single unique key (transaction lines can repeat across splits)

### Financials footguns

1. **QB tables are empty stubs for non-QB customers.** The tables exist for
   every tenant (no runtime errors), but return zero rows for NetSuite, Xero,
   etc. Probe with a `COUNT(*)` before building analysis on them. The GL tables
   (`financials_general_ledger` through `financials_mapping_coverage`) are
   always populated.
2. **`class` and `dimension1` can be empty strings, not NULL.** The GL grain
   includes these columns, so two rows for the same account/period with
   different class values are distinct. Use `COALESCE(class, '')` or filter
   with `class = ''` when looking for unclassified entries.
3. **`period_net_change` sign follows the ERP.** Revenue accounts typically
   carry negative net change (credit normal); expenses are positive (debit
   normal). Use `sign_convention` from the Drivepoint mapping to normalize:
   Revenue lines should be flipped; Expense and BalanceSheet lines keep their
   raw sign.
4. **`is_mapped` is the mapping-quality signal.** Unmapped GL lines
   (`is_mapped = FALSE`) have NULL for all `drivepoint_*` columns. Use
   `financials_mapping_coverage` to assess how complete the mapping is before
   building Drivepoint-category rollups.
5. **Invoice line `quantity` units vary.** Cases vs eaches depends on the item
   configuration. Do not sum quantities across items without normalizing.
6. **`account_number_family` on invoice lines is a single character.** Use it
   for broad classification (4 = revenue, 5 = COGS), not exact account
   matching. It is NULL when the chart of accounts has no account numbers;
   use `is_revenue_line` (account type) for revenue instead.
7. **Credit memo amounts are positive.** Subtract them from invoice revenue;
   do not add them. Invoice discount lines are already negative.
8. **Bill payment line amounts are positive and can apply any transaction
   type.** Bill lines minus vendor credit lines equal the payment total for
   almost every payment. A few zero-total or journal-entry payments do not
   foot, so filter on `linked_txn_type` rather than assuming every line is a
   bill. Use `bill_id` to join to `financials_bills`.

### Financials discovery patterns

```sql
-- Does this customer have financials data? Check GL row count and date range.
SELECT company_id,
       company_name,
       COUNT(*)            AS gl_rows,
       MIN(period_last_day) AS earliest_period,
       MAX(period_last_day) AS latest_period,
       COUNTIF(is_mapped)   AS mapped_rows,
       COUNTIF(NOT is_mapped) AS unmapped_rows
FROM `{{env_prefix}}_dwh_mart.financials_general_ledger`
GROUP BY 1, 2
```

```sql
-- Does this customer have QuickBooks sub-ledger data?
SELECT
  (SELECT COUNT(*) FROM `{{env_prefix}}_dwh_mart.financials_invoices`) AS invoices,
  (SELECT COUNT(*) FROM `{{env_prefix}}_dwh_mart.financials_bills`) AS bills,
  (SELECT COUNT(*) FROM `{{env_prefix}}_dwh_mart.financials_payments`) AS payments,
  (SELECT COUNT(*) FROM `{{env_prefix}}_dwh_mart.financials_vendors`) AS vendors,
  (SELECT COUNT(*) FROM `{{env_prefix}}_dwh_mart.financials_items`) AS items,
  (SELECT COUNT(*) FROM `{{env_prefix}}_dwh_mart.financials_transactions`) AS transactions
```

```sql
-- Mapping coverage summary
SELECT company_name,
       financial_statement,
       mapped_accounts,
       total_accounts,
       ROUND(mapping_coverage_rate, 3)  AS acct_coverage,
       ROUND(value_coverage_rate, 3)    AS value_coverage
FROM `{{env_prefix}}_dwh_mart.financials_mapping_coverage`
ORDER BY company_name, financial_statement
```

```sql
-- Income statement by Drivepoint category for a given period
SELECT drivepoint_category_name,
       drivepoint_type,
       SUM(period_net_change) AS net_change
FROM `{{env_prefix}}_dwh_mart.financials_income_statement`
WHERE is_mapped
  AND period_last_day = '2025-12-31'
GROUP BY 1, 2
ORDER BY drivepoint_type, drivepoint_category_name
```

```sql
-- Open AR invoices with aging
SELECT invoice_id, doc_number, customer_name,
       transaction_date, due_date, total_amount, balance, days_past_due
FROM `{{env_prefix}}_dwh_mart.financials_invoices`
WHERE is_open
ORDER BY days_past_due DESC
```

```sql
-- Revenue by product from invoice lines
SELECT item_name,
       SUM(quantity)  AS total_qty,
       SUM(amount)    AS total_revenue
FROM `{{env_prefix}}_dwh_mart.financials_invoice_lines`
WHERE is_revenue_line
GROUP BY 1
ORDER BY total_revenue DESC
```

```sql
-- Revenue by customer and month, net of credit memos
WITH invoiced AS (
    SELECT customer_name, DATE_TRUNC(transaction_date, MONTH) AS month, SUM(amount) AS amount
    FROM `{{env_prefix}}_dwh_mart.financials_invoice_lines`
    WHERE is_revenue_line
    GROUP BY 1, 2
),
credited AS (
    SELECT customer_name, DATE_TRUNC(transaction_date, MONTH) AS month, SUM(amount) AS amount
    FROM `{{env_prefix}}_dwh_mart.financials_credit_memo_lines`
    WHERE is_revenue_line
    GROUP BY 1, 2
)
SELECT customer_name, month,
       COALESCE(invoiced.amount, 0)                               AS invoiced_revenue,
       COALESCE(credited.amount, 0)                               AS credits,
       COALESCE(invoiced.amount, 0) - COALESCE(credited.amount, 0) AS net_revenue
FROM invoiced
FULL OUTER JOIN credited USING (customer_name, month)
ORDER BY month DESC, net_revenue DESC
```

```sql
-- AP aging by vendor
SELECT vendor_name,
       COUNT(*) AS open_bills,
       SUM(balance) AS total_outstanding,
       MAX(days_past_due) AS max_days_past_due
FROM `{{env_prefix}}_dwh_mart.financials_bills`
WHERE is_open
GROUP BY 1
ORDER BY total_outstanding DESC
```

---

## NetSuite domain

**Beta - metrics still under testing and validation.**

A fifth mart family, built straight from the NetSuite SuiteQL loader (raw
dataset `netsuiteSuiteqlRaw1`) instead of the Drivepoint financial mapping
pipeline. Same dataset, `{{env_prefix}}_dwh_mart`, all names prefixed
`netsuite_`. It gives native NetSuite detail: every posting ledger line, a
trial balance, statements that follow NetSuite's own account, subsidiary,
class, department and location structure, plus bill of materials (BOM), item
cost, inventory, and accounts payable (AP) records.

**Populated only for customers whose SuiteQL loader runs.** Tables exist for
every tenant and return zero rows otherwise. As of Nov 2026 the ledger and
statement marts have data for Seraphina and Gunner, the BOM / cost / inventory
marts for Seraphina only, and the AP marts for Gunner only. Probe with
`COUNT(*)` first (see discovery patterns).

### NetSuite marts vs `financials_*` marts

| Question | Use |
|---|---|
| P&L or balance sheet by **Drivepoint category** (`drivepoint_category_name`, `is_mapped`), or one query that works across QuickBooks, NetSuite, Xero | `financials_income_statement`, `financials_balance_sheet`, `financials_general_ledger` |
| P&L or balance sheet by **NetSuite account, subsidiary, class, department, location** exactly as NetSuite presents them | `netsuite_income_statement`, `netsuite_balance_sheet` |
| Drill from a statement number to the individual NetSuite transactions | `netsuite_ledger_line` |
| Does the rebuilt statement tie to NetSuite's own report or ledger totals | `netsuite_statement_reconciliation`, `netsuite_trial_balance_control_check` |
| Assembly cost, BOM, item cost, build cost, inventory by location | BOM / cost marts below (no `financials_*` equivalent) |
| Vendor bills, AP aging, payments, purchase orders for a NetSuite customer | AP marts below (`financials_bills` etc. are QuickBooks-only and empty for NetSuite) |

The `netsuite_*` statement marts carry **no Drivepoint mapping fields**
(`drivepoint_category_*`, `sign_convention`, `is_mapped`). They are not the
source for SmartModel actuals. Do not join them to `financials_*` on account
fields without checking: `financials_*` ids and sign conventions come from the
mapping pipeline, while `netsuite_*` ids are NetSuite internal ids.

### Mart list

| Table | Grain | Use for |
|---|---|---|
| `netsuite_ledger_line` | (transaction_id, transaction_line_id) | Posting ledger line drill. Partitioned by `period_month`. |
| `netsuite_trial_balance` | (period_month, subsidiary_id, account_id, class_name, department_name, location_name) | Monthly activity and cumulative balance by account and dimensions. |
| `netsuite_income_statement` | (period_month, section_code, account_id, class_name, department_name, location_name, subsidiary_id) | P&L in natural sign. |
| `netsuite_balance_sheet` | (period_month, section_code, line_code, account_id, class_name, department_name, location_name, subsidiary_id) | As-of month-end balance sheet incl. retained earnings and net income lines. |
| `netsuite_trial_balance_control_check` | (account_id, period_month) | Mart vs SuiteQL control totals. |
| `netsuite_statement_reconciliation` | (statement, period_month, grain, section_code, account_number, class_name, department_name) | Rebuild vs emailed NetSuite statements. Only for customers that also get the emailed statements. |
| `netsuite_bom_component` | (bom_revision_id, line_id) | BOM component lines, all revisions. |
| `netsuite_bom_cost_rollup` | assembly_item_id | Recursive BOM cost per assembly vs actual build cost. |
| `netsuite_build_cost` | transaction_id (Build) | Actual assembly build cost. |
| `netsuite_build_component` | (transaction_id, sequence_number) | Components consumed by each build. |
| `netsuite_item_cost` | item_id | Item cost fields and one resolved `unit_cost`. |
| `netsuite_inventory_location_cost` | (item_id, location_id) | Average cost and on-hand value by item and location. |
| `netsuite_inventory_balance` | (item_id, location_id, inventory_number_id, quantity_on_hand, quantity_available) | On hand by item, location and lot. |
| `netsuite_cost_category` | cost_category_id | Item cost category reference. |
| `netsuite_ap_vendor` | vendor_id | Vendor dimension. |
| `netsuite_ap_vendor_bill` | vendor_bill_id | Vendor bills with open balance and aging. |
| `netsuite_ap_vendor_payment` | vendor_payment_id | Vendor payments. |
| `netsuite_ap_purchase_order` | purchase_order_id | PO headers with line rollups. |
| `netsuite_ap_purchase_order_line` | (purchase_order_id, line_id) | PO lines. |
| `netsuite_ap_purchase_order_status_count` | status_code | PO counts by status, loader count vs recount. |

All are tables. Every row carries `data_source` (the raw table it came from).
Column-level descriptions, including each calculation, are also stored as
BigQuery column descriptions on the tables.

### Shared ledger conventions (ledger, trial balance, statements)

- **Which lines count.** Posting lines only (`is_posting`), the primary
  accounting book (default book 1), lines with an account, and not NonPosting
  or Stat accounts.
- **Period.** `period_month` is the first day of the month of the accounting
  period the line posts to, never the transaction date. Year-end adjustment
  periods are folded into December. `fiscal_year` is the calendar year of
  `period_month`, not a non-calendar fiscal year.
- **Sign.** `amount`, `net_activity` and `closing_balance` are raw debit minus
  credit (income and liabilities are normally negative). `natural_amount`,
  the income statement `amount` and the balance sheet `balance` use natural
  sign: flipped (x -1) for income, other_income, liability and equity; kept for
  cogs, expense, other_expense and asset.
- **Dimensions.** `class_name`, `department_name`, `location_name` are never
  NULL: missing values are `'- No Class -'`, `'- No Department -'`,
  `'- No Location -'`. Class names use `':'` between parent and child.
- **`section_code`** is mapped from the NetSuite account type: `income`,
  `cogs`, `expense`, `other_income`, `other_expense`, `asset`, `liability`,
  `equity`.
- **Currency.** Amounts are NetSuite accounting-line amounts with no currency
  conversion in the marts.

### Table: `netsuite_ledger_line`

One row per posting ledger line, with account, subsidiary, class, department,
location, currency symbol, and transaction header fields.

| Column | Type | Notes |
|---|---|---|
| `transaction_id`, `transaction_line_id` | INT64 | Key. NetSuite internal ids |
| `period_month` | DATE | Posting period month (partition column). Always filter on it |
| `transaction_date`, `transaction_type`, `document_number`, `entity_name`, `memo` | mixed | Transaction detail from the line and header |
| `account_id`, `account_number`, `account_name`, `account_type` | mixed | NetSuite account. `account_number` can repeat across `account_id`s |
| `statement`, `section_code` | STRING | `income_statement` or `balance_sheet`; section from the account type |
| `subsidiary_id`, `subsidiary_name`, `class_name`, `department_name`, `location_name` | mixed | Dimensions (see conventions) |
| `amount` | NUMERIC | Debit minus credit, raw sign |
| `natural_amount` | NUMERIC | `amount` x -1 for income, other_income, liability, equity |

Debit and credit are not separate columns in this mart.

### Table: `netsuite_trial_balance`

Monthly cells at account x class x department x location x subsidiary.

| Column | Type | Notes |
|---|---|---|
| `period_month`, `subsidiary_id`, `account_id`, `class_name`, `department_name`, `location_name` | mixed | Key |
| `net_activity` | NUMERIC | The month's debit minus credit, raw sign |
| `debit_total`, `credit_total`, `line_count` | mixed | The month's debit sum, credit sum, number of ledger lines |
| `closing_balance` | NUMERIC | Running sum of `net_activity` per cell from the first stored month through this one. Raw sign. **Not reset at year end** |

Only months with activity for a cell are stored. A quiet month has no row, so
for an as-of balance use `netsuite_balance_sheet` or carry the latest earlier
`closing_balance` forward.

### Table: `netsuite_income_statement`

P&L cells in natural sign. Rows with amount 0 are dropped.

| Column | Type | Notes |
|---|---|---|
| `period_month`, `section_code`, `account_id`, `class_name`, `department_name`, `location_name`, `subsidiary_id` | mixed | Key |
| `section_name`, `section_order` | STRING, INT64 | Income 1, Cost of Goods Sold 2, Expense 3, Other Income 4, Other Expense 5 |
| `amount` | NUMERIC | Month activity, positive when the section behaves normally: -1 x `net_activity` for income and other_income, `net_activity` for cogs, expense, other_expense |

Subtotals are not stored. Compute them from section totals: gross profit =
income - cogs; net income = income - cogs - expense + other_income -
other_expense. `amount` is monthly activity, not cumulative.

### Table: `netsuite_balance_sheet`

As-of month-end balances. `line_code` separates three kinds of row.

| Column | Type | Notes |
|---|---|---|
| `period_month`, `period_end_date` | DATE | As-of month and its last day |
| `section_code`, `section_order` | STRING, INT64 | asset 1, liability 2, equity 3 |
| `line_code` | STRING | `account` (real account), `retained_earnings` (synthetic), `net_income` (synthetic) |
| `account_id`, `account_number`, `account_name`, `account_type` | mixed | NULL on the synthetic lines (name is `Retained Earnings` or `Net Income`) |
| `class_name`, `department_name`, `location_name`, `subsidiary_id` | mixed | Dimensions |
| `balance` | NUMERIC | Natural sign. Assets: cumulative debit - credit. Liabilities and equity: cumulative credit - debit |

Calculations:

- `account` lines: cumulative activity from the first month through the as-of
  month. Account 39000 is excluded.
- `retained_earnings` = prior-fiscal-year P&L (sum over years before this one
  of -1 x debit - credit) + cumulative account 39000.
- `net_income` = current fiscal-year-to-date P&L (-1 x debit - credit).
- Rows with `balance = 0` are dropped; months with no ledger activity at all
  have no rows. Retained earnings roll at January 1 (calendar year).

### Tables: `netsuite_trial_balance_control_check`, `netsuite_statement_reconciliation`

- `netsuite_trial_balance_control_check` (account, month): `mart_amount`
  (sum of `net_activity`) vs `control_amount` (SuiteQL control aggregate rolled
  to the month), `difference = mart_amount - control_amount`, `is_match` true
  when within 0.005.
- `netsuite_statement_reconciliation`: rebuilt statement vs the **latest**
  emailed NetSuite statement at `grain` = `section`, `account` or
  `account_class_department` (finer columns are NULL at coarser grains).
  `rebuilt_amount`, `emailed_amount`, `difference`, `is_tied` (within 0.005).
  Empty when the customer has no emailed statements.

### BOM and cost marts (Seraphina)

Current-state cost data, not history. Common caveats: current BOM revision
only for the roll-up (no as-of-date revision costing); no unit-of-measure
conversion; routing, overhead and co-manufacturing costs are not included;
costs are current item costs, not the cost at build time.

| Table | Key columns | Calculated fields and notes |
|---|---|---|
| `netsuite_item_cost` | `item_id`, `item_type`, `average_cost`, `last_purchase_price`, `purchase_cost`, `vendor_cost` | `unit_cost` / `unit_cost_source` / `has_unit_cost`: OthCharge items (labour, tolling) use `purchase_cost`; all others take the first value above 0 of `average_cost`, `last_purchase_price`, `purchase_cost`, preferred-vendor `vendor_cost`. Zero means not costed (`unit_cost` NULL) |
| `netsuite_bom_component` | `assembly_item_id`, `bom_revision_id`, `line_id`, `component_item_id`, `is_current_revision`, `is_master_default` | Includes every revision; filter `is_current_revision`. `quantity` is the yield-adjusted quantity per assembly unit (`bom_quantity` before yield). `extended_cost = quantity x unit_cost`, direct cost only (sub-assemblies not exploded). `is_sub_assembly` = component is an Assembly item |
| `netsuite_bom_cost_rollup` | `assembly_item_id`, `rolled_up_unit_cost`, `is_fully_costed`, `build_unit_cost_weighted`, `last_build_unit_cost` | Recursive explosion of the root BOM (master default, else latest effective), quantities multiplied down, depth cap 10, cycle guard. `rolled_up_unit_cost` = sum of quantity x unit cost over leaf lines (components with no BOM) so sub-assemblies are never double counted. `is_fully_costed` true only if there is at least one leaf, every leaf has a cost, and nothing was cut off. **Filter `is_fully_costed` before trusting `rolled_up_unit_cost`.** `build_unit_cost_weighted` = built amount / built quantity from non-voided builds. `rolled_up_minus_item_average_cost` = roll-up minus the item's own average cost |
| `netsuite_build_cost` | `transaction_id`, `assembly_item_id`, `build_date`, `quantity`, `unit_cost`, `net_amount` | One row per non-voided Build. `net_amount` is the build's total cost; `unit_cost` is the booked rate. Actual build cost typically exceeds the roll-up (routing, overhead, co-man cost, price timing) |
| `netsuite_build_component` | `transaction_id`, `sequence_number`, `component_item_id`, `quantity` | `unit_cost` is the **current** item cost, not the cost at build time. `extended_cost = quantity x unit_cost`. Build columns are NULL when the build is voided or missing |
| `netsuite_inventory_location_cost` | `item_id`, `location_id`, `average_cost`, `on_hand_value`, `quantity_on_hand`, `quantity_available` | NetSuite's per-location figures as loaded |
| `netsuite_inventory_balance` | `item_id`, `location_id`, `inventory_number_id`, `quantity_on_hand`, `quantity_available` | `inventory_number_id` is 0 with no lot. Key includes the quantities because NetSuite has no unique key. Reads only the latest loader run, so the raw table must be loaded in full mode |
| `netsuite_cost_category` | `cost_category_id`, `cost_category_name`, `cost_type` | Reference only (for example co-man fees); not joined into the cost models |

### AP marts (Gunner)

All amounts are in the document's own currency (`currency_id`) with no
conversion, and currency, subsidiary, terms and category are ids only (names
not loaded). NetSuite stores header totals negative; the marts flip them
positive.

| Table | Key columns | Calculated fields and notes |
|---|---|---|
| `netsuite_ap_vendor` | `vendor_id`, `vendor_name`, `is_inactive`, `balance` | `vendor_name` = company name, else entity name. `balance` is NetSuite's own vendor figure, not recomputed, and does not necessarily equal open bills. Includes placeholder vendors with negative ids |
| `netsuite_ap_vendor_bill` | `vendor_bill_id`, `vendor_id`, `bill_date`, `due_date`, `status_code`, `total_amount`, `paid_amount`, `open_balance_amount` | `total_amount` = -1 x NetSuite total. `open_balance_amount` = unpaid amount for **Open (A) bills only**; Paid In Full (B), Cancelled (C) and Rejected (E) are 0. `is_open` = status A. `days_past_due` = days from `due_date` to the build date for Open bills past due, else 0 (evaluated when the model builds) |
| `netsuite_ap_vendor_payment` | `vendor_payment_id`, `vendor_id`, `payment_date`, `payment_amount`, `cash_paid_amount` | `payment_amount` = -1 x NetSuite total. `cash_paid_amount` = 0 for voided payments. **Not linked to bills** (no application rows in the extract) |
| `netsuite_ap_purchase_order` | `purchase_order_id`, `vendor_id`, `order_date`, `status_code`, `status_meaning`, `total_amount`, `line_count`, `line_amount` | `total_amount` = -1 x NetSuite total. `line_count`, `closed_line_count`, `quantity_ordered`, `quantity_billed`, `line_amount` roll up the PO lines; `line_amount` should equal `total_amount` (warn test) |
| `netsuite_ap_purchase_order_line` | `purchase_order_id`, `line_id`, `item_id`, `expense_account_id`, `quantity`, `line_amount` | `quantity_unbilled` = `quantity` - `quantity_billed`. Item and expense lines only; expense lines have NULL `item_id`. Item names are not loaded |
| `netsuite_ap_purchase_order_status_count` | `status_code`, `status_meaning`, `purchase_order_count`, `mart_purchase_order_count` | `purchase_order_count` is the loader's count at its last run; `mart_purchase_order_count` is the recount from the PO mart. A mismatch means the loads drifted. `total_amount` sums mixed currencies |

AP data is a loader snapshot, not a continuous feed, so check `extracted_time`
before reporting current balances.

### NetSuite footguns

1. **Empty tables are normal.** Probe with `COUNT(*)`; do not assume a
   `netsuite_*` table has data because it exists.
2. **No Drivepoint categories.** There is no `drivepoint_category_name` or
   `is_mapped`. For Drivepoint-category views use `financials_*`.
3. **Sign depends on the column.** Raw debit minus credit: `amount`,
   `net_activity`, `closing_balance`. Natural sign: `natural_amount`, income
   statement `amount`, balance sheet `balance`. Do not mix them in one sum.
4. **Always filter `period_month` on `netsuite_ledger_line`.** It is
   partitioned by month; unfiltered scans are expensive.
5. **Trial balance has no rows for quiet months, and no year-end reset.** Use
   `netsuite_balance_sheet` for as-of balances.
6. **Balance sheet has synthetic rows.** `retained_earnings` and `net_income`
   have NULL `account_id`. Summing only `line_code = 'account'` omits both.
   Account 39000 is not an `account` line; it is folded into `retained_earnings`.
7. **`fiscal_year` is the calendar year.** Retained earnings roll at January 1
   regardless of the company's fiscal calendar.
8. **`account_number` is not unique.** NetSuite can reuse a number across
   `account_id`s; join on `account_id` for exact matches.
9. **Roll-up cost is incomplete unless `is_fully_costed`.** It also excludes
   routing, overhead and co-man cost, so it is normally below actual build cost.
10. **Cost is current, not historical.** `unit_cost` and `netsuite_build_component`
    costs use current item cost; BOM roll-up uses the current revision.
11. **Inventory balance depends on a full-mode load** of its raw table.
12. **Bills do not link to payments**, and `days_past_due` is computed at build
    time. Cancelled and Rejected bills have `open_balance_amount = 0` even if
    NetSuite shows an unpaid amount.
13. **Amounts are not currency converted.** AP amounts are in `currency_id`;
    ledger amounts are NetSuite's accounting-line amounts. Check
    `currency_id` / `currency_symbol` before summing across documents.

### Example question to table mapping

| Question | Table and approach |
|---|---|
| "What was NetSuite revenue and COGS last month by class?" | `netsuite_income_statement`, filter `period_month`, group by `section_code` and `class_name`, sum `amount` |
| "Show gross profit by month this year" | `netsuite_income_statement`: sum `amount` where `section_code = 'income'` minus where `'cogs'`, by `period_month` |
| "What is our cash balance at the end of October?" | `netsuite_balance_sheet`, `period_month = '2026-10-01'`, `line_code = 'account'`, `account_type = 'Bank'`, sum `balance` |
| "Does the balance sheet balance at month end?" | `netsuite_balance_sheet`: sum `balance` for asset vs sum for liability + equity (include the `retained_earnings` and `net_income` lines) |
| "Which transactions make up expense account 60100 in August?" | `netsuite_ledger_line`, filter `period_month` and `account_number`, list `document_number`, `entity_name`, `memo`, `natural_amount` |
| "Does the dbt rebuild tie to the NetSuite statements?" | `netsuite_statement_reconciliation` where `NOT is_tied`; `netsuite_trial_balance_control_check` where `NOT is_match` |
| "What does it cost to make assembly X?" | `netsuite_bom_cost_rollup`: `rolled_up_unit_cost` if `is_fully_costed`, compare `build_unit_cost_weighted`, `last_build_unit_cost` |
| "What are the components and cost lines of assembly X's current BOM?" | `netsuite_bom_component` where `is_current_revision` and `assembly_item_id` = X |
| "What did we actually spend building X last quarter?" | `netsuite_build_cost`, filter `assembly_item_id`, `build_date`; sum `net_amount`, divide by sum `quantity` |
| "How much inventory do we hold at each location and what is it worth?" | `netsuite_inventory_location_cost` (`on_hand_value`); lot-level quantities from `netsuite_inventory_balance` |
| "Which items have no cost?" | `netsuite_item_cost` where NOT `has_unit_cost` |
| "How much do we owe vendors and what is overdue?" | `netsuite_ap_vendor_bill`, `is_open`; sum `open_balance_amount`, group by `vendor_name`, bucket `days_past_due` |
| "What POs are still open and not fully billed?" | `netsuite_ap_purchase_order` by `status_meaning`; lines in `netsuite_ap_purchase_order_line` with `quantity_unbilled > 0` and NOT `is_closed` |
| "How many POs are in each status?" | `netsuite_ap_purchase_order_status_count` |

### NetSuite discovery patterns

```sql
-- Which NetSuite marts have data for this customer?
SELECT 'netsuite_ledger_line' AS mart, COUNT(*) AS row_count FROM `{{env_prefix}}_dwh_mart.netsuite_ledger_line`
UNION ALL SELECT 'netsuite_balance_sheet', COUNT(*) FROM `{{env_prefix}}_dwh_mart.netsuite_balance_sheet`
UNION ALL SELECT 'netsuite_bom_cost_rollup', COUNT(*) FROM `{{env_prefix}}_dwh_mart.netsuite_bom_cost_rollup`
UNION ALL SELECT 'netsuite_ap_vendor_bill', COUNT(*) FROM `{{env_prefix}}_dwh_mart.netsuite_ap_vendor_bill`
```

```sql
-- Monthly P&L by section
SELECT period_month, section_code, SUM(amount) AS amount
FROM `{{env_prefix}}_dwh_mart.netsuite_income_statement`
WHERE period_month >= '2026-01-01'
GROUP BY 1, 2
ORDER BY period_month, MIN(section_order)
```

```sql
-- Balance sheet at a month end, including retained earnings and net income
SELECT section_code, line_code, account_name, SUM(balance) AS balance
FROM `{{env_prefix}}_dwh_mart.netsuite_balance_sheet`
WHERE period_month = '2026-10-01'
GROUP BY 1, 2, 3
ORDER BY MIN(section_order), line_code, account_name
```

```sql
-- Fully costed assemblies: roll-up vs actual build cost
SELECT assembly_item_name, rolled_up_unit_cost, item_average_cost,
       build_unit_cost_weighted, last_build_unit_cost, last_build_date
FROM `{{env_prefix}}_dwh_mart.netsuite_bom_cost_rollup`
WHERE is_fully_costed AND NOT is_inactive_assembly
ORDER BY assembly_item_name
```

```sql
-- Open vendor bills by vendor with worst aging
SELECT vendor_name,
       COUNT(*)                 AS open_bills,
       SUM(open_balance_amount) AS open_balance,
       MAX(days_past_due)       AS max_days_past_due
FROM `{{env_prefix}}_dwh_mart.netsuite_ap_vendor_bill`
WHERE is_open
GROUP BY 1
ORDER BY open_balance DESC
```

---

## Marketing domain

A sixth mart family. Same dataset, `{{env_prefix}}_dwh_mart`, all names
prefixed `marketing_`. It carries ad-platform spend (Meta, Google Ads, TikTok
auction, TikTok Shop GMV Max, Amazon Ads) by day, rolls it to the sales
channel it pays for, and ties it back to the Direct Advertising accounts in the
books.

**Use these for ad spend, MER, nCAC and TACoS.** They are the source of truth
for daily ad spend. Do not rebuild spend from the raw ad connector datasets,
which the query connector does not allow.

**Only populated for customers with the ads marts enabled.** The tables exist
for every tenant and return zero rows otherwise. Probe with
`SELECT COUNT(*), MAX(report_date)` on `marketing_ad_spend_campaign_day`, and
`SELECT DISTINCT ad_platform`, before assuming a platform is connected. A
platform that is connected but not running (for example Google Ads with no
spend this year) has no rows of its own; see "Zero spend vs missing feed".

### Tables

| Table | Grain | Use for |
|---|---|---|
| `marketing_ad_spend_campaign_day` | day × ad platform × account × campaign × network × device | Spend by platform and campaign; platform-claimed purchases and revenue |
| `marketing_spend_channel_day` | sales channel × day | Spend, net sales, MER, nCAC and TACoS by channel |
| `marketing_spend_tieout_month` | ad platform × month (platform rows) and ledger account × class × month (ledger rows) | Platform spend next to the Direct Advertising lines in the books |
| `marketing_offline_spend_month` | ledger account × class × month | Other Advertising, Other Marketing, Marketing Agency from the books |
| `marketing_feed_health_day` | ad product × day | Which days or feeds look wrong |

`ad_platform` and `ad_product` hold the same values:

| Value | Platform |
|---|---|
| `meta` | Meta (Facebook and Instagram) ads |
| `google_ads` | Google Ads |
| `tiktok_ads` | TikTok Ads (auction) |
| `tiktok_gmv_max` | TikTok Shop GMV Max |
| `amazon_sp` | Amazon Sponsored Products |
| `amazon_sd` | Amazon Sponsored Display |
| `amazon_sb` | Amazon Sponsored Brands |

Amazon spend is the sum of all three Amazon ad types. Filter
`ad_platform IN ('amazon_sp', 'amazon_sd', 'amazon_sb')` or
`sales_channel = 'Amazon'`; never use only Sponsored Products and Sponsored
Display. A platform with no rows for a customer has no connection or no spend.

The default `sales_channel` for each platform: `meta`, `google_ads` and
`tiktok_ads` → `Shopify`; `tiktok_gmv_max` → `TikTokShop`; the three Amazon
platforms → `Amazon`. This is the Drivepoint default, not a per-customer rule.

### Table: `marketing_ad_spend_campaign_day`

| Column | Type | Notes |
|---|---|---|
| `company_id` | STRING | Provenance |
| `report_date` | DATE | Spend day (GMT) |
| `ad_platform`, `ad_product` | STRING | See the platform table above |
| `grain_level` | STRING | `campaign` (Meta, TikTok auction) \| `account_network_device` (Google) \| `advertiser` (GMV Max) \| `account` (Amazon) |
| `ad_account_id`, `campaign_id`, `campaign_name` | STRING | NULL where the source has no such key (Google and Amazon have no campaign) |
| `network`, `device` | STRING | Google only |
| `sales_channel`, `pl_category` | STRING | Default channel for the platform; `pl_category` is `direct_advertising` |
| `source_currency` | STRING | Currency the platform reported. NULL for TikTok (no currency field). |
| `spend_source_currency` | FLOAT64 | Spend in the platform's own currency |
| `spend` | FLOAT64 | **Spend in USD. Use this for totals.** NULL when the platform's currency is not USD (no rate is invented) and on a short missing-data gap. 0 on a no-spend day (see below). |
| `fx_rate`, `fx_rate_date` | FLOAT64, DATE | 1.0 only for same-currency rows |
| `fx_status` | STRING | `same_currency` \| `currency_assumed` (TikTok; spend treated as USD) \| `no_rate` (non-USD, spend NULL). NULL on days with no source row. |
| `attribution_window` | STRING | The platform's own account setting, a label only |
| `platform_conversions_by_window` | JSON | Purchase counts keyed by the window the platform sent (Meta: `1d_click`, `7d_click`, `28d_click`, `1d_view`; Amazon Sponsored Products: `purchases_30d`). Windows overlap; never add them. |
| `platform_revenue_by_window` | JSON | Platform-claimed purchase value, same keys. **Platform-claimed, not net sales; never add it to `net_sales`.** NULL for Amazon (the source writes 0). |
| `has_source_row` | BOOL | TRUE when the platform sent a row for the day |
| `is_assumed_zero_spend` | BOOL | TRUE on a day with no source row that is read as $0 (see below) |
| `first_spend_date` | DATE | First day this platform had spend above 0 |
| `platform_metrics` | JSON | Curated extras such as impressions and clicks |

Days with no source row appear as one placeholder row with the grain keys NULL,
so a quiet day is visible instead of silently absent.

### Table: `marketing_spend_channel_day`

| Column | Type | Notes |
|---|---|---|
| `company_id` | STRING | Provenance |
| `report_date` | DATE | Day (GMT) |
| `sales_channel` | STRING | `Shopify` \| `Amazon` \| `TikTokShop` |
| `reporting_currency` | STRING | Always `USD` |
| `spend` | FLOAT64 | Ad spend that day for the channel, USD |
| `net_sales` | FLOAT64 | USD orders only, plus returns on the day they were booked |
| `new_customer_orders` | INT64 | First-time customers' orders |
| `ncac` | FLOAT64 | `spend / new_customer_orders` |
| `mer_spend_over_net_sales` | FLOAT64 | `spend / net_sales` (MER in this mart's convention) |
| `revenue_over_spend` | FLOAT64 | `net_sales / spend` |
| `tacos` | FLOAT64 | Same ratio as MER, populated for `Amazon` only |
| `ads_complete` | BOOL | FALSE when a platform mapped to this channel is missing data for the day |
| `currency_complete` | BOOL | FALSE when an order that day was not in USD and was left out of `net_sales` |
| `excluded_currencies` | STRING | The currencies left out, for example `GBP` |

To compute a ratio over a period, sum `spend` and `net_sales` first and divide
once; never average the daily ratios.

### Table: `marketing_spend_tieout_month`

Two kinds of rows share the table. **Do not add them together.**

- **Platform rows** (`ad_platform` set): one per ad platform per month, with
  `platform_spend` (USD). The ledger columns are NULL.
- **Ledger rows** (`ad_platform` NULL): one per Direct Advertising account,
  class and month, with `gl_spend`. The platform columns are NULL.

A ledger line is never assigned to an ad platform; Account Mapping does not
say which platform a Direct Advertising account belongs to.

| Column | Type | Notes |
|---|---|---|
| `company_id` | STRING | Provenance |
| `report_month` | DATE | First day of the month |
| `ad_platform` | STRING | Platform rows only |
| `reporting_currency` | STRING | `USD` |
| `platform_spend` | FLOAT64 | Platform rows only. 0 for a month where the platform sent no rows because it was paused or not running. |
| `gl_account_name`, `gl_segment`, `gl_segment_field`, `drivepoint_category_name` | STRING | Ledger rows only. `gl_segment_field` is `class`; the channel is the text after `: ` in `drivepoint_category_name`. |
| `gl_spend` | FLOAT64 | Ledger rows only |
| `gap_amount`, `gap_pct` | FLOAT64 | Not populated yet (always NULL) |
| `reason_code` | STRING | Platform rows: `unmapped_account` (no Direct Advertising accounts mapped) \| `missing_feed` (a short gap in the platform's feed that month) \| NULL |
| `plan_id`, `plan_spend` | STRING, FLOAT64 | Not populated yet (always NULL) |

### Table: `marketing_offline_spend_month`

Ledger spend for the categories that make fully loaded marketing larger than
Direct Advertising: `other_advertising`, `other_marketing`, `marketing_agency`.
Direct Advertising stays on the tie-out, so do not add the two tables for the
same category.

| Column | Type | Notes |
|---|---|---|
| `company_id`, `report_month` | STRING, DATE | Provenance and first day of the month |
| `gl_account_id`, `gl_account_name`, `gl_segment`, `gl_segment_field` | STRING | The ledger account and class (`gl_segment_field` is `class`) |
| `sales_channel` | STRING | Channel named in the mapped category (text after `: `), NULL when the name has none |
| `pl_category` | STRING | `other_advertising` \| `other_marketing` \| `marketing_agency` |
| `drivepoint_category_name`, `reporting_currency`, `gl_raw_channel_tag` | STRING | Mapped name, `USD`, and the ledger system tag (for example Quickbooks) |
| `spend` | FLOAT64 | Ledger spend, USD |

### Table: `marketing_feed_health_day`

Flags per ad platform and day for spotting broken or suspicious feeds. One row
per `ad_product` per day from its first spend day.

| Column | Type | Notes |
|---|---|---|
| `company_id`, `report_date`, `ad_product` | | Grain |
| `has_source_row` | BOOL | The platform sent a row |
| `spend` | FLOAT64 | The day's spend; 0 on a no-spend day, NULL on a missing day |
| `source_currency` | STRING | |
| `zero_run` | BOOL | 3+ days at $0 after recent positive spend |
| `missing_row` | BOOL | A short gap with no row (not a long no-spend run) |
| `missing_feed` | BOOL | Reserved for a synthetic month-level row where the books show Direct Advertising but a platform has no feed. Not populated today, because the tie-out does not assign ledger lines to platforms. |
| `unconverted_currency` | BOOL | A non-USD source row with no rate |
| `tieout_drift` | BOOL | Reserved for platform spend differing from the books by more than 10% with no reason code. Not populated today (the tie-out's `gap_pct` is NULL). |
| `dollar_impact`, `fixer` | FLOAT64, STRING | Size of the issue; `pipeline` when the fix is a data pipeline repair |
| `stale`, `last_extract` | BOOL, TIMESTAMP | Not implemented yet (always FALSE and NULL) |

### Zero spend vs missing feed

A paused platform sends no rows at all, which looks the same as a broken feed.
The marts tell them apart by length:

- A run of **7 or more consecutive days** with no rows from a platform (between
  two source rows, or from the last source row up to today) is a pause, or a
  platform that is connected but not running. Those days are **$0 of spend,
  not missing data**: `is_assumed_zero_spend` is TRUE, `spend` is 0,
  `ads_complete` stays TRUE, the month's `platform_spend` is 0, and there is
  no `missing_feed` or `missing_row`.
- A **shorter run** is more likely a sync gap. It stays missing: `spend` is
  NULL, `ads_complete` is FALSE, and the month gets `reason_code =
  'missing_feed'`.

Report a long no-spend period as `$0` or "paused", not as missing data. If
spend is 0 for a platform across a whole period, say the platform had no spend
that period and name the dates.

### Marketing footguns

1. **`spend` is NULL for non-USD platforms.** `fx_status = 'no_rate'` rows keep
   `spend_source_currency` but no USD `spend`. Say so rather than treating the
   NULL as 0.
2. **Platform revenue is not net sales.** `platform_revenue_by_window` is what
   the platform claims, by attribution window. Use `net_sales` on
   `marketing_spend_channel_day` for efficiency ratios.
3. **Do not add platform rows and ledger rows** on the tie-out, and do not
   assign a ledger amount to a platform.
4. **A platform's spend and the books will differ.** A ledger account mapped
   to Direct Advertising can include charges that are not advertising, and
   reclassified accounts move amounts between categories. Report the gap with
   both figures instead of forcing a match.
5. **GMV Max `gross_revenue`** (in `platform_metrics`) is platform-claimed
   revenue. Never add it to net sales.
6. **Order currency.** `net_sales` on the channel mart counts USD orders only;
   check `currency_complete` and `excluded_currencies` before quoting a ratio.

### Marketing discovery patterns

```sql
-- Which platforms have rows, and through what date?
SELECT ad_platform, MIN(report_date) AS first_day, MAX(report_date) AS last_day,
       SUM(spend) AS spend
FROM `{{env_prefix}}_dwh_mart.marketing_ad_spend_campaign_day`
WHERE has_source_row
GROUP BY 1
ORDER BY 1
```

```sql
-- Monthly spend by platform, with no-spend days kept as $0
SELECT DATE_TRUNC(report_date, MONTH) AS report_month, ad_platform,
       SUM(spend) AS spend,
       LOGICAL_AND(has_source_row OR is_assumed_zero_spend) AS complete
FROM `{{env_prefix}}_dwh_mart.marketing_ad_spend_campaign_day`
WHERE report_date >= '2026-01-01'
GROUP BY 1, 2
ORDER BY 1, 2
```

```sql
-- MER and nCAC by channel for a month (sum first, then divide)
SELECT sales_channel,
       SUM(spend) AS spend, SUM(net_sales) AS net_sales,
       SAFE_DIVIDE(SUM(spend), SUM(net_sales)) AS mer,
       SAFE_DIVIDE(SUM(spend), SUM(new_customer_orders)) AS ncac,
       LOGICAL_AND(ads_complete) AS ads_complete
FROM `{{env_prefix}}_dwh_mart.marketing_spend_channel_day`
WHERE report_date BETWEEN '2026-10-01' AND '2026-10-31'
GROUP BY 1
ORDER BY 1
```

```sql
-- Platform spend next to the Direct Advertising ledger, by month
SELECT report_month, ad_platform, platform_spend, reason_code
FROM `{{env_prefix}}_dwh_mart.marketing_spend_tieout_month`
WHERE ad_platform IS NOT NULL
ORDER BY report_month, ad_platform
```

```sql
SELECT report_month, gl_account_name, gl_segment, drivepoint_category_name, gl_spend
FROM `{{env_prefix}}_dwh_mart.marketing_spend_tieout_month`
WHERE ad_platform IS NULL
ORDER BY report_month, gl_account_name
```
