# Data stores, schemas, and query performance

Data design starts with the facts that must remain correct and the reads and writes the product actually needs. Database features differ by engine; the examples here use relational concepts but the questions apply more broadly. Test with production-shaped volume and concurrency before claiming a design scales.

## SQL vs. NoSQL

SQL databases usually provide relational schemas, joins, constraints, and transactions. “NoSQL” covers several different models, including document, key-value, and wide-column stores, each with different tradeoffs. **Apply and check:** write down access patterns, consistency and transaction needs, query flexibility, and operations burden. Choose a store for those needs, not for a generic claim that one category is faster.

## Primary keys

A primary key uniquely identifies a row and gives other records a stable way to refer to it. It should not change when a display name or business attribute changes. **Apply and check:** define generation, uniqueness, and whether the identifier is safe to expose; test duplicate creation and ensure external IDs do not become a substitute for authorization.

## Foreign keys

A foreign key enforces that a referenced row exists, preventing orphaned relationships. It also makes deletion behavior explicit through restriction, cascade, or nulling. **Apply and check:** identify every authoritative relationship, define what happens when the parent is removed, and test concurrent deletion and insertion. Application validation alone cannot close every race.

## UUIDs vs. auto-increment IDs

UUIDs can be generated independently across systems and are harder to enumerate; sequential IDs are compact and often index-friendly. Neither one grants access control. **Apply and check:** choose based on distribution, storage, indexing, and exposure requirements; benchmark index behavior where volume matters and always authorize by caller and resource.

## Unique constraints

A unique constraint prevents two rows from sharing a value that business rules say must be unique. It is the correct final defense against concurrent check-then-insert races. **Apply and check:** define the exact scope, such as unique email per tenant, test concurrent writes, and translate the database conflict into a stable application error.

## Database constraints

Constraints enforce invariants such as required fields, valid ranges, references, and uniqueness regardless of which application writes the data. They complement, rather than replace, user-friendly validation. **Apply and check:** put durable invariants close to storage, test direct writes and migration data, and avoid constraints that make legitimate future states impossible without a migration plan.

## Schema design

A schema describes entities, fields, relationships, and allowed states. Good schema design reflects ownership and lifecycle rather than just mirroring a form. **Apply and check:** model creation, update, deletion, and historical needs; document invariants and common queries; review names and nullability before writing migrations.

## Database normalization

Normalization separates authoritative facts so one change does not require updating inconsistent copies. It reduces update anomalies but may require more joins for reads. **Apply and check:** keep a single source of truth for business facts, then denormalize only a measured hotspot with a plan to rebuild and reconcile derived values.

## Denormalization

Denormalization stores a derived or repeated value to make reads cheaper. It trades simpler reads for extra writes and the risk of stale copies. **Apply and check:** name the authoritative source, define when copies update and how they are repaired, and test partial failure between source and derived state.

## Joins

A join combines rows from related tables according to a condition. It can efficiently answer relational questions when keys, indexes, and cardinality are understood. **Apply and check:** inspect the query plan and returned row count with realistic data; avoid accidental many-to-many multiplication or fetching more columns than the caller needs.

## N+1 queries

An N+1 pattern issues one query for a list and then one extra query for each item, causing query count to grow with page size. It is common with lazy-loading ORMs. **Apply and check:** measure query count on a representative list, batch or eager-load relationships, and add a test that catches growth when the list becomes larger.

## Database indexing

An index is an auxiliary structure that helps locate or order rows without scanning the whole table. It consumes storage and slows some writes, so more indexes are not always better. **Apply and check:** derive indexes from actual filters, joins, and sort orders; inspect plans and measure read and write cost on representative volume.

## Query plans

A query plan shows how the database intends to execute a query: scans, joins, sorts, and estimated row counts. Actual execution can differ when statistics or data shape are wrong. **Apply and check:** use an explain facility, compare estimates with actual work, identify the slow operator, and rerun after a schema or index change.

## ORMs vs. raw SQL

An object-relational mapper translates application objects and operations into SQL. It improves routine development but can hide expensive queries; raw SQL gives precise control but increases maintenance responsibility. **Apply and check:** inspect generated queries on critical paths, use parameterized raw SQL where justified, and test behavior rather than assuming either approach is automatically safer or faster.

## Database transactions

A transaction groups operations into one commit or rollback boundary. It is appropriate when a business invariant spans multiple writes, but long transactions hold resources and increase contention. **Apply and check:** define which changes must commit together, keep external network calls outside the transaction where possible, and test failure halfway through.

## ACID

ACID describes transaction properties: atomicity, consistency, isolation, and durability. It is a framework for reasoning about state changes, not a promise that every cross-service workflow is one transaction. **Apply and check:** identify the invariant and the database boundary that protects it; test crashes, concurrent writers, and restore behavior for important state.

## Isolation levels

An isolation level controls which concurrent transaction effects can be observed and which anomalies are allowed. Stronger isolation can prevent certain races but may cause more contention or retryable failures. **Apply and check:** name the anomaly that matters, choose a suitable level or constraint, and test the concurrent case under the actual database engine.

## Database locks

Locks coordinate concurrent access to rows or other database resources. They can protect an update but also block unrelated work if held too broadly or too long. **Apply and check:** keep transactions short, use a consistent access order, monitor wait time, and consider optimistic version checks when conflicts are uncommon.

## Deadlocks

A deadlock occurs when transactions wait on resources held by each other, so one must be aborted. It is a normal failure mode in concurrent systems, not proof the database is broken. **Apply and check:** access resources in a consistent order, keep transactions short, and retry an aborted transaction only when the full operation is safe to repeat.

## Connection pooling

A pool reuses database connections to avoid repeated setup cost. Too many connections can overwhelm the database, especially across many application replicas. **Apply and check:** calculate total possible connections, bound each pool, release connections promptly, and test behavior when the pool is exhausted or the database restarts.

## Read replicas

A read replica copies data from a primary database to serve read traffic. Replication lag means a recent write may not appear immediately. **Apply and check:** route only lag-tolerant reads, monitor lag, and test read-after-write flows; keep permission and tenant filters identical to the primary path.

## Full-text search

Full-text search indexes words and language features so users can find documents by terms rather than exact substring. A database feature may be enough for modest needs; a separate engine adds synchronization work. **Apply and check:** define ranking, language, freshness, and permission requirements, then measure relevance and indexing lag with representative content.

## Key-value stores / Redis

A key-value store retrieves values by key and is often used for caches, quotas, or short-lived coordination. Its persistence and eviction behavior must match the data's importance. **Apply and check:** define TTL, maximum size, and failure behavior; never assume cached data is authoritative unless durability and recovery are explicitly designed.

## Object storage

Object storage holds large blobs such as documents, images, or archives outside a relational database. Access is controlled through bucket policy, application authorization, and sometimes short-lived URLs. **Apply and check:** generate safe object keys, enforce ownership before download, set lifecycle and deletion rules, and test failed uploads and orphan cleanup.

## Presigned URLs

A presigned URL grants temporary permission for a specific object operation without exposing storage credentials. Anyone who obtains the URL may use it until expiry, so it is a bearer capability. **Apply and check:** authorize issuance, scope method and object, use short expiry and expected content constraints, and test that a user cannot request a URL for another user's object.

## Seed data

Seed data initializes a development or test environment with known records. It must be deterministic and distinct from real customer data. **Apply and check:** make repeated runs safe, give fixtures clear ownership and cleanup, and ensure production deployment does not accidentally create demo accounts or grant credentials.

## Data migration scripts

A data migration changes stored records or schema while preserving required meaning. It can fail partway or take much longer on real volume than on a laptop. **Apply and check:** rehearse on representative data, batch and checkpoint large work, make retries safe, record counts before and after, and prepare a recovery path.

## Zero-downtime migrations

Zero-downtime migration lets old and new application versions coexist while schema changes roll out. A common sequence is expand schema, deploy compatible code, backfill, then contract after old readers are gone. **Apply and check:** test each intermediate state and rollback point; do not remove a column while any supported code still reads it.

## Soft deletes

A soft delete marks a record inactive instead of physically removing it. It can support recovery or audit, but makes uniqueness, privacy deletion, and ordinary queries more complex. **Apply and check:** define retention and purge rules, exclude deleted rows by default, and test restore, duplicate creation, and downstream copies.

## Backups

A backup is a recoverable copy of durable data, ideally protected from the same failure that affects the primary. A successful backup job is not proof that data can be restored. **Apply and check:** set recovery point and time objectives, encrypt and retain copies appropriately, and run an isolated restore with application-level integrity checks.

## Point-in-time recovery

Point-in-time recovery uses logs or snapshots to restore a database to a chosen moment before corruption or accidental deletion. It depends on retention, log continuity, and precise time selection. **Apply and check:** verify the configured window, rehearse restoring to a known timestamp, and measure how long the recovery actually takes.

## Testing backup restores

Restore testing proves that backup files, credentials, procedures, and dependent services can produce a usable system. It should be done away from production to avoid overwriting live data. **Apply and check:** schedule a restore, verify sample records and invariants, document timing and failures, and update the runbook when the procedure changes.

## Data retention policies

A retention policy says how long each class of data is kept and how it is deleted or archived. Different copies may exist in primary storage, caches, logs, exports, and backups. **Apply and check:** map each copy and purpose, implement expiry or deletion, verify the lifecycle with a test record, and reconcile legal holds or recovery needs with privacy commitments.

## Further reading

- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) for concrete concurrency anomalies.
- [PostgreSQL `EXPLAIN`](https://www.postgresql.org/docs/current/sql-explain.html) and [indexes](https://www.postgresql.org/docs/current/indexes.html) for query analysis.
- [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) and [backup and restore](https://www.postgresql.org/docs/current/backup.html) as examples of database-enforced integrity and recovery.
