# SPDX-License-Identifier: Apache-2.0
# Arbiter Protocol — v0.2.1

**Status:** early draft protocol, not an implementation standard.  
**License:** Apache-2.0 for machine-readable / implementation-facing portions.

The Arbitration Plane is the real-time runtime mechanism that enforces:

```text
Layer 1 > Layer 2 > Layer 3
```

at the actuator interface. It is a **cross-cutting mechanism**, not a fourth
priority layer.

## 1. Priority semantics

1. Layer 1 vetoes always win.
2. Layer 2 generates actuator-facing primitive commands.
3. Layer 3 may request strategies, primitive selections, and parameter changes,
   but it must not write raw actuator commands.
4. If the arbiter is overloaded, inconsistent, or missing required data, it
   enters fail-safe behavior rather than forwarding an unchecked command.

## 2. Channels

| Channel | Source | Sink | Cadence | Purpose |
|---|---|---|---|---|
| `command_proposal` | L2 / authorized L3 adapter | Arbiter | actuator-rate or event-driven | Proposed body command |
| `l1_veto` | L1 | Arbiter | event-driven | Veto, rewrite, reflex substitution, or emergency instruction |
| `l2_primitive_command` | L2 | Arbiter | actuator-rate | Primitive-generated nominal command |
| `l3_strategy_request` | L3 | L2 / L1 policy gate | task-rate | Primitive selection, modulator request, threshold request |
| `actuator_command` | Arbiter | Actuators | actuator-rate | Final command after arbitration |
| `ledger_entry` | Arbiter | Reflex Event Ledger | event-driven | Auditable event log |

## 3. Message format: command proposal

```yaml
command_proposal:
  proposal_id: "cmd_2026_000001"
  timestamp: "2026-05-24T12:00:00Z"
  source_layer: "L2"              # L2, L3_adapter, teleop_adapter
  embodiment: "manipulator"
  primitive_id: "grasp_soft_object"
  command_type: "joint_velocity"  # joint_position, joint_velocity, torque, Cartesian_twist, mode_switch
  parameters:
    joint_names: ["joint_1", "joint_2"]
    values: [0.02, -0.01]
  expected_duration_s: 0.05
  requested_modulator_state:
    cautious: 0.7
    high_precision: 0.6
  interruptibility: "immediate"   # immediate, bounded, phase_safe_only, non_interruptible_forbidden
  declared_constraints:
    max_force_N: 20
    max_speed_mps: 0.1
  provenance:
    selected_by: "L3_planner_01"
    generated_by: "L2_grasp_controller_01"
```

## 4. Message format: L1 veto

```yaml
l1_veto:
  veto_id: "veto_2026_000001"
  timestamp: "2026-05-24T12:00:00.012Z"
  harm_id: "harm_human_hand_001"
  harm_class: "human"
  severity: 5
  probability: 0.82
  imminence_s: 0.03
  confidence: 0.91
  intervention_type: "rewrite"    # block, limit, rewrite, reflex_substitute, emergency_stop
  replacement_reflex: "force_unload_and_retract"
  forbidden_actions:
    - "increase_grip_force"
    - "continue_closing_gripper"
  allowed_actions:
    - "open_gripper"
    - "retract_z_plus"
    - "freeze"
  explanation: "Finger-like object detected in closing gripper path with high pinch risk."
```

## 5. Message format: L2 primitive command

```yaml
l2_primitive_command:
  primitive_id: "walk_cpg_v1"
  primitive_instance_id: "prim_2026_000042"
  embodiment: "quadruped"
  phase: "stance"
  modulator_state:
    cautious: 0.4
    protective: 0.2
    stability_recovery: 0.6
  output_command:
    command_type: "joint_position"
    frame_id: "base"
    parameters:
      joint_names: ["fl_hip", "fl_knee", "fr_hip", "fr_knee"]
      values: [0.1, -0.4, 0.1, -0.4]
  safe_fallback: "brace_and_stand"
  interruptibility: "phase_safe_only"
```

## 6. Message format: L3 strategy request

```yaml
l3_strategy_request:
  request_id: "strategy_2026_000009"
  timestamp: "2026-05-24T12:00:01Z"
  request_type: "select_primitive"  # select_primitive, set_modulator, request_threshold_change
  goal: "pick up fragile cup"
  selected_primitive: "grasp_fragile_object"
  requested_modulator_state:
    cautious: 0.8
    high_precision: 0.9
    high_task_commitment: 0.3
  threshold_change_request:
    harm_class: "task_object"
    requested_delta: -0.1
    justification: "Object classified as fragile glass."
  notes: "Layer 3 request only; effectiveness requires L2 and L1 acceptance."
```

## 7. Arbitration state machine

```text
NOMINAL
  ├─ if L1 veto arrives → REFLEX
  ├─ if command violates contract → FAIL_SAFE
  └─ otherwise forward projected L2 command

REFLEX
  ├─ execute replacement reflex / rewrite
  ├─ log event
  └─ when harm cleared → RESUME

RESUME
  ├─ controlled handover to L2 primitive
  └─ return to NOMINAL

FAIL_SAFE
  ├─ freeze / controlled descent / power-limited stop
  ├─ alert operator
  └─ require explicit recovery policy
```

## 8. Failure-safe behavior

The arbiter must enter fail-safe behavior when:

- L1 heartbeat is missing beyond the deployment-policy timeout.
- Command proposal schema validation fails.
- Command exceeds declared L1 constraints.
- Command source is unauthorized.
- Latency budget is exceeded.
- Internal arbitration state is inconsistent.
- Hardware health monitor reports actuator, power, thermal, or sensor fault.

Fail-safe behavior is embodiment-specific:

| Embodiment | Default fail-safe |
|---|---|
| Manipulator | power/force-limited stop, gravity compensation, gripper release if safe |
| Mobile robot | controlled brake and stop |
| Quadruped | brace posture or controlled sit |
| Drone | land if possible, otherwise controlled descent |
| Underwater robot | neutral thrust / surface if safe |
| Humanoid | protect head/torso, controlled descent |

## 9. Audit logging

Every veto, rewrite, fallback, and fail-safe transition must emit a ledger entry with:

- event id;
- timestamp;
- proposed command id;
- source layer;
- harm predicate id;
- intervention type;
- final command;
- confidence;
- post-event outcome;
- privacy / retention classification.

See `spec/reflex-event-ledger.md`.

## 10. What this protocol does not provide

- It is not a proof of safety.
- It is not a substitute for certified functional safety systems.
- It is not a robot safety standard.
- It is not a complete middleware implementation.
- It is an early protocol sketch for future ROS 2 / real-time middleware work.
