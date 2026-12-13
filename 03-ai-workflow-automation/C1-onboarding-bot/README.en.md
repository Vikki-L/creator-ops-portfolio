# C1 · Onboarding Bot

[简体中文](README.md) · **English**

[Project home](../../README.en.md) · [Workflow automation](../README.en.md) · [Measurement notes](../../docs/evidence-and-gaps.en.md)

Staff used to collect names in direct messages, add creators to groups, update their status and answer the same questions repeatedly. Moving to Discord meant we could no longer rely on an email address to identify a new member.

## The first five steps

The bot checks a single-use invitation code, sets the nickname, assigns a role, opens a private channel and sends a welcome message. Codes expire after 30 days. Saved progress allows work to resume after an interruption. The bot also coordinates status with recruiting.

## FAQ improvements

We analyzed historical messages, grouped recurring questions and identified where a person had to step in. The second release added FAQ support with a handoff to staff for unresolved issues. We compared total onboarding time and individual milestones before and after launch.

The reported automation rate was **95%**. See the [scope of the metric](../../docs/evidence-and-gaps.en.md) before interpreting it.

## My role

I designed the onboarding flow, identity and recovery rules, FAQ analysis and second-release requirements. Engineering deployed the bot.

## Related modules

[D2 Onboarding analysis](../../04-data-analysis-insights/D2-onboarding-analysis/README.en.md) · [C2 Coach Assistant](../C2-coach-assistant-bot/README.en.md)

## Historical materials

These files retain their original language and revision. Refer to the current measurement notes for reported results.

- [Problem and context](docs/01-problem-and-context.md)
- [Bot design](docs/02-bot-design.md)
- [Data pipeline](docs/03-data-pipeline.md)
- [Results](docs/04-results.md)
