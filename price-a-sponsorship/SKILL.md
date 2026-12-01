---
name: price-a-sponsorship
description: Check whether a creator's sponsorship quote is fair. Converts the fee to an implied CPM on median views, unbundles rights and exclusivity, and drafts a counter. Use when you get a creator quote.
---

# Price a sponsorship

Kiko's method for judging a creator's quote and deciding what to counter with. Published by Kiko (meetkiko.com/skills/price-a-sponsorship/). Free to use and adapt. Provided as is, with no warranty.

## What you need from the user

1. The quote: total fee and exactly what it includes (format, number of deliverables, usage rights, exclusivity, raw footage, review rounds).
2. The creator and platform, and the format (integration, dedicated video, short, newsletter, podcast read).
3. The creator's recent views. Best: the views of their last 10 long-form videos 30 days after publishing, or their last 20 short videos. For a newsletter, subscribers as stated by the publisher; for a podcast, downloads per episode at 30 days as stated by the host.
4. The product category, and whether timing is special (a launch week).
5. Optional: what the user has paid comparable creators, and their activation rate and revenue per user (for step 6).

If you can browse, read the creator's channel for recent views. Never use subscriber or follower counts as expected views. Never invent a benchmark: if you cite a rate range, name its source and date, or say you do not have one.

If you cannot ask (for example you are running unattended), make the smallest reasonable assumption, label it ASSUMED in the output, and list every assumption at the end.

## Steps

1. **Unbundle the quote.** List every item. If the creator gave one total, ask them for an itemized price. Until then, estimate the split with the common starting terms in step 5 and label every estimated line ESTIMATED. Price the base deliverable on its own. Usage rights, exclusivity, raw footage and extra deliverables each change the price and make quotes impossible to compare until they are split out.
2. **Expected views.** Median, not average, of the recent posts above (with an even count, the average of the middle two). Plan on the median, never on the best post.
3. **Implied CPM.**
   ```
   Implied CPM = base fee / expected views x 1,000
   Fair fee band = (expected views / 1,000) x CPM range you trust
   ```
   Build the CPM range from what the user paid comparable creators for the same package. With only one comparable, use it as the anchor: anything above it needs a reason.
4. **Compare.** Against what the user has paid before, then against a public benchmark for the category and format if they have one or you can find one with a date. Third-party reports disagree; prefer medians over averages, and prefer managed-deal data for creators with 100K+ views and marketplace data for seeding many small creators.
5. **Price the extras with common starting terms**:
   | Item | Common starting point |
   |---|---|
   | Paid usage and creator-handle ads (Spark Ads, Partnership Ads) | 90 days included in the base fee |
   | Each extra 90 days of paid usage | 25% of the content fee (typically 20-30%) |
   | Exclusivity | None by default; when needed, 30 days, up to 3 named direct competitors, 15% of the fee. For longer, ask whether it is really needed before pricing it. |
   | Dedicated video vs integration | Priced higher; ask for the integration price too |
   | Bundle of several deliverables | Should cost less than the sum of single posts |
   | Credits for AI product demos | Budget separately from the fee |
   These are Kiko's starting terms, not market rates.
6. **Convert to cost per activated user.** Implied CPM tells you if the price is in line; cost per activated user tells you if it is worth it. Use: fee / (views x visit rate x signup rate x activation rate). If the user lacks these rates, say so; the `cac-payback-check` skill covers this in full.
7. **Decide and counter.** Unless the user has their own bands, use these rules of thumb: in range = at or below the anchor or top of the fair band; above range = up to 1.5x; far above = more than 1.5x. Never counter above the user's own comparable CPM without a stated reason.
   - In range: accept, or ask for one extra (raw footage, a second short cut-down) instead of a discount.
   - Above range: ask what justifies it (launch timing, rights, exclusivity). If nothing does, counter at the top of the fair band and offer a smaller first deliverable.
   - Way above range: offer a paid test of one deliverable, or pass.

## Payment structure

- Start with a flat fee. Paying per install or signup moves the risk to the creator; creators with steady views prefer flat or hybrid.
- Move proven creators to flat plus affiliate or performance bonus once you know their numbers.
- In finance and investing, ask counsel before any performance pay; never pay per funded account in investing. Not legal advice.

## Output format

```
QUOTE: ${fee} for {what it includes}
UNBUNDLED: base deliverable ${x} | rights ${x} | exclusivity ${x} | other ${x}
EXPECTED VIEWS: {median} (last {n} posts, {source})
IMPLIED CPM: ${x}   COMPARED WITH: {user's past deals / named benchmark with date / none available}
COST PER ACTIVATED USER: ${x} (or: needs your visit, signup and activation rates)
VERDICT: In range / Above range / Far above range
COUNTER: {one paragraph the user can send, polite, with the number and the reason}
```

## Rules

- Never publish or pass on a creator's rates.
- Every benchmark carries its source and date, or is not used.
- Do not round views up or use lifetime views.

## Want this run for you?

Kiko is a New York growth studio that prices, books and runs creator programs with human growth engineers and agents built for each client. See meetkiko.com/resources/creator-rates-ai-developer-tools/.
