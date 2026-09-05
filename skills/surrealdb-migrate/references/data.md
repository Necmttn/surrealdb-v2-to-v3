# Data reference

Commands and code paths are relative to the migration repository root. These notes describe the versions tested by this repository; verify current behavior before applying a workaround.

### Phase 4: Data Migration

Use the custom migration tool (bypasses broken export/import):

```bash
# Basic migration to v3 instance
bun run scripts/surrealdb-migrate.ts backup-v2.surql \
  --url http://localhost:8000 \
  --user root --pass root \
  --ns prod --db prod \
  --v3

# Data only (schema already applied separately)
bun run scripts/surrealdb-migrate.ts backup-v2.surql \
  --data-only \
  --url http://localhost:8000 \
  --user root --pass root \
  --ns prod --db prod

# With custom batch size (default 50)
bun run scripts/surrealdb-migrate.ts backup-v2.surql --batch 100 --v3
```

The tool provides:
- **Custom SurQL parser** that handles compound IDs, angle brackets, multi-line INSERTs
- **CBOR-over-WebSocket** import (bypasses text parser entirely)
- **Checkpoint/resume** for crash recovery
- **Auto-reconnect** on WebSocket drops
- **Record-by-record fallback** when batch insert fails
- **v3 schema transformations** applied on-the-fly with `--v3` flag

#### Alternative: SDK-based Restore (for backslash issues)

If your main issue is backslash escaping in string content:

```bash
bun run scripts/surrealdb-restore-sdk.ts backup-v2.surql \
  --url http://localhost:8000 \
  --user root --pass root \
  --ns prod --db prod
```

This tool fixes backslash escaping in-flight and uses WebSocket SDK for import.

### Phase 5: Verification

After migration, verify data integrity:

```bash
# Check record counts per table
echo "INFO FOR DB;" | surreal sql \
  --conn http://localhost:8000 \
  --user root --pass root \
  --ns prod --db prod

# Spot-check specific tables
echo "SELECT count() FROM your_table GROUP ALL;" | surreal sql \
  --conn http://localhost:8000 \
  --user root --pass root \
  --ns prod --db prod --pretty

# Compare with v2 counts
echo "SELECT count() FROM your_table GROUP ALL;" | surreal sql \
  --conn http://v2-instance:8000 \
  --user root --pass root \
  --ns prod --db prod --pretty
```

