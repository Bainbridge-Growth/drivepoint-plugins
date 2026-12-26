---
name: setup
description: Connect a Drivepoint account, choose which company to use, or set up a new Drivepoint workspace in chat.
---

Use this skill when the user installs Drivepoint, asks to connect or switch accounts, has not yet chosen a company, or has a workspace that is not finished setting up.

The user's own instructions take priority over this skill.

1. The Drivepoint MCP server requires the user to sign in. If a tool returns an authentication error, ask the user to finish the Drivepoint sign-in and then continue. Do not invent a session or paste a token.
2. Call `get_drivepoint_user` with no company selected. It returns the signed-in user and the companies they can access.
3. If there is one company, tell the user you will use that company's `id` for later calls, and show its `name`.
4. If there are several companies, list `name` and `id` and ask which company to use. Do not guess.
5. If there are no companies, set one up in chat. Follow "Set up a workspace" below.
6. Remember the chosen `id`. Pass that exact value as `company_id` on later tools. Never pass the company `name` or a `bbcust-*` project id as `company_id`.
7. If the chosen company's setup is incomplete (`onboarding.needsOnboarding` is true), call `get_onboarding_status` and offer the next step. If the user asked a question, answer that first.

## Set up a workspace

1. Call `get_onboarding_status`. Follow the `onboarding_state` and `next_recommended_action` it returns. They persist across chats, so continue from there and do not reopen completed or skipped items.
2. Infer the company name, domain, currency, fiscal year start, and sales channels from the conversation and the user's email domain. Do not present a form or a list of questions. Confirm in one brief sentence, then call `create_quickstart_company`. Ask only for a company name you cannot infer.
3. If the user says their company already uses Drivepoint, do not create a second workspace. An admin there needs to invite them. If the tool returns an error or no company, tell the user what it said and point them to hello@drivepoint.io.
4. With the new company `id`, call `get_skill` for `onboarding` and follow it.
5. Connect the 2-4 recommended sources with the connector card (`get_onboarding_status` with `view` `connectors`). If no card appears, share each source's `connectUrl`. A source is connected only when its status says so.
6. Say that the first sync typically takes 15-20 minutes or more. Use that time to set up company context, plan folders, P&L conventions, KPI targets, a baseline Excel model, draft routines, and the format of the first weekly update.
7. Call `update_onboarding_progress` when an item is completed or skipped.

Save only what the user agreed to. Save routines as drafts; the user turns them on in Drivepoint. During setup, do not change product mappings, imports, or who has access, and do not disconnect a source, unless the user asks.
