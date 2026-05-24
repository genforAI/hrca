<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Experimental Protocols

This file gives the overall protocol structure shared by all experiments. The
per-embodiment protocols are in `experiments/`.

## Common structure

Each experiment specifies:

1. **Research hypothesis.** A precise statement of what the experiment tests.
2. **Control group A — baseline.** End-to-end RL or rule-based controller.
3. **Control group B — alternative baseline.** Where applicable, a stronger baseline (classical safe-RL or impedance-control + behavior tree).
4. **Experimental HRCA group.** L1 + L2 + L3 with the cross-cutting mechanisms.
5. **Hardware / simulator.** Specific platform.
6. **Test scenarios.** Including OOD scenarios.
7. **Safety precautions.** For physical experiments: e-stop, soft floors, dummy targets, etc.
8. **Metrics.** Drawn from the standard list (see `eval/metrics.md`).
9. **Expected results.** Hypothesized outcome, including direction of trade-off.
10. **Failure modes.** What could go wrong with the experiment itself, not just with HRCA.
11. **Risks and limitations.** What the experiment cannot show.
12. **Publication figures / tables to generate.**

## Minimal viable simulation roadmap

- **MuJoCo** for manipulator and humanoid contact-rich tasks.
- **Isaac Sim** for quadruped and complex sensor (lidar / e-skin) experiments.
- **Gazebo + ROS 2** for mobile robot delivery.
- **PyBullet** as a lightweight fallback.

## Minimal viable hardware roadmap

- Cobot (Franka Emika Panda or UR5e) for manipulator experiments.
- Unitree Go2 or ANYmal-class for quadruped.
- Differential-drive AMR (TurtleBot 4 class) for mobile.
- E-skin: leverage existing neuromorphic e-skin platforms from collaborating labs (Bao group, Someya group, or equivalent).

## Safety precautions for physical experiments

- Always have a physical e-stop reachable by a human safety operator.
- Use force-limited cobot configurations (PFL mode under ISO/TS 15066 / ISO 10218-2:2025).
- Use dummy targets (mannequin limbs, soft fragile objects) before live human or animal participation.
- Obtain ethics review for any human-participant trial.
- Document the Deployment Policy class ordering used.

## Recommended first experiment to implement

**E-skin reflex** (`experiments/e_skin_reflex.md`). It is the most contained,
hardware-realistic experiment that directly tests the L1 ↔ Arbitration Plane
pathway with the smallest moving system. Results from this experiment will
inform calibration choices for the larger experiments.
