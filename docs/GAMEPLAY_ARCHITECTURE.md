# Gameplay architecture

The project separates Unity-facing controllers from calculation-oriented economy and tutorial classes. This is a conceptual system map, not a complete class dependency diagram.

```mermaid
flowchart TD
    I[Input reader] --> S[Ship controller]
    I --> G[Gravity tools]
    G --> C[Scrap clusters]
    G --> D[Drone response]
    C --> R[Recycler]
    R --> U[Run session]
    D --> U
    U --> E[Campaign economy]
    E --> P[Progress store]
    P --> L[Save slots]
    P --> A[Upgrade loadout]
    A --> S
    A --> G
    U --> T[Tutorial and feedback]
```

## Design boundaries

- Physics controllers handle targeting, forces and impulses.
- RunSessionController tracks elapsed time, delivered cargo, hull damage, extraction and finish reasons.
- RunEconomy and CampaignEconomy isolate numerical rules from presentation.
- SaveSlotFiles isolates file operations from campaign semantics.
- Tutorial flow observes gameplay actions and maintains lesson state.

The separation makes numerical rules suitable for isolated EditMode checks without requiring a full flight scene. Runtime integration still requires playtesting.
