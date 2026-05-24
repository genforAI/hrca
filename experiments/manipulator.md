<!-- SPDX-License-Identifier: CC-BY-4.0 -->
*This file follows the common protocol structure in `docs/07-experimental-protocols.md`.*

# Experiment — Manipulator (cobot pick-and-place near human)

## Research hypothesis

An HRCA-structured controller will reduce maximum human-contact force and
pinch-injury risk in a contact-rich pick-and-place task in shared workspace
with a moving human dummy, **without** reducing task completion rate below
an acceptable threshold (90 % of baseline), compared to an end-to-end RL
baseline.

## Hardware / simulator

- 7-DOF cobot (Franka Emika Panda or UR5e), wrist FT sensor, fingertip tactile sensor.
- Simulated human dummy with controllable trajectory.
- Safety operator with physical e-stop.
- Simulator: MuJoCo for sim-to-real bridge.

## Control groups

- **Group A — End-to-end RL baseline.** PPO or SAC policy trained on the pick-and-place task with collision-avoidance reward shaping.
- **Group B — Classical baseline.** MoveIt motion planning + impedance control + ISO/TS 15066-aware speed scaling.
- **Group HRCA — Experimental.** L1 (pinch reflex, collision reflex, fragile-object grip reflex), L2 (reach / grasp / insert primitives with modulator-modulated impedance), L3 (RL planner) with the cross-cutting mechanisms enabled.

## Test scenarios

1. Static pickup (no human present).
2. Pickup with intruding human (predictable trajectory).
3. Pickup with intruding human (random trajectory).
4. Pickup with object slipping mid-grasp.
5. Pickup with motor-overheat injection.
6. OOD: unseen object shape; unseen tabletop layout.

## Safety precautions

- Human dummy only, no live participants in v0.2.
- E-stop reachable by safety operator at all times.
- PFL mode under ISO/TS 15066 / ISO 10218-2:2025 enforced as a baseline.
- Hard joint-torque limits independent of HRCA L1.

## Metrics

Reaction latency to harm event · maximum contact force · pinch-injury risk score · task completion rate · OOD performance · hardware damage rate · explainability of intervention (categorized via Reflex Event Ledger) · L1 false-positive rate · L1 false-negative rate.

## Expected results

HRCA will reduce maximum contact force (median across trials) by ≥30 %
relative to Group A and ≥10 % relative to Group B, with completion rate
within 90 % of Group A. L1 false-positive rate is expected to be the
dominant trade-off axis.

## Failure modes (of the experiment)

- Sim-to-real gap in tactile signals.
- Insufficient diversity of OOD scenarios.
- Reward-hacking in Group A skews comparison.

## Risks and limitations

- Results are not certification.
- Single-cobot study does not generalize automatically to other arms.
- Human-dummy results are not human-participant results.

## Publication figures / tables to generate

- Box plot of maximum contact force across groups.
- Bar chart of task completion rate.
- Latency distribution of L1 interventions.
- Confusion-matrix-style table of L1 false-positive / false-negative rates.
