<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# HRCA Reference Implementations — SKELETON

**Status: skeleton only.** This directory does not contain runnable code in
v0.2.1. It contains only README files describing the intended structure of
reference implementations to be added in later releases.

The decision to ship only skeletons in v0.2.1 is deliberate:

- v0.2.1 focuses on architecture specifications, schemas, and experiment protocols;
- premature reference code risks being interpreted as a production-ready safety system when it is not;
- the framework value is in the architectural specification, not in a specific implementation.

## Planned subdirectories

- `ros2/` — ROS 2 (Humble or later) packages implementing L1 / L2 / L3 services and the Arbitration Plane.
- `sim/` — simulator integrations (MuJoCo, Isaac Sim, Gazebo) for the experiments in `../experiments/`.

## When code lands here

Future releases (v0.4 onwards) may add real code in these subdirectories.
When that happens, each subdirectory will gain:

- a `LICENSE` reference to the Apache-2.0 license in the root `LICENSE` file;
- `SPDX-License-Identifier: Apache-2.0` headers on each source file;
- a build / install script;
- a smoke-test that exercises the L1 / L2 / L3 interfaces.

## What you can do with this directory today

Read `ros2/README.md` and `sim/README.md` for the planned shape of the
reference implementations. If you want to contribute, a practical starting
point is `../experiments/e_skin_reflex.md` (manipulator e-skin reflex protocol).
Open an issue proposing a specific subsystem to implement, with a clear
statement of the license you will contribute under.
