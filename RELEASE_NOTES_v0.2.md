<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA Release Notes — v0.2

**Release type:** Public framework release.  
**Status:** Design framework / white paper. Not a completed product.

## Summary of changes from v0.1

### Release-hardening fixes

- Added real `LICENSE` file with dual licensing: CC BY 4.0 for documentation / diagrams, Apache-2.0 for schemas / reference skeletons, and CC0 for `REFERENCES.bib`.
- Added `REFERENCES.bib` with conservative BibTeX entries for core prior art. Uncertain entries are marked for verification.
- Rewrote `RELEASE_MANIFEST.md` to enumerate every artifact explicitly.
- Added `RELEASE_INDEX.md` for per-audience entry points.
- Made `WHITE_PAPER.md` independently readable with bibliography, repository structure, X-pack summary, and a research agenda and alternative architecture paths section.
- Rewrote Mermaid blocks with quoted labels for GitHub rendering.
- Replaced draft-source status phrases with professional bibliographic-verification language.
- Added optional GitHub templates and contributor files.

### Architecture refinements

- Added seven cross-cutting mechanisms: Arbitration Plane, Harm Ontology, Modulator-State Vector, Primitive Contract Interface, Reflex Event Ledger, Deployment Policy, and Assurance Case.
- Kept cross-cutting mechanisms out of the priority hierarchy: they do not become a fourth layer.
- Expanded harm classes from six to seven by separating critical equipment from future task capability.
- Expanded the modulator-state vector with `stability_recovery` and `energy_saving`.
- Added `docs/13-research-agenda-and-alternative-architectures.md` to explore alternative architecture paths: RTA-first, CBF-first, neuromorphic-edge, soft robotics, humanoid full-body, VLA strategy, multi-robot harm, standards mapping, adaptive thresholds, and benchmark ablations.

### Things that did not change

- HRCA remains the primary name.
- Artificial Nervous Body Framework remains the public-facing subtitle and umbrella.
- The two-part / three-layer / four-block structure is preserved.
- Humanoid robots remain a complex special case, not the canonical case.
- HRCA remains a framework-level systematization, not a component-level invention.

## Planned for v0.3+

- PDF white paper and expanded reference implementation.
- Reference implementation beyond the current `reference/` skeletons.

### Optional GitHub collaboration files added

- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- `.github/ISSUE_TEMPLATE/prior_art_correction.md`
- `.github/ISSUE_TEMPLATE/experiment_proposal.md`
- `.github/pull_request_template.md`

These files provide a lightweight public collaboration baseline and can be further refined in v0.3.
