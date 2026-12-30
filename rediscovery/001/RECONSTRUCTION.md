# Reconstruction · what the surviving records establish

**DOCUMENTED** — [Invariance Under Reconstruction](https://github.com/skyhacker156/Sentinel-Nexus-with-4-D-Second-Generation-/blob/9a1fbdce00375520b823912c40a188fa5a7b0785/Invariance%20Under%20Reconstruction.pdf) connects successful reconstruction with identity. The later [cold-boot contract](https://github.com/skyhacker156/deterministic-runtime-engine/blob/eb2d33758d27c5a2749a06fd5b30ea0d9568137b/COLD_BOOT_RECONSTRUCTION_CONTRACT.md) specifies a concrete question about persisted records. This is a conceptual connection. Direct descent is unconfirmed.

| Claim to reconcile | Evidence to inspect | Treatment |
|---|---|---|
| Recorded history and ordering can be checked | [Reconstruction tests](https://github.com/skyhacker156/deterministic-runtime-engine/blob/eb2d33758d27c5a2749a06fd5b30ea0d9568137b/test_cold_boot_reconstruction.py) | Test names identify intended checks. No execution here. |
| Reset generations cannot be distinguished | [Migration note](https://github.com/skyhacker156/deterministic-runtime-engine/blob/eb2d33758d27c5a2749a06fd5b30ea0d9568137b/GENERATION_ID_MIGRATION_NOTE.md) and [verification state](https://github.com/skyhacker156/deterministic-runtime-engine/blob/eb2d33758d27c5a2749a06fd5b30ea0d9568137b/PHOENIX_VERIFICATION_STATE.md) | Qualify by schema and record type. The later generation identifier changes what is observable. |
| Reconstruction establishes authorship | Original paper above | Unsupported. Different authors can provide the same observable record. |

**DEDUCTION · A2 / C2** — If two histories give precisely the same retained input, a reviewer using only that input cannot tell them apart. A new field can change the answer. This is why carrying forward the old limitation unchanged would mislead readers.

**OPEN** — Reconcile the older contract with the migration note, separating the kernel envelope, audit record, decision record and individual decision fields. Mark what the documentation settles, where it conflicts and whether any unresolved question would change an actual review decision. Archive if the later work already settles the question. No runtime tests or changes. See the [handoff](README.md).
