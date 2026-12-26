# Technical Breakdown — C5 Station & Flight Transitions

[Project overview](../README.md)

## Gameplay evidence

![Workshop, crew quarters and nearby NPCs in the released portfolio demo.](../media/gameplay/station-interior.webp)

*Official Portfolio Demo trailer excerpt. Workshop, crew quarters and nearby NPCs in the released portfolio demo.*

## Problem

The station must provide a readable safe hub without replacing established recycler and extraction gameplay. Interior departure and exterior flight need a coherent transition that does not consume physics inputs before control is returned.

## Architecture

| Component | Responsibility |
| --- | --- |
| C5Station | Interior interaction and presentation |
| C5StationBoarding | Boarding timeline and departure effects |
| OrbitalDeck | Exterior artwork and localized shield presentation |
| RecyclerDepositZone | Cargo acceptance |
| RunSessionController | Flight state, extraction and transition coordination |
| ExtractionRelayVisual | Extraction presentation |

```mermaid
flowchart LR
 A[C5 interior] --> B[Board GS-04]
 B --> C[Departure timeline]
 C --> D[Flight reveal]
 D --> E[Salvage field]
 E --> F[Recycler]
 F --> E
 E --> G[Extraction relay]
 G --> H[Return transition]
```

## Exterior layout

OrbitalDeck.Install places the ship at the origin, recycler at x=-2.65 and uses extraction at x=2.65. It synchronizes transforms before simulation. The exterior artwork is loaded separately from functional station components.

The sprite pivot and pixels-per-unit are derived from measured artwork mount centers so the two functional modules align with the illustration. Missing deck artwork logs a warning without disabling station functions.

## Safety boundary

The configured safe radius is 4.8 world units, with a separate risk radius of 8. Patrol navigation adds drone radius and clearance to its station avoidance orbit. PatrolResponse clears pursuit on safe-zone entry.

The visual shield is localized rather than a permanently drawn plate. OrbitalDeck.Flash accepts an impact normal and positions five hexagonal sprite cells around the boundary. Cells fade with staggered timing over a 0.44-second lifetime.

Expired or nearly aligned pulse groups can be reused. The hex texture is generated lazily and destroyed with the deck. This section describes presentation; the collision response itself belongs to the gameplay integration and is not implemented by Flash.

## Boarding and departure

C5StationBoarding chooses a timeline according to first-shift and quick-launch conditions. The inspected durations are 4.1 seconds for first-shift boarding, 3.35 for standard cinematic boarding and 1.25 for quick launch.

The sequence uses camera interpolation, character approach, timed audio cues, engine spool and a moving tug. Departure exhaust uses the same rig and sprite pivots as the engine presentation. GUI matrix and tint are restored after drawing.

Holding Space for 0.35 seconds skips the sequence. The subsequent reveal uses unscaled time and keeps physics frozen until the ship reaches its cleared launch point.

## Extraction

RunSessionController defines an extraction radius of 1.15 and a two-second hold. Extraction progress is normalized for presentation. Relay lock, charge and jump audio are loaded separately.

The portfolio demo includes a departure/arrival presentation linking exterior salvage and the walkable C5 interior. The owner reviewed this sequence during prior polish and reported the latest gameplay satisfactory; the final extracted package still needs a smoke launch.

## Walkable C5 and spatial ambience

C5 contains the hangar, communications, workshop, living quarters and connecting bridges. Walking, crew interactions and optional narrative clues are integrated with First Shift onboarding. The environment is drawn in painting space, so C5AmbientMix evaluates listener-to-emitter distance in those coordinates. A smooth falloff and room-dependent transmission keep nearby activity audible without bleeding across the entire station; stereo pan depends on horizontal offset.

Worker timing is shared by rendering and audio. Welding and repair use the same action-cycle predicates as visual effects; the medical monitor has a 0.8-second heartbeat period (75 bpm) with silence between short beeps. Footfalls are credited from accumulated movement distance rather than frame count. The master-volume default is 6.25%, with a user-adjustable full range and one-time migration of prior settings.

The WASD prompt appears near the player during onboarding, while interaction prompts are contextual. UI tutorial overlays block the underlying terminal's interaction and hover-sound feedback. These behaviors were polished in response to playtest feedback.

## Validation targets

| Scenario | Expected check |
| --- | --- |
| Missing exterior artwork | Recycler and extraction remain functional |
| Module alignment | Functional zones match artwork |
| Shield impact | Localized flash at correct normal |
| Repeated impacts | Pulse reuse and correct fade |
| Drone approaches station | Protected boundary respected |
| Skip departure | Restore exact launch position |
| Briefing during reveal | Physics remains paused |
| Extraction | Hold and relay transition behave correctly |
| Return to interior | Verify arrival continuity |

## Tradeoffs and improvements

Artwork-driven alignment is efficient but sensitive to replacement texture proportions. Timeline-driven presentation is easy to tune but should be tested at low frame rates and during skip. Shield collision behavior and scene transitions remain important regression targets.

## Evidence

OrbitalDeck.cs, C5StationBoarding.cs, RunSessionController.cs, DroneRoaming.cs and DroneAggro.cs. Diagram is conceptual. See [Testing](TESTING.md) for P4 evidence.

