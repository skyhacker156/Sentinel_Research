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
- HOLD applies if any criterion fails. A quote-rule disagreement is a diagnostic only and does not by itself establish an inverted side convention (corrected under SCL-003C3-V, V4).
- INSUFFICIENT EVIDENCE applies if the raw recording is missing or does not match.

The 90% and 95% thresholds are the verifier's choices, set before any run. They are not founder policy.

The script's SHA-256 is `6001bb11c8c1afe1f866b3dad6fa880bc526309c980f902502f99fc41c4074cf`. It has been tested only on a 9-record synthetic tape and has not yet run on real data or on Windows.

## SCL-003C2-V: corrected verifier (v2)

**FD-SCL-003C1 adopted.** ΔF(t) = flow_60s(t) − flow_60s(t − 10 s), for future replication only. It is not preregistration. The original SCL-003 HOLD and all thresholds are unchanged.

No correction list from another reviewer was found in Git. The corrections below come from Claude's own review and from targeted synthetic tests.

| # | Correction |
|---|---|
| K1 | Market-derived expected values removed from the source. C7 now compares a SHA-256 commitment of the canonical result string. *(Superseded by SCL-003C3-V P1: all output is local only pending a data-rights review, and evaluation hashes have been removed.)* |
| K2 | The exchange-time imbalance variant is computed only on displayed rows; v1 was quadratic over all rows |
| K3 | Displayed rows are matched to observer rows by full content, so duplicate receipt timestamps no longer break matching |
| K4 | FD-SCL-003C1 is recorded in the output and applied as ΔF |
| K5 | The verifier refuses to run on Python other than 3.12 |
| K6 | **Defect found by testing:** v1 computed the 60 s imbalance before 60 s of trades had been observed. The observer leaves those rows empty, so on real data the evaluation could have diverged and produced a false HOLD. Fixed: the imbalance is undefined until a complete 60 s window exists |

**Targeted synthetic results.** The tests used a generated 200 s tape, with no market data, and the observer only to produce the reference rows. **11 of 11 checks passed.**

| Test | What it checks |
|---|---|
| Clean tape | PASS on C1–C7 |
| Evaluation | Equal to a separately written reference evaluator |
| Public output | Contains no prices |
| Default SCL-003 commitment | Correctly fails on synthetic data |
| Inverted maker side | C4 fails, and the disagreement is reported as a diagnostic only. C5 still matches, which shows that same-code agreement does not validate the side convention |
| Single corrupted observer value | C5 fails |
| Dropped frame | Sequence gap detected; C1 fails |
| Duplicate receipt timestamp | Rows matched and PASS |

**Files.** These are published on Sentinel_EAR, branch `claude/scl-003-v`, commit `c7ebe744d7a7aa741d31c08bda92404ce831b3b7`, in the `scl003/` folder, alongside the consolidated return `SCL003_V_RETURN.md`.

| File | SHA-256 |
|---|---|
| Verifier v3 | `fb3e5f9a0e95c7e70006dd086e740708e7571f3c4c2b9d58cfd234af54c471ee` |
| Tests | `c3eeeaabd84f09658a7d14c57857bfc1eab39214986e70a9d5161afe06299371` |
| v2 (superseded) | `db51bb7b89b386124c5c9806fa426534aed328c2e0af24889d12eb535001ab45` |
| v1 (superseded) | `6001bb11c8c1afe1f866b3dad6fa880bc526309c980f902502f99fc41c4074cf` |

**v3 change.** v2's C7 check relied on a hash commitment that encoded a few low-entropy market figures. v3 removes it. C7 now requires the evaluation computed on independent measurements to be identical to the same evaluation computed on the observer's displayed values, which SCL-003-V had already reproduced against GPT's figures. The source contains no market-derived values. The 11/11 targeted checks pass on v3.

**Limits:**

- Not yet run on the real recording, and not run on Windows.
- Independence is partial: the verifier's author had read the observer, and the verifier shares the capture's input files and clock.

## SCL-003C3-V: closure of GPT's review (verifier v4)

**Review closed:** Sentinel_Research `gpt/scl-003-review` at `1fca89923478e572dad03670b77413bd0df2ee00`. Only the outstanding findings are addressed. The thresholds, FD-SCL-003C1, the original HOLD and all financial holds are unchanged.

**Successor:** Sentinel_EAR `claude/scl-003-v` at `cff4c65fa2213ebe13afa9f0e4e9d0d26e61f68a`. The full closure table is in `scl003/SCL003_V_RETURN.md`.

| File | SHA-256 |
|---|---|
| Verifier v4 | `8b07696fa475aa797dd73110653d081b9f2693e845e29f9909339311ffb02419` |
| Tests | `dbaa06d9f3727a757e1a99b1ac2905ab351e7cf6ddefa273f9ab4a2ade3e52d5` |

How each finding was closed:

- **V1:** exchange-time order is checked, never sorted. If it is broken, C4 is `INCONCLUSIVE` and the result is HOLD.
- **V2:** the scope is stated. Only bid, ask, flow_60s and move_60s_pct are verified.
- **V3:**
  - The display must exactly reconstruct the capture's display rule.
  - Observer nulls are gated.
  - New C0 binds the run to the SCL-003 capture window, requiring a terminal event and monotone receipt times.
  - C7 is described as a shared-evaluator comparison.
- **V4:** the side-inversion inference is removed. Disagreement is a diagnostic only.
- **P1:** evaluation hashes are removed. All output is local only.

**Targeted synthetic tests: 16 of 16 pass.** The 11 earlier checks are carried forward, plus five new controls:

- unsorted exchange-time book states
- unexpected observer null
- display row omitted
- display rows reordered
- recording outside the capture window

**Gate:** the verifier has not been run on the real tape. Do not run it there until this candidate has been retrieved and accepted.

## SCL-003R1-V: evaluator for the second recording

This is a founder-local evaluator for the second recording. It applies the frozen SCL-003 hypothesis, with FD-SCL-003C1 applied prospectively. Arms A, B and C, the timing conventions and the four fee scenarios are unchanged.

It reports:

- qualifying counts for each condition and arm
- return distributions for each arm: n, wins, losses, mean, median, minimum and maximum, gross and at each fee level
- integrity checks
- an optional check of reported figures (claims check)

| Item | Value |
|---|---|
| Location | Sentinel_EAR `claude/scl-003-v`, commit `0da358b58d104915fff2ad18a9561a6a90d2c676`, file `scl003/SCL003R1_V_RETURN.md` |
| Evaluator SHA-256 | `b6b63fc5e8e71c9b11fd94254720ea0d99a1a71769b988465ba2ef3f6a8c3e20` |
| Tests SHA-256 | `c9cbb57bfba9e9233a36d04b793803b13bd670398158224a65fe863a517226ff` |
| Targeted synthetic checks | 16 of 16 pass |

**What has not happened:**

- The evaluator has not been run on either real recording.
- No recording was accessed by Claude.

**What stays in place:**

- All output is local only.
- The original HOLD, the unresolved C3 and C4, and the data-use clarification are all preserved.
- Results rest on the observer's measurements. Matching counts verify the evaluation, not market truth.
