# Square a number ending in 5

**Tier:** starter · **Trigger:** the number ends in 5

> **Take the front part `n`, compute `n × (n+1)`, then write `25`.**

```
35²  →  3 × 4 = 12  →  1225
65²  →  6 × 7 = 42  →  4225
85²  →  8 × 9 = 72  →  7225
```

## Examples

| Problem | Thought | Answer |
|---------|---------|--------|
| 35² | 3×4=12, then 25 | **1225** |
| 65² | 6×7=42, then 25 | **4225** |
| 85² | 8×9=72, then 25 | **7225** |

## Watch out

Always append **two** digits — `25`, never just `5`.

## Why it matters

A clean special case of [vertically-and-crosswise](vertically-crosswise-2digit.md): the
"crosswise" middle term collapses because both middle products are equal.
