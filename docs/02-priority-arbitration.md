<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Priority and Arbitration

## Priority statement

```text
Layer 1 (Harm-Reflex Constraint) > Layer 2 (Neuromodulated Motor Primitives) > Layer 3 (RL / AI Strategy)
```

This is an ordering of **authority over actuators**, not an ordering of
*information flow*. Sensors feed all three layers in parallel.

## Arbitration flow

```mermaid
flowchart TD
    START["Proposed command from L2 (selected by L3) or directly from L3"] --> Q1{"L1: harm check"}
    Q1 -->|harm predicted| VETO["VETO: suppress / replace with reflex / rewrite trajectory"]
    Q1 -->|no harm| Q2{"L2: command is a valid primitive output?"}
    Q2 -->|yes| EXEC["Execute primitive with current modulator state"]
    Q2 -->|no| Q3{"L3: authorized to compose a new behavior from primitives?"}
    Q3 -->|yes| COMPOSE["Compose primitives; re-enter at Q1"]
    Q3 -->|no| REFUSE["Refuse action; report to operator"]
    VETO --> LEDGER["Reflex Event Ledger entry"]
    EXEC --> MON["Continuous L1 monitoring during execution"]
    COMPOSE --> MON
    MON -->|harm detected mid-action| VETO
    MON -->|completed| DONE["Action complete"]
```

## Required arbiter properties

- **Deterministic priority.** L1 vetoes always win.
- **Bounded latency.** L1 reflex actions must reach the actuator within a per-embodiment latency budget (typically 10–50 ms for cobots, lower where possible).
- **Fail-safe on overload.** If the arbiter's compute budget is exceeded, fall safe (freeze, controlled-descent) — never fail open.
- **Full logging.** Every L1 intervention is written to the Reflex Event Ledger with timestamp, harm class, severity, and the suppressed / rewritten command.
- **Replay-friendly.** The ledger plus the input trace must allow offline replay for postmortem analysis and L3 offline learning.

## Conflict resolution between harm classes

When two harm classes conflict (avoiding human contact may require dropping a
fragile object), the arbiter consults the **Deployment Policy** for class
priorities. The framework default ordering is:

```text
human > animal > robot self > environment > task object > critical equipment > future task capability
```

Operators may override this ordering per deployment. The chosen ordering is
stored in the Deployment Policy file, loaded at boot, immutable at runtime.

## What the arbiter does not do

- It does not perform task planning. (That belongs to L3.)
- It does not modulate primitives. (That belongs to L2 and L3.)
- It does not learn. (Its behavior is deterministic given inputs.)
- It does not certify safety. (It enforces a *structural* commitment; certification is an outer activity.)
