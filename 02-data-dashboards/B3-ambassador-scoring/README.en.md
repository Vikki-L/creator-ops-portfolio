# B3 · Creator and account scoring

[简体中文](README.md) · **English**

[Project home](../../README.en.md) · [Submission tracking and dashboards](../README.en.md) · [Measurement notes](../../docs/evidence-and-gaps.en.md)

The team needed a consistent basis for reviewing more than 600 creators. The Python model combines post volume, peak and median views, the share of videos reaching 5K, 10K and 100K views, time to the first breakout and stage of development. Keyword rules excluded designated trend and warm-up clips from this scoring analysis.

## How coaches use the results

| Band | Suggested action |
|---|---|
| High | Prioritize coaching. |
| Medium | Continue observing. |
| Low | Discuss gaps and agree on an improvement period. |
| Drop risk | Review whether to continue the engagement. |

Research and backtesting led us to review each account after a little over 20 posts. Coaches use the report weekly or every two weeks and make the final call. Assessment coverage does not establish a count of departures.

## My role

I designed the weights, thresholds and actions, wrote the Python preparation and scoring scripts, generated HTML reports and aligned the recommendations with coach decisions.

## Related modules

[B1 Coach Daily Monitor](../B1-coach-daily-monitor/README.en.md) · [D3 Account research and backtesting](../../04-data-analysis-insights/D3-turbo-insights/README.en.md)

## Historical materials

These files retain their original language and revision. Refer to the current measurement notes for reported results.

- [Problem and context](docs/01-problem-and-context.md)
- [Data insight](docs/02-data-insight.md)
- [Scoring model](docs/03-scoring-model.md)
- [Product integration](docs/04-product-integration.md)
- [Results](docs/05-results.md)
- [Synthetic sample data (CSV)](samples/sample_data.csv)
