# Subtract from a power of 10

**Tier:** foundation · **Trigger:** subtracting from 10, 100, 1000, 10000 …

Subtracting from a round power of 10 normally means a chain of borrows. There's a faster way
that needs no borrowing at all:

> **All digits from 9, the last digit from 10.**

## How it works

1000 has three zeros, so look at the three digits of what you're subtracting.

```
1000 − 364
        9−3 = 6
        9−6 = 3
       10−4 = 6   ← last digit from 10
       ----------
            636
```

Every digit except the last is taken from 9; only the final digit is taken from 10. No
borrowing, left to right.

## Examples

| Problem | Thought | Answer |
|---------|---------|--------|
| 1000 − 364 | 6, 3, 6 | **636** |
| 10000 − 4825 | 5, 1, 7, 5 | **5175** |

## Watch out

If the number ends in 0 (e.g. 1000 − 360), the "last from 10" applies to the last
**non-zero** digit: 6 → 4 in the tens place, trailing 0 stays → 640.

## Why it matters

This is the engine behind the **base method** for multiplying numbers near 100 — learn it
first.
