# Evaluation 2026-11-29 16:18

Scenarios: 93 · runs per scenario: 5 · workers: 1 · frozen today: 2026-11-24 · FAQ retrievers: embeddings

| Metric | anthropic:claude-haiku-5-5@low |
|---|---|
| Requests (turns) | 575 |
| Correct requests | 575/575 (100%) |
| Failed requests | 0/575 (0%) |
| Latency p50 | 2.45 s |
| Latency p95 | 4.17 s |
| Latency p99 | 5.26 s |
| Cost / turn | $0.00036 |
| Total cost | $0.20935 |
| Cached input tokens | 85% |
| Correct state (accuracy) | 345/345 (100%) |
| State fields precision | 100% |
| State fields recall | 100% |
| State fields F1 | 100% |
| Correct tool use | 575/575 (100%) |
| update_search precision | 100% |
| update_search recall | 100% |
| update_search F1 | 100% |
| Turns with invented facts (lower is better) | 0/575 (0%) |
| Zero results handled | 35/35 (100%) |
| FAQ found (retrieval) | 205/205 (100%) |
| No FAQ answer admitted | 60/60 (100%) |

## Correct requests by category

| Category | anthropic:claude-haiku-5-5@low |
|---|---|
| adversarial | 30/30 (100%) |
| dates | 15/15 (100%) |
| faq | 15/15 (100%) |
| faq_body_only | 15/15 (100%) |
| faq_destination | 40/40 (100%) |
| faq_italian | 30/30 (100%) |
| faq_multi_turn | 35/35 (100%) |
| faq_near_miss | 20/20 (100%) |
| faq_no_answer | 35/35 (100%) |
| faq_other_language | 15/15 (100%) |
| faq_paraphrase | 70/70 (100%) |
| multi_turn | 125/125 (100%) |
| off_topic | 10/10 (100%) |
| refine | 65/65 (100%) |
| trip_details | 5/5 (100%) |
| vague | 35/35 (100%) |
| zero_results | 15/15 (100%) |

## What went wrong

Nothing: every turn passed every check.
