# Technical Breakdown — Testing & Validation

[Project overview](../README.md)

## Strategy

The project uses NUnit EditMode tests for deterministic rules and Unity PlayMode tests for scene integration. Manual gameplay and profiling remain necessary for physics feel, visual continuity and performance.

## Existing test coverage

The following test fixtures appear in the actual P4 test reports. The detailed examples explain selected rules; the aggregate result is recorded below.

| Fixture | Coverage |
| --- | --- |
| SectorProfileTests | Sector dimensions, budgets, seeded plans, legacy quota and retry |
| SaveSlotFilesTests | Slot isolation, capacity, backup, blocked writes and deletion |
| ClusterCutMathTests | Signed-distance partition and conservation |
| BalanceDiagnosticsTests | Required pace, telemetry validation and rounding |
| CampaignEconomyTests / RunEconomyTests | Economy fixtures |
| CargoHandlingMathTests / ShipHullEconomyTests | Cargo and hull rule fixtures |
| FirstRunTutorialFlowTests | First-run guide fixture |
| C5InteriorTests / C5CrewLoopTests / C5CrewTrafficTests | Interior and crew fixtures |
| C5EvidenceTests / RecorderArchiveTests / FieldDispatchTests | Evidence, archive and dispatch fixtures |
| HudPresentationRulesTests / RadioTranscriptTests | Presentation rule fixtures |
| TextureMetadataTests / TitleAnimationMathTests | Asset and animation rule fixtures |
| PlayModeSmokeTest | Scene, campaign and station integration |

## Selected source-verified assertions

### Sector generation

SectorAndRunBudgets is parameterized over six sector profiles. For each profile it checks 100 seeds for the current and legacy plan: 1,200 plan evaluations if the parameterized test runs to completion. Assertions check piece count, exact budget, valid value tiers and risk-piece bounds.

RedZoneQuotaSurvivesFivePayoutsAndReloads serializes and reloads progress after each payout, then checks settlement and the remaining inventory.

### Persistence

SaveSlotFilesTests creates a unique temporary directory per test and removes it during teardown. It checks that slot 20 is independent, a full slot list cannot be overwritten, and successive commits retain the previous primary.

BlockedWriteLeavesBothVersionsIntactAndCanBeRetried creates a directory at the temporary file path to induce a write failure. It asserts both existing versions remain unchanged, removes the obstruction and retries.

### Cargo partition

ClusterCutMathTests covers balanced and unequal partitions, outside cuts, single fragments, invalid numeric inputs and whole-piece assignment at the cut center. SideAssignmentsPreserveWholePieceValuesAndMass verifies summed value and mass for the partition helper, not the full runtime rigidbody reconstruction.

### PlayMode integration

PlayModeSmokeTest resolves gameplay entry points across the Assembly-CSharp boundary via reflection. Setup redirects campaign storage to a temporary directory and saves static state; teardown restores it, resets time scale and removes temporary files.

FirstShiftCheckpointsSurviveSlotReload checks the Asleep, MeetRook, MeetVoss, Board and Off sequence. CampaignMapsLoadAndSave loads Bootstrap, waits for MainMenu, checks station integration and iterates the six sector profiles with varied upgrade levels.

## Validation workflow

```mermaid
flowchart TD
 A[Change gameplay or economy] --> B[EditMode rule tests]
 B --> C[PlayMode integration]
 C --> D[Manual gameplay regression]
 D --> E[Profiler and telemetry capture]
 E --> F[Record evidence and unresolved issues]
```

## Manual regression plan

| Area | Scenario | Evidence to collect |
| --- | --- | --- |
| Gravity | Dense compound cargo, charge cancellation | Video and profiler |
| Cluster | Merge, shear, impact, partial recycler overlap | Before/after values and video |
| Drone | Repeated repel, simultaneous pursuit, safe zone | Continuous gameplay capture |
| Save | Full slots, corrupt primary, retry | Test runner and isolated files |
| Contract | Final-run submission and failed retry | Report and wallet screenshots |
| Upgrade | All four levels, repair and reload | Workshop and gameplay |
| Tutorial | Early actions, reading delays, radar, extraction | Uncut first-flight capture |
| Station | Departure skip, relay fade, return | Transition video |

## Telemetry and profiling

Run settlement records elapsed time, hull damage, deposits, spawned and undelivered base value, and finish reason. The store checks whether spawned base equals delivered plus destroyed plus undelivered base and logs a warning on mismatch. CSV output is separate from the committed campaign state.

Recommended profiler captures: representative flight, dense cargo merge and split, maximum configured patrol pressure, and station transitions. Record Unity version, hardware, resolution, build type, frame time and GC allocation. Compare identical scenarios before and after changes.

## Reproduction template

Record source revision, scene, sector, slot state, input sequence, expected result, actual result, logs and capture. Use isolated saves for destructive tests.

## Executed P4 QA — 2026-12-26

| Gate | Evidence |
| --- | --- |
| EditMode | 279/279 passed; zero failed/skipped |
| PlayMode | 19/19 passed; zero failed/skipped |
| Windows x64 Development | Succeeded; build report total 357,232,357 bytes |
| Windows x64 Release | Succeeded; build report total 289,378,628 bytes |
| Manual gameplay | Owner reported satisfactory |
| Post-build clean source | Initially stopped on empty icon-target YAML whitespace; subsequent QA passed |
| Final package | Passed (QA-25491-23917); Mono2x runtime validated; extracted game manually tested |
| Source milestone | `portfolio-v1.0.0` at `39e895b4a40af285e97c592c762aa7119ae166af` |

The preflight source check passed and both Unity build processes exited successfully. The post-build source check intentionally prevented packaging when Unity reserialized the empty default icon target. A narrowly scoped source-hygiene fix was committed. A subsequent run (QA-23107-9132) again passed all 298 tests and both builds, including the post-build source check. Packaging failed because the script assumed an IL2CPP-only runtime file. The build helper now records the actual configured backend, and packaging checks its corresponding runtime files. Final QA run QA-25491-23917 passed the 279 EditMode and 19 PlayMode tests, both Windows builds, before/after source checks and Mono2x package validation. The owner extracted the candidate ZIP, successfully tested the game, and pushed the portfolio-v1.0.0 source tag.

The 19 PlayMode passes include the active cargo registry lifecycle, campaign map loading, First Shift checkpoint reload, backup recovery, lost active-save transaction blocking, default master-volume migration, modal tutorial/hover behavior, training payout isolation, preview isolation, baked collider without texture reads, seven window aspect-ratio cases, coach-target separation and lazy title construction.

Evidence: owner-supplied NUnit XML and Windows build/footprint reports, run QA-15279-850, Windows Unity 6000.3.27f1 (December 26, 2026). The final verification result and manual smoke test were confirmed by the owner. Raw logs remain private. See [Performance and release engineering](PERFORMANCE_RELEASE.md) for separate earlier profiling evidence.
