---
name: surrealdb-migrate
description: Migrate SurrealDB v2 to v3 or JS SDK v1 to v2, including cross-version schema, query, and backup failures.
user-invocable: true
allowed-tools: Read Grep Bash Glob Edit Write
argument-hint: "[backup-file or schema-directory]"
---

# SurrealDB migration

Use this skill for a cross-version migration or a failure caused by that migration. Ordinary database edits do not require the migration procedure.

## Establish the target

Identify the source and target database and SDK versions, the backup, and the intended destination.
For an authorized data import, record source counts and a recoverable backup. Keep the original backup unchanged. Schema-only or SDK-only code changes do not require a data export or import.
Confirm the target environment before a mutation; a local URL alone does not establish that the data is disposable.
Use environment-provided credentials. Do not print credentials or include live values in documents.

## Select the procedure

- For a migration plan or import failure, read [assessment](references/assessment.md). Start with the provided dry-run command.
- For v2 schema syntax and index changes, read [schema migration](references/schema.md).
- For SDK connection, query results, transactions, or compound record IDs, read [SDK migration](references/sdk.md).
- For an authorized data import and its integrity checks, read [data migration](references/data.md).
- For code changed by the migration, consult the relevant section of [post-migration patterns](references/patterns.md).
- For the repository's historical benchmark, see [recorded evidence](references/evidence.md). It is not a prediction for the user's data.

Use the repository scripts only after checking their current options and target configuration.
Prefer a native export/import when it passes a representative check. Use a documented workaround when the affected versions and data reproduce its failure case.
The scripts support dry-run analysis, checkpoints, and resume; consult their help before changing batch or recovery behavior.

## Completion

For schema-only work, verify the affected schema against the target version in a disposable environment. For a data import, also verify table counts, relation endpoints, and representative records against the preserved source evidence.
Run the affected application's relevant checks when SDK or query code changes.
Report differences, failed records, and unverified checks. A completed import command alone does not prove a successful migration.
Preserve backups and checkpoints until verification succeeds. Stop dependent mutations when source integrity or the target identity is uncertain.
