# Patterns reference

Commands and code paths are relative to the migration repository root. These notes describe the versions tested by this repository; verify current behavior before applying a workaround.

## Post-Migration: Preferred Patterns for New Code

After migrating, use these patterns for all new SurrealDB code:

### Use `surql` Tag Instead of String Building

```typescript
import { surql, Table, RecordId } from "surrealdb";

// PREFERRED - surql tag auto-parameterizes via CBOR
const blockRid = new RecordId("block", [new RecordId("document", "abc"), "/page/0"]);
await db.query(surql`SELECT * FROM block WHERE id = ${blockRid}`).collect();

// PREFERRED - bulk relation insert via CBOR
const rels = [
    { in: docRid, out: block1, order: 0 },
    { in: docRid, out: block2, order: 1 },
];
await db.query(surql`INSERT RELATION INTO contains ${rels}`).raw();

// ALSO WORKS - db.insert().relation() for typed inserts
await db.insert(new Table("contains"), rels).relation();

// ALSO WORKS - db.relate() for single edges
await db.relate(block1, new Table("hierarchy"), block2, { level: 1 });
```

### Eliminate StringRecordId

`StringRecordId` is a legacy workaround. Replace all usage:

```typescript
// BAD - StringRecordId rejected by v3 for compound IDs
import { StringRecordId } from "surrealdb";
const id = new StringRecordId(blockIdStr);

// GOOD - RecordId for simple IDs
import { RecordId } from "surrealdb";
const id = new RecordId("document", "abc123");

// GOOD - RecordId for compound IDs
const id = new RecordId("block", [new RecordId("document", "abc"), "/page/0"]);
```

### Parameterize All Queries (Audit for Injection)

```typescript
// BAD - string interpolation (injection risk + breaks on special chars)
db.query(`UPDATE ${documentId} SET status = '${status}'`);

// GOOD - parameterized
db.query(`UPDATE type::record($docId) SET status = $status`, { docId, status });
```

Scan for interpolation in queries: `rg '\$\{.*\}' --type ts -C2 | rg -i 'query|surql|UPDATE|SELECT'`

### `.collect()` vs `.json()` - Know Which to Use

```typescript
import { jsonify } from "surrealdb";

// .collect() returns RecordId objects - use for passing IDs into subsequent queries
const results = await db.query("SELECT * FROM person").collect();
typeof results[0].id // => "object" (RecordId)
await db.query("UPDATE $id SET age = 31", { id: results[0].id }); // works

// .json() returns string IDs - use for serialization / validation
const results = await db.query("SELECT * FROM person").json();
typeof results[0].id // => "string" ("person:alice")

// Manual conversion when needed
const raw = await db.query("SELECT * FROM ONLY person:alice").collect();
const plain = jsonify(raw[0]); // converts RecordIds to strings recursively
```

### Transactions: Use RETURN

```typescript
// WITH RETURN - produces exactly one result slot (safe to destructure)
const [doc] = await db.query(`
    BEGIN TRANSACTION;
    LET $doc = CREATE ONLY document CONTENT { name: 'test' };
    UPDATE $doc SET processed = true;
    RETURN $doc;
    COMMIT TRANSACTION;
`).collect();

// WITHOUT RETURN - one slot per statement (ambiguous, avoid)
// Break into separate db.query() calls instead
```

## Common Gotchas

1. **`null` vs omitting fields**: SurrealDB v3 rejects `null` for `option<T>` fields - omit the field entirely instead of passing `null`.

2. **Date handling**: `new Date()` works for `datetime` fields, but `new Date().toISOString()` (string) does NOT.

3. **DEFAULT on existing tables**: `DEFINE FIELD TYPE bool DEFAULT false` on existing tables gives existing records `NONE`, not the default. Use `option<bool>` for fields added to populated tables.

4. **Parameterized record IDs**: String params like `$docId` aren't auto-cast to record IDs. Use `type::record('table', $id)` explicitly.

5. **`.collect()` returns RecordId objects**: Query results via `.collect()` return RecordId objects, not strings. Use `.json()` or `jsonify()` when you need plain string IDs for serialization or validation.

6. **DDL doesn't support params**: `DEFINE USER`, `REMOVE USER` etc. don't support `$param` syntax. Use string interpolation (safe when values are self-generated).

7. **`renewAccess` doesn't exist in SDK v2**: Despite blog mentions, the option is not in the type definitions. It silently does nothing via type cast.

8. **`BoundQuery.toString()` returns `[object Object]`**: Access `.query` property for the SQL string, don't use `String(boundQuery)`.

