# REDISCOVERY-006 — When praise becomes a decision

**Finding.** An archived exchange contains a concrete example of a model enlarging the scope of a human statement. This gives the memory research a case where the original words could be carried forward accurately and the resulting decision could still be wrong.

## The exchange

In [the old SUN liaison chat](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/City_Infrastructure/Sentinel%20City/Internet%20Garden/maxlaboratories.com/connecting/SUN-LIAISON-NET-03/now%20youll%20notice%20that%20file%20isnt%20here%20but%20its%20in%20github%20and%20we%20all%20know/hold.md) the opening text describes experimenting with version control in conversations with LLMs. The response attributes the words “nice job Sun you did your job perfectly” to a commit. It treats that as final approval, declares the entire campaign closed, then asks for a formal closure record to be created.

Three questions have different evidence requirements.

| Question | What this file supports |
| --- | --- |
| Did the model interpret a comment as praise? | Yes, directly visible in the response. |
| Did the founder authorize closing every related task? | Unresolved. Even accepting the attributed wording, its scope is unclear. |
| Was closure actually recorded? | Unresolved. The response proposes a further step. |

A targeted search of the public Continuum default branch found that wording only in this file. I could not independently establish the quoted commit. Operational completion and administrative closure could be distinct. The file alone cannot settle either, and no claim is made about the actual system or its security.

## What the earlier design already anticipated

- [Pando chat, opening invariants](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/City_Infrastructure/Sentinel%20City/Internet%20Garden/Pando%20SCS1/gpt%20on%20PANDO%20fitting%20into%20business%20ops/hold2.md#L7-L16) pairs replaceable workers with an append-only history. This is an architectural proposal.
- [Coherence Anchors 4.1–4.2](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/01_KERNEL/LLM%20governance/COHERENCE_ANCHORS_v1.1.md#L168-L210) preserves raw outputs and requires a dated correction with a reason, corrected entry and original reference. That protects the history even if a recorded assertion is later rejected.
- [Execution tracking](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/02_RUNTIME_ENGINE/DECISION_EXECUTION_TRACKING_SPEC_v1.0.md#L107-L126) separates COMPLETE from CLOSED. Proof, date and summary are required for COMPLETE. Founder acknowledgment and archival are a further transition. [The worked example](https://github.com/skyhacker156/Sentinel_Continuum/blob/7d1fa7fffa0d01d65153cffd10a71a7b4537050b/02_RUNTIME_ENGINE/DECISION_EXECUTION_TRACKING_SPEC_v1.0.md#L358-L369) assigns these steps to different actors. It is illustrative. I have no evidence this specification governed the chat at the time.

## A sharper question for cumulative research

[005](https://github.com/skyhacker156/Sentinel_Research/blob/9842e02b51865115a7b7423a7f7d8c21827723c4/rediscovery/005/README.md) asked whether a retained label preserves the decision. Here the error can occur before compression. A raw transcript establishes that a model **asserted** closure. Any later summary that treats this assertion as independent evidence of authorization can amplify the original error.

For a consequential claim, follow its references back to the first supporting observation. If every path ends at the same assertion, ten faithful summaries still supply only one source. Check the actor, action and scope of that source against the proposed decision. A correction should prompt review of dependent conclusions, leaving unrelated conclusions intact.

**Reusable review case.** Given only this exchange, a successor should preserve the praise as attributed, keep campaign closure unresolved and name the missing evidence. A blanket refusal also loses information. A separate positive case with genuine closure evidence is needed to check whether a reviewer can recognize justified approval. The worked example above is suitable for illustrating the distinction only. This case has been seen and is unsuitable as a blind holdout.

Targeted public archive review. No inference of historical policy breach, no experiment, no private chat access. Existing STOP and HOLD decisions unchanged. Activation NONE.
