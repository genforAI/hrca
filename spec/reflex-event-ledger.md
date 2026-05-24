# SPDX-License-Identifier: Apache-2.0
# Reflex Event Ledger — v0.2

The Reflex Event Ledger is an append-only log of harm events, vetoes,
rewrites, and primitive lifecycle events. It serves audit, postmortem
analysis, certification, and L3 offline learning.

## Event types (v0.2)

| Type | When emitted | Fields |
|---|---|---|
| `harm_predicate_fired` | L1 detects a harm state above threshold | predicate (see `spec/harm-state-schema.yaml`), timestamp, sensor snapshot hash |
| `veto_issued` | L1 vetoes an L2 command | predicate id, vetoed command id, replacement reflex id, timestamp |
| `command_rewritten` | Arbitration Plane rewrites a command (not full veto) | original command id, rewritten command id, rewrite reason, timestamp |
| `reflex_invoked` | A reflex from the reflex library is invoked | reflex id, predicate id, primitive id (if any), timestamp |
| `primitive_started` | An L2 primitive begins execution | primitive contract id, parameters, timestamp |
| `primitive_completed` | An L2 primitive completes successfully | primitive id, outcome summary, timestamp |
| `primitive_failed` | An L2 primitive's internal feedback reports failure | primitive id, failure mode, fallback invoked, timestamp |
| `fail_safe_triggered` | Arbiter enters FAIL-SAFE | reason, last command summary, timestamp |
| `policy_loaded` | Deployment Policy loaded at boot | policy hash, version, timestamp |

## Append-only requirements

- Each entry is identified by a monotonically increasing sequence number.
- Each entry includes a hash chain to the previous entry (tamper-evidence).
- Entries are never modified or deleted after write.
- Privacy-sensitive raw sensor streams (video, audio) are referenced by hash, not embedded. Retention is governed by the deployment's data-retention policy.

## Storage substrate (recommendation, not specification)

- A reference implementation could use a write-ahead log (e.g., SQLite WAL, BadgerDB) with a daily rollover and signed checkpoint files.
- For audit-grade deployments, a tamper-evident log such as Trillian or a hash-anchored chain is appropriate.

## What the ledger is not

- Not a replay buffer for online RL training. L3 may read from the ledger for offline learning only.
- Not a substitute for a flight recorder. For physical-safety postmortem, use the ledger together with raw sensor logs governed by the deployment's data-retention policy.
- Not subject to L3 modification. L3 may read the ledger; only the Arbitration Plane and L1 may write.
