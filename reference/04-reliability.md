# Reliability, asynchronous work, and distributed systems

Reliability is the ability to deliver an intended user outcome despite ordinary failures and changing load. The terms here are related: retries without idempotency can duplicate work, queues without limits can hide overload, and timeouts without a total budget can make recovery slower.

## Timeouts

A timeout bounds how long an operation may wait for a connection, response, job, or overall request. Without one, a stalled dependency can consume capacity indefinitely. **Apply and check:** give each dependency a limit inside an end-to-end deadline; test a dependency that never responds and verify resources are released and the user receives a useful result.

**Mechanism and example:** A request with a ten-second user deadline should not give three downstream calls ten seconds each; their budgets must fit within the remaining time. Distinguish connection establishment, idle read, total request, and overall workflow deadlines. A timeout should cancel or release work when possible; otherwise the server may continue consuming resources after the client gives up. Show a timeline with the deadline propagated through each dependency and test a stalled call.

## Retries

A retry repeats an operation after a failure that might be temporary, such as a connection reset or provider throttle. It can worsen an outage or duplicate a mutation when the first attempt actually succeeded. **Apply and check:** retry only known transient failures, cap attempts and total elapsed time, and use idempotency for side effects. Test a response lost after successful processing.

**Mechanism and example:** A retry can recover from a brief network loss, but it can multiply load during an outage. If three layers each make three attempts, one user action can produce 27 downstream calls. Choose one layer to own retries, restrict to transient errors, and budget total attempts and time. A lost response after a successful write is especially dangerous; simulate it and show how idempotency prevents a duplicate side effect.

## Exponential backoff

Exponential backoff increases the delay between retries so a struggling dependency has time to recover. Jitter randomizes delays so many clients do not retry together. **Apply and check:** cap both delay and total deadline, honor a provider's `Retry-After` when appropriate, and test that the retry schedule cannot exceed the user-visible operation budget.

**Mechanism and example:** A schedule might wait roughly 100, 200, 400, then 800 milliseconds between attempts, with randomized jitter and a cap. Without randomness, thousands of clients can synchronize their retries after one outage and create new traffic spikes. The provider's `Retry-After` may override a local schedule. In a design, show the formula, maximum attempts, total time budget, and how the client stops when the original user request has expired.

## Idempotency

An idempotent operation has the same intended effect when repeated. For a payment or job submission, a client-supplied idempotency key can tie repeated requests to one durable result. **Apply and check:** store the key and outcome atomically with the state change, define key scope and expiry, and test concurrent duplicates, changed payloads with the same key, and a lost response.

**Mechanism and example:** A client sends `Idempotency-Key: abc` with a payment request. The server atomically associates that key, caller, and request payload with one outcome, so a retry returns the same result instead of charging twice. Reusing a key with a different payload should be rejected. The difficult part is coupling the key record to the side effect without a race. Demonstrate concurrent duplicate requests and a crash between provider success and local acknowledgement.

## Circuit breakers

A circuit breaker stops sending requests to a dependency after repeated failures, then allows limited probes to see whether it recovered. This protects resources and shortens failures when calls would otherwise time out. **Apply and check:** define thresholds and fallback behavior, separate different failure domains, and test open, half-open, and recovered states without masking persistent errors.

**Mechanism and example:** When a provider repeatedly times out, a breaker opens and immediately fails or uses a fallback rather than tying up threads. After a cooldown, a limited probe tests recovery; success closes the breaker. A single global breaker can unnecessarily block healthy regions or operations, while one per request provides no protection. Show the state machine, thresholds, and how metrics distinguish an open breaker from a provider error.

## Graceful degradation and fallbacks

Graceful degradation preserves a reduced but truthful service when a dependency or feature fails. A fallback might use cached data or a simpler provider, but its quality and freshness may differ. **Apply and check:** define when it is allowed, label results honestly, measure use, and test whether it preserves privacy and correctness rather than merely returning a successful status.

**Mechanism and example:** A product search page might show cached results when personalization fails, clearly indicating that results may be less tailored or stale. Returning fabricated success would violate the user contract. Define acceptable degradation before an outage, including freshness and security limits. A fallback should not reuse a private cache across tenants. Test it by disabling the dependency and verifying both the user message and the recorded fallback metric.

## Back pressure

Back pressure prevents a fast producer from overwhelming a slower worker or store. It uses bounded queues, concurrency limits, admission control, or explicit rejection. **Apply and check:** identify the capacity limit for each stage and test sustained overload; verify memory stays bounded and clients receive a clear retry or failure signal rather than an indefinitely growing wait.

**Mechanism and example:** If jobs arrive at 100 per second and workers finish 80, a queue grows by 20 per second until latency or storage becomes unacceptable. A bounded queue can reject or defer new work; a concurrency semaphore protects downstream capacity. The right limit depends on service time and user deadline. Model arrival and processing rates, monitor queue age, and test whether overload produces a fast explicit response rather than memory exhaustion.

## Throttling

Throttling limits the rate or amount of work a caller may consume. It can protect fairness, provider quotas, and cost budgets. **Apply and check:** define the identity and time window used by the limit, enforce it in a shared place across replicas, return predictable `429` behavior where appropriate, and test clock boundaries and concurrent requests.

**Mechanism and example:** A token-bucket limiter can allow short bursts while maintaining an average rate, whereas a fixed window can permit a burst at the boundary between windows. Choose a key such as account plus endpoint cost, not only client IP. Counters must be shared across replicas and use trustworthy identity. Show how a response communicates limit and retry timing, then test simultaneous requests and a busy legitimate tenant.

## Debouncing

Debouncing waits until rapid input stops before running an expensive action, such as search or preview generation. It reduces duplicate work but adds delay. **Apply and check:** choose the delay from user experience and cost measurements, cancel obsolete work, preserve the latest value, and test typing, pause, and immediate-submit behavior.

**Mechanism and example:** A search box waiting 300 milliseconds after the last keystroke may send one query for “database” instead of eight queries for its prefixes. That saves work but delays feedback and may hide a final result if a pending request is not canceled or superseded. Distinguish debouncing from throttling, which runs periodically during continuous input. Test rapid typing, pause, clearing the field, pressing Enter, and out-of-order responses.

## Message queues

A message queue decouples a producer from a worker by storing work for later processing. It can absorb bursts but does not make the work correct automatically. **Apply and check:** define durability, visibility timeout, ordering, retry, duplicate handling, maximum backlog, and what happens when consumers stop. Monitor queue age, not only queue length.

**Mechanism and example:** An API writes a job record and publishes a message; a worker receives it, processes the job, then acknowledges the message. If the worker crashes before acknowledgement, delivery may repeat. A queue's durability, visibility timeout, ordering, and retention differ by product. Document when a job is considered accepted, whether the database write and publish can diverge, and how an outbox or reconciliation process closes that gap.

## Background jobs

A background job performs work outside a synchronous request, often because the work may exceed a response deadline. The caller needs a durable job ID and clear status semantics. **Apply and check:** persist acceptance before returning, authorize status/result access, support cancellation where feasible, and test worker restart, duplicate execution, and job expiry.

**Mechanism and example:** Generating a report may take minutes, so an API returns `202 Accepted` and a job ID rather than holding an HTTP connection. The job state might move through queued, running, succeeded, failed, and canceled. Users need authorized status and results, while operators need retry and stuck-job handling. Show state transitions and identify which are atomic. Test a worker crash after result creation but before marking success.

## Cron jobs

A cron job runs on a schedule, such as daily reconciliation. Schedules can be missed, repeated, or shifted by daylight saving time. **Apply and check:** define the time zone and catch-up behavior, make each run idempotent, prevent unsafe overlap, and alert when expected work does not finish.

**Mechanism and example:** A daily invoice reconciliation at 02:00 local time may run twice or never during daylight-saving changes. Scheduling in UTC avoids some ambiguity, but business rules may require a named local zone. A leader election or idempotent work key can prevent overlap. Describe missed-run catch-up, maximum duration, and alerts. Test running the same schedule twice and verify that financial or data effects happen once.

## Event-driven architecture

Event-driven architecture lets components react to facts that have already occurred, such as an order being paid. It can decouple teams but adds asynchronous consistency and replay complexity. **Apply and check:** define event names and ownership, publish durably with the state change, version schemas, and document which consumer owns each side effect.

**Mechanism and example:** After an order transaction commits, an `OrderPaid` event can trigger email and analytics consumers. Publishing before commit risks notifying about an order that rolls back; publishing after commit without an outbox risks losing the event. Events should describe facts, not hidden RPC commands, and consumers must handle duplicates. Explain event schema, ownership, versioning, outbox or equivalent consistency pattern, and how failed consumers recover.

## Pub/Sub

Publish/subscribe distributes a message to one or more subscribers without the publisher calling each one directly. Different brokers provide different ordering, retention, and delivery guarantees. **Apply and check:** state what happens on duplicate, delayed, missing, and out-of-order messages; test replay and lag, and restrict who may publish or subscribe.

**Mechanism and example:** A publisher emits one event and separate subscribers update a search index, notify users, and write analytics. Each subscriber can lag or fail independently, so the publisher cannot assume all effects completed immediately. Broker ordering may be per partition or key rather than global. Define replay, retention, dead-letter, and access permissions, and show the user-visible state while derived views are still catching up.

## Dead-letter queues

A dead-letter queue holds messages that could not be processed after a defined retry policy. It prevents one poison item from blocking normal work, but unreviewed dead letters become hidden data loss. **Apply and check:** record failure reason without sensitive content, alert on arrivals, define retention and replay ownership, and test a permanently malformed event.

**Mechanism and example:** A message with an invalid schema repeatedly fails processing, so after a bounded number of attempts it moves to a dead-letter store. This protects the main queue but does not complete the business operation. An owner must inspect, fix, and safely replay or discard it. Show what diagnostic fields are retained, how sensitive payloads are protected, and an alert threshold based on dead-letter age and count.

## At-least-once delivery

At-least-once delivery means a message is retried until acknowledged, so consumers must expect duplicates. It does not promise ordering or exactly one side effect. **Apply and check:** attach stable event IDs, deduplicate where a side effect occurs, and test a worker crash after writing data but before acknowledging the message.

**Mechanism and example:** A broker redelivers a message when it cannot confirm acknowledgement, even if the consumer completed its database write. Therefore “received once” and “effect once” are different properties. Store a processed event ID in the same transaction as the effect when feasible, or make the effect naturally idempotent. Demonstrate a crash at the acknowledgement boundary and show the second delivery leaves state unchanged.

## Distributed locks

A distributed lock coordinates work across processes or machines. It is harder than an in-process mutex because owners can pause, crash, or lose the lock while still running. **Apply and check:** prefer database uniqueness or atomic updates first; if a lock is necessary, define lease expiry and fencing, then test stale workers and lock loss.

**Mechanism and example:** A worker may acquire a lease to run a scheduled job, pause for a long garbage collection, and continue after its lease expired and another worker took over. A fencing token lets the protected resource reject writes from the stale worker. Locks are not a substitute for database constraints when the invariant is uniqueness. Compare a lease design with an atomic update and explain which failure modes each handles.

## Eventual consistency

Eventual consistency means a write may take time to appear in every read path, replica, or derived view. The system must define what users see during that interval. **Apply and check:** document expected lag, expose pending states when relevant, reconcile derived data, and test a read immediately after a write as well as after a delay.

**Mechanism and example:** A profile edit commits to the primary database, but a read replica or search index may still show the old value for several seconds. The product can route immediate reads to the primary, show a pending state, or accept the lag if it is harmless. State a measured lag budget and reconciliation strategy. Test read-after-write behavior and what happens if the update event is permanently lost.

## Race conditions

A race condition occurs when the result depends on the timing of concurrent operations. A common example is two requests both checking that a name is free, then both inserting it. **Apply and check:** move invariants to an atomic database operation or constraint, test simultaneous requests, and inspect behavior across multiple processes rather than only one local thread.

**Mechanism and example:** Two requests both read `stock=1`, both decide to sell one unit, and both write `stock=0`, overselling unless the check and decrement are atomic. A constraint, conditional update, lock, or suitable transaction isolation can protect the invariant. A unit test running sequential calls will miss it. Use a concurrent integration test and show the expected one-success, one-conflict outcome.

## Concurrency

Concurrency lets multiple operations make progress during the same period. More concurrency can improve throughput until shared resources saturate, after which latency and failure rise. **Apply and check:** set explicit limits for workers, connections, and expensive tasks; measure throughput, tail latency, and memory at increasing load.

**Mechanism and example:** More workers can increase throughput while the service has spare capacity, but after database connections or CPU saturate, queueing raises p95 latency. A concurrency limit is both a performance and safety control. Derive a starting bound from measured service time and resource use, then load test. Explain which state is shared, how races are prevented, and whether the limit applies per instance or globally.

## `async`/`await`

`async`/`await` structures asynchronous code so it can wait for I/O without blocking an event loop. It does not turn CPU-heavy or synchronous library calls into non-blocking work. **Apply and check:** await actual asynchronous operations, move blocking work to suitable workers, handle cancellation, and test many concurrent slow I/O requests.

**Mechanism and example:** An `await` on a real asynchronous network call yields control so other requests can run; calling a synchronous image parser inside the same coroutine blocks the loop. Cancellation also matters when a client disconnects or a deadline expires. Use asynchronous APIs for I/O and a bounded worker pool for blocking tasks. Demonstrate latency with many concurrent slow requests and compare it to a blocking implementation.

## Event loop

An event loop schedules callbacks and suspended tasks on a thread, usually to handle many I/O-bound operations. One blocking call can delay every task on that loop. **Apply and check:** profile loop lag, avoid synchronous network/file/CPU work in handlers, and bound work moved to executors so the bottleneck is not merely relocated.

**Mechanism and example:** The event loop repeatedly runs ready callbacks and resumes coroutines whose awaited I/O completed. A five-second blocking function stalls every other task on that loop, even if only one request invoked it. Offloading work can help, but an unbounded thread pool just moves overload elsewhere. Show an event-loop lag metric and a test where one slow operation does not delay unrelated lightweight requests beyond the documented budget.

## Blocking vs. non-blocking I/O

Blocking I/O holds a thread until an operation finishes; non-blocking I/O lets it perform other work while waiting. Either can be appropriate depending on simplicity and expected concurrency. **Apply and check:** choose based on workload and runtime, then measure thread use and latency under slow dependencies. An async function wrapping blocking I/O remains blocking.

**Mechanism and example:** A blocking database driver holds one thread while waiting for a result; a non-blocking driver can multiplex many waits through an event loop. The non-blocking version may be more complex and still needs a bound on outstanding work. For low concurrency, a simple thread-per-request service may be adequate. Compare measured thread count, memory, and latency under slow database responses before choosing a programming model.

## Streaming large files

Streaming transfers or processes a file in chunks instead of keeping the entire content in memory. It reduces peak memory but requires careful size limits and cleanup on cancellation. **Apply and check:** bound bytes and duration, validate content as it arrives, close handles on failure, and test a client disconnect during transfer.

**Mechanism and example:** Reading a 2 GB upload into memory can crash a worker; reading bounded chunks keeps memory nearly constant. Streaming does not remove the need for a total byte limit, content validation, or cleanup of partially written objects. Back pressure should stop reading when storage is slow. Test client disconnect, a limit crossed midstream, and a parser failure, then verify temporary data and handles are released.

## Batch processing

Batch processing groups many items into one operation to reduce overhead or improve hardware use. Large batches can increase wait time, memory, and blast radius when one item fails. **Apply and check:** choose size from measurements, define partial-failure semantics, preserve item identity, and test a malformed item in the middle of a batch.

**Mechanism and example:** Sending 100 records to a provider in one call can reduce fixed overhead, but one bad record may reject the whole batch. Larger batches may improve throughput while worsening per-item latency and memory use. Choose size from measurements and define partial-success semantics. Include an item identifier in results so retries can target only failed records. Test empty, full, and mixed-success batches without losing or duplicating work.

## Microservices

Microservices split a system into independently deployable services with network contracts. They can help separate ownership or scaling needs but introduce latency, observability, and consistency work. **Apply and check:** define a real boundary and owner before splitting, quantify communication cost, and plan failure and versioning between services.

**Mechanism and example:** Separating billing and catalog into services can let them deploy and scale independently, but each interaction now crosses a network and may fail between commits. Teams need owned APIs, tracing, versioning, and a consistency plan. A microservice boundary should align with business ownership and data responsibility, not merely one table per service. Present the before-and-after dependency graph and quantify the operational cost of the split.

## Monolith

A monolith packages several capabilities into one deployable application. It can be simple to test and operate while remaining internally modular. **Apply and check:** keep domain boundaries and interfaces clear, avoid shared mutable state across unrelated modules, and split only when measured team or scaling pressure justifies it.

**Mechanism and example:** A modular monolith can keep billing, accounts, and reporting as separate internal modules while deploying one process. In-process calls and one transaction boundary simplify many workflows. The risk is uncontrolled imports and shared tables that erase module ownership. Define module APIs and tests, measure build and deployment pressure, and split only when independent scaling or team autonomy has a documented benefit.

## Service discovery

Service discovery lets a client find a service instance by a logical name rather than a fixed machine address. The platform may provide DNS, registry, or routing support. **Apply and check:** use the deployment platform's supported mechanism, authenticate service-to-service calls, and test instance replacement, stale endpoints, and DNS or registry failure.

**Mechanism and example:** Instead of hardcoding a server IP, a client calls a logical service name that resolves to healthy instances through DNS or a platform registry. The result can become stale during rollout, so clients need connection timeouts and retry behavior. Discovery alone does not authenticate the service; TLS or platform identity provides that boundary. Test an instance replacement and verify calls migrate without manual configuration edits.

## Applied case: reliable job submission

A user asks a service to generate an archive. The API validates the request, writes a job record, and returns its ID. If the server returns success before the job is durable, a crash can lose accepted work. If a worker processes the job but crashes before acknowledging the queue message, the message may be delivered again. A robust design separates acceptance, processing, and completion and makes each transition idempotent.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Durable store
    participant R as Outbox relay
    participant Q as Queue
    participant W as Worker
    C->>A: Submit request with idempotency key
    A->>D: Atomically record request, job, and outbox event
    A-->>C: 202 + job ID
    R->>D: Read unpublished outbox event
    R->>Q: Publish job
    R->>D: Mark event published
    Q->>W: Deliver job
    W->>D: Claim and record result idempotently
    W-->>Q: Acknowledge after durable effect
```

The project should define what happens if publishing fails after the database commit, if delivery repeats, if processing exceeds its deadline, and if the user cancels. Monitor queue age and dead letters, not only worker uptime. A retry policy must stay within a total budget; [Google SRE's cascading-failure discussion](https://sre.google/sre-book/addressing-cascading-failures/) explains why unbounded retries can worsen an outage.

## Further reading

- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) for defining user-centered reliability goals.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) for idempotent methods and safe retry assumptions.
- [OpenTelemetry observability primer](https://opentelemetry.io/docs/concepts/observability-primer/) for tracing work across components.
- [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) for retry and overload behavior.
- [Microsoft's Idempotent Consumer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer) for duplicate message handling.
