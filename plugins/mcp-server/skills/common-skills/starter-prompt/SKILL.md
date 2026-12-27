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
  here in chat, using what you already know about my business. If I'd rather
  see something first, work from numbers I paste.
- **More than one company:** ask which one I mean. If I name a brand that isn't
  in the list, don't use another company for it.
- **Sources not connected or still syncing:** tell me what is connected, what
  is still syncing, and roughly how long the first sync takes. Don't guess at
  numbers. Recap in two lines what's done and what's waiting, including
  anything a colleague is connecting, and pick up at the next unfinished step.
- **Data is ready:** continue below. If only part of it is ready, cover that
  part and say what is missing. On an established workspace
  (`needsOnboarding` is false or `onboardingApplicable` is false), a source
  with `needs_reconnect` is a quick maintenance note, never a reason to launch
  onboarding.

Then run small discovery queries to figure out:

- **Ecommerce:** date range, channels, and currencies present
- **SmartModel:** actuals date range, what plans exist (the live plan and
  any frozen forecasts), and each plan's coverage (date range, count of
  actual vs. forecast months)
- **Freshness:** most recent ecommerce day and most recent actual month

Fit the summary to how my business works:

- **Retail and wholesale:** keep Amazon Vendor (1P) and Seller (3P) separate,
  and look at trade spend, deductions, and margin by channel.
- **Several brands or entities:** show each brand, then the total. Don't add
  currencies together, and say whether intercompany sales are taken out.
- **Subscription:** split subscription from one-time revenue, and look at
  retention, churn, and payback.
- **Small team or on my phone:** plain words, short answer, no jargon.

And then:

1. Summarize what you found in a short, scannable format.
2. Flag anything worth knowing — stale data, monthly gaps, multiple
   currencies inside a single channel, plans with zero actuals or zero
   forecast months, etc.
3. Suggest 3–5 starting reports tailored to what's actually there. Use
   real plan names, real channels, and real date ranges from your
   discovery — no placeholders. Number them so I can reply with a number.

Text response only for now — we'll build visuals once I pick a report.
