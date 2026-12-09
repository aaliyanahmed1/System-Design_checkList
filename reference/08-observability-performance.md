# Observability and performance engineering

Observability is the ability to understand a running system from its outputs. It is useful when it connects a user-visible symptom to a request, component, release, and cause. Performance claims need representative input, concurrency, and percentile measurements rather than a single fast local run.

## Logging

Logging records discrete events and context for diagnosis or audit. A useful log states what operation happened and its outcome without dumping secret or personal data. **Apply and check:** log at meaningful decision points, include a request or trace ID, and verify error paths produce enough context to debug while respecting retention and access rules.

**Mechanism and example:** When a checkout request fails, log an event such as operation, safe error category, request ID, and elapsed time rather than the entire payment payload. Logs are discrete records and can explain what happened within one request, but they are expensive and risky when unbounded. Choose decision points deliberately, define retention and access, and demonstrate that a failed request can be followed without exposing credentials or customer content.

## Structured logging

Structured logs use machine-readable fields rather than free-form text alone, making it easier to filter and correlate events. Typical fields are timestamp, severity, service, operation, request ID, and safe error code. **Apply and check:** keep field names stable, avoid unbounded or sensitive values, and run a query that follows one failed request through all components.

**Mechanism and example:** A JSON log with fields `timestamp`, `level`, `service`, `request_id`, and `error_code` can be searched consistently across deployments, unlike prose with changing phrasing. Schema discipline matters: one team using `traceId` and another `trace_id` breaks joins. Keep high-cardinality or personal values out of indexed fields. Show a query that finds all stages of one failure and confirm clocks and time zones are consistent.

## Log levels

Log levels classify the urgency and detail of events. Debug is diagnostic, info describes normal milestones, warning signals degraded or unexpected behavior, and error indicates failed work. **Apply and check:** keep routine traffic out of error alerts, ensure exceptions are not logged repeatedly at every layer, and verify the chosen level is useful in production.

**Mechanism and example:** A normal retry may merit info or warning, while a final failed user operation merits error. Logging every failed attempt as an error can trigger multiple alerts for one incident; logging all exceptions as debug hides important failures. Define levels from the service's response and operational action, not from how dramatic the exception text looks. Review a trace with retries and count how many pages or tickets it would produce.

## PII in logs

Personally identifiable information in logs can expand privacy exposure and make deletion difficult. Full request bodies, tokens, addresses, and URLs may contain sensitive data even when the log line seems operational. **Apply and check:** inventory fields, redact or omit sensitive values at source, limit access and retention, and test logs from both success and failure paths.

**Mechanism and example:** A URL can include a reset token, an IP address may be personal data under applicable rules, and a serialized request may contain health or financial information. Redaction after ingestion can be too late if raw events are already copied. Minimize at the source, use safe allowlisted fields, and restrict log access. Trigger an error with synthetic sensitive input and inspect every logging and error-tracking destination for leakage.

## Log retention

Retention sets how long logs remain available for operations, security, and legal needs. Longer retention raises cost and privacy exposure; shorter retention can hinder investigations. **Apply and check:** classify log streams, define duration and access by purpose, automate expiry, and confirm backups and exports do not silently keep logs longer.

**Mechanism and example:** Application debug logs may be useful for days, security audit events for longer, and raw request payloads perhaps should not be kept at all. A single indefinite retention setting increases privacy and cost exposure. Define purpose and expiry per stream, include backups and exported archives, and test automated deletion. Explain how incident legal holds are handled separately from ordinary retention without promising instant deletion from immutable backups.

## Correlation IDs

A correlation ID links records about one request or workflow across services and queues. It is a diagnostic identifier, not a secret or authorization credential. **Apply and check:** create or validate it at ingress, propagate it to downstream work and errors, and confirm one ID can trace a failed operation without including personal information in the ID.

**Mechanism and example:** An ingress service generates a request ID, adds it to a queued job, and the worker includes it in logs and result metadata. This connects synchronous and asynchronous stages without logging the user's identity everywhere. Accepting an arbitrary huge ID from a caller can pollute logs, so validate or replace it. Show a sample trace from API error to provider timeout using one ID and note where a new child operation starts.

## Metrics

Metrics are numerical measurements over time, such as request rate, error rate, latency, backlog, and resource saturation. They show trends but not every request detail. **Apply and check:** define units and labels, avoid user IDs or other high-cardinality dimensions, and verify counters and histograms match observed behavior under a controlled test.

**Mechanism and example:** A counter records total requests, a histogram records latency distribution, and a gauge reports current queue depth. Labels such as endpoint and status class help analysis, but user ID creates unbounded cardinality and cost. Define units, aggregation, and sampling, then compare metrics with a controlled batch of requests. A low average latency can hide a severe p99 problem, so measure distributions and user impact.

## Dashboards

A dashboard presents measurements so operators can see service health and investigate changes. A wall of charts without a decision path is less useful than a few user-centered indicators. **Apply and check:** show latency percentiles, errors, capacity, queue age, and recent releases where relevant; test whether a responder can identify impact and likely cause quickly.

**Mechanism and example:** A service overview might show request volume, successful user journeys, p95 latency, error budget, queue age, and recent deployments. Group related charts so a responder can move from symptom to likely cause. A dashboard should not require manually combining incompatible time windows or units. Give a reviewer a simulated incident and see whether they can identify affected users and the responsible dependency within a reasonable time.

## Monitoring

Monitoring evaluates signals to detect conditions requiring attention. It includes internal metrics and external probes. **Apply and check:** alert on sustained user impact or error-budget burn, define an owner and response, and test that a real failure triggers the right notification without flooding the team.

**Mechanism and example:** Internal monitoring may show CPU and error rate while a synthetic external transaction catches a broken DNS record or login flow. Neither is complete alone. Alerts should be based on meaningful sustained conditions with owner and runbook, not every metric spike. Model how the system detects an outage, route a test notification, and compare detection time to the stated incident response target.

## Uptime monitoring

Uptime monitoring probes a service from outside the process or region to see whether a user-facing endpoint responds. A green health endpoint does not prove every feature works. **Apply and check:** include a safe representative transaction where justified, probe from relevant locations, and test that a failed dependency changes the observed result.

**Mechanism and example:** A simple `/health` endpoint can return `200` while checkout is broken, so probe design should align with what users need. A synthetic transaction may provide stronger evidence but must be safe, cheap, and isolated from real customer data. Probe from more than one location when availability across regions matters. Test a DNS failure, TLS failure, application crash, and critical dependency failure to see which probes detect each.

## Alerting

Alerting routes a detected condition to a person or system. A good page is actionable, timely, and tied to impact; low-priority trends can wait for review. **Apply and check:** define threshold, evaluation window, destination, escalation, and runbook, then simulate a failure and measure alert delay and false positives.

**Mechanism and example:** A single 500 response should not wake an engineer, but a sustained rise in failed checkouts may. Multi-window error-budget alerts can balance fast detection with false positives. Each alert needs a clear owner, severity, context, and action path. Simulate the threshold, verify delivery and escalation, then inspect whether the signal resolves when the service recovers. Retire alerts that repeatedly fire without useful action.

## Distributed tracing

Tracing follows an operation through services and asynchronous stages using spans with timing and relationships. It helps locate where time or failure occurred but requires consistent context propagation. **Apply and check:** trace one request through ingress, worker, data store, and provider calls; sample intelligently and remove sensitive attributes.

**Mechanism and example:** A trace can show a 1.2-second request spending 900 milliseconds waiting for a provider and 200 milliseconds in a database query. Spans need parent-child relationships and propagated context through queues. Sampling controls cost but may miss rare failures if applied indiscriminately. Present a trace of a representative user action, correlate it with logs and metrics, and ensure span attributes do not contain secrets or personal data.

## Error tracking

Error tracking groups exceptions and associates them with release and request context. It should make a failure actionable without uploading raw sensitive payloads. **Apply and check:** verify grouping, redaction, source maps where relevant, ownership, and whether a resolved issue reopens when it recurs.

**Mechanism and example:** An error tracker groups repeated exceptions from the same code path and marks which release introduced them. Poor grouping may merge unrelated failures or create a new issue for every variable value. Source maps and release identifiers improve diagnosis, but uploaded payloads may expose user data. Trigger a synthetic exception, verify grouping, ownership, redaction, and whether the team can link it back to a user-facing request ID.

## Observability

Observability combines logs, metrics, traces, and known release state to answer questions about a running system. Collecting all signals is not the goal; answering operational questions is. **Apply and check:** choose a user journey, induce a safe failure, and see whether the available evidence identifies the affected requests and failing dependency.

**Mechanism and example:** Observability is proven by answering an unexpected question, such as “why did report generation slow only for large files after yesterday's deploy?” Logs may show stage errors, metrics show size-dependent latency, traces locate the bottleneck, and release data links it to a change. Collecting more data is not always better; choose signals that explain user outcomes. Run an incident exercise and note which question the existing telemetry cannot answer.

## Debugging

Debugging is a disciplined search for the cause of observed behavior. Start by reproducing the smallest safe case and separating symptoms from hypotheses. **Apply and check:** inspect inputs, state transitions, and recent changes before editing code, then verify the fix with a regression test or operational observation appropriate to the failure.

**Mechanism and example:** Start with the exact symptom and reproduction conditions, then form hypotheses that can be falsified. If an API returns `403`, inspect identity, resource ownership, and policy evaluation before changing CORS or hiding the error. Change one cause at a time and preserve a regression case. A project report should separate observed evidence, hypothesis, experiment, and confirmed fix rather than presenting a guess as a root cause.

## Profiling

Profiling measures where time, CPU, memory, or allocations are spent. It prevents optimizing code that is not the bottleneck. **Apply and check:** use representative inputs and concurrency, capture a baseline, change one factor, and compare both average and tail behavior with the same measurement conditions.

**Mechanism and example:** A profile may show that serialization uses 60% of CPU while database queries use little time, contradicting an initial assumption that SQL is slow. Measure wall time as well as CPU because waiting is different from computation. Warm-up, input shape, and concurrency affect results. Record baseline, tool and configuration, sample size, bottleneck, change, and post-change measurements so an optimization claim can be reproduced.

## Memory leaks

A memory leak is memory retained after its useful lifetime, causing long-running process growth or eventual exhaustion. Caches without limits can look similar. **Apply and check:** run sustained workload, observe resident and accelerator memory after garbage collection or idle periods, identify retained objects, and confirm that the fix stabilizes memory without harming throughput.

**Mechanism and example:** A request handler may retain every processed object in a global list, so resident memory rises after each request and never returns. A bounded cache may also look like growth until it stabilizes. Run a repeated workload with idle intervals, compare live-object counts, and inspect resource handles. Show memory before, during, and after many cycles, and ensure a fix does not simply force expensive garbage collection on every request.

## Performance budgets

A performance budget is an explicit maximum for latency, transfer size, memory, or cost and sometimes a minimum for quality. It turns vague “fast enough” claims into testable criteria. **Apply and check:** set budgets for representative user journeys, cold and warm paths, and target devices; fail or review a change when a meaningful budget regresses.

**Mechanism and example:** A budget might require a page to become usable within a defined time on a target mobile device, or an API to stay below a p95 latency at a specified load. State measurement conditions and acceptable tradeoffs with quality and cost. A single universal millisecond target without workload context is meaningless. Add a regression gate for important budgets and explain what happens when a change exceeds one but improves another outcome.

## Load testing

Load testing sends controlled traffic to measure behavior as concurrency or rate rises. It reveals saturation, queueing, and tail latency rather than only single-request speed. **Apply and check:** use realistic data and arrival patterns, increase load gradually, monitor dependencies and costs, and stop at a safe threshold. Report p95/p99, errors, and recovery after load falls.

**Mechanism and example:** A test should vary arrival rate or concurrency while observing throughput, latency distribution, errors, queue age, and downstream saturation. Coordinated omission can hide latency if the load generator slows when the service slows; choose a tool and model that reflect real arrivals. Start below expected load, increase safely, and stop at defined limits. Report recovery after the load drops, because a system that stays overloaded has a reliability problem.

## Time zones

A time zone maps a local civil time to UTC under rules that may change for daylight saving time. A bare local timestamp can be ambiguous or nonexistent. **Apply and check:** store timezone-aware instants, preserve the user's chosen zone for schedules, define how ambiguous times are handled, and test transitions and cross-region reporting.

**Mechanism and example:** “Send at 8 AM” is incomplete without a named time zone and daylight-saving policy. A timestamp with UTC offset identifies an instant, while a local recurring schedule needs regional rules that may change. Store instants in UTC and the user's intended zone separately. Test a schedule on a spring-forward day when a local time does not exist and a fall-back day when it occurs twice.

## Character encoding

Character encoding maps text characters to bytes. UTF-8 is the common interchange choice, but a file or external API may use another encoding. **Apply and check:** declare encoding at boundaries, test non-ASCII names and emoji, reject malformed byte sequences deliberately, and avoid double-encoding or lossy conversion.

**Mechanism and example:** UTF-8 represents characters with variable-length byte sequences; misreading UTF-8 as another encoding produces corrupted names and search keys. Boundary mistakes also affect length limits: bytes, code points, and visible graphemes are different units. Specify encoding for files and APIs, normalize only when justified, and test accented names, non-Latin scripts, emoji, and malformed input end to end through storage and export.

## ISO 8601 timestamps

ISO 8601 provides a standard notation for dates and times, often with an explicit UTC offset. It reduces locale ambiguity in APIs and logs. **Apply and check:** emit an offset or `Z` for instants, document precision and field meaning, and test parsing across time zones and daylight saving boundaries.

**Mechanism and example:** `2026-12-10T08:30:00+05:00` identifies an instant, while `2026-12-10 08:30` does not specify a zone. Some APIs also need separate date-only or local-time fields, which should not be silently converted to UTC. Define precision and interpretation for each field. Include examples with `Z`, positive and negative offsets, and daylight-saving transitions, then test parsing by old and new clients.

## Floating-point errors

Binary floating-point cannot represent many decimal fractions exactly, and accumulated operations may differ slightly across execution paths. Exact equality is often inappropriate for measured values. **Apply and check:** choose tolerance and rounding based on domain units, test boundary values, and use decimal or integer arithmetic for money and other exact quantities.

**Mechanism and example:** In binary floating-point, `0.1 + 0.2` may not equal the exact decimal 0.3, so a strict equality test can fail even when the computation is acceptable. Error can accumulate across many operations; cancellation can lose precision. Choose tolerances based on scale and domain, test extreme values, and distinguish measurement uncertainty from numerical error. For money, use exact decimal or integer units instead.

## Money handling

Money requires explicit currency, exact arithmetic, rounding rules, and an auditable history. A floating-point amount can create subtle billing errors. **Apply and check:** use integer minor units or a decimal type, define currency and precision, record immutable ledger events and reversals, and reconcile balances against the payment provider.

**Mechanism and example:** Representing USD 12.34 as 1,234 cents avoids many decimal rounding problems, but currencies can have different minor-unit conventions and tax calculations need an explicit rounding stage. An immutable ledger records charges, refunds, and adjustments rather than overwriting a balance. Present amount, currency, tax basis, rounding rule, and provider ID for each transaction. Reconcile internal totals with provider records and test partial refund and duplicate webhook cases.

## Applied case: diagnosing a slow release

After a deployment, users report that reports take much longer to finish. A useful investigation begins with a user-centered measure: completion time from accepted request to downloadable result, not only HTTP response time. Compare p50, p95, and p99 before and after release, segmented by input size. Trace slow jobs through queue wait, worker execution, database, and provider calls. Correlate spans and structured logs by request or job ID and mark the deployed revision.

Suppose queue age rises while worker execution time stays constant. Adding an index to an unrelated query would not solve the bottleneck; capacity or admission may be the issue. If execution time rises only for large inputs, profile allocations and CPU. The report should present baseline, measurement conditions, evidence, hypothesis, controlled change, and repeated post-change measurements. [OpenTelemetry's signal model](https://opentelemetry.io/docs/concepts/signals/) helps distinguish what metrics, traces, and logs each contribute.

## Further reading

- [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/) for traces, metrics, and logs.
- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) for user-centered indicators.
- [Python logging documentation](https://docs.python.org/3/howto/logging.html) as a practical logging reference.
