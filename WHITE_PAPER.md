<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA — Harm-Reflex Constitutional Architecture

## An Artificial Nervous Body Framework for Embodied Robots

**中文：危害反射宪章式架构：面向具身机器人的人造神经身体框架**

**Version:** v0.2.1  
**Status:** Public design framework / white paper. Not a completed product, certified safety system, or safety guarantee.  
**Core thesis:** Robots need an artificial nervous body, not only an AI brain.

---

## Abstract

Modern robot learning increasingly explores end-to-end policies in which reinforcement learning, vision-language-action models, world models, imitation learning systems, or humanoid foundation models map perception directly to low-level actuator commands. These systems are valuable, but they are not a sufficient foundation for embodied robots that share physical space with humans, animals, fragile objects, equipment, and uncertain environments. This white paper proposes **HRCA — Harm-Reflex Constitutional Architecture**, with the subtitle **An Artificial Nervous Body Framework for Embodied Robots**. HRCA organizes embodied control into two parts, three priority layers, and four conceptual blocks. Part A is the general control architecture: a **Harm-Reflex Constraint Layer** has constitutional priority over a **Neuromodulated Motor-Primitive Layer**, which in turn structures access for an **RL / AI Strategy Layer**. Part B is the **Morphology-Specific Artificial Nervous Body**, the embodiment-specific organization of the same three layers across manipulators, mobile robots, drones, quadrupeds, underwater robots, snake-like robots, humanoids, and other morphologies. The framework treats humanoids as the most complex special case, not the canonical case. HRCA does not claim to invent robot pain, reflexes, electronic skin, CPGs, DMPs, impedance control, safe RL, runtime assurance, behavior trees, or whole-body control. Its contribution is a conservative framework-level systematization: multi-stakeholder harm as a constitutional priority; body-level motor primitives as the execution substrate; and AI as strategy, planning, learning, selection, and modulation above an artificial nervous body.

## 中文摘要

现代机器人学习越来越多地探索端到端策略：强化学习、视觉—语言—动作模型、世界模型、模仿学习或人形机器人基础模型直接将感知映射到底层执行器指令。这些系统很有价值，但并不足以作为与人类、动物、脆弱物体、关键设备和不确定环境共享物理空间的具身机器人控制基础。本文提出 **HRCA — 危害反射宪章式架构**，副标题为 **面向具身机器人的人造神经身体框架**。HRCA 将具身控制组织为两个部分、三个优先级层级和四个概念板块。第一部分是通用控制架构：**危害反射约束层**具有宪章式最高优先级，高于**神经调制运动基元层**，而后者为**强化学习 / AI 策略层**提供受约束的身体执行接口。第二部分是**形态特定的人造神经身体**，即将前三层按不同机器人形态组织到机械臂、移动机器人、无人机、四足机器人、水下机器人、蛇形机器人、人形机器人等身体结构中。人形机器人是最复杂的特例，而不是唯一范本。HRCA 不声称发明机器人疼痛、反射、电子皮肤、CPG、DMP、阻抗控制、安全强化学习、运行时保障、行为树或全身控制。它的贡献是谨慎的框架级系统化：将多主体危害定义为宪章式优先级；将身体级运动基元作为执行底座；将 AI 放在策略、规划、学习、选择和调制的位置，而不是让 AI 直接拥有身体。

---

## Table of contents

1. Introduction
2. Problem statement
3. Limitations of RL-centric body control
4. Biological inspiration
5. Proposed framework: two parts, three layers, four blocks
6. Part A: General Control Architecture
7. Layer 1: Harm-Reflex Constraint Layer
8. Layer 2: Neuromodulated Motor-Primitive Layer
9. Layer 3: RL / AI Strategy Layer
10. Part B: Morphology-Specific Artificial Nervous Body
11. Humanoid robots as a special case
12. Priority and arbitration mechanisms
13. Cross-cutting mechanisms
14. Relationship to safe RL, CBFs, runtime assurance, whole-body control, behavior trees, and subsumption
15. Safety, ethics, and HRI
16. Comparison with existing frameworks
17. Implementation sketch
18. Experimental validation plan
19. Architecture alternatives and research paths
20. Limitations
21. Prior art and related work
22. Claim boundaries and non-overclaiming statement
23. Roadmap
24. Conclusion
25. Appendix A: Glossary
26. Appendix B: Bibliography
27. Appendix C: Suggested repository structure
28. Appendix D: X / public communication pack summary

---

## 1. Introduction

The dominant public story in contemporary robotics is brain-first: make the policy larger, train the model on more demonstrations, add language, scale reinforcement learning, add a world model, and the body will follow. This story is powerful but incomplete. Biological action is not cortex-to-muscle direct control. Bodies contain reflex arcs, nociceptive pathways, spinal circuits, central pattern generators, local feedback loops, vestibular mechanisms, muscle tone, fatigue states, and neuromodulatory regimes that shape action before, below, and alongside deliberation.

HRCA proposes that future robots should be designed around a similar engineering principle. A robot should not be an AI brain wired directly into motors. It should have an artificial nervous body: harm reflexes, constrained body-level primitives, local feedback, cross-cutting runtime arbitration, and morphology-specific nervous organization. AI remains valuable, but its role is strategy, learning, planning, selection, and modulation rather than unconstrained ownership of the actuator interface.

The framework is intentionally general. It is not a humanoid-only proposal. It applies to manipulators, mobile robots, drones, quadrupeds, underwater robots, snake-like robots, humanoids, and future embodiments.

---

## 2. Problem statement

HRCA addresses five related problems.

**P1 — Safety is often treated as a module rather than a constitution.** Safety monitors, emergency stops, speed limits, shields, and collision detectors are often added beside or after the main policy. HRCA instead places harm reflex as a constitutional control priority.

**P2 — Harm is usually defined too narrowly.** Many safety systems focus on human contact, machine damage, or task-level constraint violations. HRCA treats harm to humans, animals, the robot, the environment, task objects, critical equipment, and future task capability as a unified priority class.

**P3 — Reusable body actions are over-delegated to learned policies.** Gait, grasp, release, hover, brake, posture, foot placement, anti-slip, force unloading, and tactile withdrawal are better represented as constrained body-level primitives than recomputed from scratch by a large learned policy every control tick.

**P4 — Humanoid-centric framing distorts general robotics.** Humanoids require the richest instantiation, but the underlying architecture should be embodiment-general.

**P5 — Existing research components lack a common priority discipline.** Robot pain, e-skin, safe RL, CPGs, DMPs, impedance control, runtime assurance, behavior trees, and whole-body control are all relevant, but they are rarely organized under a single body-first priority architecture.

---

## 3. Limitations of RL-centric body control

HRCA is not anti-RL. It is anti-RL-as-the-sole-bottom-layer-foundation.

Reinforcement learning, imitation learning, VLA models, world models, and LLM-based planners are useful for long-horizon adaptation, task planning, instruction following, behavior selection, and high-level strategy. Their weaknesses are most problematic at the body interface: latency, distribution shift, reward misspecification, unsafe exploration, verification difficulty, adversarial perception, and lack of clear physical safety guarantees.

The design implication is not to remove AI. It is to relocate AI above an artificial nervous body.

---

## 4. Biological inspiration

HRCA uses biological systems as functional analogies, not as claims of biological equivalence.

| Biological pattern | Engineering abstraction in HRCA |
|---|---|
| Nociception | Harm-state estimation and protective reflex triggers |
| Spinal withdrawal reflex | Low-latency L1 reflex action |
| Central pattern generators | L2 rhythmic motor primitives |
| Neuromodulation | L2 modulator-state vector |
| Vestibular and postural reflexes | Balance and stability-recovery primitives |
| Cortex / basal ganglia | L3 strategy, selection, planning, learning |
| Cerebellar refinement | Candidate future mechanism for primitive adaptation and prediction |

The analogy should not be over-read. A robot with pain-like variables does not necessarily feel pain. HRCA uses terms such as **nociception-like**, **harm-reflex**, and **pain-like avoidance** to describe control functions rather than subjective experience.

---

## 5. Proposed framework: two parts, three layers, four blocks

| Structure | Components | Meaning |
|---|---|---|
| Two major parts | Part A and Part B | General architecture plus embodiment-specific organization |
| Three priority layers | L1, L2, L3 | Authority over actuators |
| Four conceptual blocks | L1, L2, L3, morphology-specific nervous body | Public explanatory structure |

```text
Part A — General Control Architecture
  Layer 1 / Block 1 — Harm-Reflex Constraint Layer
  Layer 2 / Block 2 — Neuromodulated Motor-Primitive Layer
  Layer 3 / Block 3 — RL / AI Strategy Layer

Part B — Morphology-Specific Artificial Nervous Body
  Block 4 — Embodiment-specific organization of Layers 1–3
```

The fourth block is not a fourth priority layer. It is a mapping and organization principle.

---

## 6. Part A: General Control Architecture

Part A defines the control constitution independent of embodiment.

```mermaid
flowchart TB
    WORLD["Physical world: humans, animals, robot body, task objects, equipment, environment"]

    subgraph SENSE["Multi-modal sensing"]
        S1["Proprioception"]
        S2["Tactile and e-skin"]
        S3["Vision, LiDAR, audio"]
        S4["Thermal, current, battery"]
        S5["IMU and vestibular-like state"]
    end

    subgraph L1["Layer 1: Harm-Reflex Constraint"]
        H1["Harm ontology and risk estimator"]
        H2["Reflex library"]
        H3["Veto, suppress, rewrite"]
    end

    subgraph L2["Layer 2: Neuromodulated Motor Primitives"]
        P1["Primitive bank"]
        P2["Modulator-state vector"]
        P3["Local feedback loops"]
    end

    subgraph L3["Layer 3: RL and AI Strategy"]
        A1["Goals and task plans"]
        A2["Primitive selection"]
        A3["Parameter proposals"]
        A4["Long-horizon learning"]
    end

    ARB["Arbitration Plane"]
    LEDGER["Reflex Event Ledger"]
    ACT["Actuators"]

    WORLD --> SENSE
    SENSE --> L1
    SENSE --> L2
    SENSE --> L3
    L3 -->|"selects and modulates"| L2
    L3 -.->|"requests; cannot bypass"| L1
    L2 -->|"nominal command"| ARB
    L1 -->|"constraints and reflex authority"| ARB
    ARB --> ACT
    ARB --> LEDGER
    ACT --> WORLD
```

---

## 7. Layer 1: Harm-Reflex Constraint Layer

The **Harm-Reflex Constraint Layer** is the highest-priority runtime layer. Its role is not to complete tasks. Its role is to prevent, interrupt, suppress, constrain, or rewrite actions and states that may cause unacceptable harm.

### Seven harm classes

| Class | Protected target | Example signals | Example reflexes |
|---|---|---|---|
| Human harm | humans | force spike, shear, tool direction, proximity | unload, retract, slow, freeze |
| Animal harm | animals | vision class, audio, proximity | stop, reroute, retract |
| Robot self-harm | robot | overcurrent, overheating, joint limit, fall risk | torque reduction, cooling, brace |
| Environment harm | surroundings | collision, heat, fluid leak, scraping | abort, isolate, reroute |
| Task-object harm | object | excessive grip, slip, contamination | regrasp, reduce force, set down |
| Critical-equipment harm | sensors / tools / infrastructure | cable strain, tool collision, calibration fault | stop, untangle, redundant mode |
| Future-task-capability harm | future robot ability | battery depletion, actuator degradation, irrecoverable posture | return-to-safe, refuse task |

Layer 1 includes low-level reflexes and predictive semantic harm estimation. For example, “tool tip moving toward a human face” can be a harmful state even before contact occurs.

---

## 8. Layer 2: Neuromodulated Motor-Primitive Layer

The **Neuromodulated Motor-Primitive Layer** executes reusable closed-loop body behaviors. It is not just a hard-coded action library. It is a modulated execution substrate.

Layer 2 may include:

- CPGs for rhythmic locomotion;
- DMPs for reusable trajectories;
- impedance and admittance control for physical interaction;
- local feedback loops for tactile correction;
- constrained learned local policies;
- whole-body control primitives for complex embodiments;
- grasp, release, hover, brake, steer, swim, undulate, posture, balance, force-unload, anti-slip, regrasp, and withdraw primitives.

### Modulator states

| State | Function |
|---|---|
| cautious | slower, lower force, larger margins |
| protective | immediate unloading or withdrawal on abnormal contact |
| high_force | increased stiffness or force within L1 bounds |
| fatigue | reduced repetition and output |
| pain_like_avoidance | avoid directions, joints, surfaces, or contact regions |
| high_precision | slow, low-noise, high sensing cadence |
| high_task_commitment | persistent completion within L1 constraints |
| stability_recovery | prioritize posture, foot placement, and balance |
| energy_saving | reduce energy use while preserving safety |

---

## 9. Layer 3: RL / AI Strategy Layer

Layer 3 includes RL, VLA models, LLMs, world models, planners, imitation learning systems, behavior trees, task-and-motion planning, and human teleoperation interfaces.

Layer 3 may:

- interpret instructions;
- plan tasks;
- choose primitives;
- sequence behaviors;
- propose modulator-state changes;
- request threshold adjustments subject to Deployment Policy;
- learn from Reflex Event Ledger data;
- adapt strategy over long horizons.

Layer 3 must not:

- directly own low-level actuators;
- bypass Layer 2 primitive contracts;
- override Layer 1 harm constraints;
- arbitrarily relax harm thresholds.

---

## 10. Part B: Morphology-Specific Artificial Nervous Body

Part B maps the general layers to a specific body.

| Embodiment | L1 examples | L2 examples | L3 examples |
|---|---|---|---|
| Manipulator | pinch, collision, joint, object harm | reach, grasp, release, impedance, retract | pick-and-place planning |
| Mobile robot | pedestrian, animal, cliff, speed separation | brake, steer, dock, avoid | navigation and delivery |
| Drone | propeller hazard, geofence, battery, collision | hover, brake, land, stabilize | inspection route planning |
| Quadruped | fall, foot contact, joint overload | gait CPGs, foot placement, recovery | terrain and route strategy |
| Underwater robot | pressure, leak, tether, thruster fault | buoyancy, station keeping, swim | survey and sampling plan |
| Snake / continuum | entanglement, kink, segment overforce | undulation, sidewinding, climb | confined-space inspection |
| Humanoid | skin, hand, head, fall, heat, human-contact | gait, posture, fine hand, vestibular | dialogue, tool use, social planning |

---

## 11. Humanoid robots as a special case

Humanoids require the richest HRCA instantiation, including full-body tactile sensing, head and eye protection, hand reflexes, fall-protect reflexes, postural coordination, gait primitives, vestibular-like balance, human-contact reflexes, and social-context-aware L3 planning. But humanoids do not define HRCA. They inherit from the general framework.

---

## 12. Priority and arbitration mechanisms

The priority relation is an actuator-authority relation, not a data-flow relation. Sensors feed all layers in parallel.

```mermaid
flowchart TD
    START["Control tick begins"] --> SENSE["Read sensors and proposed command"]
    SENSE --> HARM["Layer 1 evaluates harm predicates"]
    HARM --> Q1{"Unacceptable harm risk?"}
    Q1 -->|"Yes"| VETO["L1 intervention"]
    VETO --> R1["Suppress, limit, unload, release, withdraw, freeze, brace, safe stop"]
    R1 --> LOG["Write Reflex Event Ledger entry"]
    LOG --> EXEC_SAFE["Execute harm-bounded reflex command"]
    EXEC_SAFE --> END["Return to monitoring"]

    Q1 -->|"No"| Q2{"Command is valid Layer 2 primitive output?"}
    Q2 -->|"Yes"| PROJECT["Project through Arbitration Plane"]
    Q2 -->|"No"| Q3{"Layer 3 request can be expressed by allowed primitives?"}
    Q3 -->|"Yes"| COMPOSE["Compose allowed primitives and recheck L1"]
    Q3 -->|"No"| REFUSE["Refuse command and report reason"]
    COMPOSE --> HARM
    PROJECT --> EXEC["Send command to actuator interface"]
    EXEC --> MON["Continuous L1 monitoring during execution"]
    MON --> HARM
```

---

## 13. Cross-cutting mechanisms

HRCA v0.2.1 adds seven cross-cutting mechanisms. These are not priority layers.

| Mechanism | Purpose |
|---|---|
| Arbitration Plane | Enforces L1 > L2 > L3 at actuator interface |
| Harm Ontology | Typed harm predicates for L1 |
| Modulator-State Vector | Shared L2 gating variables |
| Primitive Contract Interface | Declares primitive inputs, outputs, constraints, fallback |
| Reflex Event Ledger | Append-only intervention log for audit and learning |
| Deployment Policy | Human-approved harm thresholds and class priorities |
| Assurance Case | Structured safety argument linking hazards, mitigations, evidence |

These mechanisms make HRCA more implementable without adding new priority layers.

---

## 14. Relationship to existing frameworks

| Framework | What it contributes | HRCA relationship |
|---|---|---|
| Safe / shielded RL | Filters or shields unsafe learned actions | HRCA generalizes shielding to body-level multi-stakeholder harm |
| Control Barrier Functions | Invariance-based safety filters | Candidate L1 implementation for continuous dynamics |
| Runtime Assurance / Simplex | Switch between advanced and safe controllers | Candidate Arbitration Plane pattern |
| Whole-body control | Prioritized control for high-DOF bodies | Candidate L2 substrate for humanoids and legged robots |
| Behavior Trees / FSMs | Task composition and reactive sequencing | Candidate L3 behavior composition method |
| Subsumption | Layered reactive robotics | Structural precedent, but HRCA uses constitutional veto priority |
| CPGs | Rhythmic motor generation | L2 rhythmic primitive substrate |
| DMPs | Stable reusable movement primitives | L2 non-rhythmic primitive substrate |
| Impedance control | Physical interaction modulation | L2 stiffness / compliance modulation dimension |

---

## 15. Safety, ethics, and HRI

HRCA makes harm-class priorities explicit, auditable, and deployment-specific. This is valuable but does not solve all ethical choices. Human safety may usually dominate, but medical, rescue, industrial, and military deployments may raise hard tradeoffs. HRCA requires those tradeoffs to be specified outside the AI model and logged rather than left implicit in a learned policy.

Privacy and surveillance risks also matter. Reflex Event Ledger entries should be minimal, purpose-limited, retention-limited, and subject to privacy review when they contain identifiable human data.

---

## 16. Comparison with existing frameworks

| Property | Pure end-to-end RL | Classical safety rules | CPG / DMP only | Subsumption | Shielded RL | Runtime assurance | HRCA |
|---|---|---|---|---|---|---|---|
| Constitutional harm priority | No | External / partial | No | No | Task-level | Safety-controller level | Yes |
| Multi-stakeholder harm | Rare | Partial | No | No | Rare | Depends | Yes |
| Body-level primitives | Learned or implicit | No | Yes | Partial | No | Backup controller | Yes |
| AI strategy preserved | Yes | Often external | Optional | No | Yes | Yes | Yes |
| Embodiment-general framing | Partial | No | Partial | Partial | Partial | Partial | Yes |
| Prior-art-aware integration | N/A | N/A | N/A | N/A | N/A | N/A | Explicit |
| Certification by itself | No | No | No | No | No | No | No |

---

## 17. Implementation sketch

A minimal implementation could include:

```text
/sensors
  proprioception, tactile, force-torque, current, temperature, vision, IMU
/l1_harm_reflex
  harm_ontology, risk_estimator, reflex_library
/l2_primitives
  primitive_bank, modulator_state, primitive_contracts
/l3_strategy
  planner, RL, VLA, LLM interface, behavior tree, learning module
/arbitration_plane
  command_projector, veto_handler, fallback_manager
/ledger
  reflex_event_ledger, audit export
/deployment_policy
  harm_thresholds, class_priorities, operator-approved bounds
/eval
  metrics, scenarios, replay tools
```

L1 and the Arbitration Plane should run at the fastest safety-relevant rate. L3 may run asynchronously.

---

## 18. Experimental validation plan

The v0.2.1 release includes protocols for:

1. Manipulator / cobot.
2. Quadruped.
3. Mobile robot.
4. Humanoid simulation.
5. E-skin / pain reflex.
6. Drone / underwater future extension.

Common metrics:

| Metric | Purpose |
|---|---|
| reaction latency | speed of L1 intervention |
| maximum contact force | physical harm reduction |
| collision damage | object / environment preservation |
| pinch injury risk | human-contact safety proxy |
| task completion rate | utility tradeoff |
| OOD performance | robustness under unseen scenarios |
| energy consumption | efficiency tradeoff |
| hardware damage rate | robot self-preservation |
| human safety incidents / near misses | safety endpoint |
| explainability of intervention | auditability |
| system stability | no oscillation, deadlock, falls |
| training sample requirements | learning efficiency |
| L1 false positive / negative rate | reflex estimator quality |
| reflex log quality | audit / learning value |

Recommended first experiment: e-skin reflex. It is the most contained test of the L1-to-Arbitration pathway.

---

## 19. Architecture alternatives and research paths

HRCA v0.2.1 retains the current architecture but documents alternatives.

| Alternative | Potential advantage | Why not default v0.2.1 |
|---|---|---|
| Add an explicit Runtime Assurance layer | Aligns with Simplex / RTA literature | Would confuse priority semantics; kept as Arbitration Plane mechanism |
| Split L3 into Strategy and Learning layers | More precise for AI systems | Too complex for first public release; can be future refinement |
| Treat morphology-specific nervous body as Layer 4 | Easy diagramming | Incorrect priority semantics; it is a mapping, not an authority layer |
| Use ANBF as primary name | Better public communication | We need HRCA to foreground the defensible contribution and avoid aRNS confusion |
| Make CBFs the formal L1 core | Strong mathematical grounding | Too narrow; L1 must also include semantic harm, discrete reflexes, and sensing failures |
| Make whole-body control the L2 core | Strong for humanoids | Too humanoid-centric; L2 must generalize to drones, arms, underwater, snakes |

Future research directions include formal harm-predicate languages, reflex verification, modulator-state learning under safety constraints, morphology-specific benchmark suites, privacy-preserving reflex ledgers, and certification-friendly assurance cases.

---

## 20. Limitations

1. HRCA is an architecture, not an algorithm.
2. It does not certify safety.
3. Harm estimation can fail.
4. False positives can reduce usefulness.
5. False negatives can cause harm.
6. Cross-layer interactions can create oscillation or deadlock.
7. Embodiment-specific instantiation is difficult.
8. Humanoid implementations are especially hard.
9. Standards compliance still requires independent engineering and certification.
10. Prior-art boundaries require continued community review.

---

## 21. Prior art and related work

Directly relevant prior art includes artificial robot nervous systems and robot pain reflexes, neuromorphic robotic e-skin, safe and shielded reinforcement learning, control barrier functions, runtime assurance, central pattern generators, dynamic movement primitives, variable impedance control, whole-body control, behavior trees, subsumption architecture, neuromodulation-inspired robotics, electronic skin, organic electrochemical neurons, memristive nociceptors, and robot safety standards.

HRCA's public posture is conservative: these components are established. The framework contribution is the way they are organized under a harm-first artificial nervous body architecture.

---

## 22. Claim boundaries and non-overclaiming statement

HRCA does not claim to originate robot pain, reflexes, electronic skin, CPGs, DMPs, impedance control, safe RL, shielded RL, CBFs, runtime assurance, behavior trees, subsumption, whole-body control, neuromorphic robotics, artificial synapses, artificial nerves, or robot safety standards.

Safe public claim:

> HRCA is a framework-level systematization for embodied robot control. Its cautious contribution is a priority discipline — Harm Reflex > Neuromodulated Motor Primitives > RL / AI Strategy — applied across embodiments, in which a unified multi-stakeholder harm formulation is treated as a constitutional priority rather than an auxiliary safety module.

Do not say publicly:

- We originated robot-pain research.
- We invented robotic e-skin.
- We invented safe RL.
- HRCA certifies safety.
- HRCA replaces ISO standards.
- HRCA should be treated as proven or inevitable without experimental evidence.

---

## 23. Roadmap

| Version | Goal |
|---|---|
| v0.2.1 | Public framework release: docs, schemas, experiments, prior-art boundaries |
| v0.3 | Contributor docs, PDF white paper, expanded reference implementation |
| v0.4 | Minimal e-skin and manipulator simulation reference |
| v0.5 | ROS 2 arbitration and reflex ledger skeleton |
| v1.0 | Reproducible multi-embodiment validation suite |

---

## 24. Conclusion

HRCA argues for a body-first robotics architecture. Robots should not be built as AI brains directly controlling motors. They should have an artificial nervous body: constitutional harm reflexes, neuromodulated motor primitives, cross-cutting arbitration and logging mechanisms, and morphology-specific organization. AI remains important, but it should propose, select, learn, and modulate above the body-level nervous substrate.

> Robots need an artificial nervous body, not only an AI brain.

---

## Appendix A: Glossary

For a bilingual terminology map, see `docs/14-bilingual-glossary-and-cn-index.md`.


| Term | Definition |
|---|---|
| HRCA | Harm-Reflex Constitutional Architecture |
| ANBF | Artificial Nervous Body Framework |
| L1 | Harm-Reflex Constraint Layer |
| L2 | Neuromodulated Motor-Primitive Layer |
| L3 | RL / AI Strategy Layer |
| Harm ontology | Typed set of harm predicates |
| Modulator-state vector | Variables controlling primitive behavior |
| Primitive contract | Declared interface for a motor primitive |
| Arbitration Plane | Runtime mechanism enforcing L1 > L2 > L3 |
| Reflex Event Ledger | Append-only log of harm-reflex interventions |
| Deployment Policy | Human-approved thresholds and class priorities |
| Morphology-specific artificial nervous body | Embodiment-specific organization of L1, L2, and L3 |

---

## Appendix B: Bibliography

See `REFERENCES.bib` for BibTeX. Core references include:

- Kuehn and Haddadin, 2017, Artificial Robot Nervous System.
- Feng and Zeng, 2022, brain-inspired robot pain SNN.
- Gao et al., 2025, neuromorphic robotic electronic skin with active pain and injury perception.
- Brooks, 1986, subsumption architecture.
- Alshiekh et al., 2018, safe RL via shielding.
- Ames et al., 2019, control barrier functions.
- Ijspeert, 2008, CPG review.
- Schaal, 2006, DMPs.
- Saveriano et al., 2023, DMP tutorial survey.
- Hogan, 1985, impedance control.
- Sentis and Khatib, 2006, whole-body control.
- Iovino et al., 2022, behavior trees survey.
- ISO 10218-1:2025, ISO 10218-2:2025, ISO/TS 15066, ISO 13482.

---

## Appendix C: Suggested repository structure

```text
hrca/
├── README.md
├── WHITE_PAPER.md
├── RELEASE_INDEX.md
├── RELEASE_MANIFEST.md
├── RELEASE_NOTES_v0.2.1.md
├── CITATION.cff
├── LICENSE
├── LICENSE_RECOMMENDATION.md
├── REFERENCES.bib
├── docs/
├── diagrams/
├── spec/
├── experiments/
├── eval/
└── reference/
```

---

## Appendix D: X / public communication pack summary

Recommended launch line:

> Robots should not be built as AI policies directly controlling motors. We are releasing HRCA — Harm-Reflex Constitutional Architecture, an Artificial Nervous Body Framework for embodied robots. Harm reflex is constitutional, not modular. RL is useful, but not as the sole low-level foundation.

See `docs/09-x-publication-pack.md` for full versions.
