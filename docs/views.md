# Architectural Views: A Comparative Guide

The same system can be described many ways. Each description — each *view* — answers a different question and makes different structure visible. The vocabulary around these views is notoriously inconsistent across traditions, so this document takes each common view term, pins down what question it answers, what it includes and excludes, and where it genuinely overlaps or collides with other terms.

---

## The core intuition

An architecture is not a single diagram. It is a set of *coordinated projections* of a system, the same way a mechanical drawing has a front view, side view, and top view. No single projection captures everything. Each one:

- **Preserves** some structure (the thing it exists to show).
- **Discards** some structure (the thing it deliberately hides so the preserved structure is legible).
- **Answers a specific question** that other views cannot.

The views are not independent — they constrain each other. A functional view says "these capabilities must exist." A physical view says "these components exist." Between them sits a mapping: *which physical components realize which functions?* That mapping is where most architectural arguments actually live.

---

## The views, compared

### Conceptual view

**Question it answers:** What is this system *about*? What are the big ideas and their relationships?

**What it contains:** High-level entities, relationships, and purpose. No implementation detail, no decomposition below the level needed for shared understanding. Often the vocabulary that domain experts and engineers negotiate over.

**What it hides:** Everything about *how* — technology, structure, behavior, allocation.

**When it matters:** Early in design. Stakeholder communication. Scoping. It is the view where you discover you and your counterpart mean different things by the same word.

**Easily confused with:** Logical view (but the conceptual view is pre-structural — it doesn't commit to decomposition or interfaces, just to "these are the important things and how they relate").

---

### Functional view

**Question it answers:** What does the system *do*? What capabilities, transformations, or services does it provide?

**What it contains:** Functions, inputs, outputs, and the flows between them. A functional view describes *what* the system accomplishes without committing to *what performs it*. Functions can be decomposed (function → subfunctions), and flows can be traced through the decomposition.

**What it hides:** Who or what performs the function. Whether it is done by software, hardware, a human, or an organization. How it is done internally.

**Key property:** Implementation-independent. The same functional architecture can be realized by radically different physical architectures. This is the whole point — it separates the *problem* (what needs to happen) from the *solution* (what does it).

**Canonical notation:** Functional flow block diagrams (FFBD), IDEF0, SysML activity diagrams with swim lanes removed.

**Easily confused with:** Behavioral view (but functional says "what capabilities exist" while behavioral says "in what order and under what conditions do they execute"). Also confused with logical view in software contexts, where "logical" often absorbs functional.

---

### Logical view

**Question it answers:** How is the system *organized* internally? What are its parts, and how do they relate?

**What it contains:** Components, their responsibilities, interfaces, and information flows — but described in terms of *what they are and what they do*, not in terms of specific technology or physical realization. A logical component might be "the navigation subsystem" without saying whether it is a chip, a software module, or a person with a map.

**What it hides:** Technology choices, physical packaging, deployment topology, runtime behavior.

**The confusion zone:** "Logical" is the most overloaded term in this space.
- In **hardware/systems engineering**, logical sits between functional and physical — it commits to a decomposition into parts but not to specific hardware. A logical architecture says "there is a sensor, a processor, and an actuator" without saying which sensor or which processor.
- In **software architecture** (e.g., Kruchten's 4+1), logical view means the object model or class structure — the static organization of code. This is closer to the SE "logical" but with a software-specific grain.
- In **enterprise architecture**, logical sometimes means "technology-independent" (close to the SE sense) and sometimes means "the abstract version of the physical" (which is a different cut).

**The key distinction from functional:** A functional view is organized around *what happens*. A logical view is organized around *what exists* — parts and their responsibilities. You can have a function (e.g., "regulate temperature") that is realized by a collaboration of three logical components (sensor, controller, heater). The functional view shows the function; the logical view shows the three components and their interfaces.

---

### Physical view

**Question it answers:** What *actual things* exist, where are they, and how are they connected?

**What it contains:** Specific hardware, software modules, network links, physical locations, packaging. Named, procurable, deployable entities. The bill of materials lives here.

**What it hides:** Why these things were chosen (that is the trace back to logical and functional). Behavioral sequences. User intent.

**Key property:** Implementation-committed. This is where abstraction ends and engineering tradeoffs begin — weight, cost, power, latency, vendor lock-in.

**In software:** The physical view is often called the *deployment view* — which servers, which containers, which regions.

**Relation to logical:** The mapping from logical to physical is called *allocation* (MBSE) or *deployment mapping* (software). One logical component may be split across multiple physical nodes (distribution) or multiple logical components may share one physical node (co-location). This mapping is rarely one-to-one, and managing the mismatch is a large part of systems integration.

---

### Behavioral view

**Question it answers:** What *happens over time*? In what sequence, under what conditions, and in response to what stimuli?

**What it contains:** Sequences of actions, state transitions, concurrency, timing, triggering conditions, exception paths. Scenarios and use cases live here.

**What it hides:** What performs the behavior (that is the logical/physical view) and what the behavior accomplishes at a system level (that is the functional view).

**Key distinction from functional:** Functional says *what* the system does. Behavioral says *when and how* it does it. A function like "authenticate user" is timeless — it is a capability. The behavioral view shows: user submits credentials → system validates → on failure, prompt retry → on success, issue token → token expires after N minutes. The arrows are temporal.

**Canonical notation:** Sequence diagrams, state machines, activity diagrams (with swim lanes — the lanes bring in the logical components), Petri nets, timed automata.

**The overlap:** In practice, behavioral and functional often get merged, especially in traditions that use functional flow block diagrams (which are really behavioral-functional hybrids — they show functions *in sequence*). Separating them matters most when the same function has different behavioral realizations depending on mode or context.

---

### Structural view

**Question it answers:** What are the parts and how are they connected — statically?

**What it contains:** Components, interfaces, connectors, containment (what is inside what), and dependencies. No time axis.

**What it hides:** Behavior, dynamics, purpose.

**Relation to logical and physical:** "Structural" is often used as a qualifier rather than a standalone view. You can have a *structural-logical* view (parts and interfaces, technology-independent) or a *structural-physical* view (actual hardware wiring diagram). When someone says "structural view" without qualification, they usually mean the logical decomposition.

**Easily confused with:** Logical view (and in many frameworks they are the same thing, just named differently).

---

### Operational view

**Question it answers:** How is the system *used in context*? Who are the actors, what are their tasks, and how does the system fit into the broader operational environment?

**What it contains:** Users, operators, external systems, operational scenarios, missions, environments, organizational roles, information exchanges between actors. The system-of-interest is often a black box or a grey box here — the focus is on its *context*, not its internals.

**What it hides:** Internal architecture. How the system achieves what it achieves.

**When it matters:** Defense and large-scale infrastructure, where "the system" is embedded in an ecosystem of organizations, doctrine, and other systems. Also critical in sociotechnical design, where the boundary between the technical system and the human organization is a first-class design choice.

**Canonical notation:** OV-1 (high-level operational concept graphic) in DoDAF/MODAF. Use case diagrams at a coarser grain.

**Key distinction from behavioral:** Behavioral shows *the system's internal behavior*. Operational shows *the system in its environment* — it is the outermost view.

---

### Technical / implementation view

**Question it answers:** What technologies, platforms, standards, and infrastructure choices have been made?

**What it contains:** Technology stack, middleware, protocols, data formats, development tools, build pipelines, hosting infrastructure.

**What it hides:** Why these choices (trace to requirements), what the system does (functional), how it is organized (logical).

**Relation to physical:** Overlaps heavily. In some frameworks (TOGAF), the "technology architecture" is the infrastructure layer of what this document calls the physical view. In others, "technical view" emphasizes the horizontal technology platform shared across many logical components, while "physical" emphasizes the specific deployment.

---

## How they relate to each other

The views are not a flat list. They form a rough progression from abstract to concrete, with two orthogonal dimensions:

**Abstraction ladder (what → how → with what):**

```
Conceptual
    ↓         "what is this about?"
Functional
    ↓         "what does it do?"
Logical
    ↓         "what parts exist?"
Physical
                "what actual things, where?"
```

Each step down adds commitment: the conceptual view commits to nothing; the physical view commits to everything. The mappings between levels — *allocation* (functional → logical → physical) — are where most design decisions and most arguments live.

**Orthogonal axis (static structure vs dynamic behavior):**

At every level of abstraction, you can ask "what are the parts?" (structural) or "what happens over time?" (behavioral). This gives you a 2D grid:

```
                 Structural              Behavioral
                 (what exists)           (what happens)
Functional       Function tree           Functional flows / scenarios
Logical          Component diagram       Sequence / state diagrams
Physical         Deployment diagram      Timing / runtime traces
```

The **operational view** sits outside this grid — it wraps the whole system and asks about the system-in-context rather than the system's internals.

The **technical view** cuts horizontally across the bottom rows — it is about the shared technology substrate that the physical and logical views are built on.

---

## Where the real confusions live

**"Logical" is the worst offender.** It means "technology-independent decomposition into parts" in MBSE, "the class model" in 4+1, and "abstract physical" in some enterprise architecture uses. When you hear "logical architecture," ask: "do you mean the parts-and-interfaces view before technology choices, or do you mean the object model?" They are not the same.

**"Functional" vs "behavioral" collapse.** Many practitioners do not distinguish these. Functional flow block diagrams, for instance, show functions *in sequence*, which merges the two. The distinction matters when the same function has multiple behavioral realizations — e.g., "navigate" behaves differently in GPS-available vs GPS-denied modes. If you never have that situation, merging them is fine.

**"Structural" is usually a modifier, not a view.** Calling something "the structural view" without saying *at what level of abstraction* is ambiguous. A structural-logical view and a structural-physical view are very different documents.

**"Architecture" itself is ambiguous.** Sometimes it means "the set of all views" (the full multi-view description). Sometimes it means "the logical view" specifically. Sometimes it means "the important decisions" (Perry and Wolf's definition). Context is the only disambiguator.

**The allocation mapping is often missing.** Teams produce a functional view and a physical view but never explicitly document *which physical components realize which functions*. This is where integration surprises come from — two teams both assumed someone else was handling a function, or one function is accidentally split across a trust boundary.

---

## A vocabulary index

For quick translation across traditions:

| This document | MBSE / SysML | Kruchten 4+1 | DoDAF | TOGAF | Common alias |
|---|---|---|---|---|---|
| Conceptual | — | — | OV-1 | Business arch. (partial) | "the napkin sketch" |
| Functional | Functional arch. | — | SV-4 (partial) | Business arch. (partial) | "what it does" |
| Logical | Logical arch. | Logical view | SV-1 (partial) | Information systems arch. | "the boxes and lines" |
| Physical | Physical arch. | Physical view | SV-2, TV | Technology arch. | "deployment" |
| Behavioral | Behavioral (activity, state, sequence) | Scenarios / Process view | OV-6, SV-10 | — | "the sequence diagrams" |
| Structural | Block definition diagram | Logical view (partial) | SV-1 | — | "the class diagram" |
| Operational | Operational domain model | Use case view | OV-* | Business arch. | "the context" |
| Technical | — | Development view | TV-1 | Technology arch. | "the stack" |

---

## Questions worth asking of any view

When producing or reviewing any architectural view, these questions test whether it is earning its keep:

- **What question does this view answer that no other view answers?** If you cannot state it, the view may be redundant or mis-scoped.
- **What does this view deliberately hide?** If the answer is "nothing," the view is probably too detailed for its purpose.
- **Is the mapping to adjacent views explicit?** Especially functional → logical and logical → physical. Missing mappings are where integration surprises incubate.
- **At what point in the lifecycle does this view stop being useful?** Conceptual views are disposable after alignment. Physical views are the ones that survive into operations and maintenance.
- **Who is the audience?** An operational view for a general officer and a structural-logical view for a subsystem team are not competing — they answer different questions for different people. The failure mode is showing the wrong view to the wrong audience.
