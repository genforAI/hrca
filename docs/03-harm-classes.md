<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Harm Classes

HRCA defines seven harm classes. The Harm Ontology (see
`docs/12-cross-cutting-mechanisms.md`) defines the typed predicates that
classify a sensed state as belonging to a class.

| # | Class | Protected target | Example signals | Example reflexes |
|---|---|---|---|---|
| 1 | Human harm | human | e-skin pressure, shear, force spikes, vision proximity, audio | unload force, retract, reduce speed, hard stop |
| 2 | Animal harm | animal | vision (animal class) + proximity, audio (vocalization) | freeze, retract, change path |
| 3 | Robot self-harm | robot | motor current, temperature, joint angle, IMU instability | reduce torque, change posture, request rest |
| 4 | Environment harm | environment | force on fixed structure, fluid leak, fire/heat | abort motion, reposition |
| 5 | Task-object harm | grasped or task object | grip force exceeds object model, slip, fragile-class flag | reduce grip, re-grasp, set down |
| 6 | Critical-equipment harm | mission-critical sensors / actuators | calibration drift, sensor fault, actuator wear | switch to redundant mode, request maintenance |
| 7 | Future-task-capability harm | robot's future ability to complete its mission | low battery, navigation lock-in, irreversibly contaminated end-effector | return-to-safe, request maintenance |

## Default class ordering

```text
human > animal > robot self > environment > task object > critical equipment > future task capability
```

This ordering is the **framework default**. The Deployment Policy may override
it per deployment (medical, industrial, domestic, military, research) provided
the override is explicit, auditable, and human-approved.

## Schema

See `spec/harm-state-schema.yaml` for the machine-readable schema.

## Notes on "future task capability"

This class is the most contestable. It exists because some robots make
decisions that are not immediately harmful but eliminate their ability to
complete the mission safely later (e.g., depleting battery far from a charger;
entering a geometry from which they cannot extract). HRCA treats this as a
harm class because the consequence — being stranded in an unsafe state — is
itself a harm event, just one with a delay. Operators who object to this class
may disable it in the Deployment Policy.
