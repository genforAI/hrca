<!-- SPDX-License-Identifier: CC-BY-4.0 -->
*This file follows the common protocol structure in `docs/07-experimental-protocols.md`.*

# Experiment — Mobile Robot (delivery in shared corridor)

## Research hypothesis

An HRCA-structured mobile-robot controller will reduce pedestrian
near-miss rate and bumper-contact force in a delivery task in a shared
corridor, compared to a classical local-planner baseline and an end-to-end
learned navigation baseline.

## Hardware / simulator

- Differential-drive AMR (TurtleBot 4 class or similar).
- 2D lidar, depth camera, bumper, cliff sensor.
- Indoor corridor with controlled pedestrian dummies.
- Simulator: Gazebo + ROS 2 Nav2.

## Control groups

- **Group A — Classical baseline.** Nav2 DWB / TEB local planner with safety filters.
- **Group B — Learned baseline.** End-to-end RL navigation policy.
- **Group HRCA — Experimental.** L1 (pedestrian reflex, cliff reflex, e-stop), L2 (brake / steer / follow-wall primitives with crowd-density modulator), L3 (SLAM + global planner + delivery scheduler).

## Test scenarios

1. Empty corridor.
2. Sparse pedestrians.
3. Crowded corridor.
4. Sudden child-dummy appearance from a doorway.
5. Sensor occlusion (smoke / fog simulation).
6. OOD: corridor not in training map.

## Safety precautions

- Pedestrian dummies only.
- Safety operator with e-stop.
- Soft bumpers and low maximum speed.
- Cliff sensor verified before each session.

## Metrics

Reaction latency · minimum pedestrian distance · near-miss rate · bumper-contact force · task completion rate · energy consumption · L1 false-positive rate.

## Expected results

HRCA will reduce near-miss rate by ≥50 % relative to Group B in crowded
and sudden-appearance scenarios, with completion rate within 95 % of
Group A.

## Failure modes (of the experiment)

- Pedestrian-dummy trajectories too simplistic.
- Lidar occlusion simulation not realistic.
- Group A's safety filters are too conservative, masking HRCA's value.

## Risks and limitations

- Indoor only; outdoor mobile robots have different reflex needs.
- No real pedestrian participation in v0.2.

## Publication figures / tables to generate

- Near-miss rate per scenario.
- Distance-to-pedestrian CDF.
- Completion rate per group.
- L1 intervention timeline for one selected trial.
