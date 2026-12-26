# Technical Breakdown — Autonomous Patrols and Adaptive Response

[Project overview](../README.md)

## Gameplay evidence

![A hostile patrol drone appears near the player ship. The still illustrates an encounter, not every patrol role or repel-resistance/stun rule.](../media/gameplay/drone-threat.webp)

*Official Portfolio Demo trailer excerpt. A hostile patrol drone appears near the player ship. The still illustrates an encounter, not every patrol role or repel-resistance/stun rule.*

## Problem

Patrols must roam a hazardous salvage field, react to player interference and avoid overwhelming the player. Repeated repel pulses should not permanently trivialize enemies. Navigation must respect the protected C5 station.

## Architecture

| Component | Responsibility |
| --- | --- |
| DroneRoaming | Goal selection and local navigation |
| DroneAggro | Independent aggression lifecycle |
| RepelResistance | Per-body recent-hit history |
| PursuitBudget | Shared pursuit admission |
| PatrolResponse | Fleet-level pulse and exposure processing |
| SalvageDrone | Individual drone integration |

## Navigation

DroneRoaming uses a local random generator and a rectangular patrol area inset from field boundaries. Goal candidates are evaluated for clearance, distance and proximity to other units. Initial placement rejects wreck intersections and crowded positions; failure to find a safe point is explicit.

The station is treated as a circular obstacle with extra clearance for drone radius and turning. CrossesShield tests the nearest point on a segment to the station center. Course chooses a tangent-like route when the direct path crosses the protected circle and retains the selected side until direct travel becomes possible.

```mermaid
flowchart TD
 A[Select goal] --> B{Direct route crosses station?}
 B -->|No| C[Direct course]
 B -->|Yes| D[Choose bypass side]
 D --> E[Follow tangent course]
 E --> B
 C --> F[Local obstacle checks]
```

## Aggression state machine

Aggression is orthogonal to the drone's ability mode. A target change must not reset an attack telegraph or bypass an ability cooldown.

```mermaid
stateDiagram-v2
 [*] --> Patrol
 Patrol --> Alert: Provoked
 Alert --> Aggressive: Admitted
 Alert --> Recovery: Denied or safe zone
 Aggressive --> Recovery: Timeout or safe zone
 Recovery --> Patrol: Recovery ends
 Recovery --> Alert: Provoked again
```

A new provoke can extend an existing chase. Alert resolution is coordinated by PatrolResponse, which admits nearer eligible groups first when multiple alerts mature simultaneously.

## Adaptive repel resistance

RepelResistance stores the last three hit timestamps per physical drone. Within a five-second rolling window, the impulse scale decreases across successive hits: 1.0, 0.6, 0.3 and 0.1 in the inspected revision. Steering is permitted at the lower scales.

This is a bounded recent-history mechanism rather than permanent immunity. Swarm members share aggression intent, but each physical body tracks its own resistance.

## Role roster and stun

PatrolRoster chooses from the configured regional pool for each contract/run with a seeded draw. It avoids repeating the immediately preceding role set, and uses three distinct encounters per three-run block. Red Zone selects five to seven distinct roles, then reinforces the group with additional bodies. These are role sets rather than fixed patrol positions. The final training flow explicitly credits repel contact and applied stun as separate events, teaching the player to disengage instead of repeatedly fighting.

## Fleet coordination

PatrolResponse.Step guards against processing the same physics timestamp twice. It observes the executed repel snapshot sequence and checks shot geometry and shielding before applying response.

PursuitBudget admits at most two distinct aggression groups. The budget is rebuilt each physics step, avoiding stale reservations after a unit disappears. A swarm counts as one shared group. Entering station safety clears pursuit and exposure.

## Salvage exposure

PatrolResponse.Listen accumulates exposure according to current pulled fragment load. After sufficient exposure, it searches for an eligible nearby patrol and dispatches it toward a predicted intercept. A quiet interval limits repeated responses. Repel-triggered aggression takes priority.

This connects cargo greed to enemy pressure without requiring every drone to constantly target the player.

## Validation targets

| Scenario | Expected behavior |
| --- | --- |
| Repeated pulses | Resistance increases within window |
| Quiet interval | Resistance history expires |
| Simultaneous alerts | Nearest eligible groups admitted |
| Swarm hit | Shared intent, per-body resistance |
| Safe-zone entry | Pursuit broken |
| Drone despawn | No stale budget reservation |
| Goal across C5 | Bypass route |
| Heavy cargo activity | Increased investigation pressure |

## Tradeoffs and improvements

Local steering avoids a full navigation graph but can struggle in dense moving obstacles. Random roaming is not fully reproducible because navigator seeds use GUID-derived values. A fixed QA seed could improve regression reproduction. Fleet scans and obstacle queries should be profiled at high drone counts.

## Evidence

Source: DroneAggro.cs (RepelResistance, DroneAggro, PursuitBudget, PatrolResponse), DroneRoaming.cs (Zone, CrossesShield, Course, Place, Pick). Role-specific ability details are intentionally not exhaustively described here. For executed suites and historical performance, see [Testing](TESTING.md) and [Performance](PERFORMANCE_RELEASE.md).

