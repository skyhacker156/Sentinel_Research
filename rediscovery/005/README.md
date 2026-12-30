# REDISCOVERY-005 — When does a handoff preserve the decision?

**Documentary finding.** An earlier Sentinel record can preserve its exact wording while losing the distinction a successor needs to act. The most concrete example is a single status label. The most useful numerical example measures how many revisions an old conclusion can withstand.

This pass screened text from 30 additional public PDFs and followed selected passages into Continuum specifications, observer mathematics and review records. Coverage was selective. No Grok conversations, sealed data, Stage 2 material or new experiments were used. All dispositions remain unchanged.

## 1. One label hides several different instructions

The following documents coexist at the same Sentinel_Continuum revision.

| Record | What the reader can infer |
| --- | --- |
| [Routing matrix, status definitions](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/02_RUNTIME_ENGINE/DECISION_ROUTING_MATRIX_TEMPLATE_v1.0.md#L115-L132) | PENDING awaits approval. BLOCKED denotes rejection. IN_PROGRESS implies approval and execution. |
| [Same matrix, signing transition](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/02_RUNTIME_ENGINE/DECISION_ROUTING_MATRIX_TEMPLATE_v1.0.md#L185-L188) | Signing moves a decision to IN_PROGRESS. The blocked path instead leaves it PENDING and escalates. This conflicts with the earlier distinction unless different fields are intended. |
| [Acknowledgment protocol](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/02_RUNTIME_ENGINE/DECISION_ACKNOWLEDGMENT_PROTOCOL_v1.0.md#L295-L332) | A valid acknowledgment moves PENDING to ACKNOWLEDGED and starts a clock. A deadline can trigger escalation. A receipt alone supplies no evidence that work began. |
| [Execution tracking](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/02_RUNTIME_ENGINE/DECISION_EXECUTION_TRACKING_SPEC_v1.0.md#L45-L78) | Acknowledged work can still be PENDING while awaiting a prerequisite or the start of work. |

The latter two can be compatible stages. Consider an approved, acknowledged item with no work started. A signed route may say IN_PROGRESS, the receipt ACKNOWLEDGED and execution PENDING. This is a specification example. No running system was shown to have mishandled it.

**Which question would the ambiguity change?** Waiting for approval and a blocked item awaiting escalation may both rule out starting work. They lead to different answers when asked whether to escalate. A handoff can be sufficient for one question and inadequate for the next.

The version matters too. [Sol Decree v1.0](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/aa89637060cbfefb911b2ca547a9618b6655a8cc/Sol%20Decree%20Specification%20v1.0.pdf) ties canonical status to Founder validation. [v1.1, §§4–6](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/aa89637060cbfefb911b2ca547a9618b6655a8cc/Sol%20Decree%20Specification%20v1.1.pdf) specifies Guardian review, Founder approval, registration and immediate activation on registration. A signature by itself cannot establish the registration time. These are specifications, with no presumption that a particular decree took effect.

## 2. The mathematical test was already in the archive

[SVIF, §§5–7](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-/blob/aa89637060cbfefb911b2ca547a9618b6655a8cc/SITF%20Visibility%20%26%20Intelligence%20Framework%20%28SVIF%29.pdf) proposes inferring hidden processes from visible traces such as timing and return addresses. Different internal routes could produce the same trace. The narrower question is whether that ambiguity changes the decision.

[OBS-NOTE-001, 16 December](https://github.com/skyhacker156/Sentinel_EAR/blob/d84a2dc6f0ed4327f3d3d8d0969c9a1bed7795f3/obs-note-001/OBS-NOTE-001.md#L23-L28) explicitly intersects the sets of optimal actions under each compatible world. [DSM reconciliation, §1](https://github.com/skyhacker156/Sentinel_EAR/blob/7c7f1ef5179f6aace6d55a2b8047959e19270ff3/DSM-001-A-C1_CLAUDE_RECONCILIATION.md) distinguishes a common optimum from universal uniqueness. This predates the [003–004 synthesis](https://github.com/skyhacker156/Sentinel_Research/blob/da9ecedbe7999f7f0990b6acdab526bf31cf2bb8/rediscovery/004/README.md). Credit the earlier work for the core idea. Permissibility and expected-loss optimality are separate criteria.

Let h(s) be the record handed forward from state s. Fix the question and governing version.

- To reproduce a specified decision d exactly, h(s) = h(t) must imply d(s) = d(t). This is also sufficient because each visible label then determines a single answer.
- To choose any permissible action, every populated label class must have a nonempty intersection of its states’ allowed action sets. Choose a member of that intersection. If it is empty, each proposed action fails somewhere in the class.

For the routing case, preserve the relevant approval, acknowledgment, work-start and escalation evidence separately, with source version and timestamp. Unknown stays unknown. Ask for the smallest missing fact that separates actions. A full reconstruction may be unnecessary.

## 3. How much correction can a settled claim absorb?

[BND-004-C, line 32](https://github.com/skyhacker156/Sentinel_EAR/blob/1c71ae46d4a07cc940213a56b71c737c56facc94/BND-004-C_CLAUDE_REVIEW.md#L32) uses an if-and-only-if condition for persistence. Its scope matters. Let W and V be the earlier and later nonempty possible-world sets in a fixed universe. An established proposition G has W ⊆ G.

- For **this G**, the exact later test is V ⊆ G. If W = {60, 61} and V = {61, 62}, the claim “at least 60” survives even though 62 is new.
- For **every unrestricted earlier guarantee**, V ⊆ W is necessary and sufficient. Necessity follows by choosing G = W. Sufficiency follows by inclusion.

The example allows a revision of assumptions. Under a fixed model retaining all evidence, consistent histories already nest. Empty compatibility calls for conflict review. Keep the target fixed throughout.

**Derived sensitivity check.** [OBS-NOTE-001, fixed cohort](https://github.com/skyhacker156/Sentinel_EAR/blob/d84a2dc6f0ed4327f3d3d8d0969c9a1bed7795f3/obs-note-001/OBS-NOTE-001.md#L30-L51) has 52 agreements, 13 disagreements and 35 unresolved outcomes. Under its equal-magnitude, two-outcome absolute-loss model the final agreement count ranges from 52 to 87. Retention is uniquely optimal above 50, all three actions tie at 50, and reversal wins below 50.

Now allow up to k released labels to be wrong, with the cohort, magnitude and possible outcomes unchanged. The minimum final agreement count is max(0, 52 − k). This bound is attained by correcting agreements to disagreements and assigning every unresolved case to disagreement.

| Allowed corrections | Minimum agreements | What survives |
| --- | ---: | --- |
| 0 | 52 | Retain uniquely |
| 1 | 51 | Retain uniquely |
| 2 | 50 | Retain remains optimal, uniqueness can fail |
| 3 | 49 | Reversal can win |

Thus the same record tolerates one correction for a unique answer and two for a permissible optimum. These are hypothetical budgets. No errors were observed or alleged. The calculation gives no forecast for a new cohort.

## 4. Did an actual handoff destroy an option?

[Blind-first governance](https://github.com/skyhacker156/Sentinel_EAR/blob/249ef2e73349ceb7e11ec414464d2ab68f3b8d1b/governance/SL-GOV-BLIND-FIRST-001.md) protects a first assessment before exposure to earlier verdicts. The [C2V refusal record](https://github.com/skyhacker156/Sentinel_EAR/blob/249ef2e73349ceb7e11ec414464d2ab68f3b8d1b/governance/C2V_REFUSAL_RECORD.md) documents prior authorship and exposure affecting reviewer selection. [Codex Stage 1, Q9](https://github.com/skyhacker156/Sentinel_EAR/blob/5fdfb7b9d97b475798e392b30bf2aa4d80e9b445/BRIDGE-001-B-C2-V_STAGE1.md) discloses background and limits isolation to procedure.

This is a near match for 004. Once exposed, that reviewer cannot truthfully report having been unexposed in that context. Another reviewer may remain available. The records do not establish two simultaneously permitted choices at one cutoff, a branch that eliminated the last common continuation, and dated evidence arriving by the relevant deadline. Reading a prohibited verdict cannot serve as the second permitted choice.

[BND-005-A](https://github.com/skyhacker156/Sentinel_EAR/blob/bfc2209742ade80a98a4f7ca063a68cacce656c8/BND-005-A_CLAUDE_ASSESSMENT.md) already discusses waiting for information against deterioration. Preserve its disposition and the [prior comparison STOP](https://github.com/skyhacker156/Sentinel_EAR/blob/6a65db3a37b2dda27ab173396925f913edbbee43/SENTINEL-COMP-001-C.md). No new novelty claim.

## Return to the archive

For a dated chat candidate, retain the exact decision question, rule version, evidence available at the cutoff, both permitted choices and the next dated observation. Check whether the later action remained possible after each choice. A changed label alone cannot settle that question.

**Activation NONE.** Documentary review only.
