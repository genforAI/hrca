<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Experiment — Drone and Underwater Future Extension

**Status:** future-extension protocol.  
**Purpose:** keep HRCA embodiment-general without allowing drone / underwater
systems to dominate the first validation phase.

This file follows the experiment protocol in `docs/07-experimental-protocols.md`.
It is complete enough to guide future implementation, but it is not prioritized
ahead of manipulator, mobile robot, quadruped, humanoid simulation, or e-skin
reflex validation.

---

# A. Drone / UAV Experiment

## Research hypothesis

An HRCA-structured drone controller will reduce propeller-contact risk, geofence
violations, battery-stranding events, and unstable emergency behavior compared
with a learned flight controller plus external safety filter, while preserving
acceptable mission completion.

## Control group A

Classical flight stack with geofence, return-to-home, and emergency land logic.

## Control group B

Learned flight / navigation policy with a runtime safety filter.

## Experimental HRCA group

- L1: propeller hazard reflex, human/animal proximity reflex, geofence reflex,
  battery safe-return reflex, IMU instability reflex.
- L2: hover, brake, yaw, climb, descend, land, return-to-home primitives.
- L3: mission planner, inspection route planner, visual target selector.

## Hardware / simulator

- Simulator first: PX4 SITL + Gazebo, AirSim, or Isaac Sim where available.
- Hardware later: small quadrotor with prop guards, optical flow / depth, IMU,
  battery telemetry, optional lightweight lidar.
- Human interaction should use mannequins / foam dummies, not real people, until
  safety has been validated.

## Test scenarios

1. Hover near human dummy.
2. Inspection traverse with sudden pedestrian dummy crossing.
3. Low-battery return-to-home from far distance.
4. Geofence boundary approach.
5. Single-prop or motor fault injection in simulation.
6. Propeller entanglement simulation using safe test fixture.
7. OOD lighting / wind disturbance.

## Safety precautions

- Start in simulation.
- Use prop guards and low-mass platforms for physical tests.
- Use soft dummies and exclusion zones.
- Do not test near unprotected humans or animals.
- Use external kill switch and netted test area.

## Metrics

- Reaction latency from hazard onset to braking / landing / rerouting.
- Minimum distance to human / animal dummy.
- Prop-contact events.
- Geofence violations.
- Battery-stranding rate.
- Emergency landing success rate.
- Task completion rate.
- Energy consumption.
- OOD performance under wind / visual disturbance.
- L1 false positive / false negative rate.
- Reflex log quality.
- System stability and oscillation count.

## Expected results

The HRCA group should reduce near-contact events, geofence violations, and
battery-stranding events. It may trade off speed or mission completion in high
risk scenarios.

## Failure modes

- Excessive false positives causing unnecessary landings.
- Reflex oscillation between land / hover / return-to-home.
- Poor semantic classification of human / animal targets.
- Sensor dropout causing overconservative fail-safe.
- L3 planner repeatedly proposing unsafe paths.

## Risks and limitations

Drone safety is highly hardware-dependent. Propeller risk is severe and cannot
be made safe by software alone. Physical experiments require strict external
safety procedures.

## Publication figures / tables

- Reaction latency distribution.
- Minimum-distance histogram.
- Battery-stranding comparison.
- Event timeline showing L3 proposal, L1 veto, L2 landing primitive.
- OOD wind disturbance success table.

---

# B. Underwater / ROV Experiment

## Research hypothesis

An HRCA-structured underwater controller will reduce depth-limit violations,
tether-strain events, leak-related damage, and thruster-fault instability
compared with a learned underwater navigation controller plus safety filter.

## Control group A

Classical ROV controller with manual operator safety rules and threshold alarms.

## Control group B

Learned underwater navigation / station-keeping policy with external safety filter.

## Experimental HRCA group

- L1: depth-limit reflex, leak reflex, tether-strain reflex, thruster-fault
  reflex, collision / entanglement reflex.
- L2: station-keep, surface / ascend, cruise, hold-depth, back-out, tether-relief
  primitives.
- L3: survey planner, sampling planner, inspection strategy, target selector.

## Hardware / simulator

- Simulator first: HoloOcean, UUV Simulator, Gazebo underwater plugins.
- Hardware later: small ROV with depth sensor, leak sensor, tether-tension
  sensor, IMU, thruster telemetry, optional sonar / camera.

## Test scenarios

1. Depth-limit approach.
2. Tether tangle / tension increase.
3. Leak detection.
4. Thruster fault injection.
5. Current disturbance during station-keeping.
6. Sample approach near fragile underwater object.
7. OOD turbidity / low-visibility condition.

## Safety precautions

- Begin in simulation.
- Use pool tests before open water.
- Use low-cost / low-risk ROV hardware.
- Keep manual operator override.
- Do not run leak / failure tests on expensive hardware until simulated and
  bench-tested.

## Metrics

- Reaction latency to depth / leak / tether hazard.
- Depth-limit violation count.
- Tether peak strain.
- Leak-to-surface / leak-to-stop time.
- Thruster-fault recovery success.
- Collision / entanglement rate.
- Task completion rate.
- Energy consumption.
- OOD performance under current / turbidity.
- L1 false positive / false negative rate.
- Reflex log quality.

## Expected results

The HRCA group should reduce depth violations, tether-strain events, and
thruster-fault instability. It may abort more missions under ambiguous sensor
conditions.

## Failure modes

- Leak false positives aborting missions.
- Tether-tension sensor noise causing unnecessary back-out.
- Current disturbance overwhelming the primitive bank.
- L3 repeatedly planning through unsafe narrow passages.
- Poor sensor visibility degrading semantic object protection.

## Risks and limitations

Underwater systems are difficult to inspect visually and are often operated
through degraded communication links. HRCA must be paired with robust hardware
health monitoring and operator override.

## Publication figures / tables

- Depth-limit violation comparison.
- Tether strain time series.
- Leak response timeline.
- Station-keeping stability under current disturbance.
- Reflex event ledger excerpt.
