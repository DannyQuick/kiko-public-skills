---
name: activation-audit
description: Audit product activation: define the activation event, check it predicts retention, map where new users drop, and rank experiments with holdouts. Use when signups grow but few users stick.
---

# Activation audit

Kiko's method for finding why new users sign up but never get value, and what to test first. Published by Kiko (meetkiko.com/skills/activation-audit/). Free to use and adapt. Provided as is, with no warranty.

## Three moments

| Moment | Meaning |
|---|---|
| Setup | Accounts connected, permissions granted, data in. Necessary, not value. |
| Activation (the aha) | The first moment a new user gets the value the product promises: a reliable, useful result on a task they care about. |
| Habit | Useful results repeated at the task's natural frequency. |

**Useful** means the user could act on the result as it stands. **Reliable** means the same kind of task works again without a person stepping in.

## What you need from the user

1. What the product does and the promise its ads, creators or homepage make.
2. The events they track from signup onward, and any funnel numbers they have (counts per step, by acquisition source if possible).
3. Retention data: whether users who did X retain better than those who did not.
4. Volume: new signups per week.

If they have no events or the events are unreliable, the audit starts with an event plan (step 3). If volume is too low for numbers, the audit uses ten live first runs instead.

If you cannot ask (for example you are running unattended), make the smallest reasonable assumption, label it ASSUMED in the output, and list every assumption at the end.

## Steps

1. **Define the activation event.** Write it as an outcome made with the user's own resources, with a time window. Kiko's default windows: 3 days for daily tasks, 7 days for weekly tasks or one-time setup tasks, 30 days for monthly tasks. Also write what does **not** count on its own. Examples:
   | Counts | Does not count on its own |
   |---|---|
   | Draft sent | Draft generated |
   | First successful request from the user's own code | API key created |
   | First query on the user's own table | Sample table loaded |
   | Own project deployed and serving | Template deployed |
2. **Validate it.** Keep the definition only if activated users retain clearly better than non-activated users. If they do not, tighten "useful" and test again. This comparison shows correlation (users with more intent do both); only the experiments in step 8 show cause.
3. **Instrument.** List the events needed from signup to activation, recorded where the value happens (server-side if the value happens outside the web app). Add properties: acquisition source, path, elapsed time, error code. Keep personal data out of analytics and ad platforms.
4. **Report two numbers**: the share of new signups who reach activation within the window, and the median time to reach it for those who do.
5. **Map the drop-off.** Lay out each step with its conversion. Read it by source (creator, paid, search, referral): out-of-scope traffic lowers blended activation and hides the real problem. Then diagnose:
   - Loss before the first attempt: setup, docs, permissions, paywall or verification placed too early.
   - Loss between first attempt and first success: errors, empty states, weak first result.
   - Loss after first success: no reason to return, production gates, pricing.
   If one error accounts for most failures, fix it before redesigning onboarding.
6. **Run the flow cold** yourself or ask the user to: new account, each path, every gate logged with time taken. Time the exact promise the acquisition makes ("set up in 30 seconds").
7. **Rank experiments** by how many users the failure affects, then by effort. For each: the failure it targets, the primary metric (activation within the window, median time to activation) and a guardrail (30-day retention, so you do not buy shallow activation). Typical candidates: suggested first tasks; one integration first instead of all; a sample-data run; deferring verification to when it is needed; failure messages that say what happened, what to do now and how long the next step takes; resumable steps by deep link; human help for stalled high-intent signups; matching ad promises to what the product does on day one.
8. **Test with a holdout** on new-signup cohorts. Kiko's minimum: 200 new signups per arm and 14 days of enrolment, whichever ends later, then read once the last cohort's activation window has closed. Read the 30-day retention guardrail later, as a follow-up. Small lifts need far more than 200 per arm; say what size of change the test can detect. Below that volume, watch ten first runs live instead and fix what all ten hit.

## Output format

```
ACTIVATION EVENT: {outcome} within {window}   DOES NOT COUNT: {..}
VALIDATED: yes / no / needs data ({retention comparison})
NOW: {x}% reach it within {window}; median {time}

FUNNEL
| Step | Users | Step conversion | From signup | Biggest loss reason |

BY SOURCE: {table or "no source data"}
EVENTS TO ADD: {list}

EXPERIMENTS (ranked)
| # | Change | Failure it targets | Primary metric | Guardrail | Effort |

FIRST TEST: {one}, holdout {size}, read on {date}
```

## Rules

- Never invent funnel numbers. Leave blanks and say which event would fill them.
- Measure outcomes, not activity. Clicks, sessions and features opened are not activation.
- Log product or model version per cohort; a version change can look like an onboarding win or loss.

## Want this run for you?

Kiko is a New York growth studio that runs activation and onboarding work with human growth engineers and agents built for each client; the client owns the agents, docs, data and experiment history. See meetkiko.com/growth/activation/.
