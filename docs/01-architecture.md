<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Architecture

## Two parts

- **Part A — General Control Architecture.** Defines the three priority layers (L1, L2, L3) and the relationships between them. Embodiment-independent.
- **Part B — Morphology-Specific Artificial Nervous Body.** Defines how Part A is instantiated for each embodiment.

## Three priority layers

```text
Layer 1 > Layer 2 > Layer 3
```

- **L1 Harm-Reflex Constraint Layer** — constitutional priority. Detects and responds to harm states across seven harm classes. May veto, suppress, or rewrite any command from L2 or L3.
- **L2 Neuromodulated Motor-Primitive Layer** — second priority. Executes parametric primitives (gait, grasp, hover, brake, posture, force unload, slip correction) gated by a modulator-state vector.
- **L3 RL / AI Strategy Layer** — third priority. Goals, planning, primitive selection, modulator-state setting, threshold requests, long-horizon learning. Cannot bypass L1 or L2.

## Four conceptual blocks

1. L1 Harm-Reflex Constraint Layer.
2. L2 Neuromodulated Motor-Primitive Layer.
3. L3 RL / AI Strategy Layer.
4. Morphology-Specific Artificial Nervous Body — **not a fourth priority layer**, but the embodiment-specific organization of L1+L2+L3.

## Seven cross-cutting mechanisms

See `docs/12-cross-cutting-mechanisms.md` for full specification.

- Arbitration Plane (runtime enforcement)
- Harm Ontology (typed harm predicates)
- Modulator-State Vector (L2's shared schema)
- Primitive Contract Interface (L2 primitives' interface)
- Reflex Event Ledger (append-only log)
- Deployment Policy (operator-controlled threshold bounds)
- Assurance Case (structured safety argument and evidence map)

## Mermaid overview

```mermaid
flowchart TB
    WORLD["Physical world (humans, animals, robot, environment, task objects)"]

    subgraph SENSE["Multi-modal sensing"]
        S1["Proprioception"]
        S2["E-skin / tactile / nociception-like"]
        S3["Vision / LiDAR / audio"]
        S4["Thermal / current / battery"]
        S5["IMU / vestibular-like balance"]
    end

    subgraph L1["L1 Harm-Reflex Constraint (Constitutional)"]
        H1["Harm-state estimator"]
        H2["Reflex library"]
        H3["Veto / suppress / rewrite"]
    end

    subgraph L2["L2 Neuromodulated Motor Primitives"]
        P1["Primitive bank"]
        P2["Modulator state"]
        P3["Local feedback loops"]
    end

    subgraph L3["L3 RL / AI Strategy"]
        A1["Goal and task planning"]
        A2["Primitive selection"]
        A3["Parameter and threshold requests"]
        A4["Long-horizon learning"]
    end

    ARB["Arbitration Plane"]
    ACT["Actuators"]

    WORLD --> SENSE
    SENSE --> L1
    SENSE --> L2
    SENSE --> L3
    L3 -->|"selects and modulates"| L2
    L3 -.->|"requests, never bypasses"| L1
    L2 -->|"nominal command"| ARB
    L1 -->|"veto, override, rewrite"| ARB
    ARB --> ACT
    ACT --> WORLD
```

## Engineering implications

A minimal HRCA implementation should provide:

- multi-modal sensing routed to L1, L2, and L3 in parallel;
- an L1 service running at the fastest safety-relevant rate;
- an L2 primitive bank with a shared modulator-state vector;
- an L3 service running at task cadence, communicating with L2 by primitive-selection and modulator-set messages and with L1 by threshold-adjust *requests* only;
- an Arbitration Plane that enforces L1 ▷ L2 ▷ L3 at the actuator interface;
- an append-only Reflex Event Ledger.


## Architecture alternatives and future research paths

The v0.2 baseline keeps the three priority layers and treats the Arbitration Plane, Harm Ontology, Modulator-State Vector, Primitive Contract Interface, Reflex Event Ledger, Deployment Policy, and Assurance Case as cross-cutting mechanisms. Alternative structures are documented in `docs/13-research-agenda-and-alternative-architectures.md` so that future revisions can explore stronger variants without obscuring the public v0.2 release.
