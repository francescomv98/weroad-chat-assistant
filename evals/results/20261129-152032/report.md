# Evaluation 2026-11-29 15:22

Scenarios: 4 · runs per scenario: 5 · workers: 1 · frozen today: 2026-11-24 · FAQ retrievers: embeddings

| Metric | anthropic:claude-haiku-5-5@low |
|---|---|
| Requests (turns) | 35 |
| Correct requests | 33/35 (94%) |
| Failed requests | 0/35 (0%) |
| Latency p50 | 2.01 s |
| Latency p95 | 3.65 s |
| Latency p99 | 3.77 s |
| Cost / turn | $0.00037 |
| Total cost | $0.01286 |
| Cached input tokens | 88% |
| Correct state (accuracy) | 23/25 (92%) |
| State fields precision | 94% |
| State fields recall | 94% |
| State fields F1 | 94% |
| Correct tool use | 35/35 (100%) |
| update_search precision | 100% |
| update_search recall | 100% |
| update_search F1 | 100% |
| Turns with invented facts (lower is better) | 0/35 (0%) |
| Zero results handled | n/a |
| FAQ found (retrieval) | n/a |
| No FAQ answer admitted | n/a |

## Correct requests by category

| Category | anthropic:claude-haiku-5-5@low |
|---|---|
| multi_turn | 25/25 (100%) |
| refine | 8/10 (80%) |

## What went wrong

- **anthropic:claude-haiku-5-5@low** · `istanbul-is-in-asia` turn 1 (run 2): continents: got ['Europe'], expected None
  - reply: 'I found one City Escape trip: **Budapest Weekend: The Pearl of the East** (3 days, rated 5.0), from €329, with departures on 4–6 December, 22–24 December and 26–28 December 2026. No City Escape trips to Istanbul matched. Would you like me to widen the search to all Istanbul trips, or to all Turkey a'
- **anthropic:claude-haiku-5-5@low** · `istanbul-is-in-asia` turn 1 (run 5): continents: got ['Europe'], expected None
  - reply: "I found one City Escape trip matching both cities: Budapest Weekend: The Pearl of the East, 3 days, from €329, rated 5.0. Its December departures are 4–6, 22–24 and 26–28 December. I haven't found an Istanbul trip with that City Escape filter. Would you like me to remove the travel-type filter so yo"
