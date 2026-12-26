# Technical Breakdown — Contract Economy & Sector Progression

[Project overview](../README.md)

## Gameplay evidence

![Recovered scrap is delivered to the recycler, feeding the run economy. The clip does not measure exact-budget generation or settlement behavior.](../media/gameplay/scrap-recycling.gif)

*Official Portfolio Demo trailer excerpt. Recovered scrap is delivered to the recycler, feeding the run economy. The clip does not measure exact-budget generation or settlement behavior.*

## Problem

Salvage must support both immediate upgrades and long-term contract obligations. Randomized debris must provide a controlled economic opportunity without silently generating an impossible quota.

## Architecture

| Component | Responsibility |
| --- | --- |
| SectorProfile | Sector configuration, quota, time, cargo mix and patrol pool |
| RunEconomy | Pure target, bonus and spawn calculations |
| RunSessionController | Runtime counters and finish reasons |
| CampaignEconomy | Wallet, reserve, settlement and retry rules |
| CampaignProgressStore | Persistent transaction boundary |

```mermaid
flowchart TD
 A[Sector profile] --> B[Generate cargo budget]
 B --> C[Timed salvage run]
 C --> D[Recycler base and bonus]
 D --> E[Run settlement]
 E --> F[Spendable inventory]
 F --> G[Repairs and upgrades]
 F --> H[Explicit reserve transfer]
 H --> I[Contract submission]
 I --> A
```

## Sector configuration

The current save-version-4 profile defines five runs per contract and a spawn budget of 125% of the per-run target.

| First contract | Sector | KPI | Seconds per run | Pieces | Patrol pool |
| --- | --- | ---: | ---: | ---: | --- |
| 1 | Orbital Junction | 1000 | 240 | 70 | ABC |
| 3 | Magnetic Graveyard | 1200 | 270 | 82 | CDE |
| 5 | Industrial Ruins | 1400 | 300 | 94 | BFG |
| 7 | Restricted Sector | 1500 | 315 | 102 | ABHI |
| 9 | Salvage Warzone | 1600 | 330 | 112 | DFGIJ |
| 11 | Red Zone | 1800 | 360 | 126 | ABCDEFGHIJ |

These are inspected configuration values, not final balance promises. Width and height scale by the square root of three, tripling area relative to the base dimensions. The last profile covers subsequent contracts.

## Exact cargo generation

RunTarget uses ceiling division of KPI by maximum runs. MinimumSpawnBudget rounds upward. For example, the first current contract has target 200 and budget 250.

SectorProfile.BuildPlan assigns four value tiers (1, 2–3, 4–6 and 8–12), validates the minimum and maximum possible totals, then shuffles and samples within bounds that preserve a feasible remainder.

Conceptual algorithm:

```text
allocate tier counts
validate total minimum <= budget <= total maximum
for each shuffled tier:
    remove its bounds from remaining bounds
    choose value within tier and feasible remaining budget
    subtract value from remaining budget
```

RunEconomy also provides a general denomination-based BuildExactSpawnPlan using dynamic programming. It builds a reachable-amount table and chooses only denominations leaving a reachable remainder. This helper is distinct from the sector-specific tier algorithm. Its reachability cost is O(budget × denomination count) time and O(budget) space, excluding the generated plan.

## Reproducible variation (P4)

RunLayoutSeed.ForRun combines campaign seed, contract, run and failed-contract count. Its low three bits encode one of eight gate sectors. Advancing the run increments the sector by three modulo eight, so five consecutive runs in one contract do not reuse a gate sector. Independent streams isolate wreck, patrol, scrap and art random choices.

WreckLayout plans before scene creation. It reserves the station safety radius, edge margin and conservative circular envelopes of rotating obstacles, rejects insufficient inter-object spacing, and limits its placement search/retries. Invalid or unsatisfiable layouts fail explicitly rather than silently placing an obstacle in the shield. PatrolRoster draws regional role sets without consecutive repeats and avoids the older set within each block of three runs; Red Zone uses five to seven distinct roles, with reinforcement according to the profile.

This varies positions and patrol composition. It does **not** imply six entirely unique environment art sets or mechanics.

## Reward calculation

ClusterBonusPercent adds five percentage points per extra fragment, capped by configuration. ClusterBonus rounds the resulting reward away from zero at midpoint. A four-fragment cluster therefore earns 15% before the cap.

The run tracks base delivered, bonus delivered, destroyed base and deposit count separately. Environmental loss is limited by a ten-percent budget check in RunSessionController.

## Wallet and protected reserve

Run payouts enter inventory rather than automatically funding the contract. The pilot explicitly transfers scrap to reserve. Reserve transfers cannot exceed available inventory or the outstanding quota.

Shortfall calculates the remaining KPI after reserve, inventory and optionally projected haul. Wallet coverage alone does not end a flight or force early submission.

```mermaid
stateDiagram-v2
 [*] --> Active
 Active --> ReadyToSettle: Reserve covers KPI
 Active --> ReadyToSettle: Final run and sufficient total funds
 Active --> Failed: Final run and insufficient funds
 ReadyToSettle --> Active: Submit and advance contract
 Failed --> Active: Retry same contract
```

Submission pays the outstanding invoice, clears reserve and run count, and advances contract number. Retry clears reserve and run count but does not unlock a new contract.

## Recovery fee and accounting

Missed extraction charges up to 20 scrap, calculated as integer division of the current haul by ten. The fee cannot charge old inventory or protected quota. RecordRun validates inputs and uses checked arithmetic for key totals.

Example: a haul of 230 incurs a fee of 20 if extraction is missed, leaving 210 for inventory. A successful extraction incurs no recovery fee.

## Compatibility

SectorProfile.ForProgress selects legacy, phase-one or current balance according to save version and legacyQuota. CampaignEconomy preserves an already played or funded contract under its original balance, switching to current balance at an appropriate contract boundary.

## Validation targets

| Scenario | Expected check |
| --- | --- |
| Each sector and many seeds | Exact piece count and budget |
| Impossible denomination budget | Explicit rejection |
| Cluster bonus cap | No reward above configured percentage |
| Wallet covers quota before final run | Flight remains available unless reserve is funded |
| Final run shortfall | Failed status |
| Submit | Advance once and deduct invoice |
| Retry | Same contract number |
| Missed extraction | Fee only from current haul |
| Legacy contract | Preserve signed quota |

## Tradeoffs

Exact spawn value guarantees opportunity, not successful collection. Random placement, enemy pressure and player skill still affect outcomes. Economic rules are separated from Unity components for testability; tuning still requires playtest data.

## Evidence

SectorProfile.cs, RunEconomy.cs, CampaignEconomy.cs, RunSessionController.cs and CampaignProgressStore.cs. The configuration and seed/placement rules are from the P4 implementation; see [Testing](TESTING.md) for aggregate executed results.

