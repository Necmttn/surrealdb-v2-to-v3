# Sdk reference

Commands and code paths are relative to the migration repository root. These notes describe the versions tested by this repository; verify current behavior before applying a workaround.

### Phase 3: JS SDK v1 to v2 Migration

#### Connection
```typescript
// v1
await db.connect(url, { auth: { username, password } });

// v2
await db.connect(url, { authentication: { username, password } });
// OR connect + signin separately:
await db.connect(url);
await db.signin({ username, password });
```

#### RecordId API
```typescript
// v1
recordId.tb    // table name
stringRecordId.rid  // raw ID string

// v2
recordId.table  // table name
stringRecordId.toString()  // raw ID string
```

#### Query Results
```typescript
// v1 - query returns results directly
const results = await db.query("SELECT * FROM user");

// v2 - query returns builder, use .collect()
const results = await db.query("SELECT * FROM user").collect();
```

#### Transactions
```typescript
// v1 - returns just the RETURN value
const [result] = await db.query("BEGIN; LET $x = 1; RETURN $x; COMMIT;");

// v2 - returns one slot per statement
const results = await db.query("BEGIN; LET $x = 1; RETURN $x; COMMIT;").collect();
// Use .collect(N) to pick specific index
```

#### Critical: Compound Record IDs
```typescript
// BROKEN in v3 - StringRecordId with compound array format rejected by HTTP parser
const id = new StringRecordId('block:[document:xxx, "/path"]');
await db.select(id); // FAILS on v3

// CORRECT - pass RecordId objects directly as query params
await db.query("SELECT * FROM $id", { id: new RecordId("block", [docId, path]) });
```

#### Table Class
```typescript
// v2 requires Table class for select/update/create
import { Table } from "surrealdb";
await db.select(new Table("user"));

// OR use raw query (still works)
await db.query("SELECT * FROM user");
```

#### RecordId Serialization Mismatch (ridToSurql)

SDK v2's `RecordId.toString()` produces an internal format with type prefixes that `type::record()` cannot parse:

```typescript
const rid = new RecordId("block", [new RecordId("document", "abc"), "/page/0"]);
console.log(rid.toString());
// => block:[ r"document:abc", s"/page/0" ]  <-- INVALID for type::record()
```

Use `ridToSurql()` from `scripts/rid-to-surql.ts` instead:

```typescript
import { ridToSurql } from "./rid-to-surql";

ridToSurql(new RecordId("document", "abc123"))
// => "document:abc123"

ridToSurql(new RecordId("page", "21493df7-786f-8189"))
// => "page:⟨21493df7-786f-8189⟩"

ridToSurql(new RecordId("block", [new RecordId("document", "abc"), "/page/0/Text/13"]))
// => "block:[document:abc, '/page/0/Text/13']"  <-- VALID SurrealQL
```

#### RELATE with Compound IDs (LET Workaround)

`RELATE` does not accept `type::record()` expressions directly. Use `LET` first:

```typescript
// BROKEN - RELATE rejects type::record() inline
await db.query(
    `RELATE type::record($in)->sources_from->type::record($out) SET order = $order`,
    { in: chunkId, out: blockId, order: 0 }
);

// FIXED - LET converts string to RecordId, then RELATE uses the variable
await db.query(
    `LET $in = type::record($chunkId);
     LET $out = type::record($blockId);
     RELATE $in->sources_from->$out SET order = $order`,
    { chunkId: ridToSurql(chunkRid), blockId: ridToSurql(blockRid), order: 0 }
);
```

| Statement | `type::record()` inline | Needs LET workaround |
|-----------|------------------------|---------------------|
| `SELECT ... WHERE` | Yes | No |
| `UPDATE` | Yes | No |
| `DELETE ... WHERE` | Yes | No |
| `CREATE CONTENT` | Yes | No |
| `RELATE $a->edge->$b` | **No** | Yes |
| `INSERT RELATION $data` | **No** | Yes |

