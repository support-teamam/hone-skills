# Square root by hand (long-division method)

**Tier:** pro · **Trigger:** an exact square root by hand · **Source:** crawled from Brain
Station ("Crazy Math Trick to Find Square Root By Hand!")

Unlike the cube-root *lookup*, this is a real algorithm — it works for any perfect square
and extends to non-squares (just keep bringing down `00` pairs for decimals).

## The method on √5329

```
        7   3
      ┌────────
  7  │ 53 29
       49            7² ≤ 53, write 7, subtract → 4
       ──
        4 29         bring down 29
143×3   4 29         double 7 → 14_; find d: 143 × 3 = 429
        ───
          0          remainder 0 → 73 is exact
```

The key move: after each digit, **double the answer-so-far** to get a prefix, then find the
digit `d` such that `(prefix·10 + d) × d` fits the running number. Both blanks are the same `d`.

## Examples

| Problem | Sketch | Answer |
|---------|--------|--------|
| √5329 | 53→7 (r4); 429 → 143×3 | **73** |
| √15876 | 1→1; 58→2; 1276 → ...×6 | **126** |
| √7056 | 70→8 (r6); 656 → 164×4 | **84** |

## Watch out

- **Both** blanks in `(prefix | d) × d` are the same digit `d` — the step people miss.
- Pair digits **from the right**; an odd count leaves the leftmost group as a single digit.

## Why it matters

It's the only root method here that's a true algorithm rather than a memorized shortcut —
the bridge to understanding *why* the cube-root lookup works.
