# Cube root of a perfect cube (in seconds)

**Tier:** pro · **Trigger:** a perfect cube of a 2-digit number · **Source:** crawled from
Brain Station ("Cube Root of Any Number in 5 seconds")

Two independent lookups give the two digits of the answer — no calculation in between.

## The last-digit table

Cubes have a one-to-one last digit, and most are self-evident:

| cube ends in | 0 | 1 | 8 | 7 | 4 | 5 | 6 | 3 | 2 | 9 |
|--------------|---|---|---|---|---|---|---|---|---|---|
| **root ends in** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |

Only **8↔2** and **7↔3** swap; **2↔8** and **3↔7** swap. The rest map to themselves.

## The method

```
∛50653
 last digit 3            → units of root = 7
 drop last 3 digits → 50
 3³=27 ≤ 50 < 64=4³      → tens of root = 3
 answer = 37
```

## Examples

| Problem | Units (from last digit) | Tens (largest cube ≤ front) | Answer |
|---------|-------------------------|-----------------------------|--------|
| ∛50653 | 3 → **7** | 50 → 3³ ≤ 50 → **3** | **37** |
| ∛32768 | 8 → **2** | 32 → 3³ ≤ 32 → **3** | **32** |
| ∛804357 | 7 → **3** | 804 → 9³ ≤ 804 → **9** | **93** |

## Watch out

- This assumes the number **really is** a perfect cube — it won't tell you if it isn't.
- The hidden prerequisite is knowing 1³…9³ instantly (1, 8, 27, 64, 125, 216, 343, 512, 729).

## Why it's a good Pro skill

Maximum wow per second of effort, and it teaches the deeper idea that a number's last digit
constrains its root — the same insight behind square-root-by-hand.
