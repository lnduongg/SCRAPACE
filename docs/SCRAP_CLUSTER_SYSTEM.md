# Technical Breakdown — Dynamic Scrap Clusters

[Project overview](../README.md)

## Gameplay evidence

![A tutorial excerpt demonstrates the visible split mechanic. The implementation below explains topology and conservation rules; these cannot be established from a clip alone.](../media/gameplay/cluster-split.gif)

*Official Portfolio Demo trailer excerpt. A tutorial excerpt demonstrates the visible split mechanic. The implementation below explains topology and conservation rules; these cannot be established from a clip alone.*

## Problem

Cargo must merge into larger physical assemblies while preserving fragment identity, value and mass. The player must also split cargo without destroying individual pieces. Recycler detection must work even when a large cluster's center lies outside the intake.

## Design

ScrapCluster owns a list of fragment records. Each retains a visual transform, collider, base value and mass. Fragment metadata also tracks player handling and reclamation. The cluster exposes aggregate value, mass and fragment count.

| Responsibility | Implementation |
| --- | --- |
| Fragment geometry | Fragment.Support, collider and visual references |
| Merge candidates | QueueMerge, CanAbsorb |
| Alignment | TrySnapIncomingCluster, GetClosestSurfaceGap |
| Partition | TryBuildCutGroups, IsGroupConnected |
| Separation | SeparateGroups, CreateSeparatedCluster |
| Recycler | HasFragmentOverlapping, TryConsumeForRecycling |

```mermaid
flowchart TD
 A[Collision] --> B[Queue merge candidate]
 B --> C[Physics step]
 C --> D[Eligibility and alignment]
 D --> E[Merge fragment records]
 E --> F[Compound cargo]
 F --> G[Shear or impact]
 G --> H[Partition and connectivity]
 H --> I[Separated cargo bodies]
 F --> J[Recycler overlap]
 I --> J
```

## Merge and alignment

Collision callbacks queue candidates rather than immediately rebuilding every contact. Merge processing is coordinated in FixedUpdate. Snap distance, overlap and connectivity tolerances are configurable. Surface-gap calculations support alignment of incoming clusters instead of relying only on object centers.

This matters because the visible shapes and collision geometry must remain coherent when more than two pieces are joined.

## Directional shear

GravityShearController selects nearby recyclable clusters with at least two fragments. It deduplicates candidates and compares distance to fragment bounds. The cut line passes through the cursor parallel to ship forward; its partition normal is perpendicular.

The controller previews CanBisect before queuing a cut. Feedback and cut effects are issued from the resolution callback, not merely from the input event. Cutting is disabled during pull or repel.

```mermaid
flowchart TD
 A[Aim and press F] --> B[Select nearby cluster]
 B --> C{Valid partition?}
 C -->|No| D[Invalid cut feedback]
 C -->|Yes| E[Queue cut]
 E --> F[Resolve in cluster]
 F --> G{Success?}
 G -->|No| D
 G -->|Yes| H[Split feedback and effects]
```

## Geometry and connectivity

Fragment.Support calculates the furthest extent along a world-space axis. Circular shapes use transformed center and radius; polygon shapes use transformed vertices. This supports separation calculations that account for actual fragment extent rather than only center positions.

Connectivity helpers identify connected groups after removal or bond cutting. The implementation includes separation clearance, rejoin gap and remerge delay to avoid immediately undoing a split.

## Recycler and transport

HasFragmentOverlapping first checks bounds, then collider distance. This allows an actual fragment entering the recycler to qualify even when the aggregate center is outside. Carried cargo and merged-away objects are excluded from recycling.

Reclaimer transport temporarily disables simulation and restores it when cargo is returned. Fragment-level destruction and recycling expose value information to run accounting.

## Invariants to verify

- Each surviving fragment belongs to one active cluster.
- Merge and shear conserve total base value and mass, within floating-point tolerance for mass.
- A successful split creates distinct, connected cargo groups.
- Invalid cuts do not mutate cargo.
- A consumed or carried cluster cannot be recycled twice.

## Regression matrix

| Scenario | Expected check |
| --- | --- |
| Three or more pieces merge | No visible disconnected gap |
| Repeated merge and cut | Value and fragment conservation |
| Cut near edge | Invalid partition rejected |
| Cut during gravity use | No shear |
| Wall impact | Detached cargo remains coherent |
| Partial recycler overlap | Shape-based acceptance |
| Reclaimer transport | No duplicate deposit |

## Tradeoffs

Compound cargo preserves individual geometry but increases collider and connectivity work as assemblies grow. Shape-based recycler checks are more precise than center checks but require additional narrow-phase queries. Large-cluster stress testing and profiler captures are needed before claiming scalability.

## Evidence

Source: ScrapCluster.cs, GravityShearController.cs. The diagram is conceptual; the regression matrix is a proposed verification plan, not a passing test report.

For the Portfolio Demo v1.0.0 candidate's executed aggregate QA and known limits, see [Testing](TESTING.md). The technical examples above describe implementation decisions and regression targets, not individual pass claims.

