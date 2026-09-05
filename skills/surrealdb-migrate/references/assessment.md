# Assessment reference

Commands and code paths are relative to the migration repository root. These notes describe the versions tested by this repository; verify current behavior before applying a workaround.

## Migration Strategy Overview

The repository records export/import failures on the versions used in its migration. Check whether the current source and target versions reproduce these cases before selecting a workaround:

1. **Backslash escaping bug**: v2 export doesn't properly escape backslashes in strings (LaTeX `\boldsymbol`, file paths `\n` in content). The v3 parser rejects these.
2. **Compound array record IDs**: IDs like `block:[document:xxx, '/path']` are not supported by the text-based `surreal import`.
3. **Multi-line INSERT statements**: Exports split INSERT statements across lines when string content contains newlines (markdown paragraphs). The importer can't reassemble them.
4. **Large INSERT batches**: Statements over ~10MB crash SurrealDB's text parser.
5. **INSERT RELATION with compound IDs**: Relation records referencing compound IDs fail both in text import and SDK parameter binding.
6. **SDK v2 RecordId serialization mismatch**: `RecordId.toString()` produces type-prefixed format (`r"..."`, `s"..."`) that `type::record()` cannot parse back.
7. **Transaction result shape change**: SDK v2 returns one array slot per statement, breaking code that used `.find()` to extract results.

For detailed examples with real data patterns, see [migration cases](../../../docs/troubled-migrations.md).

**The solution**: Use the custom migration scripts in this repo that bypass the text parser entirely by using the JS SDK's CBOR-over-WebSocket protocol.

## Step-by-Step Migration Playbook

### Phase 1: Pre-Migration Assessment

1. **Check current SurrealDB version**:
   ```bash
   surreal version
   # or via HTTP:
   curl -s http://localhost:8000/version
   ```

2. **Export your v2 database**:
   ```bash
   # v2 uses GET for export
   curl -X GET http://localhost:8000/export \
     -H "NS: your_namespace" -H "DB: your_database" \
     -H "Authorization: Basic $(echo -n 'root:root' | base64)" \
     > backup-v2.surql
   ```
   Note: v3 changed export to POST - adjust if exporting from v3.

3. **Assess backup size and complexity**:
   ```bash
   bun run scripts/surrealdb-migrate.ts backup-v2.surql --dry-run
   ```
   This parses without importing, showing statement counts and sizes.

4. **Scan for v2-specific patterns** in your codebase:
   ```bash
   # Find v2 function calls that need renaming
   rg 'type::thing|rand::guid|SEARCH ANALYZER|::from::|::is::' --type ts --type surql
   ```

