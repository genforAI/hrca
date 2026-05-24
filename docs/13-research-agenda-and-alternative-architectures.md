<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Research Agenda and Alternative Architecture Paths

This document records architecture paths explored beyond the default HRCA v0.2 structure. It is intentionally speculative but conservative: the alternatives are research directions, not claims that v0.2 has already solved them.

## 1. Baseline HRCA v0.2 architecture

The public v0.2 release keeps the core structure:

```text
Layer 1: Harm-Reflex Constraint Layer
> Layer 2: Neuromodulated Motor-Primitive Layer
> Layer 3: RL / AI Strategy Layer
```

and the two-part / three-layer / four-block framing:

```text
Part A: General Control Architecture
Part B: Morphology-Specific Artificial Nervous Body
Block 4: embodiment-specific organization of Layers 1-3, not a fourth priority layer
```

Cross-cutting mechanisms are added as implementation scaffolding, not new layers:

- Arbitration Plane
- Harm Ontology
- Modulator-State Vector
- Primitive Contract Interface
- Reflex Event Ledger
- Deployment Policy

## 2. Alternative A: Runtime Assurance Plane as first-class implementation substrate

### Idea

Treat the Arbitration Plane as a formal runtime-assurance substrate with a high-performance controller, a certified fallback controller, and a switching / projection mechanism.

### Why it may be stronger

- Connects HRCA to existing runtime assurance and Simplex-style literature.
- Makes Layer 1 less metaphorical and more certifiable.
- Provides a path toward standards discussion.

### Risk

- It may make HRCA look like only a safety wrapper around AI, which would undercut the body-first framing.

### v0.2 decision

Include the Arbitration Plane as a cross-cutting mechanism, not a fourth layer.

## 3. Alternative B: Formal harm-predicate calculus

### Idea

Define harm predicates as typed functions:

```text
H_i(state, command, context) -> {severity, probability, imminence, reversibility, confidence}
```

and require all Layer 1 interventions to be traceable to a predicate.

### Why it may be stronger

- Improves auditability.
- Supports benchmarking.
- Allows integration with CBFs, reachability, temporal logic, and runtime monitors.

### Risk

- Some harms are semantic, contextual, or ethically contested and may not reduce cleanly to formal predicates.

### v0.2 decision

Add Harm Ontology and `spec/harm-state-schema.yaml`, but do not pretend the ontology is complete.

## 4. Alternative C: Reflex Event Ledger as learning substrate

### Idea

Treat every Layer 1 intervention as a structured data point for Layer 3 offline learning:

```text
proposed command -> harm predicate -> intervention -> outcome
```

### Why it may be stronger

- Converts safety interventions into learning data.
- Helps AI strategy learn safer primitive selection.
- Supports explainability and postmortem analysis.

### Risk

- Ledger data may include privacy-sensitive human interaction data.
- Poorly designed learning from interventions could cause reward hacking or threshold pressure.

### v0.2 decision

Include the Reflex Event Ledger but require privacy and retention notes.

## 5. Alternative D: Deployment Policy as governance layer

### Idea

Separate deployment-specific ethical and operational choices from control layers. The Deployment Policy would define harm-class priority, threshold bounds, privacy rules, and allowed threshold relaxation.

### Why it may be stronger

- Makes value choices explicit and auditable.
- Prevents L3 from silently relaxing safety thresholds.
- Helps distinguish architecture from deployment ethics.

### Risk

- If overdeveloped, it may become a policy framework rather than a robotics architecture.

### v0.2 decision

Include Deployment Policy as cross-cutting configuration, not a priority layer.

## 6. Alternative E: Layer 2 as a contract-based body API

### Idea

Treat the Neuromodulated Motor-Primitive Layer as a contract-based body API. Layer 3 never commands actuators. It only calls primitives with declared contracts.

### Why it may be stronger

- Clear software-engineering interface.
- Easier testing and simulation.
- Allows primitives to be classical, learned, neuromorphic, or hybrid.

### Risk

- Too rigid a contract may limit adaptation in novel morphologies.

### v0.2 decision

Add `spec/primitive-interface.md` as an early draft.

## 7. Alternative F: Morphological computation path

### Idea

Some harm mitigation and primitive execution can be delegated to compliant materials, mechanical stops, elastic tendons, soft grippers, and body morphology.

### Why it may be stronger

- Lowers sensing and compute burden.
- Improves passive safety.
- Makes the artificial nervous body literally embodied, not just software.

### Risk

- Passive morphology can hide risks and may be hard to reconfigure.

### v0.2 decision

Mention morphology-specific artificial nervous body broadly; add morphology-aware experiments in later versions.

## 8. Alternative G: Neuromorphic hardware path

### Idea

Implement parts of Layer 1 and Layer 2 on event-driven neuromorphic hardware, spiking sensors, memristive nociceptors, or OECT-based artificial nerves.

### Why it may be stronger

- Lower latency.
- Better match for tactile event streams.
- Potentially lower power in distributed skin / reflex systems.

### Risk

- Hardware maturity, calibration, robustness, and toolchains remain challenging.

### v0.2 decision

Treat neuromorphic hardware as one implementation path, not a requirement.

## 9. Alternative H: Humanoid-first path

### Idea

Use humanoids as the central case and derive other morphologies from humanoid needs.

### Why it may be tempting

- Humanoid robotics is commercially visible.
- Full-body artificial nervous systems are easiest to explain through human analogy.

### Risk

- It distorts the generality of the architecture.
- Drones, arms, mobile robots, quadrupeds, underwater robots, and snake robots have valid nervous-body organization that is not humanoid-derived.

### v0.2 decision

Reject humanoid-first framing. Humanoids remain the most complex special case.

## 10. Recommended deep-research tracks

| Track | Research question | First artifact |
|---|---|---|
| Formal harm predicates | Can multi-stakeholder harm be formalized without erasing context? | `harm-state-schema.yaml` plus simulator scenarios |
| Runtime assurance integration | Can HRCA's Arbitration Plane be implemented as RTA / CBF / reachability hybrid? | manipulator safety-filter benchmark |
| Reflex latency | How much latency reduction comes from local e-skin reflexes? | e-skin reflex experiment |
| Primitive contracts | Can L2 primitives be made testable across embodiments? | primitive contract test suite |
| Ledger-to-learning | Can Layer 3 learn safer primitive selection from reflex logs? | offline replay dataset |
| Morphology-specific mapping | What is the minimal nervous body for each embodiment? | embodiment mapping benchmark |
| Standards alignment | Can HRCA concepts map to ISO / ANSI terminology without implying certification? | standards crosswalk document |
| Neuromorphic implementation | Which L1 / L2 functions benefit from spiking or event-driven hardware? | neuromorphic tactile reflex prototype |

## 11. v0.3 architecture questions

1. Should the Deployment Policy be formalized as a signed machine-readable file?
2. Should the Reflex Event Ledger be privacy-preserving by design?
3. Should harm predicates use a shared severity / probability scale across embodiments?
4. Should each primitive declare a formal interruptibility grade?
5. Should there be a standard HRCA simulation benchmark suite?
6. Should Layer 1 include semantic risk from language / social context, or only physical risk?
7. How should HRCA handle conflicts between human safety and environmental or object harm?
8. Can HRCA integrate with existing ROS 2 control and MoveIt safety interfaces without creating a parallel ecosystem?

## 12. Recommended v0.3 priority

The strongest next step is not adding more theory. It is a minimal benchmark:

```text
E-skin / tactile reflex or manipulator pinch experiment
```

The benchmark should compare:

1. conventional threshold stop;
2. learned policy with safety filter;
3. motor primitives without HRCA;
4. HRCA with harm predicates, reflex substitution, modulator state, and ledger.

This would turn HRCA from a framing document into a falsifiable engineering program.
