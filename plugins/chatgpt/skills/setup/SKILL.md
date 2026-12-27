---
name: setup
description: Connect a Drivepoint account, choose which company to use, or set up a new Drivepoint workspace in chat.
---

Use this skill when the user installs Drivepoint, asks to connect or switch accounts, has not yet chosen a company, or has a workspace that is not finished setting up.

The user's own instructions take priority over this skill.

1. The Drivepoint MCP server requires the user to sign in. If a tool returns an authentication error, ask the user to finish the Drivepoint sign-in and then continue. Do not invent a session or paste a token.
2. Call `get_drivepoint_user` with no company selected. It returns the signed-in user and the companies they can access.
3. If there is one company and the user has not named a different one, tell the user you will use that company's `id` for later calls, and show its `name`.
4. If there are several companies, list `name` and `id` and ask which company to use. Do not guess.
   If the user names a brand or client that is not in the list, do not use one of the listed companies for it, even if there is only one. Follow "A different brand or client" below.
5. If there are no companies, set one up in chat. Follow "Set up a workspace" below.
6. Remember the chosen `id`. Pass that exact value as `company_id` on later tools. Never pass the company `name` or a `bbcust-*` project id as `company_id`.
7. If the chosen company's setup is incomplete (`onboarding.needsOnboarding` is true and `onboarding.onboardingApplicable` is not false), call `get_onboarding_status` with its `company_id`, then `get_skill` for `onboarding`, including when a returning user opens a new chat. Open with a two-line recap from `resume_summary` and offer the next step. If the user asked a question or pasted numbers, answer that first. If the workspace is already established (`needsOnboarding` is false or `onboardingApplicable` is false), skip setup completely.

## A different brand or client

This is common for fractional CFOs, agencies, and holding companies.

1. Ask whether they mean one of the listed companies under another name, or want a separate new workspace. Until they answer, do not connect a source or save anything.
2. For a new one, confirm the details in one line and call `create_quickstart_company` with `create_additional` true. If the result says `created` is false, it returned an existing workspace. Stop, tell the user, and connect nothing.
3. Pass the new `id` as `company_id` on every later call, and name the company when you connect or save something.

## Set up a workspace

1. Call `get_onboarding_status`. Follow the `onboarding_state` and `next_recommended_action` it returns. They persist across chats, so continue from there and do not reopen completed or skipped items.
2. Use what this chat, ChatGPT's memory, and the user's email domain already tell you about the company name, domain, currency, fiscal year start, sales channels, and accounting system. For Amazon, note whether they sell to Amazon (1P, Vendor Central) or on Amazon (3P, Seller Central). Do not present a form or a list of questions. Confirm in one line, then call `create_quickstart_company`. Always pass `currency`, because the tool uses USD if you leave it out. Ask only for a company name or currency you cannot infer.
3. If the user's company already uses Drivepoint, or the tool says the company or domain already has a workspace, do not create a second one. Suggest asking their workspace admin for an invite and offer to draft the message. For other errors, tell the user what the tool said and point them to hello@drivepoint.io.
4. With the new company `id`, call `get_skill` for `onboarding` and follow it.
5. Default to a text-first flow unless `card_rendered` or client context confirms an inline HTML card rendered (never tell the user to click a "card below" that is not shown). Call `get_onboarding_status` with `view` `connectors`, present `text_summary` and direct clickable links for each recommended source (`connectUrl`, or `get_data_source_connect_url` for QuickBooks and Amazon), and end with "Tell me when you've connected and I'll check." Present folders, conventions, and routines as a numbered text checklist. A source is connected only when its status says so. If someone else has the accounting login, record it in `delegated_sources`, offer a short message they can forward, and continue without it. If the user wants to see value before connecting, work from numbers they paste and set `sources_deferred` to true.
6. Say that the first sync typically takes 15-20 minutes or more. Use that time to set up company context, plan folders, P&L conventions, KPI targets, the Excel models they already use, draft routines, and the format of the first weekly update.
7. Call `update_onboarding_progress` when an item is completed or skipped.

Save only what the user agreed to. Routines are saved as drafts and do not run until the user turns them on in Drivepoint, so offer to run the first weekly update in chat now. During setup, do not change product mappings, imports, or who has access, and do not disconnect a source, unless the user asks.
