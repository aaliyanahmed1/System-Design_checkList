# System Design and Software Engineering Guide

A reusable engineering reference for planning, implementing, reviewing, and operating software systems. Apply only the controls relevant to the system and task. A listed practice is a review prompt, not a claim that every product needs that technology.

**Start with the detailed chapters below.** Each checklist term has its own explanation, a practical way to apply it, and a way to check it. The tables later in this file are a quick reference after reading the relevant chapter.

## Detailed term-by-term chapters

1. [Identity, access, and account security](reference/01-identity.md) — credentials, sessions, permissions, and tenant isolation.
2. [Web and application security](reference/02-web-security.md) — browser protections, input boundaries, injection, and privacy.
3. [API and HTTP contracts](reference/03-api-http.md) — methods, status codes, schemas, compatibility, and webhooks.
4. [Reliability and distributed work](reference/04-reliability.md) — deadlines, retries, idempotency, queues, and concurrency.
5. [Data stores and schemas](reference/05-data.md) — constraints, transactions, indexes, migrations, and recovery.
6. [Caching and delivery](reference/06-caching-delivery.md) — freshness, privacy, proxies, media, and network behavior.
7. [Deployment and operations](reference/07-deployment-operations.md) — releases, scaling, SLOs, incidents, and disaster recovery.
8. [Observability and performance](reference/08-observability-performance.md) — logs, metrics, traces, profiling, and budgets.
9. [Git and code quality](reference/09-git-quality.md) — review, version control, typing, configuration, and releases.
10. [Testing and security verification](reference/10-testing.md) — test layers, fixtures, scanning, and penetration tests.
11. [Browser UI and accessibility](reference/11-browser-ui.md) — interaction states, device support, performance, and localization.
12. [Communications and payments](reference/12-commercial.md) — messaging, billing, provider callbacks, and privacy.
13. [AI and model systems](reference/13-ai-models.md) — evaluation, retrieval, provenance, cost, and prompt injection.

The chapters cover all **297 term entries** in the quick-reference tables, including concepts that recur in more than one context. Each entry now has a definition, a practical check, and a second explanation of the mechanism, example, or tradeoff. Each chapter ends with an applied case and further reading from primary standards or maintainers' documentation. The explanations are paraphrased engineering guidance; product-specific legal or compliance obligations require separate review.

## Study path

The chapters are designed to be read in different orders depending on the question, rather than memorized as a list of vocabulary.

1. **Foundation:** Read identity, web security, API contracts, and data design. Explain how an external request becomes an authorized, validated, durable change.
2. **System behavior:** Read reliability, caching, and browser UI. Trace what a user sees when the network is slow, a dependency fails, a message repeats, or a cache is stale.
3. **Production operation:** Read deployment, observability, Git, and testing. Show how a change is built, verified, released, measured, and recovered.
4. **Specialized domains:** Read communications/payments or AI only when the project includes those capabilities. Record the provider, legal, data, and evaluation assumptions separately.

For each term, be able to answer five questions in your own words: **What is it? How does it work? When is it useful? What can go wrong? What evidence would show the design works?** The chapter entries and case studies provide examples of those answers. Do not describe a control as implemented without showing the relevant code, configuration, test, or operational result.

## Turning the reference into a final project paper

A final project should make a defensible argument about one concrete system. Use the reference to select relevant controls and explain decisions; including all 297 terms in the paper would obscure the actual design.

| Paper section | What the reader needs to learn | Evidence to include |
| --- | --- | --- |
| Abstract and problem | The user problem, proposed system, and measured outcome. | One concise claim supported by the results section. |
| Context and related work | Existing approaches and the reason this problem remains worth solving. | Primary standards, research, vendor docs, and a comparison of alternatives. |
| Requirements | Functional behavior and quality targets, with assumptions and exclusions. | Acceptance criteria, data classification, stakeholders, and measurable targets. |
| Architecture | Components, trust boundaries, data flow, deployment, and failure paths. | Context, sequence, and data diagrams with design rationale. |
| Data and API design | Data model, state transitions, contracts, and compatibility. | Schema, migrations, example requests/responses, and invariants. |
| Security and privacy | Threats, assets, identities, permissions, input boundaries, and retention. | Threat model, control mapping, denied-access tests, and data-flow map. |
| Implementation | Key algorithms and technical choices, including tradeoffs. | Selected code or pseudocode, configuration, and reproducible build instructions. |
| Evaluation | Whether the system meets its requirements under normal and hard conditions. | Test design, dataset or fixtures, baselines, metrics, failures, and uncertainty. |
| Operations | Deployment, observability, cost, rollback, and recovery. | CI output, release procedure, dashboards or sample metrics, and a restore drill where applicable. |
| Discussion and limitations | What the evidence does not establish and which decisions would change at larger scale. | Known failure modes, unverified assumptions, and prioritized next steps. |
| References | Sources behind definitions, design choices, and claims. | Versioned primary sources formatted to the institution's required citation style. |

Use a traceability table so claims in the paper connect to implementation and results:

| Requirement | Design decision | Implementation evidence | Verification | Result |
| --- | --- | --- | --- | --- |
| A user may read only their own record | Server-side object authorization | Policy and query path | Cross-account integration test | Record observed outcome and test run |
| A repeated submission creates one job | Idempotency key and atomic job record | Endpoint and storage constraint | Concurrent duplicate-request test | Record one job ID and side-effect count |

The examples above are generic, not claims about a particular codebase. Replace every example result with an observed result from the project. When a target is not met, report the shortfall and the conditions under which it occurred.

```mermaid
flowchart LR
    R[Requirements and risks] --> D[Design decisions]
    D --> I[Implementation]
    I --> V[Verification evidence]
    V --> E[Evaluation and limitations]
    E -->|new findings| R
```

## Using sources responsibly

- Prefer normative standards for protocol meaning, official project documentation for implementation behavior, and peer-reviewed or reproducible research for empirical claims. A tutorial can help learning but should not be the sole support for a critical design claim.
- Record the source title, publisher, version or publication date, URL, and the specific statement it supports. Check the version against the technology actually used in the project.
- Paraphrase and cite rather than copying long passages. Distinguish what a standard *requires* from what a chapter *recommends* as an engineering choice.
- For laws, taxes, payment standards, and provider messaging rules, verify the rules applicable to the jurisdiction and current integration. This guide supplies technical questions, not a legal determination.

## How to use this guide

1. Identify the system boundary, data handled, users, and deployment model.
2. Read the sections relevant to the work. Mark each control applicable, not applicable, or needing investigation.
3. For applicable controls, record implementation evidence and verify important behavior with tests, configuration, or an operational check.
4. Prioritize security, correctness, and recoverability issues by actual exposure and impact. Do not infer that a control exists merely because a framework supports it.

| Control | Applicable? | Evidence | Verification | Action |
| --- | --- | --- | --- | --- |
| Example: input validation | Yes | Request schema and endpoint | Invalid, boundary, and large-payload tests | Close any uncovered case |

### Review method

1. **Set the scope.** Name the change or system boundary, its users, data, dependencies, and deployment environment. Record what is outside the review.
2. **Choose applicable controls.** Start with the relevant sections below. Mark a control *not applicable* only with a reason; leave unknowns as *not verified*.
3. **Collect evidence.** Prefer code paths, configuration, test results, deployed behavior, and operational records over framework claims or intentions.
4. **Test the failure path.** Check invalid input, denied access, dependency failure, concurrency, and recovery where they matter to the change.
5. **Record decisions.** For each gap, state the impact, proposed action, owner, and verification needed. Avoid assigning a numerical severity without an agreed rubric.

Use this compact review record when reporting a finding:

| Field | What to record |
| --- | --- |
| Control and scope | The behavior under review and the affected endpoint, workflow, or component. |
| Status | Verified, gap found, not verified, or not applicable with a reason. |
| Evidence | File or configuration path, test result, command output, or observed behavior. |
| Impact | A plausible failure and who or what it affects. |
| Action and check | The smallest change that closes the gap and how to confirm it. |

## Python quality baseline

The [requested Python standard](https://github.com/mateothegreat/codestandards/blob/main/examples/advanced/languages/python/python.md) calls for Python 3.11+, PEP 8, clear naming, small focused functions, explicit exception handling, input validation, no hardcoded secrets, Google-style docstrings, and isolated tests for success, edge, error, and boundary cases. Use performance targets appropriate to the actual workload; the source 30 FPS example is specific to video processing. Preserve existing debugging evidence until a reviewed change replaces it with production-safe logging.

For public Python functions, document purpose and meaningful Args, Returns, Raises, and Example sections. Keep tests deterministic and independent of live services. Use profiling and representative inputs before optimizing.

**Python review checks:** run the formatter, linter, type checker, and relevant tests configured by the repository. Check that public boundaries validate input, exceptions identify the failed operation without exposing secrets, resource cleanup is explicit, and tests cover a normal case, a boundary case, and a failure. Use the project's supported Python version and dependency policy when they differ from the linked reference.

## Worked review example

Suppose an API accepts a document and starts a background conversion. A focused review would trace the same user action through several chapters:

1. **Identity:** authenticate the caller and authorize the target account before accepting the document.
2. **Security:** validate size, decoded format, and processing budget; use a generated storage key.
3. **API:** document the accepted request, `202` response, job URL, and stable error responses.
4. **Reliability:** persist the job before acknowledging it; make duplicate submissions and worker retries safe.
5. **Data:** enforce ownership and state transitions in storage, including cleanup after cancellation.
6. **Observability:** carry a request ID to the worker and measure queue age, failure, and completion time.
7. **Testing:** check a valid file, malformed file, another account's job, duplicate submission, and worker failure.
8. **Operations:** verify deployment, rollback, retention, and a runbook for a stuck queue.

This is a worked method, not a required architecture. Skip steps that are genuinely outside the scoped system and record why.

## Quick-reference tables

## Identity, access, and account security

| Term | Best practice |
| --- | --- |
| Authentication | Identify the caller with a trusted session, token, or scoped key before granting private or costly operations. |
| Authorization | Check permission on every protected object and action, not only in the UI. |
| Principle of least privilege | Give users, services, and cloud identities only the permissions required. |
| Role-based access control (RBAC) | Define roles centrally and enforce them server-side on every relevant route. |
| Row-level security (RLS) | Enforce tenant ownership in database policy as defense in depth. |
| Multi-tenancy | Bind every request, cache entry, job, object, and metric to an authenticated tenant. |
| API keys | Issue scoped, revocable keys; hash stored keys; never place them in URLs or logs. |
| Password hashing | Use a current adaptive password hasher through a vetted identity provider; never store plaintext. |
| Salting | Use the password library's unique per-password salt; do not invent a custom salt scheme. |
| Sessions | Prefer server-validated sessions with idle/absolute expiry and revocation where accounts exist. |
| JWTs | Validate signature, issuer, audience, expiry, algorithm, and token purpose; avoid long-lived bearer tokens. |
| OAuth 2.0 | Use authorization code with PKCE, exact redirects, least scopes, and server-side token storage. |
| Two-factor authentication (2FA) | Require phishing-resistant MFA for privileged accounts where possible. |
| Passkeys | Offer WebAuthn/passkeys for phishing-resistant sign-in, with recovery policy. |
| Single sign-on (SSO) | Use OIDC/SAML through a trusted identity provider; map groups to local roles explicitly. |
| Magic links | Make links short-lived, single-use, bound to the intended action, and safe against email scanners. |
| Email verification | Verify ownership before enabling sensitive account actions; expire verification tokens. |
| Password reset flows | Use single-use short-lived tokens, generic responses, rate limits, and session revocation. |
| Token expiration and refresh | Rotate refresh tokens, detect reuse, and revoke compromised token families. |
| Cookie flags (`HttpOnly`, `Secure`, `SameSite`) | Set all three deliberately; scope domain/path and expire sessions correctly. |
| Secret rotation | Keep versioned secrets in a secret manager and support overlap during rotation. |
| Secrets management | Use managed secret injection, never commit keys or echo them into logs. |
| Audit logs | Record who changed what and when in a tamper-resistant store; exclude secrets and sensitive content. |
| Account lockout | Prefer adaptive throttling and risk-based controls; prevent attacker-triggered permanent lockout. |
| Brute-force protection | Rate-limit by account, IP, and behavior; alert on spikes without making denial easy. |
| CAPTCHA | Use only as an abuse fallback, with accessible alternatives; never as sole security control. |
| Bot protection | Combine server quotas, reputation, and cost controls; assume IP addresses can be shared or spoofed. |

### Identity review checks

- Draw the path from credential or session to the protected action. Identify where identity is established and where permission is checked; a signed-in user is not automatically allowed to access every object.
- Test a normal user, a user from another account or tenant, an expired credential, and an unauthenticated request against the same protected operation. Check both API responses and data effects.
- Review session creation, renewal, logout, reset, and revocation. Confirm privileged changes are attributable to an actor without logging credentials or sensitive payloads.
- Inspect service accounts and tokens for scope, expiry, storage, and rotation. Check that administrative privileges are not inherited by background jobs or client code unnecessarily.

## Web and application security

| Term | Best practice |
| --- | --- |
| HTTPS/TLS | Terminate TLS at the edge, redirect HTTP, use current cipher policy, and monitor certificates. |
| Encryption in transit | Use TLS for every public and internal sensitive hop; verify certificates. |
| Encryption at rest | Encrypt object stores, backups, database, and disks with managed keys where data warrants it. |
| Hashing vs. encryption | Hash for one-way verification; encrypt only data that must later be recovered. |
| CORS | Allow only expected origins/methods/headers and review credential use; CORS is not authentication. |
| HTTP security headers | Set a deliberate CSP, frame policy, MIME sniffing protection, referrer policy, and HSTS at the edge. |
| Content Security Policy (CSP) | Start with restrictive `default-src`; avoid broad inline allowances and test browser behavior. |
| Clickjacking | Set `frame-ancestors` in CSP and, where needed, `X-Frame-Options`. |
| Cross-site scripting (XSS) | Escape untrusted output by context; avoid assigning untrusted strings to HTML sinks. |
| Cross-site request forgery (CSRF) | For cookie-authenticated mutations use SameSite plus CSRF token/origin validation. |
| SQL injection | Use bound parameters and vetted ORM/query APIs; never interpolate user input into SQL. |
| Server-side request forgery (SSRF) | Allowlist schemes/hosts, reject private/reserved IPs after DNS resolution, re-check redirects, and limit bytes/time. |
| Open redirects | Restrict redirect destinations to local paths or a strict allowlist. |
| Path traversal | Resolve against an allowlisted root and verify the final path remains inside it. |
| Command injection | Use argument arrays, never shell interpolation of request data; validate paths and names. |
| Mass assignment | Accept explicit request schemas and map allowed fields; do not pass untrusted dictionaries straight to models. |
| Insecure direct object references (IDOR) | Authorize every object lookup by current user/tenant, even with opaque IDs. |
| Input validation | Constrain type, range, length, enum, format, image dimensions, and resource limits at the boundary. |
| Server-side data validation | Treat browser validation as UX only; repeat all checks in API and model layer. |
| File-upload security | Check bytes, decoded format, dimensions, decompression ratio, and processing budget; do not trust filename or MIME. |
| Dependency vulnerabilities | Scan direct/transitive packages and base image; upgrade with tests and published advisories. |
| OWASP Top 10 | Threat-model exposed routes against current OWASP categories, then test controls. |
| Penetration testing | Use a scoped independent test before handling private data or enterprise traffic; track remediation. |
| Web application firewall (WAF) | Use edge filtering for common abuse, with app controls as primary protection. |
| DDoS protection | Use provider edge mitigation, rate limits, request-size limits, and load shedding. |
| Firewalls and VPCs | Minimize public ingress and egress; isolate application and data services; review egress for URL fetches. |
| SSH keys | Use managed identity or short-lived credentials; protect and rotate keys where SSH is unavoidable. |
| Supply-chain attacks | Pin trusted sources, verify artifacts where feasible, review install scripts and model licenses. |
| License compliance | Inventory code, model weights, datasets, fonts, and third-party assets for commercial use. |
| Privacy and GDPR | Define lawful basis, retention, deletion/export, processor agreements, and transfer controls for personal data. |
| Cookie consent | Ask only where non-essential client storage/tracking is used; honor user choice. |
| Terms of service and policies | Publish accurate terms, privacy, and acceptable-use rules before public collection. |
| Data export and deletion requests | Support verified requests across primary storage, caches, logs, and backups. |
| Spam and abuse prevention | Apply quotas to expensive endpoints, detect patterns, and provide appeal/support path. |
| Content moderation | Classify/limit user-generated content only where product policy requires it. |
| Prompt injection | Treat model output and retrieved text as untrusted; restrict tools and validate actions. |

### Security review checks

- List each untrusted entry point: requests, uploads, URLs, provider callbacks, retrieved content, and administrative input. Trace validation through storage, templates, queries, and outbound calls.
- For a browser session, verify CORS origin rules, cookie attributes, CSRF protection for state changes, and output encoding. CORS controls browser access to responses; it does not authorize a user.
- For URL fetching and uploads, test redirects, private addresses, oversized or malformed content, decompression, timeouts, and cleanup. Limit work before parsing expensive content.
- Check that secrets are supplied outside source control, error responses reveal no internal details, and logs omit credentials and unnecessary personal data. Confirm dependency and license checks cover shipped artifacts.

## API and HTTP contracts

| Term | Best practice |
| --- | --- |
| HTTP methods | Use safe `GET` for reads and `POST`/`PUT`/`PATCH`/`DELETE` for their intended mutations. |
| HTTP status codes | Return stable 2xx/4xx/5xx semantics; use 400 for malformed input, 413 size, 429 throttle, 503 unavailable. |
| Error handling | Use typed exceptions, stable public error codes, safe messages, internal request IDs, and exception logging. |
| HTTP headers | Document cache, content type, rate limit, security, and tracing headers; test them. |
| Request/response lifecycle | Validate, authorize, meter, execute, and serialize in a defined order; clean up resources. |
| REST | Model resources and operations consistently; avoid hidden state changes on reads. |
| GraphQL | Enforce field-level authorization, query depth/cost limits, and persisted queries. |
| WebSockets | Authenticate the connection and each action; bound buffers and heartbeat idle sessions. |
| Server-sent events (SSE) | Stream one-way updates with authorization, reconnect IDs, and bounded lifetime. |
| JSON Schema | Publish schemas for request/response, validate versioned payloads, and avoid opaque fields. |
| OpenAPI | Keep generated spec accurate, protect private docs where appropriate, and test client examples. |
| API design | Name resources consistently, bound work, make errors predictable, and document limits. |
| Pagination | Bound list responses and define stable ordering, maximum page size, and total-count policy. |
| Cursor-based pagination | Encode a stable sort key and tie-breaking ID in an opaque cursor; test inserts/deletes between pages. |
| API documentation | Describe auth, limits, payload bounds, error shapes, examples, and lifecycle. |
| API versioning | Put compatibility policy behind explicit versions; avoid silently changing v1 behavior. |
| Backward compatibility | Run contract tests for old clients and preserve fields/semantics through migrations. |
| Breaking changes | Announce, version, and provide migration window when consumers exist. |
| Deprecation | Mark deprecated paths/fields in docs, monitor usage, set retirement dates. |
| SDKs | Generate or maintain clients from stable OpenAPI and test against actual API. |
| Third-party API limits | Set timeouts, quotas, retry budgets, and graceful failure per provider. |
| Webhooks | Verify signature/timestamp, dedupe delivery, return quickly, and queue durable work. |
| HTTP caching headers | State `Cache-Control`, `ETag`, and privacy rules per resource; never cache user data publicly. |
| CDN | Serve immutable public assets at edge with versioned names; do not cache private user data. |
| DNS | Manage records declaratively and monitor resolution/certificate renewal. |

### API contract review checks

- For each endpoint, document who may call it, accepted content types and sizes, request schema, successful response, error shape, limits, and compatibility expectations.
- Return `401` when authentication is needed, `403` when an authenticated caller lacks permission, `404` for a missing resource, `409` for a state conflict, `413` for an oversized request, and `429` for a rate limit. Use a documented concealment policy if a forbidden resource must appear missing.
- Keep public errors stable and safe: an application code, a short message, and a request ID are usually enough. Log internal context against the ID without sending stack traces or sensitive values to the caller.
- Test malformed input, repeated writes, concurrent writes, and a failed dependency. For webhooks, verify authenticity before side effects, then acknowledge only after durable acceptance.

## Reliability, asynchronous work, and distributed systems

| Term | Best practice |
| --- | --- |
| Timeouts | Set connect, read, total, inference, and job deadlines based on an end-to-end budget. |
| Retries | Retry only transient, safe/idempotent work with a bounded attempt and time budget. |
| Exponential backoff | Add jitter and cap total delay; honor `Retry-After`. |
| Idempotency | Use a client key or content digest and atomically store result/state for repeatable writes. |
| Circuit breakers | Open on repeated provider failures; use half-open probes; separate from budget caps. |
| Graceful degradation and fallbacks | Define reduced-capability modes and surface them honestly; never report a fallback as the primary service. |
| Back pressure | Bound concurrent work, queues, memory, and admission; reject early when saturated. |
| Throttling | Enforce quotas atomically in shared storage at an identified trust boundary. |
| Debouncing | Coalesce rapid client changes before expensive requests; preserve the latest value. |
| Message queues | Use durable queue for long-running tasks, retries, and dead-letter handling. |
| Background jobs | Run long work outside the request when latency/deployment budgets require it. |
| Cron jobs | Make scheduled tasks idempotent, monitored, and timezone-explicit. |
| Event-driven architecture | Publish durable events for state changes that independent consumers need. |
| Pub/Sub | Specify ordering, replay, authorization, and consumer lag before using it. |
| Dead-letter queues | Retain poison jobs with bounded retries, diagnosis, and replay controls. |
| At-least-once delivery | Assume duplicates; make consumers idempotent with stable event IDs. |
| Distributed locks | Use only for cross-worker exclusivity with fencing/expiry; prefer database constraints. |
| Eventual consistency | State which reads may lag and design reconciliation/status states. |
| Race conditions | Make check-and-write atomic; test concurrent requests and process boundaries. |
| Concurrency | Bound expensive work and isolate per-request state; measure contention. |
| `async`/`await` | Await network I/O; move CPU-bound work off event loop; bound executor use. |
| Event loop | Keep blocking CPU, file, and network calls off the event loop. |
| Blocking vs. non-blocking I/O | Choose intentionally; an async endpoint does not make blocking work non-blocking. |
| Streaming large files | Stream/chunk with size and cancellation limits; avoid full memory copies. |
| Batch processing | Set batch size by memory/latency measurements and support partial failure. |
| Microservices | Split only around independently scaling, owned boundaries; budget network/ops cost. |
| Monolith | Keep modules cohesive and contracts explicit; split only when pressure is measured. |
| Service discovery | Use platform-native service identity/discovery for multiple services. |

### Reliability review checks

- Assign an end-to-end deadline to a user operation, then budget time for each dependency. A retry must fit inside the deadline and have a reason to believe the failure is transient.
- For every repeated or retried mutation, identify the idempotency key and the atomic record that prevents duplicate effects. Test duplicate delivery and concurrent retries.
- Define queue limits, retry count, dead-letter handling, cancellation, and what users see while work is pending. Test a worker crash after the side effect but before acknowledgement.
- Decide what happens when a dependency is slow or unavailable: fail fast, queue, serve stale data, or use a documented fallback. Measure overload behavior rather than assuming scaling will absorb it.

## Data stores, schemas, and query performance

| Term | Best practice |
| --- | --- |
| SQL vs. NoSQL | Choose from access patterns, consistency, transactions, and operations; default to relational for structured business data. |
| Primary keys | Use immutable identifiers with documented generation and collision behavior. |
| Foreign keys | Enforce relationships in the database; define delete behavior. |
| UUIDs vs. auto-increment IDs | Choose for distribution/privacy requirements; do not assume UUIDs provide authorization. |
| Unique constraints | Put business uniqueness in the database, not a check-then-insert path. |
| Database constraints | Enforce nullability, ranges, and valid states below application validation. |
| Schema design | Model ownership, lifecycle, and query needs before tables; name migrations and invariants. |
| Database normalization | Normalize authoritative facts to prevent update anomalies; denormalize measured hotspots. |
| Denormalization | Keep derived copies explicit, rebuildable, and reconciled. |
| Joins | Query related records with indexed joins; measure cardinality and result size. |
| N+1 queries | Batch or eager-load related data and assert query counts on important paths. |
| Database indexing | Index actual filters/joins/sorts; inspect write cost and query plans. |
| Query plans | Use `EXPLAIN` on representative production-shaped data before tuning. |
| ORMs vs. raw SQL | Use ORM for ordinary CRUD and parameterized SQL for measured complex paths; review generated queries. |
| Database transactions | Group related state changes atomically; keep transactions short. |
| ACID | Define which workflows require atomicity, consistency, isolation, and durability. |
| Isolation levels | Select isolation based on anomaly risk; retry serialization failures when necessary. |
| Database locks | Minimize lock scope; monitor waits and use optimistic concurrency where suitable. |
| Deadlocks | Keep lock order consistent and retry aborted transactions safely. |
| Connection pooling | Bound pool size to server/database capacity; close idle connections. |
| Read replicas | Use only for read-heavy data that tolerates replication lag. |
| Full-text search | Use database search for small corpora; add a search engine only when justified. |
| Key-value stores / Redis | Use for bounded cache, shared quota, and ephemeral state; define TTL and eviction. |
| Object storage | Store large files with access policy, lifecycle, and deletion rules. |
| Presigned URLs | Scope method, object, content type, and short expiry; verify ownership before issuing. |
| Seed data | Keep deterministic test/dev fixtures separate from production customer data. |
| Data migration scripts | Make migrations idempotent and reversible where feasible; test on production-shaped data. |
| Zero-downtime migrations | Expand, deploy compatible code, backfill, contract after old readers are gone. |
| Soft deletes | Use only when recovery/audit requires them; exclude tombstones from normal queries. |
| Backups | Set RPO/RTO, encryption, retention, and off-site copy for durable state. |
| Point-in-time recovery | Enable for business-critical databases and test timestamp restores. |
| Testing backup restores | Restore into isolated environment on a schedule and check data/app integrity. |
| Data retention policies | Set duration and deletion path for uploads, caches, logs, and backups. |

### Data review checks

- Start from real reads and writes. Record ownership, expected volume, consistency needs, and transaction boundaries before choosing a store or index.
- Enforce uniqueness and relationships in the database where possible. Test two concurrent writers, deletion behavior, and authorization on reads as well as writes.
- Inspect query plans with representative data and verify that list endpoints have bounded results. Compare performance before and after adding an index because indexes also increase write and storage cost.
- For schema changes, check the old and new application versions against both schema states. Rehearse backfill and rollback, then verify a restore from backup in an isolated environment.

## Caching, media, and network delivery

| Term | Best practice |
| --- | --- |
| Cache invalidation | Tie invalidation to changed inputs/model versions and define ownership and freshness. |
| TTLs | Expire short-lived data predictably; set a maximum size and document stale behavior. |
| HTTP caching | Use private/public directives intentionally; avoid caching user-specific content at shared edges. |
| Image optimization | Resize only within product quality bounds; cap pixels and format, test perceptual quality. |
| Video streaming | Use adaptive segments, range requests, and storage/CDN policy for actual video products. |
| Compression (gzip/Brotli) | Enable at edge for text/JSON; avoid recompressing already compressed images. |
| Edge computing | Put suitable low-latency work near users; account for data locality, runtime limits, and consistency. |
| Serverless functions | Check cold starts, timeout, memory, concurrency, and ephemeral filesystem limits. |
| Cold starts | Measure first request separately from warm p50/p95; prewarm or queue if product SLA needs it. |
| Reverse proxies | Trust forwarding headers only from configured proxies and set request body limits at ingress. |
| API gateways | Centralize edge auth, quota, size limits, and routing only when multi-service needs justify it. |
| DNS | Manage records and certificate validation with change review and monitoring. |
| HTTP/TLS termination | Verify redirect and client IP provenance end to end through ingress. |

### Cache and delivery review checks

- Define each cache key from every input that can change the result, including authorization scope and version. State its freshness promise, TTL, eviction limit, and invalidation trigger.
- Test a user-specific response through the actual browser, proxy, and CDN path to ensure shared caches do not expose it. Check `Cache-Control` and `Vary` behavior.
- Measure both first and repeat requests. Account for cold starts, compression, transfer size, and origin load before adding an edge or serverless component.

## Deployment, scalability, and operations

| Term | Best practice |
| --- | --- |
| Docker / containers | Use a pinned, supported base; non-root user; small image; reproducible dependencies; health probe. |
| Containers vs. virtual machines | Choose containers for deploy portability; choose VMs when hardware/control needs outweigh orchestration cost. |
| Docker Compose | Use for reproducible multi-service local development, not as a production orchestrator by default. |
| Kubernetes | Adopt only when orchestration needs exceed managed service capabilities; define probes and resource limits. |
| Horizontal scaling | Keep mutable state out of process and ensure quotas/caches work across replicas. |
| Vertical scaling | Benchmark CPU, RAM, VRAM, and model load; scale instance size to measured bottleneck. |
| Autoscaling | Scale on useful demand metric while respecting startup time and budget. |
| Stateless services | Keep durable state in managed stores; treat local disk as ephemeral. |
| Cloud regions and availability zones | Place workload near users/data; use multiple zones when availability target requires it. |
| Vendor lock-in | Put replaceable boundaries around proprietary APIs where there is a real exit need. |
| Infrastructure as code (IaC) | Declare infrastructure idempotently, review diffs, and detect drift. |
| Configuration management | Validate env vars at startup with ranges/defaults; keep dev/staging/prod distinct. |
| Environment parity | Match runtime version, dependencies, proxy, and core config across test/staging/prod. |
| Staging environments | Test deployment, auth, migrations, and rollback using production-like config and synthetic data. |
| CI/CD | Gate deploy on tests, lint/type checks, security scan, and an auditable artifact. |
| Feature flags | Keep flags server-side for sensitive features; define owner, expiry, and rollout test. |
| Rollbacks | Keep prior image/config and verify rollback without data loss. |
| Blue-green deployments | Shift traffic between two fully tested revisions when zero-downtime risk warrants it. |
| Canary releases | Send a small fraction of traffic to new code and compare SLO/error metrics before widening. |
| Rolling deployments | Bound unavailable replicas and validate readiness before replacing old instances. |
| Service-level objectives (SLOs) | Define measurable latency, error, and availability targets for actual user journeys. |
| Service-level agreements (SLAs) | Contract only to metrics already supported by monitored SLOs and incident process. |
| Health checks | Separate liveness from readiness and test dependencies without costly model work. |
| Graceful shutdown | Stop admitting work, finish or cancel bounded jobs, release resources, then exit. |
| Disaster recovery | Define RPO/RTO, backups, rebuild steps, and rehearse restore. |
| Incident response | Define severity, owner, containment, communications, and evidence preservation. |
| On-call | Assign rotation and escalation only when a production SLA exists; make alerts actionable. |
| Runbook | Document deploy, restart, rollback, quota reset, model failure, and security response. |
| Status page | Publish externally observable incidents if customers depend on the service. |
| Postmortems | Write blameless timeline, impact, causes, and tracked prevention after incidents. |
| Cost monitoring | Track compute, egress, storage, and provider usage per operation; alert before budget limits. |

### Release and operations review checks

- Make a release traceable from source commit to build artifact to deployed revision. Verify environment-specific configuration without printing secret values.
- Rehearse the actual migration and rollback sequence in staging. A code rollback cannot safely undo a destructive schema migration unless that path was designed and tested.
- Define readiness, liveness, and graceful termination for the runtime. Test a failed dependency and a shutdown while work is in progress.
- Write the operational path for an incident: detection, owner, containment, customer impact, recovery, and follow-up. Verify backup restore and recovery objectives with a timed exercise where required.

## Observability and performance engineering

| Term | Best practice |
| --- | --- |
| Logging | Use structured records with stable fields; separate operational detail from public errors. |
| Structured logging | Emit machine-parseable JSON with timestamp, level, service, request ID, stage, and safe error code. |
| Log levels | Use debug/info/warn/error consistently; keep routine traffic out of error level. |
| PII in logs | Redact uploads, URLs containing tokens, IPs as required, and user content; never log secret values. |
| Log retention | Set retention/access policy to privacy and incident needs; expire logs automatically. |
| Correlation IDs | Carry request/trace ID through API, worker stages, and provider calls; return safe ID on errors. |
| Metrics | Export request count/error/latency, queue, saturation, fallback, and resource metrics. |
| Dashboards | Display SLO burn, latency percentiles, errors, cost, product quality, and resource saturation. |
| Monitoring | Check service and critical behavior from outside process; alert on measured symptoms. |
| Uptime monitoring | Probe public readiness from outside region and alert on sustained failures. |
| Alerting | Page on actionable SLO/availability events; route warnings to lower urgency. |
| Distributed tracing | Propagate trace context across API, workers, model services, and storage when distributed. |
| Error tracking | Capture exceptions with redaction, grouping, release, and request ID. |
| Observability | Connect logs, metrics, traces, and release identity to user impact. |
| Debugging | Reproduce with a minimal safe case and inspect the exact failing stage before changing code. |
| Profiling | Measure wall time, CPU, memory, and allocations on representative workloads; include accelerator memory when used. |
| Memory leaks | Run sustained-load tests and watch process and accelerator memory growth; bound caches and unload resources. |
| Performance budgets | Set separate cold/warm latency, input-size, memory, response-size, and quality budgets. |
| Load testing | Test realistic inputs, concurrency, adversarial sizes, and saturation/failure modes. |
| Time zones | Store UTC timestamps and render in user locale; document billing/window boundaries. |
| Character encoding | Use UTF-8 for text/JSON; specify encoding on file I/O. |
| ISO 8601 timestamps | Emit timezone-aware ISO 8601 values at API boundaries; avoid locale strings. |
| Floating-point errors | Use tolerance for CV metrics and deterministic rounding at boundaries; never use float for money. |
| Money handling | Use integer minor units or decimal arithmetic, immutable ledger, and explicit currency. |

### Observability review checks

- Choose a few user journeys and define their success, latency, and failure measures. Compare service metrics with what users actually experience.
- Put request or trace IDs on logs and errors, and carry them across asynchronous work. Keep high-cardinality values and personal data out of metric labels.
- Set alerts on sustained user impact or error-budget burn, with an owner and runbook. A dashboard without an action path is insufficient for incident response.
- Benchmark with representative input size and concurrency. Record p50, p95, p99, cold-start behavior, and resource use before claiming a performance improvement.

## Git, code quality, and release discipline

| Term | Best practice |
| --- | --- |
| Git | Keep reviewable commits; protect main; never commit credentials or generated bulk artifacts. |
| Branching strategy | Use short-lived branches and a clear release path; avoid long-lived drift. |
| Pull requests | Require focused diff, tests, risk notes, and reviewer approval for production changes. |
| Code review | Review behavior, error paths, security, tests, and operational effects, not formatting alone. |
| Commit messages | State the change and reason in a consistent style; link issue where useful. |
| Merge conflicts | Resolve semantically, run impacted tests, and review final diff. |
| Rebasing | Rebase small local branches when appropriate; avoid rewriting shared history. |
| `.gitignore` | Exclude secrets, generated files, caches, and model weights; inspect tracked files too. |
| Git tags and releases | Tag immutable deploy artifacts and link version to changelog/rollback image. |
| Semantic versioning | Use major/minor/patch for public compatibility; keep runtime version aligned with release. |
| Changelogs | Record user-facing changes, migrations, and breaking changes per release. |
| Technical debt | Track owner, impact, and retirement trigger; do not hide gaps behind “enterprise” labels. |
| Reading documentation | Consult vendor docs and source before adopting APIs; record version/assumptions. |
| Reading error messages | Preserve actionable internal context and user-safe external messages; investigate root cause. |
| Code linting | Run a configured linter in CI; use targeted suppressions with rationale. |
| Code formatting | Use one formatter and enforce it before merge; avoid drive-by reformatting. |
| Static typing | Type public functions and run a checker on production modules; make external shapes explicit. |
| Type safety | Prefer enums/constrained values and reject impossible states at model boundaries. |
| Pre-commit hooks | Run fast formatting/lint/secrets checks locally, with CI as authority. |
| Configuration drift | Compare declared and deployed config; version env schema and keep secrets out of docs. |

### Change review checks

- Keep the diff tied to the requested behavior. Explain user impact, migration and rollback steps, and any security or operations changes in the review description.
- Run the repository's required formatter, linter, type checker, tests, and secret scan. Record any unavailable check rather than reporting it as passed.
- Inspect the final diff after resolving conflicts. Verify generated files, dependency lockfiles, and configuration changes are intentional and reproducible.

## Testing and security verification

| Term | Best practice |
| --- | --- |
| Automated testing | Test new logic with repeatable, isolated fixtures and CI execution. |
| Unit tests | Exercise pure logic, boundaries, and failures without live external side effects. |
| Integration tests | Test API/storage/provider contracts with controlled dependencies and realistic errors. |
| End-to-end tests | Cover a critical user journey in a production-like environment. |
| Smoke tests | Run a small post-deploy check on health, a critical success path, and a failure response. |
| Regression testing | Add a test that fails before each bug fix and passes after. |
| Test-driven development (TDD) | Specify observable behavior before implementation where it clarifies design. |
| Code coverage | Measure meaningful branches and high-risk paths; do not treat percentage as quality. |
| Mocking | Mock external clocks, network, or provider boundaries, not the logic under test. |
| Test fixtures | Use deterministic, authorized representative samples and explicit setup/cleanup. |
| Flaky tests | Control randomness/time/network and quarantine only with a tracked fix. |
| Load tests | Measure p95/p99 and failure under realistic concurrent input; include cold starts. |
| Security scanning | Run secret, dependency, container, and code scans in CI; triage findings. |
| SAST | Use static analysis for injection, unsafe deserialization, secrets, and dangerous calls. |
| DAST | Exercise a staging API with bounded authenticated tests, including SSRF and upload abuse. |
| Penetration tests | Scope independent review before enterprise launch; retest fixes. |

### Verification plan

| Change or risk | Minimum useful evidence |
| --- | --- |
| New business rule | A passing normal case, a boundary case, and a rejected or failure case. |
| Fixed defect | A regression test that fails on the old behavior and passes after the fix. |
| External integration | Contract test plus timeout, invalid response, retry, and duplicate-delivery checks as applicable. |
| Data or authorization change | Cross-account access checks, concurrent write behavior, and migration compatibility. |
| Deployment change | Staging rollout, health check, rollback rehearsal, and post-deploy smoke check. |

Select tests by risk. A green suite does not establish production readiness if the deployed configuration, data volume, or failure mode differs from the test environment.

## Browser UI, accessibility, and product behavior

| Term | Best practice |
| --- | --- |
| Accessibility | Test keyboard, labels, focus, contrast, errors, and screen readers against WCAG 2.2 AA. |
| Mobile responsiveness | Test narrow viewport, touch targets, orientation, and large text on real devices. |
| Cross-browser compatibility | Test supported browsers and document unsupported features/fallbacks. |
| Browser DevTools | Use network, performance, accessibility, and memory panels to reproduce client issues. |
| Loading states | Show progress and cancellation for long operations; do not imply completion before server confirmation. |
| Empty states | Explain no data, no results, and permission errors distinctly with the next action. |
| Error UX and notifications | Give concise, recoverable user messages and keep sensitive diagnostics server-side. |
| Form validation UX | Validate early enough to help, but let server remain authoritative; preserve entered data. |
| Optimistic UI updates | Apply only when rollback and conflict behavior are clear; avoid for irreversible operations. |
| Client-side state management | Keep server facts authoritative and local state minimal; clean up uploads/object URLs. |
| Bundle size | Measure shipped JS/CSS and third-party scripts; set a budget. |
| Code splitting | Load rare features only when needed, without breaking first interaction. |
| Lazy loading | Defer offscreen media/optional modules; preserve layout dimensions. |
| Server-side rendering (SSR) | Use when initial content/SEO requires it; avoid hydration mismatches. |
| Static-site generation (SSG) | Generate stable marketing pages at build time when content is public and rarely changes. |
| Core Web Vitals | Measure LCP, INP, and CLS on real users and representative devices. |
| SEO | Publish indexable public content, canonical URLs, sitemap, and useful page text only where discovery matters. |
| Meta tags and Open Graph | Provide accurate title, description, canonical, and share image for public pages. |
| Internationalization (i18n) | Separate translatable strings and support locale-specific content/formatting. |
| Localization (l10n) | Format units, dates, numbers, and directions for each supported locale. |
| A/B testing | Predefine hypothesis, metric, randomization unit, and stop criteria; protect privacy. |
| Analytics event tracking | Define an event schema with consent, dedupe, and data minimization. |
| Product metrics | Track activation, render success, latency, repeat use, and quality feedback with definitions. |
| Offline support | Cache only safe assets and explain unavailable online rendering. |
| Deep linking | Give stable links to shareable scenes only after authorization and retention rules exist. |
| Mobile app versioning | Maintain API compatibility window and release notes for installed app clients. |
| Forced updates | Reserve for critical security/contract breaks; provide migration path and notice. |

### User interface review checks

- Complete the primary flow with keyboard only, then inspect focus order, visible focus, labels, error announcement, and screen-reader output where applicable.
- Test narrow and wide screens, large text, reduced motion, slow network, and a failed request. Confirm loading and error states tell the user what to do next.
- Measure real-user performance where available and check the initial page, interaction, and layout stability on representative devices. Optimize the measured bottleneck.

## Communications, payments, and commercial operations

| Term | Best practice |
| --- | --- |
| Transactional email | Use verified domain, template versioning, opt-out rules where applicable, and delivery/retry telemetry. |
| SMS delivery | Track consent, regional rules, deliverability, retries, and provider callbacks. |
| Payment processing | Use hosted/isolated payment UI; never expose card data to application server. |
| Payment webhooks | Verify signatures, dedupe event IDs, process asynchronously, and reconcile provider ledger. |
| Subscriptions and billing | Model entitlement, renewal, grace, proration, cancellation, and metered usage explicitly. |
| Refunds and chargebacks | Record immutable reversals and reconcile with payment provider; define support policy. |
| PCI compliance | Scope the card-data environment with a qualified assessor and current PCI DSS; prefer hosted checkout. |
| Sales tax/VAT | Determine nexus/place-of-supply and invoice obligations with qualified tax advice; keep rates/version evidence. |
| Customer data privacy | Identify controllers/processors, consent/legal basis, retention, deletion, and transfer terms before storing personal data. |

### External provider review checks

- Treat provider callbacks as untrusted: authenticate the message, bound its size, deduplicate by provider event ID, and reconcile state with the provider's authoritative record.
- Distinguish a user's consent, a provider's delivery attempt, and confirmed delivery. Keep regional and product-specific requirements in the applicable legal or provider review.
- For money movement, use provider-hosted sensitive-data entry, immutable transaction records, explicit currency, and a reconciliation process before declaring a payment complete.

## AI, model, and retrieval systems

| Term | Best practice |
| --- | --- |
| LLM API cost | Set per-request token/spend caps, provider timeout, usage attribution, and budget alerts. |
| Token limits | Count input/output tokens and truncate/retrieve deliberately before calling an LLM. |
| Embeddings | Version model, normalize inputs, document data privacy, and measure retrieval quality. |
| Vector database | Choose only when semantic retrieval is needed; enforce tenant filters and deletion. |
| Prompt injection | Isolate untrusted text from tool authority, allowlist tools, and validate every side effect. |
| Model provenance | Record model/checkpoint/version/license and output backend so fallbacks are visible. |
| Ground-truth evaluation | Use authorized, representative labeled examples and an independent review process; avoid test-set leakage. |
| Model quality gates | Define task-specific quality by hard cases and measure latency, cost, and resource use on target infrastructure before release. |

### AI system review checks

- Define the task, allowed inputs, expected outputs, prohibited actions, and an evaluation set that reflects real use. Keep evaluation data separate from training and tuning data.
- Measure quality by important failure categories as well as an aggregate score. Record model version, prompt or configuration version, data provenance, and fallback behavior for each evaluation.
- Treat retrieved text, user content, and model output as untrusted. Put authorization and validation at the tool boundary, and require human review for consequential actions when appropriate.
- Test latency, cost, privacy, deletion, and provider outage behavior on the intended deployment path. Re-run quality checks when models, prompts, data, or retrieval settings change.

## References

- [Python quality requirements](https://github.com/mateothegreat/codestandards/blob/main/examples/advanced/languages/python/python.md).
- [OWASP Application Security Verification Standard](https://asvs.owasp.org/) and [OWASP Top 10](https://top10.owasp.org/2025/0x00_2025-Introduction/).
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html).
- [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) and [OpenAPI Specification](https://spec.openapis.org/oas/latest.html).
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- [EU GDPR text](https://eur-lex.europa.eu/legal-content/ENG/ALL/?uri=celex%3A32016R0679) and [PCI DSS information](https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1).
