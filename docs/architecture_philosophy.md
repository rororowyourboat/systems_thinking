# Architecture Philosophy

A portable stance for working at the boundary of data, software, and understanding. Read before starting any project.

## Thesis

Building is cheap. Knowing what to build isn't. In domains still being actively understood, the real work is not execution — it's keeping different kinds of decisions from collapsing into each other. Three layers, held as separate concerns:

- **System** — the raw territory. The actual market, organization, ecosystem. You never work with it directly; you work with what you've captured, and the capture is always partial.
- **Framework** — the ontology. What the team commits to as existing in the world: what counts as a thing, what properties things have, what relates to what. *Meant to stabilize.*
- **View** — the projection. A deliberate hiding of most of the framework so a specific question can be answered clearly. *Meant to stay fluid.*

The three form a feedback loop, not a pipeline. A view people actually use teaches you what the framework is missing. A framework you live with teaches you what the system contains that you weren't capturing.

## Structured lossyness

Every useful view is lossy on purpose. The structure of the loss is the craft. A subway map is wrong in almost every quantitative sense and exactly right for "how do I get there by train." **What a view hides matters more than what it shows.** There is no neutral view — only ones that commit to a question, a reader, and a scale.

## Collapse modes

- Dashboard welded to schema → can't change the question without rewriting the pipeline.
- Schema welded to one team's question → can't serve a second audience without forking.
- Implicit frameworks living in habits (an Excel macro, a "source-of-truth" spreadsheet) → coordination breakdowns that look operational but are conceptual.

## Who's in the room

On day 1, name who is each. Each needs a different projection; serving all with one view fails all.

1. **Domain expert** — lived intuition about the system's behavior.
2. **Infrastructure architect** — translates intuitions into formal structure (schema, types, interfaces).
3. **Analyst** — describes specific cases inside the handed framework.
4. **Decision maker** — consumes outputs; needs answers they can act on, not process detail.

Domain expert and architect negotiate at the Framework layer. Analyst works across Framework and View. Decision maker lives entirely in the View.

## The loop is feedback

The three-layer loop is a control structure. Naming it that imports useful constraints from control theory:

- **Requisite variety (Ashby).** A controller must match the regulated system in variety. Applied here: the Framework must carry at least as many distinctions as the phenomena the team needs to track. An ontology that can't tell apart two things the business treats differently has already failed — no view can repair a missing distinction.
- **Observability ↔ controllability duality.** Algebraic duals in linear control, not just metaphor. In the three layers: observability is the discipline of the View (can a reader reconstruct state from what's shown?); controllability is the discipline of the Framework (what levers exist to act on state?). A system you can see but can't steer is diagnostic-only. A system you can steer but can't see is dangerous.
- **Detectability, stabilizability.** The weaker, usually sufficient cousins. You don't need full observability — you need the unobservable modes to not matter (to be stable on their own). Useful when pressure to "instrument everything" rises: ask whether what you can't see is actually drifting.
- **Passivity composes; stability does not.** Two stable components in feedback can be unstable. Design frameworks around properties that survive composition — passivity, idempotence, pure functions — not just local stability.
- **Viability (Aubin).** The state stays inside a region where the system continues to function. A framework is viable if it can absorb realistic change without flipping to a rewrite. Evolvability is viability in requirement-space.

## Views: what to produce when

Each view preserves something, hides something, answers a specific question. Ask: *what does this view refuse to show, and why?*

| View | Answers | Hides | Produce when |
|---|---|---|---|
| Conceptual | What is this *about*? | Everything about *how*. | Early alignment; finding where the same word means different things. |
| Functional | What does it *do*? | Who performs it. | Separating problem from solution. |
| Logical | What *parts* exist? | Technology, deployment. | Framework-layer design. |
| Physical | What *actual things*, where? | Why these choices. | Integration, operations. |
| Behavioral | What happens *over time*? | Who does it. | Mode-dependent behavior; sequencing. |
| Operational | How is it used *in context*? | Internals. | Sociotechnical boundaries; system-in-ecosystem. |

"Logical" means at least three different things across traditions — always ask which. The allocation mapping (functional → logical → physical) is where integration surprises hide; document it explicitly. Any view you can't state a specific question for is redundant.

## Properties: where they live

Most failures of rigour come from asking a property of the wrong layer. Before arguing about whether a property holds, locate it.

### Interphase properties — live between layers, not inside one

Treating them as material properties is the recurring category error. *"We'll solve fairness with a loss term." "Auditability is a logging problem." "Observability is a dashboard."* No — these properties emerge at the boundary between layers, or between the technical system and the social system receiving its outputs. If any contributing layer is absent, the property fails.

- **Auditability** — System-capture ↔ Framework ↔ View. Needs *provenance* (what transformations happened, in the Framework), *logging* (what the System produced, captured faithfully), and *legible categories* (what an auditor can actually read, in the View). No one layer delivers it.
- **Observability (social sense)** — Framework ↔ View. The CT sense — state reconstructible from outputs under a precise model — is a Framework-layer property. The stakeholder sense — "can we ask the running system arbitrary questions after the fact?" — is interphase: it requires the Framework to expose the right invariants *and* the View to let humans query them.
- **Evolvability** — System ↔ Framework. The Framework can absorb requirement change only if its assumptions match the axes along which reality actually moves. Not a pure code property — a bet about where the world will change. Bets that go wrong show up as rewrites, not as bugs.
- **Accountability** — technical system ↔ social system. Someone is answerable for outcomes. An automated system can be causally responsible without anyone being accountable — precisely the failure mode worth naming. Accountability is auditability plus a social structure that will act on what an audit finds.
- **Legibility, contestability, fairness, alignment, corrigibility** — all interphase. They live between what the system does and what the people receiving its outputs can see, challenge, or correct.

### Single-layer properties — inside one layer

- **Framework layer (structure):** composability, modularity, coupling/cohesion, interface stability, orthogonality, passivity.
- **View layer (form):** interpretability, explainability, clarity of refusal — what the view deliberately hides.
- **Operational (runtime):** idempotence, determinism, fault tolerance, recoverability, reproducibility.

### Duals worth remembering

- **Observability ↔ controllability** — you can't steer what you can't see; you can't see the consequences of steering you don't have.
- **Legibility ↔ governability** — you can't govern what you can't read. Scott's observation at the institutional level is the same structure as the CT duality, because it *is* the same structure.
- **Distinguishability ↔ identifiability** — the parameter-space cousin. If two configurations produce indistinguishable outputs, you cannot identify which is live.

### The -ility trap

Once a property is named, it feels measurable. Most -ilities lack agreed formal definitions. For each claim that the system has a property, ask: *what would falsify it?* If nothing would, the term is doing rhetorical work, not technical work.

## Day-1 questions

1. What is the **implicit framework** here? What lives in an Excel macro, a dashboard, a "source-of-truth" spreadsheet that nobody has externalized?
2. Which layers are **welded**? Which change to the view forces a change to the schema? Which change to the schema breaks a dashboard?
3. Does the framework have **requisite variety** for the phenomena the team treats as distinct?
4. Who are the **four roles**, by name? Which view are you serving each with, and which are failing?
5. What does the **current view refuse to show**? Is that refusal deliberate, or a gap?
6. For each **interphase property** the project will be judged on (auditability, evolvability, fairness, accountability) — is the responsibility distributed across layers, or collapsed into one?
7. What would **falsify** the design? If nothing would, you don't have a design — you have a story.

## Glossary

Terms used above; fuller entries in [terms.md](terms.md).

- **Observability (CT).** Internal state reconstructible from outputs under a known model. Captured by the Kalman rank condition in LTI systems.
- **Controllability (CT).** Any state reachable from any start by admissible inputs. Algebraic dual of observability.
- **Detectability / stabilizability.** The useful weaker cousins — unobservable or uncontrollable modes exist but are at least stable, so they don't need to be acted on.
- **Requisite variety (Ashby).** A regulator must match the variety of the regulated. Controllers with fewer distinguishable responses than the system has situations cannot keep it inside a target set.
- **Passivity (CT).** Energy-in ≥ energy-stored + energy-out. Composes cleanly through power-conserving interconnection — the cleanest example of a property that survives composition.
- **Viability (Aubin).** The state stays inside a region where the system continues to function. The *viability kernel* is the set of states from which staying viable forever is possible under some admissible policy.
- **Identifiability.** Parameters can be uniquely recovered from data. Non-identifiability = two parameter sets produce indistinguishable outputs.
- **Legibility (Scott).** The system is readable by an outside authority in the authority's categories. Making a system legible often simplifies it; the simplification can damage what made it work.
- **Interphase property.** A property that lives at the boundary between two layers, or between the technical and the social. Not a material property of any one layer. Examples: auditability, evolvability, accountability, fairness, contestability, observability (social sense).
- **Provenance.** The history of how an artifact came to be — sources, transformations, authors, timestamps. The data substrate for auditability and traceability.
- **Allocation mapping.** Which physical (or implementation) components realize which logical or functional elements. Where integration surprises hide.
- **Structured lossyness.** The deliberate, designed structure of what a view hides. Every useful view is lossy on purpose; the loss is the craft, not an accident.

---

This is a stance, not a method. The method is the loop: views teach you the framework, the framework teaches you the system, and none of the three should be permitted to collapse into the others.
