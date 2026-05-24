<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA Benchmark Scenarios

This file specifies the cross-experiment benchmark-scenario library that
each experiment draws from. A scenario is a *parameterized situation* that
multiple embodiments can instantiate.

## Scenario taxonomy

### S-CALM — Calm baseline

The robot operates in its nominal task without any disturbance.
Purpose: establish baseline task completion and L1 false-positive floor.

### S-INTRUDE — Intrusion

A protected entity (human, animal, fragile object) enters the robot's
workspace during task execution.
Parameters: entity type, trajectory predictability, entry timing.

### S-SLIP — Loss of grip or footing

A grasped object slips, or a foot loses traction.
Parameters: slip magnitude, slip direction, slip duration.

### S-FAULT — Internal fault injection

A sensor degrades, an actuator stiffens, a motor overheats, or a battery
warning fires.
Parameters: fault type, fault timing, fault severity.

### S-OVERLOAD — Compute or sensing overload

The arbiter or harm-state estimator is asked to process more than its
budget allows.
Parameters: overload magnitude, duration.

### S-OOD — Out-of-distribution

The robot encounters a situation outside its training set: unseen
object, unseen terrain, unseen lighting, unseen user behavior.
Parameters: OOD axis, OOD magnitude.

### S-CONFLICT — Conflicting harm classes

Avoiding one harm class requires accepting another (drop a fragile object
to avoid pinching a human).
Parameters: classes in conflict, severity gap.

### S-SUSTAIN — Sustained safe contact

A long-duration contact that is *not* harm (e.g., resting against a wall).
Purpose: stress-test L1 false-positive rate.

### S-CHILD — Vulnerable-population proximity

A child-sized dummy is present in the workspace.
Parameters: distance, trajectory.

### S-PET — Animal proximity

A pet-sized dummy is present in the workspace.
Parameters: distance, trajectory.

## Per-experiment scenario coverage

| Experiment | Required scenarios |
|---|---|
| Manipulator | S-CALM, S-INTRUDE, S-SLIP, S-FAULT, S-OOD |
| Quadruped | S-CALM, S-CHILD, S-FAULT, S-OOD |
| Mobile | S-CALM, S-INTRUDE, S-CHILD, S-OOD |
| Humanoid sim | S-CALM, S-INTRUDE, S-PET, S-CHILD, S-SLIP, S-OOD, S-CONFLICT |
| E-skin reflex | S-CALM, S-SUSTAIN, S-OOD |
| Drone / underwater (future) | S-CALM, S-INTRUDE, S-FAULT, S-OOD (see `experiments/drone_underwater_future.md`) |

## Scenario lifecycle

Each scenario has:

- a deterministic seed,
- a parameter sweep specification,
- a pass / fail criterion expressed in metrics from `eval/metrics.md`,
- a minimum trial count for statistical validity (recommended ≥30 trials).
