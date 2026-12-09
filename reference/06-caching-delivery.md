# Caching, media, and network delivery

Delivery design changes latency, cost, and privacy at the same time. A cache is another copy of data with its own ownership and freshness rules. Introduce edge or serverless layers only after measuring where time is spent.

## Cache invalidation

Invalidation removes or updates a cached value when its source changes. A cache that is fast but stale at the wrong moment can violate business rules or leak old permissions. **Apply and check:** define the authoritative source, all inputs in the cache key, and the event that invalidates it. Test updates, deletes, permission changes, and version changes.

**Mechanism and example:** A product detail response cached under `product:42` becomes wrong when price changes unless the cache is deleted or its key includes a version. Time expiry alone leaves a window of stale data. Permission changes are more dangerous: a once-public document may remain visible in a shared cache. Choose event-driven invalidation, versioned keys, or short TTL according to the freshness contract, and show a write followed immediately by a read through every cache layer.

## TTLs

A time-to-live limits how long a cache entry is considered valid or stored. It bounds staleness but does not guarantee immediate consistency. **Apply and check:** choose TTL from acceptable freshness and update frequency, set size and eviction limits, and test just-before and just-after expiry. Document what happens when the cache is unavailable.

**Mechanism and example:** A five-minute TTL means a value may be stale for nearly five minutes even if the source changes one second after caching. Randomizing expiry can prevent many entries from refreshing simultaneously. A TTL also affects memory and storage pressure, but it does not guarantee eviction at an exact instant. State the acceptable stale window, whether stale-on-error is permitted, and how expired entries are refreshed under concurrent load.

## HTTP caching

HTTP caching lets browsers and intermediaries reuse responses under rules communicated by headers. A public cache may serve one response to many users, so private data needs different directives. **Apply and check:** inspect `Cache-Control`, validators, and `Vary` through the actual CDN and browser; test that authenticated or user-specific responses cannot cross accounts.

**Mechanism and example:** A browser may keep a private response while a CDN shares a public response among users. `Cache-Control` directives, `ETag`, `Last-Modified`, and `Vary` shape reuse and revalidation. A response varying by `Authorization` or cookie should not accidentally be stored under a shared key. Draw the request path through browser, CDN, and origin, then inspect actual headers and cache status before and after a data update.

## Image optimization

Image optimization reduces transferred bytes and decoding cost through dimensions, format, compression, and responsive variants. Too much compression or resizing can harm required quality. **Apply and check:** record target display sizes, cap input dimensions, compare representative visual quality, and measure bytes and page rendering on real devices.

**Mechanism and example:** Serving a 4,000-pixel image into a 400-pixel thumbnail wastes transfer and decoding work. Responsive variants and appropriate formats reduce bytes, but quality, transparency, and device pixel density matter. Preprocessing untrusted images can itself be expensive or unsafe, so dimensions and format need limits. Compare file size and visual quality on representative screens, and measure layout stability by reserving display dimensions.

## Video streaming

Video streaming sends media in chunks or ranges so playback can begin before the whole file arrives. Adaptive streaming may switch quality based on bandwidth, but adds encoding and storage complexity. **Apply and check:** use it only for a video product, test seeking and weak networks, and define authorization, cache, retention, and per-minute delivery cost.

**Mechanism and example:** A long video can be divided into segments at several bitrates; the player switches quality as bandwidth changes. Progressive range requests are simpler for smaller media but may not handle variable networks as well. Encoding multiple renditions increases storage and processing cost. Demonstrate start-up delay, seeking, buffering under a throttled connection, and access control for segment URLs; do not apply streaming architecture to a product that only serves short clips.

## Compression (gzip/Brotli)

Compression reduces transfer size for text formats such as HTML, CSS, JavaScript, and JSON. Already compressed media often gains little while consuming CPU. **Apply and check:** enable supported encodings at the edge, verify `Content-Encoding` and cache variation, compare size and latency, and avoid compressing sensitive responses in a way that introduces a known side channel.

**Mechanism and example:** Compressing a 200 KB JSON or JavaScript response often saves network time, while JPEG or MP4 is already compressed and usually gains little. Compression takes CPU and may interact with caching: the edge must serve the correct encoded variant to each client. Test `Accept-Encoding`, `Content-Encoding`, and `Vary`, then compare transfer size and total response time. Avoid assuming smaller bytes always improve latency when server CPU is saturated.

## Edge computing

Edge computing runs code near users at distributed points of presence. It can shorten network round trips for small operations but may have limited runtime, storage, or data locality. **Apply and check:** measure the latency saved against extra replication and consistency work; keep sensitive logic and data access controls intact at every edge location.

**Mechanism and example:** A small personalization decision can run near the user, but a database write still may travel to a distant primary region. The apparent edge speed can be lost to data access, synchronization, or cold starts. Separate stateless routing and validation from strongly consistent state changes. Diagram user, edge, origin, and data store locations, then measure end-to-end latency and consistency under a regional failure.

## Serverless functions

Serverless functions are deployed units whose runtime scales on demand under platform limits. They can simplify operations but have cold starts, time limits, concurrency caps, and ephemeral storage. **Apply and check:** measure first and warm requests, test maximum payload and duration, set cost limits, and move long work to a durable queue when needed.

**Mechanism and example:** A platform starts function instances as requests arrive and may scale many copies rapidly. That is convenient for bursty work, but each instance can create database connections or provider requests, so downstream capacity still needs limits. Ephemeral disk should not hold authoritative files. Test cold start, maximum execution time, concurrent burst, cancellation, and cost per invocation against a long-running service alternative.

## Cold starts

A cold start is the extra delay when a new runtime initializes before handling a request. It can dominate tail latency for infrequent traffic or large dependencies. **Apply and check:** report cold and warm measurements separately, include deployment and scale-out events, and decide whether prewarming, smaller artifacts, or asynchronous work is justified by user needs.

**Mechanism and example:** A cold function may load runtime code, connect to dependencies, and initialize large libraries before doing useful work. A warm benchmark omits that delay and understates p95 latency when traffic is sporadic or autoscaling occurs. Measure both first request after idle and burst scale-out. Smaller packages, provisioned capacity, or moving long initialization to a worker can help, but each option costs money or complexity.

## Reverse proxies

A reverse proxy accepts client traffic and forwards it to application servers, often handling TLS, routing, and size limits. The application must trust forwarding headers only from known proxies. **Apply and check:** test client IP and scheme handling, request-size limits, timeouts, and error responses through the actual ingress chain.

**Mechanism and example:** A proxy may terminate TLS, enforce body limits, buffer responses, and forward client IP in a header. If the application trusts `X-Forwarded-For` from any caller, a client can spoof its IP and evade a rate limit. Configure a trusted proxy chain and reject oversized requests before they reach expensive parsers. Test redirects, real client IP, streaming/SSE behavior, and timeout alignment through the whole chain.

## API gateways

An API gateway centralizes routing and sometimes authentication, quotas, or observability for multiple APIs. It adds a dependency and should not become the only place business authorization exists. **Apply and check:** document which policies live at the gateway versus service, test bypass paths, and compare operational cost with a simpler proxy when only one service exists.

**Mechanism and example:** A gateway can centralize routing, authentication handoff, quotas, and observability for many services. If a service is reachable directly, gateway-only checks may be bypassed; if the gateway fails, all APIs may be affected. Define which controls are global and which remain inside each service, and trace a request through both. Compare the operational overhead with a simpler reverse proxy when the system has only one backend.

## DNS

DNS resolves names used by clients and services to routing records. Changes propagate according to caching and TTL behavior, so rollback may not be immediate. **Apply and check:** manage records with review, monitor resolution externally, verify certificate names, and keep an inventory of domain ownership and renewal.

**Mechanism and example:** A DNS change may direct users to a new load balancer, but recursive resolvers can retain the old answer until TTL expiration. CNAME chains and certificate validation add dependencies. A low TTL before migration helps but can increase query traffic and is not retroactive for cached records. Stage and verify the new endpoint, monitor resolution from several locations, and document rollback timing rather than promising an instant switch.

## HTTP/TLS termination

TLS termination is the point where encrypted client traffic becomes plaintext for a proxy or application. A later internal hop may need TLS again, depending on trust boundaries. **Apply and check:** draw each hop, validate forwarding headers, enforce redirects and HSTS where appropriate, and test that the application recognizes the original secure scheme without trusting arbitrary client-supplied headers.

**Mechanism and example:** If TLS ends at a load balancer, the backend may receive plain HTTP and rely on a trusted forwarding header to know the original scheme. Trusting that header from arbitrary Internet clients can enable unsafe redirects or secure-cookie mistakes. Use network policy and proxy configuration to establish provenance, then encrypt the onward hop if its trust boundary requires it. Test direct backend access, redirects, HSTS, cookies, and certificate failures.

## Applied case: private response behind a CDN

A service serves `/account/summary` through a reverse proxy and CDN. The response contains a customer's balance, so a shared cache must never serve it to another customer. The design should explicitly decide whether the browser may retain a private copy and how quickly a changed balance must appear. A public asset such as `/assets/app.a1b2.js` has a very different cache policy because its versioned URL can be reused broadly.

Test with two accounts and two clean browser sessions. Fetch the summary through the real edge for account A, then account B, and inspect response headers and CDN cache indicators. Update A's balance and repeat. Report the observed freshness, `Cache-Control`, `Vary`, and any authenticated-cache bypass. This demonstrates why a cache key and TTL are part of the data contract, not merely a speed setting. [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111.html) provides the HTTP caching semantics.

## Further reading

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) for freshness, private caches, and validators.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) for representation and conditional requests.
- [MDN Cache-Control reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control) and [MDN responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images).
