# Agent mode eval changelog

One line per agent-mode eval run (results in results/agent/). The pipeline's runs are in CHANGELOG-evals.md.

| Run | Companies | Items | Change | Acc % | Unsupported % | Abstain P/R | Calls/tools per q | Hit limit | $ per q | $ answer/judge |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-21_1040 agent20 | BILL,RPD | 20 (subset) | first 20-item stratified subset (seed 20261121), default budgets (claude-sonnet-5, medium, {"max_model_calls": 6, "max_tool_calls": 8, "max_tokens": 100000, "repair": false}) | 95.0 | 0.0 | 100.0/100.0 | 3.0/2.4 | 1 | 0.0323 | 0.6458/0.1364 |
| 2026-11-21_1047 agent80 | BILL,RPD | 80 | first full agent-mode eval, default budgets (claude-sonnet-5, medium, {"max_model_calls": 6, "max_tool_calls": 8, "max_tokens": 100000, "repair": false}) | 94.9 | 0.0 | 80.0/100.0 | 2.92/2.24 | 1 | 0.0295 | 2.3628/0.5524 |
| 2026-11-21_1100 HOLDOUT-box | BOX | 40 | held-out company, first and only agent-mode run; prompts/agent.md and budgets unchanged since the 80-item tune-set run (claude-sonnet-5, medium, {"max_model_calls": 6, "max_tool_calls": 8, "max_tokens": 100000, "repair": false}) | 97.4 | 0.0 | 66.7/100.0 | 2.98/2.27 | 1 | 0.0294 | 1.1768/0.2496 |
| 2026-12-23_1607 hybrid13 | BILL,RPD | 13 (subset), 12 escalated | first live hybrid-mode run: the 13 BILL and RPD questions the pipeline left not found in 2026-09-27_1616_recency; prompts and default budgets unchanged (hybrid, claude-sonnet-5, medium, k=8, expand=2, agent step {"max_model_calls": 6, "max_tool_calls": 8, "max_tokens": 100000, "repair": false}) | 76.9 | 0.0 | 70.0/87.5 | 3.92/3.5 (escalated) | 2 | 0.0662 | 0.8601/0.0228 |
| 2026-12-23 regrade | BILL,RPD | 80 | answer-key review: nine hand-drafted answers checked and corrected; recorded answers regraded, not rerun. RPD:cap_buyback_spend also accepts not_found, ✗→✓; agent80 94.9→96.2; BOX unchanged | 96.2 | – | – | – | – | – | 0 |
