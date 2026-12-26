# SCRAPACE

**Physics-based sci-fi salvage roguelite · Unity 6 / C# / URP 2D**

[![Watch the SCRAPACE official gameplay trailer on YouTube](media/trailer-thumbnail.jpg)](https://youtu.be/SwpTHT5MOjY)

[**Download the free Windows demo on itch.io**](https://lnduongg.itch.io/scrapace) · [Watch the gameplay trailer](https://youtu.be/SwpTHT5MOjY)

[Gameplay evidence](#gameplay-evidence) · [Technical documentation](#technical-documentation) · [Case study](https://lnduongg.github.io/scrapace.html) · [Developer portfolio](https://lnduongg.github.io/)

## Project overview

A solo Unity project by Luyen Ngoc Duong (KOUGA), developed with an AI-assisted workflow. The player pilots GS-04, an industrial salvage tug based at orbital station C5. Gravity tools pull and repel drifting debris, join it into cargo clusters, and split oversized assemblies. Recovered scrap funds contract quotas, ship upgrades and repairs. Between flights, the player can walk around C5, interact with its crew and discover optional signals.

**Milestone:** Portfolio Demo v1.0.0 — Windows x64, finalized and tagged in the private source repository. On December 26, 2026, all 298 automated tests, both Windows builds, source integrity checks and Mono2x package validation passed. The extracted demo was manually tested successfully. This is a portfolio milestone, not a commercial release or a downloadable source repository.

## At a glance

| Area | Implementation |
| --- | --- |
| Role | Solo developer; gameplay systems, design, integration and QA |
| Engine | Unity 6000.3.27f1, URP 2D |
| Core simulation | Rigidbody2D, compound colliders, force and impulse queries |
| Content | Six sector profiles, ten patrol roles, four upgrade paths |
| Persistence | 20 local campaign slots with validation and backup recovery |
| Testing | 279 EditMode + 19 PlayMode passes on the P4 QA run |
| Platform | Windows x64 / keyboard and mouse |

## Gameplay loop

```mermaid
flowchart LR
 A[Prepare at C5] --> B[Launch]
 B --> C[Gather and merge scrap]
 C --> D[Recycle]
 D --> E[Extract and settle haul]
 E --> F[Repair / upgrade / fund quota]
 F --> A
```

## Gameplay evidence

Short looping excerpts and still frames from the official **Portfolio Demo v1.0.0** trailer. They illustrate visible gameplay; the linked technical documents explain the implementation and constraints. Some excerpts retain the original trailer captions.

<table>
<tr>
<td width="50%"><img src="media/gameplay/gravity-pull.gif" width="480" alt="GS-04 uses gravity pull to attract debris"><br><strong>Gravity pull</strong> — gather drifting scrap with continuous forces. <a href="docs/GRAVITY_SYSTEM.md">Implementation</a></td>
<td width="50%"><img src="media/gameplay/cluster-split.gif" width="480" alt="Tutorial showing the cluster split mechanic"><br><strong>Cluster split</strong> — split a physical cargo assembly. <a href="docs/SCRAP_CLUSTER_SYSTEM.md">Implementation</a></td>
</tr>
<tr>
<td width="50%"><img src="media/gameplay/scrap-recycling.gif" width="480" alt="Ship feeds scrap into the recycler"><br><strong>Recycler</strong> — turn collected scrap into recovery value. <a href="docs/CONTRACT_SYSTEM.md">Implementation</a></td>
<td width="50%"><img src="media/gameplay/drone-threat.webp" width="480" alt="Hostile patrol drone near the player ship"><br><strong>Patrol encounter</strong> — autonomous hazards create pressure on a salvage run. <a href="docs/DRONE_AI.md">Implementation</a></td>
</tr>
<tr>
<td width="50%"><img src="media/gameplay/workshop-upgrade.webp" width="480" alt="Workshop shows a level-one gravity pull upgrade"><br><strong>Workshop</strong> — spend recovered scrap on persistent ship upgrades. <a href="docs/SHIP_UPGRADE_SYSTEM.md">Implementation</a></td>
<td width="50%"><img src="media/gameplay/station-interior.webp" width="480" alt="C5 workshop and crew quarters connected by a corridor"><br><strong>C5 interior</strong> — interact with crew between flights. <a href="docs/STATION_SYSTEM.md">Implementation</a></td>
</tr>
</table>

[Watch the full trailer](https://youtu.be/SwpTHT5MOjY) or [view the case study with higher-quality MP4 clips](https://lnduongg.github.io/scrapace.html#gameplay).

## Engineering decisions

| Challenge | Approach | Why it matters |
| --- | --- | --- |
| Compound cargo receives duplicate forces | Reuse query buffers and deduplicate rigid bodies; separate continuous force from queued impulses | Consistent manipulation across multi-collider clusters |
| Cargo topology changes during flight | Preserve fragment geometry, mass and base value; reject invalid splits and enforce connectivity | Maintain meaningful physics and economic conservation |
| Repetitive procedural layouts | Derive seeds by campaign / contract / run / retry, split random streams, plan safe wreck spacing and rotate gate sectors | More distinct runs without losing reproducibility |
| Patrol pressure and repeated repel | Local avoidance, limited pursuit groups, recent-hit resistance and stun | Enemies remain readable and can be escaped |
| Randomized loot must fund quotas | Exact-budget tiered generation and separate protected reserves | Balance remains testable across randomized maps |
| Save failure during purchases or settlement | Validate a candidate state; publish persistent data before replacing live state | Avoid false success and duplicate rewards |
| Tutorial actions arrive out of order | Bank qualifying events with minimum reading time; teach evasion, repel and stun explicitly | Reduce onboarding deadlocks |
| UI and texture overhead | Repaint-only read-only UI, reused styles and enabled-body registry, lazy title construction, procedural texture ownership | Reduce avoidable repeated work without changing game feel |

## Architecture

```mermaid
flowchart TD
 I[Input] --> P[Ship / gravity controllers]
 P --> C[Cargo topology and Physics2D]
 S[Sector profile / seeded layout] --> R[Run session]
 S --> A[Patrol fleet]
 A --> P
 C --> R
 R --> E[Campaign economy]
 E --> F[Save store and backup]
 F --> H[C5 / workshop / contract UI]
 H --> P
 R --> U[HUD / salvage report]
```

Conceptual ownership diagram; implementation remains private.

## Technical documentation

| Document | Focus |
| --- | --- |
| [Gameplay architecture](docs/GAMEPLAY_ARCHITECTURE.md) | Ownership, lifecycle and timing |
| [Gravity tools](docs/GRAVITY_SYSTEM.md) | Force, impulse and compound queries |
| [Cargo clusters](docs/SCRAP_CLUSTER_SYSTEM.md) | Merge, shear, connectivity and recycler checks |
| [Patrol AI](docs/DRONE_AI.md) | Roaming, aggression, stun, resistance and group selection |
| [Contracts and sectors](docs/CONTRACT_SYSTEM.md) | Exact budgets, quotas, seeded placement and settlement |
| [Ship upgrades](docs/SHIP_UPGRADE_SYSTEM.md) | Loadout, repair and economy |
| [Save/load](docs/SAVE_LOAD_SYSTEM.md) | Slot isolation, transactions and recovery |
| [C5 station](docs/STATION_SYSTEM.md) | Hub, transitions, shield and local audio |
| [Guided onboarding](docs/TUTORIAL_SYSTEM.md) | Lesson state, early-action credit and defense training |
| [Testing and QA](docs/TESTING.md) | Latest executed test and build evidence |
| [Performance and release engineering](docs/PERFORMANCE_RELEASE.md) | Measured profiling, optimizations, distribution gate |

## Verification and performance

| QA, December 26, 2026 | Result |
| --- | --- |
| EditMode | 279 passed / 279 |
| PlayMode | 19 passed / 19 |
| Windows Development / Release | Both succeeded |
| Earlier P4 Release build report total | ~276 MiB (not ZIP size) |
| Final package | Passed; extracted demo manually tested |

Earlier P2 Development capture: 1920 × 1080, i5-11400H, RTX 3050 Laptop GPU, D3D12, vSync enabled. Weighted average across recorded flight windows was 138.8 FPS in the opening sector and 137.5 FPS in the sixth sector. Several isolated long frames occurred; no matched pre-optimization baseline or universal hardware guarantee is claimed. See [performance notes](docs/PERFORMANCE_RELEASE.md).

## Reflection and next steps

The portfolio milestone demonstrates a complete salvage loop, physics-heavy systems, progression, C5 exploration and a repeatable QA workflow. Sector layouts vary, but obstacle artwork and mechanics are still shared. The potential commercial direction is deeper investigation, hidden objectives and more distinctive environments; those are future scope, not demo features.

## Repository scope

This is a public technical showcase. Production code, source art, internal logs and player data remain in the private project. The featured media are genuine excerpts from the Portfolio Demo trailer. Older development captures remain in the media folder for historical context. The [playable Windows build](https://lnduongg.itch.io/scrapace) is hosted on itch.io. Conceptual diagrams and code-like descriptions are explanatory, not source dumps.

**Luyen Ngoc Duong — Unity Developer** · [Portfolio](https://lnduongg.github.io/) · [GitHub](https://github.com/lnduongg) · [Email](mailto:lnd270403@gmail.com)

