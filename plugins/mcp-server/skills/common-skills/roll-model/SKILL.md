# Roll Model

How to roll plans forward or back with `roll_plans`, follow them, and
retry them. Rolling moves a plan's Actual/Forecast boundary: the month you
roll to becomes the last Actual month, and the server copies the Actual
formulas into the months that just turned Actual.

Read this skill whenever the user asks to roll, roll forward, roll back,
"close the month", move actuals to a month, or update the last actual
month of one or more plans.

The tools:

- `list_company_plans` — find the plan ids. The live model is the plan
  with `isLive: true`.
- `get_valid_plan_tabs` — the tabs of a plan, when the user wants to pick
  tabs.
- `roll_plans` — previews (without `confirm`) or queues (with
  `confirm: true`) rolls for up to 25 plans.
- `get_plan_roll_status` — each plan's current last Actual month
  (`currentLastActualsMonth`, `YYYY-MM`) and its current or last roll.
- `retry_plan_rolls` — resumes failed rolls from the step that failed.

---

## Rolling plans (the one workflow)

1. **Pick the plans.** Call `list_company_plans` and match the plans the
   user named. If the user says "the model" or "the live model", use the
   plan with `isLive: true`. If it is unclear which plans, ask.
2. **Direction.** Rolls go forward unless the user says otherwise. If the
   user did not say, state that it will roll forward when you ask for the
   month (step 3), so they can correct it. Roll back only when the user
   asks for it.
3. **Month.** Ask which month should become the last Actual month, unless
   the user already said it. Pass it as `last_actuals_month` in `YYYY-MM`
   ("roll to March 2026" is `2026-03`).
   - **Relative requests** ("roll forward one month", "roll back two
     months"): call `get_plan_roll_status` with the plan ids and take each
     plan's `currentLastActualsMonth`. Add or subtract the months from it.
     Plans that end up at different target months need one `roll_plans`
     call per target month.
   - Get the current month only from `get_plan_roll_status`. Never read
     plan drivers, key driver values, or worksheet data to find it. If
     `currentLastActualsMonth` is missing for a plan, ask the user which
     month to roll that plan to.

   The rules:
   - Forward: the month must be later than the plan's current last Actual
     month and must have ended. The current month and future months are
     refused.
   - Back: the month must be earlier than the current last Actual month.
   - A roll can move at most 24 months at once. For a bigger move, roll in
     steps of 24 months or less, one after the other.
   - Rolling to the month the plan is already at is refused.
4. **Tabs.** By default every roll-forward tab of each plan is rolled
   (omit `tabs`). If the user names tabs, pass them in `tabs` with the exact
   names from `get_valid_plan_tabs`. `tabs` applies to every plan in the
   call, so when the user wants different tabs for different plans, make
   one `roll_plans` call per group of plans that share the same tabs.
   - A partial roll that leaves out `M - Monthly` does not change the
     plan's ProForma Start Date and does not email the team.
   - Weekly tabs (for example `W - Weekly`) are not rolled. Tell the user
     if they ask for one.
5. **Edit access.** The user must be able to edit every plan in the call.
   If any plan is missing or not editable, `roll_plans` refuses the whole
   request, including the preview, and nothing is rolled. The error lists
   those plans. Tell the user, and offer to roll the rest without them or
   to wait until they have edit access.
6. **Preview.** Call `roll_plans` without `confirm`. Nothing changes. Show
   the user each plan as `ready` or `skipped` with its reason, along with
   the direction, the month and the tabs, and ask them to confirm.
7. **Queue.** After the user confirms, call `roll_plans` with the same
   arguments and `confirm: true`. Report what came back:
   - `queued` — the roll is running in the background.
   - `skipped` — not rolled, with the reason (see "Plans that are
     skipped").
   - `failed` — the request itself failed, with the error.

   The preview does not check the month against each plan, so a plan that
   was `ready` can still come back `skipped` here with the reason.
8. **Tell the user how they will get the result.** In a Neo chat, say that
   one message with each plan's result will appear in this chat and update
   as the plans finish. Do not call `get_plan_roll_status` over and over.
   Outside Neo, call `get_plan_roll_status` once when the user asks how it
   is going.

---

## Plans that are skipped

These plans come back as `skipped` and are not queued. Nothing is changed
in them. Tell the user the reason and that they can ask again later.

- **Already rolling.** A roll is already running for the plan, from chat,
  MCP, or the Excel add-in. A plan is never queued twice.
- **A data import is running.** An import is writing to the plan right
  now. Ask again once the import has finished.
- **The month is not valid for the plan.** For example the plan is already
  at that month, the direction does not match, or the move is more than 24
  months. The reason says which.

---

## While a roll runs

A roll takes a few minutes per plan. Several plans roll at the same time,
and the rest wait in the queue. Each roll:

1. Downloads the latest saved version of the workbook.
2. Rolls each tab. Tabs that cannot be rolled (no "End of Period" and
   "Period Type" rows, or no values) are reported as failed tabs, but the
   rest of the plan still rolls.
3. Saves the workbook. The save only succeeds if nobody saved the file
   since the download, so no edits are ever overwritten. If someone did,
   the roll starts again from the newest version.
4. Recalculates the workbook in Excel Online.
5. Updates the plan's ProForma Start Date in Drivepoint (full roll, or a
   roll that includes `M - Monthly`).
6. Starts saving the plan's financials to the data warehouse, then queues
   the plan sync, the same sync as the Sync button in Drivepoint. Both run
   in the background and finish a few minutes after the roll.
7. Emails the team, only for a full roll forward.

While a plan is rolling, imports and edits to that plan are refused. Tell
the user to wait until the roll finishes.

**The workbook is open in Excel.** The roll still queues, but it cannot
save the file while someone has it open. It then tries again every 3
minutes, starting from the newest saved version each time. The chat
message tells the user that the file is open and to close it, and the roll
finishes on its own once the file is closed. If the file stays open for
more than an hour, the roll fails with "close the file and retry the roll".

**An import starts writing just as the roll starts.** The roll waits for
the import to finish (up to 10 minutes) and then rolls.

**The server restarts during a roll.** The roll normally picks up again on
its own. If it cannot, the server marks it failed within about 20 minutes
with "the roll stopped before it finished", and the chat message shows
that. Offer `retry_plan_rolls`, which continues from the step that failed.

---

## Results

In a Neo chat, the server posts one message for each `roll_plans` call as
soon as the plans are queued, and rewrites it as plans finish. A retry
updates the same message. It reads "Plan roll update" while plans are
still rolling or waiting for a file to be closed, and "Plan rolls
finished" once every plan is done. For each plan it shows the new last
Actual month and how many tabs were updated, skipped, or failed, or why
the roll failed.

`get_plan_roll_status` returns the same information on demand: `status`
(`idle`, `queued`, `progress`, `success`, `failed`, `stale`), the step it
is on, the error, and the tabs updated, skipped, or failed. A `queued`
roll with an error saying the workbook is open in Excel is waiting for the
file to be closed.

---

## Retrying

Only retry when the user asks. Call `retry_plan_rolls` with the plan ids.

- It resumes a `failed` roll, or a `stale` one (no sign of life for 15
  minutes), from the step that failed. Completed steps are not repeated.
- A plan whose last roll succeeded or is still running is skipped.
- As with `roll_plans`, if any plan is missing or not editable, nothing is
  retried.
- A roll that ran in the Excel add-in cannot be retried here. The user has
  to run it again from the add-in.
- A failure that will happen again, such as an invalid month, needs a new
  `roll_plans` call with a different month, not a retry.

---

## Never do

- Never queue a roll (`confirm: true`) before the user has confirmed the
  preview.
- Never call `roll_plans` again for a plan that is `queued` or rolling.
  Check `get_plan_roll_status` instead.
- Never roll back unless the user asked for it.
- Never pass a month more than 24 months from the plan's current last
  Actual month, or a month that has not ended.
- Never guess tab names. Use the exact names from `get_valid_plan_tabs`.
- Never call `get_plan_drivers`, `get_plan_key_driver_values`, or
  `list_plan_key_drivers_and_results` to work out a roll month. Use
  `currentLastActualsMonth` from `get_plan_roll_status`.
- Never tell the user a roll is done before the chat message or
  `get_plan_roll_status` says so.
