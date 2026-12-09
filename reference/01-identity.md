# Identity, access, and account security

Identity answers *who is making the request*; access control answers *what that identity may do*. Trace both decisions on the server, including background work and data access. The definitions below synthesize the linked standards in plain language; the implementation checks are engineering guidance, not a claim that every application needs every mechanism.

## Authentication

Authentication is the process of establishing that a caller controls a claimed identity, usually by verifying a password, passkey, session, or token. It precedes permission checks but does not replace them: a signed-in customer may still be forbidden from another customer's record. **Apply and check:** identify the component that verifies credentials, test absent and expired credentials, and confirm the resulting identity cannot be supplied by an untrusted request field.

**Mechanism and example:** In a web app, a login handler verifies a credential and issues a session identifier; later requests present that identifier and the server resolves it to a user. The critical trust boundary is the server-side verification, not the presence of a username in a request. A frequent failure is accepting a client-supplied `user_id` after login without comparing it to the session. For a final project, draw this sequence and show tests for invalid, expired, and revoked credentials.

## Authorization

Authorization decides whether an identified caller may perform a particular action on a particular resource. It may depend on ownership, role, relationship, subscription, or resource state. Hiding a button is only a usability choice; the server must enforce the decision. **Apply and check:** request a record belonging to another account, then try read, update, and delete paths; verify that each is denied before any side effect.

**Mechanism and example:** Consider `GET /documents/42`: authentication establishes the caller, but authorization must compare that caller with document 42's owner or an explicit sharing policy. Applying a role such as “user” to every document would be too broad. Central policies reduce missed checks, while data-layer constraints can add defense in depth. Show a permission matrix and demonstrate that changing the URL, request body, or export route cannot bypass the same rule.

## Principle of least privilege

Least privilege means granting only the capabilities needed for a specific task, for as long as needed. It applies to people, services, database accounts, cloud roles, and tokens. Broad access increases the damage from mistakes or credential theft. **Apply and check:** list each principal's permissions, remove unused grants, and prove a worker or API key cannot reach unrelated data or administration functions.

**Mechanism and example:** A thumbnail worker needs to read an input object and write an output object; it does not need to change billing records or administer users. Separate identities and scoped permissions limit the impact if the worker is compromised. The tradeoff is managing more roles and grants, which is usually cheaper than a broad shared credential. In a project report, list each service identity, required action, resource scope, and evidence that unrelated actions fail.

## Role-based access control (RBAC)

RBAC groups permissions into roles such as viewer, editor, and administrator. A role is useful when many users share the same job, but complex ownership rules may still require object-level policy. **Apply and check:** document the permission matrix, enforce it in a shared server-side policy, and test every role against both allowed and denied actions. Avoid assuming the role name itself proves access to a resource.

**Mechanism and example:** A role is a named collection of permissions, not a substitute for resource context. An “editor” may edit only documents in a workspace to which they belong; the role and membership must both hold. Too many ad hoc roles create role explosion and unclear policy. Model permissions first, then group stable combinations into roles. Present a role-action matrix and test role changes without restarting a session if revocation must take effect immediately.

## Row-level security (RLS)

RLS is a database policy that restricts which rows a database principal may read or modify. It can provide a second boundary for tenant or user isolation, provided application connections carry trustworthy context and privileged bypass roles are controlled. **Apply and check:** execute real queries as each relevant role or tenant, including joins and writes, and verify that missing context yields no unintended access.

**Mechanism and example:** A database policy can implicitly add a tenant predicate to selects and writes, making an accidental query without `tenant_id` less dangerous. It works only when the application sets trusted tenant context and does not connect through a role that bypasses policies. Joins, views, functions, and background jobs need explicit review. Include a small SQL policy example in a project appendix and run the same query under two tenants to show isolation.

## Multi-tenancy

Multi-tenancy lets one service host data for separate customers or organizations. The core invariant is that one tenant cannot see or change another tenant's data, including through caches, jobs, search, exports, and object storage. **Apply and check:** bind tenant identity from the authenticated context, include it in data queries and cache keys, and run cross-tenant tests on every access path.

**Mechanism and example:** A tenant can be represented by an organization ID attached to records, jobs, object keys, and cache entries. A request's tenant should come from an authenticated membership, never from an arbitrary form field alone. The subtle failures are often outside the main database query: search indexes, exports, signed download URLs, and metrics can cross boundaries. Use a data-flow diagram and a cross-tenant test matrix covering every storage and delivery path.

## API keys

An API key is a secret that identifies a calling application or integration. Unlike a user session, it often represents a service and may remain valid for a long time. **Apply and check:** issue keys with explicit scopes, show the full secret only on creation, store a verifier rather than plaintext where possible, support rotation and revocation, and test that a narrow key cannot call a broader endpoint.

**Mechanism and example:** A key may contain a public lookup prefix and a random secret; the server looks up the prefix and verifies a stored hash of the secret. The key then maps to scopes and an owning account. This permits revocation and rotation without storing plaintext. A common mistake is placing a key in a URL, where browser history, proxies, and logs may capture it. Demonstrate narrow-scope denial and a two-key rotation period.

## Password hashing

Password hashing stores a one-way verifier instead of a recoverable password. A slow, adaptive password-hashing algorithm makes large-scale guessing more expensive after a database leak; a fast general hash alone is unsuitable. **Apply and check:** use a maintained identity library, preserve algorithm and work-factor metadata, test verification and upgrade paths, and ensure passwords never appear in logs, analytics, or error reports.

**Mechanism and example:** A password verifier stores an encoded result containing the algorithm, salt, work factor, and derived hash. At login, it recomputes the derivation and compares securely. Slow, memory-hard schemes raise the cost of offline guessing after a leak, but they also consume server resources, so login rate limits remain important. Explain why ordinary SHA-256 is insufficient and show how the library upgrades old parameters after a successful login.

## Salting

A salt is a unique value combined with each password before hashing. It prevents identical passwords from producing identical stored verifiers and defeats reuse of precomputed hash lists. Modern password-hashing libraries generate and store salts as part of their encoded output. **Apply and check:** use the library's salt handling; do not use one global salt or invent a custom scheme.

**Mechanism and example:** If two users choose the same password, unique random salts produce different stored verifiers. A salt is not required to be secret; its uniqueness is what defeats precomputed tables and reveals less about password reuse. A system-wide “pepper” is a separate optional secret with different rotation costs. Avoid manually appending strings before hashing. A project demonstration can create two users with the same password and compare stored verifier strings safely.

## Sessions

A session links later requests to an earlier authentication event, usually through a secret cookie or token. It needs an idle limit, an overall lifetime, and a way to end or revoke it when the risk warrants. **Apply and check:** test login, renewal, logout, expiry, password reset, and concurrent sessions; confirm a revoked session cannot keep using protected endpoints.

**Mechanism and example:** A session identifier is a bearer secret: possession is enough to impersonate the user until expiry or revocation. The server stores session state or validates a token, then applies idle and absolute limits based on risk. Rotation after login or privilege change reduces fixation risks. A realistic test should hold two browser sessions, log out one, reset the password, and observe exactly which sessions remain valid under the stated policy.

## JWTs

A JSON Web Token is a signed claims container, often used as a bearer token. Its signature proves integrity only when the verifier also checks the expected issuer, audience, algorithm, purpose, and time claims. A valid token is not automatically authorized for every resource. **Apply and check:** reject modified, expired, wrong-audience, and wrong-purpose tokens; plan revocation or short lifetimes where needed.

**Mechanism and example:** A JWT consists of encoded header, claims, and signature. Decoding is easy and does not verify trust; the server must validate the signature and the intended audience, issuer, time, and purpose. Because self-contained tokens can remain valid without a database lookup, immediate revocation is a design tradeoff. Compare short-lived access tokens plus controlled refresh with an opaque session, and test algorithm-confusion and wrong-audience rejection using a vetted library.

## OAuth 2.0

OAuth 2.0 allows a client to obtain delegated access to an API without receiving the user's password. It is an authorization framework; identity information is usually added through OpenID Connect. **Apply and check:** use authorization code with PKCE for browser or public clients, exact redirect URIs, state and transaction binding, narrow scopes, and secure token storage. Test consent denial and token revocation.

**Mechanism and example:** The browser is redirected to an authorization server, receives a short-lived code, and the client exchanges that code for tokens. PKCE binds the code to the client that initiated the flow, limiting code interception. `state` or equivalent transaction binding protects the login journey. OAuth authorizes access to a resource; it does not automatically prove an end-user identity. Show a sequence diagram with client, authorization server, resource server, and user, including denial and token refresh.

## Two-factor authentication (2FA)

2FA requires two distinct types of evidence, commonly something known and something possessed. It reduces the value of a stolen password, but phishing can still defeat some second factors. **Apply and check:** protect privileged actions with an appropriate factor, provide a secure recovery path, and test enrollment, loss, replacement, and removal. Prefer phishing-resistant authenticators when feasible.

**Mechanism and example:** A password plus a one-time code uses knowledge and possession factors, but a phishing site can relay both in real time. A passkey or hardware security key offers stronger origin binding. Recovery codes and support processes are part of the security boundary: an attacker may target recovery instead of login. Compare threat models, document enrollment and replacement rules, and test whether privileged actions require recent reauthentication rather than trusting an old session forever.

## Passkeys

Passkeys are discoverable public-key credentials built on WebAuthn. The private key stays with the authenticator, and the credential is scoped to the relying party, which helps resist phishing. **Apply and check:** verify the challenge, origin, relying-party ID, signature, and user-presence or verification requirements; design account recovery so it does not become an easier bypass.

**Mechanism and example:** During registration, an authenticator creates a key pair scoped to the site's relying-party ID; the server stores the public key. During sign-in, the authenticator signs a fresh challenge after user interaction. The server checks challenge, origin, RP ID, signature, and expected user state. Synced passkeys improve usability but change recovery assumptions. A project should explain registration, authentication, account recovery, and the risk of fallback to a weaker method.

## Single sign-on (SSO)

SSO delegates sign-in to a central identity provider so users can access multiple applications. The application still owns its local authorization rules and must map external claims or groups carefully. **Apply and check:** validate issuer, audience, signatures, and provisioning or deprovisioning behavior; test a removed user and a changed group before relying on SSO for access control.

**Mechanism and example:** A company identity provider authenticates staff and sends a signed assertion or token to an application. The application validates it and maps the identity to a local account and roles. Incorrect group mapping or delayed deprovisioning can leave former staff with access. Explain identity provisioning separately from login and authorization, then test revoked users, changed group membership, expired assertions, and a provider outage.

## Magic links

A magic link is a one-time URL delivered to an email address to complete sign-in or another sensitive action. Possession of the mailbox becomes the credential, so forwarding, leaked URLs, and automated email scanners matter. **Apply and check:** use short expiry, single use, action binding, safe redirect handling, and a confirmation step where link prefetching could consume or execute the action.

**Mechanism and example:** The server stores a hashed one-time token tied to an account, action, and expiry, then emails a URL containing the raw token. On use, it consumes the token atomically and starts the intended session or action. Email scanners may open links before humans, so destructive actions should require confirmation after landing. Demonstrate that a second use fails and that changing the requested redirect or account does not reuse the token.

## Email verification

Email verification establishes that a user can receive mail at a claimed address; it does not prove legal identity or ongoing control forever. It is useful before sending sensitive data or enabling account recovery. **Apply and check:** issue a short-lived one-time token, bind it to the intended address and account, and invalidate it when the address changes.

**Mechanism and example:** Verification proves only that someone currently controls the mailbox receiving the link. It does not prove the person is who they claim or that they will control the address later. A verification token should bind to the exact pending address and expire after use. When an address changes, send notice to the old address where appropriate and invalidate previous tokens. Test stale tokens, repeated clicks, and address changes during verification.

## Password reset flows

A reset flow replaces a forgotten credential without revealing whether an account exists. The reset token is effectively a temporary credential and must be protected accordingly. **Apply and check:** use single-use, short-lived tokens, rate-limit requests, return generic public responses, invalidate old reset links, and decide whether existing sessions must be revoked after success.

**Mechanism and example:** A reset request should return the same public message whether an email is registered or not, while sending a one-time token only for real accounts. The token must be stored securely, consumed atomically, and limited in lifetime. Resetting should consider session revocation and user notification. A frequent mistake is leaking account existence through timing or response detail. Show tests for enumeration, expired token, double use, and concurrent reset attempts.

## Token expiration and refresh

Access-token expiry limits the useful life of a stolen token; refresh mechanisms let legitimate clients obtain new access without repeated sign-in. A refresh token usually carries higher long-term risk. **Apply and check:** store it securely, rotate on use when appropriate, detect reuse, and revoke the related token family on suspected theft. Test clock skew and concurrent refresh requests.

**Mechanism and example:** Short-lived access tokens reduce exposure after theft; a refresh token extends the relationship and therefore needs stronger storage and replay controls. With rotation, each refresh replaces the old token, so reuse of an old one signals compromise. Concurrent browser tabs can create benign races; the design must handle them deliberately. Document token family, expiry, revocation, and what happens when refresh fails while an operation is pending.

## Cookie flags (`HttpOnly`, `Secure`, `SameSite`)

These cookie attributes restrict how a browser handles a cookie. `HttpOnly` blocks ordinary JavaScript access, `Secure` limits transmission to HTTPS, and `SameSite` limits cross-site sending; none of them replaces server-side authorization. **Apply and check:** inspect the actual `Set-Cookie` header in the deployed path, scope domain and path narrowly, and test login and CSRF behavior in supported browsers.

**Mechanism and example:** A session cookie with `HttpOnly; Secure; SameSite=Lax` is inaccessible to normal JavaScript, sent only over HTTPS, and limited in some cross-site contexts. `SameSite=None` is needed for some cross-site integrations but requires `Secure` and a stronger CSRF design. Domain and path can inadvertently expose cookies to sibling apps. Inspect browser storage and network requests to prove the flags work in the real deployment, including redirects and embedded flows.

## Secret rotation

Rotation replaces a key or credential without interrupting authorized traffic. A safe rotation often needs an overlap period during which old and new values can be verified, followed by revocation of the old value. **Apply and check:** document owner, schedule, propagation, rollback, and affected clients; rehearse a rotation and confirm logs reveal only secret identifiers, never values.

**Mechanism and example:** A signing key rotation may require new messages to use key B while validators temporarily accept both A and B; after old tokens expire, A can be retired. Database passwords may require overlapping accounts or staged deployment. A one-step replacement can break every live instance. Show a timeline, version identifiers, maximum overlap, emergency revoke path, and evidence that old credentials stop working after retirement.

## Secrets management

Secrets management covers creation, storage, distribution, access, auditing, and deletion of credentials. A secret manager or equivalent controlled service is preferable to source files and copied environment files. **Apply and check:** identify every secret's owner and consumer, restrict read permissions, scan source and build artifacts, and confirm error handling and diagnostics do not print values.

**Mechanism and example:** A managed secret store controls which workload may read a value and records access, while the application obtains it at startup or through a controlled refresh. Encryption of a `.env` file in source control is still risky if decryption keys are broadly shared. The design must cover local development, CI, staging, production, and incident rotation. Provide a secret inventory with owner and consumer, but never publish values in the project report.

## Audit logs

An audit log records security-relevant actions such as permission changes, account recovery, and data export in a form suitable for later investigation. It differs from routine debug logging because integrity, actor identity, timestamps, and retention matter. **Apply and check:** record who did what to which resource and when, protect the log from ordinary users, and omit secret or sensitive payload content.

**Mechanism and example:** When an administrator changes a role, an audit event should include actor, target, action, time, outcome, and request ID. It should not contain the user's password or whole document. Append-only storage and restricted deletion improve integrity, but retention and privacy still matter. Distinguish this record from a debug log and demonstrate reconstruction of a sensitive action from the audit trail without exposing unrelated data.

## Account lockout

Account lockout temporarily blocks access after suspicious failures. A permanent lockout based only on failed attempts can let an attacker deny service to a victim, so graduated throttling or risk checks are often safer. **Apply and check:** test repeated failures, legitimate recovery, and attack against a known username; ensure support can restore access with appropriate verification.

**Mechanism and example:** Locking an account after a fixed number of failures slows guessing but can let an attacker deny a victim access by submitting bad passwords. Progressive delays, risk-based checks, and user notification may give a better balance. Recovery must be secure and available. In a project threat model, compare attacker cost, legitimate-user friction, and denial-of-service risk; test both a targeted account and many-account password spraying.

## Brute-force protection

Brute-force protection limits automated credential guesses and token enumeration. Controls can include per-account and per-source throttles, breached-password checks, and monitoring; IP-only rules are easy to evade and can punish shared networks. **Apply and check:** test distributed attempts, username spraying, and recovery endpoints, then verify alerts contain enough context without exposing credentials.

**Mechanism and example:** A distributed attacker can rotate IP addresses while trying one password against many accounts, so an IP-only limiter misses password spraying. Combine account-based velocity, source reputation, breached-password detection, and monitoring, with privacy-conscious thresholds. Limits must be shared across application replicas. Explain which counter keys and windows you use, how false positives recover, and how a legitimate busy office network is treated.

## CAPTCHA

CAPTCHA tries to distinguish automation from human use, usually as a friction step when abuse signals rise. It is neither an identity proof nor a substitute for quotas, and it can block users with accessibility needs. **Apply and check:** use it only where its benefit is measured, provide an accessible alternative, and keep the protected operation rate-limited on the server.

**Mechanism and example:** A CAPTCHA increases the cost of automated submissions but can be solved by humans or automated services and may exclude users with disabilities. It is useful as a conditional challenge after other signals, not as the only barrier to a costly operation. If a service uses it, test the accessible alternative, bypass attempts through the raw API, and whether a verified challenge can be replayed.

## Bot protection

Bot protection is the broader system of quotas, anomaly detection, reputation, and cost controls that limits automated misuse. Legitimate clients may share IPs or have unusual traffic patterns, so decisions need context and appeal paths. **Apply and check:** define abuse indicators, measure false positives, enforce server-side limits, and observe whether attackers can simply move to another endpoint or identity.

**Mechanism and example:** Abuse defenses work best as layers: per-identity quotas, endpoint cost limits, anomaly signals, and human review for consequential blocks. A signup endpoint, search API, and expensive conversion job may need different policies. Blocking all traffic from one IP can harm NAT users; trusting a claimed client IP is unsafe behind a proxy. Report both blocked abuse and legitimate-user false positives, then revise thresholds from observed data.

## Applied case: shared document access

Assume a service lets a user create a document and invite another user to view it. The owner and invited viewer both authenticate, but only the owner may edit or revoke access. The browser sends a session cookie; the server resolves it to an identity, loads the document, then evaluates a policy using the document owner and the invitation record. The database query is scoped to the caller's organization as an additional guard. A service worker generating a preview uses a separate identity with access only to its input and output objects.

| Request | Expected decision | Evidence to include in a project |
| --- | --- | --- |
| Owner reads or edits | Allowed | Session resolution and policy test. |
| Invited viewer reads | Allowed | Invitation and resource-level policy test. |
| Invited viewer edits | Denied | API test that also checks stored content is unchanged. |
| Uninvited user guesses the ID | Denied | Cross-account read and download tests. |
| Session expires or invitation is revoked | Denied | Revocation and expiry integration tests. |

The design report should show this sequence, the permission matrix, how the invitation is revoked, and the limits of any database RLS policy. It should distinguish authentication from authorization and explain how audit events record permission changes without copying document contents. The authorization principle follows [OWASP's guidance to validate permissions on every request](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

## Further reading

- [NIST Digital Identity Guidelines: authentication and session lifecycle](https://pages.nist.gov/800-63-4/sp800-63b.html).
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) and [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
- [OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html).
- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) and [MDN Set-Cookie reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie).
- [PostgreSQL row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) for the scope and bypass behavior of one RLS implementation.
