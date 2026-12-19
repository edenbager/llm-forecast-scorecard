# Prediction-scoring report

4 weeks = pipeline check, not proof. A 5-point edge likely needs 1+ year.

Log counts (all versions): ok 13, invalid 0, no data 0, no run 12, late 0, split 0, budget 0
Versions tried: v1, v2
API spend this month (estimate from token counts): $0.0012 of $0.25 budget

## Prompt version v1

- n_days: 1, calls scored: 10
- Hit rate (each on its own calls that picked a side): LLM 0.333 (n=6); base_rate 0.625 (n=8); coin flip 0.500
- Brier: LLM 0.251, base_rate 0.252, always 0.5: 0.250
- Main result: mean per-day (LLM Brier - base_rate Brier) -0.001; interval needs 20+ days

Calibration (p_up buckets):

| bucket | n | mean p_up | share up |
|---|---|---|---|
| <0.45 | 0 | hidden (n < 30) | hidden (n < 30) |
| 0.45-0.55 | 10 | hidden (n < 30) | hidden (n < 30) |
| >0.55 | 0 | hidden (n < 30) | hidden (n < 30) |

## Prompt version v2

- n_days: 10, calls scored: 100
- Hit rate (each on its own calls that picked a side): LLM 0.523 (n=44); base_rate 0.464 (n=97); coin flip 0.500
- Brier: LLM 0.253, base_rate 0.253, always 0.5: 0.250
- Main result: mean per-day (LLM Brier - base_rate Brier) -0.000; interval needs 20+ days

Calibration (p_up buckets):

| bucket | n | mean p_up | share up |
|---|---|---|---|
| <0.45 | 7 | hidden (n < 30) | hidden (n < 30) |
| 0.45-0.55 | 92 | 0.495 | 0.500 |
| >0.55 | 1 | hidden (n < 30) | hidden (n < 30) |
