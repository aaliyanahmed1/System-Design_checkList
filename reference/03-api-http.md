# API and HTTP contracts

An API contract is what clients can rely on: resources, methods, input and output shapes, authentication, limits, errors, and compatibility. HTTP provides common semantics; an application should make its own decisions explicit rather than making clients infer them from examples.

## HTTP methods

Methods express the intended operation. `GET` retrieves without a state-changing effect, `POST` asks the server to process a request, `PUT` replaces a resource representation, `PATCH` changes part of one, and `DELETE` removes one. **Apply and check:** document method semantics and test that reads do not trigger hidden mutations; design retries with the method's idempotency and application behavior in mind.

**Mechanism and example:** A browser may prefetch or retry `GET`, so `GET /pay` must not charge a card. `PUT /users/42` expresses replacement and is idempotent at the protocol level, while `POST /orders` may create a new order each time unless the application adds an idempotency key. `PATCH` semantics depend on the patch document used. In an API design, state the effect of each method, whether repeat calls are safe, and how clients detect partial completion.

## HTTP status codes

Status codes tell clients the broad result before they parse a body: 2xx success, 4xx client-side condition, and 5xx server-side failure. Distinguish unauthenticated `401`, forbidden `403`, missing `404`, conflict `409`, oversized `413`, throttled `429`, and unavailable `503` where applicable. **Apply and check:** test every documented failure, include required headers such as an authentication challenge or `Retry-After`, and avoid returning `200` for an error body.

**Mechanism and example:** A client can decide whether to retry, prompt for login, correct input, or display an outage from the status class before reading application-specific details. A `401` response normally includes a `WWW-Authenticate` challenge; `403` indicates refusal despite understanding the request. `404` can intentionally conceal a forbidden resource. A `503` may be temporary, but clients should not retry indefinitely. Build a status matrix for every endpoint and test headers and body together.

## Error handling

Error handling turns failures into a stable client response and useful internal evidence. A public message should tell the caller what they can correct without leaking stack traces, credentials, or another user's data. **Apply and check:** define a consistent error code and request ID, log the internal cause once, and test validation, dependency timeout, unexpected exception, and partial work cleanup.

**Mechanism and example:** A database unique-constraint violation can become a public `409` with a stable code such as `email_already_used`, while the internal log retains database context and request ID. A stack trace in the response leaks implementation details; a generic “something went wrong” without correlation makes support difficult. Separate expected business errors from unexpected failures, specify rollback or cleanup, and test the error envelope with clients that consume it.

## HTTP headers

Headers carry metadata and controls separate from the response body: content type, caching, authentication challenges, security policy, tracing, and rate-limit information. Intermediaries may add or alter them. **Apply and check:** inspect headers at the actual client-facing edge, not only in an application unit test, and document those clients must rely on.

**Mechanism and example:** `Content-Type` tells a client how to parse a body; `Accept` describes preferred representations; `Cache-Control` controls reuse; `Location` may identify a created resource; `Retry-After` can guide throttled clients. A proxy may strip or add headers, so application tests alone are insufficient. Capture a raw request and response through the deployed ingress, document required fields, and reject conflicting content types or ambiguous forwarding headers.

## Request/response lifecycle

The lifecycle is the ordered path from receiving a request to producing a response and releasing resources. Common stages are parsing, validation, authentication, authorization, quota checks, business work, persistence, and serialization. **Apply and check:** identify where each stage happens, ensure denial occurs before side effects, and close files, connections, and spans on both success and failure.

**Mechanism and example:** A safe write path might parse JSON, validate shape, authenticate, authorize the target, check idempotency, perform one transaction, and serialize a result. If quota or permission is checked after the transaction, the denial is too late. Middleware order can change behavior subtly. Draw a sequence diagram showing where request IDs, timeouts, transactions, and error translation begin and end, including a dependency failure halfway through.

## REST

REST is an architectural style in which resources have identifiers and standard interface semantics. Many practical APIs use selected REST ideas without meeting every constraint. **Apply and check:** keep resource names and methods predictable, represent state in responses, and avoid action-specific surprises such as a `GET` that creates or deletes data. A consistent contract matters more than claiming a label.

**Mechanism and example:** A resource-oriented API might use `/orders/42` to represent an order, `GET` to read it, and `PATCH` to change permitted fields. A command such as “cancel” may still be modeled as an explicit transition if ordinary replacement is misleading. Calling an API RESTful does not make its contract clear. Explain resource identity, representations, stateless requests, cache behavior, and the reasons for any action endpoint, then test consistency across similar resources.

## GraphQL

GraphQL lets clients request selected fields through a typed schema. That flexibility can create expensive nested queries and field-level access leaks if authorization is checked only at the top operation. **Apply and check:** enforce permission where data is resolved, bound depth or cost, set pagination limits, and test queries that cross ownership boundaries or request many nested objects.

**Mechanism and example:** A client can request an order, its items, each item's seller, and related reviews in one query. Without bounds, nested selections create expensive resolver work or N+1 database queries. Field-level authorization must protect private values even if the parent object is visible. Show a query-cost rule, pagination on collection fields, and tests for another tenant's nested data. Compare the flexibility gained against caching and operational complexity.

## WebSockets

WebSockets maintain a two-way connection after an HTTP upgrade. Authentication at connect time is insufficient if permissions change or individual messages request different actions. **Apply and check:** validate each message schema and permission, bound message size and queues, heartbeat idle connections, and test disconnect, reconnect, and expired credentials.

**Mechanism and example:** After an HTTP upgrade, a browser and server exchange messages over a long-lived channel. A client may send `{"action":"delete","id":42}` long after its permissions changed, so checking only at connect time is unsafe. Define per-message schema, authorization, maximum size, heartbeat, and back-pressure behavior. Test expired sessions, slow consumers, reconnects, duplicate messages, and what the client sees when a server instance restarts.

## Server-sent events (SSE)

SSE streams one-way updates from server to browser over an HTTP response. It is useful when the client only needs to receive progress or event updates. **Apply and check:** authorize the stream, send event IDs if replay matters, bound connection lifetime and buffering, and test reconnect behavior when an event is missed.

**Mechanism and example:** A server can stream progress lines with event IDs over one HTTP response; the browser reconnects and may send `Last-Event-ID` to resume. This is simpler than a WebSocket when only server-to-client updates are needed. It still consumes connections and may be buffered by proxies. Document event retention and authorization, then test a disconnected client, a missed event, and a resource whose permission is revoked midstream.

## JSON Schema

JSON Schema describes the allowed shape and constraints of JSON data. It can validate types, required fields, enums, ranges, and nested structures, but cannot express every business invariant. **Apply and check:** publish the schema that actually runs, test unknown fields and boundaries, and keep cross-field or database-dependent rules in explicit application validation.

**Mechanism and example:** A schema can require `quantity` to be an integer between 1 and 100 and forbid unknown top-level fields. It cannot by itself confirm that the authenticated user owns `product_id` or that stock is available. Distinguish structural validation from business and authorization checks. Include a sample valid payload, missing field, wrong type, and unsupported enum in the documentation, then run those examples against the actual validator.

## OpenAPI

OpenAPI is a machine-readable description of HTTP API operations, parameters, security schemes, and responses. It supports documentation and client generation only if it matches deployed behavior. **Apply and check:** validate the document, run contract checks against real endpoints, include error responses and authentication, and review generated clients after compatibility changes.

**Mechanism and example:** An OpenAPI document names paths, methods, parameters, request bodies, security requirements, and possible responses. Tools can generate docs and SDKs, but a generated file can drift from server behavior or omit business rules. In a final project, include the specification, validate it with an OpenAPI tool, and run contract tests for success and failure examples. State which version of the specification and API the document describes.

## API design

API design chooses how consumers express operations and interpret results over time. Good design makes limits, ownership, consistency, and errors predictable. **Apply and check:** review a new endpoint from a client's perspective: can it discover required fields, retry safely, page results, distinguish failures, and survive a compatible server update?

**Mechanism and example:** Suppose a client creates a long-running report. The design must decide whether to return `201` with the report, `202` with a job URL, or a synchronous error when capacity is full. That choice affects retries, polling, cancellation, and UX. Review the entire client journey, not just field names. Show sample requests and responses, state transitions, limits, authorization, and what an old client observes after a server update.

## Pagination

Pagination splits a large collection into bounded responses so latency and memory do not grow with total record count. Offset and cursor schemes have different behavior when data changes between requests. **Apply and check:** set a maximum page size, stable sort order, and clear continuation contract; test empty pages, inserts, deletes, and the last page.

**Mechanism and example:** Offset pagination (`?offset=100`) is simple but large offsets may scan many rows, and inserts can shift records between pages. Cursor pagination ties continuation to an ordering key, with different consistency tradeoffs. Every page needs a maximum size and stable order. Demonstrate 0, 1, and many results, ties in sort values, and insert/delete activity while a client traverses pages.

## Cursor-based pagination

A cursor records a position in a deterministic ordering, usually using the last sort value and a unique tie-breaker. It avoids large offset scans and can handle changing data better, though it does not guarantee a frozen snapshot. **Apply and check:** make cursors opaque and tamper-resistant as needed, bind them to filters, and test duplicate sort values and changes between pages.

**Mechanism and example:** With order `(created_at DESC, id DESC)`, the next page can request rows after the last pair returned. Including the unique ID avoids skipping rows with the same timestamp. An opaque cursor may encode filters and a signature so clients cannot alter internal state. Explain whether results are a live view or fixed snapshot, and test a new row inserted between page requests without duplicates or gaps under the promised semantics.

## API documentation

API documentation is the consumer-facing explanation of requests, permissions, responses, limits, and lifecycle. A schema alone rarely explains business meaning or recovery from an error. **Apply and check:** include realistic examples, authentication and scopes, field semantics, pagination, errors, and deprecation policy; run examples against a test deployment to catch drift.

**Mechanism and example:** A consumer needs more than a field list: they need to know how to obtain credentials, whether `price` uses minor currency units, how pagination ends, and what to do after `429` or a timeout. Examples should be executable and match the deployed API. Treat documentation as a contract artifact in CI, test snippets or generated clients, and record deprecations and support windows where external consumers exist.

## API versioning

Versioning gives clients a way to opt into incompatible contract changes. A version may live in a path, header, or media type; the choice matters less than a clear compatibility policy. **Apply and check:** define what counts as breaking, how long old versions live, and which data migrations affect them. Test old clients against the new deployment.

**Mechanism and example:** A path such as `/v2/orders` can coexist with `/v1/orders`, but every shared data change still needs to support both versions during migration. A header version has similar obligations with different routing. Version only when contract compatibility requires it; internal refactors do not need a new public version. Write a policy for supported versions, breaking changes, migration notice, and retirement evidence, then test old clients against new deployments.

## Backward compatibility

Backward compatibility means existing clients continue working after a server change. Removing a field, changing its meaning, tightening validation, or changing error behavior can break consumers even if the URL stays the same. **Apply and check:** preserve contract tests for supported clients and compare real request patterns before release.

**Mechanism and example:** Adding an optional response field is often safe, while changing a field from integer cents to decimal dollars silently corrupts clients. Tightening validation can also reject inputs that previously worked. Identify actual consumers, capture contract tests, and compare usage telemetry before rollout. Compatibility includes status codes, ordering, nullability, and timing assumptions, not only JSON field names. Record any deliberate break with a migration path.

## Breaking changes

A breaking change requires a consumer to update behavior or data handling. Examples include removing a required field, changing an enum, or altering authorization scope. **Apply and check:** inventory consumers, publish a migration path and deadline, deploy a parallel version or compatibility layer where needed, and monitor adoption before retirement.

**Mechanism and example:** Removing an enum member can break a mobile app that is installed for months, even after the server release is complete. A safe migration may add a new field, support both formats, update clients, measure adoption, and only then remove the old field. Explain impact and rollout sequence in the API change proposal. Test old and new client fixtures through each intermediate state, including rollback.

## Deprecation

Deprecation announces that a feature remains usable for now but has a planned replacement or removal. It is a communication and measurement process, not just a warning in code. **Apply and check:** document replacement, timeline, affected clients, and telemetry; avoid removal until the agreed support window ends or consumers have migrated.

**Mechanism and example:** Marking `/v1/export` deprecated should include a replacement, date or condition for retirement, communication channel, and usage tracking. A warning hidden in source code does not reach consumers. Some clients may be unable to upgrade quickly; business owners must decide the support window. Show a migration example, collect per-client usage where privacy permits, and verify the old path is removed only after the announced process.

## SDKs

An SDK wraps an API for a particular programming language, reducing repeated authentication, pagination, and error-handling code. It also becomes a compatibility surface with its own versions and tests. **Apply and check:** test generated or hand-written clients against the deployed API, including retries, timeouts, and error parsing, and publish a supported-version matrix.

**Mechanism and example:** A Python SDK may wrap authentication, pagination, retries, and typed response parsing so each consumer does not repeat them. If it retries a non-idempotent `POST` blindly, the SDK can cause duplicate orders. Generated clients also depend on a correct OpenAPI document. Publish SDK versions tied to compatible API versions, test against a real test server, and expose underlying request IDs and errors for diagnosis.

## Third-party API limits

External providers may limit requests, concurrency, payload size, or spend, and may change availability independently of your service. **Apply and check:** record quotas and timeouts, bound retries and parallelism, handle `429` and `Retry-After`, and decide how users see provider failure. Track usage per operation to avoid surprises.

**Mechanism and example:** An email provider may allow 100 requests per second and charge per message. A local retry storm can exceed both throughput and budget when the provider slows down. Use a shared limiter, retry budget, idempotency where supported, and a queue for non-urgent work. Document provider quota, timeout, expected error format, and fallback. Simulate `429`, delayed responses, and partial outage rather than testing only a happy integration call.

## Webhooks

A webhook is an HTTP callback sent when an external event occurs. Delivery is commonly repeated and may arrive out of order, so a single request is not proof of a unique state transition. **Apply and check:** verify signature and freshness on the raw payload, store the event ID durably before side effects, acknowledge quickly, and reconcile with the provider's authoritative state.

**Mechanism and example:** A provider signs the raw request body; the receiver verifies the signature and timestamp before parsing and recording the event. It then returns promptly after durable acceptance and processes work idempotently. Event delivery can be repeated or out of order, so a unique event ID and provider-state reconciliation matter. Draw the delivery, deduplication, queue, side-effect, and acknowledgement sequence and test a lost acknowledgement after successful processing.

## HTTP caching headers

Caching headers tell browsers and intermediaries whether and for how long a response can be reused. `Cache-Control` controls freshness and privacy, while validators such as `ETag` support conditional requests. **Apply and check:** distinguish public immutable assets from private user data, test through the CDN and browser, and verify invalidation after a resource changes.

**Mechanism and example:** `Cache-Control: public, max-age=...` permits shared reuse, while `private` limits shared caching; `no-store` is appropriate for some sensitive responses. `ETag` lets a client ask whether a representation changed without downloading it again. Misconfigured `Vary` can serve one user's variant to another. Show header examples for immutable assets and authenticated data, then verify behavior through a real intermediary and after content changes.

## CDN

A content delivery network serves content from distributed edge locations and can reduce latency and origin load. It also introduces another caching and security boundary. **Apply and check:** use versioned names for immutable assets, define cache rules for dynamic content, check that private responses are never shared, and measure origin and edge behavior separately.

**Mechanism and example:** A CDN caches public assets near users, reducing origin requests and network distance. It can also cache an incorrectly labeled authenticated response and expose data broadly. Versioned filenames make immutable asset caching straightforward, while dynamic API data needs explicit rules. Measure cache hit ratio and user latency, test invalidation, and inspect headers at the edge. A CDN cannot repair a slow database query on cache misses.

## DNS

The Domain Name System maps names to records used for routing and service discovery. Changes can be cached for their TTL and may interact with TLS certificate validation. **Apply and check:** document owners and records, review changes, monitor resolution from outside the network, and rehearse rollback for critical hostnames.

**Mechanism and example:** A domain's A, AAAA, CNAME, or other records guide clients to an endpoint, but resolvers may cache old answers until TTL expires. Changing DNS during an incident is therefore not an instantaneous rollback. Certificates must cover the resolved hostname, and delegated zones have their own ownership risk. Keep a record inventory, review changes, and query from multiple external resolvers after migration.

## Applied case: asynchronous report API

Imagine `POST /reports` accepts filters and starts a report that may take several minutes. A synchronous `200` with a placeholder body would misrepresent the state. A clearer contract returns `202 Accepted` with a stable job resource and a `Location` header. The client polls `GET /reports/{id}` or subscribes to an authorized event stream, then downloads the result when complete. Repeated submissions use an idempotency key if duplicate reports are undesirable.

```http
POST /reports HTTP/1.1
Authorization: Bearer <token>
Idempotency-Key: <unique-client-key>
Content-Type: application/json

{"from":"2026-01-01","to":"2026-01-31"}

HTTP/1.1 202 Accepted
Location: /reports/rpt_123
Content-Type: application/json

{"id":"rpt_123","status":"queued"}
```

The paper should define request schema, date interpretation, authorization, size limits, job states, cancellation, retention, and error responses. Test a repeated `POST`, an unauthorized status read, an invalid range, a worker failure, and an expired report. Discuss which behavior is guaranteed by [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html) and which is an application contract. The example identifiers and dates are illustrative.

## Further reading

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) for methods, status codes, and request meaning.
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) for a standard error representation.
- [OpenAPI Specification](https://spec.openapis.org/oas/) and [MDN HTTP status reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status).
- [MDN CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) for browser cross-origin behavior.
