# Coach × Creator · Running a brand’s UGC program

[简体中文](README.md) · **English**

A creator has revised a video twice. Which comment still needs work? Another creator has left the program but is missing a bonus. Where can they check their final pay?

At our peak, about **200 creators** were active at once. We tracked roughly **2,000 posts a week** across TikTok, Instagram and YouTube. Creators shared links, asked for updates and checked earnings in Slack, Discord and WhatsApp. Coaches, the people responsible for guiding creators, had to piece together decisions from messages and spreadsheets.

We attached each review to a video version and put all earnings for a pay period on one statement. A creator could find the latest feedback, and a new coach could pick up where the previous one left off. A bot handled common questions and routed exceptions to staff.

The team used the platform, bots, dashboards and analysis tools in a brand-run user-generated content (UGC) program that reached **600+ creators** over time. This repository shares the product design, operating decisions and anonymized examples for other teams.

[Five prototype screens](docs/prototypes.en.md) · [How the 14 modules fit together](docs/module-map.en.md) · [Interactive tour](docs/tour.html?lang=en)

## What changed after rollout?

| Task | Before | After |
|---|---|---|
| Prepare statements for about 200 creators per cycle | About 10 hours to calculate earnings, organize the files and contact creators individually | **A few minutes** to calculate, export and send statements for review. Payment happens separately. |
| Resolve discrepancies | Coaches explained amounts in individual chats | Creators checked line items in Earnings. Pay disputes **fell 80%**. |
| Follow up each day | Coaches checked individual accounts and searched message histories | Automated reports showed progress and performance together. Each coach saved an estimated **3–5 hours a day**. |
| Onboard creators | Staff guided each new creator and answered recurring questions | The onboarding bot reached a reported **95% automation rate**, with staff handling exceptions. |
| Check submissions | People checked each video manually | AI could reject clear violations of mandatory rules. AI and human decisions agreed in **90%+** of over 1,000 tests. |

These are results and observations from the original program. Each platform post counts separately, even when several posts share one video. [Metric definitions and limitations](docs/evidence-and-gaps.en.md)

## How do coaches and creators work together?

[![Six stages from onboarding through statement review. After departure, the team revokes script access, settles pay and then disables accounts.](docs/system-map.en.png)](docs/system-map.en.svg)

**Why can a video pass an AI check and still need work?** In the [prototype walkthrough](docs/prototypes.en.md), Mia fixes the opening on her second attempt. Her coach now wants her to hold the final shot for two more seconds. With feedback attached to each version, the next reviewer knows exactly what to check.

[Enlarge the workflow map](docs/system-map.en.svg) · [Roles and records](docs/system-overview.en.md) · [Handoffs](docs/workflows.en.md)

## A video took off. Is the script worth using again?

When a creator picks a script, the submission form carries its template code. Coaches can look up that code in [Coach Daily Monitor](02-data-dashboards/B1-coach-daily-monitor/README.en.md), then use the [Template Dashboard](02-data-dashboards/B4-template-dashboard/README.en.md) to compare results across creators and platforms.

If several creators do well with the same opening, keep it and test a different setting. If one creator accounts for most of the hits, review their pacing and demonstration before assigning the script more widely. Coaches can retire a script after several weak periods.

[Compare three sample scripts](docs/prototypes.en.md#which-scripts-should-the-team-reuse) · [Try the script review demo](docs/script-review.html?lang=en)

## What happens to a missing payment after a creator leaves?

Closing all access immediately would leave the creator unable to check their last statement. **We revoked access to scripts and production materials immediately, kept the regular pay schedule and disabled accounts only after the final balance cleared.**

[![Mia has left the program. Script access has ended, the statement is under review and her accounts remain active.](docs/settlement.en.png)](docs/settlement.html?lang=en)

In this fictional example, Mia flags a missing $20 from the previous cycle. Her coach adds it to the same statement. Mia confirms the revised $260 total, and finance still sees a payment due. Only after finance records a successful transfer does operations close the accounts.

[Try the final pay demo](docs/settlement.html?lang=en). To run the tour and demos locally, keep the docs folder together and open [tour.html](docs/tour.html?lang=en) in a browser. Choose **English** in the header. The walkthroughs use fictional examples and run offline.

## What can another brand try first?

| If your team keeps running into this | Try this | Check whether it helped |
|---|---|---|
| New creators repeat the same questions | Start with a FAQ drawn from past conversations and let people escalate unresolved questions | Compare time to onboard before and after launch. Check the For You page recording and warm-up video steps separately. |
| Creators have to chase feedback | Keep submissions, comments and follow-up reviews with the video | Ask a different coach to find the current version, prior feedback and next action. |
| Bonuses need repeated explanations | Show base pay, view bonuses, rewards and corrections on one statement per creator per cycle | Measure preparation time, disputes and payment outcomes separately. |

### Where do coaches use their judgment?

**Video review.** AI can reject a misspelled brand name or inconsistent audio levels. Coaches handle decisions that need context. They use overrides and error cases to refine review prompts.

**Account development.** Reports are available daily. Coaches review accounts weekly or every two weeks to decide where to invest time. After studying and backtesting our own accounts and those of established UGC competitors, we typically reviewed an account after a little over 20 posts. Each brand can test that timing against its own history.

## My role

I designed the requirements, prototypes, business rules, handoffs and AI review prompts. I also conducted the research and backtests, built the analysis framework and wrote supporting Python scripts. The engineering team built and deployed the production system.

## Explore the project

| Work | Modules |
|---|---|
| Onboarding and questions | [C1 Onboarding Bot](03-ai-workflow-automation/C1-onboarding-bot/README.en.md) · [D2 Onboarding analysis](04-data-analysis-insights/D2-onboarding-analysis/README.en.md) |
| Submissions and feedback | [B6 Submission tracking](02-data-dashboards/B6-creator-submission-pipeline/README.en.md) · [A1 Video review](01-coach-creator-dual-platform/A1-videos-review/README.en.md) · [A3 AI checks](01-coach-creator-dual-platform/A3-ai-video-review/README.en.md) |
| Earnings and payment | [A2 Coach payroll](01-coach-creator-dual-platform/A2-internal-payroll/README.en.md) · [A6 Creator Earnings](01-coach-creator-dual-platform/A6-creator-earnings/README.en.md) |
| Daily operations and coaching | [B1 Coach Daily Monitor](02-data-dashboards/B1-coach-daily-monitor/README.en.md) · [B3 Account scoring](02-data-dashboards/B3-ambassador-scoring/README.en.md) · [C2 Coach Assistant](03-ai-workflow-automation/C2-coach-assistant-bot/README.en.md) |
| Content strategy and research | [B4 Template performance](02-data-dashboards/B4-template-dashboard/README.en.md) · [B2 Competitor research](02-data-dashboards/B2-competitor-monitor/README.en.md) · [D1 Video performance](04-data-analysis-insights/D1-video-effectiveness/README.en.md) · [D3 Backtesting](04-data-analysis-insights/D3-turbo-insights/README.en.md) |

[System overview](docs/system-overview.en.md) · [Module map](docs/module-map.en.md) · [Design decisions](docs/design-decisions.en.md) · [Sources](docs/consolidation.en.md)

The original module IDs keep older references working. The 25 historical files from five public repositories retain their source languages and versions. Full specifications, original prototypes, production code and raw business data remain private.

By [LIU Zibing / Vikki](https://github.com/Vikki-L)
