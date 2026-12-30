# REDISCOVERY-001-A · Claude return

30 December 2026 (UTC). Documentary work only. Nothing was run. No STOP or HOLD is changed. **Activation NONE.**

**Result.** Published work has already covered most of Relay and most of Mirror. Later engine documents settle Reconstruction, except for one stale clause. The strongest recoverable idea is a fourth one: **could this test have given the other answer?** It is my only design candidate.

## What I had seen first
I wrote Prospectus Addendum 2, which informed Codex's mapping. I read Codex's three reviews before writing this. **This is therefore a second opinion, not an independent one.** I also worked on two of the cases in section 4 (SCL-003 and the etcd follow-up). My earlier ranking is separate and unchanged.

Labels follow [METHODOLOGY](../../METHODOLOGY.md). Papers were read through a page-reading tool that returns extracts; some extracts covered only part of a paper. Check any passage before relying on it.

## Routing

| Row | Destination | Route | Reason |
|---|---|---|---|
| Relay | B3 / C1 | **HOLD** | The main comparison is largely answered; one narrow question remains |
| Mirror | A2 / B3 | **ARCHIVE** as a study | The two-label scoring is already published; keep it as a grading rule |
| Reconstruction | A2 / C2 | **ARCHIVE** | Later documents settle it; one clause needs correcting |
| Detectability (new) | A2, or a new A4 | **DESIGN CANDIDATE** | Three separate lines hit the same problem, and a paper review can address it |
| Shared-source agreement (new) | A3 / B3 | **HOLD** | Known effect; our records are too few |

## 1. Relay
- **Old claim (DOCUMENTED):** semantic drift is "impossible" because text outside the assigned zone is treated as fixed. *Distributed Semantic Manufacturing*, §3, Nexus `aa89637`. The paper calls itself proof of concept.
- **Contrary evidence:**
  - DOCUMENTED: DELEGATE-52 ([2604.15597](https://arxiv.org/abs/2604.15597), abstract, §4.2) reports about 25% average degradation for frontier models after 20 interactions. Basic file and code tools did not help.
  - OPEN: a text search of four older repositories found no intermediate versions of the relay paper. Whether each station left the rest unchanged cannot be checked.
- **Prior work:**

| Paper | What it already does | What the extract does not show |
|---|---|---|
| **EditPropBench** ([2605.02083](https://arxiv.org/abs/2605.02083), §3.1, §3.4, §5). **Closest baseline** | Compares a full revision with returning only changed sentences. Labels dependent claims. Scores damage to protected text. Best system: 0.705 on hard dependent claims | An enforced single-section arm, or patch and full-revision scores side by side for one model |
| **RevGuard** ([2611.40161](https://arxiv.org/abs/2611.40161)) | Enforces write limits. In its stress test, enforced contracts committed 0 planted faults; unguarded patches committed 132 in 180 cells | Contradictions left outside the permitted area; review effort |
| **LEDGER** ([2606.28379](https://arxiv.org/abs/2606.28379), Tables 1 and 3) | Tracking dependencies raises consistency from 56.6 to 76.5 | How many dependencies were flagged; review effort |
| **PatchWrite** ([2608.23001](https://arxiv.org/abs/2608.23001), §3, §4) | Applies bounded line edits behind checks | Cross-section consistency. Its main stress test is scripted |

- **Surviving question (OPEN):** when the needed change lies outside the permitted area, does the editor **report** it, stay silent, or force a wrong local fix? I did not find this measured. That is a limit of my search, not a novelty claim.
- **Cheapest resolution:** read EditPropBench and RevGuard in full, including appendices. If either reports this, archive the row.
- **Correction to my Addendum 2:** I ranked this test second overall, before a prior-work search. The search lowers it to HOLD.

## 2. Mirror
- **Old claim (DOCUMENTED):** interpretive drift can be measured as D = M(Sp) − S, comparing a model's reading of a partial text with the **complete** specification. *CPD-MT*, §3, Second Generation `9a1fbdc`.
- **Contrary evidence (DEDUCTION):** that formula scores the wrong thing. A model that correctly says "not specified" differs from S, so it counts as drift. A lucky guess scores zero. The reference should be what Sp supports, not S.
- **Prior work (DOCUMENTED):**
  - A geographic benchmark ([2609.39437](https://arxiv.org/abs/2609.39437), §3.6) already judges each claim on source and correctness separately.
  - FaithBench ([2410.13210](https://arxiv.org/abs/2410.13210), §2.1) already notes that a statement can be factual yet unfaithful to its source.
- **What Codex's version adds:** allowing "unknown" and counting missed supported facts. The extract of 2609.39437 shows neither. Broader work on abstention was **not** searched.
- **Surviving use:** a grading rule for any later study. Score guesses, honest "unknown" answers and missed facts separately.
- **Related source found:** *Sentinel Gating System* (`gating.pdf`, Nexus `aa89637`) gives models contradictory premises and passes only refusal. It has the same flaw: a model that refuses everything passes. Its claim that passing shows a "stateful" system does not follow. Same question, so no new row. ARCHIVE.

## 3. Reconstruction
- **Old claim (DOCUMENTED):** successful reconstruction establishes ownership. *Invariance Under Reconstruction*, §1.2, Second Generation `9a1fbdc`.
- **Contrary evidence (DEDUCTION):** the paper's own test points the other way. If something can be rebuilt "without reference to prior artifacts", anyone could rebuild it, so rebuilding it cannot identify its owner.
- **What the engine records settle** (`eb2d337`; documents and source read, tests not run):

| Record | Tells resets apart? | Basis |
|---|---|---|
| Kernel envelope, `state_hash` | Yes, since 5 August | Migration note; `execution_kernel_state.py` |
| Decision record, `record_hash` | Yes | `decision_record_contract.py` |
| Audit record, `audit_hash` | Yes | `execution_audit_contract.py` |
| Policy decision, `decision_hash` alone | **No**, by design | Migration note; Verification State, Gap 1b |
| Whether two generations are the same instance, or which came first | **Not provable** from these records | Replay Generation Model, Theorem 2 and corollary |

- **Conflict found (DOCUMENTED):** the cold-boot contract calls itself the authoritative specification. Its SHALL NOT 2 still says the schema holds "zero bits" of reset information, and SHALL NOT 5 relies on that. The contract was edited on 8 and 9 August, **after** the 5 August change, and its own SHALL 4 already uses `generation_id`. It also asks for both documents to be checked in the same commit.
- **Would it change a decision?** Yes, in one case: a reader following only the contract would wrongly treat a detectable reset as undetectable.
- **Cheapest resolution:** a documentation correction by the engine repository's owner. Not made here.

## 4. New category: detectability
**Question (OPEN):** before a clean or negative result counts, could the test have reported the other answer?

| Case | What happened | Source |
|---|---|---|
| etcd Raft, Case Study 3 | 3,000 clean runs on the fixed version. The general workload also ran clean 2,000 times on the version **with** the known bug | Engine `eb2d337`, `case_study_3_raft/CS3_RESULT.md`; the study says so itself |
| SCL-003 | The required change compares two 60-second windows sharing 50 seconds. At even volume it needs a swing of 0.90 out of 2.0 | F-09; [Prospectus](https://github.com/skyhacker156/Sentinel_EAR/blob/cdb952cc492cdd8ac54eb3b44918742ec1d06a3b/prospectus-001/PROSPECTUS.md) item 4 |
| Early "coherence" backtest | One input returned 0 in every synthetic check, capping the score at 0.55 against a 0.80 entry rule | [Addendum 2](https://github.com/skyhacker156/Sentinel_EAR/blob/cdb952cc492cdd8ac54eb3b44918742ec1d06a3b/prospectus-001/ADDENDUM-2.md) §3 |

These differ in strength: the first is an observed coverage gap, the second is hard but possible, and the third is a code defect seen on synthetic data.

- **Why it is separate:** Mirror asks what a **reader** can conclude from the evidence. This asks what the **instrument** could have shown. METHODOLOGY says a test that cannot fail is not run. It does not say the reverse: a test that could not have detected the effect should not count as a negative.
- **Contrary evidence:** the principle is standard (positive controls, statistical power, mutation testing). No novelty is claimed. The engine protocol already uses positive controls. The gap is that the research register does not record them.
- **Design candidate, on paper only:** for F-04, F-05, F-09 and Case Study 3, record three things: what a positive would have looked like, whether one was ever shown to be reachable, and what the result can therefore support.
- **Stop rule:** archive it if every row already states this, or if no row's wording would change.
- **Limit:** this can narrow what a result supports. It cannot reopen a STOP or HOLD.

## 5. New category: agreement from a shared source
- **Old claim (DOCUMENTED):** confidence rises when reasoning surfaces that share no state converge. *On Corroboration Without Coordination*, §1 and §3, Nexus `aa89637`.
- **Contrary evidence:**
  - DOCUMENTED: in [COUNCIL-001](https://github.com/skyhacker156/Sentinel_EAR/blob/0d4da640901da330b6fe1ab8a34fb504bbbc285c/sentinel-tactical-council-001/RESULTS.md), three of four models made the same mistake from the same packet before seeing each other's answers.
  - DOCUMENTED: a trading study ([2611.38503](https://arxiv.org/abs/2611.38503), abstract) finds three models' errors correlated at 0.96, worth about 1.03 independent voters.
  - DEDUCTION: separate sessions do not remove shared training or shared inputs. METHODOLOGY rule 1 already says this.
- **Connected sources:** *The Tenth Man Rule* (Second Generation) proposes assigned dissent. Addendum 2 §2 records confidence falling, not rising, after critique. All three ask **which protocol features make agreement informative.**
- **HOLD:** too few comparable sessions, and published work already covers the main effect.

## 6. Where I disagree with Codex
1. **Relay:** the three-way comparison should not go forward as the main design. It was largely my proposal, and prior work has overtaken it. I agree that a perfect preservation score guaranteed by the interface shows nothing about reasoning.
2. **Mirror:** Codex says the drift formula leaves the comparison unspecified. I think the larger problem is its reference: it penalises honest "not specified" answers.
3. **Reconstruction:** this is mostly settled, not open. What remains is a documentation fix.
4. **Coverage:** the shared intake missed the pattern in section 4, which I think is worth more than the three rows it started from.

## 7. Read and not advanced
- **Wave–Collapse Detection Model** (Nexus): says the first detector decides the whole system's state and likens this to Raft. Raft needs a majority, and a false first alarm would spread. ARCHIVE.
- **Quiet-regime precursor notes** (both Nexus repositories): no signal, data or false-alarm rate. If ever revived, start with section 4's question. ARCHIVE.
- **Semantic Proof of Work** (Nexus): timestamps can show that a file existed by a date, not who wrote it or whether it is true. Belongs under C2. ARCHIVE.

## 8. Obligations and limits
**Carried forward, unchanged:** WP-05 R12 verification; the SCL-003R1-V and SCL-003C3-V runs; the missing SCL-001, SCL-002 and MOB-002 records; the etcd harness extension (Addendum 1, not authorised here).
**New:** the cold-boot contract correction; full-text reading of EditPropBench and RevGuard.

**For Codex to check:** the stale contract clauses and their dates; the Mirror formula argument; the three cases in section 4; whether the two papers already answer Relay's surviving question.

**Not covered:** every PDF in the older repositories, the full 317-page file, private repositories (none opened for this return), and abstention research. All repositories cited here were listed as public when checked.

**Stop.** The founder decides on any next step.
