# Vertically and crosswise (general 2×2 multiplication)

**Tier:** pro · **Trigger:** any 2-digit × 2-digit when no shortcut fits

The general method every other multiplication trick is a special case of. For
`(a b) × (c d)`, build three columns:

```
units    = b × d
tens     = a × d + b × c     (the "cross")
hundreds = a × c

         (a×c) | (a×d + b×c) | (b×d)   ← then carry left
```

```
23 × 41
 units    = 3 × 1 = 3
 cross    = 2 × 1 + 3 × 4 = 14
 hundreds = 2 × 4 = 8
          8 | 14 | 3  →  carry  →  943
```

## Examples

| Problem | Hundreds \| Cross \| Units | Answer |
|---------|----------------------------|--------|
| 23 × 41 | 8 \| 14 \| 3 | **943** |
| 31 × 12 | 3 \| 7 \| 2 | **372** |

## Watch out

The middle (cross) column overflows constantly — carry carefully, right to left.

## Why it matters

This is the spine of the graph: [×11](mult-by-11-2digit.md) and
[squares ending in 5](square-ending-5.md) are special cases of it, and the
[base method](mult-near-base-100.md) is the faster alternative when numbers are near 100.
