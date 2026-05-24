<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Embodiment Mapping

Part B of HRCA — the morphology-specific artificial nervous body — instantiates
the three priority layers differently for each robot morphology. This file
gives the canonical mapping.

```mermaid
flowchart LR
    HRCA["HRCA general architecture (L1 + L2 + L3)"]
    HRCA --> ARM["Manipulator / cobot"]
    HRCA --> DRONE["Drone / UAV"]
    HRCA --> WHEEL["Mobile / wheeled"]
    HRCA --> QUAD["Quadruped"]
    HRCA --> UW["Underwater"]
    HRCA --> SNAKE["Snake / continuum"]
    HRCA --> HUM["Humanoid (most complex special case)"]
```

## Mapping table

| Embodiment | L1 sensing (skin / proprioception) | L1 reflexes | L2 primitives | L3 typical role |
|---|---|---|---|---|
| Manipulator | joint torque, FT sensor, fingertip tactile | collision, pinch, torque cap | reach, grasp, insert, push, retract | task and motion planning, LLM-conditioned skills |
| Drone | IMU, GPS, prop current, lidar | prop-guard, geofence, battery cutoff, fall-of-blade reflex | hover, climb, yaw, land | route, swarm, inspection plan |
| Mobile / wheeled | lidar, depth, bumper, cliff sensor | e-stop, cliff reflex, pedestrian reflex | brake, steer, follow-wall, dock | SLAM, navigation, delivery |
| Quadruped | foot force, IMU, leg encoder | fall-protect, footfall, leg-unload | trot, walk, gallop, recover, stand | terrain selection, herding |
| Underwater | depth, leak, tether tension | depth-limit, leak, tether-protect | cruise, hover, fin oscillation | survey, sampling |
| Snake / continuum | distributed tactile, segment angle | pinch reflex, kink-protect | serpentine, sidewind, climb | inspection routing |
| Humanoid (special case) | full-body neuromorphic e-skin, FT, IMU, vestibular, joint, thermal | full reflex suite, fall-protect, contact-safety, head/eye protect | bipedal CPG, hand reflexes, postural, vestibular | dialogue, social behavior, planning, learning |

## Humanoid is a special case, not the canonical case

The humanoid mapping is the *most complex* instance, requiring the largest
sensor suite, the densest reflex library, the broadest primitive bank, and the
most integrated L3. It inherits HRCA from the general framework; it does not
define it.

This positioning is deliberate. Treating humanoids as the canonical case
distorts the field's choices about sensors, datasets, and benchmarks. HRCA
instead defines the framework over the general set of embodiments and recovers
the humanoid as the most demanding member.
