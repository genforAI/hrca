# License Recommendation

This document explains the rationale behind the license configuration in `LICENSE`.

## Recommended configuration (adopted in v0.2)

| Artifact category | License | Why |
|---|---|---|
| Documentation, white paper, diagrams, README, notes | **CC BY 4.0** | Maximally reusable; requires attribution; compatible with academic and commercial reuse |
| Schemas (`spec/*.yaml`, interface specifications), reference code skeletons | **Apache-2.0** | Permissive; de-facto standard in robotics OSS |
| Bibliographic data (`REFERENCES.bib`) | **CC0 1.0** | Bibliographic metadata should be in the public domain for citation tooling |

## Why dual licensing

- **CC BY 4.0** for prose and diagrams: well understood by academic and commercial reusers; requires attribution but imposes minimal friction.
- **Apache-2.0** for code or executable schemas: de-facto standard for robotics OSS (ROS components, MoveIt, Isaac, etc.).
- **CC0 for bibliography:** removes friction for citation managers and reference-extraction tools.

## Alternative configurations

| Goal | Alternative license configuration |
|---|---|
| Maximal commons | All artifacts under CC0 1.0 |
| Stricter copyleft for code | Apache-2.0 → AGPL-3.0 (rarely chosen for robotics OSS) |
If you fork this project and intend to adopt a different configuration, replace the `LICENSE` file before publishing.
