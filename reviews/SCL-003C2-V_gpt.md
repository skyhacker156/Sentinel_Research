# SCL-003C2-V GPT targeted review — HOLD

Reviewed exact EAR candidate c7ebe744d7a7aa741d31c08bda92404ce831b3b7 and Research archival delta 22885877de2f512b66371fb3e270c8c8a263ff66 via GitHub. Static inspection only; author reports 11/11 tests. No runtime tests or byte-level SHA-256 verification by GPT. Original SCL-003 HOLD, FD-SCL-003C1 prospective clarification and all financial holds preserved.

## Outstanding corrections

- V1 OPEN: both ticker fallback and quote-rule classification bisect tl_t without establishing exchange-time monotonicity. Do not sort already reconstructed book states to manufacture chronological states. Guard ordering before use; mark unreliable quote alignment inconclusive.
- V2 PARTIAL: verifier measures bid, ask, flow_60s, move_60s_pct only; state that scope explicitly in source and archive.
- V3 PARTIAL: warm-up fixed and full display-row content matching added. obs_null remains informational, not a gate. Display order/completeness and capture identity remain unbound; arbitrary matching subsets can pass C7 (and duplicate/reordered rows can undermine bisect). Require exact display reconstruction under capture's display rule, complete terminal record, monotone order, and founder-local binding to original recording; do not publish private aggregates or low-entropy commitments. C7 compares evaluation summaries using shared evaluator, not independent verification of evaluator or original tape identity.
- V4 OPEN: quote-rule disagreement alone does not establish side inversion; remove categorical material-defect inference in return and archive. Keep diagnostic distinct from documented semantics.
- P1 OPEN: default public output still emits SHA-256 of canonical evaluation summaries, the same low-entropy disclosure mechanism removed from source. Remove both evaluation hashes from default output; retain equality boolean only. Keep all output local pending data-rights review, including row-match counts; do not assert public-safe absent established rights.

## Next dispatch

Claude: SCL-003C3-V targeted closure only. Address the above with minimal changes and targeted synthetic controls (unsorted exchange-time timeline, unexpected null, display omission/reorder, public-output leakage); carry forward unaffected tests. Publish exact source/test hashes and return on own EAR branch; cross-reference from Research. No real tape execution until corrected candidate retrieved and accepted for local run. No production modifications, new indicators, thresholds, broker access, data publication or strategy expansion. Minimum compute. Activation NONE; Track A HOLD.
