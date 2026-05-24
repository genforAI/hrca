<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# X Publication Pack

This file collects the public-communication content for the v0.2.1 release.
Tone is technical but accessible. No hype. No component-level originality claims. The
project is presented as a framework-level systematization, not a component
invention.

## Mandatory phrases (must appear somewhere in the pack)

- *Robots need an artificial nervous body, not only an AI brain.*
- *Harm reflex is constitutional, not modular.*
- *RL is useful, but not as the sole low-level foundation.*

---

## 1. Single post (≤280 chars)

> New: Harm-Reflex Constitutional Architecture (HRCA).
>
> A general layered framework for embodied robots:
>
> Harm Reflex ▷ Neuromodulated Motor Primitives ▷ AI Strategy.
>
> Robots need an artificial nervous body, not only an AI brain.
>
> White paper + GitHub: https://github.com/genforAI/hrca

---

## 2. Long thread (10 posts)

**1/10** Most robot-learning work today says: perception → giant learned policy → motors. RL, VLA, world models, humanoid foundation models, all wired straight to actuators.

We think that's the wrong *foundation*. Not wrong tech. Wrong layer. 🧵

**2/10** Biology doesn't compute withdrawal from a hot surface in the cortex. It's spinal. Reflex arcs precede deliberation. CPGs generate gait without cortical involvement. Neuromodulators reconfigure the same circuits to behave differently under different states.

Cortex *selects*. It doesn't innervate.

**3/10** Proposal: **HRCA — Harm-Reflex Constitutional Architecture**. Three priority layers:

L1: Harm-Reflex Constraint — constitutional veto
L2: Neuromodulated Motor Primitives — gait, grasp, hover, brake
L3: RL / AI Strategy — goals, planning, learning

L3 cannot bypass L2. L2 cannot bypass L1.

**4/10** L1's "harm" is *multi-stakeholder*. Not just collisions. Not just the robot. Not just humans.

Seven harm classes: human, animal, robot self, environment, task object, critical equipment, future task capability.

All one priority. Always on.

**5/10** L2 is the part RL keeps getting handed and shouldn't be. Gait, hover, grasp, brake, pinch correction, slip recovery — biology hard-wires these as CPGs + DMPs + impedance, gated by *modulator states*: cautious, protective, fatigue, pain-like, high-precision.

**6/10** L3 is where RL, VLA, LLMs, world models, planners belong. Goals, planning, primitive selection, threshold modulation, long-horizon learning.

We are NOT anti-AI. We are pro-positioning. Cerebral cortex, not spinal cord.

**7/10** The three layers are general. Their *instantiation* is morphology-specific.

Drone "skin" = prop guards + IMU.
Quadruped "skin" = foot force + IMU.
Humanoid "skin" = full-body neuromorphic e-skin.

Humanoids are the most complex special case, not the canonical case.

**8/10** What we are NOT claiming:

– didn't invent robot pain (Kuehn & Haddadin 2017, aRNS)
– didn't invent shielded RL (Alshiekh et al. 2018; CBFs)
– didn't invent CPGs (Ijspeert) or DMPs (Schaal)
– didn't invent e-skin nociceptors

HRCA is a framework-level *systematization*.

**9/10** What we cautiously propose as new at the framework level:

– unified multi-stakeholder harm as one constitutional priority
– strict L1 ▷ L2 ▷ L3 as a general design discipline
– humanoid as special case of an embodiment-general framework
– constitutional, not modular, safety

**10/10** White paper, README, schemas, experiment plans, prior-art matrix — all v0.2.1 on GitHub.

CC BY 4.0 docs, Apache-2.0 schemas.

We want criticism, prior-art corrections, and reference implementations.

> Robots need an artificial nervous body, not only an AI brain.

https://github.com/genforAI/hrca

---

## 3. Technical-community version (for ML / robotics researchers)

**1/8** Releasing v0.2.1 of HRCA — a layered framework that places a multi-stakeholder harm-reflex layer with constitutional priority above motor primitives, above RL / AI strategy. White paper, schemas, prior-art matrix, six embodiment experiment plans. 🧵

**2/8** Core argument: end-to-end RL / VLA / world-model policies are useful for planning and adaptation, but should not be the *foundation* of motor control. Sample-inefficient at safety latencies, OOD-brittle, hard to verify, adversarially fragile.

**3/8** Three layers:
L1: ~1 kHz multi-modal harm-state estimator + reflex library + arbiter veto
L2: DMP / CPG / impedance with shared modulator-state vector
L3: RL / VLA / LLM / planners; selects primitives, sets modulator state, learns

**4/8** L1 harm classes: human, animal, robot self, environment, task object, critical equipment, future task capability. Class priorities explicit, auditable, contestable per deployment.

**5/8** Cross-cutting mechanisms (not new priority layers): Arbitration Plane, Harm Ontology, Modulator-State Vector, Primitive Contract Interface, Reflex Event Ledger, Deployment Policy.

**6/8** Positioning vs prior work:
– aRNS (Kuehn & Haddadin 2017): self-pain, impedance modulation
– NRE-skin (PNAS 2025, verify): skin-level pain + local reflexes
– Brooks subsumption: competence layering, inverse priority semantics
– Shielded RL: task-level shields
– RTA / CBF / WBC: implementation choices inside L1 / Arbiter / L2

**7/8** Embodiment-general: same architecture instantiates for manipulator, drone, wheeled, quadruped, underwater, snake, humanoid. Humanoid is the most complex *special case*, not canonical.

**8/8** White paper + GitHub: https://github.com/genforAI/hrca. Reading order: README → WHITE_PAPER → docs/01 → docs/12 → docs/06 (prior-art).

Feedback, prior-art corrections, PRs welcome.

---

## 4. Non-technical public version

**1/6** Quick robot question: when a robot reaches for something hot, should it think about whether to pull back — or should it just pull back?

Most current AI robotics says: think first. We think that's backwards. 🧵

**2/6** Your body doesn't think about touching a hot stove. The spinal cord pulls your hand back before your brain even knows. That's a *reflex*. It's not stupid — it's faster and more reliable than thinking.

Robots should work the same way.

**3/6** Today's hot trend is: stuff a giant AI brain into a robot and let it figure everything out, including not crushing your hand. We think that's dangerous.

The AI brain is great at deciding what to do. It is bad at *not hurting people in 50 milliseconds*.

**4/6** Our proposal: build robots with three layers, in this order of authority:
1. *Don't cause harm* (reflex)
2. *Do the action well* (gait, grasping, etc.)
3. *Decide what to do* (the AI brain)

The AI brain can plan all it wants. It can't override layer 1.

**5/6** "Harm" doesn't mean just to humans. Humans, animals, the robot, the environment, the things it's holding, the critical equipment it depends on, its future ability to do its job.

All one priority. Always on. Not a side feature.

**6/6** We're releasing the design as an open white paper, not a product. We want experts and the public to poke holes in it.

> Robots need an artificial nervous body, not just an AI brain.

https://github.com/genforAI/hrca

---

## 5. Reply version (for use in humanoid / RL / safety threads)

> Useful framing for this thread: most of these debates flatten into "should the
> learned policy be bigger" or "should we add a safety filter." Both miss the
> architectural question — *what is the foundation of motor control?*
>
> An alternative position is body-first: harm reflex as a constitutional
> priority, motor primitives as the execution substrate, RL / AI as strategy
> above the body. Sketched as HRCA: https://github.com/genforAI/hrca. Framework, not a product. Critique
> welcome.

---

## 6. Prior-art honest version

> Quick note on HRCA: the architecture re-positions existing work — Kuehn &
> Haddadin's artificial robot nervous system, shielded RL, control barrier
> functions, runtime assurance, CPGs, DMPs, impedance control, neuromorphic
> e-skin, whole-body control. We do not claim to have invented these. The
> framework-level claim is the priority discipline (harm-reflex
> constitutional ▷ motor primitives ▷ AI strategy) applied generally across
> embodiments, with a unified multi-stakeholder harm formulation. We welcome
> prior-art corrections — open an issue. https://github.com/genforAI/hrca

---

## 7. Cautious announcement version

> Releasing v0.2.1 of HRCA: Harm-Reflex Constitutional Architecture, an
> Artificial Nervous Body Framework for embodied robots.
>
> Status: design framework / white paper.
> Not a product. Not a certified safety system.
>
> What it proposes: a priority discipline that places multi-stakeholder harm
> reflex above motor primitives above RL / AI strategy, instantiated as a
> morphology-specific artificial nervous body.
>
> What it does not claim: component-level novelty for robot pain, e-skin,
> CPGs, DMPs, safe RL, runtime assurance, whole-body control, behavior trees,
> or robot safety standards.
>
> Looking for: criticism, prior-art corrections, reference implementations.
>
> https://github.com/genforAI/hrca

---

## 8. Pinned repository announcement

> HRCA — Harm-Reflex Constitutional Architecture
> An Artificial Nervous Body Framework for Embodied Robots
>
> Public design framework. Not a product.
> White paper, schemas, prior-art matrix, experiment plans.
>
> CC BY 4.0 docs · Apache-2.0 schemas
>
> Issues welcome — especially prior-art corrections.

---

## 9. Call for prior-art corrections

> Asking the robotics + neurorobotics community: please tell us what we have
> missed. HRCA's prior-art matrix is in `docs/06`. If you can point to a paper,
> standard, or framework that overlaps with HRCA at the framework
> level (priority discipline, multi-stakeholder harm formulation, body-first
> layered architecture), please open a GitHub issue. We will integrate.
>
> https://github.com/genforAI/hrca

---

## 10. "What we are not claiming" post

> What HRCA does NOT claim to have invented:
> robot pain · robot reflexes · electronic skin · nociceptive tactile sensors
> · CPGs · DMPs · impedance control · safe RL · shielded RL · CBFs · runtime
> assurance · behavior trees · subsumption · whole-body control · neuromorphic
> robotics · artificial synapses · ISO robot safety standards.
>
> What HRCA cautiously proposes at the framework level only: a priority
> discipline (harm-reflex ▷ motor primitives ▷ AI strategy) applied across
> embodiments, with a unified multi-stakeholder harm formulation.
>
> Framework, not invention. https://github.com/genforAI/hrca
