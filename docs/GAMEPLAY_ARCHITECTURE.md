# Technical Breakdown — Gameplay Architecture

[Project overview](../README.md)

## Design goals

SCRAPACE combines continuous physics, discrete cargo topology changes, autonomous hazards and persistent campaign transactions. The architecture separates transient simulation from durable progress and presentation so that a flight can be restarted without accidentally applying its rewards twice.

## System map

```mermaid
flowchart TD
 Boot[AppBootstrap] --> Menu[MainMenu / C5]
 Menu --> Run[RunSessionController]
 Profile[SectorProfile / RunLayoutSeed / PatrolRoster] --> Run
 Input[GameInputReader] --> Ship[Ship and gravity tools]
 Ship --> Cargo[ScrapCluster]
 Cargo --> Recycler[RecyclerDepositZone]
 Recycler --> Run
 Run --> Fleet[Patrol fleet]
 Fleet --> Ship
 Run --> Store[CampaignProgressStore]
 Store --> Rules[CampaignEconomy]
 Store --> Files[SaveSlotFiles]
 Store --> Menu
 Store --> Loadout[UpgradeLoadout]
 Loadout --> Ship
 Run --> UI[HUD and report]
```

This is a conceptual dependency map, not a generated class diagram.

## Layer responsibilities

| Layer | Representative components | Responsibility |
| --- | --- | --- |
| Core | AppBootstrap, GameInputReader | Startup and input |
| Economy | CampaignEconomy, RunEconomy, SectorProfile | Rules, arithmetic and configuration |
| Simulation | RunSessionController, ScrapCluster, gravity controllers | Flight state and physics |
| Hazards | DroneRoaming, PatrolResponse, DroneAggro | Navigation and coordinated pressure |
| Persistence | CampaignProgressStore, SaveSlotFiles | Slot selection and durable commits |
| Presentation | OrbitalDeck, C5StationBoarding, HUD rules | Visual feedback and transitions |

## Scene lifecycle

AppBootstrap prevents duplicate instances and survives scene changes using DontDestroyOnLoad. It asynchronously loads MainMenu from Bootstrap, or Gameplay when the testing option is selected. A standalone Windows preview entry point initializes an isolated campaign before opening the station.

```mermaid
stateDiagram-v2
 [*] --> Bootstrap
 Bootstrap --> MainMenu
 MainMenu --> C5: Select or create campaign
 C5 --> Gameplay: Launch
 Gameplay --> Report: Finish run
 Report --> C5: Return
 C5 --> MainMenu: Leave campaign
```

The diagram describes the logical player journey; C5 and report are not asserted to be separate Unity scenes.

## Time and simulation boundaries

Update handles input edges and presentation. FixedUpdate applies continuous forces and consumes queued repel pulses. Cargo merge and cut operations are coordinated by the cluster simulation. PatrolResponse guards its fleet processing by physics timestamp.

Briefing and departure can freeze simulation. RevealFlight uses unscaled time to complete its presentation while restoring the exact launch position before physics resumes.

## Data ownership

| Data | Owner | Lifetime |
| --- | --- | --- |
| Input edges | GameInputReader | Frame |
| Queued repel | GravityRepelController | Until executed or cancelled |
| Fragment topology | ScrapCluster | Flight |
| Delivered and destroyed totals | RunSessionController | Flight |
| Training action credits | TrainingFlight | Training launch |
| Wallet, reserve, upgrades | CampaignProgress | Save slot |
| Slot metadata and backup | SaveSlotFiles | Disk |

## Settlement boundary

The run reports base value, bonus, destruction and telemetry to the campaign store. The store clones progress, applies economy rules, validates the candidate and commits JSON before publishing the new live state. Separate CSV telemetry follows successful persistence.

This prevents a failed write from being treated as a successful in-memory purchase or payout. It does not imply distributed transaction guarantees or protection from arbitrary external file edits.

## Event and presentation integration

ScrapCluster exposes merge, split and destruction events. GravityRepelController publishes an executed shot snapshot for downstream consumers. TrainingFlight latches qualifying actions instead of relying solely on the currently displayed lesson.

These interfaces reduce the need for presentation to infer success from raw input.

## Design tradeoffs

MonoBehaviour composition fits Unity scene integration, while pure economy helpers support EditMode tests. Static campaign storage simplifies access across scenes but requires explicit isolation in tests. Fixed query buffers reduce repeated allocations but introduce saturation limits. Local drone steering avoids a global navigation graph but requires dense-obstacle testing.

## Further reading

- [Gravity tools](GRAVITY_SYSTEM.md)
- [Cargo topology](SCRAP_CLUSTER_SYSTEM.md)
- [Drone AI](DRONE_AI.md)
- [Contract economy](CONTRACT_SYSTEM.md)
- [Ship progression](SHIP_UPGRADE_SYSTEM.md)
- [Persistence](SAVE_LOAD_SYSTEM.md)
- [Station](STATION_SYSTEM.md)
- [Tutorial](TUTORIAL_SYSTEM.md)
- [Testing](TESTING.md)

## Evidence and scope

The architecture is based on the inspected implementation, supplemented with P4 seeded layout, roster, tutorial and release QA updates. The diagram is not a full dependency graph; the implementation is private.
