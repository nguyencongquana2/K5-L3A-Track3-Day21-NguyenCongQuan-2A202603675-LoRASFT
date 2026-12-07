# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.08 | 0.07 | 1.00 | 947 | 20870 | live |
| base-tool-few | tool | few | 0.28 | 0.27 | 1.00 | 1917 | 13848 | live |
| base-sql-few | sql | few | 0.27 | 0.13 | 0.72 | 471 | 1890 | live |
| adapted-tool-zero | tool | zero | 0.99 | 0.97 | 1.00 | 1055 | 3413 | live |
| adapted-sql-few | sql | few | 0.41 | 0.25 | 0.92 | 471 | 1256 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 13848,
  "adapted": 3413
 },
 "regression": {
  "contract": "sql",
  "base": 0.1333,
  "adapted": 0.25,
  "delta": 0.1167
 }
}
```
