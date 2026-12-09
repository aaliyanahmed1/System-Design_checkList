# Deployment, scalability, and operations

Production readiness means a change can be deployed, observed, recovered, and maintained within the service's actual needs. These are design choices, not a maturity badge: a small application may need backups and clear ownership long before it needs Kubernetes or a public status page.

## Docker / containers

A container packages an application and its runtime dependencies into an image that can run consistently on supported hosts. It does not automatically make a build secure or reproducible. **Apply and check:** pin a supported base, lock dependencies, run with minimal privilege, exclude secrets and unnecessary files, define a health signal, and rebuild the image in CI.

## Containers vs. virtual machines

Containers share a host kernel and are usually lightweight deployment units; virtual machines include a guest operating system and stronger environment separation. The choice depends on isolation, hardware access, operations, and portability. **Apply and check:** list required control and security boundaries, then measure startup, cost, and maintenance for the intended platform rather than choosing by fashion.

## Docker Compose

Compose describes several containers and their networking for a repeatable local or small deployment environment. It is useful for developers to start application dependencies together. **Apply and check:** keep local configuration explicit, avoid embedding production secrets, and recognize that production orchestration needs such as failover, rolling rollout, and multi-host scheduling require separate design.

## Kubernetes

Kubernetes schedules and manages containers across a cluster, with primitives for deployment, networking, scaling, and health checks. It adds significant operational surface. **Apply and check:** adopt it only for a real orchestration need, set resource limits and probes, define secret and network policies, and rehearse rollout, rollback, and node failure.

## Horizontal scaling

Horizontal scaling adds more application instances to handle demand. It works best when requests can be served by any healthy instance and shared state lives elsewhere. **Apply and check:** test cross-instance sessions, quotas, cache invalidation, and background work; measure whether a database or provider limit becomes the next bottleneck.

## Vertical scaling

Vertical scaling gives an instance more CPU, memory, or accelerator capacity. It is often the simplest response to a measured resource bottleneck, but a larger instance still has failure and cost limits. **Apply and check:** profile the workload, compare throughput and tail latency at several sizes, and know the maximum practical host size.

## Autoscaling

Autoscaling adjusts capacity from demand signals such as queue age or utilization. A poor signal can scale too late, oscillate, or exceed budget. **Apply and check:** include startup time and maximum capacity, choose a metric tied to user demand, test a burst and a quiet period, and set a cost ceiling.

## Stateless services

A stateless service keeps no irreplaceable user state in its local process or disk between requests. This makes replacement and horizontal scaling easier, though caches and connections may still exist. **Apply and check:** restart or replace an instance during a user journey and verify durable data and job state remain available.

## Cloud regions and availability zones

A region is a geographic deployment area; availability zones provide separate failure domains within a region. Placement affects latency, data residency, and resilience. **Apply and check:** define user and data locations, then select the number of zones or regions required by an actual availability objective. Test failover rather than assuming a multi-zone label proves it.

## Vendor lock-in

Vendor lock-in is the cost or difficulty of moving away from a provider's APIs, data formats, and operational tooling. Some lock-in is a reasonable trade for speed or reliability. **Apply and check:** identify critical dependencies and exit requirements, document data export and interface boundaries, and avoid building generic abstraction layers without a plausible migration need.

## Infrastructure as code (IaC)

IaC expresses infrastructure configuration as reviewed, repeatable source files. It enables change history and environment comparison, but applying a plan can still delete resources. **Apply and check:** review diffs, restrict apply permissions, protect state and secrets, detect drift, and rehearse recovery from a mistaken change.

## Configuration management

Configuration controls environment-specific values such as endpoints, limits, and feature flags. Hidden defaults and copied files cause deployment drift. **Apply and check:** define a schema, validate required values at startup, keep secrets in controlled storage, and test invalid or missing configuration before release.

## Environment parity

Parity means development and staging approximate the production behavior that matters for a test: runtime, dependencies, proxies, storage, and configuration. Perfect identity is rarely practical. **Apply and check:** list important differences and test high-risk changes in an environment with representative settings and data shape.

## Staging environments

Staging is a non-production environment used to rehearse deployment and integrated behavior. It is useful only if it exercises the same important boundaries without exposing production customer data unnecessarily. **Apply and check:** test migrations, authentication, provider failures, rollback, and smoke checks; record known differences from production.

## CI/CD

Continuous integration builds and tests changes regularly; continuous delivery or deployment moves validated artifacts toward production. A pipeline provides repeatability, not correctness by itself. **Apply and check:** require the relevant tests, lint, type and security checks, identify the exact artifact deployed, protect release credentials, and fail clearly when a gate does not run.

## Feature flags

A feature flag separates deployment from exposure by turning behavior on for selected users or environments. Flags introduce branches and cleanup work. **Apply and check:** name an owner and expiry, test both states, keep security decisions server-side, and remove the flag when rollout or rollback risk ends.

## Rollbacks

A rollback restores a previous application or configuration after a bad release. It may not undo data migrations or external side effects. **Apply and check:** keep a known-good artifact, document the command and trigger, rehearse it in staging, and verify data compatibility before relying on it for recovery.

## Blue-green deployments

Blue-green deployment keeps two full environments and switches traffic after the new one is verified. It can shorten downtime but doubles some capacity and complicates shared schema state. **Apply and check:** test the switch and switch-back, session continuity, and database compatibility while both revisions may run.

## Canary releases

A canary sends a small share of traffic to a new revision before broad rollout. It reduces exposure only if the team can compare meaningful health signals and stop quickly. **Apply and check:** define success and rollback thresholds, include enough traffic for a useful signal, and watch user-facing errors and latency rather than only process health.

## Rolling deployments

A rolling deployment replaces instances gradually while maintaining service. Old and new versions coexist during the rollout, so API and schema compatibility matter. **Apply and check:** configure minimum healthy capacity, readiness checks, and drain time; test a partial rollout, failure, and recovery.

## Service-level objectives (SLOs)

An SLO is a target for a measured aspect of service behavior, such as successful requests or latency over a time window. It should reflect a user journey rather than only machine uptime. **Apply and check:** define the indicator, measurement source, target, and window; monitor error-budget consumption and use it to guide release and incident decisions.

## Service-level agreements (SLAs)

An SLA is a commitment to customers, often contractual, with defined measurement and remedies. It should be grounded in a monitored service capability and reviewed with legal and business owners. **Apply and check:** state exclusions, measurement method, reporting, and support response; do not promise a number the organization cannot observe or operate.

## Health checks

Health checks let a platform determine whether an instance is running and ready for traffic. Liveness asks whether restart may help; readiness asks whether the instance should receive work. **Apply and check:** keep checks cheap, avoid cascading restarts during dependency trouble, and test startup, dependency loss, overload, and shutdown.

## Graceful shutdown

Graceful shutdown stops new work, lets in-flight work finish or cancel within a deadline, and releases resources before exit. Abrupt termination can lose accepted jobs or leave partial effects. **Apply and check:** send the platform's termination signal during a real request and job, then verify acknowledgement, retries, connection closure, and deployment drain timing.

## Disaster recovery

Disaster recovery is the plan to restore service after major data loss or infrastructure failure. It combines backups, rebuild instructions, access, communication, and decision ownership. **Apply and check:** define acceptable data loss and recovery time, rehearse a restore in isolation, and record actual duration and missing dependencies.

## Incident response

Incident response coordinates detection, triage, containment, recovery, communication, and follow-up when service or security is affected. Clear roles shorten confusion under pressure. **Apply and check:** define severity and escalation, keep contact and runbooks current, preserve evidence, and rehearse a realistic failure without turning the exercise into an unsafe production change.

## On-call

On-call assigns people to respond to production alerts outside routine work. It needs authority, documentation, and sustainable alert volume, not just a phone number. **Apply and check:** page only for actionable impact, define backup escalation, measure noisy alerts, and provide access to dashboards and runbooks needed for response.

## Runbook

A runbook is a practical procedure for a known operational situation, such as rollback, provider outage, or restore. It should let a responder identify the problem and act safely without guessing. **Apply and check:** include preconditions, commands or UI paths, expected observations, stop conditions, and escalation; rehearse it after meaningful changes.

## Status page

A status page communicates externally visible service health and incidents. It is useful when customers depend on the service and need timely updates. **Apply and check:** define which components and incidents appear, who may publish, and how status is updated when monitoring is itself impaired; avoid claiming green when users are affected.

## Postmortems

A postmortem records timeline, impact, contributing factors, response, and follow-up after an incident. The goal is learning and system improvement rather than blame. **Apply and check:** base claims on logs and evidence, assign owners and due dates to corrective work, and revisit whether actions reduced the failure mode.

## Cost monitoring

Cost monitoring measures resource and provider spending in relation to traffic and user outcomes. Total monthly cost alone can hide an expensive endpoint or abusive workflow. **Apply and check:** attribute compute, storage, egress, and third-party usage per operation where possible, alert before budget thresholds, and test whether quotas protect costly paths.

## Further reading

- [Docker build best practices](https://docs.docker.com/build/building/best-practices/) for reproducible and lean images.
- [Kubernetes health probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) for liveness, readiness, and startup behavior.
- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) for user-centered reliability measurement.
