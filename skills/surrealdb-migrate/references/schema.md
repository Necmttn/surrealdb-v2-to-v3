# Schema reference

Commands and code paths are relative to the migration repository root. These notes describe the versions tested by this repository; verify current behavior before applying a workaround.

### Phase 2: Schema Migration

Apply these transformations to all `.surql` schema files and application code:

#### Function Renames
| v2 | v3 |
|----|-----|
| `duration::from::X()` | `duration::from_X()` |
| `string::is::X()` | `string::is_X()` |
| `type::is::X()` | `type::is_X()` |
| `time::is::X()` | `time::is_X()` |
| `time::from::X()` | `time::from_X()` |
| `rand::guid()` | `rand::id()` |
| `type::thing(table, id)` | `type::record(table, id)` |
| `string::distance::osa_distance()` | `string::distance::osa()` |

#### Syntax Changes
| v2 | v3 |
|----|-----|
| `SEARCH ANALYZER` | `FULLTEXT ANALYZER` |
| `MTREE DIMENSION N` | `HNSW DIMENSION N` |
| `VALUE <future> { ... }` | `COMPUTED ...` |
| `references<T>` | `option<array<record<T>>> REFERENCE` |
| `FLEXIBLE` (on SCHEMALESS) | Only allowed on SCHEMAFULL tables |
| `IF NOT EXISTS` | `OVERWRITE` (preferred for idempotent schemas) |

#### Index Changes
- `DOC_IDS_ORDER`, `POSTINGS_ORDER`, `DOC_LENGTHS_ORDER`, `DOC_IDS_CACHE`, `POSTINGS_CACHE`, `DOC_LENGTHS_CACHE` - all removed from fulltext index syntax
- Vector indexes: `MTREE` replaced by `HNSW`

#### Export/Import Changes
- Export endpoint: `GET /export` changed to `POST /export`
- `record_references` is GA - no `--allow-experimental` flag needed

