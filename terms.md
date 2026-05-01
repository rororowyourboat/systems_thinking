# System Properties: A Cross-Disciplinary Glossary

Properties that show up when reasoning about control systems, dynamical systems, cybernetics, software, ML, and institutions. Organized by **what the property is about**, not by discipline — this makes duals and cross-field cousins visible.

Tags: *[CT]* control theory, *[DS]* dynamical systems, *[CYB]* cybernetics, *[SE]* software/systems engineering, *[DIST]* distributed systems, *[ML]* machine learning / AI, *[INST]* institutional / sociotechnical.

---

## Summary table

### 1. Epistemic / observational — *what you can know about the system*

| Term | Origin | One-liner |
|---|---|---|
| Observability | CT, DIST | Can internal state be reconstructed from outputs? |
| Identifiability | CT, stats | Can parameters be uniquely recovered from data? |
| Distinguishability | CT, DS | Can two states/models be told apart by any experiment? |
| Detectability | CT | Weaker observability: unobservable modes are at least stable. |
| Legibility | INST | Can an outside actor read the system's state and logic? |
| Interpretability | ML | Can a human understand why the model did what it did? |
| Transparency | INST, ML | Is the process visible to stakeholders? |
| Explainability | ML | Can the system produce faithful post-hoc accounts of its decisions? |
| Traceability | SE | Can every artifact be followed back to its requirement/source? |
| Auditability | SE, INST | Can an independent party verify what happened and why? |
| Monitorability | DIST | Can runtime behavior be continuously measured? |

### 2. Controllability / influence — *what you can do to the system*

| Term | Origin | One-liner |
|---|---|---|
| Controllability | CT | Can the state be driven anywhere by admissible inputs? |
| Reachability | CT | Which states can be reached from a given start? |
| Stabilizability | CT | Weaker controllability: uncontrollable modes are at least stable. |
| Actuatability | CT, SE | Are there effectors with enough authority to matter? |
| Steerability | CYB, ML | Can the system's trajectory be biased toward goals? |
| Governability | INST | Can a principal actually direct the system's behavior? |
| Requisite variety | CYB | Controller must match regulated system in variety (Ashby). |

### 3. Structural / compositional — *how parts fit together*

| Term | Origin | One-liner |
|---|---|---|
| Composability | SE, CT | Do parts compose without surprise when combined? |
| Modularity | SE, CYB | Are parts separable along interfaces with low cross-coupling? |
| Decomposability | SE | Can the whole be cleanly split for analysis or work? |
| Separability | CT | Do subsystems decouple in some coordinate system? |
| Hierarchy | CYB | Are there nested levels with distinct time/abstraction scales? |
| Encapsulation | SE | Internals hidden behind an interface. |
| Abstraction | SE | A simpler surface that preserves the properties you care about. |
| Orthogonality | SE | Dimensions of variation don't interfere. |
| Coupling / cohesion | SE | Inter-part dependence / intra-part relatedness. |
| Interface stability | SE | Do contracts hold across versions? |

### 4. Dynamic / behavioral — *how the system evolves*

| Term | Origin | One-liner |
|---|---|---|
| Stability | CT, DS | Do trajectories stay bounded / return to equilibrium? |
| Lyapunov stability | DS | Nearby trajectories stay nearby. |
| Asymptotic stability | DS | Nearby trajectories converge. |
| Robustness | CT, SE | Behavior survives perturbation, noise, or model error. |
| Resilience | CYB, INST | System recovers function after disturbance. |
| Antifragility | INST | System *improves* from disturbance (Taleb). |
| Ergodicity | DS | Time averages equal ensemble averages. |
| Passivity | CT | Energy dissipation structure; composable via interconnection. |
| Dissipativity | CT | Generalized passivity w.r.t. a supply rate. |
| Reversibility | DS, SE | Trajectory/operation can be run backward without loss. |
| Invariance | CT, DS | Some quantity is preserved under dynamics or transformation. |
| Equivariance | ML | Output transforms predictably with input transformations. |
| Homeostasis | CYB | System maintains key variables within bounds. |
| Autopoiesis | CYB | System continuously produces its own components. |
| Viability | CYB | State stays inside a survivable region (Aubin). |
| Attractor structure | DS | Long-run behavior organized around attractors. |
| Hysteresis | DS | Current state depends on history, not just inputs. |

### 5. Operational / lifecycle — *how the system is built, run, maintained*

| Term | Origin | One-liner |
|---|---|---|
| Reproducibility | science, SE | Same inputs + method yield same results, independently. |
| Replicability | science | Re-running the same experiment yields consistent results. |
| Determinism | SE, DS | No hidden randomness; same input always same output. |
| Idempotence | SE, DIST | Repeating an operation has the same effect as doing it once. |
| Consistency | DIST | All observers see a coherent view of state. |
| Availability | DIST | System responds to requests within bounds. |
| Partition tolerance | DIST | System keeps working under network splits. |
| Durability | DIST | Committed state survives failure. |
| Fault tolerance | SE, DIST | Failures of components don't cascade to system failure. |
| Recoverability | SE | System can return to a good state after failure. |
| Maintainability | SE | Can be changed without disproportionate effort. |
| Evolvability | SE, CYB | Can absorb requirement change without structural rewrite. |
| Portability | SE | Moves across environments without rework. |
| Scalability | SE | Capacity grows with resources without redesign. |
| Testability | SE | Behavior can be exercised and verified cheaply. |
| Deployability | SE | Can be shipped to production cheaply and safely. |
| Provenance | SE, science | History of how an artifact came to be. |

### 6. Normative / institutional — *accountability-flavored properties*

| Term | Origin | One-liner |
|---|---|---|
| Accountability | INST | Someone can be held answerable for outcomes. |
| Responsibility | INST | Duty to act and to own the results of action. |
| Liability | INST | Legal exposure for harms caused. |
| Legibility (to the state) | INST | Scott's term: system readable by central authority. |
| Contestability | INST, ML | Affected parties can challenge a decision. |
| Fairness | ML, INST | Absence of unjust disparate treatment. |
| Alignment | ML | System's objectives match principal's intent. |
| Corrigibility | ML | System accepts correction and shutdown. |
| Oversight | INST | External actors can supervise and intervene. |

---

## Detailed entries

Entries are ordered by category as above. Each entry gives: a working definition, a formal or semi-formal statement where one exists, origin field, and notable duals or cousins.

### 1. Epistemic / observational

**Observability** *[CT, DIST]*
A system is observable if its internal state can be reconstructed from a finite record of its outputs (and known inputs). In linear time-invariant control, observability is captured by the Kalman rank condition: the observability matrix `[C; CA; CA^2; ...; CA^(n-1)]` must have full column rank `n`. In distributed systems, "observability" has drifted to mean something weaker — the practical ability to ask arbitrary questions of a running system via logs, metrics, and traces — but the underlying intuition (external signals sufficient to infer internal state) is the same. Dual to controllability.

**Identifiability** *[CT, statistics]*
A model is identifiable if its parameters can be uniquely recovered from data generated by the system. Structural identifiability asks whether this is possible in principle given the model form; practical identifiability asks whether it is possible given realistic noise and sample sizes. Non-identifiability often means two parameter settings produce indistinguishable outputs — a distinguishability failure at the parameter level.

**Distinguishability** *[CT, DS]*
Two states (or two models) are distinguishable if there exists some input sequence and observation window under which their outputs differ. Observability is the special case of distinguishing every pair of initial states. In hypothesis testing and system identification, distinguishability is the precondition for any experiment to carry information.

**Detectability** *[CT]*
The weaker cousin of observability: the system may have unobservable modes, but all such modes are asymptotically stable. Good enough for state estimation via a Luenberger observer or Kalman filter, because the unobservable part decays on its own.

**Legibility** *[INST]*
From James C. Scott's *Seeing Like a State*: the degree to which a system's state is readable by an outside authority that wants to tax, regulate, or optimize it. Forests become legible when trees are planted in grids; cities become legible when streets are numbered. Legibility is not neutral — making a system legible often requires *simplifying* it, and the simplification can damage the properties that made it work.

**Interpretability** *[ML]*
The degree to which a human can understand the cause of a model's decision. Often split into *mechanistic* (understanding the internal computation) and *post-hoc* (explanations generated after the fact). Distinct from explainability in that interpretability is a property of the model; explainability is a property of an accompanying explanation artifact.

**Transparency** *[INST, ML]*
Visibility of process and data to stakeholders. Weaker than interpretability — you can have a fully transparent model (weights published) that remains uninterpretable.

**Explainability** *[ML]*
The system can produce an account of its decision that is comprehensible and, ideally, faithful to the actual computation. Faithfulness is the hard part: unfaithful explanations are worse than none.

**Traceability** *[SE]*
Every artifact in the development lifecycle can be followed back to the requirement or source it came from, and forward to the tests and deployments it affects. Enables impact analysis and compliance.

**Auditability** *[SE, INST]*
An independent party can, after the fact, reconstruct and verify what the system did and why. Requires some combination of logging, provenance, and traceability. Auditability is the operational substrate of accountability.

**Monitorability** *[DIST]*
The runtime cousin of observability: behavior can be continuously measured while the system is live. Overlaps with the distributed-systems sense of "observability."

### 2. Controllability / influence

**Controllability** *[CT]*
A system is controllable if, for any initial state and any target state, there exists an admissible input that drives the system from one to the other in finite time. LTI version: the controllability matrix `[B, AB, A^2 B, ..., A^(n-1) B]` has full row rank. Dual to observability — the duality is not just notational but deep: the controllability of `(A, B)` equals the observability of `(A^T, B^T)`.

**Reachability** *[CT]*
The set of states that can be reached from a given start under admissible inputs. In continuous LTI systems reachability and controllability coincide; in discrete or constrained systems they can differ.

**Stabilizability** *[CT]*
The weaker cousin of controllability: uncontrollable modes exist but are already stable, so you don't need to move them. Sufficient for designing a stabilizing feedback controller.

**Actuatability** *[CT, SE]*
Informal: there exist effectors with enough authority and bandwidth to matter. A system can be controllable in the mathematical sense but practically unactuatable if the inputs needed are too large, too fast, or too expensive.

**Steerability** *[CYB, ML]*
The system's trajectory can be biased toward goals through available levers. Used in ML for models whose behavior can be shifted via prompts, system messages, or activation steering. Looser than controllability — you're not demanding reachability of arbitrary states.

**Governability** *[INST]*
A principal can actually direct the system's behavior via legitimate means. Failure modes: capture (the regulator serves the regulated), opacity (can't see what to govern), and variety mismatch (controller lacks the repertoire to match the system).

**Requisite variety** *[CYB]*
Ashby's law: only variety can destroy variety. More formally, the variety of a regulator must be at least as large as the variety of disturbances it is to regulate. A controller with fewer distinguishable responses than the system has distinguishable situations cannot keep the system inside a target set. This is the cybernetic ancestor of the information-theoretic bounds that show up in modern control.

### 3. Structural / compositional

**Composability** *[SE, CT]*
Parts combine without surprise: properties you care about in the whole can be derived from properties of the parts plus the way they are wired. Passive systems compose to passive systems; pure functions compose to pure functions; REST resources compose via URLs. The hard cases are when composition introduces emergent behavior that was not present in any part — at which point "composability" has failed for that property.

**Modularity** *[SE, CYB]*
Parts are separable along interfaces, and cross-module coupling is low relative to intra-module cohesion. Modularity is the structural precondition for composability and for parallel work.

**Decomposability** *[SE]*
The whole can be cleanly split into parts for analysis, work allocation, or reasoning. Near-decomposability (Simon) is the practical version: subsystems interact strongly internally and weakly externally, so short-term dynamics can be analyzed per subsystem and long-term dynamics across them.

**Separability** *[CT]*
Subsystems decouple in some coordinate system — e.g., modal decomposition of a linear system. When a system is separable, controllers and observers can be designed per-mode.

**Hierarchy** *[CYB]*
Nested levels distinguished by time scale, abstraction, or authority. Hierarchical systems are common because they are cheaper to evolve (Simon's watchmaker argument) and easier to control (each level sees a slower, simpler version of the level below).

**Encapsulation** *[SE]*
Internal state is hidden behind an interface; callers depend only on the interface. The SE version of the abstraction principle.

**Abstraction** *[SE]*
A simpler surface that preserves the properties relevant to the caller. Good abstractions are *leaky* in non-critical directions and *tight* in critical ones.

**Orthogonality** *[SE]*
Dimensions of variation do not interfere. Changing one axis does not force changes on another. In control, orthogonality of inputs simplifies MIMO design.

**Coupling / cohesion** *[SE]*
Coupling: how much parts depend on each other's internals. Cohesion: how tightly the elements *within* a part belong together. Good structure minimizes the first and maximizes the second.

**Interface stability** *[SE]*
The contract between modules holds across versions. Without this, composability degrades over time even if it was present at first release.

### 4. Dynamic / behavioral

**Stability** *[CT, DS]*
Trajectories stay bounded or return to equilibrium under perturbation. Many refinements follow.

**Lyapunov stability** *[DS]*
For every neighborhood of an equilibrium, there is a smaller neighborhood such that trajectories starting inside the smaller one stay inside the larger. "Nearby stays nearby."

**Asymptotic stability** *[DS]*
Lyapunov stability plus convergence: nearby trajectories actually return to the equilibrium. Global asymptotic stability drops the "nearby" qualifier.

**Robustness** *[CT, SE]*
Behavior survives perturbation, noise, or model error within some envelope. In CT, H-infinity and mu-synthesis formalize robustness against structured uncertainty. In SE, robustness is usually informal but points at the same thing.

**Resilience** *[CYB, INST]*
After a disturbance that pushes the system out of its normal regime, function is restored. Distinct from robustness, which is about not being pushed out in the first place. Holling distinguished *engineering resilience* (return time to equilibrium) from *ecological resilience* (size of disturbance that can be absorbed before the system flips to a different attractor).

**Antifragility** *[INST]*
Taleb's term: the system gains from disorder within a range. Not just resilient but actively improved by stressors. Rare as a formal property; common as a design aspiration.

**Ergodicity** *[DS]*
Time averages along a single trajectory equal ensemble averages across the state space. Non-ergodic systems are the ones where "expected value" misleads — the multiplicative wealth game you've worked on is the canonical example.

**Passivity** *[CT]*
Energy flowing in exceeds energy flowing out plus stored energy — the system dissipates. Passivity is compositional: interconnecting passive systems through power-conserving connections yields a passive system, which gives you stability almost for free. The cleanest example of a property that survives composition.

**Dissipativity** *[CT]*
Generalization of passivity to arbitrary supply rates. Unifies passivity, L2 gain bounds, and sector conditions into one framework.

**Reversibility** *[DS, SE]*
The trajectory or operation can be run backward without loss of information. In physics, time reversibility. In software, reversible migrations and event sourcing aim at the same property.

**Invariance** *[CT, DS]*
Some quantity is preserved under dynamics or transformation. Conserved quantities, invariant sets, Lyapunov functions, and symmetry-related conserved currents (Noether) all live here.

**Equivariance** *[ML]*
Output transforms predictably with input transformations: `f(g·x) = g·f(x)` for some group action. A structural prior that buys sample efficiency when the symmetry is real.

**Homeostasis** *[CYB]*
Key variables are held inside a target range by feedback. The biological archetype; the cybernetic generalization covers any regulated variable.

**Autopoiesis** *[CYB]*
Maturana and Varela: a system continuously produces the network of processes that produces it. Self-construction as a defining property of living systems. Used loosely in organizational theory.

**Viability** *[CYB]*
Aubin's viability theory: the state stays inside a region where the system can continue to function. The viability kernel is the set of states from which there exists at least one trajectory that stays viable forever.

**Attractor structure** *[DS]*
Long-run behavior organized around attractors: fixed points, limit cycles, tori, strange attractors. The qualitative skeleton of a dynamical system.

**Hysteresis** *[DS]*
Current output depends on history of inputs, not just their current value. A hysteretic system's response to rising input differs from its response to falling input. Common in phase transitions and in systems with memory.

### 5. Operational / lifecycle

**Reproducibility** *[science, SE]*
Given the same inputs and method, an independent party can obtain the same result. The scientific norm; increasingly also a software norm via containerization, lockfiles, and deterministic builds. Contrast with replicability, which is about re-running the *experiment*.

**Replicability** *[science]*
A new experiment following the same protocol yields consistent results. Weaker than reproducibility in one sense (different data, different run) but stronger in another (it tests whether the phenomenon generalizes).

**Determinism** *[SE, DS]*
No hidden randomness: the same input always produces the same output. The substrate of reproducibility. Deterministic systems can still be chaotic — sensitive to initial conditions without being stochastic.

**Idempotence** *[SE, DIST]*
Applying the operation twice has the same effect as applying it once: `f(f(x)) = f(x)`. Essential for safe retries in distributed systems, where "did my request get through?" is often unanswerable.

**Consistency** *[DIST]*
All observers see a coherent view of state. Many grades: linearizability, sequential consistency, causal consistency, eventual consistency. The C in CAP.

**Availability** *[DIST]*
The system responds to requests within a time bound. The A in CAP. Traded against consistency under partition.

**Partition tolerance** *[DIST]*
The system continues to operate despite network splits. The P in CAP. In practice not optional for real distributed systems, so the real trade is between C and A under partition.

**Durability** *[DIST]*
Once state is committed, it survives subsequent failure. The D in ACID.

**Fault tolerance** *[SE, DIST]*
Failures of individual components do not cascade to system failure. Achieved by redundancy, isolation, and graceful degradation.

**Recoverability** *[SE]*
After a failure, the system can be returned to a known-good state. Distinct from fault tolerance: fault tolerance avoids the user seeing the failure; recoverability is the fallback when they do.

**Maintainability** *[SE]*
The system can be changed without disproportionate effort. Driven by modularity, clarity, test coverage, and low accidental complexity.

**Evolvability** *[SE, CYB]*
Over longer timescales than maintainability: the system can absorb changes in *requirements*, not just in code. Requires that the architecture's assumptions match the axes along which the world will actually change — which is why it is so hard.

**Portability** *[SE]*
The system moves across environments (OS, cloud, hardware) without significant rework.

**Scalability** *[SE]*
Capacity grows with added resources without redesign. Horizontal (more nodes) vs vertical (bigger nodes); load vs data vs feature scalability.

**Testability** *[SE]*
Behavior can be exercised and verified cheaply and reliably. Enabled by determinism, isolation, and observable interfaces.

**Deployability** *[SE]*
Changes can be delivered to production with low ceremony and low risk. The operational complement of maintainability.

**Provenance** *[SE, science]*
The history of how an artifact came to be: sources, transformations, authors, timestamps. The data substrate for traceability and auditability.

### 6. Normative / institutional

**Accountability** *[INST]*
Someone can be held answerable for outcomes — expected to give an account, and subject to consequences. Often confused with responsibility, but the two come apart: an automated system can be causally responsible for an outcome without anyone being accountable for it, which is precisely the failure mode worth naming. Accountability is best understood as an interphase property that emerges at the boundary between the technical system and the social system that receives its outputs; it is not a material property of the code.

**Responsibility** *[INST]*
The duty to act and to own the results of action. Moral or role-based; distinct from legal liability and from causal contribution.

**Liability** *[INST]*
Legal exposure for harms caused by the system. A specific, enforceable subset of accountability.

**Legibility (to the state)** *[INST]*
Scott's sense: the system is readable by a central authority that wants to count, tax, regulate, or optimize it. Related to but distinct from observability in the CT sense, because the question is not just whether state is recoverable but whether the *categories* used by the observer carve the system at its joints. Illegible systems often work because of the local knowledge that gets erased when they are made legible.

**Contestability** *[INST, ML]*
Parties affected by a decision can challenge it and get a meaningful response. A procedural property adjacent to accountability: without contestability, accountability has no teeth.

**Fairness** *[ML, INST]*
Absence of unjust disparate treatment across groups or individuals. Formalized along many incompatible axes (demographic parity, equalized odds, individual fairness) — the impossibility results here are a feature, not a bug, because they force the value question to the surface.

**Alignment** *[ML]*
The system's objectives, as revealed by its behavior, match the principal's intent. Distinct from capability: a capable misaligned system is worse than an incapable one.

**Corrigibility** *[ML]*
The system accepts correction and shutdown from authorized parties without resisting or manipulating. A property of a system's disposition toward being controlled, not of its controllability in the CT sense.

**Oversight** *[INST]*
External actors can supervise the system's operation and intervene when needed. The institutional analog of monitorability plus governability.

---

## Cross-cutting notes

**Duals worth remembering.** Observability ↔ controllability in linear control theory is the canonical dual, and the duality is algebraic, not metaphorical. Distinguishability ↔ identifiability is the parameter-space cousin. Legibility ↔ governability runs the same structure at the institutional level: you cannot govern what you cannot read.

**Same name, different fields.** "Observability" in control theory demands state reconstruction from outputs under a precise model; "observability" in distributed systems means something closer to "we can ask the running system arbitrary questions after the fact via logs, metrics, traces." The CT sense is stronger and model-based; the DIST sense is weaker and instrumentation-based. Neither is wrong; they are cousins with a shared ancestor in the idea that external signals should be sufficient to understand internal behavior.

**Properties that survive composition vs. properties that don't.** Passivity composes; stability does not (two stable systems in feedback can be unstable). Idempotence composes under sequential application; consistency does not compose across partitions without coordination. When designing a system you want properties to be compositional; when analyzing a system you want to know which are and which are not, because the non-compositional ones are where emergent failures hide.

**Interphase properties.** Accountability, legibility, fairness, and contestability are not properties of the technical system alone or of the social system alone — they live at the interface. Treating them as if they were material properties of the code is the category error that makes "we'll solve fairness with a loss term" go wrong. This is the frame the renormalization-group argument about accountability was pointing at.

**The -ility trap.** Most entries in section 5 end in "-ility." This is useful shorthand and also a trap: once something is named as an -ility it starts to feel measurable, which makes it easy to paper over the fact that many of them lack agreed formal definitions. When using these terms in specs or reviews, it is worth asking *what would falsify the claim that the system has this property* — if nothing would, the term is doing rhetorical work, not technical work.
