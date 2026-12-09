# Testing and security verification

Testing provides evidence about specific behavior under specific conditions. It cannot prove all possible behavior, so choose checks from the change's risk: inputs, permissions, concurrency, external dependencies, deployment, and recovery. Record what ran and what remains unverified.

## Automated testing

Automated testing runs repeatable checks without manual repetition. It gives fast feedback when tests are deterministic and assert observable behavior rather than implementation details. **Apply and check:** run the relevant suite in CI on the final commit, control external dependencies, and include normal, boundary, and failure cases for new logic.

**Mechanism and example:** A test runner executes assertions in a repeatable environment and returns a failure when observed behavior differs from expected behavior. Its value depends on the assertions, fixtures, and isolation, not simply the number of tests. A change to an authorization rule should test allowed and denied users, not only that the endpoint returns a status. Show how the suite runs in CI on the exact commit to be deployed and how failures block release.

## Unit tests

A unit test exercises a small piece of behavior with controlled inputs, usually without live network or storage. It is best for rules, transformations, and edge cases that should fail quickly and clearly. **Apply and check:** assert the result and important error behavior; avoid mocking the very logic under test or making the test a copy of the implementation.

**Mechanism and example:** A pricing function can be tested with ordinary values, zero, maximum supported values, and invalid currency without starting a server. Pure functions make such tests fast and deterministic. Over-mocking private calls can cause a test to pass even when the public result is wrong. Present input, expected output, and invariant for each case, then run the test repeatedly to show it does not depend on clock or network state.

## Integration tests

Integration tests verify that components work together across a real boundary, such as API to database or service to provider adapter. They catch schema, serialization, and transaction mistakes that unit tests can miss. **Apply and check:** use controlled dependencies, representative configuration, and failure responses; clean up test data and avoid depending on a live third-party service unless intentionally testing that contract.

**Mechanism and example:** An API handler may pass unit tests while failing to commit a database transaction or serialize a date correctly. An integration test exercises those real boundaries in a controlled environment. Use a test database with migrations, known data, and cleanup; replace only unavoidable external providers with contract-aware substitutes. Include a failure such as unique constraint violation or provider timeout and verify the stored state afterward.

## End-to-end tests

An end-to-end test follows a user journey through the deployed application and major dependencies. It proves the path works in that environment, not that every branch is correct. **Apply and check:** cover a few high-value journeys, including a permission or failure path, keep setup deterministic, and investigate flakiness rather than adding arbitrary waits.

**Mechanism and example:** A browser test can sign in, create a document, wait for processing, and download the result. This checks routing, UI, API, worker, and storage together, but can be slow and brittle. Keep a small set of critical journeys while unit and integration tests cover detailed branches. Use stable selectors and explicit state waits, not arbitrary sleeps, and capture screenshots or traces only as diagnostic evidence.

## Smoke tests

A smoke test is a small post-build or post-deploy check that confirms essential behavior is alive before deeper testing. It should be fast and safe to repeat. **Apply and check:** exercise readiness, a representative success path, and a deliberate error response; stop rollout if the expected result is missing.

**Mechanism and example:** Immediately after deployment, a smoke test might call readiness, authenticate a synthetic account, perform a harmless read, and verify a known error response. It should be quick enough to gate traffic or rollback. A `200` from `/health` alone may miss a broken database path. Define safe test data and expected outputs, run the exact same check before and after release, and alert when it fails.

## Regression testing

A regression test preserves a fix for a known defect. It should fail against the old behavior and pass with the correction, so a future change cannot silently reintroduce it. **Apply and check:** reproduce the smallest observable failure, add the assertion before or alongside the fix, and run it with the related suite.

**Mechanism and example:** If a bug allowed a user to download another tenant's file, the regression test should reproduce that cross-tenant request and fail on the old code. A test that only asserts the corrected helper's internal return value may miss another route. Keep the test even after the code is refactored, because it documents a security invariant. Show the old failure, new pass, and related paths reviewed for the same defect.

## Test-driven development (TDD)

TDD is a workflow of writing a failing behavior test, implementing enough to pass, and refining the design while tests stay green. It is useful when a clear contract helps shape code, but is not a substitute for integration or operational checks. **Apply and check:** make the first test express user-visible behavior, not a private method name.

**Mechanism and example:** The red-green-refactor loop begins with a failing test describing behavior, implements enough to satisfy it, then improves structure without changing outcome. It is useful when the desired contract can be stated before code, such as a validation rule. It can become counterproductive if tests are written around private method names and freeze a poor design. Show the initial failing case and how later edge tests refine the behavior.

## Code coverage

Coverage measures which lines or branches executed during tests. High coverage does not show whether assertions are meaningful or whether important failures were modeled. **Apply and check:** use coverage to find untested risk, especially permission and error branches; review test quality and avoid writing tests solely to raise a percentage.

**Mechanism and example:** A line can be executed without any assertion about its result, so 100% line coverage can coexist with serious defects. Branch coverage reveals more paths but still cannot judge test quality or missing requirements. Use coverage to find untested error and permission branches, then design meaningful assertions. Report coverage with the risk areas it does and does not address, rather than using a percentage as proof of correctness.

## Mocking

Mocking replaces a dependency with a controlled substitute so a test can focus on a boundary. Excessive mocks can make tests pass while real components disagree. **Apply and check:** mock clocks, network, or provider calls where needed, verify the actual contract in integration tests, and prefer asserting outcomes over exact internal call sequences.

**Mechanism and example:** Replacing an email provider with a fake lets a test assert that the application requests one message after a successful transaction without sending real mail. If the fake accepts an invalid payload that the real provider rejects, only an integration or contract test will find the mismatch. Mock time and network boundaries deliberately, keep fake behavior realistic, and avoid asserting every internal call in a way that makes harmless refactors fail.

## Test fixtures

Fixtures are known input data and setup used by tests. Good fixtures are small, authorized for use, deterministic, and easy to clean up. **Apply and check:** include typical and difficult examples, label the behavior each represents, avoid real customer data, and ensure parallel tests do not share mutable records unexpectedly.

**Mechanism and example:** A fixture might create two tenants, each with one document, so cross-tenant access tests have a clear expected result. Hidden shared fixtures can create order-dependent failures if one test mutates data needed by another. Make setup and teardown explicit, use authorized synthetic or licensed samples, and seed edge cases such as empty names or duplicate timestamps. Describe why each fixture represents a meaningful condition.

## Flaky tests

A flaky test sometimes passes and sometimes fails without a relevant code change. Common causes are timing, shared state, randomness, and external services. **Apply and check:** reproduce and isolate the source, control time and data, and track any temporary quarantine with an owner. Repeatedly rerunning until green is not evidence of correctness.

**Mechanism and example:** A UI test that sleeps two seconds before clicking may pass on a fast laptop and fail in CI when the network is slower. Waiting for a specific visible state is more robust. Other causes include time-zone assumptions, random data collisions, and parallel tests sharing a database. Reproduce with repeated runs, isolate the cause, and track a temporary quarantine; “retry until green” hides uncertainty and slows future debugging.

## Load tests

Load tests measure a running system under representative request rates and concurrency. They reveal queue growth, resource saturation, and tail latency that small functional tests miss. **Apply and check:** use safe limits and realistic data, include cold starts and failure behavior, and report throughput, p95/p99, error rate, and recovery after load stops.

**Mechanism and example:** A load test of 100 concurrent users should model their think time, request mix, input size, and retries, not simply fire 100 identical calls at once. Monitor p95/p99, errors, queues, database connections, and cost so the bottleneck is visible. Establish safe stop conditions and run in an approved environment. Compare the observed capacity with the expected peak and identify what happens beyond capacity.

## Security scanning

Security scanning automatically searches code, dependencies, images, and artifacts for known weaknesses or secrets. It produces findings that require triage; a clean scan cannot prove absence of vulnerabilities. **Apply and check:** run relevant scanners in CI, review reachability and severity, track fixes or time-limited exceptions, and confirm scans cover shipped artifacts.

**Mechanism and example:** Secret scanners inspect commits for credential patterns; dependency scanners compare versions with advisories; container scanners inspect packaged layers. Each has false positives and blind spots. A scanner may report a vulnerable test-only package not shipped to production or miss a business-logic authorization flaw. Keep the findings inventory, triage reachability and impact, fix or time-limit exceptions, and show that scans run on the artifact actually released.

## SAST

Static application security testing analyzes source or bytecode without exercising a deployed system. It can flag injection flows, unsafe deserialization, and dangerous APIs, depending on rules and language support. **Apply and check:** tune findings, examine whether untrusted data reaches a dangerous sink, and verify a fix with a focused test or review.

**Mechanism and example:** A static analyzer may trace untrusted request data into a shell execution call and flag possible command injection. It can miss dynamic language behavior or report a safe path as risky when it cannot see validation. Treat a finding as a hypothesis, inspect source-to-sink flow, and add a targeted test or code change. Present the rule, data path, triage result, and evidence that the issue is closed.

## DAST

Dynamic application security testing probes a running application for weaknesses such as injection, misconfiguration, or insecure headers. It observes exposed behavior but may miss code paths it cannot reach. **Apply and check:** run within an approved staging scope, provide safe test accounts, bound request volume, and follow up findings with reproduction and remediation tests.

**Mechanism and example:** A dynamic scanner sends crafted requests to a running staging service and observes response behavior. It can detect exposed headers or injection patterns on reachable paths, but cannot inspect hidden code or prove that a role is authorized for every object. Use accounts for several roles, restrict scan volume and destructive actions, and reproduce findings manually. Document scope, test environment, false positives, and remediation evidence.

## Penetration tests

A penetration test is a human-led, scoped attempt to exploit weaknesses and understand impact. It can combine code, configuration, and business logic that scanners miss. **Apply and check:** define authorization and rules of engagement, include relevant user roles and data boundaries, record evidence and severity rationale, fix findings, and retest the affected paths.

**Mechanism and example:** A human tester may combine a weak reset flow with an authorization bypass to demonstrate an actual account takeover, a chain automated tools miss. The test must be authorized and scoped to avoid harming users or providers. Provide test identities, acceptable hours, rate limits, evidence handling, and an emergency contact. A final report should include exploit steps, impact, root cause, fix, and retest result, distinguishing confirmed issues from conjecture.

## Applied case: test strategy for a new endpoint

Imagine an endpoint that creates an invitation for another user. The core rule is that only a workspace administrator can invite, the address must be valid, and a repeated request must not create duplicate active invitations. No single test layer covers the whole behavior:

| Layer | Question answered | Example evidence |
| --- | --- | --- |
| Unit | Does address and role validation behave at boundaries? | Valid, empty, malformed, and unsupported-role cases. |
| Integration | Do permission and uniqueness survive real database writes? | Cross-role and concurrent duplicate tests. |
| End-to-end | Can an administrator complete the flow and see the result? | Browser journey with safe synthetic accounts. |
| Security verification | Can an ordinary member bypass the UI or guess IDs? | Direct API denial with unchanged database state. |
| Post-deploy smoke | Is the critical path available after release? | Safe synthetic request and cleanup. |

The paper should state what each test proves and what it does not. A high coverage number cannot replace the concurrent uniqueness test. [OWASP ASVS](https://asvs.owasp.org/) provides a security-verification baseline, while the project's own acceptance criteria define the business behavior.

## Further reading

- [Python `unittest` documentation](https://docs.python.org/3/library/unittest.html) for test organization and assertions.
- [OWASP ASVS](https://asvs.owasp.org/) for verifiable application-security requirements.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) for scoped security test methods.
