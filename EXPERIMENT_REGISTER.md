# Experiment register

Each row records an experiment or research line, its disposition and its source. Findings are in [FINDINGS.md](FINDINGS.md). Pins marked ✓ were resolved during compilation. Other pins are as reported in the Sentinel_EAR hub (`gpt/strategic-dispatches` at `0105f57` ✓).

Repository abbreviations:

- **EAR** = Sentinel_EAR
- **RRL** = The-Ripeness-Research-Laboratory
- **SITF** = Sentinel_SITF

## Predictive intelligence and market screening

| ID | Question | Disposition | Evidence | Source |
|---|---|---|---|---|
| CSL-001 | Does a Sentinel filter add economic value to a simple moving-average BTC strategy? | **CLOSED** within tested scope, after HFX-001 | Founder decision | Hub, FD-HFX-001-ADOPT |
| HFX-001 | Are short-horizon BTC moves large enough relative to modelled costs? Historical screen, frozen before the run | **STOP** adopted | NEGATIVE, REPRODUCED | RRL `90215c8`; verifier `cc4d75d` |
| SCL-001 | Retrospective economic screening | **No record located** | — | Dispatch reference only |
| SCL-002 | Retrospective economic screening | **No record located** | — | Dispatch reference only |
| SCL-003 | Does decelerating selling pressure with stabilizing prices add predictive information? Prospective test | **HOLD**: no qualifying events, measurements unverified | OBSERVED, REPRODUCED (downstream), OPEN | [experiments/SCL-003.md](experiments/SCL-003.md) |
| SCL-003C1 | Definition of ΔF for future replication | **FD-SCL-003C1 adopted** (post-assessment, not preregistration) | Founder decision | [experiments/SCL-003.md](experiments/SCL-003.md) |
| SCL-003C2-V / C3-V | Independent recomputation of SCL-003 measurements from raw messages | Verifier v4 accepted for one local run; four measured fields reported matching; **C3 and C4 unresolved** | OPEN | [reviews/SCL-003-V_claude.md](reviews/SCL-003-V_claude.md); GPT and Gemini records on `gpt/scl-003-review` and `gemini/methodological-returns` |
| SCL-003R1-V | Frozen hypothesis evaluated on a second recording (founder-local) | **Evaluator prepared, not run** | OPEN | Sentinel_EAR `claude/scl-003-v` `0da358b`, `scl003/SCL003R1_V_RETURN.md` |
| ETM-001 | Which established trading mechanisms could AI reasoning add to? | **Parked** | DOCUMENTED | SITF `claude/etm-001` |
| RME-001 | Rule-constrained market behaviour, such as month-end flows | Concept retained; no executable net return established | DOCUMENTED | Hub |
| SITF STR-002 | Zero-cost long-only historical survival screen | **Parked** by founder | — | Hub, FD-SITF-STR-002-PARK |
| SITF CHART-002 | Can AI models read tabulated charts reliably? Synthetic design | **Held**, not run | Design only | SITF `e47458b` |

## Market observation

| ID | Question | Disposition | Evidence | Source |
|---|---|---|---|---|
| SL-PT-001 scans | Do live scans find qualifying opportunities? | None found; one scan had insufficient coverage | DOCUMENTED | EAR `experiments/sl-pt-001/` at `0105f57` ✓ |
| MOB-001 | Bounded public observer for BTC/USD level-2 book, ticker and trades | Built; one founder-local capture, 2026-12-11 | DOCUMENTED, OBSERVED; independent measurement OPEN | EAR candidate `e49d041` ✓ |
| MOB-002 | Public market observation | **No record located** | — | Dispatch reference only |
| SITF OBS-001 | Weekly AI-versus-rule observation design | **Blocked** on data rights | DOCUMENTED | SITF `ad91e68` ✓ |

## Execution governance (simulated-money paper venue)

| ID | Question | Disposition | Evidence | Source |
|---|---|---|---|---|
| SL-PT-001 / RT04, RT04-X | Can one governed paper round trip be completed with manual approval of each order? | Completed flat; accounting certification **unresolved** | OBSERVED, DOCUMENTED | Hub |
| BD-002C2 | Execution-control baseline | Accepted as an **offline** baseline only | REPRODUCED (synthetic) | `076ad7e`; Codex `27cbfef` |
| MVA-001 / WP-04 | Repeatable manually approved trips | Consolidated offline PASS reported | DOCUMENTED | `547fe33` ✓ |
| WP-05 R12 | Is the adopted minimum-equity floor actually enforced? | Defect found; correction authored; independent verification **OPEN** | DOCUMENTED, OPEN | `127933b` |
| FP-01 | Does captured fee evidence confirm the fee model? | CONFLICT retained; "supported, not confirmed" accepted for future use | DOCUMENTED | `82de8b4` |
| HLX-002 | Comparison of control layer against simple baseline | Stopped at admission | — | Hub |

## Distributed research and human–AI augmentation

| ID | Question | Disposition | Evidence | Source |
|---|---|---|---|---|
| GOV-001, GOV-002 | Which governance patterns generalize, and how far do they overlap with existing practice? | Documentary work complete; substantial overlap | DOCUMENTED | Hub |
| GOV-003 | Does added procedure beat a competent conventional workflow? | **Closed, not executed** (STOP) | NEGATIVE | `d312d71` |
| PHX-002 | Can a past checkpoint be reconstructed from Git records? | Complete within documentary scope | DOCUMENTED | Hub |
| PHA-001 | Retrospective of human–AI augmentation | No baseline; no advantage established | DOCUMENTED, NEGATIVE | Hub |
| PHA-002A | Reanalysis target: ADeLe | **STOP**: data not accessible | NEGATIVE | Hub |
| PHA-002C | Reanalysis target: human–AI synergy estimate | **STOP**: exact reanalysis not affordable | NEGATIVE, DEDUCTION | Hub |
