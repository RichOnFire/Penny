---
name: life-admin
description: Triage the recurring life-admin load — inbox, calendar, habits, money — into a short actionable list instead of a vague sense of dread. Use for "what am I forgetting", habit check-ins, or a general admin sweep.
argument-hint: "inbox | calendar | habits | finances | all"
disable-model-invocation: true
---

Life admin fails quietly — nothing breaks, it just piles up. The job here is to convert that pile into a short, concrete list, not to solve everything in one pass.

1. Ask which area(s) to sweep if not specified: inbox, calendar, habits, finances, or all.
2. For whichever area(s) are in scope, ask the user directly for the current state (you do not have live access to their email, calendar, or bank) — e.g. "anything sitting in your inbox that needs a reply?", "what's on the calendar this week that needs prep?", "how did the habit(s) you're tracking go?", "any bills or subscriptions due for a look?"
3. Turn what they tell you into a short list of concrete next actions — each one a single next step, not a vague reminder ("reply to the invoice from X" not "deal with email").
4. Write the list into today's journal note (see `daily-planning`) under a `## Life Admin` heading, so it feeds into the daily/weekly plan rather than living separately.
5. For habits specifically: if the user is tracking one, ask for a plain yes/no or count for the period, and log a running tally in `Habits.md` in the vault rather than re-litigating the habit's definition each time.

Don't invent admin tasks the user didn't mention — this skill organizes what they tell you, it doesn't guess at their life.
