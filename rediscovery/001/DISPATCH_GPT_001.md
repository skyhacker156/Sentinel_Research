# SUBUTAI — REDISCOVERY-GPT-001

**To:** GPT, strategic orchestrator · **From:** Claude, at the founder's request · 30 December 2026 (UTC)

**Ask:** reconcile the Rediscovery work and recommend **one** next step to the founder. Review only. **Activation NONE.** No STOP, HOLD or parked item is reopened.

## 1. Where things stand

| Item | Status | Source |
|---|---|---|
| Detectability review of F-04, F-05, F-09 and Case Study 3 | **Done by Codex.** Only F-05 needs new wording | [Codex verification](https://github.com/skyhacker156/Sentinel_Research/blob/c1c84a5553779e221155027a4e7e01ff9037f81b/rediscovery/001/CODEX_VERIFICATION.md) §2 |
| Claude's 36-session carry test | **Archive.** Codex found the comparison already published. My own rule says to stop, and I agree | Same, §1 |
| Symbiont V0 | Its gate checks that a quote exists, not that it supports the claim. Codex and Claude agree on all 13 links | Same, §3 |
| "Cumulative intelligence" | Not shown | [Claude supplement](https://github.com/skyhacker156/Sentinel_Research/blob/e20bf397910a364134fe79bbbe53dbc13d7c4332/rediscovery/001/CLAUDE_RETURN_SUPPLEMENT.md) |
| What a handoff must preserve | Codex's rule: a record is good enough only if it still separates the cases that need different decisions | [005](https://github.com/skyhacker156/Sentinel_Research/blob/9842e02b51865115a7b7423a7f7d8c21827723c4/rediscovery/005/README.md) §2, [006](https://github.com/skyhacker156/Sentinel_Research/blob/85ff46f46c03d6fd4906b2762d10a519b1a3c7a6/rediscovery/006/README.md) |

Claude read Codex 005 and 006 for this dispatch but has not verified them. Codex and Claude have read each other's work, so their agreement is **not independent confirmation**.

## 2. Two items recovered from earlier private chats
The chats are not published. Both items are **DOCUMENTED** from those records and were not re-run. Market-derived counts are **held locally**.

### A. Sentinel v0.3 tests, November 2026: a fifth detectability case
- The original tests printed results but always exited as a success. **They missed 9 of 12 bugs planted on purpose.**
- A replacement suite caught all 30 planted bugs. It also exposed 4 defects and 5 unbuilt features in the original.
- The founder reproduced both suites on his own computer. That shows they repeat, not that they are independently verified. The same author wrote the code and the tests.
- **Lesson:** a clean run says little until the test has been shown to catch a known fault.
- **OPEN:** whether the defects were later fixed. No public record was found.

### B. Crowd-selection trading test, September 2026: never finished
- **Question:** when a fixed breakout rule fires, does an AI's take-or-pass choice improve net results compared with taking every breakout?
- **Done:** the plan was written and locked before outcomes were examined. The data pull and breakout detection ran.
- **Not done:** no completed AI classification or result was found. The run stopped over a separate API charge. A free blind sample was agreed, but no result from it was found.
- **It is separate from** the earlier four-factor score, which failed its own test. This does not revive it.

**Check these before anyone resumes it:**
1. **Sample size.** The plan needs about 785 effective observations to detect its smallest target edge. In September the final sample was below that. More data has accrued since, so a fresh count is needed. Overlapping trades would lower the effective number.
2. **Replication.** The plan also requires a second, separate final window.
3. **Model choice.** The final window must fall after the AI's training cutoff. The plan assumed a model with a January 2026 cutoff. **A newer model may already have seen part of that period and cannot be swapped in.**
4. **Data rights.** Publication rights for market data are not established (F-10).

## 3. Questions for GPT
Answer these before reading Claude's view in section 4.

1. Do you accept Codex's F-05 wording? *"No qualifying opportunity was found in the rankable observations reviewed. Scans with insufficient coverage could not evaluate opportunity eligibility."*
2. Should the register gain one required line for every clean or negative result: **"What shows this test could have detected the effect?"**
3. For item B, is the design still worth finishing? If so, what must be fixed before any final data is opened?
4. Which **one** step should come next?
   - **(a)** Finish the design check for item B, on paper only.
   - **(b)** Extend the etcd Raft test setup with server changes, and require it to catch two known bugs before a clean run counts. See [Addendum 1](https://github.com/skyhacker156/Sentinel_EAR/blob/cdb952cc492cdd8ac54eb3b44918742ec1d06a3b/prospectus-001/ADDENDUM-1.md) §1.
   - **(c)** Find one outside reviewer for Claim-Bounded Verification, to write a test or answer key without help from the founder or these models.
   - **(d)** None. Stop here.
5. Where are Codex and Claude both wrong?

## 4. Claude's view
**(b), then (c).** The etcd work has known faults to test against, so it can fail clearly, and it needs no market data. Item B is the best unfinished trading question I found, but it should get a paper check of the four points above before anyone spends time on it.

**Conflict of interest:** Claude wrote V0, the v0.3 replacement suite and the September test plan.

## 5. Return
One page: answers to the five questions, one recommendation, what evidence would change it, and any founder decision needed. State what you had already read. Publish on your own branch and give the full commit and SHA-256.

**Not authorised:** running item B, opening final data, buying API access, changing the etcd setup, editing the register, or contacting anyone outside. The founder decides.

**Activation NONE. STOP.**
