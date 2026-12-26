# Technical Breakdown — Guided First Flight

[Project overview](../README.md)

## Gameplay evidence

![The cluster-split training step in the portfolio demo.](../media/gameplay/cluster-split.gif)

*Official Portfolio Demo trailer excerpt. The cluster-split training step in the portfolio demo.*

## Problem

A physics sandbox needs onboarding that teaches mechanics in context. Players can perform actions before the corresponding instruction appears; the tutorial must recognize that progress without skipping explanations or trapping the player.

## Architecture

| Component | Responsibility |
| --- | --- |
| TrainingFlight | Dedicated training lesson state and credited actions |
| FirstRunTutorialFlow | Separate first-run guide state machine |
| RunSessionController | Training session and briefing integration |
| CampaignProgressStore | Persistent first-shift and deck transitions |

TrainingFlight is ephemeral per launch. Its source explicitly separates lesson state from the persistent Board-to-Off campaign transition.

## Dedicated training sequence

```mermaid
flowchart TD
 A[Thrust] --> B[Aim]
 B --> C[Pull]
 C --> D[04A Join]
 D --> E[04B Grow]
 E --> F[04C Deliver cluster]
 F --> G[Pulse]
 G --> H[Cut]
 H --> I[Recycle]
 I --> J[Radar / defense training]
 J --> K[Identify / evade / repel / stun / disengage]
 K --> L[Extract]
```

| Lesson | Credit condition |
| --- | --- |
| Thrust | Movement observed |
| Aim | Turning observed |
| Pull | Contact observed |
| Join | Largest cluster at least two pieces |
| Grow | Largest cluster at least four pieces |
| Deliver cluster | Qualifying deposit of at least four pieces |
| Pulse | Released charge at least 50% |
| Cut | Successful cut reported |
| Recycle | Qualifying delivered-piece count |
| Defense 08A–08E | Observe target pursuit, evade contact, land repel, observe stun and disengage to safety |
| Extract | Session-level extraction integration |

## Early-action handling

TrainingFlight.Observe accumulates movement, aim, contact and charge flags. Join records the maximum observed cluster size; Cut latches a successful cut. Deposit preserves the first qualifying receipt and also credits cluster size.

Conceptual logic:

```text
remember qualifying actions
advance lesson age
if current lesson is credited and reading time elapsed:
    advance one lesson
    reset lesson age
```

The state machine advances one lesson per observation rather than jumping directly to the furthest credited action. Most lessons require 2.5 seconds of reading time; Grow requires four seconds. DeliverCluster also requires a 2.5-second receipt interval.

This separates learning presentation from physical action timing.

## Cluster lesson design

The three-stage 04A/04B/04C sequence introduces joining, growing to four pieces and delivering a qualifying cluster. The receipt stores piece count, base value and bonus, supporting an explanation of the reward for larger cargo.

Recycle can reuse the qualifying deposit credit. This is an intentional consequence of the inspected state logic, not evidence of a second mandatory deposit.

## Radar and drone-defense training (P4)

DefenseTraining has five event-driven steps: Identify, Evade, Repel, Stun and Disengage. The state accepts events from the actual training drone instead of treating an input press as success. Pursuit must be identified before evasion is credited; a repel hit or a stun credits the repel action, and a stun must actually be applied to credit stun. The final safe-state check unlocks extraction. Each step requires 2.5 seconds of reading time; early events are latched. This addresses playtest feedback that approaching a drone and avoiding a triangular hazard were not self-explanatory.

The original geometric Guide and Navigate helpers still exist for clearance/path logic and regression coverage; they are not the complete current defense-training flow.

## Separate first-run guide

FirstRunTutorialFlow has a different sequence: Move, Pull, Deliver, BuildCluster, CutCluster, Repel and Extract. Its enum ordinals are persisted per slot and do not define lesson order. Resume validates the saved step and resets transient flags.

Merge and cut events can latch credit before the corresponding lesson. Extraction completes this guide only when its Extract step is active.

The two state machines must not be conflated when diagnosing tutorial progress.

## Persistence and pause

CampaignProgressStore resets per-slot tutorial preferences when a slot is reused. First-shift and deck lesson transitions are saved through campaign transactions. Preview mode isolates its files and avoids production tutorial preferences.

RunSessionController.SetBriefing pauses physics while a briefing is open. Departure reveal uses unscaled time and restores simulation according to briefing and pause state.

## Validation targets

| Scenario | Expected check |
| --- | --- |
| Normal new-game flow | Lessons appear in intended order |
| Merge four pieces early | Join and Grow credit retained |
| Deposit before instruction | First qualifying receipt retained |
| Multiple deposits | Receipt not overwritten |
| Release weak pulse | No charge credit below threshold |
| Invalid cut | No success credit |
| Early successful cut | Credit retained |
| Defense | Exact target pursuit/evasion/repel/stun and safe disengagement credited |
| Reuse deleted slot | Tutorial preferences reset |
| Skip departure | No unintended physics input |
| Extraction and return | Persistent completion and transition verified |

## Tradeoffs and pending QA

Banking actions avoids deadlocks but can reduce the need to repeat a mechanic after its explanation. Reading delays balance responsiveness against comprehension. The owner reported the polished flow satisfactory; P4 PlayMode includes First Shift checkpoint reload, modal overlay and terminal aspect-ratio checks. Final package launch still needs verification.

## Evidence

TrainingFlight.cs, FirstRunTutorialFlow.cs, RunSessionController.cs, CampaignProgressStore.cs and C5StationBoarding.cs. See [Testing](TESTING.md) for executed aggregate results; no per-path manual guarantee is implied.

