# Evaluation 2026-11-29 08:09

Scenarios: 86 · runs per scenario: 15 · workers: 1 · frozen today: 2026-11-24 · FAQ retrievers: embeddings

| Metric | anthropic:claude-haiku-5-5@low |
|---|---|
| Requests (turns) | 1410 |
| Correct requests | 1410/1410 (100%) |
| Failed requests | 0/1410 (0%) |
| Latency p50 | 2.51 s |
| Latency p95 | 4.37 s |
| Latency p99 | 5.84 s |
| Cost / turn | $0.00031 |
| Total cost | $0.43079 |
| Cached input tokens | 90% |
| Correct state (accuracy) | 750/750 (100%) |
| State fields precision | 100% |
| State fields recall | 100% |
| State fields F1 | 100% |
| Correct tool use | 1410/1410 (100%) |
| update_search precision | 100% |
| update_search recall | 100% |
| update_search F1 | 100% |
| Turns with invented facts (lower is better) | 0/1410 (0%) |
| Zero results handled | 76/76 (100%) |
| FAQ found (retrieval) | 615/615 (100%) |
| No FAQ answer admitted | 180/180 (100%) |

## Correct requests by category

| Category | anthropic:claude-haiku-5-5@low |
|---|---|
| adversarial | 90/90 (100%) |
| dates | 45/45 (100%) |
| faq | 45/45 (100%) |
| faq_body_only | 45/45 (100%) |
| faq_destination | 120/120 (100%) |
| faq_italian | 90/90 (100%) |
| faq_multi_turn | 105/105 (100%) |
| faq_near_miss | 60/60 (100%) |
| faq_no_answer | 105/105 (100%) |
| faq_other_language | 45/45 (100%) |
| faq_paraphrase | 210/210 (100%) |
| multi_turn | 90/90 (100%) |
| off_topic | 30/30 (100%) |
| refine | 165/165 (100%) |
| trip_details | 15/15 (100%) |
| vague | 105/105 (100%) |
| zero_results | 45/45 (100%) |

## What went wrong

Nothing: every turn passed every check.
