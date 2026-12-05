# Research roadmap

## Cross-model representation alignment research (2026-11-29)

Status: Proposed; implementation and validation pending. Existing technical and release requirements remain in force.

Based on recent research (verify claims, revision and artifact rights before reproduction).

No experiment has run. No result exists.

Question: Can a simple map align the internal representations of two different models? A transfer of factual retrieval is not proof of a transfer of reasoning.

Planned work: A conditional study of ternary representation compatibility with the frozen qualified artifacts of this repository. The study starts only when its prerequisites exist. The study only reads the frozen artifacts. It does not change them. It does not change the competition rules, the benchmark, or the published results for the 183 levels. It starts no training. The published results for the 183 levels: Measured by STARGA, not yet verified by ARC Prize.

Limits: This repository stays standalone. The study uses public fixtures only. This repository builds no alignment subsystem of its own.

Acceptance: Pinned versions and fixtures. Held-out controls where applicable. Measured results, with the negative cases. A record of each unsupported case and each blocked case. No result is promoted before an independent check passes.

## Determinism records, standard-library views and load parity (2026-12-01)

Status: Proposed; implementation and validation pending. Existing technical and release requirements remain in force.

Based on recent research. No code of this section exists.

Scope limit: No entry changes the model file, the fixture, the published results, the published digests or the binaries of the backends folder. Those binaries are STARGA's commercial MIND backends for GPU and TPU. The compiler roadmap owns each shared function. This repository only consumes them. Each pointer below names an entry title of the compiler roadmap. The entries are in its sections "Deterministic numbers, parallel loops, trap records and library base (2026-12-01)" and "Compact layout, scope allocation and checked claims (2026-12-01)".

### Device run records as the determinism source (2026-12-01)

Status: Proposed; implementation and validation pending. Existing technical and release requirements remain in force.

Based on recent research. It follows the entry "Determinism and optimizer gate pack (2026-12-01)" of the compiler roadmap.

Owned work: One run record for each substrate: CPU, GPU, TPU and NPU. A record names the device, the runtime version, the digest of the input, the digest of the result and one negative control that fails. The GPU receipts and the TPU receipt in the release evidence folder are the first records. They do not change. The harness of this repository runs a program of the compiler roadmap on a device only when the device path can run it. The release evidence folder holds no stored NPU record. The browser demo runs the same program on a device NPU through WebNN and checks each decision against the published stream. This entry stores one such run as a record in the same form. A run that falls back to the CPU never counts as an NPU record.

Acceptance: Each record shows the same SHA-256 as the CPU record for the same input. A changed result byte fails the record. The record table lists a substrate as recorded only when its record is stored in this repository. No text of this repository claims equal bytes on CPU, GPU, TPU and NPU without one record for each.

### Multi-worker stream as the outside control of parallel loops (2026-12-01)

Status: Proposed; implementation and validation pending. Existing technical and release requirements remain in force.

Based on recent research. It follows the entry "Value-deterministic parallel loops on native threads (2026-12-01)" of the compiler roadmap.

Owned work: The multi-worker bench of this repository is the outside control for the parallel loops of the compiler roadmap. It decides the fixture with 1 to 24 workers. The release record shows one decision-stream digest for the counts 1, 2, 4 and 8. This entry adds two checks. One check runs the workers with injected delays. One check hashes the replies in completion order and must fail. The workers stay until the parallel loops pass their own gate and one release shows equal results. This entry changes no bench code.

Acceptance: The stream digest is equal for each tested worker count and equal to the published digest. It stays equal with injected delays. The completion-order check fails. The same stream digest holds in the CPU, GPU and TPU records. It holds in the NPU record when that record is stored.

### Published digests as regression controls (2026-12-01)

Status: Proposed; implementation and validation pending. Existing technical and release requirements remain in force.

Based on recent research. It follows two entries of the compiler roadmap. They are "One normative table of integer, conversion and evaluation-order results (2026-12-01)" and "Float fusion policy and bit-equal function versions (2026-12-01)".

Owned work: The published selftest digest and the published decision-stream digest are outside regression controls for the number table of the compiler roadmap. The sources use fixed-point integer arithmetic with shifts, masks, division and remainder. Each new compiler release, each cell of the table and each bit-equal function version builds the program again on x86-64 and AArch64. The build compares both digests. A cell or a function version that moves a published digest goes back to the compiler roadmap and stops that cell. This repository changes no source to make a digest match.

Acceptance: Both digests equal the published values for each compiler release, each cell and each bit-equal function version. This holds on CPU (x86-64 and AArch64) and in the GPU and TPU records. It holds in the NPU record when that record is stored. A planted change in a copy of the selftest generator turns the selftest digest red (positive control).

### Standard-library copies become views in a new release (2026-12-01)

Status: Proposed; implementation and validation pending. Existing technical and release requirements remain in force.

Based on recent research. It follows the entry "Shared leaf modules of the standard library (2026-12-01)" of the compiler roadmap.

Owned work: The root folder holds 12 units split from standard-library modules for the community check. They cover the file system, JSON and SHA-256. The program source holds its own SHA-256 module. Each copy becomes a call of the shared leaf module when that module exists and a parity test shows equal bytes on test vectors. A view changes the program text, so it changes the unit digest. The change needs a new release of this repository. The selftest generator stays frozen. A copy with different bytes stays as a declared separate item.

Acceptance: The selftest digest, the decision-stream digest and the community count check stay equal after the change. The unit digest changes only in the release that makes the change. The count of private copies falls and never rises.

### Weights and fixture load parity (2026-12-01)

Status: Proposed; implementation and validation pending. Existing technical and release requirements remain in force.

Based on recent research. It follows the entry "Verified in-place image load (2026-12-01)" of the compiler roadmap. It starts only after the compiler roadmap implements that entry and the entry "Verified read-only views and arena state images (2026-12-01)".

Owned work: A later parity pilot. The weight loader and the fixture reader run beside the standard image check. The weight file in both forms and the fixture file keep their bytes, magic and version. The hand loader stays the reference. If a schema cannot describe a layout, the hand loader stays for that layout. It then takes only the shared refusal classes and the shared cursor.

Acceptance: Both paths accept and refuse the same files of one fixture set. The set covers each refusal class of the loader: read error, header, shape, size and value. The weight file keeps its published SHA-256. The mutants of the check die in the tests.


## Cryptographic agility and evidence continuity (2026-12-05)

Status: BACKLOG / NOT_RUN. Extend existing ownership and interfaces; all eligible new implementation and tests Pure MIND. Existing security and release gates prevail. No production migration authorized.

Standalone evidence consumer only: preserve all frozen model, fixture, published SHA-256 digests, competition results and qualified binaries. Evaluate a separately versioned optional authenticated artifact manifest and future renewal links using qualified native verification; do not rewrite published identities or change scores. Test altered fixtures, unknown profile and legacy verification; no new training or product dependency.


## Machine-native program synthesis and verified evolution (2026-12-05)

Status: proposed / NOT_RUN. Research intake; no implementation or release claim.

Research-only feasibility of native constrained IR/operation proposal output and typed learned functions, only if compatible with current model architecture and release gates. Compare source text vs typed output at matched budget on synthetic heldout tasks; measure correctness, invalid admission, tokens/latency, abstention and replay on qualified targets. Frozen weight digest, symbolic checking and algorithmic fallback mandatory; no training or architecture migration authorized.

Worker: inspect HEAD, reconcile existing work, record ADOPT / MERGE / DEFER / REJECT with rationale and prerequisites; preserve active priorities and existing approval gates. Eligible native work Pure MIND; independently verify before promotion. No training, spend, deployment or publication authorized.


## Deterministic epistemic intelligence — EpICL research (2026-12-05)

Status: PROPOSED / NOT_RUN. Reference: https://arxiv.org/abs/2612.04473 ; https://github.com/ElSacho/EpICL . Tabular findings do not establish generalization. Pin source/version and code/data/weight rights separately.

Investigate native model epistemic-head feasibility only if current architecture supports it; start synthetic continuous tabular prediction and distinguish latent-function credible interval from observation interval. Test joint vs marginal scores, OOD/noise shift, calibration and deterministic qualified replay versus independent oracle and matched-budget ensemble. No training/checkpoint import or architecture change authorized.

Worker: inspect HEAD, reconcile overlapping contracts, record ADOPT / MERGE / DEFER / REJECT with evidence and prerequisites; preserve existing priorities and compiler/security/release gates. Eligible native work Pure MIND; independently verify, test/debug and commit eligible authorized work only. No new training, spending, deployment or publication authorized.


## Adaptive memory routing — Ark research extension (2026-12-05)

Status: BACKLOG / NOT_RUN. Reference: https://arxiv.org/abs/2612.06276 ; https://github.com/goombalab/ark . Pin upstream revision and artifact rights before reuse; reported results are not native results.

Optional native model feasibility only after current architecture/release gates: evaluate causal selective exact retention plus bounded recurrent state if compatible, deterministic tie and mask behavior, dynamic quota and source-backed recovery where permitted. Compare current baseline and fixed/adaptive routing at matched quality/resources on synthetic long-context recall, interference and heldout tasks; no assumed Ark transfer, architecture migration or training authorized.

Worker: inspect HEAD, reconcile existing work, record ADOPT / MERGE / DEFER / REJECT with evidence and prerequisites; existing priorities and compiler/security/release gates prevail. Eligible native work Pure MIND; independent oracle and test/debug/verification before promotion. NOT_RUN alone is not a blocker for eligible authorized work. No training, spend, deployment or publication authorized.

## DRFC — Dendritic Resonance Field Computing (2026-12-05)

Status: BACKLOG / NOT_RUN. Source: https://doi.org/10.1038/s41467-026-77929-8 ; reference https://github.com/BICLab/Dendritic-Foundation-Model/tree/ff6d6a3feac0eafd3fb26441087c2e7db6724d8f . Audit rights, scope and dependencies; independent Pure-MIND work only.

Optional native model feasibility after existing causal/model gates: compare fixed block, selectively updated and hybrid recurrent compartments at equal parameters/data/compute; no RFN equivalence or automatic architecture migration. Small reference first, then held-out quality, recall, drift and long-context scale gates; no training authorized.

Worker: inspect HEAD and existing contracts; ADOPT/MERGE/DEFER/REJECT with evidence and prerequisites, freeze fixtures, independently verify eligible authorized work, test/debug and commit. Existing priorities, compiler, security, architecture and release gates prevail. No training, spend, deployment or publication authorized; no claimed upstream performance transfer.
