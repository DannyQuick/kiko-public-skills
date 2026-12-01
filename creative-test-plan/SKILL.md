---
name: creative-test-plan
description: Plan a paid social creative test on Meta or TikTok: cells, one variable, budget per concept, read window, kill and scale rules, and the event to optimise to. Use before launching new ad creative.
---

# Creative test plan

Kiko's method for testing ad creative so each test gives a clear answer and budget moves to winners fast. Published by Kiko (meetkiko.com/skills/creative-test-plan/). Free to use and adapt. Provided as is, with no warranty.

## What you need from the user

1. The product, platform (Meta, TikTok, or both) and the concepts or videos they want to test.
2. Current cost per install (or lead) and the funnel events they track, from install or lead down to the deepest value event (first completed task, funded account, paid subscription), and roughly how many of each happen per week.
3. Test budget and any target cost per deep event, whether the event counts are paid traffic only, and how long users take from install to the deep event (for example the trial length).
4. Product category (finance, health, dating and other regulated categories change targeting and creative rules).

If you cannot ask (for example you are running unattended), make the smallest reasonable assumption, label it ASSUMED in the output, and list every assumption at the end.

## Kiko's default rules

These are Kiko's operating defaults, not platform rules. Adjust them to the user's volume.

| Decision | Default |
|---|---|
| Variable | Test one thing per test. In a concept test the concept is the variable; test openings separately, keeping seconds 5-30 identical so only the opening changes. Run each platform as its own campaign. |
| Concepts live | At least 4 distinct concepts (for example product proof, story, creator, comparison). Many edits of one concept fatigue together. |
| Budget per concept | $500-$1,000 or 7 days, whichever comes first, then kill or scale |
| Kill rule | At review, cut any cell whose cost per deep event is more than 30% above the best cell, and any cell above the user's target; move its budget to the winner. Apply it only when each cell has enough deep events that the gap is bigger than noise; otherwise judge on the next shallower event and say so. |
| Scale steps | Raise budget 20% per step, at least 7 days apart and never faster than one conversion-delay window |
| Stop rule at scale | Cost per deep event 30% above target for 5 days in a row |
| Refresh trigger | 7-day frequency above 3.0, or cost per deep event up 25% on a stable budget |
| Creator videos | Test creator partnership ads as their own cell, judged on the same deep event |
| Claims | Every new claim reviewed before launch; counsel signs off regulated claims |

## Which event to optimise to

Optimise each campaign to the deepest event that happens at least 50 times a week in that campaign. If none does, step one level shallower. If you have to launch on a shallow event, plan to move deeper within 4 weeks. Send deep events server-side where you can.

Example ladders: AI agent: first completed task, then setup complete, then signup. Consumer finance: funded account, then KYC approved, then KYC submitted, then install. Creative tool: paid subscription, then first export, then first generation. B2B: activated account, then qualified lead, then lead.

## Read every cell on cost per deep event

```
Cost per deep event = cost per install (or lead) / (product of each step rate down to the event)
```

Deep events that arrive after the read window count for the cell that drove them; re-read the cell when they land. Show this per cell with blanks where the user has no numbers yet. Always check the trap row: a cell with a cheaper install but a lower step rate can cost more per deep event. Show it.

## Steps

1. Pick the one variable and write the hypothesis in one line ("Showing the finished result first lowers cost per first completed task").
2. Lay out the cells (usually 3-4), equal budget shares.
3. Set the optimisation event with the 50-per-week rule.
4. Decide up front how much budget to hold back for scaling winners. Set budget per cell and the read window with the defaults, scaled to the user's budget. If the budget cannot fund at least 3 cells at the minimum, say so and cut cells rather than thinning budget.
5. Write the kill, scale, stop and refresh rules with the user's numbers.
6. Run a compliance pre-flight for the category (for example Meta's special ad category for financial products, TikTok branded content restrictions, labels for AI-generated people or voices, labels for sped-up demos). List what the user must confirm; this is not legal advice.
7. Plan what happens next: winners get variants (new hooks, lengths, captions cut from the winning footage); learnings feed the next brief.

## Output format

```
HYPOTHESIS: {one line}
OPTIMISATION EVENT: {event} (~{n}/week)  FALLBACK: {shallower event}

| Cell | Concept / variable | Budget share | Review at | Judged on |
|---|---|---|---|---|

RULES: kill {..} / scale {..} / stop {..} / refresh {..}
COMPLIANCE PRE-FLIGHT: {checklist}
WHAT THIS TEST CANNOT TELL YOU: {e.g. too few deep events to separate cells within 30%}
NEXT TEST IF A WINS / IF NOTHING WINS: {..}
```

## Rules

- Do not declare a winner on a handful of deep events. Say the read is early and extend the window.
- Never invent the user's step rates; ask for them or show the calculation with blanks.

## Want this run for you?

Kiko is a New York growth studio that runs paid creative testing with human growth engineers and agents built for each client. See meetkiko.com/paid-ads/.
