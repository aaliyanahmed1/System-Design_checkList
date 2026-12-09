---
name: system-design-check
description: Use the general engineering guide to plan or review system design, API and data changes, security controls, reliability, testing, and production readiness. Apply only the sections relevant to the current task; do not trigger solely because a guide term appears in ordinary code.
---

# System design check

Use [System Design and Software Engineering Guide](../../../System%20Design%20and%20SE%20Guide.md) as a reference while planning, implementing, or reviewing relevant engineering work. Its detailed-chapter index links to individual explanations for every checklist term. Read the definition, mechanism/example, applied case, and source links in the relevant chapter before relying on a quick-reference row. The material is a guide, not a required stack or a claim about any particular project.

## When to use

- The user requests an architecture, security, API, data, or production-readiness review.
- A change introduces a new external input, permission boundary, persistent state, third-party dependency, background job, or deployment behavior.
- The user asks for engineering standards, a checklist, or a test and verification plan.
- The user is preparing a technical paper or project report and needs to connect requirements, design decisions, implementation, and measured results.

For a narrow edit, read only the relevant guide sections and keep the response proportionate to the requested work.

## Procedure

1. **Define scope.** State the operation, users, data, dependencies, and environments affected. Identify assumptions and open questions without inventing system behavior.
2. **Select controls.** Open the relevant detailed chapters and read the term entries needed for the task. Mark controls applicable, not applicable with a reason, or not verified. Do not add technologies merely because they appear in the guide.
3. **Collect evidence.** Inspect the actual code, configuration, tests, and available operational behavior. A framework capability or a design document alone does not prove a control is active.
4. **Check normal and failure behavior.** Choose tests for valid input, boundaries, denied access, dependency failure, concurrency, and recovery according to the risk of the change.
5. **Implement or report.** For requested implementation, make the smallest scoped change and run the available checks. For a review, rank observed gaps by plausible impact and give a concrete verification step for each.
6. **Summarize accurately.** Separate verified facts, recommendations, and unknowns. State which checks ran, what passed, and what could not be checked. Link to the relevant term explanation when it helps a reader understand a recommendation. For a paper, use the guide's traceability and evaluation framework and cite the primary sources behind claims.

## Finding format

Use this concise record when a finding needs to be tracked:

| Field | Content |
| --- | --- |
| Control and scope | The operation or component affected. |
| Status | Verified, gap found, not verified, or not applicable. |
| Evidence | Exact file, configuration, test, or observed behavior. |
| Impact | The plausible failure and affected users or data. |
| Action | The smallest corrective step and a way to verify it. |

Keep project-specific findings in the requested review or change summary. Keep the guide and this skill general, and follow the user's scope and the project's own instructions when applying them.
