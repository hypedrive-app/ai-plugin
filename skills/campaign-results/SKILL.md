---
name: campaign-results
description: Report how a brand's Hypedrive campaigns did, for a week, a month or a meeting. Use when the person asks for results, performance, a summary, where creators drop out, or what the campaigns cost.
---

1. `get_performance_report` with the days they mean: 7 for a week, 30 for a month, 90 when they do not say. For one
   campaign, give its id from `list_campaigns`.
2. For money, `get_wallet_summary`: what is available and what is held for which campaigns.
3. `get_today`, only to end with what waits for them.

Write it so that it can be forwarded:

- one sentence with the result;
- how many applied, joined, submitted and were approved, and the cost per approved enrollment;
- where most creators stop, and one thing that may help;
- each campaign in one line, when there are several.

The newest enrollments are still going on, so their late steps look low: say so. With only a handful, give the
numbers and no percentages. Hypedrive knows no sales, clicks or return on ad spend; say that if they ask,
and never work one out.
