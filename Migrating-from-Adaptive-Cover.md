## Migrating from Adaptive Cover

Users migrating from AdaptiveCover will need to recreate their configurations manually. See [Setup](First-Time-Setup) below for configuration steps.

### Migrating between Adaptive Cover Pro versions

Adaptive Cover Pro migrates existing config entries automatically on first load after an upgrade (config-entry schema version 3, minor 6) — no manual steps required. The migrations:

- Convert window / glare dimensions from centimetres to metres.
- Seed sensible defaults for upgrading installs (My-preset entities, position matching, weather override).
- Merge the legacy force-override config into custom-position **slot 5** at safety priority (#563).
- Copy legacy single-sensor keys into their list-valued equivalents.

No option keys are renamed. The migration is idempotent, so re-running it (for example after a rollback and re-upgrade) is safe.
