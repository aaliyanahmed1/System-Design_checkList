# Data stores, schemas, and query performance

Data design starts with the facts that must remain correct and the reads and writes the product actually needs. Database features differ by engine; the examples here use relational concepts but the questions apply more broadly. Test with production-shaped volume and concurrency before claiming a design scales.

## SQL vs. NoSQL

SQL databases usually provide relational schemas, joins, constraints, and transactions. “NoSQL” covers several different models, including document, key-value, and wide-column stores, each with different tradeoffs. **Apply and check:** write down access patterns, consistency and transaction needs, query flexibility, and operations burden. Choose a store for those needs, not for a generic claim that one category is faster.

**Mechanism and example:** An order system with payments, inventory, and customer relationships benefits from relational constraints and transactions; a document store may simplify variable nested records but can shift consistency work into application code. “NoSQL” is not one consistency model, so evaluate a concrete product. Build a decision matrix covering read and write queries, transactional invariants, scale, operational skill, backup, and cost. A small structured project rarely needs a second database merely for novelty.

## Primary keys

A primary key uniquely identifies a row and gives other records a stable way to refer to it. It should not change when a display name or business attribute changes. **Apply and check:** define generation, uniqueness, and whether the identifier is safe to expose; test duplicate creation and ensure external IDs do not become a substitute for authorization.

**Mechanism and example:** A primary key such as `order_id` gives an order a stable identity even when its display number or customer email changes. Database indexes usually support lookup by key, while foreign keys depend on its stability. If sequential IDs are public, users may infer record counts, though authorization still protects data. Show why the chosen key is immutable, how it is generated, and how duplicate generation is rejected.

## Foreign keys

A foreign key enforces that a referenced row exists, preventing orphaned relationships. It also makes deletion behavior explicit through restriction, cascade, or nulling. **Apply and check:** identify every authoritative relationship, define what happens when the parent is removed, and test concurrent deletion and insertion. Application validation alone cannot close every race.

**Mechanism and example:** `orders.customer_id` referencing `customers.id` prevents an order from pointing to a nonexistent customer. On deletion, `RESTRICT`, `CASCADE`, or `SET NULL` express different business rules; cascading a customer deletion into financial history may be unacceptable. Constraints protect across every writer, including scripts. Design the relationship diagram, state deletion behavior, and test concurrent creation and deletion rather than relying on a pre-insert existence check.

## UUIDs vs. auto-increment IDs

UUIDs can be generated independently across systems and are harder to enumerate; sequential IDs are compact and often index-friendly. Neither one grants access control. **Apply and check:** choose based on distribution, storage, indexing, and exposure requirements; benchmark index behavior where volume matters and always authorize by caller and resource.

**Mechanism and example:** An auto-increment ID is compact and naturally ordered but needs central generation and may reveal rough volume. A UUID can be generated outside the database and is harder to enumerate, but may increase index size and affect locality depending on the variant. Neither hides data from a user with a leaked identifier. Compare storage and insertion behavior on the chosen engine and document external exposure and migration cost.

## Unique constraints

A unique constraint prevents two rows from sharing a value that business rules say must be unique. It is the correct final defense against concurrent check-then-insert races. **Apply and check:** define the exact scope, such as unique email per tenant, test concurrent writes, and translate the database conflict into a stable application error.

**Mechanism and example:** Two signup requests can both run `SELECT` and see no existing email, then insert simultaneously. A unique constraint is the final arbiter and makes one insert fail atomically. Uniqueness may be scoped to tenant, active records, or normalized case-folded values; define that precisely. In a project, run concurrent inserts, capture one success and one conflict, and show how the application maps the database error to a useful response.

## Database constraints

Constraints enforce invariants such as required fields, valid ranges, references, and uniqueness regardless of which application writes the data. They complement, rather than replace, user-friendly validation. **Apply and check:** put durable invariants close to storage, test direct writes and migration data, and avoid constraints that make legitimate future states impossible without a migration plan.

**Mechanism and example:** `NOT NULL`, `CHECK (quantity > 0)`, foreign keys, and uniqueness encode rules that must hold even if a batch script bypasses the API. Some cross-row invariants require transactions or different modeling rather than a simple check. Database errors still need translation for users. Present an invariant table listing the rule, enforcement layer, and test; explain which rules are duplicated in the UI for usability versus enforced in storage for correctness.

## Schema design

A schema describes entities, fields, relationships, and allowed states. Good schema design reflects ownership and lifecycle rather than just mirroring a form. **Apply and check:** model creation, update, deletion, and historical needs; document invariants and common queries; review names and nullability before writing migrations.

**Mechanism and example:** A “status” string alone may allow impossible transitions such as paid to draft. A schema can separate authoritative facts, timestamps, and relationships so state changes have meaning. Start with entities and lifecycle events, then derive tables from actual queries and invariants. Show an entity relationship diagram with cardinalities, nullable fields, and deletion policy, and explain why each field belongs to its table rather than merely mirroring one form.

## Database normalization

Normalization separates authoritative facts so one change does not require updating inconsistent copies. It reduces update anomalies but may require more joins for reads. **Apply and check:** keep a single source of truth for business facts, then denormalize only a measured hotspot with a plan to rebuild and reconcile derived values.

**Mechanism and example:** Storing a customer's address on every order may be intentional as a historical snapshot; storing their current profile address repeatedly without a reason creates update anomalies. Normalize authoritative current facts, then distinguish immutable transaction snapshots from accidental duplication. The tradeoff is joins and read complexity. Explain functional dependencies for a representative table and demonstrate a change that would otherwise update several rows inconsistently.

## Denormalization

Denormalization stores a derived or repeated value to make reads cheaper. It trades simpler reads for extra writes and the risk of stale copies. **Apply and check:** name the authoritative source, define when copies update and how they are repaired, and test partial failure between source and derived state.

**Mechanism and example:** A product page may store `review_count` alongside product data to avoid counting a large reviews table on every read. That counter is derived and can drift when a review is created, deleted, or a write fails. Define whether updates are synchronous in one transaction or asynchronous with reconciliation. Show a repair query and a test where the update event is delivered twice or missed.

## Joins

A join combines rows from related tables according to a condition. It can efficiently answer relational questions when keys, indexes, and cardinality are understood. **Apply and check:** inspect the query plan and returned row count with realistic data; avoid accidental many-to-many multiplication or fetching more columns than the caller needs.

**Mechanism and example:** Joining orders to customers lets a report show customer names without storing another copy in each order. A one-to-many join with order items multiplies rows; aggregating afterward can accidentally double-count totals. Explain join keys and cardinality before optimizing. Use a sample dataset to predict row count, then inspect the actual plan and compare an inner join with a left join when optional relationships exist.

## N+1 queries

An N+1 pattern issues one query for a list and then one extra query for each item, causing query count to grow with page size. It is common with lazy-loading ORMs. **Apply and check:** measure query count on a representative list, batch or eager-load relationships, and add a test that catches growth when the list becomes larger.

**Mechanism and example:** Loading 50 orders and then querying each customer's name individually creates 51 database round trips. Latency and load rise with page size even if each query is indexed. Batch loading or an appropriate join reduces calls, but eager loading every relationship can overfetch. Capture SQL logs for 1, 10, and 50 rows, then choose a fetch strategy based on required fields and measured query count.

## Database indexing

An index is an auxiliary structure that helps locate or order rows without scanning the whole table. It consumes storage and slows some writes, so more indexes are not always better. **Apply and check:** derive indexes from actual filters, joins, and sort orders; inspect plans and measure read and write cost on representative volume.

**Mechanism and example:** An index on `(tenant_id, created_at)` can serve a tenant's recent orders, but may not help a query filtering only by `created_at` depending on the engine and plan. Every insert must update the index, and a low-selectivity column alone may not justify one. Derive candidate indexes from query predicates and ordering, compare `EXPLAIN ANALYZE` before and after, and report both read gain and write/storage cost.

## Query plans

A query plan shows how the database intends to execute a query: scans, joins, sorts, and estimated row counts. Actual execution can differ when statistics or data shape are wrong. **Apply and check:** use an explain facility, compare estimates with actual work, identify the slow operator, and rerun after a schema or index change.

**Mechanism and example:** A plan may show a sequential scan because the table is small, because statistics are stale, or because the predicate is not selective; forcing an index blindly can be slower. Compare estimated rows with actual rows and find where time or I/O accumulates. `EXPLAIN ANALYZE` executes the query on many engines, so use an isolated or safe context for mutations. Include plan excerpts and interpretation in a performance appendix.

## ORMs vs. raw SQL

An object-relational mapper translates application objects and operations into SQL. It improves routine development but can hide expensive queries; raw SQL gives precise control but increases maintenance responsibility. **Apply and check:** inspect generated queries on critical paths, use parameterized raw SQL where justified, and test behavior rather than assuming either approach is automatically safer or faster.

**Mechanism and example:** An ORM can express `order.customer` conveniently but may generate one query per order. Raw SQL can combine joins and aggregates precisely, yet hand-written query strings increase review and portability burden. The choice is per operation, not necessarily per application. Show the generated SQL for a critical ORM path, benchmark it, and use parameterized raw SQL only when it materially improves clarity or performance.

## Database transactions

A transaction groups operations into one commit or rollback boundary. It is appropriate when a business invariant spans multiple writes, but long transactions hold resources and increase contention. **Apply and check:** define which changes must commit together, keep external network calls outside the transaction where possible, and test failure halfway through.

**Mechanism and example:** Creating an order and reserving inventory should either both commit or neither commit. A transaction provides that atomic boundary within one database, but calling an external payment provider while holding a lock can cause long contention and cannot roll back the provider. Model external effects as a state machine or saga with reconciliation. Show the exact begin, write, commit, and failure points in a sequence diagram.

## ACID

ACID describes transaction properties: atomicity, consistency, isolation, and durability. It is a framework for reasoning about state changes, not a promise that every cross-service workflow is one transaction. **Apply and check:** identify the invariant and the database boundary that protects it; test crashes, concurrent writers, and restore behavior for important state.

**Mechanism and example:** Atomicity prevents partial committed writes; consistency means declared invariants hold; isolation concerns concurrent transactions; durability means a committed result survives supported failures. These properties depend on database configuration and the transaction actually used. “ACID database” does not make a multi-service payment workflow atomic. Identify a concrete invariant, then explain which ACID property protects it and which cross-system failure still requires compensation.

## Isolation levels

An isolation level controls which concurrent transaction effects can be observed and which anomalies are allowed. Stronger isolation can prevent certain races but may cause more contention or retryable failures. **Apply and check:** name the anomaly that matters, choose a suitable level or constraint, and test the concurrent case under the actual database engine.

**Mechanism and example:** Under a common read-committed level, two transactions may both read a value that later changes; serializable isolation can reject one transaction to preserve a serial outcome. Stronger levels can cost more and require retry logic. Define the anomaly you need to prevent, such as overselling the last unit, then reproduce it under the current level and show how a constraint, conditional update, or stronger isolation fixes it.

## Database locks

Locks coordinate concurrent access to rows or other database resources. They can protect an update but also block unrelated work if held too broadly or too long. **Apply and check:** keep transactions short, use a consistent access order, monitor wait time, and consider optimistic version checks when conflicts are uncommon.

**Mechanism and example:** `SELECT ... FOR UPDATE` can lock a row while a transaction computes and writes a new value. Another transaction waits, preserving order but increasing latency. A lock held during a network call can block many users. Document lock scope, order, expected duration, and timeout. Compare a lock with an atomic `UPDATE ... WHERE version = ?` for a low-conflict path and test both under concurrency.

## Deadlocks

A deadlock occurs when transactions wait on resources held by each other, so one must be aborted. It is a normal failure mode in concurrent systems, not proof the database is broken. **Apply and check:** access resources in a consistent order, keep transactions short, and retry an aborted transaction only when the full operation is safe to repeat.

**Mechanism and example:** Transaction A locks account 1 then waits for account 2 while B locks account 2 then waits for account 1. The database breaks the cycle by aborting one transaction. Accessing accounts in a consistent order reduces frequency but cannot eliminate all deadlocks. Handle the specific retryable error, re-run the whole safe transaction with a bounded budget, and test the transfer scenario with concurrent opposite-direction operations.

## Connection pooling

A pool reuses database connections to avoid repeated setup cost. Too many connections can overwhelm the database, especially across many application replicas. **Apply and check:** calculate total possible connections, bound each pool, release connections promptly, and test behavior when the pool is exhausted or the database restarts.

**Mechanism and example:** If 20 application replicas each open a pool of 50 connections, the database may see up to 1,000 connections even before jobs and admin tools are counted. That can exhaust memory or connection limits. Choose a global budget and divide it across workloads, use a pooler where justified, and release connections before slow external calls. Test pool exhaustion and database failover to see whether stale connections recover.

## Read replicas

A read replica copies data from a primary database to serve read traffic. Replication lag means a recent write may not appear immediately. **Apply and check:** route only lag-tolerant reads, monitor lag, and test read-after-write flows; keep permission and tenant filters identical to the primary path.

**Mechanism and example:** A user updates a profile on the primary and immediately reads through a replica that still has the old value. If the UI assumes read-after-write consistency, it may appear that the update failed. Route sensitive immediate reads to the primary or expose pending state. Measure replica lag and define which reports tolerate it. Test permissions on replica queries; replication does not automatically solve tenant isolation.

## Full-text search

Full-text search indexes words and language features so users can find documents by terms rather than exact substring. A database feature may be enough for modest needs; a separate engine adds synchronization work. **Apply and check:** define ranking, language, freshness, and permission requirements, then measure relevance and indexing lag with representative content.

**Mechanism and example:** A search index tokenizes text, may stem words, and ranks matches; a substring query usually lacks those features. A dedicated search service can add typo tolerance and scale but introduces synchronization and permission filtering. Start with actual user queries and a relevance dataset. Compare database full-text search with a separate engine on quality, latency, and operational cost, then test document deletion and permission changes in results.

## Key-value stores / Redis

A key-value store retrieves values by key and is often used for caches, quotas, or short-lived coordination. Its persistence and eviction behavior must match the data's importance. **Apply and check:** define TTL, maximum size, and failure behavior; never assume cached data is authoritative unless durability and recovery are explicitly designed.

**Mechanism and example:** A Redis key like `rate:tenant:123` can hold a shared quota counter with expiry, while `cache:product:42:v3` can hold a derived response. These uses have different durability needs. Eviction or restart may lose keys, so an authoritative payment or account record should not rely on ordinary cache settings. Show key naming, TTL, cardinality, memory budget, and how the application behaves when Redis is unavailable.

## Object storage

Object storage holds large blobs such as documents, images, or archives outside a relational database. Access is controlled through bucket policy, application authorization, and sometimes short-lived URLs. **Apply and check:** generate safe object keys, enforce ownership before download, set lifecycle and deletion rules, and test failed uploads and orphan cleanup.

**Mechanism and example:** A database stores object metadata and ownership while a bucket stores the file bytes. A successful upload but failed metadata transaction may leave an orphan; deleting metadata before the object can leave a temporary inaccessible blob. Use generated keys, private-by-default policy, lifecycle cleanup, and reconciliation. Demonstrate authorized download and denial for another user, plus recovery from a partially completed upload.

## Presigned URLs

A presigned URL grants temporary permission for a specific object operation without exposing storage credentials. Anyone who obtains the URL may use it until expiry, so it is a bearer capability. **Apply and check:** authorize issuance, scope method and object, use short expiry and expected content constraints, and test that a user cannot request a URL for another user's object.

**Mechanism and example:** The server authorizes a user, then signs a short-lived capability for one object and method; the browser uploads or downloads directly from storage. The URL may leak via logs or referrers and remains usable until expiry unless the object or key changes. Scope content type and size where the provider supports it. Test URL expiry, wrong method, wrong object, and whether a malicious user can request a signature for another tenant's key.

## Seed data

Seed data initializes a development or test environment with known records. It must be deterministic and distinct from real customer data. **Apply and check:** make repeated runs safe, give fixtures clear ownership and cleanup, and ensure production deployment does not accidentally create demo accounts or grant credentials.

**Mechanism and example:** A development database might seed one admin, two tenants, and known orders so tests and demos are repeatable. If the same script runs twice, unique constraints or upsert logic should avoid duplicate records. Seeded credentials must never be reused in production. Separate schema migrations, test fixtures, and demo data so deployment cannot accidentally expose default accounts. Verify clean setup from an empty database.

## Data migration scripts

A data migration changes stored records or schema while preserving required meaning. It can fail partway or take much longer on real volume than on a laptop. **Apply and check:** rehearse on representative data, batch and checkpoint large work, make retries safe, record counts before and after, and prepare a recovery path.

**Mechanism and example:** Converting a free-text state column to a constrained enum may fail on unexpected historical values. First profile real data, define mappings and exceptions, then backfill in batches with checkpoints. A migration should be safe to rerun or clearly detect prior completion. Record counts by old and new state, error samples without sensitive data, duration, and rollback limitations. Test on a representative copy before production execution.

## Zero-downtime migrations

Zero-downtime migration lets old and new application versions coexist while schema changes roll out. A common sequence is expand schema, deploy compatible code, backfill, then contract after old readers are gone. **Apply and check:** test each intermediate state and rollback point; do not remove a column while any supported code still reads it.

**Mechanism and example:** To rename a column, add the new column, deploy code that reads old and new and writes both, backfill historical rows, switch reads to new, then remove old only after no supported code depends on it. This expand-migrate-contract sequence may span several releases. A schema rollback cannot restore data already discarded. Draw the compatibility matrix for old/new app versions against each schema stage and test deployment interruption.

## Soft deletes

A soft delete marks a record inactive instead of physically removing it. It can support recovery or audit, but makes uniqueness, privacy deletion, and ordinary queries more complex. **Apply and check:** define retention and purge rules, exclude deleted rows by default, and test restore, duplicate creation, and downstream copies.

**Mechanism and example:** A `deleted_at` field preserves a record for recovery, but every list query and unique constraint must decide whether tombstones count. A user deletion request may require eventual hard purge, while legal retention may require another rule. Define who can restore, when, and whether dependent records remain. Test normal queries, search indexes, exports, uniqueness of a reused name, and the final purge process.

## Backups

A backup is a recoverable copy of durable data, ideally protected from the same failure that affects the primary. A successful backup job is not proof that data can be restored. **Apply and check:** set recovery point and time objectives, encrypt and retain copies appropriately, and run an isolated restore with application-level integrity checks.

**Mechanism and example:** A nightly full backup gives a worst-case data-loss window near a day, unless transaction logs enable finer recovery. Keeping the backup in the same account and region as production may fail during a broader incident. Specify recovery point objective (RPO), recovery time objective (RTO), encryption, retention, and independent access. A project should include a timed restore result, not merely a screenshot of a successful backup job.

## Point-in-time recovery

Point-in-time recovery uses logs or snapshots to restore a database to a chosen moment before corruption or accidental deletion. It depends on retention, log continuity, and precise time selection. **Apply and check:** verify the configured window, rehearse restoring to a known timestamp, and measure how long the recovery actually takes.

**Mechanism and example:** After an accidental delete at 14:03, transaction logs can restore a copy to 14:02:59 if log retention and continuity permit it. You then need a way to merge or replace data created after that moment. Restoring directly over production can make the incident worse. Rehearse to an isolated database, verify the target record and unaffected transactions, and document how to choose the recovery timestamp.

## Testing backup restores

Restore testing proves that backup files, credentials, procedures, and dependent services can produce a usable system. It should be done away from production to avoid overwriting live data. **Apply and check:** schedule a restore, verify sample records and invariants, document timing and failures, and update the runbook when the procedure changes.

**Mechanism and example:** A backup may be unreadable because encryption keys, credentials, extensions, or application schema are missing. A restore drill discovers those dependencies. Create an isolated environment, recover a recent backup, run integrity queries and a representative application flow, then record data age and elapsed time. Compare results with RPO/RTO. Make cleanup explicit so restored personal data does not persist in test environments longer than allowed.

## Data retention policies

A retention policy says how long each class of data is kept and how it is deleted or archived. Different copies may exist in primary storage, caches, logs, exports, and backups. **Apply and check:** map each copy and purpose, implement expiry or deletion, verify the lifecycle with a test record, and reconcile legal holds or recovery needs with privacy commitments.

**Mechanism and example:** A service might retain active records for the account lifetime, operational logs for weeks, deleted objects for a short recovery window, and backups under a separate schedule. Each duration needs a purpose and deletion mechanism. Provider exports and cached copies are easy to miss. Draw a data lifecycle from collection to purge, test expiry with a synthetic record, and explain legal hold or recovery exceptions accurately.

## Applied case: reserving the final item

An inventory table says one item remains. Two buyers submit an order at the same time. A naive flow reads `quantity = 1` twice, then both write a new order; sequential tests pass while the concurrent invariant fails. A conditional update can reserve stock atomically within the database transaction:

```sql
UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = :product_id AND quantity > 0;
```

The application checks that exactly one row was updated before committing the order. A payment provider call should not be held inside the database lock; payment state needs a separate, reconciled workflow. The report should show the invariant (`quantity >= 0`), transaction boundary, two-client timing diagram, resulting one-success/one-conflict behavior, and how a failed payment releases or expires a reservation. Compare this with a row-lock or serializable approach under the chosen database engine, using its [transaction-isolation documentation](https://www.postgresql.org/docs/current/transaction-iso.html) rather than assuming all SQL engines behave identically.

## Further reading

- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) for concrete concurrency anomalies.
- [PostgreSQL `EXPLAIN`](https://www.postgresql.org/docs/current/sql-explain.html) and [indexes](https://www.postgresql.org/docs/current/indexes.html) for query analysis.
- [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) and [backup and restore](https://www.postgresql.org/docs/current/backup.html) as examples of database-enforced integrity and recovery.
