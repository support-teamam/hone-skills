# Multiply a 2-digit number by 11

**Tier:** starter · **Trigger:** 11 × any 2-digit number

> **Split the digits apart and drop their sum in the middle.**

```
11 × 45
 4 _ 5        (pull the digits apart)
 4 (4+5) 5
 = 495
```

## Examples

| Problem | Thought | Answer |
|---------|---------|--------|
| 11 × 45 | 4 \| 9 \| 5 | **495** |
| 11 × 63 | 6 \| 9 \| 3 | **693** |
| 11 × 78 | 7 \| 15 \| 8 → carry → 8 \| 5 \| 8 | **858** |

## Watch out

When the middle sum is 10 or more, **carry** the 1 left. This is the #1 mistake: 78 → the
middle is 15, so carry to make 858, not "7158".

## Why it matters

It's a fast lane for one column of the general
[vertically-and-crosswise](vertically-crosswise-2digit.md) method.
