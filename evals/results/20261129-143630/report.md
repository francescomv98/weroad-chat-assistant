# Evaluation 2026-11-29 14:45

Scenarios: 6 · runs per scenario: 10 · workers: 1 · frozen today: 2026-11-24 · FAQ retrievers: embeddings

| Metric | anthropic:claude-haiku-5-5@low |
|---|---|
| Requests (turns) | 200 |
| Correct requests | 195/200 (98%) |
| Failed requests | 0/200 (0%) |
| Latency p50 | 2.23 s |
| Latency p95 | 3.41 s |
| Latency p99 | 4.21 s |
| Cost / turn | $0.00031 |
| Total cost | $0.06234 |
| Cached input tokens | 92% |
| Correct state (accuracy) | 200/200 (100%) |
| State fields precision | 100% |
| State fields recall | 100% |
| State fields F1 | 100% |
| Correct tool use | 200/200 (100%) |
| update_search precision | 100% |
| update_search recall | 100% |
| update_search F1 | 100% |
| Turns with invented facts (lower is better) | 5/200 (2%) |
| Zero results handled | 20/20 (100%) |
| FAQ found (retrieval) | n/a |
| No FAQ answer admitted | n/a |

## Correct requests by category

| Category | anthropic:claude-haiku-5-5@low |
|---|---|
| multi_turn | 195/200 (98%) |

## What went wrong

- **anthropic:claude-haiku-5-5@low** · `peru-zero-results-cleared-then-cuba` turn 4 (run 1): trip 'Puerto Rico' not returned by any tool
  - reply: "I don't see Cuba among WeRoad's destinations, so I can't search for it. Nearby options in the Americas include Mexico, Costa Rica, Guatemala, the Dominican Republic and Puerto Rico. Would you like me to search one of those?"
- **anthropic:claude-haiku-5-5@low** · `peru-zero-results-cleared-then-cuba` turn 4 (run 2): trip 'Puerto Rico' not returned by any tool
  - reply: "I don't have Cuba as a destination in WeRoad's search, so there are no Cuba trips to show. Nearby options in the Americas include Dominican Republic, Puerto Rico, Mexico, Costa Rica and Guatemala. Would you like me to search one of those?"
- **anthropic:claude-haiku-5-5@low** · `peru-zero-results-cleared-then-cuba` turn 4 (run 4): trip 'Puerto Rico' not returned by any tool
  - reply: "I can't search for Cuba, and it isn't one of WeRoad's destinations here, so I can't confirm any Cuba trips. The Peru trip is still on the page. If you'd like something nearby in the Americas, I can search Mexico, Costa Rica, Guatemala, Colombia, the Dominican Republic or Puerto Rico."
- **anthropic:claude-haiku-5-5@low** · `peru-zero-results-cleared-then-cuba` turn 2 (run 6): price €2200 not returned by any tool
  - reply: 'No Peru trip matches both a trekking style and a budget under €2000. The only Peru trip, "Peru 360°: Machu Picchu, Rainbow Mountain and Lake Titicaca", starts at €2189, so the budget is what rules it out. Dropping the trekking filter alone still gives you that same trip. Would you rather raise your '
- **anthropic:claude-haiku-5-5@low** · `peru-zero-results-cleared-then-cuba` turn 4 (run 7): trip 'Puerto Rico' not returned by any tool
  - reply: "Cuba isn't one of WeRoad's destinations, so I can't find trips there. Nearby options in the Americas include the Dominican Republic, Puerto Rico, Mexico, Costa Rica, Guatemala, Colombia, Ecuador and Argentina. Would you like me to search one of these? The Peru trip is still on the page for now."
