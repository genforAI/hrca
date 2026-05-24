<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA Release Notes — v0.2.1

**Release type:** Polish / bilingual documentation release.  
**Status:** design framework / white paper. Not a completed product or certified safety system.

## Summary

v0.2.1 is a focused polish release on top of v0.2 final. It does not change the
core architecture. It fixes schema / protocol gaps, expands future experiment
protocols, cleans bibliographic placeholders, and adds Chinese companion
materials for bilingual publication.

## Architecture decision

Unchanged:

```text
HRCA — Harm-Reflex Constitutional Architecture
An Artificial Nervous Body Framework for Embodied Robots
```

Unchanged priority chain:

```text
Harm-Reflex Constraint Layer
> Neuromodulated Motor-Primitive Layer
> RL / AI Strategy Layer
```

Unchanged structural framing:

- Part A: General Control Architecture
- Part B: Morphology-Specific Artificial Nervous Body
- Four conceptual blocks, with Block 4 as embodiment mapping, not a fourth layer

## Changes from v0.2

### Spec fixes

- Expanded `spec/harm-state-schema.yaml` to include all required fields:
  `harm_id`, `harm_class`, `protected_target`, `severity`, `probability`,
  `imminence`, `reversibility`, `confidence`, `sensor_sources`,
  `triggering_conditions`, `allowed_reflexes`, `forbidden_actions`,
  `audit_log_fields`.
- Strengthened `spec/arbiter-protocol.md` with explicit message formats:
  `command_proposal`, `l1_veto`, `l2_primitive_command`,
  `l3_strategy_request`, arbitration state machine, fail-safe behavior, and
  audit logging.

### Experiment fixes

- Expanded `experiments/drone_underwater_future.md` from a placeholder into
  two complete future-extension protocols:
  - Drone / UAV experiment
  - Underwater / ROV experiment

### Bibliography cleanup

- Replaced vague placeholder author entries in `REFERENCES.bib`.
- Added full available author list for `yao2025oecn`.
- Added verified metadata for the Science Robotics e-skin review.
- Added a representative 2019 artificial peripheral nervous system e-skin
  reference.
- Completed bibliographic metadata for prior-art entries (DOIs, pages, and the
  full author list for the 2025 NRE-skin PNAS paper).

### Chinese / bilingual review materials

Added:

- `README.zh-CN.md`
- `WHITE_PAPER.zh-CN.md`
- `docs/09-x-publication-pack.zh-CN.md`
- `docs/13-research-agenda-and-alternative-architectures.zh-CN.md`
- `docs/14-bilingual-glossary-and-cn-index.md`

### Release metadata

- Updated `CITATION.cff` to version `0.2.1`.
- Added `preferred-citation`.
- Regenerated `RELEASE_MANIFEST.md` from the actual file tree.
