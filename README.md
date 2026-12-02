# Kiko skills for creator marketing and growth

Ten free Claude skills from [Kiko](https://meetkiko.com/), a New York growth studio. Each one does a single creator marketing or growth job the way Kiko's team does it: vet a creator, price a quote, write a brief, plan a test.

They contain method only. No data, no accounts and no setup beyond installing the skill.

## The skills

| Skill | What it does | Guide and example run |
|---|---|---|
| [activation-audit](activation-audit/SKILL.md) | Audit product activation: define the activation event, check it predicts retention, map where new users drop, and rank experiments with holdouts. Use when signups grow but few users stick. | [meetkiko.com/skills/activation-audit/](https://meetkiko.com/skills/activation-audit/) |
| [cac-payback-check](cac-payback-check/SKILL.md) | Work out creator or paid-channel CAC per activated and per paying user, and payback months with churn. Use when asked "did this creator pay back?" or "what CAC can we afford?" | [meetkiko.com/skills/cac-payback-check/](https://meetkiko.com/skills/cac-payback-check/) |
| [creative-test-plan](creative-test-plan/SKILL.md) | Plan a paid social creative test on Meta or TikTok: cells, one variable, budget per concept, read window, kill and scale rules, and the event to optimise to. Use before launching new ad creative. | [meetkiko.com/skills/creative-test-plan/](https://meetkiko.com/skills/creative-test-plan/) |
| [hook-analysis](hook-analysis/SKILL.md) | Analyse the first seconds of a creator video or ad: hook type, what the viewer sees and hears, proof, claim risk and who it attracts. Use before posting or when an ad gets views but no users. | [meetkiko.com/skills/hook-analysis/](https://meetkiko.com/skills/hook-analysis/) |
| [plan-a-creator-cohort](plan-a-creator-cohort/SKILL.md) | Plan a first creator program: how many creators, which roles, timeline, tracking and the scale-or-cut rules agreed before launch. Use when starting creator marketing or a creator-led launch. | [meetkiko.com/skills/plan-a-creator-cohort/](https://meetkiko.com/skills/plan-a-creator-cohort/) |
| [price-a-sponsorship](price-a-sponsorship/SKILL.md) | Check whether a creator's sponsorship quote is fair. Converts the fee to an implied CPM on median views, unbundles rights and exclusivity, and drafts a counter. Use when you get a creator quote. | [meetkiko.com/skills/price-a-sponsorship/](https://meetkiko.com/skills/price-a-sponsorship/) |
| [review-a-creator-submission](review-a-creator-submission/SKILL.md) | Review a creator's draft video or post before it goes live. Checks facts, claims and disclosure against the brief and returns pass, fix or stop with timestamped notes. Use on any sponsored draft. | [meetkiko.com/skills/review-a-creator-submission/](https://meetkiko.com/skills/review-a-creator-submission/) |
| [usage-rights-check](usage-rights-check/SKILL.md) | Check or draft creator usage rights and whitelisting terms (Spark Ads, Partnership Ads): term, edits, exclusivity, codes and end dates. Use before signing a creator contract. | [meetkiko.com/skills/usage-rights-check/](https://meetkiko.com/skills/usage-rights-check/) |
| [vet-a-creator](vet-a-creator/SKILL.md) | Vet a creator before you sponsor them. Scores fit 1-5 on six criteria from public evidence and returns shortlist, maybe or pass. Use when asked "is this creator a good fit?" | [meetkiko.com/skills/vet-a-creator/](https://meetkiko.com/skills/vet-a-creator/) |
| [write-a-creator-brief](write-a-creator-brief/SKILL.md) | Write a two-page creator brief for a sponsored video: one viewer, one task, a tested demo path, claims, disclosure, tracking, deliverables and usage rights. Use when briefing a creator. | [meetkiko.com/skills/write-a-creator-brief/](https://meetkiko.com/skills/write-a-creator-brief/) |

The full library, with a worked example for each skill, is at [meetkiko.com/skills/](https://meetkiko.com/skills/).

## Install

**Claude Code.** Copy a skill folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project):

```bash
git clone https://github.com/DannyQuick/kiko-public-skills.git kiko-skills && cp -R kiko-skills/vet-a-creator ~/.claude/skills/
```

**Claude.ai and the Claude desktop app.** Download the zip from the skill's page on meetkiko.com, then open Customize, Skills, and upload it. Turn on code execution if it is off.

**Claude API.** Upload the folder with the Skills API and reference the skill in your Messages request's container, with the code execution tool on.

Then ask Claude for the job in plain words, for example "is this creator a good fit for our app?" Claude loads the skill when your request matches its description.

## Terms

MIT licence, see [LICENSE](LICENSE). Free to use, adapt and share, including at work; keep the copyright notice when you pass a skill on. Provided as is, with no warranty. Nothing here is legal advice.

## Questions

Open an issue, or see [meetkiko.com](https://meetkiko.com/).
