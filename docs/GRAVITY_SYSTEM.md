# Technical Breakdown — Gravity Manipulation

[Project overview](../README.md)

## Gameplay evidence

![Gravity pull attracts loose scrap during a salvage flight. This clip illustrates continuous pull, not the separate charged-repel calculation.](../media/gameplay/gravity-pull.gif)

*Official Portfolio Demo trailer excerpt. Gravity pull attracts loose scrap during a salvage flight. This clip illustrates continuous pull, not the separate charged-repel calculation.*

## Problem

The player must manipulate irregular, moving cargo without directly teleporting it. Heavy clusters should feel heavier, but remain usable. Compound colliders must not multiply the applied force, and charge input must remain consistent with physics timing.

## Architecture

| Component | Responsibility |
| --- | --- |
| GameInputReader | Input state and edge events |
| GravityToolTargeting | World-space tool targets |
| GravityPullController | Continuous attraction |
| GravityRepelController | Charged directional impulse |
| GravityShearController | Controlled cluster partition |
| ScrapCluster | Physical cargo and handling state |

```mermaid
flowchart TD
 I[Input] --> T[Targeting]
 T --> P[Pull overlap circle]
 I --> Q[Repel charge]
 Q --> R[Queued shot]
 R --> F[FixedUpdate overlap box]
 P --> D[Deduplicate rigidbodies]
 F --> D
 D --> S[Shield and cargo checks]
 S --> B[Apply force or impulse]
 R --> V[Executed shot snapshot]
 V --> A[Drone response and presentation]
```

## Pull — continuous force

FixedUpdate queries a circle around PullCenter using a scrap-layer ContactFilter2D with triggers excluded. The controller rejects non-dynamic bodies, the ship itself, missing ScrapCluster components and shielded targets.

The attraction direction is the vector from the target's world center of mass to the pull center. A stop distance prevents continued attraction at very short range. Distance falloff ramps from zero to full strength over a short interval. A bounded mass multiplier compensates partially for heavier cargo.

Conceptual force model:

```text
force = normalized direction × strength × distance falloff × mass compensation
```

ForceMode2D.Force lets the physics simulation integrate acceleration over time. Cargo mass still affects acceleration; compensation is deliberately bounded rather than cancelling inertia.

## Repel — charged impulse

Update handles button press and release. Charge is normalized by maximum charge duration and shaped with a power curve (exponent 1.35 in the inspected revision). On release the controller captures muzzle origin, ship direction, angle, charge and impulse.

FixedUpdate consumes the queued shot exactly once. A rotated overlap box extends forward from the muzzle. Eligible cargo receives a directional impulse, scaled by a bounded mass factor.

```mermaid
stateDiagram-v2
 [*] --> Idle
 Idle --> Charging: Press and cooldown ready
 Charging --> Queued: Release
 Queued --> Idle: Execute physics pulse
 Charging --> Idle: Cancel
 Queued --> Idle: Pause or disable
```

Unlike continuous pull, ForceMode2D.Impulse represents a discrete velocity change. Capturing pose on release avoids recomputing the aim from a later frame.

## Compound collider handling

Both tools reuse a 128-entry collider array and a HashSet of Rigidbody2D references. A cluster can have multiple fragment colliders attached to one body. Deduplication ensures a body receives one force application per query, not one per fragment collider.

The bounded arrays avoid allocating a fresh result array for every query. They also impose a capacity limit: Repel logs a warning when the result buffer is full. No measured allocation or frame-rate improvement is claimed.

## Interaction rules

- Repel takes priority over Pull during charge and the release frame.
- Pull marks cargo as player-handled and records its latest pull step.
- Patrol shielding can block both tools.
- Disruption reduces tool output; Repel samples interference at release.
- Upgrade multipliers derive from original configured strengths rather than repeatedly multiplying already upgraded values.
- Repel cancels pending charge on focus loss, application pause and disable.

## Presentation synchronization

LastVisualShot is a read-only snapshot published after the physics pulse executes. Its sequence number, origin, direction, charge and dimensions let patrol response and presentation identify the executed shot rather than treating a mouse release as proof of execution.

## Validation targets

| Scenario | Expected behavior |
| --- | --- |
| Multiple colliders on one body | One force application |
| Heavy cargo | Bounded compensation, retained inertia |
| Near pull center | Stop-distance behavior |
| Pause during charge | No delayed accidental pulse |
| Shielded cargo | No tool force |
| Rapid input | Cooldown and priority respected |
| Dense debris | Inspect buffer saturation |
| Drone interference | Reduced output |

## Tradeoffs and improvement opportunities

Local physics queries are simpler than maintaining a global cargo registry, but dense fields can saturate fixed buffers. Partial mass compensation is a gameplay tuning choice rather than a physically realistic gravity model. Profile query costs, test extreme mass ratios, and consider explicit overflow handling if dense scenes require it.

## Evidence

Source: GravityPullController.cs (Attract, FixedUpdate), GravityRepelController.cs (Update, FixedUpdate, FireRepel, VisualShot), GravityShearController.cs and GravityToolTargeting.cs references. Validation targets are not verified test results.

For the Portfolio Demo v1.0.0 candidate's executed aggregate QA and known limits, see [Testing](TESTING.md). The technical examples above describe implementation decisions and regression targets, not individual pass claims.

