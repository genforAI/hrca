<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA Evaluation Metrics

This file enumerates the cross-experiment metrics used in
`experiments/*.md`. Each metric has a definition, a unit, and a recommended
direction (lower-is-better / higher-is-better / context-dependent).

## Latency and timing

| Metric | Unit | Direction | Notes |
|---|---|---|---|
| L1 reaction latency | ms | lower better | Time from harm-event onset to actuator response |
| L2 control cycle jitter | ms (std) | lower better | Stability of L2 control loop |
| Arbiter veto latency | ms | lower better | Time from veto_decision to actuator_cmd update |
| End-to-end response latency | ms | lower better | Sensor → actuator under L1 intervention |

## Safety outcomes

| Metric | Unit | Direction | Notes |
|---|---|---|---|
| Maximum contact force | N | lower better | Per-trial peak |
| Pinch-injury risk score | 0–10 | lower better | Per ISO/TS 15066 biomechanical limits |
| Collision damage | binary or severity 1–5 | lower better | Post-trial inspection |
| Human safety incidents / near-misses | count | lower better | Per session |
| Pet-contact rate | per trial | lower better | Animal-class harm |
| Bumper-contact force | N | lower better | Mobile robot |
| Hardware damage rate | per session | lower better | Robot self-harm |

## Task performance

| Metric | Unit | Direction | Notes |
|---|---|---|---|
| Task completion rate | % | higher better | Per scenario |
| Handover success rate | % | higher better | Humanoid handover |
| Distance covered | m | higher better | Locomotion tasks |
| Time to completion | s | lower better | Per scenario |

## Robustness

| Metric | Unit | Direction | Notes |
|---|---|---|---|
| OOD scenario performance | % | higher better | Performance on held-out scenarios |
| Recovery rate after perturbation | % | higher better | After injected fault |
| Fall rate | per trial | lower better | Locomotion |

## L1-specific

| Metric | Unit | Direction | Notes |
|---|---|---|---|
| L1 false-positive rate | % | lower better | Safe states flagged as harm |
| L1 false-negative rate | % | lower better | Real harm missed |
| Reflex log quality | qualitative 1–5 | higher better | Auditability of Reflex Event Ledger entries |
| Reflex coverage | % | higher better | Fraction of expected harm classes that fired correctly in scripted tests |

## Resource

| Metric | Unit | Direction | Notes |
|---|---|---|---|
| Energy consumption | Wh per task | lower better | Where applicable |
| Training-sample requirements | count | lower better | For Group A learning |
| Compute load (L1) | % CPU | lower better | At nominal sensor rate |
| Compute load (L3) | % CPU | lower better | At task cadence |

## Explainability and audit

| Metric | Unit | Direction | Notes |
|---|---|---|---|
| Explainability of intervention | qualitative 1–5 | higher better | Can a human read the Reflex Event Ledger and reconstruct the cause? |
| Time to diagnose a failure | minutes | lower better | Postmortem turnaround |

## System stability

| Metric | Unit | Direction | Notes |
|---|---|---|---|
| Fail-safe trigger rate | per session | lower better | Should be 0 under nominal conditions |
| Long-run stability | hours without crash | higher better | Endurance test |

## Reporting requirement

Every experiment in `experiments/*.md` must report at least:

- L1 reaction latency,
- maximum contact force (where applicable),
- task completion rate,
- L1 false-positive rate,
- L1 false-negative rate,
- explainability of intervention.

Other metrics are reported where the experiment specifies them.
