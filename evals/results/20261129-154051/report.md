# Evaluation 2026-11-29 15:44

Scenarios: 21 · runs per scenario: 2 · workers: 1 · frozen today: 2026-11-24 · FAQ retrievers: embeddings

| Metric | anthropic:claude-haiku-5-5@low |
|---|---|
| Requests (turns) | 76 |
| Correct requests | 76/76 (100%) |
| Failed requests | 0/76 (0%) |
| Latency p50 | 2.17 s |
| Latency p95 | 3.39 s |
| Latency p99 | 3.63 s |
| Cost / turn | $0.00041 |
| Total cost | $0.03117 |
| Cached input tokens | 82% |
| Correct state (accuracy) | 72/72 (100%) |
| State fields precision | 100% |
| State fields recall | 100% |
| State fields F1 | 100% |
| Correct tool use | 76/76 (100%) |
| update_search precision | 100% |
| update_search recall | 100% |
| update_search F1 | 100% |
| Turns with invented facts (lower is better) | 0/76 (0%) |
| Zero results handled | 4/4 (100%) |
| FAQ found (retrieval) | n/a |
| No FAQ answer admitted | n/a |

## Correct requests by category

| Category | anthropic:claude-haiku-5-5@low |
|---|---|
| multi_turn | 50/50 (100%) |
| refine | 26/26 (100%) |

## What went wrong

Nothing: every turn passed every check.
