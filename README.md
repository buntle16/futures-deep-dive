# futures-deep-dive

**선물 트레이딩 끝까지 파본다.**
Digging crypto perpetual futures to the bottom — validation logs, failures, and tools.

## Who is writing this

A newspaper reporter with 26 years in the field, not a developer. Since September 2025 I have been building and running systematic futures bots on my own, with AI as the engine and me as the desk editor: the AI digs and computes, I decide what counts as evidence.

This repository is the public side of that work.

## What is here

| Folder | Content |
|---|---|
| `daily/` | Daily research logs: what was checked, what broke, which errors were made and why |
| `verify/` | How results are validated before they are trusted (the validation ladder) |
| `tools/` | Small scripts for problems anyone using exchange public data runs into *(coming)* |
| `rejected/` | The rejection ledger: ideas that were tested and failed, with the reason *(coming)* |
| `writing/` | Selected blog posts and book-draft excerpts *(coming)* |

## What is deliberately not here

- Live strategy parameters, thresholds, entry and exit conditions.
- Live bot code, API keys, alert bots.
- Raw market data files (too large; the collection method is described instead).

Public documents are **rewritten for publication**, not redacted copies of internal ledgers.

## Why failures first

Most of what I have is not a winning rule. It is a long record of things that did not survive checking. An internal audit of 594 working documents found:

**92 rejected tests, grouped by why they failed**

| Reason | Count |
|---|---|
| Judged from a single point or a single column | 38 |
| Reason for rejection was never written down | 31 |
| A ratio was read without the underlying quantity | 22 |
| The column needed for the test did not exist in the output | 13 |
| Input data was contaminated | 12 |
| Baseline was wrong | 10 |

**638 logged defects in the work itself, top categories**

| Defect | Count |
|---|---|
| Definition did not match what was measured | 75 |
| A declared column was missing from the output | 70 |
| A ratio was misread | 41 |
| A file path was assumed, not verified | 37 |
| Look-ahead leakage | 32 |

The lesson that came out of that audit: *something that could not be measured is not dead.* A large share of the "rejections" were tests run without the material needed to run them. That changed how every instruction is written now.

## Working rules

1. **Reactions, not points.** No conclusion from one bar or one number. A result is a stimulus and the reaction that follows it.
2. **Pass conditions before results.** Every step of a ladder has its pass condition written down before the output is opened. The final test is run once and sealed.
3. **Look-ahead is checked per column.** Each data column has its own publication delay; back-tests must use the value that was actually available at that moment.
4. **Separate by regime before counting.** Spot-led and futures-led periods are scored separately. Mixing them dilutes everything.
5. **Every miss gets a cause.** "Wrong" is not an entry. Which ruler, which column, which judgment.
6. **The AI's own errors are logged too**, same day, with cause and fix.

## What exists behind this repository

- A home server recording exchange statistics continuously, because the exchange keeps most positioning statistics for only 30 days.
- A library of working documents, test outputs and instructions accumulated since 2025.
- An unfinished book manuscript on the same subject. Parts of it may be published here after review.
- Blog posts written along the way. Selected ones will be added under `writing/` after review.

## Status, stated plainly

No sealed, out-of-sample result is claimed here yet. When there is one, it will be published with the full procedure. Until then this is a research log.

## Related

- [human-led-ai-research](https://github.com/buntle16/human-led-ai-research) — the principles for keeping a human in charge of AI-assisted research
- [lab](https://github.com/buntle16/lab) — regional public-data index and the validation methodology behind it
