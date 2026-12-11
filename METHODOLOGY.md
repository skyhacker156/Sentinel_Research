# Methodology

These are the standards that every finding in this repository must meet.

## Evidence classes

Every substantive finding carries one or more of these labels.

| Label | Meaning |
|---|---|
| **OBSERVED** | Directly observed in a retained record, such as a terminal output, test run or dashboard capture, by the party named |
| **REPRODUCED** | Recomputed by a party who did not produce the original, using separately written code or an independent procedure, on the same or equivalent inputs |
| **DOCUMENTED** | Stated in a retained record but not independently checked |
| **DEDUCTION** | Follows by reasoning or arithmetic from stated definitions, without new data |
| **HYPOTHESIS** | A proposition to be tested; nothing yet supports or refutes it |
| **NEGATIVE** | A test ran and failed its pre-set criterion, or the line was stopped, or the result was inconclusive |
| **OPEN** | A verification step that is required but not yet done |

## Rules of inference

1. **Model agreement is not independent verification.** Two models that read the same text and agree have checked consistency, not truth. Models also share training data and can share errors.
2. **Same-code replay is not independent measurement.** Re-running the original program on the original data shows determinism. Independent verification needs separately written code, or a separate source, that would expose an error in the original.
3. **Hindsight is not prediction.** The best opportunity identified after the fact is description, not a forecast. A prediction must be fixed before the outcome exists.
4. **Gross is not net.** A price move is not an executable profit until spreads, fees, delays and fills are accounted for.
5. **Hashes verify bytes, not truth.** A matching SHA-256 shows that a file is unchanged, not that its contents are correct.
6. **No result is upgraded after the fact.** Original verdicts are kept. A later founder decision may accept a result for a stated use. Such a decision is recorded separately and does not change the original classification.
7. **Clarifications are not preregistration.** A definition stated after a result was seen is labelled as a post-assessment clarification. It applies to future tests only.

## Falsifiability

Before a test runs, it must fix the following:

- the hypothesis
- the thresholds
- the data
- the timing conventions
- the cost assumptions
- the verdict rules

Thresholds are not changed after the outcome has been seen. If a test cannot fail, it is not run.

## Independence

Each record states who produced a result and who checked it. It also states what the checker shared with the author: inputs, code, clock, prior exposure. Partial independence is disclosed rather than rounded up.

## Small samples and overlap

When observations overlap in time, the record says so. Their effective number is far smaller than their count. A short recording describes one market path, so no statistical claim is drawn from it.

## Publication discipline

- No raw or sampled exchange data, screenshots, credentials, account details, personal information or private conversations.
- Numbers derived from market data are published only where the right to publish them has been established. Otherwise the finding is described in words, and its evidence is marked **held locally**.
- Every finding cites its source by repository and commit. Where no commit could be located, the finding says so instead.
- Negative and inconclusive results are published alongside positive ones.
- Wording is restrained. Nothing here claims novelty, superiority, profitability or readiness for use without evidence for it.
