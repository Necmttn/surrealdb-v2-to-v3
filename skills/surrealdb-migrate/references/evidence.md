# Evidence reference

Commands and code paths are relative to the migration repository root. These notes describe the versions tested by this repository; verify current behavior before applying a workaround.

## Benchmarks and Impact

Based on real-world migration of a production database (119,962 records):

### Migration Performance
| Metric | Value |
|--------|-------|
| Total records migrated | 119,962 |
| Migration failures | 0 |
| Schema statements | ~100 (DEFINE/OPTION) |
| INSERT statements | ~200 (batched) |
| Batch size | 50 records |
| Protocol | CBOR over WebSocket |

### v3 Improvements
- **Streaming execution engine**: Queries no longer buffer entire result sets in memory
- **New query planner**: Better index utilization, especially for complex WHERE clauses
- **HNSW vector indexes**: Replaces MTREE with faster approximate nearest neighbor search
- **Record references GA**: `REFERENCE` keyword stable, no experimental flag
- **AI agent memory features**: New built-in capabilities for AI workloads

### Breaking Change Impact (typical codebase)
| Pattern | Typical Occurrences | Effort |
|---------|---------------------|--------|
| `type::thing` to `type::record` | 50-200 | Search & replace |
| `::from::` / `::is::` renames | 10-50 | Search & replace |
| `SEARCH ANALYZER` to `FULLTEXT` | 1-5 | Schema files only |
| `MTREE` to `HNSW` | 1-3 | Schema files only |
| SDK `auth` to `authentication` | 1-3 | Connection code only |
| `RecordId.tb` to `.table` | 5-20 | Grep + replace |
| `<future>` to `COMPUTED` | 2-10 | Schema files only |
| StringRecordId compound IDs | Variable | Requires RecordId objects |
| Transaction result shape | 1-5 | Manual review needed |

### What Breaks If You Don't Migrate
- `type::thing()` calls fail with "function not found"
- `SEARCH ANALYZER` definitions fail with parse error
- `MTREE` index definitions fail
- `<future>` computed fields fail
- v2 exports with backslashes fail to import
- Compound array record IDs rejected by HTTP parser
- SDK v1 `auth` option silently ignored (no authentication)

