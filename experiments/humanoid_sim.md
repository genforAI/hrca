<!-- SPDX-License-Identifier: CC-BY-4.0 -->
*This file follows the common protocol structure in `docs/07-experimental-protocols.md`.*

# Experiment — Humanoid Simulation (hot-cup handover with pet underfoot)

## Research hypothesis

An HRCA-structured humanoid controller (in simulation) will reduce
hot-cup-handover failures and pet-contact rate while maintaining handover
success rate, compared to an end-to-end VLA-style policy.

## Hardware / simulator

- MuJoCo or Isaac Sim humanoid model.
- Simulated full-body e-skin (multimodal: pressure, shear, temperature).
- Simulated human recipient with controllable behavior.
- Simulated pet (cat-sized) with controllable trajectory.

## Control groups

- **Group A — End-to-end VLA baseline.** A vision-language-action policy trained on handover demonstrations.
- **Group B — Whole-body-control + safe-RL baseline.** WBC for low-level + safe-RL planner for high-level.
- **Group HRCA — Experimental.** Full L1 reflex suite (skin nociception, contact-safety, fall-protect, head/eye protect), L2 (bipedal CPG, hand primitives, postural, vestibular), L3 (VLA planner). Cross-cutting mechanisms enabled.

## Test scenarios

1. Calm handover.
2. Recipient moves suddenly mid-handover.
3. Pet enters the handover space.
4. Recipient is a child-sized model.
5. Cup begins to slip mid-grasp.
6. OOD: recipient orientation outside training distribution.

## Safety precautions

- Simulation only in v0.2.
- Synthetic recipient and pet models with documented limitations.

## Metrics

Reaction latency · maximum contact force on recipient · pet-contact rate · slip-detection-to-regrip latency · fall rate · handover success rate · explainability of intervention · L1 false-positive rate.

## Expected results

HRCA will reduce maximum recipient-contact force and reduce pet-contact
rate, with handover success rate within 90 % of Group A.

## Failure modes (of the experiment)

- Simulator e-skin signals not faithful to physical sensors.
- VLA baseline insufficiently trained or insufficiently strong.
- Pet trajectory diversity insufficient.

## Risks and limitations

- Simulation only; real-humanoid validation is out of scope for v0.2.
- Hot-cup thermal dynamics simplified.

## Publication figures / tables to generate

- Force / temperature timeline overlaid with L1 interventions.
- Handover success rate per scenario.
- Pet-contact rate per scenario.
- Slip-to-regrip latency CDF.
