---
name: cac-payback-check
description: Work out creator or paid-channel CAC per activated and per paying user, and payback months with churn. Use when asked "did this creator pay back?" or "what CAC can we afford?"
---

# CAC payback check

Kiko's method for judging a creator sponsorship or paid campaign on what it costs per user who gets value and pays, not per view or install. Published by Kiko (meetkiko.com/skills/cac-payback-check/). Free to use and adapt. Provided as is, with no warranty.

## What you need from the user

Ask for each input. Use the user's own numbers. If they do not have one, say which default you are using and label the result "estimate".

If you cannot ask (for example you are running unattended), make the smallest reasonable assumption, label it ASSUMED in the output, and list every assumption at the end.

| Input | Where it comes from | Kiko default if unknown |
|---|---|---|
| Creator fee or media spend | Contract or ad account | none, required |
| Other campaign costs (product, codes, editing, management) | Budget | 25% of the fee |
| Expected views | Median 30-day views of the creator's last 10 comparable videos | none, required for a forecast |
| Visit rate (visits / views) | Unique link or store campaign link | 1.5% |
| Signup rate (signups / visits) | Product or store analytics | 25% |
| Activation rate (activated / signups) | Product analytics joined to source | 40% |
| Paid conversion within a fixed window (paying / activated) | Billing joined to source | 15% in 30 days |
| ARPU per month | Billing | none, required |
| Gross margin | Finance (hosting, inference, payment and store fees) | 75% |
| Monthly churn of paying users | Billing, same cohort | 5% |

Defaults are Kiko's planning assumptions for software and app products, not benchmarks for the user's market. For a paid campaign, replace the first four rows with spend and installs or leads from the ad account.

The **activation event** is the first moment a new user gets the value the product promises. If the user has not defined one, help them name it before you calculate: it must be something a retained user nearly always does.

## Formulas

```
Total cost C            = fee + other costs
Visits                  = expected views x visit rate
Signups                 = visits x signup rate
Activated               = signups x activation rate
Paying                  = activated x paid conversion rate
Cost per signup         = C / signups
CAC per activated user  = C / activated
CAC per paying user     = C / paying
Monthly gross profit    = ARPU x gross margin   (subtract app store fees first for in-app purchases)
Payback, no churn       = CAC per paying user / monthly gross profit
Payback, churn c        = ln(1 - CAC x c / monthly GP) / ln(1 - c)
Never pays back if        CAC per paying user >= monthly GP / c
```

For a paid campaign, use: cost per deep event = cost per install (or lead) / (product of each step rate down to that event).

For a one-off purchase product, use revenue per purchase x margin as the gross profit and ignore churn.

## Steps

1. Collect inputs. Show them back in a table with the source of each (user, default, or calculated).
2. Calculate every line of the formula block. Show the arithmetic, rounded to cents and to one decimal for months.
3. Run the sanity checks below and list any that fail.
4. Run a sensitivity table on activation rate: the user's rate, 10 percentage points lower and 10 higher, holding every other input constant. Show CAC per paying user and payback for each. CAC is proportional to fee divided by activation rate: halving activation doubles CAC, just as doubling the fee does, so this is usually the most useful table.
5. If payback is slow, diagnose in this order before blaming the creator or the channel: activation rate of creator-sourced users, then paid conversion, then churn of the same cohort.
6. Give a verdict (below).

## Sanity checks

- Views are 30-day views, not lifetime views and not subscriber or follower counts.
- Activation, paid conversion and churn are measured on users from this source only, not the blended product average.
- The paid conversion window is fixed and stated. 7 and 90 days give very different CACs.
- State whether usage rights and ad spend are in the cost. If the video also runs as an ad, calculate that separately.
- Untracked signups: if the user counts "How did you hear about us?" answers, say so in the result.
- On iOS, platform-reported conversions are partial because of App Tracking Transparency. Compare channels on total spend / activated users, backed by a signup survey.
- Annual-plan mix changes revenue per payer. Say if the user has one.
- Assumptions: constant ARPU and churn, no discounting, no revenue from users who never pay, each month's gross profit counted at the end of the month, and churn applied from the second month.

## Verdict

Kiko does not publish a universal payback target: it depends on the user's cash and margin. Ask the user what payback they can afford. If they cannot say, report the months and the never-pays-back ceiling and write "verdict depends on your payback target". Otherwise report:

- **Pays back inside target**: payback with churn is at or under their target.
- **Pays back, too slowly**: payback with churn is longer than target. Name the input that would fix it fastest, using the sensitivity table.
- **Never pays back**: CAC per paying user is at or above monthly GP / churn. Say what activation rate or fee would make it pay back.

## Output format

```
INPUTS (source)
{table}

RESULT
Cost per signup: $   CAC per activated user: $   CAC per paying user: $
Monthly gross profit per payer: $
Payback: {x.x} months with no churn, {x.x} months at {c}% monthly churn  (or: never pays back; ceiling is ${GP/c} per payer)

ACTIVATION SENSITIVITY
| Activation rate | CAC per paying user | Payback with churn |

CHECKS THAT FAILED: {list or none}
VERDICT: {one line}
NEXT MOVE: {one line, the input to fix first}
```

## Rules

- Never fill a required input with a guess. Ask.
- Label every default as a default. A forecast built on defaults is an estimate, not a result.
- Show your arithmetic so the user can check it.

## Want this run for you?

Kiko is a New York growth studio. Human growth engineers and agents built for each client run creator, paid and product growth, and judge every channel on cost per activated user. See meetkiko.com/tools/creator-cac-calculator/.
