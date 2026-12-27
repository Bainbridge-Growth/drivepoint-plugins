# Changelog

## mcp-server 0.3.0, chatgpt 1.1.0 — chat-first onboarding (ENG-4726, unreleased)

Pairs with webapp-server #896. Merge to `main` only after that server change
is in production: production loads the skills from `main`, and the new text
names tools and fields that #896 adds.

- System prompt: new "Onboarding & setup" section. Skill discovery now runs
  after the user has a company. The read-only rule covers warehouse SQL only.
- New common skill `onboarding`: sources by business model, sync-window
  scaffolding, folders, P&L conventions, KPI targets, starter routines, and
  the first weekly update.
- `starter-prompt`: handles no company and sources that are still syncing.
- ChatGPT `setup` skill: sets up a workspace in chat instead of stopping when
  the account has no company, and can save draft routines.
- `trial/welcome.md`: "I'm ready to get started" and the closing CTA start
  setup in chat. The Oatwave sample stays.
- Playbooks in `onboarding`: omnichannel (Amazon 1P and 3P, trade spend),
  multi-entity, subscription, founder, show-me-first, apparel/returns,
  international/multi-currency/VAT, TikTok Shop/creator-led, F&B cold-chain,
  PE/Series B board CFO, pre-revenue, Q4 seasonal, and non-core stacks. Also
  covers text-only host parity, express path and bulk skip, multi-user team
  onboarding, delegated accounting access, Excel intake without upfront
  questions, resume recaps, and failed, slow, or partial syncs.
- Mature-workspace guard: `trial/welcome.md`, `system-prompt`, and
  `starter-prompt` skip onboarding when `needsOnboarding` or
  `onboardingApplicable` is false, and treat `needs_reconnect` on established
  workspaces as a maintenance note.
- Several companies: a brand the user names that is not in their list never
  continues in an existing workspace.
- `trial/welcome.md` answers a first question or pasted numbers before any
  menu. Currency is confirmed instead of assumed to be USD.
- Tool-name pin: adds the five `ledger_*` tools and the onboarding, data-source, folder, upload, and routine
  tools, plus `get_plan_drivers` and `duplicate_plan`, and the `update`,
  `upload`, `set`, `duplicate`, `disconnect`, `send`, and `ledger` verbs.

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
