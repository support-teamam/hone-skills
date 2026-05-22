# Crawl: Brain Station (@brain_station_videos)

**Date:** 2026-05-21 · **Method:** `yt-dlp --flat-playlist` · **Sample:** 60 most-recent videos
· **Raw:** `brain_station_2026-05-21.raw.txt`

## Headline finding

Brain Station is **not a mental-math-trick channel** — it's a broad "engaging math" channel.
Of the 60 most-recent uploads, the breakdown is roughly:

| Bucket | Share | Examples |
|--------|------:|----------|
| Viral puzzles / interview & olympiad problems | ~60% | "Can You Solve This? Google Interview", "Germany Math Olympiad 1980s" |
| Concept explainers | ~15% | "What is Number e?", "Why Negative × Negative = Positive?" |
| **Directly extractable calculation skills** | **~15%** | cube root, fast multiply, square root by hand |
| Statistics procedures | ~5% | standard deviation, frequency tables |
| Misc / engagement | ~5% | "Use 100% of Your Brain Power" |

**Implication for Hone:** treat this channel as a *discovery feed and a format model* (one
trick, one wow-moment, demonstrable in seconds), **not** as a curriculum to clone. The
actual reusable skills are a minority and overlap heavily with classic Vedic/mental-math
techniques we already seeded. Its real growth engine is puzzles — worth noting separately
if Hone ever wants a daily-puzzle surface.

## Extractable skill candidates

| Status | Video | Maps to |
|--------|-------|---------|
| ✅ added | Cube Root of Any Number in 5 seconds | new node `cube-root-perfect-cube` |
| ↔ overlaps | Fastest Method To Multiply Two Numbers | `mult-near-base-100` / `vertically-crosswise-2digit` |
| ↔ overlaps | Crazy Math Trick to Find Square Root By Hand | candidate `square-root-by-hand` (todo) |
| 🆕 todo | Super Amazing Trick to Find Area in 10 Seconds | geometry skill (new category) |
| 🆕 todo | Life Changing Quadratic Formula | algebra method node |
| 🆕 todo | 11 Most Important Circle Theorems | reference cluster (geometry) |
| 🆕 todo | Calculate Standard Deviation from Data | statistics procedure |
| 🆕 todo | Simple Frequency Table from Data | statistics procedure |
| 💡 useful | 95% Students Make the Same Top 08 Math Mistakes | anti-pattern nodes ("common mistakes") |

## Concept-explainer candidates (knowledge nodes, not skills)

Why negative×negative=positive · What is *e* · "Strangest number in math" · "Calculus is
just basic math". These fit a future `concept` category if Hone adds a learn-the-why layer.

## Notes for the scheduled version

- Titles alone classify well; transcripts (`yt-dlp --write-auto-sub`) only needed to extract
  the actual *steps* of a trick. Pull transcripts only for rows tagged ✅/🆕.
- De-dupe against existing node `trigger`/`name` before creating a node (overlap was high).
- Verify every extracted method with code before it becomes a node (see the cube-root check).
