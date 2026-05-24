<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Prior Art and Claim Boundaries

HRCA is a **framework-level systematization**, not a component-level invention.
This document gives the prior-art matrix and the claim-boundary table.

## Prior-art matrix

| Lineage | Representative work | What it established | Relation to HRCA |
|---|---|---|---|
| Artificial Robot Nervous System | Kuehn & Haddadin, *IEEE RA-L*, 2017 | aRNS concept; pain-reflex with impedance modulation on KUKA LWR4+ | HRCA generalizes the multi-stakeholder scope and adds the L1 ▷ L2 ▷ L3 priority chain |
| Brain-inspired Robot Pain SNN | Feng & Zeng, *Frontiers Neurorobotics*, 2022 | Spiking-neural-network pain model with STDP | HRCA is agnostic to the substrate (SNN vs classical); this work is an implementation candidate for parts of L1 |
| Neuromorphic Robotic E-skin | Gao et al., *PNAS*, 2025 (verify) | Hierarchical e-skin with active pain / injury detection and local protective reflexes | Adjacent to HRCA's L1 implemented at the skin substrate |
| Subsumption architecture | Brooks, IEEE J. Robotics, 1986 | Layered architecture; higher layers subsume lower | Structural similarity; **inverse priority semantics** (subsumption: higher adds competence; HRCA: top is constitutional veto) |
| Layered control in vertebrates and robots | Prescott, Redgrave & Gurney, *Adaptive Behavior*, 1999 | Comparison of subsumption to vertebrate brain organization | Methodological precedent for HRCA's biological-functional analogies |
| Safe / Shielded RL | Alshiekh et al., AAAI 2018; Dalal et al., 2018; Garcia & Fernandez, JMLR 2015 | Runtime shields and safety filters wrapping RL | HRCA positions shields inside L1 / Arbitration Plane; widens the scope from task-level to body-level multi-stakeholder |
| Control Barrier Functions | Ames et al., ECC 2019 | Forward-invariance of safe sets via minimally-modifying actions | Natural implementation choice inside L1 and L2 primitives |
| Runtime Assurance / Simplex | Sha et al., 2000s | High-assurance safety controller + switching | Implementation choice for the Arbitration Plane |
| Central Pattern Generators | Ijspeert, *Neural Networks*, 2008; *Science*, 2007 | Rhythmic motor output without external oscillation | Core mathematical substrate for L2 rhythmic primitives |
| Neuromorphic CPGs | Polykretis et al., 2020 (Loihi) | Astrocyte-modulated CPG on neuromorphic hardware | Implementation candidate for L2 on neuromorphic substrates |
| Dynamic Movement Primitives | Schaal, 2006; Saveriano et al., IJRR 2023 | Parametric primitive framework | Core mathematical substrate for L2 non-rhythmic primitives |
| Variable impedance / admittance | Hogan, ASME, 1985 | Stiffness as control variable | One dimension of HRCA's modulator-state vector |
| Whole-Body Control | Sentis & Khatib, ICRA 2006 | Hierarchical QP for high-DOF robots | Implementation choice for L2 in humanoid / complex embodiments |
| Behavior Trees | Colledanchise & Ögren, 2017; Iovino et al., 2022 | Modular composition of discrete actions | Possible implementation for L3 task composition |
| Neuromodulation in robot control | Avery & Krichmar, *Frontiers Neural Circuits*, 2017 | Dopamine / serotonin / ACh analogs in robot controllers | Conceptual precedent for the Modulator-State Vector |
| Electronic skin / nociceptive sensors | Bao group; Someya group; OECN PNAS 2022 | Hardware substrates for distributed tactile and pain sensing | Hardware substrate for L1 sensing |
| ISO robot safety standards | ISO 10218-1/2:2025, ISO/TS 15066, ISO 13482, ISO 13849 | Force / pressure / speed limits; functional safety | HRCA wraps and complies with; does not replace |

## Claim-boundary table

| Claim | Status | Notes |
|---|---|---|
| Robot pain | Not HRCA's claim | Kuehn & Haddadin, BRP-SNN, NRE-skin precedents |
| Robot reflexes | Not HRCA's claim | Long literature including aRNS |
| Electronic skin | Not HRCA's claim | Bao group, Someya group, many |
| Nociceptive tactile sensors | Not HRCA's claim | Multiple groups; OECN PNAS 2022 |
| CPGs | Not HRCA's claim | Ijspeert lineage |
| DMPs | Not HRCA's claim | Schaal lineage |
| Impedance / admittance control | Not HRCA's claim | Hogan 1985 |
| Safe RL / Shielded RL | Not HRCA's claim | Alshiekh, Dalal, Garcia & Fernandez |
| Control Barrier Functions | Not HRCA's claim | Ames et al. |
| Runtime Assurance | Not HRCA's claim | Simplex lineage |
| Behavior Trees | Not HRCA's claim | Colledanchise & Ögren |
| Whole-Body Control | Not HRCA's claim | Sentis & Khatib |
| Neuromorphic robotics | Not HRCA's claim | Loihi / SpiNNaker robotics work |
| Artificial synapses / OECT artificial nerves | Not HRCA's claim | Materials-science literature |
| Robot safety standards | Not HRCA's claim | ISO 10218 / 15066 / 13482 / 13849 |
| Multi-stakeholder harm as a single constitutional priority class (human + animal + robot self + environment + task object + critical equipment + future task capability) | Cautious framework-level claim | Components exist; the unified constitutional formulation appears under-stated in surveyed literature; further review by domain researchers is encouraged before any strong novelty assertion |
| Explicit L1 ▷ L2 ▷ L3 priority chain as a general design discipline across embodiments | Cautious framework-level claim | Layered priority architectures exist (Brooks, RTA, etc.); the specific tripartite priority discipline applied generally across embodiments is the framework-level positioning HRCA proposes |
| AI strategy as planner / selector / modulator above an artificial nervous body | Cautious framework-level claim | Body-first framing; not a component invention |
| Humanoids as a complex special case rather than the canonical case | Positioning claim | Editorial / framework positioning; not a technical novelty |

## Safe public claim (paragraph form)

> HRCA is a framework-level systematization for embodied robot control. It does
> not claim to originate robot pain, reflexes, electronic skin, CPGs, DMPs,
> impedance control, safe RL, shielded RL, control barrier functions, runtime
> assurance, behavior trees, subsumption, whole-body control, neuromorphic
> robotics, or any robot safety standard. Its cautious contribution is a
> priority discipline (Harm Reflex ▷ Neuromodulated Motor Primitives ▷ RL / AI
> Strategy) applied across embodiments, in which a unified multi-stakeholder
> harm formulation is treated as a constitutional priority rather than an
> auxiliary safety module, and in which humanoid robots are treated as a
> complex special case rather than the canonical case.

## What HRCA must not claim publicly

- "Completely original."
- "Invented robot pain / e-skin / CPGs / DMPs / safe RL."
- "Solves humanoid robotics."
- "Provides a certified safety guarantee."
- "Replaces ISO 10218 / 15066 / 13482 / 13849."
- "Mathematically optimal."
- "Is already the future architecture paradigm for robotics discussion." (Argue for the possibility; do not assert it as fact.)

## Bibliography

Formal BibTeX entries for cited prior art are in `REFERENCES.bib`.

## Possible framework-level overlap to investigate (non-exhaustive)

- DeepMind's informal use of "robot constitution" in RT-2 / AutoRT safety prompts. Different domain (LLM prompt constraints rather than a real-time control architecture), but the word "constitution" overlaps; investigate.
- Recent humanoid foundation-model architecture papers (Tesla Optimus, Figure, 1X, Unitree) — investigate whether any has published a body-first layered architecture with multi-stakeholder harm as constitutional priority.
- Tactile-internet and pHRI literature from Haddadin et al. — investigate the most recent extensions of aRNS for overlap.

Until domain researchers have reviewed these directions, HRCA's
framework-level claims should be stated as **cautious** and **subject to
prior-art review**, not as defensible novelty claims.
