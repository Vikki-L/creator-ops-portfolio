# System overview

[简体中文](system-overview.md) · **English**

[Project home](../README.en.md) · [Module map](module-map.en.md) · [Handoffs](workflows.en.md)

![Six stages from onboarding to pay review, followed by the steps for ending an engagement.](system-map.en.png)

[Enlarge the map](system-map.en.svg) · [Five prototype screens](prototypes.en.md) · [Interactive tour](tour.html?lang=en)

For the offline tour, open tour.html in a browser and keep the adjacent files and screens folder together. For online reading, use the illustrated walkthrough.

## Who uses it?

The brand ran its own UGC program, working with over 600 creators in total and about 200 active at the peak. Submissions, feedback and pay confirmation moved from Slack, Discord, WhatsApp and spreadsheets into the platform. The team also used bots, dashboards and analysis tools in day-to-day operations.

| Role | Work | Modules |
|---|---|---|
| Creator | Choose a script, submit videos, review feedback, check performance and confirm or question earnings | A1, A6, template library and personal overview |
| Coach | Review content, follow up on progress and make periodic coaching decisions | A1, B1, B3, C2 |
| Operations | Oversee teams, maintain templates and adjust program rules | B1, B2, B3, B4 |
| Onboarding staff | Resolve identity, access and FAQ issues the bot cannot handle | C1, D2 |
| Finance | Check batches, make payments and record outcomes | A2, using the same statements creators see in A6 |

## A typical cycle

1. **Join.** The [onboarding bot](../03-ai-workflow-automation/C1-onboarding-bot/README.en.md) guides identity checks and answers routine questions. Staff resolve exceptions and improve the FAQ.
2. **Plan and film.** A coach checks [template performance](../02-data-dashboards/B4-template-dashboard/README.en.md) by platform and creator. The creator selects a script and films a video.
3. **Submit and revise.** AI can reject a clear breach of a mandatory rule. The coach reviews anything requiring judgment and leaves [feedback on the relevant version](../01-coach-creator-dual-platform/A1-videos-review/README.en.md).
4. **Track publication.** The creator adds post links. [Submission records](../02-data-dashboards/B6-creator-submission-pipeline/README.en.md) connect each post to a video, account, platform and date for reporting, template analysis and pay.
5. **Assess.** Coaches can check reports daily. Weekly or fortnightly reviews combine [account scores](../02-data-dashboards/B3-ambassador-scoring/README.en.md) with observed performance. Coaches decide how to proceed.
6. **Confirm earnings.** Each creator gets one itemized statement per cycle. [Earnings](../01-coach-creator-dual-platform/A6-creator-earnings/README.en.md) lets them confirm or raise an issue. The team tracks exports and payment outcomes separately.

Some links arrive after publication. Assessment and pay schedules can run independently. At departure, revoke production access immediately, pay outstanding amounts on schedule and then disable the related accounts.

## What stays connected?

| Record | Why keep it? | Important distinctions |
|---|---|---|
| Creator and coach | A new coach needs the prior context | Current assignment and past follow-ups |
| Video and posts | A single video can appear on several platforms | Source video, submission versions and individual posts |
| Review | Both parties need the right feedback | AI result, coach decision and revision history |
| Pay statement | Confirm the same amount on both sides | Base pay, view bonus, reward, adjustment, confirmation and payment |
| Account and template | Compare what worked and for whom | Post volume, performance, evaluation stage and decision |
| Departure | Work ends before final payment may clear | Engagement, production access, pay status and account access |

This is a conceptual description. The [project index](module-map.en.md) connects the original A–D directories. The [archive notes](consolidation.en.md) identify which materials are historical. I owned product design, prompts, research and analysis scripts. Engineering built and deployed the system.
