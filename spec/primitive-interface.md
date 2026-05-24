# SPDX-License-Identifier: Apache-2.0
# Primitive Contract Interface — v0.2

Every L2 primitive must declare a Primitive Contract that allows the
Arbitration Plane and L3 to reason about the primitive without inspecting
its implementation.

## Contract fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Unique within an embodiment |
| `embodiment` | string | yes | One of `manipulator`, `drone`, `mobile`, `quadruped`, `underwater`, `snake`, `humanoid` |
| `version` | semver | yes | |
| `inputs.sensors` | string[] | yes | Sensor stream identifiers the primitive consumes |
| `inputs.modulator_components` | string[] | yes | Modulator-state components the primitive reads |
| `inputs.parameters` | object schema | yes | Per-primitive parameters set by L3 at activation |
| `outputs.commands` | string[] | yes | Actuator command identifiers the primitive emits |
| `interruptibility` | enum | yes | `instant`, `cycle-bounded`, `cooperative`, `non-interruptible` |
| `l1_constraints.harm_classes_relevant` | string[] | yes | Harm classes the primitive is known to interact with |
| `l1_constraints.pre_armed_reflexes` | string[] | no | Reflexes L1 should pre-arm before activation |
| `fallback` | string | yes | Identifier of the fallback primitive to invoke on internal failure |
| `audit.events_emitted` | string[] | yes | Reflex Event Ledger event types the primitive emits |
| `stability` | object | no | Optional Lyapunov / passivity / ISS proof references |

## Minimal example (YAML)

```yaml
name: grasp_fragile
embodiment: manipulator
version: "0.1.0"
inputs:
  sensors: [joint_torque, ft_wrist, fingertip_tactile]
  modulator_components: [cautious, protective, high_precision, pain_like_avoidance]
  parameters:
    target_pose: { type: pose }
    fragility_class: { type: integer, minimum: 1, maximum: 5 }
outputs:
  commands: [joint_torque_cmd, gripper_force_cmd]
interruptibility: cycle-bounded
l1_constraints:
  harm_classes_relevant: [task_object, human]
  pre_armed_reflexes: [pinch_reflex, slip_correction]
fallback: release_and_retract
audit:
  events_emitted: [grasp_started, grasp_completed, grasp_failed, slip_detected]
```

## What the contract is not

- It is not the implementation. Two implementations may satisfy the same contract.
- It is not a guarantee that the primitive is safe; safety is enforced by L1 + Arbitration Plane.
- It is not a substitute for stability proofs; the optional `stability` field is for references to such proofs when available.

## Versioning

A primitive's `version` field is semver. Breaking changes to inputs or
outputs require a major-version bump. Adding optional modulator components
or audit events is a minor bump. Bugfixes in implementation that do not
change the contract are patch bumps.
