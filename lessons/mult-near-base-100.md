# Multiply two numbers near 100 (base method)

**Tier:** pro · **Trigger:** both factors near 100 · **Prerequisite:** complements

Stop multiplying the numbers themselves — work with how far each sits from 100.

```
97 × 96
 97 → −3      96 → −4        (deficits from 100)

 left  = 97 − 4  = 93        (cross-subtract — same as 96 − 3)
 right = 3 × 4   = 12        (product of deficits, 2 digits)

 answer = 93 | 12 = 9312
```

## Examples

| Problem | Deficits | Left \| Right | Answer |
|---------|----------|---------------|--------|
| 97 × 96 | −3, −4 | 93 \| 12 | **9312** |
| 98 × 94 | −2, −6 | 92 \| 12 | **9212** |
| 88 × 97 | −12, −3 | 85 \| 36 | **8536** |

## Watch out

- The right part is **exactly two digits**. If the deficit product exceeds 99 (e.g. 88×88 →
  12×12 = 144), carry the hundreds into the left part.
- Above 100 the numbers have **surpluses**, not deficits — then you cross-**add**.

## Why it matters

This is the "powerful" pro skill: it turns a hard multiplication into one tiny subtraction
plus one tiny product. It [competes with](vertically-crosswise-2digit.md) the general
crosswise method — pick this one whenever both numbers hug 100.
