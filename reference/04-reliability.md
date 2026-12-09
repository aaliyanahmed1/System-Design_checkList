# Reliability, asynchronous work, and distributed systems

Reliability is the ability to deliver an intended user outcome despite ordinary failures and changing load. The terms here are related: retries without idempotency can duplicate work, queues without limits can hide overload, and timeouts without a total budget can make recovery slower.

## Timeouts

A timeout bounds how long an operation may wait for a connection, response, job, or overall request. Without one, a stalled dependency can consume capacity indefinitely. **Apply and check:** give each dependency a limit inside an end-to-end deadline; test a dependency that never responds and verify resources are released and the user receives a useful result.

## Retries

A retry repeats an operation after a failure that might be temporary, such as a connection reset or provider throttle. It can worsen an outage or duplicate a mutation when the first attempt actually succeeded. **Apply and check:** retry only known transient failures, cap attempts and total elapsed time, and use idempotency for side effects. Test a response lost after successful processing.

## Exponential backoff

Exponential backoff increases the delay between retries so a struggling dependency has time to recover. Jitter randomizes delays so many clients do not retry together. **Apply and check:** cap both delay and total deadline, honor a provider's `Retry-After` when appropriate, and test that the retry schedule cannot exceed the user-visible operation budget.

## Idempotency

An idempotent operation has the same intended effect when repeated. For a payment or job submission, a client-supplied idempotency key can tie repeated requests to one durable result. **Apply and check:** store the key and outcome atomically with the state change, define key scope and expiry, and test concurrent duplicates, changed payloads with the same key, and a lost response.

## Circuit breakers

A circuit breaker stops sending requests to a dependency after repeated failures, then allows limited probes to see whether it recovered. This protects resources and shortens failures when calls would otherwise time out. **Apply and check:** define thresholds and fallback behavior, separate different failure domains, and test open, half-open, and recovered states without masking persistent errors.

## Graceful degradation and fallbacks

Graceful degradation preserves a reduced but truthful service when a dependency or feature fails. A fallback might use cached data or a simpler provider, but its quality and freshness may differ. **Apply and check:** define when it is allowed, label results honestly, measure use, and test whether it preserves privacy and correctness rather than merely returning a successful status.

## Back pressure

Back pressure prevents a fast producer from overwhelming a slower worker or store. It uses bounded queues, concurrency limits, admission control, or explicit rejection. **Apply and check:** identify the capacity limit for each stage and test sustained overload; verify memory stays bounded and clients receive a clear retry or failure signal rather than an indefinitely growing wait.

## Throttling

Throttling limits the rate or amount of work a caller may consume. It can protect fairness, provider quotas, and cost budgets. **Apply and check:** define the identity and time window used by the limit, enforce it in a shared place across replicas, return predictable `429` behavior where appropriate, and test clock boundaries and concurrent requests.

## Debouncing

Debouncing waits until rapid input stops before running an expensive action, such as search or preview generation. It reduces duplicate work but adds delay. **Apply and check:** choose the delay from user experience and cost measurements, cancel obsolete work, preserve the latest value, and test typing, pause, and immediate-submit behavior.

## Message queues

A message queue decouples a producer from a worker by storing work for later processing. It can absorb bursts but does not make the work correct automatically. **Apply and check:** define durability, visibility timeout, ordering, retry, duplicate handling, maximum backlog, and what happens when consumers stop. Monitor queue age, not only queue length.

## Background jobs

A background job performs work outside a synchronous request, often because the work may exceed a response deadline. The caller needs a durable job ID and clear status semantics. **Apply and check:** persist acceptance before returning, authorize status/result access, support cancellation where feasible, and test worker restart, duplicate execution, and job expiry.

## Cron jobs

A cron job runs on a schedule, such as daily reconciliation. Schedules can be missed, repeated, or shifted by daylight saving time. **Apply and check:** define the time zone and catch-up behavior, make each run idempotent, prevent unsafe overlap, and alert when expected work does not finish.

## Event-driven architecture

Event-driven architecture lets components react to facts that have already occurred, such as an order being paid. It can decouple teams but adds asynchronous consistency and replay complexity. **Apply and check:** define event names and ownership, publish durably with the state change, version schemas, and document which consumer owns each side effect.

## Pub/Sub

Publish/subscribe distributes a message to one or more subscribers without the publisher calling each one directly. Different brokers provide different ordering, retention, and delivery guarantees. **Apply and check:** state what happens on duplicate, delayed, missing, and out-of-order messages; test replay and lag, and restrict who may publish or subscribe.

## Dead-letter queues

A dead-letter queue holds messages that could not be processed after a defined retry policy. It prevents one poison item from blocking normal work, but unreviewed dead letters become hidden data loss. **Apply and check:** record failure reason without sensitive content, alert on arrivals, define retention and replay ownership, and test a permanently malformed event.

## At-least-once delivery

At-least-once delivery means a message is retried until acknowledged, so consumers must expect duplicates. It does not promise ordering or exactly one side effect. **Apply and check:** attach stable event IDs, deduplicate where a side effect occurs, and test a worker crash after writing data but before acknowledging the message.

## Distributed locks

A distributed lock coordinates work across processes or machines. It is harder than an in-process mutex because owners can pause, crash, or lose the lock while still running. **Apply and check:** prefer database uniqueness or atomic updates first; if a lock is necessary, define lease expiry and fencing, then test stale workers and lock loss.

## Eventual consistency

Eventual consistency means a write may take time to appear in every read path, replica, or derived view. The system must define what users see during that interval. **Apply and check:** document expected lag, expose pending states when relevant, reconcile derived data, and test a read immediately after a write as well as after a delay.

## Race conditions

A race condition occurs when the result depends on the timing of concurrent operations. A common example is two requests both checking that a name is free, then both inserting it. **Apply and check:** move invariants to an atomic database operation or constraint, test simultaneous requests, and inspect behavior across multiple processes rather than only one local thread.

## Concurrency

Concurrency lets multiple operations make progress during the same period. More concurrency can improve throughput until shared resources saturate, after which latency and failure rise. **Apply and check:** set explicit limits for workers, connections, and expensive tasks; measure throughput, tail latency, and memory at increasing load.

## `async`/`await`

`async`/`await` structures asynchronous code so it can wait for I/O without blocking an event loop. It does not turn CPU-heavy or synchronous library calls into non-blocking work. **Apply and check:** await actual asynchronous operations, move blocking work to suitable workers, handle cancellation, and test many concurrent slow I/O requests.

## Event loop

An event loop schedules callbacks and suspended tasks on a thread, usually to handle many I/O-bound operations. One blocking call can delay every task on that loop. **Apply and check:** profile loop lag, avoid synchronous network/file/CPU work in handlers, and bound work moved to executors so the bottleneck is not merely relocated.

## Blocking vs. non-blocking I/O

Blocking I/O holds a thread until an operation finishes; non-blocking I/O lets it perform other work while waiting. Either can be appropriate depending on simplicity and expected concurrency. **Apply and check:** choose based on workload and runtime, then measure thread use and latency under slow dependencies. An async function wrapping blocking I/O remains blocking.

## Streaming large files

Streaming transfers or processes a file in chunks instead of keeping the entire content in memory. It reduces peak memory but requires careful size limits and cleanup on cancellation. **Apply and check:** bound bytes and duration, validate content as it arrives, close handles on failure, and test a client disconnect during transfer.

## Batch processing

Batch processing groups many items into one operation to reduce overhead or improve hardware use. Large batches can increase wait time, memory, and blast radius when one item fails. **Apply and check:** choose size from measurements, define partial-failure semantics, preserve item identity, and test a malformed item in the middle of a batch.

## Microservices

Microservices split a system into independently deployable services with network contracts. They can help separate ownership or scaling needs but introduce latency, observability, and consistency work. **Apply and check:** define a real boundary and owner before splitting, quantify communication cost, and plan failure and versioning between services.

## Monolith

A monolith packages several capabilities into one deployable application. It can be simple to test and operate while remaining internally modular. **Apply and check:** keep domain boundaries and interfaces clear, avoid shared mutable state across unrelated modules, and split only when measured team or scaling pressure justifies it.

## Service discovery

Service discovery lets a client find a service instance by a logical name rather than a fixed machine address. The platform may provide DNS, registry, or routing support. **Apply and check:** use the deployment platform's supported mechanism, authenticate service-to-service calls, and test instance replacement, stale endpoints, and DNS or registry failure.

## Further reading

- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) for defining user-centered reliability goals.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) for idempotent methods and safe retry assumptions.
- [OpenTelemetry observability primer](https://opentelemetry.io/docs/concepts/observability-primer/) for tracing work across components.
