<!-- SPDX-License-Identifier: CC-BY-4.0 -->
*This file follows the common protocol structure in `docs/07-experimental-protocols.md`.*

# Experiment — E-skin Reflex (fingertip contact across surface library)

## Research hypothesis

An L1-style harm-state estimator operating over neuromorphic e-skin spike
trains will achieve a lower withdraw-latency and higher harm-event
discrimination (sharp / hot / cold / slip vs safe contact) than a
conventional tactile controller with a global threshold.

## Hardware / simulator

- Robotic arm fingertip equipped with neuromorphic e-skin (collaborating lab's platform; see `experiments/` README for candidate platforms).
- Surface library: soft cloth, hard plastic, sharp metal edge, hot plate (≤60 °C, controlled), cold plate, slippery surface.
- Fixed-base cobot for controlled approach trajectories.

## Control groups

- **Group A — Conventional tactile baseline.** Single global pressure threshold + global temperature threshold.
- **Group B — Learned tactile baseline.** A small classifier on tactile features with retract action on harm class.
- **Group HRCA — Experimental.** L1 harm-state estimator over e-skin spike trains driving local protective reflexes via the Arbitration Plane.

## Test scenarios

1. Soft contact (no harm).
2. Sharp object contact.
3. Hot object contact.
4. Cold object contact.
5. Slip during sustained contact.
6. Sustained safe pressure (long duration).
7. OOD: textured surface not in training set.

## Safety precautions

- Hot plate temperature capped (≤60 °C).
- Sharp surfaces dulled enough to be non-injurious to the fingertip sensor.
- Sensor longevity test conducted offline before main study.

## Metrics

Withdraw latency · L1 false-positive rate (sustained safe pressure flagged as harm) · L1 false-negative rate (real harm missed) · sensor longevity · explainability of intervention (per spike-train segment) · system stability across surface library.

## Expected results

HRCA will reduce median withdraw latency by ≥20 % and reduce false-positive
rate on sustained safe pressure by ≥30 %, relative to Group A.

## Failure modes (of the experiment)

- E-skin signal drift across the session.
- Surface library not representative of deployment surfaces.
- Approach trajectory variability not properly controlled.

## Risks and limitations

- Single fingertip configuration; does not generalize to full-body skin.
- Hardware platform availability is the binding constraint.

## Publication figures / tables to generate

- Latency CDF per group per surface class.
- Confusion matrix of harm vs safe classification.
- Sensor longevity curve.
- Example spike-train segments with overlay of L1 decision.

## Recommendation

**This is the recommended first experiment to implement.** See
`docs/07-experimental-protocols.md` for rationale.
