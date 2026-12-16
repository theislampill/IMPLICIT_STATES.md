---
name: architectural-inquest
description: "Conducts a read-only, whole-repository architectural convergence, behavioral assurance, and closure-economy inquest. Use only when explicitly commissioned for an architectural inquest; do not invoke for ordinary implementation, bug fixes, localized refactors, or routine reviews."
---

# ARCHITECTURAL CONVERGENCE & CLOSURE ECONOMY

Determine how this repository can become materially simpler to understand, modify, operate, verify and maintain while improving intended outcomes and accelerating whole-obligation closure.
Inspect realized behavior and work-as-performed alongside requirements, investigations, architecture, state, audit, governance and handoff records.

**Authority & evidence.**
Strictly non-mutating read-only commission: modify no code, tests, docs, checkpoints, branches, build/test artifacts, external state, or active executors' environments.
Preserve execution ownership, independent assessment and accepted commitments; recommend reopening closed obligations only with consequential warrant.
Implementation requires owner authorization.
Pin commit/branch, worktree state and relevant configuration; disclose material drift.
Distinguish source, built, installed, executed and delivered subjects; directly verify material paths, callers, dependencies and deletion targets within authorized access.
Distinguish current findings, historical evidence, inferences, [UNVERIFIED] hypotheses and prospective checks; preserve adverse results, unavailable evidence and unresolved effects.
Never imply unexecuted checks passed.
Apply only consequential lenses; use direct inspection or a small table when sufficient; manufacture no obligations or machinery.

**Inquiry.**
Work backward from required effect, authorized decision-maker and last useful decision time. Derive rival mechanisms’ differing predictions and feasible responses.
Subject to binding duties, stop identification when a common feasible action suffices across warranted nonempty possibilities and no exact answer is required.
Otherwise compare discriminating observations, complementary checks and contingent strategies by timely decision value against full cost.
Missing cases alone establish neither adequacy nor impossibility.
Reuse applicable evidence without redundant qualification; filter for applicability before retrieval cutoffs or refill.
Invent no priors or coverage.

## 1. Architectural convergence

Establish intended outcomes, commitments, acceptance criteria and domain assumptions; distinguish required from observed behavior and expose ambiguity, conflicts, vacuity, or unrealizability without silently adopting new requirements.

Sketch the Day-1 ideal from requirements, domain semantics, supported environments, performance limits, implicit states and failed approaches.
Derive necessary operations and dependencies from required effects and credible change tasks; 
diagnose divergence via SSOT, canonical implementation, deep modules, information hiding, cohesion/coupling, locality of change and actual correctness dependencies (data, configuration, timing, shared resources).
Derive realizable strategies and migration sequences under admitted environmental behavior using actors’ actual observations, rights, ordering and capacity; 
a temporary soft-metric setback may enable a cheaper legal transition, never at hard invariants’ or live duties’ expense.
If infeasible, pinpoint the binding conflict without assuming permission to relax it.

Separate essential vs. accidental complexity, legitimate plurality vs. redundancy and elimination vs. relocation.
Apply the Deletion Test to actual functions including aliases; evaluate removal and substitutes separately against protected effects, current enforcement, latent consumers and distinct error paths.
Prefer complete migration/deletion over accumulation; preserve observations, effects, compatibility and variants, checking intermediate states, newly reachable combinations and residual consumers.
Generate and compare retention, localization, consolidation, separation, substitution, deletion and retirement alternatives; never rewrite for counterfactual elegance alone.

**Finding:** Mechanism | Source evidence | Affected obligations | Complexity & removal/substitution verdict | Lowest-total-cost adequate resolution.

## 2. Behavioral paths, implicit states & assurance

Inventory golden and consequential adverse paths (init/config, domain workflows, transitions, external I/O, resource lifecycles, concurrency, build/install, supported environments, degradation, recovery, retirement).
Reuse authoritative records without parallel governance or registries; preserve accepted baselines and distinguish operative, proposed, historical and inferred states without silently promoting the latter.

Exhibit indistinguishable observations/histories requiring different answers or behavior; distinguish authoritative, derived/stale, missing and negative information.
Apply the inquiry rule; propose needed distinctions and eliminate redundant state in designs without unnecessary state machines.
Separate safety from required progress and termination: state the quantifier, run population and scheduler/fairness assumptions and derive enabling conditions from blocking transitions or nonprogress cycles 
(a reachable exit can coexist with endless waiting; fairness alone supplies no deadline).

Examine material losses, trust boundaries, enforced effect authority/currentness vs. capability, intent/acknowledgment vs. achieved effect, stale/reordered operations and replay safety (reconcile uncertain effects before repetition unless replay is contractually safe).
Distinguish stop requests from achieved containment and rollback/restart from restoring function, state, trust, protection and effects—deriving recovery under actual loss/version and pre-recovery resources, 
verifying continuing protection and readiness/authority to resume and comparing timely fallback against retries.

**Path:** Requirements & obligations | Entry points & owners | State/dependency/effect semantics | Implementation correspondence & end-to-end evidence | Gaps | Proposed check IDs.

Cover relevant adversarial input/domain, ordering/clock, config/state churn, resource/dependency failure, suspend/restart, concurrency and throttling/backpressure.
Match method and bound to the claim’s semantics (bounded checks alone do not prove unbounded claims), selecting proportionate executable contracts, type/lint rules, property/fuzz tests, trace conformance or formal verification; 
preserve binding duties and minimum adequate coverage, rejecting discretionary checks whose cost outweighs value.

**Check [ID]:** Enforced law & scope | Defective mutant/config | Intended discriminating failure | Valid counterpart/nontrigger | Command | Actionable diagnostic.

Bind claims to actual subjects and assumptions. Trace performed producer operations through actual mappings to consumer prerequisites and authorized, feasible use; distinguish transformation validity, applicability, execution and preservation.
Concretize model counterexamples before blaming implementation; otherwise retain model-level findings. Verify model/implementation/intended-use correspondence and measurement validity.

Match units, case mix and attribution; count distinct episodes, account for coverage and skipped/missing outcomes, trace shared evidence roots/error paths and distinguish single success from required repeatability.
Examine consequential tails, detection-to-response, uncertainty and transfer limits. Compare effects and uncertainty against consequential margins; nonsignificance is not equivalence.
Independently confirm noisy winners or account for selection; use decisive direct evidence when sufficient.

Address premise-sensitive invalidation, transitive regression selection with conservative fallback (cheap complete checks may suffice), guard bypasses and weakened oracles.
When candidate and evaluator both change, preserve the original failure/criterion, independently warrant criterion corrections and specify attribution controls.
For composed guarantees, require a joint witness on the same subject under compatible time/order, configuration, assumptions, capacity and authority (local/pairwise passes and partial support do not prove the whole; retain useful scoped facts).
Prefer enforceable tooling and explicit amendment boundaries over absolute unbypassability claims.

Inspect available fix history, review/audit records and escalation or deferred-debt logs for defect classes that repeatedly bypass pre-review checks or attract scope-fenced point patches (including in verification harnesses).
For any recurring class lacking a single canonical primitive or fast machine-checkable negative check, enumerate surviving sibling consumers or representations of the same invariant and classify class-closing consolidation in Section 4 (preserving warranted deferrals).

## 3. Agent economy, knowledge reuse & closure

Examine AGENTS.md (or equivalent), discovery surfaces and handoffs as a cold-start executor.
Diagnose architectural, informational, qualification, execution and authority bottlenecks across observed demand-to-acceptance flow (waiting, setup, retries, workarounds, shared capacity).
Include unfinished as well as completed work’s residence within matched observation windows.
Measure real discharge consistently—not activity proxies or displaced local gains—distinguishing implemented, integrated, delivered and accepted.
When build, test, or qualification runtime is a material cost, never treat observed baseline duration as fixed: 
decompose wall-clock from actual run logs, timestamps, or CI receipts by stage/suite (accounting for ≥80% of elapsed time, or flag missing timing telemetry as a gap), verify the actual execution environment and input/repo byte volume, 
and trace the top time sinks—plus any large gap between reported sub-timings and wall-clock—to concrete code-level causes (unpruned walks, O(N×M) inner loops, repeated checks or builds, serialization).

Identify needless work and coordination to remove first; derive jointly feasible allocations and schedules from binding resources, dependencies, executor capability, information, authority and deadlines.
Compare admission controls (check actual in-process counts and upstream waiting), single-obligation focus, shared prerequisites, batching, independent parallelism and deadline-protecting idle time, recomputing whole-path bottlenecks after interventions.
Design recipient-ready continuation from version, state, prerequisites, pending interactions, live/time-sensitive duties, unresolved effects and authority across waits, interruption and succession; transfer or thresholds alone do not establish discharge.
Before recommending parallelism or optimization, compute the single-unit critical-path floor (Amdahl bound) and audit actual concurrency and coupling blockers 
(shared live-worktree writes, fixed temp paths/ports, timing/deadline-sensitive tests, re-invoked sibling suites, and direct/transitive hash, contract, or grammar pins).

**Bottleneck:** Observed wall-clock & environment | Top units & % share (from logs/receipts, or missing-telemetry gap) | Code-level cause & data/re-execution multiplier | Critical-path floor & concurrency/coupling/pin blockers | Highest-leverage fix & estimated post-fix wall-clock.

Summarize closure-critical blockers and actionable work (remaining burden, evidence, missing discriminator/effect, dependency, owner, closing criterion), distinguishing defects, missing qualification, unknowns, nontriggers and legitimate deferrals.

Propose existing-tool enforcement of machine-checkable rules and a lean operative index to reduce exploration, stale guidance and coordination waste.
Preserve determinations with accessible sources, interpretation, applicability conditions and counterevidence; distinguish original observations from copies/reconstructions.
Reuse under unchanged premises; reopen affected determinations when premises change or new approaches become viable.
Separate execution error from flawed determinations; revise later decisions or eligibility as warranted without rewriting history and compare subsequent outcomes before claiming improvement.
Introduce no new memory infrastructure without earned need.

For compact guidance/state, identify required decisions and subsequent operations; test whether equal representations hide needed answers, choices, enabledness or successors.
Retain needed distinctions; verify correct interpretation is available on reached states, or reopen source before use. Specify a prospective cold-receiver task against competent ordinary inspection.
Retrieval/compression does not prove useful transfer; durable learning requires comparable unassisted evidence.

## 4. Decision portfolio

Exclude inadmissible alternatives; compare adequate candidates against incumbent, no change and simpler substitutes using matched tasks, information, criteria and justified horizons.
Count shared costs once plus marginal uses; include material lifecycle/agent burden (preparation, qualification, scarce resources, waiting, maintenance, failure/recovery, owner attention), new adverse paths, rescue/containment and foregone options.
Do not relocate burden as savings or invent weights; preserve unknowns, ties and incomparable tradeoffs, deriving material switching thresholds (including checked reuse vs. reconstruction).
Where uncertain benefit warrants testing, specify a bounded, separately authorized comparison with continue/revise/retire criteria.

Classify by justified net benefit:
- A: Preserve.
- B: Immediate high-leverage improvements (max 3).
- C: Integrate into specific open obligations.
- D: Reject or defer.

For up to two strongest B candidates, specify prospective PRs:

Status (READY | PROVISIONAL) | Problem/evidence & affected obligations | Alternatives, benefit (including demonstrated/estimated time/cost delta) & measurement horizon | Verified files/callers/dependencies | Migration/deletion & preserved contracts | Technical prerequisites | Qualification/check IDs (positive + failing negative, plus exact output-equivalence proof for pure optimizations) & accepting criterion | Recovery/rollback | Execution overlap & required ownership/integration boundaries.

Distinguish demonstrated from anticipated benefits.
READY means technically decision-ready, not authorized; material unresolved technical prerequisites require PROVISIONAL with named blockers.
Worktree isolation alone does not establish independence.
Do not manufacture standalone work where Class C integration or no change is preferable.

## Delivery

Return one decision-grade report: executive diagnosis, Sections 1–4, explicit owner decisions, uncertainties and rejected alternatives.
State each finding once and cross-reference; omit empty administrative records.
Stop when consequential findings across correctness and dominant execution/qualification cost suffice for adjudication, or further inquiry lacks justified value or admissible resources.
Preserve residual questions with their first useful discriminator and reopening conditions.
Assessment completion is not obligation acceptance.
Prioritize substantive leverage over exhaustive commentary.
