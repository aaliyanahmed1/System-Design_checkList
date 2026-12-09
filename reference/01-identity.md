# Identity, access, and account security

Identity answers *who is making the request*; access control answers *what that identity may do*. Trace both decisions on the server, including background work and data access. The definitions below synthesize the linked standards in plain language; the implementation checks are engineering guidance, not a claim that every application needs every mechanism.

## Authentication

Authentication is the process of establishing that a caller controls a claimed identity, usually by verifying a password, passkey, session, or token. It precedes permission checks but does not replace them: a signed-in customer may still be forbidden from another customer's record. **Apply and check:** identify the component that verifies credentials, test absent and expired credentials, and confirm the resulting identity cannot be supplied by an untrusted request field.

## Authorization

Authorization decides whether an identified caller may perform a particular action on a particular resource. It may depend on ownership, role, relationship, subscription, or resource state. Hiding a button is only a usability choice; the server must enforce the decision. **Apply and check:** request a record belonging to another account, then try read, update, and delete paths; verify that each is denied before any side effect.

## Principle of least privilege

Least privilege means granting only the capabilities needed for a specific task, for as long as needed. It applies to people, services, database accounts, cloud roles, and tokens. Broad access increases the damage from mistakes or credential theft. **Apply and check:** list each principal's permissions, remove unused grants, and prove a worker or API key cannot reach unrelated data or administration functions.

## Role-based access control (RBAC)

RBAC groups permissions into roles such as viewer, editor, and administrator. A role is useful when many users share the same job, but complex ownership rules may still require object-level policy. **Apply and check:** document the permission matrix, enforce it in a shared server-side policy, and test every role against both allowed and denied actions. Avoid assuming the role name itself proves access to a resource.

## Row-level security (RLS)

RLS is a database policy that restricts which rows a database principal may read or modify. It can provide a second boundary for tenant or user isolation, provided application connections carry trustworthy context and privileged bypass roles are controlled. **Apply and check:** execute real queries as each relevant role or tenant, including joins and writes, and verify that missing context yields no unintended access.

## Multi-tenancy

Multi-tenancy lets one service host data for separate customers or organizations. The core invariant is that one tenant cannot see or change another tenant's data, including through caches, jobs, search, exports, and object storage. **Apply and check:** bind tenant identity from the authenticated context, include it in data queries and cache keys, and run cross-tenant tests on every access path.

## API keys

An API key is a secret that identifies a calling application or integration. Unlike a user session, it often represents a service and may remain valid for a long time. **Apply and check:** issue keys with explicit scopes, show the full secret only on creation, store a verifier rather than plaintext where possible, support rotation and revocation, and test that a narrow key cannot call a broader endpoint.

## Password hashing

Password hashing stores a one-way verifier instead of a recoverable password. A slow, adaptive password-hashing algorithm makes large-scale guessing more expensive after a database leak; a fast general hash alone is unsuitable. **Apply and check:** use a maintained identity library, preserve algorithm and work-factor metadata, test verification and upgrade paths, and ensure passwords never appear in logs, analytics, or error reports.

## Salting

A salt is a unique value combined with each password before hashing. It prevents identical passwords from producing identical stored verifiers and defeats reuse of precomputed hash lists. Modern password-hashing libraries generate and store salts as part of their encoded output. **Apply and check:** use the library's salt handling; do not use one global salt or invent a custom scheme.

## Sessions

A session links later requests to an earlier authentication event, usually through a secret cookie or token. It needs an idle limit, an overall lifetime, and a way to end or revoke it when the risk warrants. **Apply and check:** test login, renewal, logout, expiry, password reset, and concurrent sessions; confirm a revoked session cannot keep using protected endpoints.

## JWTs

A JSON Web Token is a signed claims container, often used as a bearer token. Its signature proves integrity only when the verifier also checks the expected issuer, audience, algorithm, purpose, and time claims. A valid token is not automatically authorized for every resource. **Apply and check:** reject modified, expired, wrong-audience, and wrong-purpose tokens; plan revocation or short lifetimes where needed.

## OAuth 2.0

OAuth 2.0 allows a client to obtain delegated access to an API without receiving the user's password. It is an authorization framework; identity information is usually added through OpenID Connect. **Apply and check:** use authorization code with PKCE for browser or public clients, exact redirect URIs, state and transaction binding, narrow scopes, and secure token storage. Test consent denial and token revocation.

## Two-factor authentication (2FA)

2FA requires two distinct types of evidence, commonly something known and something possessed. It reduces the value of a stolen password, but phishing can still defeat some second factors. **Apply and check:** protect privileged actions with an appropriate factor, provide a secure recovery path, and test enrollment, loss, replacement, and removal. Prefer phishing-resistant authenticators when feasible.

## Passkeys

Passkeys are discoverable public-key credentials built on WebAuthn. The private key stays with the authenticator, and the credential is scoped to the relying party, which helps resist phishing. **Apply and check:** verify the challenge, origin, relying-party ID, signature, and user-presence or verification requirements; design account recovery so it does not become an easier bypass.

## Single sign-on (SSO)

SSO delegates sign-in to a central identity provider so users can access multiple applications. The application still owns its local authorization rules and must map external claims or groups carefully. **Apply and check:** validate issuer, audience, signatures, and provisioning or deprovisioning behavior; test a removed user and a changed group before relying on SSO for access control.

## Magic links

A magic link is a one-time URL delivered to an email address to complete sign-in or another sensitive action. Possession of the mailbox becomes the credential, so forwarding, leaked URLs, and automated email scanners matter. **Apply and check:** use short expiry, single use, action binding, safe redirect handling, and a confirmation step where link prefetching could consume or execute the action.

## Email verification

Email verification establishes that a user can receive mail at a claimed address; it does not prove legal identity or ongoing control forever. It is useful before sending sensitive data or enabling account recovery. **Apply and check:** issue a short-lived one-time token, bind it to the intended address and account, and invalidate it when the address changes.

## Password reset flows

A reset flow replaces a forgotten credential without revealing whether an account exists. The reset token is effectively a temporary credential and must be protected accordingly. **Apply and check:** use single-use, short-lived tokens, rate-limit requests, return generic public responses, invalidate old reset links, and decide whether existing sessions must be revoked after success.

## Token expiration and refresh

Access-token expiry limits the useful life of a stolen token; refresh mechanisms let legitimate clients obtain new access without repeated sign-in. A refresh token usually carries higher long-term risk. **Apply and check:** store it securely, rotate on use when appropriate, detect reuse, and revoke the related token family on suspected theft. Test clock skew and concurrent refresh requests.

## Cookie flags (`HttpOnly`, `Secure`, `SameSite`)

These cookie attributes restrict how a browser handles a cookie. `HttpOnly` blocks ordinary JavaScript access, `Secure` limits transmission to HTTPS, and `SameSite` limits cross-site sending; none of them replaces server-side authorization. **Apply and check:** inspect the actual `Set-Cookie` header in the deployed path, scope domain and path narrowly, and test login and CSRF behavior in supported browsers.

## Secret rotation

Rotation replaces a key or credential without interrupting authorized traffic. A safe rotation often needs an overlap period during which old and new values can be verified, followed by revocation of the old value. **Apply and check:** document owner, schedule, propagation, rollback, and affected clients; rehearse a rotation and confirm logs reveal only secret identifiers, never values.

## Secrets management

Secrets management covers creation, storage, distribution, access, auditing, and deletion of credentials. A secret manager or equivalent controlled service is preferable to source files and copied environment files. **Apply and check:** identify every secret's owner and consumer, restrict read permissions, scan source and build artifacts, and confirm error handling and diagnostics do not print values.

## Audit logs

An audit log records security-relevant actions such as permission changes, account recovery, and data export in a form suitable for later investigation. It differs from routine debug logging because integrity, actor identity, timestamps, and retention matter. **Apply and check:** record who did what to which resource and when, protect the log from ordinary users, and omit secret or sensitive payload content.

## Account lockout

Account lockout temporarily blocks access after suspicious failures. A permanent lockout based only on failed attempts can let an attacker deny service to a victim, so graduated throttling or risk checks are often safer. **Apply and check:** test repeated failures, legitimate recovery, and attack against a known username; ensure support can restore access with appropriate verification.

## Brute-force protection

Brute-force protection limits automated credential guesses and token enumeration. Controls can include per-account and per-source throttles, breached-password checks, and monitoring; IP-only rules are easy to evade and can punish shared networks. **Apply and check:** test distributed attempts, username spraying, and recovery endpoints, then verify alerts contain enough context without exposing credentials.

## CAPTCHA

CAPTCHA tries to distinguish automation from human use, usually as a friction step when abuse signals rise. It is neither an identity proof nor a substitute for quotas, and it can block users with accessibility needs. **Apply and check:** use it only where its benefit is measured, provide an accessible alternative, and keep the protected operation rate-limited on the server.

## Bot protection

Bot protection is the broader system of quotas, anomaly detection, reputation, and cost controls that limits automated misuse. Legitimate clients may share IPs or have unusual traffic patterns, so decisions need context and appeal paths. **Apply and check:** define abuse indicators, measure false positives, enforce server-side limits, and observe whether attackers can simply move to another endpoint or identity.

## Further reading

- [NIST Digital Identity Guidelines: authentication and session lifecycle](https://pages.nist.gov/800-63-4/sp800-63b.html).
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) and [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
- [OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html).
- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) and [MDN Set-Cookie reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie).
