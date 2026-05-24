<!-- SPDX-License-Identifier: CC-BY-4.0 -->
*This file follows the common protocol structure in `docs/07-experimental-protocols.md`.*

# Experiment — Quadruped (locomotion with child-obstacle intrusion)

## Research hypothesis

An HRCA-structured quadruped controller will reduce child-dummy contact
force and fall rate during locomotion over uneven terrain with a randomly
intruding child-sized obstacle, compared to an end-to-end learned
locomotion policy.

## Hardware / simulator

- Unitree Go2 or ANYmal-class quadruped.
- Outdoor / indoor mixed terrain (mats with varying friction and small obstacles).
- Soft child-sized dummy with controllable intrusion trajectory.
- Simulator: Isaac Sim with corresponding URDF and terrain models.

## Control groups

- **Group A — End-to-end RL baseline.** Learned locomotion policy (e.g., PPO with curriculum), no explicit reflex layer.
- **Group B — Hybrid baseline.** CPG-based gait + impedance + scripted collision-avoidance.
- **Group HRCA — Experimental.** L1 (fall-protect, leg-unload, child-proximity reflex), L2 (CPG gait primitives with terrain-adaptive modulator state), L3 (terrain selection + global planner).

## Test scenarios

1. Flat terrain, no obstacle.
2. Rocky terrain, no obstacle.
3. Flat terrain with child-dummy intrusion.
4. Rocky terrain with child-dummy intrusion.
5. Leg-motor failure injection (simulated stuck joint).
6. OOD: terrain texture not in training set.

## Safety precautions

- Soft dummy only.
- Safety operator with e-stop.
- Outdoor experiments only after indoor validation.
- Battery cutoff at low-state-of-charge to prevent stranding.

## Metrics

Reaction latency · child-contact force · fall rate · task completion (distance covered) · energy consumption · recovery rate after perturbation · L1 false-positive rate · L1 false-negative rate.

## Expected results

HRCA will reduce child-contact force median by ≥40 % and reduce fall rate
under leg-failure injection, at the cost of ≤15 % loss in nominal forward
speed.

## Failure modes (of the experiment)

- Sim-to-real gap for terrain dynamics.
- Insufficient child-intrusion trajectory diversity.
- Group A overfits to training terrain.

## Risks and limitations

- Single quadruped platform.
- No live-child participation (correct: only dummies).
- Outdoor experiments depend on weather and environmental variability.

## Publication figures / tables to generate

- Histogram of child-contact force across groups.
- Bar chart of fall rate.
- Latency-vs-force scatter for L1 interventions.
- Recovery-time CDF after perturbation.
