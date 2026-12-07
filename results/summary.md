# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.12 | 0.07 | 1.00 | 946 | 14912 | live |
| base-tool-few | tool | few | 0.29 | 0.28 | 1.00 | 1916 | 13505 | live |
| base-sql-few | sql | few | 0.28 | 0.17 | 0.66 | 471 | 1815 | live |
| adapted-tool-zero | tool | zero | 0.99 | 0.98 | 1.00 | 1056 | 3415 | live |
| adapted-sql-few | sql | few | 0.38 | 0.32 | 1.00 | 471 | 1349 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2833,
  "adapted": 0.9833
 },
 "tokens_per_solved": {
  "base_best": 13505,
  "adapted": 3415
 },
 "regression": {
  "contract": "sql",
  "base": 0.1667,
  "adapted": 0.3167,
  "delta": 0.15
 }
}
```
