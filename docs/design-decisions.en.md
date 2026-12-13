# Design decisions

[简体中文](design-decisions.md) · **English**

[Project home](../README.en.md) · [Metric definitions](evidence-and-gaps.en.md) · [Walkthrough](prototypes.en.md)

## Keep the decision with the work

In chat, a video could be many messages away from its latest revision request. A creator now opens the relevant submission to see its status. A new coach can follow the same history without asking the creator to forward a conversation.

## Give each side a view of the same record

The A1 review queue and the creator’s video page share a review history. A2 payroll and A6 Earnings share one statement per person per cycle. Coaches can work through a batch while creators check their own base pay, bonuses and adjustments.

## Specify when AI can reject a video

Spelling the brand incorrectly and inconsistent audio levels are examples of mandatory checks. A coach handles questions that require judgment. Prompts vary by format and decision criteria. We used structured decisions and reasons, then classified overrides to improve later versions.

Over 1,000 tests showed 90%+ agreement with human decisions. We evaluated the output format and decision quality separately.

## Let staff handle exceptions

The second onboarding release added FAQ support. We grouped recurring questions and identified where staff had to intervene. We compared onboarding time before and after launch and checked individual milestones such as submitting a For You page recording and filming a warm-up video.

## Separate preparation, confirmation and payment

Preparing a cycle took about 10 hours before automation and a few minutes afterwards. Those minutes cover calculation, export and sending statements for confirmation. A transfer can still be pending. Some historical files contain older expiry and zeroing rules. The confirmed departure workflow preserves outstanding payments.

## Check progress daily and decide on a schedule

Automated reports are available throughout the week. Research and backtesting suggested an account review after a little over 20 posts. Coaches use scores as guidance and review progress weekly or every two weeks.

## Retire access in stages

When an engagement ends, access to production materials ends immediately. The creator can still check final earnings. Operations closes the accounts once payment clears. [Walk through a missing adjustment](settlement.html?lang=en).
