# Caching, media, and network delivery

Delivery design changes latency, cost, and privacy at the same time. A cache is another copy of data with its own ownership and freshness rules. Introduce edge or serverless layers only after measuring where time is spent.

## Cache invalidation

Invalidation removes or updates a cached value when its source changes. A cache that is fast but stale at the wrong moment can violate business rules or leak old permissions. **Apply and check:** define the authoritative source, all inputs in the cache key, and the event that invalidates it. Test updates, deletes, permission changes, and version changes.

## TTLs

A time-to-live limits how long a cache entry is considered valid or stored. It bounds staleness but does not guarantee immediate consistency. **Apply and check:** choose TTL from acceptable freshness and update frequency, set size and eviction limits, and test just-before and just-after expiry. Document what happens when the cache is unavailable.

## HTTP caching

HTTP caching lets browsers and intermediaries reuse responses under rules communicated by headers. A public cache may serve one response to many users, so private data needs different directives. **Apply and check:** inspect `Cache-Control`, validators, and `Vary` through the actual CDN and browser; test that authenticated or user-specific responses cannot cross accounts.

## Image optimization

Image optimization reduces transferred bytes and decoding cost through dimensions, format, compression, and responsive variants. Too much compression or resizing can harm required quality. **Apply and check:** record target display sizes, cap input dimensions, compare representative visual quality, and measure bytes and page rendering on real devices.

## Video streaming

Video streaming sends media in chunks or ranges so playback can begin before the whole file arrives. Adaptive streaming may switch quality based on bandwidth, but adds encoding and storage complexity. **Apply and check:** use it only for a video product, test seeking and weak networks, and define authorization, cache, retention, and per-minute delivery cost.

## Compression (gzip/Brotli)

Compression reduces transfer size for text formats such as HTML, CSS, JavaScript, and JSON. Already compressed media often gains little while consuming CPU. **Apply and check:** enable supported encodings at the edge, verify `Content-Encoding` and cache variation, compare size and latency, and avoid compressing sensitive responses in a way that introduces a known side channel.

## Edge computing

Edge computing runs code near users at distributed points of presence. It can shorten network round trips for small operations but may have limited runtime, storage, or data locality. **Apply and check:** measure the latency saved against extra replication and consistency work; keep sensitive logic and data access controls intact at every edge location.

## Serverless functions

Serverless functions are deployed units whose runtime scales on demand under platform limits. They can simplify operations but have cold starts, time limits, concurrency caps, and ephemeral storage. **Apply and check:** measure first and warm requests, test maximum payload and duration, set cost limits, and move long work to a durable queue when needed.

## Cold starts

A cold start is the extra delay when a new runtime initializes before handling a request. It can dominate tail latency for infrequent traffic or large dependencies. **Apply and check:** report cold and warm measurements separately, include deployment and scale-out events, and decide whether prewarming, smaller artifacts, or asynchronous work is justified by user needs.

## Reverse proxies

A reverse proxy accepts client traffic and forwards it to application servers, often handling TLS, routing, and size limits. The application must trust forwarding headers only from known proxies. **Apply and check:** test client IP and scheme handling, request-size limits, timeouts, and error responses through the actual ingress chain.

## API gateways

An API gateway centralizes routing and sometimes authentication, quotas, or observability for multiple APIs. It adds a dependency and should not become the only place business authorization exists. **Apply and check:** document which policies live at the gateway versus service, test bypass paths, and compare operational cost with a simpler proxy when only one service exists.

## DNS

DNS resolves names used by clients and services to routing records. Changes propagate according to caching and TTL behavior, so rollback may not be immediate. **Apply and check:** manage records with review, monitor resolution externally, verify certificate names, and keep an inventory of domain ownership and renewal.

## HTTP/TLS termination

TLS termination is the point where encrypted client traffic becomes plaintext for a proxy or application. A later internal hop may need TLS again, depending on trust boundaries. **Apply and check:** draw each hop, validate forwarding headers, enforce redirects and HSTS where appropriate, and test that the application recognizes the original secure scheme without trusting arbitrary client-supplied headers.

## Further reading

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) for freshness, private caches, and validators.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) for representation and conditional requests.
- [MDN Cache-Control reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control) and [MDN responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images).
