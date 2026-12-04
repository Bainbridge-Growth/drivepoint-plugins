# Changelog

## mcp-server — net revenue excludes tax (unreleased)

Independent of the Neo release; can merge on its own.

- System prompt, `data-dictionary`, and `cpg-finance-context`: `net_revenue`
  and `incomeStatement.netRevenue` are net sales plus shipping and exclude
  sales tax, matching the marts and SmartModel. Documents `taxes` as
  merchant-collected tax and the new `marketplace_facilitator_taxes` column,
  and fixes the after-fees formula to `net_revenue + total_fees` (fees are
  negative).
- Trial welcome: same gross-to-net wording.

## mcp-server 0.2.0 — Neo release (unreleased)

Ships with the Neo context release. Merge only together with the
webapp-server change that registers the context MCP tools.

- System prompt: new "Company and personal context" section covering what is
  already in the prompt, reading on demand, `company:` / `me:` skills,
  precedence, and confirmed write-back.
- New common skill `context-guide`: what goes where, frontmatter, size
  limits, and what never to save.
- Tool-name pin: adds `list_context`, `read_context`, `write_context`,
  `get_context_history`, `validate_context_file`, and `create_context_file`,
  and the `write`, `validate`, and `create` verbs.
