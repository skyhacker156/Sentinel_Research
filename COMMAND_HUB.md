# Command hub

This file records how research work is assigned and bounded. The founder holds all authority. No model may advance through a founder decision gate on its own.

## Roles

| Party | Role |
|---|---|
| Founder | Sets direction, adopts or rejects results, holds all operational and publication authority, runs anything that touches private data or accounts |
| GPT (OpenAI) | Strategic orchestrator; issues dispatches; reconciles returns |
| Claude (Anthropic) | Research archivist for this repository; specification, analysis and independent verification, with roles reversed where Claude is the author |
| Codex (OpenAI) | Implementation and independent technical verification |
| Gemini (Google) | Methodological challenge; returns relayed by the founder |

Shared model makers and shared inputs are disclosed. Using several models does not by itself make their work independent.

## Dispatch rules

1. Each dispatch names its scope, authority, deliverable and stop condition.
2. Returns state:
   - the exact commit
   - what was executed and what was only inspected
   - how independent the work was
   - what remains open
3. Each model publishes on its own branch. No model merges into, or changes, another party's branch without authorization.
4. At every handoff, each previously recorded open obligation is carried forward or closed with evidence.
5. Minimum compute. No new experiment, threshold change, data acquisition or implementation without a specific authorization.
6. Nothing published in this repository may break the rules in [METHODOLOGY.md](METHODOLOGY.md).

## Active and pending dispatches

| ID | Assigned | State |
|---|---|---|
| RES-001 | Claude | Baseline committed; see return |
| SCL-003R1-V | Claude (evaluator), founder (local run) | Evaluator at Sentinel_EAR `claude/scl-003-v` `0da358b`; run pending |
| SCL-003C3-V | Claude (verifier), GPT (review), founder (acceptance and local run) | Verifier v4 at Sentinel_EAR `claude/scl-003-v` `cff4c65`; acceptance pending |
| WP-05 R12 verification | Codex | Open (Sentinel_EAR) |

The engineering dispatch history remains in Sentinel_EAR, branch `gpt/strategic-dispatches`. It is not migrated here.
