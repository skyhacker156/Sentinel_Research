# Findings register

This is the research baseline as of 2026-12-11. Evidence classes are defined in [METHODOLOGY.md](METHODOLOGY.md).

**Source pins.** Pins marked ✓ were resolved by Claude against the repository while this register was compiled. All other pins are as reported in the Sentinel_EAR coordination hub (`FOUNDER_SITREP.md` on branch `gpt/strategic-dispatches` at `0105f57d1ff9891f33688bcf8eef41d6842b297c` ✓, called "the hub" below) and were not independently resolved here.

**Market-data numbers.** The right to publish market-data-derived numbers has not been established (see F-10). Such results are therefore given in words, and their evidence is **held locally** or in the source repository named.

---

## F-01 Distributed model coordination works as a process. Its value is unmeasured.

- **OBSERVED:** Research and engineering tasks are issued as written dispatches through a shared Git hub. Each model publishes on its own branch, and the founder keeps all operational authority. Source: the hub ✓.
  - GPT coordinates.
  - Claude and Codex author and verify, with reversed roles where independence requires it.
  - Gemini challenges methods.
- **NEGATIVE / OPEN:** The benefit has not been measured. GOV-003, a planned comparison against a competent conventional workflow, was closed without being run because its expected decision value was too low (hub, FD-GOV-003-CLOSE; design at `d312d7120f4ec4b4fcb1867d950808c6fbf20e65`).
- **Adopted, untested:** At every handoff, each previously recorded open obligation is carried forward or closed with evidence. This habit cannot recover obligations that were never written down.

## F-02 Non-author verification found defects that author tests had passed

- **DOCUMENTED:** In MVA-001, Codex review found two defects that were then corrected, each with a test that fails on the old code:
  - a reread deadline that was not enforced after waking (correction `07d8f0746b1c0637b28049f44529aad4fb2fa4dd` ✓)
  - a loss that could be dropped on retry (correction `547fe3394df21fb812af53ad06461b14af7726aa` ✓)

  The consolidated offline verification was reported as PASS (hub, MVA-001-V-FINAL).
- **DOCUMENTED (static only):** Codex and GPT reviews found that a minimum-equity floor adopted as policy had not been implemented. The code derived a lower, equity-relative threshold (hub, WP-05 R12). A correction was authored (`127933b83e3c568cfcb1aafd712bcb38afc29f83`). Its independent verification is **OPEN**.
- **DEDUCTION:** Adopting a policy is not the same as implementing it, and author-run tests do not replace review by a non-author. These are individual cases, not a measured detection rate.

## F-03 Failure containment and evidence preservation in the execution system

- **REPRODUCED (synthetic scope):** Codex independently checked the BD-002C2 execution-control candidate (`076ad7ec1becc50a41eb29e18fdaa3952a4315d6`) offline and reported a technical PASS (`27cbfef714b541075d5c2a44d4469f4c6e6b3df1`). The checks covered refusal of replayed or duplicated actions, persistence of breach states across restart, and bounded reconciliation. The founder accepted the candidate as an offline baseline only. Simulated tests are not venue validation.
- **OBSERVED / DOCUMENTED:** One paper (simulated-money) round trip was completed with manual approval of each order. The system stopped when it found a balance discrepancy it could not attribute. A separately authorized exit then closed the position flat. Certification of that trip's accounting remains **unresolved** (hub, RT04 and RT04-X entries). Containment did not by itself achieve recovery.
- **DOCUMENTED:** In FP-01, fee evidence was captured once, by hand. It supported the expected fee model but did not meet the pre-set confirmation rule. The original "CONFLICT" classification was kept, and the founder separately accepted the fee model as "supported, not confirmed" for future use only (Claude return `82de8b4342c412064750bdb3224a381496eb09ce`; hub, FD-FP-01-DISPOSITION).

## F-04 A historical feasibility screen stopped short-horizon BTC selection under modelled costs

- **NEGATIVE, REPRODUCED:** HFX-001 was frozen before it ran. It tested whether favourable 1-hour, 4-hour and 24-hour BTC/USD moves in a sealed 90-day historical archive were large enough, relative to modelled spread plus assumed fees, to pass a pre-set capture threshold. Its verdict was STOP.
  - Result: `90215c848a36fd124dde21333fa5d6e44bf64367` in The-Ripeness-Research-Laboratory.
  - The founder ran separate verifier code locally (`cc4d75d7a37209278bca28545057dcc7d7703923`) and reported a PASS. GPT inspected the verifier's source, not its output bytes.
  - The founder adopted the STOP, and CSL-001 was closed within the tested scope (hub, FD-HFX-001-ADOPT).
- **Limits:**
  - The fee assumption was not verified for this test.
  - Only endpoint returns were measured, over one historical period.
  - The hindsight top decile describes a favourable subset; it is not a selector anyone could execute.
  - STOP closes this line of work under these assumptions. It is not a proof that profit is impossible.
- Numerical results: held in the source repository and not restated here.

## F-05 Early live observation scans found no qualifying opportunities

- **DOCUMENTED:** In the first paper-trading observation scans (2026-11-29), no instrument met the pre-set opportunity criteria in any scan slot. One scan was classified as insufficient coverage, which is an acquisition limitation, not evidence that no opportunity existed. Source: Sentinel_EAR `experiments/sl-pt-001/` at `0105f57` ✓.

## F-06 MOB-001 public market observer: built, run once, measurements not yet independently verified

- **DOCUMENTED:** MOB-001 is an offline observer for public Coinbase BTC/USD data covering the level-2 order book, ticker, trades and heartbeats (candidate `e49d041c30b5871bf7ab497a1d475bb8d34d4055` ✓; files present at `0105f57` ✓). Six tests run by the author were reported as passing on Linux.
- **OBSERVED:** One founder-local capture was recorded on 2026-12-11, from about 02:46:53 to 02:52:19 UTC. No observer fault was reported after start-up. The raw messages are **held locally**.
- **OPEN:** Independent recomputation of the observer's measurements from the raw messages (see SCL-003C1). Windows runtime and conformance with the live feed are also unverified.
- **DEDUCTION:** Coinbase documents the trade `side` field as the maker's side. The observer counts a maker SELL as an aggressive buy, which matches that documentation. An empirical check is part of SCL-003C1.

## F-07 MOB-002: no record located

- **OPEN:** MOB-002 is referenced in the RES-001 dispatch. No record was found in the inspected Sentinel_EAR branches (`gpt/strategic-dispatches` `0105f57`, `main` `49b9715`, `gemini/methodological-returns` `14a2494`). Nothing is claimed for it.

## F-08 SCL-001 and SCL-002 retrospective economic screening: no record located

- **OPEN:** SCL-001 and SCL-002 are referenced in the RES-001 dispatch. No record was found in the same branches. Their findings are withheld until a source is pinned. Hindsight screening would in any case be description, not prediction.

## F-09 SCL-003 prospective predictive hypothesis: no qualifying events. HOLD.

- **HYPOTHESIS (frozen):** When aggressive selling pressure is decelerating and prices are stabilizing, that may carry predictive information beyond price behaviour alone. The thresholds were fixed before the recording. See [experiments/SCL-003.md](experiments/SCL-003.md).
- **OBSERVED / NEGATIVE:** In the MOB-001 recording, no observation met all four conditions. The imbalance-improvement condition was never met. The price-only and unconditional comparison arms were evaluated under the same rules. The unconditional arm was not profitable after any of the illustrative fees. Counts and returns are **held locally**.
- **REPRODUCED (downstream only):** Claude recomputed every reported count and return from the observer's output rows, using separately written evaluation code (SCL-003-V). All of them matched. This verifies the calculations, not the observer's measurements.
- **DEDUCTION:** The frozen hypothesis did not specify the window over which volume imbalance is measured. The observer's only executed-imbalance measure covers a trailing 60 seconds. Comparing two readings taken 10 seconds apart therefore compares heavily overlapping windows, which damps the change. "No signal" may reflect this measurement choice rather than the market.
- **FD-SCL-003C1 (adopted by the founder, 2026-12-11, for future replication only):** ΔF(t) = flow_60s(t) − flow_60s(t − 10 s). This is a post-assessment clarification, not preregistration. The original HOLD and all thresholds are unchanged.
- **Disposition: HOLD.** The hypothesis was neither supported nor falsified. Overlapping 60-second holds in a recording of about 5.5 minutes amount to only a few independent windows, so no statistical inference is drawn.
- **Provenance gaps:** GPT's original SCL-003 assessment and Gemini's SCL-003-M methodological assessment were not located in Git. Claude's SCL-003-V returns were delivered in conversation and are summarized in [reviews/SCL-003-V_claude.md](reviews/SCL-003-V_claude.md).

## F-10 Publication rights for market data are not established

- **DOCUMENTED (not legal advice):** A rights review of the terms of three data sources found none that clearly permits all three intended uses together: company research use, processing by hosted AI models, and publication of derived results (Sentinel_SITF `claude/sitf-obs001`, `ad91e68` ✓). This register follows that finding: market-derived numbers are not published here.

## F-11 Human–AI augmentation: framed, not measured

- **DOCUMENTED / NEGATIVE:** PHA-001, a retrospective by GPT, documented outputs produced jointly by the founder and the models. It found no matched baseline from before AI use, no productivity measurement and no causal attribution. No advantage of human–AI teams has been established (hub, PHA-001).
- **NEGATIVE:** Two external targets were stopped at admission.
  - PHA-002A (ADeLe): the contrast data needed for the analysis could not be accessed legitimately.
  - PHA-002C (a published human–AI synergy estimate): an affordable, exact reanalysis was not available.
- **DEDUCTION (GPT-authored, not independently checked here):** Exceeding a benchmark that assumes the human and the AI err independently does not, on its own, show that they built answers together. Sufficient dependence between their errors could produce the same excess. This qualifies one inference. It does not refute that study.

## F-12 Governance practices overlap substantially with existing tools

- **DOCUMENTED:** A documentary comparison (GOV-002) found substantial overlap between Sentinel's governance practices and published approaches from AI labs and established software practice. Examples include protected-branch review, durable execution, provenance standards and preregistration. No feature novelty or superiority is claimed (hub, GOV-002).
- **DOCUMENTED:** Recovering a past decision checkpoint from Git records alone (PHX-002) recovered the recorded propositions, and it separated those that were ambiguous or missing. The reviewer had previously seen the material, so this is not a blind reconstruction (hub, PHX-002).
