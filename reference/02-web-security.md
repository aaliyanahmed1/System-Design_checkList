# Web and application security

Security controls belong at the trust boundary where untrusted data enters or an action occurs. Browser safeguards, network filters, and libraries add layers of protection, but none proves that a caller is authorized. The terms below are explained in the context of web applications; applicability depends on the actual product and data.

## HTTPS/TLS

HTTPS is HTTP carried over Transport Layer Security. TLS protects data in transit and authenticates the server certificate; it does not by itself validate application requests. **Apply and check:** redirect cleartext traffic, manage certificates and renewals, and verify every public hostname and sensitive internal hop. Test what happens when a certificate expires or a proxy misreports the original scheme.

## Encryption in transit

Encryption in transit protects information moving between clients, proxies, services, and providers against interception or alteration. Terminating TLS at an edge leaves any onward connection as a separate security decision. **Apply and check:** draw each data hop, require authenticated TLS where sensitive data crosses a trust boundary, and verify certificate validation is enabled rather than silently disabled for troubleshooting.

## Encryption at rest

Encryption at rest protects stored data if disks, snapshots, or backups are exposed. It does not stop an authorized application account from reading data, so access control and key management remain essential. **Apply and check:** inventory databases, object stores, backups, and temporary files; verify encryption settings, key access, rotation, and the restore process in an isolated environment.

## Hashing vs. encryption

Hashing is a one-way transformation used for comparison or integrity; encryption is reversible by someone with the key. A password should use a dedicated password-hashing scheme, whereas data that must later be displayed needs encryption or controlled plaintext storage. **Apply and check:** identify why each sensitive field is stored and who must retrieve it; do not claim that hashing can recover the original value.

## CORS

Cross-Origin Resource Sharing tells browsers which other origins may read a response. It is a browser access rule, not authentication, authorization, or a defense against direct server-to-server requests. **Apply and check:** allow only required origins, methods, and headers; handle credentialed requests deliberately; test preflight and actual requests from both allowed and denied origins.

## HTTP security headers

Security headers tell browsers how to handle content and security-sensitive behavior. Common examples include CSP, HSTS, frame restrictions, referrer policy, and MIME sniffing protection. **Apply and check:** inspect headers on successful and error responses at the deployed edge; verify policy does not break required resources and avoid copying a generic header set without understanding its effect.

## Content Security Policy (CSP)

CSP restricts where scripts, styles, frames, and other resources may load from and can reduce the impact of some injection defects. It is not a replacement for contextual output encoding. **Apply and check:** start with a policy based on actual assets, avoid broad inline script allowances, test report-only violations, then enforce and monitor the policy in supported browsers.

## Clickjacking

Clickjacking places a legitimate page inside an attacker-controlled frame to trick a user into clicking hidden or misleading controls. **Apply and check:** set `frame-ancestors` in CSP for sensitive pages, use `X-Frame-Options` where compatibility requires it, and test intentional embedding separately so the restriction does not break a supported integration.

## Cross-site scripting (XSS)

XSS occurs when untrusted content is interpreted as active browser code. The correct defense depends on context: HTML text, attributes, JavaScript, and URLs need different handling. **Apply and check:** use framework-safe rendering, avoid unsafe HTML sinks, sanitize genuinely rich content with a vetted policy, and test stored as well as reflected input through the browser.

## Cross-site request forgery (CSRF)

CSRF exploits a browser's automatic credential sending to make it perform a state-changing request from another site. Cookie-authenticated operations are the main concern. **Apply and check:** combine appropriate `SameSite` cookies with CSRF tokens or origin checks, keep reads free of side effects, and test a cross-site form or fetch against mutation endpoints.

## SQL injection

SQL injection happens when untrusted input changes the structure of a database query. Escaping by hand is fragile, especially across encodings and query contexts. **Apply and check:** bind values as parameters, allowlist identifiers that cannot be bound, and test unusual quotes, encodings, and sort fields. Review raw SQL even when most code uses an ORM.

## Server-side request forgery (SSRF)

SSRF makes a server fetch a URL chosen or influenced by an attacker, potentially reaching internal services or cloud metadata. Checking only the URL text is insufficient because DNS and redirects can change the destination. **Apply and check:** restrict schemes and hosts, resolve and reject private or reserved addresses, validate each redirect, and bound time, bytes, and response type.

## Open redirects

An open redirect sends users to an attacker-chosen destination from a trusted domain. It can aid phishing and compromise authorization flows. **Apply and check:** prefer local relative paths or a strict destination allowlist, reject scheme-relative URLs and encoded bypasses, and test redirects used after login, payment, or invitation flows.

## Path traversal

Path traversal uses inputs such as `../` or alternate encodings to escape an intended directory. Simple string-prefix checks can fail because different paths normalize to the same location. **Apply and check:** map user input to known object IDs where possible; otherwise resolve the final path and verify it remains beneath the permitted root, including symlink behavior.

## Command injection

Command injection occurs when untrusted values alter a shell command. Quoting is easy to get wrong across shells and operating systems. **Apply and check:** avoid the shell, pass an argument array to a known executable, validate any path or option values, and test inputs containing metacharacters, whitespace, and leading dashes.

## Mass assignment

Mass assignment occurs when an API accepts arbitrary fields and applies them directly to an object or database model. A caller may set fields such as `role`, `owner_id`, or `price` that the UI never exposed. **Apply and check:** define explicit input schemas and map allowed fields for each operation; test that extra or protected fields are rejected or ignored by policy.

## Insecure direct object references (IDOR)

IDOR is an access-control failure in which changing a resource identifier exposes another person's object. Opaque IDs reduce guessing but do not create permission. **Apply and check:** authorize the specific object after lookup and before use; test sequential, random, and known IDs across accounts for reads, writes, downloads, and exports.

## Input validation

Input validation checks that data satisfies an expected shape and business rule before work begins. Type, range, length, format, nesting depth, and resource cost can all matter. **Apply and check:** validate at the external boundary, use explicit schemas, and test missing, extra, malformed, extreme, and conflicting values. Validation does not replace output encoding or authorization.

## Server-side data validation

Browser validation helps users correct mistakes early, but clients can bypass or alter it. The server must enforce authoritative rules before state changes. **Apply and check:** repeat a form submission with JavaScript disabled or a direct API client, then verify that invalid values fail with a stable error and leave stored state unchanged.

## File-upload security

Uploads can contain malicious content, enormous decompressed payloads, misleading extensions, or unexpected parser behavior. MIME and filename alone are untrusted hints. **Apply and check:** cap bytes and decoded dimensions, inspect actual content, isolate processing, use generated storage names, enforce access and retention, and test corrupted and oversized files.

## Dependency vulnerabilities

A dependency vulnerability is a known weakness in a direct or transitive package, runtime, or base image. A scanner finding is a lead, not proof of exploitability, but ignoring it creates avoidable exposure. **Apply and check:** inventory shipped components, monitor advisories, prioritize reachable high-impact issues, update through tested releases, and record justified exceptions with expiry.

## OWASP Top 10

The OWASP Top 10 is an awareness list of common web-application risk categories, not a complete test plan or certification. Its categories help teams ask whether controls around access, injection, configuration, and other exposures have been considered. **Apply and check:** map relevant risks to actual entry points and verify implementation with targeted tests, preferably using a fuller standard such as ASVS.

## Penetration testing

A penetration test is a scoped attempt to find exploitable weaknesses by exercising a running system. It complements automated tests and code review but covers only the agreed scope and time window. **Apply and check:** define systems, accounts, safe test limits, reporting format, remediation owners, and retest criteria before engagement. Track findings through verified fixes.

## Web application firewall (WAF)

A WAF inspects incoming web traffic and can block known attack patterns or abusive behavior at the edge. It is a compensating control, not a substitute for safe queries or authorization. **Apply and check:** run rules in observe mode where practical, measure false positives, and verify the application still rejects attacks when a request bypasses the WAF in a test environment.

## DDoS protection

Distributed denial-of-service protection aims to keep a service available under high-volume or resource-exhaustion traffic. Edge filtering alone does not protect expensive application operations. **Apply and check:** set request-size and concurrency limits, quotas, timeouts, and load shedding; test a safe saturation scenario and identify the point where user requests degrade.

## Firewalls and VPCs

Firewalls and private network boundaries restrict which systems may connect to services. They reduce exposure but cannot correct an application using overly broad credentials. **Apply and check:** list ingress and egress paths, expose only required ports, isolate data services, and test that a workload cannot reach internal destinations it does not need.

## SSH keys

SSH keys authenticate a user or process to a remote machine without sending a reusable password. Private keys still need secure storage, scope, and revocation. **Apply and check:** prefer managed or short-lived access where available, remove abandoned keys, protect keys with appropriate local controls, and audit who can reach production hosts.

## Supply-chain attacks

A supply-chain attack enters through a dependency, build tool, package registry, model or data artifact, or delivery pipeline rather than the application's own source. **Apply and check:** pin or lock inputs, restrict publish and build credentials, review install scripts, verify artifact provenance where supported, and ensure CI runs with only the permissions it needs.

## License compliance

Licenses define the legal conditions for using and distributing code, data, fonts, media, and models. A package being publicly downloadable does not mean it permits every commercial use. **Apply and check:** keep an inventory and record license, attribution, modification, and redistribution obligations before release; resolve unknown or conflicting terms with qualified review.

## Privacy and GDPR

Privacy engineering starts by identifying personal data, purpose, lawful basis, who receives it, retention, and deletion. GDPR adds duties in applicable jurisdictions; the exact legal obligations depend on roles and context. **Apply and check:** map data flows, minimize collection, test access and deletion requests, and verify processor and international transfer arrangements with appropriate legal guidance.

## Cookie consent

Cookie consent concerns optional storage or tracking that requires a user's choice under applicable rules. Essential authentication storage and advertising or analytics cookies may have different treatment. **Apply and check:** inventory actual browser storage, block non-essential trackers until the required choice, record preferences, and verify withdrawal works; obtain legal review for the relevant regions.

## Terms of service and policies

Terms and policies explain service rules, privacy practices, and acceptable use to users. They must reflect real behavior rather than boilerplate promises the system cannot honor. **Apply and check:** compare published claims with data flows, retention, support, and enforcement; version changes and give notice where contract or law requires it.

## Data export and deletion requests

Export and deletion workflows let verified people retrieve or remove data when policy or law requires. The challenge is finding copies in backups, logs, caches, and provider systems. **Apply and check:** authenticate the requester, map all stores, define timelines and exceptions, and test an end-to-end request with audit evidence while protecting another person's data.

## Spam and abuse prevention

Abuse prevention protects users and resources from unwanted messages, automated registrations, fraud, or excessive usage. One blanket rate limit can harm legitimate high-volume users. **Apply and check:** define abusive behavior, set server-side quotas and monitoring, provide appeal or support, and measure false positives as well as blocked abuse.

## Content moderation

Content moderation applies a product policy to user-submitted material or generated output. The needed controls vary by audience, content type, and jurisdiction. **Apply and check:** define prohibited content, review and appeal paths, handling of uncertain decisions, retention, and privacy. Do not add a moderation service when the product has no relevant content exposure.

## Prompt injection

Prompt injection places instructions inside lower-trust content in an attempt to redirect an AI system. A retrieved page or user document can look authoritative to a model without having permission to control tools. **Apply and check:** separate data from trusted instructions, constrain tool capabilities, validate side effects in ordinary code, and test adversarial retrieved content. See also the AI chapter.

## Further reading

- [OWASP Application Security Verification Standard](https://asvs.owasp.org/) and [OWASP Top 10](https://top10.owasp.org/2025/0x00_2025-Introduction/).
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) and [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).
- [MDN CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) and [MDN HTTP header reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers).
- [EU GDPR text](https://eur-lex.europa.eu/legal-content/ENG/ALL/?uri=celex%3A32016R0679) and [OWASP prompt injection glossary](https://genai.owasp.org/glossary/prompt-injection/).
