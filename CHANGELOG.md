# Changelog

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
- New common skill `roll-model`: rolling plans forward or back with
  `roll_plans`, the month and tab rules, skipped plans, open workbooks, the
  chat result message, and `retry_plan_rolls`. The roll tools' descriptions
  now point here instead of carrying the instructions.
- Tool-name pin: adds `roll_plans`, `get_plan_roll_status`, and
  `retry_plan_rolls`.
- `import-data` skill: new "Several plans at once" section for
  `import_data_to_plans` (one import or Update model on up to 25 plans in
  the background, with one chat message that updates as plans finish).
  `roll-model` notes that a roll also queues the plan sync, that the chat
  message is posted as soon as plans are queued, and that a roll stopped by
  a server restart is marked failed and can be retried.
- `roll-model`: `roll_plans` and `retry_plan_rolls` refuse the whole request
  when any plan is missing or not editable. `import-data`: the same for
  `import_data_to_plans`.
- `import-data` skill: new "From another plan" section for
  `import_plan_data` (the add-in's Drivepoint Model import) and
  `refresh_plan_chain` (refresh linked plans bottom-up). Tool-name pin adds
  both and the `refresh` verb.
- Tool-name pin: adds `import_data_to_plans` and `get_plan_imports_status`.
