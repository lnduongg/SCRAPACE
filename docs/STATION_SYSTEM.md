# Technical Breakdown — C5 Station & Flight Transitions

[Project overview](../README.md)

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

The inspected revision includes extraction relay and fade work. A full interior arrival and docking cinematic is not claimed as complete.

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
| Return to interior | Verify continuity and pending docking work |

## Tradeoffs and improvements

Artwork-driven alignment is efficient but sensitive to replacement texture proportions. Timeline-driven presentation is easy to tune but should be tested at low frame rates and during skip. Arrival continuity and shield collision behavior require further runtime evidence.

## Evidence

OrbitalDeck.cs, C5StationBoarding.cs, RunSessionController.cs, DroneRoaming.cs and DroneAggro.cs. Diagram is conceptual and does not imply completed docking animation.
