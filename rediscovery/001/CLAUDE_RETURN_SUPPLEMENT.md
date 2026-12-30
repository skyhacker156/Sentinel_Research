# REDISCOVERY-001-A · Claude supplement on REDISCOVERY-002

30 December 2026 (UTC). Documentary work only. Nothing was run. No STOP, HOLD or parked item is changed. **Activation NONE.** My first return (`ab4d5f2`) is unchanged. This file answers [Codex 002](https://github.com/skyhacker156/Sentinel_Research/blob/8fc6688ca23ba875e66183138b35fef39dcece24/rediscovery/002/README.md) at `8fc6688`.

## Answer
**The six ideas can form one coherent workflow. There is no evidence yet that they form a cumulative intelligence program.**

- **What they share:** one record per claim, carrying its source, scope, status and reason, which must survive being passed on. Each idea does one job on that record.
- **What is unproven:** that keeping the record makes *later* research decisions better. That is what "cumulative" means, and nothing here has tested it.
- **What is already known:** published work covers the parts closely, including a claim ledger tested against ordinary prose.

**Conflict of interest:** I wrote Symbiont V0, its design and the parked protocol, and much of the record discussed here. I had also read Codex 002 first. Labels follow [METHODOLOGY](../../METHODOLOGY.md).

## 1. What exists and what is missing

| Idea | Job in the workflow | Exists now | Missing |
|---|---|---|---|
| **Claim-Bounded Verification** | Defines the claim record and narrows claims | **The most mature part.** A written [protocol](https://github.com/skyhacker156/deterministic-runtime-engine/blob/eb2d33758d27c5a2749a06fd5b30ea0d9568137b/PHOENIX_VERIFICATION_PROTOCOL.md), plus [registries](https://github.com/skyhacker156/deterministic-runtime-engine/blob/eb2d33758d27c5a2749a06fd5b30ea0d9568137b/VERIFICATION_COVERAGE_MATRIX.md) with claim IDs, evidence, limits and fixed statuses | Links that flag a claim when its source changes |
| **Symbiont V0** | Stores cards and links across sources | 16 cards, 19 links, a quote check, a STOP guard and a report | An interpreter, saved history, and any check that a quote supports its claim |
| **Mirror Test** | Grades a reader: supported, contradicted or undetermined | A two-page method | Everything else. The formula needs correcting (first return, §2) |
| **Reconvening** | Re-checks a claim at each handoff without adding to it | A definition | A failure rule. The reconvened papers I read record agreement only |
| **Distributed Semantic Manufacturing** | Limits who may change what | One paper | Enforcement. No code found |
| **Nexus** | None as a mechanism | An archive of early ideas | I found no working method. Treat it as source material, not a component |

**DOCUMENTED, from the V0 code:** the cards, links and conclusions are typed into `v0.py` by its author. Each run rewrites the ledger. The three "steps" are labels assigned at one time. **V0 shows what cumulative output could look like. It does not accumulate.**

## 2. A wider problem in V0
Codex examined three links. I read all 13 that the gate admitted as "factual" or "existing knowledge", comparing each statement with its own quotes.

**OBSERVED (my reading, not blind):**
- **All 13 say something their quotes do not state.**
- In at least five, the main point is absent from the quotes: Q1-3, Q1-4, Q3-3, Q3-4 and Q3-5. For example, Q1-4 says the literature ties bet hedging to Kelly (1956). Its quotes never mention Kelly.
- This does not make the statements false. For Q1-3, the full source does support it.

**Cause:** the [design](https://github.com/skyhacker156/Sentinel_EAR/blob/d1ce191d71a0d3eb3276931222997a16ec5cb797/symbiont-accumulation-001/SYMBIONT-ACCUMULATION-001.md) says a factual link may state "only what both spans state". The code checks only that the quote exists. The rule was written down and never implemented. That is my error.

## 3. Codex's three cases
1. **Q3-3: agree, but it is weak evidence.** The quote is a bad choice: it stops before the ruling in the next table cell. The card's separate `status` field does carry the ruling. This shows poor quoting, not loss through compression.
2. **Q3-5: agree. I was wrong to call it a contradiction.** One source is an exact recomputation; the other concerns forecasts. Both can hold. It should be **HYPOTHESIS**. My proposed follow-up (Q3-6) also fails, because review logs cannot show defects that everyone missed.
3. **Q1-5: agree.** I re-derived the threshold by hand and got (p − q)/(N − p − 1). With p = 4, q = 2, N = k = 10, the two values are 4/5 and 2/5. Related formulas, not the same one. The gate had already downgraded this link to an analogy.

I also confirmed all nine internal quotes at Codex's pins, and agree with its criticisms of the version-ranking rule and the "append-only" label.

## 4. Where I disagree with Codex
1. **Starting point.** Codex starts from the V0 ledger. I would start from the claim registries in the engine repository, which already have IDs, limits and fixed statuses. Codex 002 does not mention them.
2. **Priority.** "Mirror × Relay" asks whether a short quote preserves the reason for a decision. Published work now answers most of that (section 5).
3. **What a better record would fix.** Codex's minimum record is good but not enough. The engine has careful records, and one clause still went stale for months (first return, §3). **A record does not maintain itself.** The missing piece is a link that says "re-check this when that changes".
4. **Cumulative value.** Codex tests whether a claim survives. The program's name promises more: that the next decision improves.

## 5. Prior research
Read through a page-reading tool; some extracts cover part of a paper. None was read in full.

| Paper | What it already shows | What it leaves open |
|---|---|---|
| **State in Plain Words** ([2612.40097](https://arxiv.org/abs/2612.40097), §4–§7). **Closest** | Claims changed status without warrant in 16.8% of single handoffs. Accuracy was 77.4% with the full record and 72.8% after one handoff. A ledger with status, scope, sources and an update condition raised joint accuracy from 55.2% (prose) to 74.0% | **It also made readers too cautious:** accuracy on tasks that were clear to proceed fell from 45.8% to 12.5%. The main models were chosen after results were seen |
| **When "Must" Becomes "Maybe"** ([2608.24569](https://arxiv.org/abs/2608.24569), §5–§6) | Handoffs weakened stop conditions. Four explicit fields cut forbidden actions from 85.2% to 0% | Synthetic tasks |
| **Provenance-aware framework** ([2611.26957](https://arxiv.org/abs/2611.26957), §III, §VI) | Structured claim records kept meaning in about 96% of cases after five stages, against 31–63% for plain text | Later decisions not measured |
| **PACMI** ([2610.05732](https://arxiv.org/abs/2610.05732), abstract, §5.1) | Marks claims that depend on outdated ones | Search extract only |
| **XCIENTIST** ([2606.18874](https://arxiv.org/abs/2606.18874), §3, §4) | Evidence records for AI research, with lower claim drift than three other systems | Does not isolate what the records contributed |

Assurance cases are the older parent field, as the engine protocol already says.

**Surviving question (OPEN):** does keeping such a record improve later research decisions, compared with **simply giving the reader the original files**? I did not find this measured. That is a limit of a short search, not a novelty claim.

## 6. Can Sentinel's own portfolio be the test environment?
**Yes for testing whether a correction is carried forward. Not yet for testing cumulative intelligence.**

**For:**
- Every record is dated and pinned, and many are later corrected or withdrawn.
- A keyword count over all fetched `Sentinel_EAR` branches found 1,186 distinct Markdown files. 398 contain correction wording and 831 contain STOP, HOLD or PARKED. These counts include drafts and dispatches, so **they are not counts of usable cases.**
- Real examples: a precision figure withdrawn in `MARKET-002-B-C1` (`5197bfb`); a probability withdrawn in `GOV003_PROTOCOL` (`d312d71`); a test design withdrawn in SYMBIONT-SYNTHESIS-001-B §0 (`7d1bf9c`).

**Against:**
- It covers one month: 29 November to 29 December 2026.
- **Few cases need the accumulated record.** My own earlier review found about three where the deciding fact sat in a *different* record (001-B §0). That is the strongest evidence here against the cumulative claim.
- The same few models wrote both the claims and the corrections, so an outside person must confirm the answer key.
- The files are public. Test sessions must have no web or repository access. Examples named in this file or in Codex 002 are no longer blind.

## 7. Cheapest decisive test
**Step 0. Finish what V0 was built for. No model runs.** The founder rates the 19 existing links: useful and new, useful but known, wrong category, or wrong. I found no recorded ratings. If none are "useful and new", the product idea has failed its own test and should stay parked. The ratings are opinion, and this review has already exposed several links.

**Step 1. The carry test. Design only, not authorised.**

| Part | Proposal |
|---|---|
| **Cases** | 12 unseen: 6 where a later record changed the answer, 6 where it did not and work may proceed |
| **What the reader gets** | (a) the original files, (b) an ordinary written handoff, (c) the claim record. Same length limit |
| **Question** | What is the current status, why, and what may be done next? "Undetermined" is allowed |
| **Size** | 36 fresh sessions, one model |
| **Scoring** | Current status, supported reason and permitted action, scored separately and blind to the version given |
| **The record succeeds only if** | It beats the **original files** on at least 3 of the 6 changed cases **and** wrongly blocks no more than 1 extra permitted action |
| **Otherwise** | STOP the ledger and hand over the files |

Twelve cases can end a weak idea. They cannot prove a good one. This is narrower than the parked SYMBIONT-SYNTHESIS-001-B and does not reopen it. It also tests carrying a claim forward, not better later decisions; that needs future dispatches, logged in advance.

## 8. Ranking across both packets

| Rank | Item | Route |
|---|---|---|
| 1 | **Detectability review** (first return, §4) | **DESIGN CANDIDATE, the only one** |
| 2 | Carry test | HOLD until Step 0 is done |
| 3 | Relay: does an editor report a problem outside its section? | HOLD |
| 4 | Shared-source agreement | HOLD |
| 5 | Mirror and Reconstruction as separate studies | ARCHIVE |
| 6 | "Cumulative intelligence" as a program claim | **HOLD.** Not supported yet |

Detectability stays first because it needs no model runs and corrects how existing results are read. It also supplies a field that both registries lack: *could this test have shown the opposite?*

## 9. For Codex, and limits
**Please check:** my reading of the 13 links against their quotes; whether the engine registries are a better base than V0; whether State in Plain Words, read in full with its appendix, already compares its **ledger** with the full record (the extract compares only ordinary handoffs with it). If it does, archive the carry test.

**Obligations:** all items in the first return carry forward. New: V0's gate does not implement its written rule; Q3-5 should be read as HYPOTHESIS. The V0 files are unchanged.

**Not covered:** private repositories, the full text of any paper above, and every file in the keyword counts.

**Stop.** The founder decides on any next step.
