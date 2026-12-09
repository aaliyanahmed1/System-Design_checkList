# Observability and performance engineering

Observability is the ability to understand a running system from its outputs. It is useful when it connects a user-visible symptom to a request, component, release, and cause. Performance claims need representative input, concurrency, and percentile measurements rather than a single fast local run.

## Logging

Logging records discrete events and context for diagnosis or audit. A useful log states what operation happened and its outcome without dumping secret or personal data. **Apply and check:** log at meaningful decision points, include a request or trace ID, and verify error paths produce enough context to debug while respecting retention and access rules.

## Structured logging

Structured logs use machine-readable fields rather than free-form text alone, making it easier to filter and correlate events. Typical fields are timestamp, severity, service, operation, request ID, and safe error code. **Apply and check:** keep field names stable, avoid unbounded or sensitive values, and run a query that follows one failed request through all components.

## Log levels

Log levels classify the urgency and detail of events. Debug is diagnostic, info describes normal milestones, warning signals degraded or unexpected behavior, and error indicates failed work. **Apply and check:** keep routine traffic out of error alerts, ensure exceptions are not logged repeatedly at every layer, and verify the chosen level is useful in production.

## PII in logs

Personally identifiable information in logs can expand privacy exposure and make deletion difficult. Full request bodies, tokens, addresses, and URLs may contain sensitive data even when the log line seems operational. **Apply and check:** inventory fields, redact or omit sensitive values at source, limit access and retention, and test logs from both success and failure paths.

## Log retention

Retention sets how long logs remain available for operations, security, and legal needs. Longer retention raises cost and privacy exposure; shorter retention can hinder investigations. **Apply and check:** classify log streams, define duration and access by purpose, automate expiry, and confirm backups and exports do not silently keep logs longer.

## Correlation IDs

A correlation ID links records about one request or workflow across services and queues. It is a diagnostic identifier, not a secret or authorization credential. **Apply and check:** create or validate it at ingress, propagate it to downstream work and errors, and confirm one ID can trace a failed operation without including personal information in the ID.

## Metrics

Metrics are numerical measurements over time, such as request rate, error rate, latency, backlog, and resource saturation. They show trends but not every request detail. **Apply and check:** define units and labels, avoid user IDs or other high-cardinality dimensions, and verify counters and histograms match observed behavior under a controlled test.

## Dashboards

A dashboard presents measurements so operators can see service health and investigate changes. A wall of charts without a decision path is less useful than a few user-centered indicators. **Apply and check:** show latency percentiles, errors, capacity, queue age, and recent releases where relevant; test whether a responder can identify impact and likely cause quickly.

## Monitoring

Monitoring evaluates signals to detect conditions requiring attention. It includes internal metrics and external probes. **Apply and check:** alert on sustained user impact or error-budget burn, define an owner and response, and test that a real failure triggers the right notification without flooding the team.

## Uptime monitoring

Uptime monitoring probes a service from outside the process or region to see whether a user-facing endpoint responds. A green health endpoint does not prove every feature works. **Apply and check:** include a safe representative transaction where justified, probe from relevant locations, and test that a failed dependency changes the observed result.

## Alerting

Alerting routes a detected condition to a person or system. A good page is actionable, timely, and tied to impact; low-priority trends can wait for review. **Apply and check:** define threshold, evaluation window, destination, escalation, and runbook, then simulate a failure and measure alert delay and false positives.

## Distributed tracing

Tracing follows an operation through services and asynchronous stages using spans with timing and relationships. It helps locate where time or failure occurred but requires consistent context propagation. **Apply and check:** trace one request through ingress, worker, data store, and provider calls; sample intelligently and remove sensitive attributes.

## Error tracking

Error tracking groups exceptions and associates them with release and request context. It should make a failure actionable without uploading raw sensitive payloads. **Apply and check:** verify grouping, redaction, source maps where relevant, ownership, and whether a resolved issue reopens when it recurs.

## Observability

Observability combines logs, metrics, traces, and known release state to answer questions about a running system. Collecting all signals is not the goal; answering operational questions is. **Apply and check:** choose a user journey, induce a safe failure, and see whether the available evidence identifies the affected requests and failing dependency.

## Debugging

Debugging is a disciplined search for the cause of observed behavior. Start by reproducing the smallest safe case and separating symptoms from hypotheses. **Apply and check:** inspect inputs, state transitions, and recent changes before editing code, then verify the fix with a regression test or operational observation appropriate to the failure.

## Profiling

Profiling measures where time, CPU, memory, or allocations are spent. It prevents optimizing code that is not the bottleneck. **Apply and check:** use representative inputs and concurrency, capture a baseline, change one factor, and compare both average and tail behavior with the same measurement conditions.

## Memory leaks

A memory leak is memory retained after its useful lifetime, causing long-running process growth or eventual exhaustion. Caches without limits can look similar. **Apply and check:** run sustained workload, observe resident and accelerator memory after garbage collection or idle periods, identify retained objects, and confirm that the fix stabilizes memory without harming throughput.

## Performance budgets

A performance budget is an explicit maximum for latency, transfer size, memory, or cost and sometimes a minimum for quality. It turns vague “fast enough” claims into testable criteria. **Apply and check:** set budgets for representative user journeys, cold and warm paths, and target devices; fail or review a change when a meaningful budget regresses.

## Load testing

Load testing sends controlled traffic to measure behavior as concurrency or rate rises. It reveals saturation, queueing, and tail latency rather than only single-request speed. **Apply and check:** use realistic data and arrival patterns, increase load gradually, monitor dependencies and costs, and stop at a safe threshold. Report p95/p99, errors, and recovery after load falls.

## Time zones

A time zone maps a local civil time to UTC under rules that may change for daylight saving time. A bare local timestamp can be ambiguous or nonexistent. **Apply and check:** store timezone-aware instants, preserve the user's chosen zone for schedules, define how ambiguous times are handled, and test transitions and cross-region reporting.

## Character encoding

Character encoding maps text characters to bytes. UTF-8 is the common interchange choice, but a file or external API may use another encoding. **Apply and check:** declare encoding at boundaries, test non-ASCII names and emoji, reject malformed byte sequences deliberately, and avoid double-encoding or lossy conversion.

## ISO 8601 timestamps

ISO 8601 provides a standard notation for dates and times, often with an explicit UTC offset. It reduces locale ambiguity in APIs and logs. **Apply and check:** emit an offset or `Z` for instants, document precision and field meaning, and test parsing across time zones and daylight saving boundaries.

## Floating-point errors

Binary floating-point cannot represent many decimal fractions exactly, and accumulated operations may differ slightly across execution paths. Exact equality is often inappropriate for measured values. **Apply and check:** choose tolerance and rounding based on domain units, test boundary values, and use decimal or integer arithmetic for money and other exact quantities.

## Money handling

Money requires explicit currency, exact arithmetic, rounding rules, and an auditable history. A floating-point amount can create subtle billing errors. **Apply and check:** use integer minor units or a decimal type, define currency and precision, record immutable ledger events and reversals, and reconcile balances against the payment provider.

## Further reading

- [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/) for traces, metrics, and logs.
- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) for user-centered indicators.
- [Python logging documentation](https://docs.python.org/3/howto/logging.html) as a practical logging reference.
