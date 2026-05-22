# Hone Skills

A public, versioned **knowledge graph of mental-math skills** for the Hone Math app.

The premise: the way tools and skills make an LLM more capable, a curated library of
calculation *techniques* makes a human calculator more capable. Each skill is not just a
fact — it's a **recognizable trigger + a method + worked examples + a drill generator +
its place in a prerequisite graph.**

## Why a graph, not a list

The value is in the **edges**. Skills have prerequisites, special cases, and competitors:

- `prerequisite-of` — you can't teach the base method before complements.
- `special-case-of` — the ×11 trick is a fast lane that the general crosswise method also covers.
- `competes-with` — two methods solve the same problem; the real skill is *choosing*.
- `generalizes-to` — a narrow trick extends to a broader one.

This lets the app diagnose the *missing prerequisite* behind a user's mistake, not just
mark the answer wrong.

## Layout

| Path | Purpose |
|------|---------|
| `graph.json` | Source of truth: skill nodes + edges. The app syncs this. |
| `schema.json` | The contract every node must satisfy. |
| `version.json` | Bump on every change; Pro clients poll it to know when to re-sync. |
| `lessons/*.md` | One human-readable lesson per skill (review, editing, SEO). |
| `viz/*.html` | Self-contained animated visualization per skill (embed in a WebView; accepts `?n=`/`?a=&b=`/`?r=` deep-links). |
| `crawl/` | One-off source crawls + curated skill candidates (e.g. Brain Station). |

## Tiers

- **foundation** / **starter** — free. Building blocks and fast, demonstrable wins.
- **pro** — Pro unlock. Higher-leverage methods that generalize, plus drill generators.

## How the app syncs (intended)

1. Client polls `version.json`.
2. If `version` is newer than the cached copy, fetch `graph.json`.
3. Render lessons from the `lesson` paths; generate practice from each node's `drill`.

Because content lives here and not in the binary, **new skills ship without an App Store
review cycle.**

## Extending

Add a node to `graph.json` (must satisfy `schema.json`), add its `lessons/<id>.md`, wire
any edges, bump `version.json`. Every example's `answer` should be machine-verified before
commit — wrong math in a teaching product is fatal.

## Status

v0.3.0 — 9 skills across subtraction, multiplication, squaring, and roots; 8 animated
visualizations. Two skills (cube root, square-root-by-hand) crawled from Brain Station and
verified. All examples machine-verified correct.
