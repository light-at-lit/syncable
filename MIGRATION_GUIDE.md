# Migration Guide: Realtime Sync Modes

## Overview

The syncable package supports two realtime synchronization modes:

1. **Broadcast Mode (Recommended)** - Uses database triggers with Supabase Realtime Broadcast
2. **Postgres Changes Mode (Deprecated)** - Legacy method using native Postgres replication

### Quick Comparison

| Feature | Broadcast | Postgres Changes |
|---------|-----------|------------------|
| **RLS Compatibility** | ✅ Excellent | ⚠️ Limited |
| **Setup Required** | Database triggers | None |
| **Multi-user Support** | ✅ Reliable | ⚠️ May miss events |
| **Performance** | ✅ Scales well | ⚠️ Bottlenecks possible |
| **Status** | **Recommended** | **Deprecated** |

## Choosing a Mode

### Use Broadcast Mode If:
- ✅ You're starting a new project
- ✅ You have RLS policies on your tables
- ✅ You need reliable multi-user sync
- ✅ You can set up database triggers

### Use Postgres Changes Mode Only If:
- ⚠️ You're maintaining legacy code
- ⚠️ You cannot modify database (no trigger permissions)
- ⚠️ You're in a transition period before migrating

**Important:** Postgres Changes mode is deprecated and will be removed in v3.0.0. Plan to migrate to Broadcast mode.

---

## Setting Up Broadcast Mode (Recommended)

### 1. Configure SyncManager

```dart
final syncManager = SyncManager(
  localDatabase: database,
  supabaseClient: client,
  realtimeMode: RealtimeMode.broadcast, // ✅ Recommended (default)
);
```

### 2. What Changed from Postgres Changes

### 2. What Changed from Postgres Changes

#### Before (Postgres Changes - Deprecated)
The sync manager used `onPostgresChanges()` to listen for database changes directly:

```dart
// ⚠️ DEPRECATED - No longer recommended
_backendSubscription?.onPostgresChanges(
  schema: publicSchema,
  table: _backendTables[syncable],
  event: PostgresChangeEvent.all,
  filter: PostgresChangeFilter(...),
  callback: (p) { ... }
);
```

**Issues with this approach:**
- Postgres Changes don't work well with RLS in multi-user scenarios
- Performance bottlenecks with many concurrent users
- RLS policies can silently block events
- No explicit control over broadcasted data

#### After (Broadcast - Recommended)
The sync manager now uses `onBroadcast()` with database triggers:

```dart
// ✅ RECOMMENDED - Reliable and RLS-compatible
_backendSubscription?.onBroadcast(
  event: 'INSERT:$tableName',
  callback: (payload) {
    final data = payload['payload'] as Map<String, dynamic>?;
    ...
  }
);
```

**Benefits:**
- Database triggers explicitly broadcast changes
- Single channel per user (`sync:$userId`)
- Table-specific event names prevent duplicates
- Excellent RLS compatibility
- Explicit control over what data is broadcast

---

## Migration Path: Postgres Changes → Broadcast

## Migration Steps

### 1. Update Your Database Schema

For each syncable table, create a broadcast function and trigger:

```sql
-- Example for a 'items' table
CREATE OR REPLACE FUNCTION broadcast_items_changes()
RETURNS TRIGGER
SECURITY DEFINER SET search_path = ''
AS $$
BEGIN
  -- Broadcast the change to the user's sync channel
  PERFORM realtime.send(
    jsonb_build_object(
      'id', COALESCE(NEW.id, OLD.id),
      'user_id', COALESCE(NEW.user_id, OLD.user_id),
      -- Add all your table columns here
      'name', NEW.name,
      'description', NEW.description,
      'created_at', NEW.created_at,
      'updated_at', NEW.updated_at,
      'deleted', NEW.deleted
    ),
    TG_OP || ':items',  -- Event name: INSERT:items, UPDATE:items, DELETE:items
    'sync:' || COALESCE(NEW.user_id, OLD.user_id)::text,  -- Channel: sync:user_id
    true  -- Private channel (requires RLS)
  );
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER broadcast_items_trigger
  AFTER INSERT OR UPDATE OR DELETE ON public.items
  FOR EACH ROW
  EXECUTE FUNCTION broadcast_items_changes();
```

**Important:** 
- Use `TG_OP || ':' || table_name` for the event name
- Use `'sync:' || user_id` for the channel topic
- Set the private flag to `true`

### 2. Set Up RLS Policies for Realtime

Enable RLS on the `realtime.messages` table and create policies:

```sql
-- Enable RLS if not already enabled
ALTER TABLE realtime.messages ENABLE ROW LEVEL SECURITY;

-- Allow authenticated users to receive broadcasts on their sync channel
CREATE POLICY "Users can receive their own sync broadcasts"
ON realtime.messages
FOR SELECT
TO authenticated
USING (
  realtime.topic() = 'sync:' || auth.uid()::text
);

-- Allow authenticated users to send broadcasts (optional, for client-initiated broadcasts)
CREATE POLICY "Users can send to their own sync broadcasts"
ON realtime.messages
FOR INSERT
TO authenticated
WITH CHECK (
  realtime.topic() = 'sync:' || auth.uid()::text
);
```

### 3. Add Unique Constraints

Ensure your syncable tables have the composite unique constraint required for upserts:

```sql
-- Add unique constraint on (id, user_id)
ALTER TABLE items 
  ADD CONSTRAINT items_id_user_id_key UNIQUE (id, user_id);

-- Optionally, add unique constraint on user_id if one item per user
ALTER TABLE items 
  ADD CONSTRAINT items_user_id_key UNIQUE (user_id);
```

### 4. Update Your Code

No application code changes are needed! The syncable package handles the Broadcast API internally.

However, you should verify:

1. ✅ Your `registerSyncable` calls use correct table names
2. ✅ Your `Syncable` classes have proper `fromJson`/`toJson` implementations
3. ✅ Your backend table columns match the trigger's `jsonb_build_object()`

### 5. Test Your Migration

1. **Test single-device sync:**
   - Create/update an item
   - Verify it syncs to the backend
   - Check database logs for broadcast events

2. **Test multi-device sync:**
   - Log in with the same user on two devices
   - Make changes on Device 1
   - Verify Device 2 receives updates immediately
   - Check for duplicate events (there should be none)

3. **Test RLS:**
   - Log in with different users on two devices
   - Verify users only receive their own broadcasts
   - Check that other users' changes are not visible

## Troubleshooting

### "Unauthorized: You do not have permissions to read from this Channel"

**Cause:** Missing RLS policies on `realtime.messages`

**Solution:** Create the RLS policies as shown in step 2 above

### Events received multiple times

**Cause:** Multiple listeners on the same channel or missing table-specific event names

**Solution:** Ensure your triggers use `TG_OP || ':table_name'` format

### No events received at all

**Causes:**
1. Trigger not created or disabled
2. RLS policy blocking the broadcast
3. Channel name mismatch

**Solutions:**
1. Verify trigger exists: `SELECT * FROM pg_trigger WHERE tgname LIKE '%broadcast%';`
2. Check RLS policies: `SELECT * FROM pg_policies WHERE tablename = 'messages';`
3. Ensure trigger uses `'sync:' || user_id` format

### PostgrestException: "no unique or exclusion constraint matching ON CONFLICT"

**Cause:** Missing composite unique constraint on `(id, user_id)`

**Solution:** Add the constraint as shown in step 3 above

## Benefits Summary

| Feature | Postgres Changes | Broadcast (New) |
|---------|-----------------|-----------------|
| RLS Compatibility | ⚠️ Limited | ✅ Full |
| Performance | ⚠️ Single-threaded | ✅ Optimized |
| Multi-device | ⚠️ Can have issues | ✅ Reliable |
| Scalability | ⚠️ Database bottleneck | ✅ Scales well |
| Duplicate Events | ⚠️ Possible | ✅ Prevented |
| Setup Complexity | ✅ Minimal | ⚠️ Requires triggers |

## Support

If you encounter any issues during migration:

1. Check the [troubleshooting section](#troubleshooting) above
2. Review your database logs for errors
3. Open an issue on GitHub with:
   - Your table schema
   - Trigger definition
   - RLS policies
   - Error messages

## Example: Complete Migration

Here's a complete example for a typical `user_profiles` table:

```sql
-- 1. Add constraints if missing
ALTER TABLE user_profiles 
  ADD CONSTRAINT user_profiles_id_user_id_key UNIQUE (id, user_id);

-- 2. Create broadcast function
CREATE OR REPLACE FUNCTION broadcast_user_profile_changes()
RETURNS TRIGGER
SECURITY DEFINER SET search_path = ''
AS $$
BEGIN
  PERFORM realtime.send(
    jsonb_build_object(
      'id', COALESCE(NEW.id, OLD.id),
      'user_id', COALESCE(NEW.user_id, OLD.user_id),
      'display_name', NEW.display_name,
      'display_picture', NEW.display_picture,
      'profile_data', NEW.profile_data,
      'created_at', NEW.created_at,
      'updated_at', NEW.updated_at,
      'deleted', NEW.deleted
    ),
    TG_OP || ':user_profiles',
    'sync:' || COALESCE(NEW.user_id, OLD.user_id)::text,
    true
  );
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- 3. Create trigger
DROP TRIGGER IF EXISTS broadcast_user_profiles_trigger ON public.user_profiles;
CREATE TRIGGER broadcast_user_profiles_trigger
  AFTER INSERT OR UPDATE OR DELETE ON public.user_profiles
  FOR EACH ROW
  EXECUTE FUNCTION broadcast_user_profile_changes();

-- 4. Set up RLS for realtime
ALTER TABLE realtime.messages ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can receive their own sync broadcasts"
ON realtime.messages FOR SELECT TO authenticated
USING (realtime.topic() = 'sync:' || auth.uid()::text);

CREATE POLICY "Users can send to their own sync broadcasts"
ON realtime.messages FOR INSERT TO authenticated
WITH CHECK (realtime.topic() = 'sync:' || auth.uid()::text);
```

That's it! Your syncable table is now using the new Broadcast-based approach. 🎉

---

## Using Postgres Changes Mode (Deprecated)

If you need to continue using the legacy Postgres Changes mode temporarily, you can explicitly opt into it:

### Configuration

```dart
final syncManager = SyncManager(
  localDatabase: database,
  supabaseClient: client,
  realtimeMode: RealtimeMode.postgresChanges, // ⚠️ Deprecated
);
```

**You'll see this warning in logs:**
```
⚠️  Using Postgres Changes for realtime sync. This mode is DEPRECATED.
   Postgres Changes may not work reliably with RLS policies.
   Consider migrating to RealtimeMode.broadcast for better reliability.
   See MIGRATION_GUIDE.md for migration instructions.
```

### Requirements for Postgres Changes Mode

No database triggers needed, but you must:

1. **Enable replication** for your tables:
```sql
ALTER TABLE your_table REPLICA IDENTITY FULL;
```

2. **Have proper RLS policies** (though they may not work reliably):
```sql
CREATE POLICY "Users can read their own data"
ON your_table FOR SELECT
TO authenticated
USING (user_id = auth.uid());
```

### Known Issues with Postgres Changes

- ⚠️ **RLS Conflicts**: Events may be silently blocked by RLS policies
- ⚠️ **Multi-user Problems**: Unreliable in scenarios with many concurrent users
- ⚠️ **Performance**: Can cause bottlenecks at scale
- ⚠️ **No Control**: Can't filter what data is sent in events

### Deprecation Timeline

- **v2.x** (Current): Both modes supported, Broadcast is default
- **v3.0** (Future): Postgres Changes mode will be removed

**Recommendation:** Start planning your migration to Broadcast mode now to avoid future breaking changes.

---

## FAQ

### Q: Can I switch modes without migrating my database?

**A:** You can switch **TO** Postgres Changes mode without database changes (not recommended). To switch **TO** Broadcast mode, you must set up triggers first.

### Q: What happens if I use Broadcast mode without triggers?

**A:** Real-time sync will not work. You'll only get updates via the periodic pull sync. Set up triggers following the guide above.

### Q: Can I test Broadcast mode alongside Postgres Changes?

**A:** Not simultaneously. The `realtimeMode` parameter is instance-wide. However, you can:
1. Test in a development environment with Broadcast
2. Keep production on Postgres Changes temporarily
3. Migrate production once testing is successful

### Q: Do I need to update my client code when switching modes?

**A:** No! The `SyncManager` API remains the same. Just change the `realtimeMode` parameter and set up database triggers.

### Q: Will my app work during migration?

**A:** Yes! Syncable uses periodic pull sync as a fallback. Real-time updates may be delayed during migration, but data stays consistent.

---

## Getting Help

If you encounter issues during migration:

1. Check your database trigger syntax
2. Verify RLS policies on `realtime.messages`
3. Look for errors in Supabase logs
4. Test with a single table first before migrating all tables

For more help, open an issue on GitHub with:
- Your database trigger code
- RLS policy definitions
- Error messages from logs
- Current `realtimeMode` setting