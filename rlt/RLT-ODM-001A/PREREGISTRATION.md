# RLT-ODM-001A — Optical Delay Memory Feasibility
## Preregistration v1.0 — 2026-12-28

**Status:** REGISTERED; execution approval pending. No implementation, simulation, proof search, benchmark, or hardware experiment has been run for this registration. Source discovery, inspection of the four README/documentation files, and illustrative order-of-magnitude arithmetic are disclosed exploratory activities. This is a new RLT investigation, not a validation of an existing optical-memory implementation or a claim of affiliation with Deniz Eren, Moonshot AI, or any upstream maintainer.

**Primary repository:** thinkthoughts/MoE-Infinity. **Branch:** rlt-odm-001a. **Registered owner:** RLT research (thinkthoughts). Do not merge into upstream, contact authors, purchase hardware, or download model weights under 001A.

## 1. Question and scope

Can a serial recirculating fiber delay memory storing read-only routed-expert weights meet a useful storage-service envelope for single-stream sparse MoE inference? Distinguish (i) mathematical necessary bounds, (ii) idealized causal discrete-event retrieval simulation, (iii) optional real-trace generalization, and (iv) physical implementation, which is out of scope.

The motivating proposal was Deniz Eren's LinkedIn post on replacing expert DRAM with an optical delay loop. No public implementation of that proposal has been obtained; the previously indexed Deniz-Eren/local-llm endpoint returned GitHub API 404, so do not treat it as a pinned source. The simulation is an independent abstraction. Signal loss, noise, FEC, regeneration, synchronization, PCIe, dense layers/KV cache, routing/inference computation, power, cost and reliability are not demonstrated by a favorable ideal simulation. Neither throughput nor output quality of Kimi K3 is measured. Any modeled output rate is a storage-only bound, not tokens/s of a deployed LLM.

## 2. Frozen source register

These are exact revisions observed in the forks and corresponding upstream repositories before registration.

| Role | Upstream | Fork | Revision |
|---|---|---|---|
| Primary simulator / cache reference | EfficientMoE/MoE-Infinity | thinkthoughts/MoE-Infinity | b2090f1d5b172201cb1353973d31ba597e672496 |
| Optical channel modeling reference | edsonportosilva/OptiCommPy | thinkthoughts/OptiCommPy | 7b1d02051d741a7ff27377cab10f5d7167a13059 |
| Architecture reference; no weights | MoonshotAI/Kimi-K3 | thinkthoughts/Kimi-K3 | 3cb39dfd32e51c3328e2e4b4af21341247d06c43 |
| Existing host / disk expert offload reference | ggml-org/llama.cpp | thinkthoughts/llama.cpp | e87e6459b5c1c7cb0e4262b47b70b84c98eb032c |

Read at the pinned revisions:
- MoE-Infinity: [cache simulator README](https://github.com/EfficientMoE/MoE-Infinity/blob/b2090f1d5b172201cb1353973d31ba597e672496/benchmarks/cache_simulator/README.md), including trace availability, key identity, cache and oracle semantics. Upstream explicitly does not check in its large real activation traces. Do not assume access to them.
- OptiCommPy: [README](https://github.com/edsonportosilva/OptiCommPy/blob/7b1d02051d741a7ff27377cab10f5d7167a13059/README.md); physical-layer capabilities only, not a validated closed-loop memory model.
- Kimi K3: [README architecture summary](https://github.com/MoonshotAI/Kimi-K3/blob/3cb39dfd32e51c3328e2e4b4af21341247d06c43/README.md): 2.8T parameters; 93 total layers, one dense layer; 896 routed experts, 16 selected, two shared experts. Use 92 routed layers as a **K3-shaped synthetic** workload assumption, not a claim of measured K3 routing or exact weight layout.
- llama.cpp: [MoE cache documentation](https://github.com/ggml-org/llama.cpp/blob/e87e6459b5c1c7cb0e4262b47b70b84c98eb032c/docs/moe-cache.md), including GPU cache, host tier and on-disk reads. The reference is not itself the constant-rate baseline simulator.
- Physical propagation assumption: standard fiber nominal 5 microseconds/km (ITU-T G.114, system table; https://www.itu.int/rec/T-REC-G.114-200305-I/en); set v = 200,000 km/s for all primary calculations. It is a declared simplifying assumption, not a universal speed for every optical medium.

Before running, inventory checkout identity, source/license obligations, exact environment/toolchain/checker binaries and hashes, dependencies, seeds, input and output schemas. Never silently update dependencies, substitute repositories/checkers, or use unsigned/untrusted pickle/torch files. Parse only safe canonical JSON/CSV or independently validated non-executable trace formats.

## 3. Units, equations, assumptions

Decimal TB = 10^12 bytes; bit/s rates are decimal; GiB = 2^30 bytes. C is payload bytes; Q = 8C payload bits; R is usable payload bit/s (gross rate is never silently substituted); tau = L/v seconds; L is fiber length in km. In a single loop with a continuous serialized payload, Q <= R*tau and hence L >= v*Q/R for R > 0. Framing, synchronization, error correction and idle slots can only reduce usable capacity at fixed gross rate.

For m parallel independent loops with payload rates R_i, lengths L_i and delays tau_i, the aggregate capacity satisfies Q <= sum(R_i*tau_i). If each L_i <= Lmax and sum R_i <= Rtotal, Q <= Rtotal*Lmax/v. Equal splitting of payload and aggregate rate does not shorten the ideal circulation time; increasing aggregate bandwidth is a changed resource budget, not free parallelism. Replication consumes extra payload capacity and must be accounted for.

For fixed length tau, slot start s, time t, request-to-next-start wait is w = (s - t) mod tau in [0,tau); completion requires reading the *entire* frame and adds its serialization duration. A request arriving mid-frame cannot use the partial frame unless the entire verified frame was already cached. Under independently uniform arrival phase, expected start wait is tau/2, not a guarantee for real routed accesses. Distinguish start wait from completion and end-to-end token time.

The specified screening envelope is illustrative: all loops <= 100 km, total usable payload rate <= 100 Tbps, bank payload >= 1 TB. These limits are our chosen screen for the proposal, not engineering limits of the universe. A design may fail that screen without refuting every optical-memory variant.

## 4. Predictions frozen before implementation

| ID | Prediction and falsifier |
|---|---|
| P01 | For one ideal loop, C=1 TB: at R=400 Gbps, 10 Tbps, 100 Tbps, minimum circulation periods are 20 s, 0.8 s, 0.08 s, minimum lengths 4,000,000 km, 160,000 km, 16,000 km respectively. C=2 TB doubles each. Any disagreement in exact arithmetic refutes the implementation or these registered calculations; reconcile rather than silently patch. |
| P02 | At the stated 100 km / 100 Tbps screen, total capacity is at most 6.25 GB (decimal) even over multiple loops; 1 TB would require at least 16 Pb/s aggregate at 100 km. Therefore no configuration satisfies all three registered screen conditions. |
| P03 | The single-loop 1 TB, 100 Tbps, 16 GiB persistent-cache, natural-order, uniform-routing scenario has higher median storage-service time per token than the declared 7 GB/s NVMe reference on each of four held-out seeds. Refute if any seed's median is <= its corresponding reference. This is an empirical simulator prediction, not a theorem. |
| P04 | At 1 TB, 100 Tbps, single loop, 32 GiB cache and natural order, static-hot workload mean per-seed held-out demand-hit fraction exceeds uniform workload mean by at least 0.10 (absolute). Refute if the observed difference is smaller. |
| P05 | On exhaustive small finite state fixtures, the event-model retrieval completion time agrees exactly with an independent read-only circular-stream enumeration and cached payloads are bit-identical; any mismatch falsifies the correctness claim. |

P03/P04 may be false and are **not** required to be true for a valid study. Report CONFIRMED / REFUTED / NOT_RUN per prediction separately from execution acceptance. P01/P02/P05 are exact correctness controls that must hold or be adjudicated as failures; a refuted empirical prediction never becomes a harness failure merely because it is inconvenient.

## 5. Required stages and gates

### A01 — Source and execution seal

- Pin the four exact source revisions above, toolchains, SDK build/identities, checker binaries and dependency versions. Record OS, CPU, RAM, disk, and resource limits. No GPU or model weights required.
- Fix test case IDs, fixture hashes, schemas, configuration grid and code entry points before running tests. Retain registration unchanged; any needed deviation is append-only with reason, time, changed scope and author approval before affected runs. Never backdate a seal or erase a failed run.
- Produce a content hash manifest and a one-command offline replay procedure. Missing prerequisite -> BLOCKED, never substitute.
- Gate: explicitly authorized development only after this registration. No unregistered subject work or independent-acceptance claim.

### A02 — Lean formalization, standard-unit bounds

Implement a small Lean development outside upstream code in rlt/RLT-ODM-001A/lean. Use exact natural/integer/rational cross-multiplied equations (avoid truncating division, floating point approximations, division by zero and unstated sign conditions).

Obligations (all named, statement and assumptions inventoried):
1. Per-loop capacity implies the cross-multiplied minimum length and period.
2. Positivity/nonnegative feasibility hypotheses are explicit; zero rate cannot hold positive payload.
3. Sum of per-loop capacities with a common length and total rate bound implies the aggregate bound.
4. Uniform scaling of rate and payload across identical positive partitions preserves the circulation ratio; replication cannot create new physical capacity.
5. Exact P01/P02 numerical corollaries with units including bytes-to-bits, decimal terabytes and km/s.
6. Finite circular-address offset is in range and retrieves the unique requested slot start modulo period; full-frame completion cannot precede its start or request. Model proof covers the stated ideal abstraction only.

Run Lean on the pinned toolchain; enumerate every target declaration and transitive axiom dependency, including helper declarations, with no custom axioms, sorry, admit, sorryAx, opaque counterfeit declarations or skipped obligations. Report any use of standard Lean axioms (propext, Classical.choice, Quot.sound) explicitly, not as axiom-free. Independently recheck exported proof evidence through the installed RLT SDK's genuine OxiLean and Nanoda backends, with exact versions, hashes, exit codes, receipts, and counterfeit controls. If a required independent backend or compatible export is missing, that requirement is BLOCKED; do not replace it with Lean or an imitation checker. No theorem claim beyond the actual statements.

### A03 — Deterministic circular retrieval simulator

Model read-only bank storage, one or multiple synchronized loops. All bank records represent explicit logical (layer_idx, expert_id, payload, payload digest) in correctness fixtures; workload-scale simulation uses abstract sizes and IDs only, with no huge allocation.

- K3-shaped bank N = 92*896 = 82,432 distinct routed experts. Equal-size padded expert frame E = ceil(C/N) bytes; actual represented payload N*E, rounding gap and all bandwidth/capacity accounting reported. This is a deliberately simplified model, not K3's actual serialized weights.
- Natural layout = ascending (layer, expert); assign consecutive sorted records round-robin to m loops, contiguous frames within each loop, each initially at phase zero. If m > 1, each receives Rtotal/m exact payload bit/s and its cycle uses its actual slot count. Report physical length per loop and total fiber length; no free aggregate bandwidth. Reject invalid configurations.
- One token traverses layers 0..91 in order; all 16 distinct requested experts of a layer become known together only when that layer begins. No speculative future data or oracle routing in primary results. Layer completes once all demanded experts are entirely retrieved or found in persistent cache. Timing advances by this critical-path storage stall; computation time = 0 by design. No next-layer knowledge until the previous layer completes.
- For optical misses, exact next complete-frame arrival is determined by its offset, loop phase, and serialization duration. Within each loop, disjoint frames naturally serialize; distinct loops may receive concurrently. One transient response buffer sized for at most 16 frames per layer (record as separate equal baseline assumption), no hidden persistence; cache is the only persistent fast tier. All reads are checksummed in finite fixtures; no partial or incorrect record accepted.
- Persistent byte-capacity LRU primary policy: evaluate group hit status against cache at layer entry; deterministic promotion/admission after the group completes in ascending expert-id order. Cache limited to floor(cache_bytes/E) whole entries; no hidden copies. On capacity zero, no hits. Keep actual demand hit count distinct from prefetched/covered misses; no oracle in primary. Belady and future-aware placement may appear **only** as explicitly noncausal bounds in a labeled separate sensitivity report; upstream simulator hit rates alone are not storage timing.
- Reference update is completed before next demand layer; no unmodeled queuing/parallel IO or infinite-bandwidth transfer claim. Use exact tick or rational times; report integer unit, rounding if any and independent numerical agreement. For miniature libraries, build a separate brute-force tick enumerator that does not call the event-model implementation; exhaust all request phases and slot choices for periods 1..12 ticks, with nonoverlapping slots fitting each period, plus two-loop fixtures, wrap boundaries, all-hit, zero/full cache and out-of-range/zero-rate cases. Generate a sealed fixture inventory and compare every valid result, not just aggregate counts. Use byte payloads and digest controls for these finite fixtures.

### A04 — Replay and comparisons

Required CPU-only synthetic experiment. Use Python's explicitly pinned PRNG implementation; seed independently per workload with seeds 11, 23, 37, 51. Exactly 128 decode tokens per seed; each token contains 92 layers and 16 unique routed expert IDs per layer (indices 0..895), hence 188,416 demands per trace. Sample each layer sequentially in deterministic token/layer order and canonicalize within-layer IDs ascending.

Workloads:
- Uniform: sample 16 distinct experts uniformly without replacement.
- Static-hot: hot set for layer ell = 32 successive IDs starting at (37*ell) mod 896, with wrap. Sample 14 distinct hot and 2 distinct complementary experts, uniformly within respective sets.
- Rotating-hot: same hot set, shifted by 32*floor(token_index/32) modulo 896; same 14/2 rule.

Tokens 0..31 form a disclosed training prefix (available for frequency/layout estimation only); tokens 32..127 are the primary test partition. Primary replay starts with empty cache at token 32 and phase zero; no fitting or reranking from test outcomes. Keep training and test traces/hashes distinct; no use of hold-out outcomes in tuning. Primary natural order uses no training. Sensitivity layout orders experts by descending training activation frequency with deterministic lexicographic tie break; no claim that this improves performance.

Fixed analytic table: C in {1,2} decimal TB, Rtotal in {400 Gbps, 10 Tbps, 100 Tbps}, m in {1,8,64} (all canonical analytic rows, exact). For trace replay, mandatory **primary matrix** at C=1 TB, Rtotal=100 Tbps, m=1, natural layout: all three workloads, four seeds, cache capacities {0,4,16,32} GiB; same traces and cache for both references. **Sensitivity matrix** on all twelve traces at 16 GiB: vary one factor from the primary setting (C=2 TB; rate=400 Gbps or 10 Tbps; m=8 or 64 at fixed aggregate rate; training-frequency layout) one factor at a time. No cherry-picked rows. Report per-seed and aggregate results and any missing row. Rate/length sensitivity rows may violate screening envelope; label as ideal mathematically required configurations, not builds.

Reference service models (NOT measured hardware):
- DRAM: 50 decimal GB/s payload rate; 0.1 microseconds per miss setup; serialized group transfer.
- NVMe: 7 decimal GB/s payload rate; 100 microseconds per miss setup; serialized group transfer.
- Each group's storage-service time = sum over cache misses of setup + E/rate; no service cost for hits. Same payload, cache/demand ordering and transient budget; all models omit subsequent compute and PCIe. Record explicitly that an optical architecture with local expert compute would introduce a distinct execution model; this storage-only experiment does not measure downstream transfers or guarantee fair hardware throughput.

Metrics: payload bytes/bit rate, cycle period, per-loop/total fiber length, persistent and transient cache bytes, demand hits/misses, actual bytes read, layer and per-token storage service time, median/p95/max, warm-up state, configuration and seed. Define nearest-rank percentile (sorted value at ceil(p*n), 1-indexed) and median as mean of two middle values for even n. Preserve raw per-token numeric evidence or exact sufficient summaries with trace hashes. Report both metrics and registered predictions P03/P04 (mean of four per-seed hit fractions); do not claim model inference throughput, quality or cost. No electrical bandwidth, compute or physical signal model added post hoc to primary results.

Real traces: optional separately labeled A04-R only after registration of source provenance, lawful access, exact hashes, model/phase/schema, held-out split and approved amendment *before* inspecting result statistics. Mere presence of repo scripts is not trace availability. If no authorized traces, mark A04-R BLOCKED or NOT_RUN as appropriate and state synthetic-only. No real traces are needed for core 001A; no claim of real-trace performance without this stage.

Physical propagation: OptiCommPy is reserved as a reference and possible future 001B physical-layer experiment, not an acceptance surrogate. No closed-loop loss/dispersion/ASE/BER/FEC, regeneration lifetime, hardware, routing predictor or actual inference is asserted under 001A.

### A05 — Verification controls and fail-closed evidence

Use a separate adjudicator independent of subject summary/exit code; exact required case list and evidence structure sealed before execution. Required negative controls (each individually planted, expected REJECT/BLOCKED as specified, not just an aggregate test count):
N01 wrong layer with valid expert number; N02 wrong expert number with valid layer; N03 single-bit payload modification; N04 stale/wrong digest; N05 swapped physical frame mapping; N06 request mid-frame erroneously returned partial; N07 missing wrap or off-by-one boundary; N08 duplicate requested ID/invalid group; N09 missing required response; N10 extra unexpected response; N11 invalid cache budget or hidden extra residency; N12 gross/payload-rate or byte/bit unit confusion in a bound fixture; N13 missing/altered trace hash or test row; N14 fake success summary/nonzero runner evidence; N15 counterfeit theorem (custom axiom / sorryAx); N16 forged checker receipt or identity mismatch; N17 wrong source pin or changed manifest. Also verify canonical complete positive fixtures, exact counts, valid boundary requests, cache 0/full and identical input across baselines. An expected rejection passes a **negative control**, not the counterfeit case itself. Record failures explicitly. For N15/N16, require real checker invocation where applicable and confirm the adjudicator rejects unauthorized proof/receipt; do not simulate genuine checker status.

All positive fixtures and all 17 negative controls must meet expected result. Categories FAIL, BLOCKED, NOT_RUN and PASS are disjoint. A missing case, unexpected status/exit, missing evidence, or inconsistent count cannot produce PASS. Preserve the original run and any amended rerun separately. Retain stdout/stderr, exit statuses, manifests, versions, all test IDs, metrics/config records, proof exports and dependency audits. Developer report distinguishes scientific predictions, software correctness, physical-screen outcome and real-trace availability.

### A06 — Independent acceptance (not developer self-certification)

After developer evidence is complete, freeze candidate commit and archive SHA-256, with reproducible commands and all source/data/dependency identities. Obtain separate user approval before independent execution. A separate session/operator/environment (prefer the VPS established RLT SDK installation) must conduct source/manifest verification, replay mandatory analytic and synthetic rows, check all Lean obligations via genuine independent backends, independently adjudicate all controls, and produce its own signed-off manifest and verdict. Disclose shared source, algorithms, software, checker lineage, environmental limitations and any non-independence. Replaying identical code is reproducibility, not an independent derivation of the simulator; the brute-force reference and proof checks are different evidence.

Required acceptance: A01-A05 complete, every required control and Lean/SDK check accounted for and PASS, exact replay for discrete results and deterministic metrics (or explicit preregistered numeric tolerance), no unresolved deviation or unadjudicated missing case, no hidden oracle or blocked checker. P03/P04 can be REFUTED without failing experimental acceptance. Independent status starts NOT_RUN and only independent adjudication can change it. A04-R and physical implementation cannot be upgraded by core success. If outputs disagree, preserve both, classify FAIL/BLOCKED and stop; only a separately approved amendment or revision can reopen affected scope. No release/publication or upstream PR until user reviews acceptance.

## 6. Evidence layout and decision rules

Use paths confined to rlt/RLT-ODM-001A/ and avoid changing upstream implementation by default. Expected artifacts:
- PREREGISTRATION.md (immutable registration; corrections in separate AMENDMENT files)
- SOURCE-LOCK.json, TOOLCHAIN-LOCK.json, PREDICTIONS.json, CASES.json, execution approval and seal
- lean/, simulator/, reference/, tests/, manifests/, run/developer/, adjudication/developer/
- DEVELOPER-REPORT.md, developer evidence archive + SHA-256
- independent acceptance evidence and ACCEPTANCE-REPORT.md only after A06 authorization and run.

Decision outputs, kept separate:
1. Mathematical feasibility within **registered** envelope: SAT / INFEASIBLE / UNRESOLVED.
2. Ideal timing prediction: confirmed or refuted per P03/P04, never extrapolated as physical feasibility.
3. Core developer evidence: PASS / FAIL / BLOCKED / NOT_RUN.
4. Independent acceptance: PASS / FAIL / BLOCKED / NOT_RUN.
5. Real-trace generalization: NOT_RUN unless A04-R approved and run; if required inputs unavailable, BLOCKED.
6. Physical engineering: OUT_OF_SCOPE, no viability claim.

A valid null result is valuable. If the 100 km / 100 Tbps / >=1 TB envelope is impossible under the model, explain the bound and conditions; do not call the entire idea impossible under changed assumptions. If an idealized configuration looks competitive, it merely motivates a separately registered physical and system-level study.

**Authorization boundary:** This commit freezes the proposed protocol only. Developer implementation and Stage A01 execution await explicit direction. A06 requires a distinct authorization; publication and hardware work are not authorized. No outcomes are represented as completed by this registration.
