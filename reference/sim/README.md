<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA Simulation Reference — SKELETON

**Status: skeleton only.** No runnable simulation code in v0.2.

## Planned simulation backends

- **MuJoCo** — manipulator and humanoid contact-rich experiments.
- **Isaac Sim** — quadruped and complex-sensor experiments.
- **Gazebo + ROS 2 Nav2** — mobile robot delivery.
- **PyBullet** — lightweight fallback for L1 / arbiter timing experiments.

## Planned layout

```text
reference/sim/
├── mujoco/
│   ├── manipulator/        # pick-and-place near human dummy
│   └── humanoid/           # handover scenarios
├── isaac/
│   └── quadruped/          # locomotion with child-obstacle intrusion
├── gazebo/
│   └── mobile/             # corridor-delivery scenarios
└── pybullet/
    └── arbiter_timing/     # latency / overload tests for the Arbitration Plane
```

## Planned per-scenario assets

Each scenario directory will eventually contain:

- a scene description (URDF / MJCF / SDF as appropriate);
- a Python harness that instantiates the scenario;
- a controller adapter that exposes the L1 / L2 / L3 interfaces;
- a metrics collection script matching `../../eval/metrics.md`;
- a scenario specification matching `../../eval/benchmark_scenarios.md`.

## Out of scope for v0.2

- No actual scene files.
- No actual harness scripts.
- No actual metrics-collection code.

These land in v0.4 at the earliest, after the public specification baseline is stable.
final and at least one reference experiment has been chosen.
