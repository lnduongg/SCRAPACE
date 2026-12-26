# Technical Breakdown — Ship Progression & Hull Economy

[Project overview](../README.md)

## Gameplay evidence

![The Workshop shows Gravity Pull upgraded to level one. Persistence and purchase validation are described below.](../media/gameplay/workshop-upgrade.webp)

*Official Portfolio Demo trailer excerpt. The Workshop shows Gravity Pull upgraded to level one. Persistence and purchase validation are described below.*

## Problem

Ship upgrades must create meaningful progression while competing with the contract quota for resources. Reloading a save or reapplying a loadout must not compound multipliers accidentally.

## Design

CampaignProgress stores four independent levels: Pull, Repel, Engine and Hull. CampaignEconomy owns pricing and effects; UpgradeLoadout bridges persistent state to Unity controllers.

```mermaid
flowchart TD
 A[Workshop purchase] --> B[Clone campaign]
 B --> C{Level and wallet valid?}
 C -->|No| D[Reject]
 C -->|Yes| E[Deduct cost and increment level]
 E --> F[Save transaction]
 F --> G[Persistent loadout]
 G --> H[Apply controller multipliers]
 G --> I[Hull state]
```

## Progression table

| Module | L1 cost | L2 cost | L3 cost | Effect per level |
| --- | ---: | ---: | ---: | --- |
| Pull | 120 | 360 | 600 | +15% pull multiplier |
| Repel | 160 | 480 | 800 | +15% maximum impulse multiplier |
| Engine | 120 | 360 | 600 | +10% engine multiplier |
| Hull | 240 | 720 | 1200 | +25 maximum HP |

All modules cap at level 3. Costs follow base price multiplied by 1, 3 and 5. The full set costs 5760 scrap. These are source configuration values.

## Runtime application

UpgradeLoadout.ApplyToShip retrieves GravityPullController, GravityRepelController and PlayerShipController and applies the corresponding CampaignEconomy multiplier when each component exists.

Pull and Repel derive upgraded strength from the original configured value. Repel modifies maximum impulse, not its minimum impulse. This distinction preserves low-charge behavior.

| Level | Pull / Repel multiplier | Engine multiplier | Maximum hull |
| --- | ---: | ---: | ---: |
| 0 | 1.00 | 1.00 | 100 |
| 1 | 1.15 | 1.10 | 125 |
| 2 | 1.30 | 1.20 | 150 |
| 3 | 1.45 | 1.30 | 175 |

Hull is maintained separately from the three controller multipliers.

## Purchase transaction

TryBuyUpgrade rejects capped levels and insufficient inventory. It deducts the cost and increments the selected level. A hull purchase also adds 25 current HP, preserving the previous absolute damage deficit.

CampaignProgressStore applies the operation to a clone and commits the candidate before publishing it. This prevents a failed save from leaving a purchase applied only in memory.

## Repairs and emergency recovery

RepairCost uses ceiling division of missing HP by two. TryRepairHull spends the smaller of available inventory and full repair cost, allowing partial repairs. HP is capped at maximum.

For example, 17 missing HP requires nine scrap for a full repair; spending five restores ten HP.

TryEmergencyPatch accepts a zero-HP ship and restores up to 25 HP without creating debt. The destroyed run still consumes its contract opportunity. The method itself checks hull state, not wallet balance.

## Economic tradeoff

Upgrades and repairs consume spendable inventory, while reserved quota is separate. WouldLoseFinalPayment detects spending that would remove final-run quota coverage; the purchase rule itself is not a universal quota guard. UI and transaction integration should be verified for that edge case.

## Validation targets

| Scenario | Expected check |
| --- | --- |
| Insufficient inventory | No purchase |
| Level 3 purchase | Reject |
| Save failure | Live state unchanged |
| Apply loadout twice | No cumulative strength inflation |
| Hull upgrade while damaged | Maximum and current HP increase by 25 |
| Partial repair | Spend only available scrap |
| Odd missing HP | Round cost upward, cap HP |
| Zero HP | Emergency recovery |
| Final quota coverage | Verify spending warning and submission behavior |

## Improvement opportunities

Balance should be evaluated against sector income and repair costs. Controller effects and visual module selection should be tested together for every level. This document covers economic and controller integration; detailed artwork assembly and runtime visual verification remain separate.

## Evidence

CampaignEconomy.cs (UpgradeCost, TryBuyUpgrade, MaxHull, RepairCost, TryRepairHull, TryEmergencyPatch), UpgradeLoadout.cs, CampaignProgressStore.cs and gravity controller multiplier methods. No runtime test pass is claimed.

For the Portfolio Demo v1.0.0 candidate's executed aggregate QA and known limits, see [Testing](TESTING.md). The technical examples above describe implementation decisions and regression targets, not individual pass claims.

