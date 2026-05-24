<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Cross-Cutting Mechanisms

HRCA defines seven mechanisms that operate across L1, L2, and L3 without
constituting new priority layers. They provide runtime enforcement and shared
abstractions. **They do not alter the L1 ▷ L2 ▷ L3 priority discipline.**

```mermaid
flowchart LR
    L1["L1 Harm-Reflex"]
    L2["L2 Motor Primitives"]
    L3["L3 RL / AI Strategy"]

    ARB["Arbitration Plane"]
    ONT["Harm Ontology"]
    MOD["Modulator-State Vector"]
    PRIM["Primitive Contract Interface"]
    LEDGER["Reflex Event Ledger"]
    POL["Deployment Policy"]
    ASSURANCE["Assurance Case"]

    L1 --- ONT
    L2 --- MOD
    L2 --- PRIM
    L1 --> ARB
    L2 --> ARB
    L3 --> ARB
    ARB --> LEDGER
    LEDGER -.-> L3
    POL -.-> L1
    POL -.-> ARB
    LEDGER --> ASSURANCE
    ONT --> ASSURANCE
    POL --> ASSURANCE
```

## 1. Arbitration Plane

The Arbitration Plane is the real-time runtime mechanism that enforces
L1 ▷ L2 ▷ L3 at the actuator interface.

**Responsibilities:**

- accept proposed commands from L2 (selected by L3) and direct commands from L3 (where allowed);
- accept veto / rewrite / suppression decisions from L1;
- project the resulting command stream onto the actuator interface within a bounded latency budget;
- emit a Reflex Event Ledger entry for every L1 intervention;
- fall safe on internal overload (freeze, controlled-descent).

**What it is not:**

- not a planner;
- not a learner;
- not a fourth priority layer.

See `spec/arbiter-protocol.md` for the protocol specification.

## 2. Harm Ontology

The Harm Ontology defines typed harm predicates used by L1.

**Fields per predicate:**

- `class` — one of the seven harm classes (see `docs/03-harm-classes.md`).
- `protected_target` — concrete entity (e.g., specific human, animal, joint, object).
- `severity` — ordinal scale.
- `probability` — estimated probability that the harm event will occur given the proposed command.
- `imminence` — estimated time-to-event.
- `reversibility` — boolean / ordinal.
- `confidence` — estimator confidence in the prediction.
- `allowed_reflexes` — set of reflexes the arbiter may invoke.
- `forbidden_actions` — set of commands that are absolutely prohibited regardless of L3 intent.

See `spec/harm-state-schema.yaml` for the machine-readable schema.

## 3. Modulator-State Vector

The Modulator-State Vector is the low-dimensional gating vector that L2
primitives read at each control cycle. See `docs/04-modulator-states.md` and
`spec/modulator-state-schema.yaml`.

## 4. Primitive Contract Interface

Every L2 primitive must publish a contract that declares its interface so the
Arbitration Plane and L3 can reason about it without inspecting implementation.

**Fields per primitive:**

- `name`
- `embodiment` (e.g., `manipulator`, `quadruped`, `humanoid`)
- `inputs` (sensor streams, modulator-state components read)
- `outputs` (actuator commands produced)
- `interruptibility` — whether the primitive can be interrupted mid-execution and at what time-granularity
- `l1_constraints` — harm classes the primitive is known to interact with (so L1 can pre-arm relevant reflexes)
- `fallback` — what the primitive does if its own internal feedback loop reports failure
- `audit` — what telemetry it emits to the Reflex Event Ledger

See `spec/primitive-interface.md`.

## 5. Reflex Event Ledger

The Reflex Event Ledger is an append-only log of harm events, vetoes,
rewrites, and primitive completions / failures.

**Why append-only:** for audit, postmortem analysis, certification, and L3
offline learning, the ledger must be tamper-evident at the protocol level.

**What it does not contain:** privacy-sensitive raw sensor streams (video,
audio). Those are referenced by hash and retained per the deployment's
data-retention policy.

See `spec/reflex-event-ledger.md`.

## 6. Deployment Policy

The Deployment Policy is a configuration artifact (file, signed object,
operator-controlled) loaded at boot and immutable at runtime. It bounds:

- harm thresholds per class (from `docs/03-harm-classes.md`);
- class priority ordering;
- which threshold-adjust requests L3 may submit;
- which modulator-state components L3 may write and the bounds on each;
- the maximum allowed latency budget for the Arbitration Plane.

**The AI cannot override the Deployment Policy.** Only the operator /
regulator who installed it can.

This mechanism is the structural safeguard that prevents a sufficiently
capable L3 (e.g., a future foundation-model policy) from negotiating its way
into relaxing L1's thresholds.

## Why these are cross-cutting, not priority layers

A priority layer would, by definition, sit above or below others in the L1 ▷
L2 ▷ L3 ordering and have authority over actuators. None of these mechanisms
do. They provide:

- enforcement (Arbitration Plane);
- shared schemas (Harm Ontology, Modulator-State Vector, Primitive Contract Interface);
- audit (Reflex Event Ledger);
- configuration (Deployment Policy);
- assurance documentation (Assurance Case).

Treating them as priority layers would over-complicate the architecture and
obscure the simple L1 ▷ L2 ▷ L3 thesis that is HRCA's core contribution.


## 7. Assurance Case

The Assurance Case is a structured argument that connects identified hazards,
harm predicates, deployment policies, reflex mechanisms, tests, and evidence.
It is not itself a control layer. It is a documentation and verification
artifact that supports review, certification planning, and incident analysis.

A minimal HRCA assurance case should document:

- the deployment context;
- protected targets and harm classes;
- harm-class priority policy;
- L1 harm predicates and thresholds;
- L2 primitive contracts and fallback behavior;
- Arbitration Plane latency assumptions;
- Reflex Event Ledger retention and privacy policy;
- validation scenarios and acceptance criteria;
- known residual risks.
