<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Modulator States

The Modulator-State Vector is a low-dimensional, named-component vector that
gates L2 primitive execution. It is the engineering analog of biological
neuromodulator concentrations.

## Standard components (v0.2)

| Name | Range | Effect on primitives |
|---|---|---|
| `cautious` | [0, 1] | scales down speed and force; lowers interruption threshold |
| `protective` | [0, 1] | enables immediate force unload on abnormal contact |
| `high_force` | [0, 1] | scales up stiffness and output; reduces compliance |
| `fatigue` | [0, 1] | scales down speed and force; suppresses repetition |
| `pain_like_avoidance` | per-DOF [0, 1] | reduces command magnitude along a direction or joint |
| `high_precision` | [0, 1] | reduces speed; increases position-tracking weight; lowers noise tolerance |
| `high_task_commitment` | [0, 1] | increases persistence at primitive completion (bounded by L1) |
| `stability_recovery` | [0, 1] | prioritizes balance / posture restoration over forward progress |
| `energy_saving` | [0, 1] | reduces output / duty cycle for endurance |

## Read / write semantics

- **L2** reads the modulator-state vector at every control cycle.
- **L3** writes the modulator-state vector at task cadence, subject to per-component bounds defined by the Deployment Policy.
- **L1** may write specific components (typically `protective`, `cautious`, `pain_like_avoidance`) as part of a reflex response. L1 writes take precedence over L3 writes.

## Schema

See `spec/modulator-state-schema.yaml` for the machine-readable schema.

## Why this is a vector, not a state machine

A vector representation allows multiple modulator components to be active
simultaneously (e.g., `cautious` and `high_precision` and `fatigue`). A state
machine would force a single discrete mode and lose this composition. The
biological inspiration is the same: an animal can be simultaneously exhausted,
cautious, and focused on a fine task; these modulator influences sum rather
than exclude one another.

## What this is not

- Not an emotion model. Modulator states are control-engineering variables, not psychological constructs.
- Not a reward signal. Modulators gate execution; they do not specify objectives.
- Not learned end-to-end by default. Components may be tuned by L3, but the vector schema and bounds are operator-defined.
