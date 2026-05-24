<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA ROS 2 Reference — SKELETON

**Status: skeleton only.** No runnable ROS 2 code in v0.2.

## Planned package layout

```text
reference/ros2/
├── hrca_msgs/              # message definitions matching spec/*.yaml
├── hrca_arbiter/           # Arbitration Plane node
├── hrca_l1_harm_reflex/    # L1 harm-state estimator + reflex library
├── hrca_l2_primitives/     # L2 primitive bank + modulator-state service
├── hrca_l3_strategy/       # L3 strategy adapter (RL / planner pluggable)
├── hrca_ledger/            # Reflex Event Ledger writer + query API
└── hrca_policy/            # Deployment Policy loader
```

## Planned message types

- `HarmState.msg` — matches `spec/harm-state-schema.yaml`.
- `ModulatorState.msg` — matches `spec/modulator-state-schema.yaml`.
- `PrimitiveSelect.msg` — L3 → L2 primitive selection.
- `VetoDecision.msg` — L1 → Arbiter.
- `LedgerEntry.msg` — Arbiter → Ledger.

## Planned QoS profile

- L2 nominal command: `RELIABLE`, `KEEP_LAST(1)`, real-time-friendly history.
- L1 veto: `RELIABLE`, `KEEP_LAST(1)`, lowest latency profile.
- Ledger entries: `RELIABLE`, `KEEP_ALL` (with backpressure handling).
- Policy: latched, boot-time.

## Recommended host

ROS 2 Humble (or later) on Ubuntu 22.04 with PREEMPT_RT kernel for the L1
and Arbitration Plane nodes.

## Out of scope for v0.2

- No actual `package.xml`, `CMakeLists.txt`, or source files.
- No real-time configuration scripts.
- No CI.

These land in v0.4 at the earliest, after the public specification baseline is stable.
