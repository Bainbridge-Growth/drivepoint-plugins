# Drivepoint MCP Server — Claude Plugin

**Published by**: Drivepoint (drivepoint.io)

Connects a Claude session to a Drivepoint brand's analytics data through the
Drivepoint MCP server: chat-first workspace setup, read-only SQL on the brand's
BigQuery-backed data marts, Drivepoint's analysis skills, and tools that read and
save context, plans, reports, and draft routines.

## What it provides

Once connected, the Drivepoint MCP server exposes tools such as:

- `list_skills` / `get_skill` — Drivepoint's analysis methodology and data guidance
- `list_datasets` / `list_tables` / `get_schema` — discover the brand's data marts
- `run_query` — read-only GoogleSQL against the brand's marts
- `get_plan` / `list_company_plans` — Drivepoint financial plans
- `get_drivepoint_user` — the connected user's context
- `get_profile` — stable account id for ChatGPT multi-account linking
- `get_onboarding_status` / `create_quickstart_company` /
  `update_onboarding_progress` — set up a workspace in chat and keep progress
  across chats. The playbook is the `onboarding` skill.
- `list_data_sources` / `get_data_source_connect_url` — connection status and
  sign-in links
- `create_plan_folder` / `upload_plan` — plan folders and Excel model uploads
- `list_company_routines` / `get_company_routine` / `save_company_routine` /
  `set_company_routine_trigger` — routines, saved as drafts until the user
  turns them on in Drivepoint
- `list_context` / `read_context` / `write_context` / `get_context_history` —
  the company's and the user's own context (facts, definitions, preferences),
  with history. Company writes need a company admin.
- `validate_context_file` / `create_context_file` — check and add a new
  context file or skill. The writing rules are in the `context-guide` skill.

## Configuration

`.mcp.json` points at the production Drivepoint MCP server:

```json
{
  "mcpServers": {
    "drivepoint": {
      "type": "http",
      "url": "https://mcp.drivepoint.ai/mcp"
    }
  }
}
```

The server uses Streamable HTTP transport; authentication is handled by the
MCP host's connector flow.

## Skills

MCP-specific skills live in `skills/<name>/SKILL.md`:

- **`cpg-finance-context`** — a CPG finance vocabulary-and-concepts bridge.
  Maps how a CPG operator talks ("net sales", "top line", "margin", "CAC",
  "payback") to the SmartModel's actual lines and `metric_id`s, so the
  assistant never reports a metric as missing when the model carries it under
  another name. Includes a "never strand the user" behavioral protocol, a
  ~70-row alias map, and a CPG finance primer (gross-to-net, contribution-margin
  tiers, trade spend/deductions, channel economics, working capital).

Server-served skills (what `list_skills` / `get_skill` return to every connected chat) live in
`skills/common-skills/<name>/` — `SKILL.md` is the content, `README.md` the one-line catalog entry.
Only the markdown is delivered (no scripts). `common-skills/drivepointify-models` is the
post-upload plan check. The conversion rules and scripts stay in the SmartModel plugin's
`drivepointify-models` skill.

> **Delivery.** `cpg-finance-context` is a marketplace **plugin** skill (Claude Code / Desktop).
> `common-skills/` is what `list_skills` / `get_skill` return. How either loads into other
> Drivepoint surfaces depends on each surface's skill configuration.
