# Testing and security verification

Testing provides evidence about specific behavior under specific conditions. It cannot prove all possible behavior, so choose checks from the change's risk: inputs, permissions, concurrency, external dependencies, deployment, and recovery. Record what ran and what remains unverified.

## Automated testing

Automated testing runs repeatable checks without manual repetition. It gives fast feedback when tests are deterministic and assert observable behavior rather than implementation details. **Apply and check:** run the relevant suite in CI on the final commit, control external dependencies, and include normal, boundary, and failure cases for new logic.

## Unit tests

A unit test exercises a small piece of behavior with controlled inputs, usually without live network or storage. It is best for rules, transformations, and edge cases that should fail quickly and clearly. **Apply and check:** assert the result and important error behavior; avoid mocking the very logic under test or making the test a copy of the implementation.

## Integration tests

Integration tests verify that components work together across a real boundary, such as API to database or service to provider adapter. They catch schema, serialization, and transaction mistakes that unit tests can miss. **Apply and check:** use controlled dependencies, representative configuration, and failure responses; clean up test data and avoid depending on a live third-party service unless intentionally testing that contract.

## End-to-end tests

An end-to-end test follows a user journey through the deployed application and major dependencies. It proves the path works in that environment, not that every branch is correct. **Apply and check:** cover a few high-value journeys, including a permission or failure path, keep setup deterministic, and investigate flakiness rather than adding arbitrary waits.

## Smoke tests

A smoke test is a small post-build or post-deploy check that confirms essential behavior is alive before deeper testing. It should be fast and safe to repeat. **Apply and check:** exercise readiness, a representative success path, and a deliberate error response; stop rollout if the expected result is missing.

## Regression testing

A regression test preserves a fix for a known defect. It should fail against the old behavior and pass with the correction, so a future change cannot silently reintroduce it. **Apply and check:** reproduce the smallest observable failure, add the assertion before or alongside the fix, and run it with the related suite.

## Test-driven development (TDD)

TDD is a workflow of writing a failing behavior test, implementing enough to pass, and refining the design while tests stay green. It is useful when a clear contract helps shape code, but is not a substitute for integration or operational checks. **Apply and check:** make the first test express user-visible behavior, not a private method name.

## Code coverage

Coverage measures which lines or branches executed during tests. High coverage does not show whether assertions are meaningful or whether important failures were modeled. **Apply and check:** use coverage to find untested risk, especially permission and error branches; review test quality and avoid writing tests solely to raise a percentage.

## Mocking

Mocking replaces a dependency with a controlled substitute so a test can focus on a boundary. Excessive mocks can make tests pass while real components disagree. **Apply and check:** mock clocks, network, or provider calls where needed, verify the actual contract in integration tests, and prefer asserting outcomes over exact internal call sequences.

## Test fixtures

Fixtures are known input data and setup used by tests. Good fixtures are small, authorized for use, deterministic, and easy to clean up. **Apply and check:** include typical and difficult examples, label the behavior each represents, avoid real customer data, and ensure parallel tests do not share mutable records unexpectedly.

## Flaky tests

A flaky test sometimes passes and sometimes fails without a relevant code change. Common causes are timing, shared state, randomness, and external services. **Apply and check:** reproduce and isolate the source, control time and data, and track any temporary quarantine with an owner. Repeatedly rerunning until green is not evidence of correctness.

## Load tests

Load tests measure a running system under representative request rates and concurrency. They reveal queue growth, resource saturation, and tail latency that small functional tests miss. **Apply and check:** use safe limits and realistic data, include cold starts and failure behavior, and report throughput, p95/p99, error rate, and recovery after load stops.

## Security scanning

Security scanning automatically searches code, dependencies, images, and artifacts for known weaknesses or secrets. It produces findings that require triage; a clean scan cannot prove absence of vulnerabilities. **Apply and check:** run relevant scanners in CI, review reachability and severity, track fixes or time-limited exceptions, and confirm scans cover shipped artifacts.

## SAST

Static application security testing analyzes source or bytecode without exercising a deployed system. It can flag injection flows, unsafe deserialization, and dangerous APIs, depending on rules and language support. **Apply and check:** tune findings, examine whether untrusted data reaches a dangerous sink, and verify a fix with a focused test or review.

## DAST

Dynamic application security testing probes a running application for weaknesses such as injection, misconfiguration, or insecure headers. It observes exposed behavior but may miss code paths it cannot reach. **Apply and check:** run within an approved staging scope, provide safe test accounts, bound request volume, and follow up findings with reproduction and remediation tests.

## Penetration tests

A penetration test is a human-led, scoped attempt to exploit weaknesses and understand impact. It can combine code, configuration, and business logic that scanners miss. **Apply and check:** define authorization and rules of engagement, include relevant user roles and data boundaries, record evidence and severity rationale, fix findings, and retest the affected paths.

## Further reading

- [Python `unittest` documentation](https://docs.python.org/3/library/unittest.html) for test organization and assertions.
- [OWASP ASVS](https://asvs.owasp.org/) for verifiable application-security requirements.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) for scoped security test methods.
