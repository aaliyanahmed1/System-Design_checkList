# API and HTTP contracts

An API contract is what clients can rely on: resources, methods, input and output shapes, authentication, limits, errors, and compatibility. HTTP provides common semantics; an application should make its own decisions explicit rather than making clients infer them from examples.

## HTTP methods

Methods express the intended operation. `GET` retrieves without a state-changing effect, `POST` asks the server to process a request, `PUT` replaces a resource representation, `PATCH` changes part of one, and `DELETE` removes one. **Apply and check:** document method semantics and test that reads do not trigger hidden mutations; design retries with the method's idempotency and application behavior in mind.

## HTTP status codes

Status codes tell clients the broad result before they parse a body: 2xx success, 4xx client-side condition, and 5xx server-side failure. Distinguish unauthenticated `401`, forbidden `403`, missing `404`, conflict `409`, oversized `413`, throttled `429`, and unavailable `503` where applicable. **Apply and check:** test every documented failure, include required headers such as an authentication challenge or `Retry-After`, and avoid returning `200` for an error body.

## Error handling

Error handling turns failures into a stable client response and useful internal evidence. A public message should tell the caller what they can correct without leaking stack traces, credentials, or another user's data. **Apply and check:** define a consistent error code and request ID, log the internal cause once, and test validation, dependency timeout, unexpected exception, and partial work cleanup.

## HTTP headers

Headers carry metadata and controls separate from the response body: content type, caching, authentication challenges, security policy, tracing, and rate-limit information. Intermediaries may add or alter them. **Apply and check:** inspect headers at the actual client-facing edge, not only in an application unit test, and document those clients must rely on.

## Request/response lifecycle

The lifecycle is the ordered path from receiving a request to producing a response and releasing resources. Common stages are parsing, validation, authentication, authorization, quota checks, business work, persistence, and serialization. **Apply and check:** identify where each stage happens, ensure denial occurs before side effects, and close files, connections, and spans on both success and failure.

## REST

REST is an architectural style in which resources have identifiers and standard interface semantics. Many practical APIs use selected REST ideas without meeting every constraint. **Apply and check:** keep resource names and methods predictable, represent state in responses, and avoid action-specific surprises such as a `GET` that creates or deletes data. A consistent contract matters more than claiming a label.

## GraphQL

GraphQL lets clients request selected fields through a typed schema. That flexibility can create expensive nested queries and field-level access leaks if authorization is checked only at the top operation. **Apply and check:** enforce permission where data is resolved, bound depth or cost, set pagination limits, and test queries that cross ownership boundaries or request many nested objects.

## WebSockets

WebSockets maintain a two-way connection after an HTTP upgrade. Authentication at connect time is insufficient if permissions change or individual messages request different actions. **Apply and check:** validate each message schema and permission, bound message size and queues, heartbeat idle connections, and test disconnect, reconnect, and expired credentials.

## Server-sent events (SSE)

SSE streams one-way updates from server to browser over an HTTP response. It is useful when the client only needs to receive progress or event updates. **Apply and check:** authorize the stream, send event IDs if replay matters, bound connection lifetime and buffering, and test reconnect behavior when an event is missed.

## JSON Schema

JSON Schema describes the allowed shape and constraints of JSON data. It can validate types, required fields, enums, ranges, and nested structures, but cannot express every business invariant. **Apply and check:** publish the schema that actually runs, test unknown fields and boundaries, and keep cross-field or database-dependent rules in explicit application validation.

## OpenAPI

OpenAPI is a machine-readable description of HTTP API operations, parameters, security schemes, and responses. It supports documentation and client generation only if it matches deployed behavior. **Apply and check:** validate the document, run contract checks against real endpoints, include error responses and authentication, and review generated clients after compatibility changes.

## API design

API design chooses how consumers express operations and interpret results over time. Good design makes limits, ownership, consistency, and errors predictable. **Apply and check:** review a new endpoint from a client's perspective: can it discover required fields, retry safely, page results, distinguish failures, and survive a compatible server update?

## Pagination

Pagination splits a large collection into bounded responses so latency and memory do not grow with total record count. Offset and cursor schemes have different behavior when data changes between requests. **Apply and check:** set a maximum page size, stable sort order, and clear continuation contract; test empty pages, inserts, deletes, and the last page.

## Cursor-based pagination

A cursor records a position in a deterministic ordering, usually using the last sort value and a unique tie-breaker. It avoids large offset scans and can handle changing data better, though it does not guarantee a frozen snapshot. **Apply and check:** make cursors opaque and tamper-resistant as needed, bind them to filters, and test duplicate sort values and changes between pages.

## API documentation

API documentation is the consumer-facing explanation of requests, permissions, responses, limits, and lifecycle. A schema alone rarely explains business meaning or recovery from an error. **Apply and check:** include realistic examples, authentication and scopes, field semantics, pagination, errors, and deprecation policy; run examples against a test deployment to catch drift.

## API versioning

Versioning gives clients a way to opt into incompatible contract changes. A version may live in a path, header, or media type; the choice matters less than a clear compatibility policy. **Apply and check:** define what counts as breaking, how long old versions live, and which data migrations affect them. Test old clients against the new deployment.

## Backward compatibility

Backward compatibility means existing clients continue working after a server change. Removing a field, changing its meaning, tightening validation, or changing error behavior can break consumers even if the URL stays the same. **Apply and check:** preserve contract tests for supported clients and compare real request patterns before release.

## Breaking changes

A breaking change requires a consumer to update behavior or data handling. Examples include removing a required field, changing an enum, or altering authorization scope. **Apply and check:** inventory consumers, publish a migration path and deadline, deploy a parallel version or compatibility layer where needed, and monitor adoption before retirement.

## Deprecation

Deprecation announces that a feature remains usable for now but has a planned replacement or removal. It is a communication and measurement process, not just a warning in code. **Apply and check:** document replacement, timeline, affected clients, and telemetry; avoid removal until the agreed support window ends or consumers have migrated.

## SDKs

An SDK wraps an API for a particular programming language, reducing repeated authentication, pagination, and error-handling code. It also becomes a compatibility surface with its own versions and tests. **Apply and check:** test generated or hand-written clients against the deployed API, including retries, timeouts, and error parsing, and publish a supported-version matrix.

## Third-party API limits

External providers may limit requests, concurrency, payload size, or spend, and may change availability independently of your service. **Apply and check:** record quotas and timeouts, bound retries and parallelism, handle `429` and `Retry-After`, and decide how users see provider failure. Track usage per operation to avoid surprises.

## Webhooks

A webhook is an HTTP callback sent when an external event occurs. Delivery is commonly repeated and may arrive out of order, so a single request is not proof of a unique state transition. **Apply and check:** verify signature and freshness on the raw payload, store the event ID durably before side effects, acknowledge quickly, and reconcile with the provider's authoritative state.

## HTTP caching headers

Caching headers tell browsers and intermediaries whether and for how long a response can be reused. `Cache-Control` controls freshness and privacy, while validators such as `ETag` support conditional requests. **Apply and check:** distinguish public immutable assets from private user data, test through the CDN and browser, and verify invalidation after a resource changes.

## CDN

A content delivery network serves content from distributed edge locations and can reduce latency and origin load. It also introduces another caching and security boundary. **Apply and check:** use versioned names for immutable assets, define cache rules for dynamic content, check that private responses are never shared, and measure origin and edge behavior separately.

## DNS

The Domain Name System maps names to records used for routing and service discovery. Changes can be cached for their TTL and may interact with TLS certificate validation. **Apply and check:** document owners and records, review changes, monitor resolution from outside the network, and rehearse rollback for critical hostnames.

## Further reading

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) for methods, status codes, and request meaning.
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) for a standard error representation.
- [OpenAPI Specification](https://spec.openapis.org/oas/) and [MDN HTTP status reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status).
- [MDN CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) for browser cross-origin behavior.
