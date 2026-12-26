# Technical Breakdown — Campaign Persistence & Save Slots

[Back to project overview](../README.md)

## Problem

A contract-based roguelite must preserve campaign progress across multiple flights. A failed write during settlement must not silently award currency twice, consume a run in memory without saving it, or overwrite another playthrough. Older save formats also need a migration path.

## Design

The persistence system separates campaign data, economic rules, transaction orchestration and file operations.

| Component | Responsibility |
| --- | --- |
| `CampaignProgress` | Serializable campaign state, including quota, inventory, upgrades, hull and tutorial progress |
| `CampaignEconomy` | Economic calculations, save validation and version upgrades |
| `CampaignProgressStore` | Active slot selection, serialization, recovery and transaction coordination |
| `SaveSlotFiles` | Slot paths, file creation, replacement and deletion |
| `SaveSlotInfo` | Read-only summary for the title/load screen |

```mermaid
flowchart TD
    A[Run settlement or upgrade] --> B[Clone campaign state]
    B --> C[Apply economy rules]
    C --> D{Valid state and active slot?}
    D -->|No| X[Reject transaction]
    D -->|Yes| E[Serialize JSON]
    E --> F[Write temporary file]
    F --> G{Publish succeeds?}
    G -->|No| X
    G -->|Yes| H[Replace primary and retain backup]
    H --> I[Publish new in-memory state]
```

## Slot isolation

The file layer supports 20 numbered slots. Each slot has a primary JSON file, a backup, a temporary file and a separate playtest telemetry path. Production files reside under Unity's persistent data directory.

- `FirstEmptySlot` scans the supported slot range in order.
- `Occupied` checks both primary and backup files.
- `TryCreate` rejects occupied slots and empty data.
- `TryDelete` removes only the selected slot's primary, backup and temporary files.
- `DeselectSlot` clears the active slot and cached campaign when leaving a playthrough.

A backup-only slot is not treated as free space. This protects recoverable campaigns from being overwritten by New Game.

## Transaction implementation

`TryRecordRun`, `TryBuyUpgrade` and `TryRepairHull` work on a cloned campaign state. The store validates the proposed state before serializing it with Unity's JsonUtility. Only after `TryCommit` reports success does `SaveTransaction` replace the live campaign reference.

Conceptual pseudocode (not production source):

```text
candidate = clone(current)
apply requested operation to candidate
if candidate is invalid or no slot is selected:
    reject
if writing candidate to selected slot fails:
    reject
current = candidate
```

This ordering reduces the risk of applying a payout or purchase to the live wallet when the disk write fails. Run telemetry fields are included in the same campaign transaction; the separate CSV append follows successful persistence.

## File publication

New saves are written to a temporary file and moved into place without overwrite. Existing primary files are replaced using the temporary file, retaining the previous primary as a backup. If no primary exists, the temporary file is moved into its place.

Writing to a temporary path avoids directly truncating the existing save before serialization output is ready. This is a local file replacement strategy, not a database transaction or a guarantee against every power-loss scenario.

## Loading and recovery

```mermaid
flowchart TD
    A[Select slot] --> B{Primary valid?}
    B -->|Yes| E[Select campaign]
    B -->|No| C{Backup valid?}
    C -->|No| F[Reject selection]
    C -->|Yes| D{Restore primary succeeds?}
    D -->|Yes| E
    D -->|No| F
```

`TryLoadFile` reads JSON, applies migration rules and rejects invalid or incompatible data. `TrySelectSlot` attempts the backup when the primary cannot be loaded. Before accepting a recovered campaign, it restores the primary from the valid backup. This prevents the next replacement from backing up a known-invalid primary over the recoverable copy.

`GetSlotInfo` distinguishes occupied, loadable and backup-recovered slots without selecting a campaign.

## Compatibility and migration

The inspected campaign model declares save version 4. Legacy version-1 hull fields are initialized during loading, then further compatibility handling is delegated to `CampaignEconomy.TryUpgradeSave`.

The old single-save layout is migrated into Slot 1 only when that slot is unoccupied. The original file is retained. A migration marker prevents a deliberately deleted Slot 1 from being recreated from the legacy file on a later launch.

## Tutorial and QA isolation

Creating a new playthrough initializes a patrol seed and resets slot-specific tutorial preferences. Preview mode uses a separate temporary directory and avoids the production tutorial preference path. This reduces the risk of development shortcuts modifying player campaigns.

## Edge cases and validation targets

| Scenario | Expected behavior to verify |
| --- | --- |
| All 20 slots occupied | New Game does not overwrite an existing slot |
| Backup-only slot | Slot remains occupied and can be recovered if valid |
| Invalid primary and valid backup | Restore primary before accepting selection |
| Both copies invalid | Reject selection |
| Write fails during settlement | Do not publish candidate state in memory |
| Deleted slot reused | New campaign and reset tutorial flags |
| Legacy migration repeated | Marker prevents unwanted recreation |
| Preview session | Production save files remain untouched |

These are regression targets derived from implementation, not a claim that every case has passed runtime testing.

## Tradeoffs and improvement opportunities

- JSON is inspectable and convenient for a small local campaign, but is not tamper-resistant.
- Synchronous file operations are straightforward; profile save latency before introducing asynchronous writes.
- A single backup provides limited recovery history.
- File replacement and backup restoration should be tested on supported Windows filesystems, including interrupted writes.
- Deletion spans multiple files and is not itself an atomic operation.
- The active-slot fallback path deserves additional regression coverage if files disappear during an active session.

## Evidence

Source inspection: `CampaignProgressStore.cs`, `SaveSlotFiles.cs`, `CampaignEconomy.cs` and the `CampaignProgress` model in the private development project. Key methods: `SaveTransaction`, `TrySelectSlot`, `TryLoadFile`, `EnsureLegacyMigrated`, `TryCreate` and `TryCommit`.

No proprietary implementation code or save data is distributed here.

For the Portfolio Demo v1.0.0 candidate's executed aggregate QA and known limits, see [Testing](TESTING.md). The technical examples above describe implementation decisions and regression targets, not individual pass claims.
