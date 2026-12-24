# SCRAPACE

**Physics-based sci-fi salvage roguelite | Unity 6 · C# · 2D Physics**

Solo game development project by Luyen Ngoc Duong.

[Portfolio](https://lnduongg.github.io/) · [GitHub profile](https://github.com/lnduongg) · [Technical documentation](#technical-documentation)

## Overview

SCRAPACE puts the player in control of an industrial salvage tug. Manipulate drifting debris using gravity tools, assemble valuable cargo clusters, deliver them to a recycler and return through an extraction relay. Between flights, manage ship upgrades, repairs and contract obligations.

The project is in development. This repository is a public technical showcase, not the production source repository or a released game download.

## Gameplay loop

```mermaid
flowchart LR
 A[Prepare at C5] --> B[Launch]
 B --> C[Collect and merge scrap]
 C --> D[Recycle]
 D --> E[Extract]
 E --> F[Settle haul]
 F --> G[Upgrade or fund quota]
 G --> A
```

| Mechanic | Description |
| --- | --- |
| Gravity Pull | Continuous attraction with bounded mass compensation |
| Gravity Repel | Charged directional impulse |
| Shear | Split cargo into whole-fragment groups |
| Cluster bonus | Larger deliveries earn additional value |
| Patrols | Roaming hazards with adaptive response |
| Contract | Limited flights, quota and resource allocation |
| C5 station | Preparation, departure and extraction hub |

## My contributions

As the solo developer, I work across gameplay programming, system design, physics integration, enemy behavior, campaign persistence, UI integration and development testing.

## Technical highlights

### Physics-driven cargo manipulation

Continuous force and queued impulses are separated by physics timing. Reusable collider buffers and rigidbody deduplication prevent compound cargo from receiving multiple force applications per query.

### Dynamic cluster topology

Cargo preserves individual fragment geometry, mass and value while merging into larger assemblies. Directional shear, connectivity checks and shape-based recycler overlap support physical cargo handling.

### Autonomous patrol AI

Local navigation, station avoidance, a separate aggression state machine, rolling repel resistance and a shared pursuit budget coordinate enemy pressure.

### Exact-budget economy

Sector-specific generation preserves cargo count and total value. Pure economy rules separate run rewards, protected quota, inventory and upgrade spending. Legacy contracts retain their original balance across save migration.

### Transactional local persistence

Twenty independent save slots use temporary-file publication, backups and candidate-state validation. The live campaign is updated only after a successful commit.

### Guided onboarding

Training credits early player actions while retaining reading time for each lesson. The cluster tutorial teaches joining, growing and delivering cargo before introducing further tools and navigation.

## Architecture

```mermaid
flowchart TD
 I[Input] --> P[Ship and gravity tools]
 P --> C[Cargo simulation]
 A[Patrol AI] --> P
 C --> R[Run session]
 S[Sector configuration] --> R
 R --> E[Campaign economy]
 E --> F[Save store]
 F --> H[C5 and workshop]
 H --> P
 R --> U[HUD and report]
```

See the [architecture breakdown](docs/GAMEPLAY_ARCHITECTURE.md) for ownership, timing and scene lifecycle.

## Technical documentation

| Document | Focus |
| --- | --- |
| [Gameplay Architecture](docs/GAMEPLAY_ARCHITECTURE.md) | System boundaries and data ownership |
| [Gravity System](docs/GRAVITY_SYSTEM.md) | Force, impulse and physics queries |
| [Scrap Cluster System](docs/SCRAP_CLUSTER_SYSTEM.md) | Merge, cut and connectivity |
| [Drone AI](docs/DRONE_AI.md) | Navigation, aggression and resistance |
| [Contract System](docs/CONTRACT_SYSTEM.md) | Exact budgets, quota and settlement |
| [Ship Upgrade System](docs/SHIP_UPGRADE_SYSTEM.md) | Loadout, pricing and hull economy |
| [Save / Load System](docs/SAVE_LOAD_SYSTEM.md) | Slot isolation, transactions and recovery |
| [Station System](docs/STATION_SYSTEM.md) | C5, shield and flight transitions |
| [Tutorial System](docs/TUTORIAL_SYSTEM.md) | Lesson state and early-action credit |
| [Testing](docs/TESTING.md) | Existing test fixtures and validation plan |

## Technology

| Area | Technology |
| --- | --- |
| Engine | Unity 6 |
| Language | C# |
| Rendering | URP 2D |
| Physics | Rigidbody2D, Collider2D, Physics2D queries |
| Persistence | JSON and local file replacement |
| Testing | NUnit, Unity Test Framework |
| Version control | Git / GitHub |
| Target platform | Windows PC |

## Testing and performance

The private project includes EditMode rule tests and PlayMode integration tests. Source-inspected examples include seeded sector budget checks, save failure recovery, cluster partition conservation and campaign scene loading.

No fresh test pass count or performance benchmark is published here. See [Testing](docs/TESTING.md) for evidence scope and profiling targets.

## Development status

Core salvage mechanics, campaign systems and guided training are implemented in the inspected development revision. Further work includes tutorial polish, arrival and docking continuity, gameplay balancing, profiling and visual evidence capture.

Gameplay screenshots and recordings will be added after capture from the actual game. No release date or Steam availability is claimed.

## Repository scope

This repository contains technical explanations and conceptual diagrams. Production scripts, proprietary assets and player save data remain private.

Documentation baseline: private development revision b68442848a4daacb54587734417e8b57d7fc6ba4.

## Contact

**Luyen Ngoc Duong — Unity Developer**

[Portfolio](https://lnduongg.github.io/) · [GitHub](https://github.com/lnduongg) · [Email](mailto:lnd270403@gmail.com)
