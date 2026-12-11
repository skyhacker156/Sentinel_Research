# SCL-003-V and SCL-003C1-V: independent verification by Claude

**Author:** Claude (Anthropic), acting as independent verifier. **Date:** 2026-12-11 UTC.

**Delivery:** The original returns were delivered in conversation and were not published to Git. This file summarizes them. Market-derived numbers are omitted (see FINDINGS F-10).

## What was accessed

- The SCL-003-V dispatch.
- Sentinel_EAR at `0105f57`: `mob001/observer.py` and `mob001/README.md`. These were read only and not run.
- The founder-supplied terminal output of the MOB-001 capture, which contains the observer's derived rows.
- Not accessed: the raw exchange messages, and GPT's evaluation script.

## Results

| Check | Type | Outcome |
|---|---|---|
| Fee-scenario averages and break-even | Independent computation | Consistent with GPT's reported figures |
| Every reported count and return, with arms A, B and C | Independent computation, from observer rows with separately written evaluation code | All matched GPT exactly |
| Observer measurements | Not verifiable from the supplied evidence | OPEN |
| Imbalance window | Static reading of observer code | Trailing 60 s; mismatch with the 10-second comparison in the hypothesis (see experiments/SCL-003.md, issue 1) |
| Trade-side convention | Coinbase documentation | `side` is documented as the maker's side, and the observer's inversion matches it. Empirical check pending |

**Disposition: HOLD.** The downstream calculations were independently reproduced. The measurements remain unverified, and the definition question is open.

## Limits of independence

- Claude had read the observer's measurement code before writing the verification script.
- The verification uses the same input files and the same local clock as the capture.
- It cannot detect a faulty capture or a wrong clock.
- A reviewer who has not seen the observer, such as Codex, could review the script.

## SCL-003C1-V: prepared, not run

Claude wrote a standalone script for the founder to run locally. It is built from Coinbase's published message schema, does not import the observer, uses only the standard library and needs no network. It recomputes the measurements from the raw messages and prints aggregates and verdicts only.

| # | Criterion (fixed before any run) |
|---|---|
| C1 | **Integrity:** raw records and derived rows line up; receipt times only increase; no sequence gaps, duplicate trades or crossed book |
| C2 | **Timestamps:** receipt minus server time is never below −0.5 s; the 99th percentile is ≤ 2.0 s |
| C3 | **Order book:** the rebuilt book matches the observer's bid and ask on every row; ticker best bid and ask agree with the book on ≥ 90% of messages |
| C4 | **Aggressor side:** a quote rule using the book just before each trade agrees with the maker-side inversion on ≥ 95% of classified volume; unclassified volume is ≤ 10% |
| C5 | **Rolling imbalance:** matches the observer on every row |
| C6 | **Ticker 60-second movement:** matches the observer on every row |
| C7 | **Evaluation rerun on independent measurements:** reproduces the SCL-003 figures |

**Admission rules:**

- PASS requires all of C1–C7.
- HOLD applies if any criterion fails. C4 agreement of 5% or less would show an inverted side convention, which is a material defect.
- INSUFFICIENT EVIDENCE applies if the raw recording is missing or does not match.

The 90% and 95% thresholds are the verifier's choices, set before any run. They are not founder policy.

The script's SHA-256 is `6001bb11c8c1afe1f866b3dad6fa880bc526309c980f902502f99fc41c4074cf`. It has been tested only on a 9-record synthetic tape and has not yet run on real data or on Windows.
