## [Unreleased]

### Added
- **Dual Realtime Mode Support**: Choose between Broadcast (recommended) and Postgres Changes (deprecated)
  - `RealtimeMode.broadcast` - Uses database triggers with Supabase Realtime Broadcast (default)
  - `RealtimeMode.postgresChanges` - Legacy Postgres replication for backwards compatibility
- New `realtimeMode` parameter in `SyncManager` constructor
- `RealtimeMode` enum with two options: `broadcast` and `postgresChanges`
- Table-specific event names (e.g., `INSERT:items`, `UPDATE:items`) for Broadcast mode
- Single unified channel per user (`sync:$userId`) for Broadcast mode
- Comprehensive migration guide for both modes

### Changed
- **Default realtime mode is now Broadcast** (was Postgres Changes)
- Improved documentation explaining both sync modes and migration paths
- Refactored `_maybeSubscribeToBackendChanges` into mode-specific methods:
  - `_subscribeUsingBroadcast()` - For Broadcast mode
  - `_subscribeUsingPostgresChanges()` - For legacy mode

### Deprecated
- `RealtimeMode.postgresChanges` - Will be removed in v3.0.0
  - May not work reliably with RLS in multi-user scenarios
  - Users should migrate to `RealtimeMode.broadcast`
  - See [MIGRATION_GUIDE.md](MIGRATION_GUIDE.md) for migration instructions

### Requirements for Broadcast Mode (Recommended)
- Database triggers must be created for each syncable table to broadcast changes
- RLS policies must be set up on `realtime.messages` table
- Composite unique constraint `(id, user_id)` required on syncable tables

### Requirements for Postgres Changes Mode (Deprecated)
- Tables must have `REPLICA IDENTITY FULL` enabled
- RLS policies on syncable tables (though they may not work reliably)

### Migration Path
- **v2.x** (Current): Both modes supported, Broadcast is default with opt-in to Postgres Changes
- **v3.0** (Future): Postgres Changes mode will be removed entirely

See [GitHub releases](https://github.com/Mr-Pepe/syncable/releases).

