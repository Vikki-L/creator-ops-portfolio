# A3 · AI video review

[简体中文](README.md) · **English**

[Project home](../../README.en.md) · [Coach and creator workspaces](../README.en.md) · [Measurement notes](../../docs/evidence-and-gaps.en.md)

Manual checks took time, and reviewers sometimes applied the same rule differently. The system identifies the content type, loads the relevant template rules and checks the required dimensions.

## Decision boundaries

AI can directly reject a misspelled brand name or inconsistent audio levels. A coach handles cases that need judgment. Creators see the result and feedback with their submission.

Prompts include decision criteria, counterexamples and a self-check. We evaluate structured output separately from the quality of the decision. Human overrides and misclassifications enter an error library to guide the next prompt version.

Across more than 1,000 tests, **AI and human decisions agreed in 90%+ of cases**.

## My role

I designed and revised the prompts, prototyped Prompt Studio, organized error cases and worked with engineering on integration.

## Related modules

[A1 Videos & Review](../A1-videos-review/README.en.md) · [B6 Creator submission tracking](../../02-data-dashboards/B6-creator-submission-pipeline/README.en.md)

## Historical materials

These files retain their original language and revision. Refer to the current measurement notes for reported results.

- [Problem and context](docs/01-problem-and-context.md)
- [System design](docs/02-system-design.md)
- [Anti hallucination](docs/03-anti-hallucination.md)
- [Badcase feedback loop](docs/04-badcase-feedback-loop.md)
- [Results](docs/05-results.md)
- [Prompt pattern example](samples/prompt-pattern-example.md)
