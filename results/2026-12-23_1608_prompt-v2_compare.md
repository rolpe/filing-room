# Comparison on 80 paired items

Base: 2026-09-27_1616 recency (pipeline) · Other: 2026-12-23_1608 prompt-v2 (pipeline)

| Metric | Base | Other |
|---|---|---|
| Accuracy | 93.6% (73/78; 85.9–97.2) | 96.2% (75/78; 89.3–98.7) |
| Accuracy: numeric | 96.6% (28/29; 82.8–99.4) | 96.6% (28/29; 82.8–99.4) |
| Accuracy: judged | 90.2% (37/41; 77.5–96.1) | 95.1% (39/41; 83.9–98.7) |
| Accuracy: abstain | 100.0% (8/8; 67.6–100.0) | 100.0% (8/8; 67.6–100.0) |
| Citation support (judge: yes, of answered) | 94.0% (63/67; 85.6–97.7) | 98.5% (66/67; 92.0–99.7) |
| Unsupported claims (of answered) | 0.0% (0/67; 0.0–5.4) | 0.0% (0/67; 0.0–5.4) |
| Abstention precision | 61.5% (8/13; 35.5–82.3) | 61.5% (8/13; 35.5–82.3) |
| Abstention recall | 100.0% (8/8; 67.6–100.0) | 100.0% (8/8; 67.6–100.0) |
| Verified but wrong (app status) | 3.1% (2/65; 0.8–10.5) | 0.0% (0/65; 0.0–5.6) |
| Wrong answers caught as To review | 0.0% (0/5; 0.0–43.4) | 0.0% (0/3; 0.0–56.1) |
| False not found | 6.9% (5/72; 3.0–15.2) | 6.9% (5/72; 3.0–15.2) |
| Answer cost per question ($) | 0.0239 (run average over its 80 items) | 0.0249 (run average over its 80 items) |
| Latency mean / median / p90 (s) | 4.5 / 3.8 / 7.3 | 3.6 / 2.7 / 6.7 |
| Model calls / tool calls per question | 1 / 0 | 1 / 0 |
| Questions that hit a limit | 0 | 0 |

Flips: 2 items changed (2 better, 0 worse); too few to tell from noise (sign test p = 0.50).
- Right only in other: RPD:cap_buyback_spend, RPD:mgmt_ceo
- Only partly supported by their quotes (base): BILL:rev_rpo, RPD:rev_total_prior, BILL:comp_bonus_metrics, BILL:cap_buyback_auth
- Only partly supported by their quotes (other): BILL:rev_rpo

Rates show the count and a 95% Wilson interval. Judge cost is not included in answer cost.
