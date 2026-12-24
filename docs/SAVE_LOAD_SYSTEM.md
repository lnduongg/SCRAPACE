# Save-slot persistence

Twenty isolated slots each have primary JSON, backup and temporary paths. Backup-only slots count as occupied. New saves use the first empty slot and do not overwrite existing playthroughs. Updates write temporary data before replacing the primary file, preserving a backup where available. File operations are separated from campaign serialization and progression semantics.

Validation targets: full slots, failed writes, restart persistence and deletion isolation.
