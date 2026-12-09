# Deployment, scalability, and operations

Production readiness means a change can be deployed, observed, recovered, and maintained within the service's actual needs. These are design choices, not a maturity badge: a small application may need backups and clear ownership long before it needs Kubernetes or a public status page.

## Docker / containers

A container packages an application and its runtime dependencies into an image that can run consistently on supported hosts. It does not automatically make a build secure or reproducible. **Apply and check:** pin a supported base, lock dependencies, run with minimal privilege, exclude secrets and unnecessary files, define a health signal, and rebuild the image in CI.

**Mechanism and example:** A Dockerfile builds layered filesystem content and metadata into an image, then the runtime starts a container from that image. A mutable `latest` base tag can silently change builds; pinning and scanning improve reproducibility. Run as a non-root user where possible, use a small build context and `.dockerignore`, and keep secrets out of image layers. Demonstrate rebuilding the same commit in CI and mapping the resulting image digest to the deployed revision.

## Containers vs. virtual machines

Containers share a host kernel and are usually lightweight deployment units; virtual machines include a guest operating system and stronger environment separation. The choice depends on isolation, hardware access, operations, and portability. **Apply and check:** list required control and security boundaries, then measure startup, cost, and maintenance for the intended platform rather than choosing by fashion.

**Mechanism and example:** A container isolates processes while sharing the host kernel; a VM runs its own guest operating system on virtualized hardware. Containers are often faster to start and easier to package, while VMs provide a different isolation and control boundary. The security outcome depends on configuration, not the label. Compare required kernel access, hardware dependencies, patching responsibility, scaling behavior, and cost for a concrete workload before selecting one.

## Docker Compose

Compose describes several containers and their networking for a repeatable local or small deployment environment. It is useful for developers to start application dependencies together. **Apply and check:** keep local configuration explicit, avoid embedding production secrets, and recognize that production orchestration needs such as failover, rolling rollout, and multi-host scheduling require separate design.

**Mechanism and example:** A Compose file can start an API, database, and cache with named networks and volumes so contributors reproduce a local environment. It does not by itself provide cross-host scheduling or managed failover. Health checks and startup dependencies should reflect actual readiness, not only process start. Include a documented first-run command, test on a clean machine, and ensure production secrets or customer data are not baked into local examples.

## Kubernetes

Kubernetes schedules and manages containers across a cluster, with primitives for deployment, networking, scaling, and health checks. It adds significant operational surface. **Apply and check:** adopt it only for a real orchestration need, set resource limits and probes, define secret and network policies, and rehearse rollout, rollback, and node failure.

**Mechanism and example:** Kubernetes reconciles desired state, replacing failed pods and rolling out new container images. Readiness controls traffic; liveness may restart a stuck process; startup probes protect slow initialization. Poor probe settings can create cascading restarts during a dependency outage. Describe deployment, service, ingress, resources, secrets, and autoscaling on one architecture diagram, then rehearse a failed rollout, node loss, and rollback with measured recovery time.

## Horizontal scaling

Horizontal scaling adds more application instances to handle demand. It works best when requests can be served by any healthy instance and shared state lives elsewhere. **Apply and check:** test cross-instance sessions, quotas, cache invalidation, and background work; measure whether a database or provider limit becomes the next bottleneck.

**Mechanism and example:** Doubling API replicas only doubles throughput while no shared bottleneck dominates. A single database, rate-limit store, or third-party quota can cap the whole service. Local sessions or files may also break when requests move between replicas. Build a bottleneck model, load test one versus several instances, and compare throughput, p95 latency, database connections, and cost. Explain the point where more replicas stop helping.

## Vertical scaling

Vertical scaling gives an instance more CPU, memory, or accelerator capacity. It is often the simplest response to a measured resource bottleneck, but a larger instance still has failure and cost limits. **Apply and check:** profile the workload, compare throughput and tail latency at several sizes, and know the maximum practical host size.

**Mechanism and example:** Moving from a small to a larger instance may improve CPU-bound throughput with no application redesign, but larger machines can have lower availability options or higher idle cost. Memory and CPU improvements do not fix a serial external dependency. Profile first, choose a resource dimension, and compare a fixed workload at several sizes. Report cost per successful operation and remaining headroom, not only raw instance specifications.

## Autoscaling

Autoscaling adjusts capacity from demand signals such as queue age or utilization. A poor signal can scale too late, oscillate, or exceed budget. **Apply and check:** include startup time and maximum capacity, choose a metric tied to user demand, test a burst and a quiet period, and set a cost ceiling.

**Mechanism and example:** CPU utilization can be a poor scaling signal for a worker waiting on an external API, while queue age may reflect user delay better. The controller needs time to detect demand and start capacity, so sudden bursts may still require buffering or pre-provisioning. Define minimum, maximum, cooldown, and budget limits; simulate a burst and a drop, then observe oscillation, cold starts, tail latency, and downstream saturation.

## Stateless services

A stateless service keeps no irreplaceable user state in its local process or disk between requests. This makes replacement and horizontal scaling easier, though caches and connections may still exist. **Apply and check:** restart or replace an instance during a user journey and verify durable data and job state remain available.

**Mechanism and example:** A stateless API stores durable sessions, jobs, and files in shared services, allowing any replica to handle the next request. In-memory caches remain possible but must be expendable. A common failure is accepting a job into local memory and returning success, then losing it on restart. Kill a replica during a user journey and prove accepted state survives and another replica can continue safely.

## Cloud regions and availability zones

A region is a geographic deployment area; availability zones provide separate failure domains within a region. Placement affects latency, data residency, and resilience. **Apply and check:** define user and data locations, then select the number of zones or regions required by an actual availability objective. Test failover rather than assuming a multi-zone label proves it.

**Mechanism and example:** Two zones within one region can tolerate some facility failures, but a region-wide outage still affects both. A second region adds replication, failover, data residency, and cost decisions. Place the primary based on user latency and legal constraints, then set a target recovery objective. Demonstrate zone failure handling and state which parts, such as a single-region database or provider, remain common failure points.

## Vendor lock-in

Vendor lock-in is the cost or difficulty of moving away from a provider's APIs, data formats, and operational tooling. Some lock-in is a reasonable trade for speed or reliability. **Apply and check:** identify critical dependencies and exit requirements, document data export and interface boundaries, and avoid building generic abstraction layers without a plausible migration need.

**Mechanism and example:** A managed database may save months of operations work while tying the system to provider APIs and backup formats. That trade can be rational. The important question is whether a future move is plausible and how much it would cost. Document proprietary services, data export formats, and replacement seams. Avoid building an abstraction over every provider feature if no realistic migration scenario exists, but keep critical data retrievable.

## Infrastructure as code (IaC)

IaC expresses infrastructure configuration as reviewed, repeatable source files. It enables change history and environment comparison, but applying a plan can still delete resources. **Apply and check:** review diffs, restrict apply permissions, protect state and secrets, detect drift, and rehearse recovery from a mistaken change.

**Mechanism and example:** A declarative file specifies a database and network rules; an IaC tool calculates changes from current state. The plan can include destructive replacement if an immutable property changes. Protect state files, review plans, constrain apply permissions, and detect manual drift. For a final project, show a sanitized plan for a safe change, explain its effect and rollback, and test environment creation from source rather than one-off console clicks.

## Configuration management

Configuration controls environment-specific values such as endpoints, limits, and feature flags. Hidden defaults and copied files cause deployment drift. **Apply and check:** define a schema, validate required values at startup, keep secrets in controlled storage, and test invalid or missing configuration before release.

**Mechanism and example:** A service may need database URL, allowed origins, timeout, and feature flags. If a missing timeout silently defaults to infinity, behavior differs across environments. Define types, bounds, and required values at startup; fail clearly on invalid configuration. Separate secret values from ordinary settings and record versioned names. Demonstrate a clean startup and an intentionally invalid configuration that refuses to serve traffic.

## Environment parity

Parity means development and staging approximate the production behavior that matters for a test: runtime, dependencies, proxies, storage, and configuration. Perfect identity is rarely practical. **Apply and check:** list important differences and test high-risk changes in an environment with representative settings and data shape.

**Mechanism and example:** Staging may run the same code as production but use a tiny database, no proxy, and fake provider, so it cannot reveal query or header failures. Perfect duplication is costly and may expose personal data. List differences that matter to a change, then use representative synthetic volume and identical runtime/proxy settings for those tests. A parity table should say what is matched, what is different, and the resulting verification limit.

## Staging environments

Staging is a non-production environment used to rehearse deployment and integrated behavior. It is useful only if it exercises the same important boundaries without exposing production customer data unnecessarily. **Apply and check:** test migrations, authentication, provider failures, rollback, and smoke checks; record known differences from production.

**Mechanism and example:** Staging should let a team rehearse a release without putting users at risk. It needs production-like authentication, migrations, queues, routing, and monitoring for the paths under test, but can use synthetic data and provider sandboxes. Long-lived staging may drift through manual fixes. Recreate it from declared configuration where possible, run rollout and rollback exercises, and record which production behavior remains untested.

## CI/CD

Continuous integration builds and tests changes regularly; continuous delivery or deployment moves validated artifacts toward production. A pipeline provides repeatability, not correctness by itself. **Apply and check:** require the relevant tests, lint, type and security checks, identify the exact artifact deployed, protect release credentials, and fail clearly when a gate does not run.

**Mechanism and example:** A pipeline checks a commit, builds one immutable artifact, then promotes that artifact through environments. Rebuilding separately for production can introduce different dependencies despite the same source commit. Protect deployment credentials, separate approval or policy gates where required, and fail if tests or scans do not run. Trace a deployed version back to commit, build logs, dependency lockfile, test result, and artifact digest.

## Feature flags

A feature flag separates deployment from exposure by turning behavior on for selected users or environments. Flags introduce branches and cleanup work. **Apply and check:** name an owner and expiry, test both states, keep security decisions server-side, and remove the flag when rollout or rollback risk ends.

**Mechanism and example:** A new checkout flow can be deployed to every server but enabled for only internal users before a wider rollout. This limits exposure, yet both code paths need testing and stale flags increase complexity. A flag should have owner, default, targeted audience, expiry, and emergency behavior. Do not rely on a client-side flag to enforce permission. Test enabled and disabled states during a partial deployment.

## Rollbacks

A rollback restores a previous application or configuration after a bad release. It may not undo data migrations or external side effects. **Apply and check:** keep a known-good artifact, document the command and trigger, rehearse it in staging, and verify data compatibility before relying on it for recovery.

**Mechanism and example:** Rolling back application code is straightforward only if data and API contracts remain compatible with the earlier version. A migration that drops a column or an external payment already sent cannot be undone by redeploying an image. Plan rollback before release: identify prior artifact, traffic switch, database state, and stop condition. Rehearse a failed deployment and measure how long restoration takes, including smoke tests afterward.

## Blue-green deployments

Blue-green deployment keeps two full environments and switches traffic after the new one is verified. It can shorten downtime but doubles some capacity and complicates shared schema state. **Apply and check:** test the switch and switch-back, session continuity, and database compatibility while both revisions may run.

**Mechanism and example:** Blue serves current traffic while green runs a new revision; after verification, routing switches to green. Fast switch-back is possible, but both environments may write to the same database during the transition. Session handling, cache versions, and schema compatibility need planning. Show the traffic and data diagram, run smoke checks against green before exposure, and test a switch back after a partial write or new schema use.

## Canary releases

A canary sends a small share of traffic to a new revision before broad rollout. It reduces exposure only if the team can compare meaningful health signals and stop quickly. **Apply and check:** define success and rollback thresholds, include enough traffic for a useful signal, and watch user-facing errors and latency rather than only process health.

**Mechanism and example:** A canary exposes perhaps a small percentage of requests to a new version, then compares errors and latency with the baseline. Small samples can hide rare defects; traffic mix may differ if users are not assigned consistently. Define decision thresholds and a minimum observation window before rollout, with an immediate stop condition for severe failures. Record version labels in telemetry so canary and baseline metrics can actually be separated.

## Rolling deployments

A rolling deployment replaces instances gradually while maintaining service. Old and new versions coexist during the rollout, so API and schema compatibility matter. **Apply and check:** configure minimum healthy capacity, readiness checks, and drain time; test a partial rollout, failure, and recovery.

**Mechanism and example:** A controller replaces old instances one group at a time, keeping enough ready instances to serve traffic. New and old code coexist, which makes compatible API and database changes essential. An overaggressive liveness probe or short termination grace can drop in-flight requests. Define minimum available capacity and drain time, then test a rollout that pauses midway and a failed new instance that must not receive traffic.

## Service-level objectives (SLOs)

An SLO is a target for a measured aspect of service behavior, such as successful requests or latency over a time window. It should reflect a user journey rather than only machine uptime. **Apply and check:** define the indicator, measurement source, target, and window; monitor error-budget consumption and use it to guide release and incident decisions.

**Mechanism and example:** An SLI might be the fraction of valid user requests completing within two seconds; an SLO might require that fraction to exceed a chosen target over 30 days. The error budget is the allowed shortfall. A machine uptime metric can look healthy while the user journey fails. State event eligibility, measurement source, window, and exclusions, then show how an incident or release consumes budget and affects decisions.

## Service-level agreements (SLAs)

An SLA is a commitment to customers, often contractual, with defined measurement and remedies. It should be grounded in a monitored service capability and reviewed with legal and business owners. **Apply and check:** state exclusions, measurement method, reporting, and support response; do not promise a number the organization cannot observe or operate.

**Mechanism and example:** An SLA can turn a service objective into a customer-facing commitment with definitions, reporting, and remedies. Ambiguous “99.9% uptime” language is hard to apply if the measured endpoint, maintenance exclusions, and time window are unspecified. Business and legal owners must approve promises. Compare the proposed SLA to historical SLI data and incident response capacity, and explain what happens if the target is missed.

## Health checks

Health checks let a platform determine whether an instance is running and ready for traffic. Liveness asks whether restart may help; readiness asks whether the instance should receive work. **Apply and check:** keep checks cheap, avoid cascading restarts during dependency trouble, and test startup, dependency loss, overload, and shutdown.

**Mechanism and example:** Liveness should identify a process that cannot make progress and may benefit from restart; readiness should withhold new traffic when the instance cannot serve it. If every instance restarts when a shared database is briefly unavailable, the recovery may worsen. Keep probes cheap and separate local health from dependency health. Simulate startup, dependency outage, overload, and shutdown to verify routing and restarts match intent.

## Graceful shutdown

Graceful shutdown stops new work, lets in-flight work finish or cancel within a deadline, and releases resources before exit. Abrupt termination can lose accepted jobs or leave partial effects. **Apply and check:** send the platform's termination signal during a real request and job, then verify acknowledgement, retries, connection closure, and deployment drain timing.

**Mechanism and example:** On termination, an API marks itself unready, stops taking new requests, completes or cancels current work within a deadline, and closes connections. A worker should acknowledge a message only after its durable effect is complete; interrupted work may be redelivered. Test an active upload or job during deployment and inspect whether the client receives a clear result, whether data is partial, and whether a replacement worker safely resumes.

## Disaster recovery

Disaster recovery is the plan to restore service after major data loss or infrastructure failure. It combines backups, rebuild instructions, access, communication, and decision ownership. **Apply and check:** define acceptable data loss and recovery time, rehearse a restore in isolation, and record actual duration and missing dependencies.

**Mechanism and example:** A region loss may require restoring database backups, object data, secrets, DNS, and provider configuration in a new location. A backup alone does not recreate these dependencies. Define RPO and RTO with stakeholders, map the recovery sequence and responsible people, and rehearse it. Report actual data age and elapsed restoration time, then update the plan if the exercise misses its target.

## Incident response

Incident response coordinates detection, triage, containment, recovery, communication, and follow-up when service or security is affected. Clear roles shorten confusion under pressure. **Apply and check:** define severity and escalation, keep contact and runbooks current, preserve evidence, and rehearse a realistic failure without turning the exercise into an unsafe production change.

**Mechanism and example:** A rise in payment failures should trigger detection, an incident owner, containment of new failures, diagnosis, customer communication, recovery, and follow-up. During a security incident, evidence preservation and access changes may take priority over quick restart. Use severity rules tied to user impact, not vague labels. Run a tabletop exercise and record who can make decisions, what data they need, and how updates are communicated.

## On-call

On-call assigns people to respond to production alerts outside routine work. It needs authority, documentation, and sustainable alert volume, not just a phone number. **Apply and check:** page only for actionable impact, define backup escalation, measure noisy alerts, and provide access to dashboards and runbooks needed for response.

**Mechanism and example:** On-call works when alerts route to a trained responder with access and a runbook. Paging for every warning creates fatigue, while no escalation leaves severe incidents unattended. Define primary and backup coverage only for services that warrant it, test contact routes, and measure actionable page volume. A project can document an escalation tree without pretending a student team operates a 24/7 production rotation.

## Runbook

A runbook is a practical procedure for a known operational situation, such as rollback, provider outage, or restore. It should let a responder identify the problem and act safely without guessing. **Apply and check:** include preconditions, commands or UI paths, expected observations, stop conditions, and escalation; rehearse it after meaningful changes.

**Mechanism and example:** A “queue stuck” runbook should first identify symptoms and safe checks, then explain how to pause intake, inspect dead letters, restart workers if justified, and verify recovery. Commands need expected output and stop conditions; otherwise a tired responder may cause more harm. Keep it versioned alongside the system, rehearse it with synthetic failure, and record which steps require elevated access or approval.

## Status page

A status page communicates externally visible service health and incidents. It is useful when customers depend on the service and need timely updates. **Apply and check:** define which components and incidents appear, who may publish, and how status is updated when monitoring is itself impaired; avoid claiming green when users are affected.

**Mechanism and example:** When users cannot submit orders, a status page should show affected function, start time, current mitigation, and next update rather than a generic “operational” badge. It should be reachable even if the main service is down. Define who publishes and how often, verify data from monitoring and incident command, and avoid exposing sensitive security details. Smaller internal systems may instead use a direct stakeholder channel.

## Postmortems

A postmortem records timeline, impact, contributing factors, response, and follow-up after an incident. The goal is learning and system improvement rather than blame. **Apply and check:** base claims on logs and evidence, assign owners and due dates to corrective work, and revisit whether actions reduced the failure mode.

**Mechanism and example:** A useful postmortem reconstructs the timeline from telemetry and decisions: trigger, detection, customer impact, mitigation, and recovery. It distinguishes proximate failure from systemic factors such as missing tests or unsafe deployment. Assign follow-up actions with owners and verification, not only “be more careful.” Review whether those actions would have prevented or shortened the incident, and avoid turning the document into individual blame.

## Cost monitoring

Cost monitoring measures resource and provider spending in relation to traffic and user outcomes. Total monthly cost alone can hide an expensive endpoint or abusive workflow. **Apply and check:** attribute compute, storage, egress, and third-party usage per operation where possible, alert before budget thresholds, and test whether quotas protect costly paths.

**Mechanism and example:** A feature may appear cheap at low usage but generate several provider calls and storage copies per user action. Track cost per successful operation and per tenant where appropriate, not just a monthly total. Quotas and alerts protect against runaway loops or abuse. Include compute, storage, network egress, and external APIs in a simple cost model, then compare estimates against observed usage and investigate differences.

## Applied case: releasing a schema change safely

Assume the application renames a customer field that old code still reads. A single deploy that drops the old column can fail while old replicas remain active or while a rollback is needed. An expand-migrate-contract release makes intermediate states explicit:

1. Add the new field without removing the old one; verify old code still runs.
2. Deploy code that can read both and writes the needed representation; monitor errors.
3. Backfill historical data in bounded batches; reconcile counts and exceptions.
4. Switch reads to the new field after all writers and clients are compatible.
5. Remove the old field only after the rollback window and supported versions no longer need it.

Include an artifact-to-commit trace, migration plan, compatibility matrix, SLO monitors, and a rollback decision point in the paper. Test a partial rollout and an intentionally failed new replica. A code rollback is not a substitute for restoring removed data. If using Kubernetes, distinguish [readiness from liveness](https://kubernetes.io/docs/concepts/workloads/pods/probes/) so a shared database issue does not trigger a fleet-wide restart.

## Further reading

- [Docker build best practices](https://docs.docker.com/build/building/best-practices/) for reproducible and lean images.
- [Kubernetes health probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) for liveness, readiness, and startup behavior.
- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) for user-centered reliability measurement.
