# Research roadmap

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


## Qualified native heterogeneous execution (2026-12-06)

Status: BACKLOG / NOT_RUN; planned under existing priorities and owner gates. Inventory and reuse current contracts before implementation. Pure MIND wherever supported; explicit minimal bootstrap boundary.

Extend existing device run records only after shared compiler/runtime gates: evaluate ternary operator lowering, persistent buffers, bounded dispatch and explicit CPU fallback using identical published model and held-fixed decision fixtures. Report memory, throughput and energy separately from decision parity; no changes to published model, binaries, results or digests; no new backend owner.

Acceptance: pinned artifacts and independent CPU oracle, differential and negative tests, actual-device qualification where required, declared substrate tier, reproducible evidence and matched benchmarks; unsupported/NOT_RUN is not PASS. Documentation only; no hardware access, procurement or deployment initiated.

## Accelerator execution qualification (2026-12-06)

Status: BACKLOG / NOT_RUN. Research qualified execution portability for existing model workloads with fixed model/configuration and exact or declared numerical contract; do not modify published artifacts or claimed metrics.

Acceptance: merge overlap with existing contracts; independent reference, negative controls, distinct offline/emulated/physical results, pinned configuration and reproducible output. Fail closed on unsupported capabilities or unsafe conditions. Pure MIND where supported, explicit platform/compiler blockers. No implementation, hardware access, spend or deployment authorized by this entry.

## CCTG — Computational Complexity and Tensor Geometry (research review, 2026-12-08)

Status: BACKLOG / NOT_RUN. Existing acceptance, priority and stop gates prevail.

- [ ] Future research only: qualify shape-specific and structured inference kernels against pinned public fixtures, model-quality and deterministic output constraints; do not alter released results, digests, model files or binaries.
- [ ] Review the [9/4 upper bound](https://github.com/openai/math/tree/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026), [claimed matching lower bound](https://github.com/openai/math/tree/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026) and [polynomial packing](https://arxiv.org/abs/2610.28627). Pin source revisions; independently check relevant claims.
- [ ] Gate adoption on correctness, declared arithmetic model, resource costs, numerical stability where applicable and reproducible evidence. The claimed bound is for exact dense square formal arithmetic circuits, not wall time or all workloads. Retain baselines and reject regressions; no implementation, spend or deployment authorized by this entry.
