# Drivepoint Analytics — Starter Prompt

Paste the message below as your first turn in a new Project conversation.
It gives the assistant a quick lay of the land before you dig into specific
questions. If your workspace is new or still syncing, it starts or resumes
setup instead.

Do not upload this file to Project Knowledge — it's a user message, not
reference material.

---

Hi — first time using this. Can you give me a quick lay of the land before
I ask anything specific?

First check that there is data to look at:

- **No company yet:** don't run queries. Help me set up my workspace right
  here in chat, using what you already know about my business.
- **Sources not connected or still syncing:** tell me what is connected, what
  is still syncing, and roughly how long the first sync takes. Don't guess at
  numbers. Pick up my setup at the next unfinished step so we use the time.
- **Data is ready:** continue below. If only part of it is ready, cover that
  part and say what is missing.

Then run small discovery queries to figure out:

- **Ecommerce:** date range, channels, and currencies present
- **SmartModel:** actuals date range, what plans exist (the live plan and
  any frozen forecasts), and each plan's coverage (date range, count of
  actual vs. forecast months)
- **Freshness:** most recent ecommerce day and most recent actual month

And then:

1. Summarize what you found in a short, scannable format.
2. Flag anything worth knowing — stale data, monthly gaps, multiple
   currencies inside a single channel, plans with zero actuals or zero
   forecast months, etc.
3. Suggest 3–5 starting reports tailored to what's actually there. Use
   real plan names, real channels, and real date ranges from your
   discovery — no placeholders. Number them so I can reply with a number.

Text response only for now — we'll build visuals once I pick a report.
