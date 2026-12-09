# Git, code quality, and release discipline

Good engineering workflow keeps changes understandable, reproducible, and reversible. Tools such as linters and hooks reduce routine mistakes, but reviewers still need to inspect behavior and risk. A rule belongs in the workflow only when it helps the team deliver correct changes.

## Git

Git is a version-control system that records snapshots of source history and supports collaboration through branches and merges. A commit is an auditable unit of change, not a backup of every local artifact. **Apply and check:** commit focused changes, inspect staged files before committing, protect shared branches, and keep secrets and generated bulk output out of history.

**Mechanism and example:** Git stores commits as snapshots with parent links, so a project can identify exactly which source revision introduced a behavior. The index stages a proposed commit separately from the working tree, making `git diff --cached` essential before publishing. Git history can be copied forever once pushed, so deleting a secret in a later commit does not erase exposure. Show a focused commit, its diff, and the build artifact associated with it.

## Branching strategy

A branching strategy defines where work starts, how it is reviewed, and how it reaches a release branch. Short-lived branches often reduce integration drift; long-lived release branches need explicit maintenance. **Apply and check:** document the path for fixes and releases, avoid overlapping ownership of the same change, and verify CI runs on the commit that will actually merge.

**Mechanism and example:** A short-lived feature branch can be reviewed and merged quickly, reducing conflict with the main line. A release branch may be justified for maintaining older customers, but needs a clear backport policy. Long-lived branches drift in dependencies and assumptions. Diagram how a normal feature, urgent fix, and release tag move through your repository, including which CI checks run and who can merge to protected branches.

## Pull requests

A pull request proposes a set of commits for review and integration. It is a place to explain behavior, evidence, risks, and rollout rather than simply asking someone to approve code. **Apply and check:** keep scope reviewable, include tests and migration or rollback notes, and ensure required reviewers and checks apply to the final diff.

**Mechanism and example:** A PR is a review unit: reviewers need the problem, proposed behavior, test evidence, migration, deployment risk, and rollback plan. A thousand-file formatting change mixed with a security fix makes the important logic hard to inspect. Keep scope focused and update the description as implementation changes. Demonstrate that approval applies to the final commit and that required checks rerun after substantive edits or conflict resolution.

## Code review

Code review examines whether a change meets its intended behavior safely and maintainably. It is most valuable when it challenges assumptions and failure paths, not only style. **Apply and check:** review inputs, authorization, data effects, concurrency, performance, tests, deployment, and documentation as applicable; resolve comments with evidence and inspect the final revision.

**Mechanism and example:** A reviewer should trace external input to data effects and error paths, not merely count style issues. For a new endpoint, they may ask who can call it, whether repeats are safe, which database constraints protect state, and how operators detect failure. Review is a collaborative test of reasoning; automation handles routine formatting. Include a review checklist linked to concrete risks and show one substantive issue found and corrected before merge.

## Commit messages

A commit message records the purpose of a change for future readers. A clear subject names the behavior changed, while a body can explain motivation and consequences when they are not obvious. **Apply and check:** compare the message to the actual diff, separate unrelated changes, and avoid claiming a test or outcome that was not verified.

**Mechanism and example:** “Fix API” gives little historical context, while “Reject duplicate payment submissions” identifies behavior. A body can explain why a design choice was made and mention migration or compatibility. The message should match the diff; claiming tests passed when they were not run is misleading. Keep commits coherent so `git bisect` and rollback can isolate causes. Show before-and-after message examples for a representative project change.

## Merge conflicts

A merge conflict occurs when Git cannot safely combine overlapping changes automatically. Resolving syntax is not enough: both branches may have changed the same behavior in compatible-looking ways. **Apply and check:** understand both intentions, inspect the merged file and diff, run affected tests, and search for conflict markers before completion.

**Mechanism and example:** Git marks overlapping edits, but a conflict can be semantic even when files merge cleanly: one branch renames a field while another adds a validator for the old name. Inspect both branch intentions and all call sites. After resolution, run impacted tests and review the combined diff for duplicated logic or missing cases. Show a small conflict example and explain why accepting one side wholesale would be incorrect.

## Rebasing

Rebasing replays commits onto another base, producing a new commit history. It can make a local branch easier to review but rewrites commit identities. **Apply and check:** rebase unpublished or coordinated work, inspect conflict resolutions and test again, and avoid rewriting shared history without agreement.

**Mechanism and example:** Rebasing replays local commits onto a newer base and creates new commit IDs. It can produce a clearer review sequence but is unsafe to do casually on a shared branch because collaborators may already depend on old IDs. During conflicts, each replayed commit may need resolution. State when to rebase versus merge in the team policy, and show how tests and diff inspection confirm the rewritten history remains correct.

## `.gitignore`

`.gitignore` prevents matching untracked files from being added by default. It does not remove secrets or generated files already tracked in Git. **Apply and check:** ignore local credentials, caches, build output, and large model or data artifacts as appropriate; inspect `git status` and tracked files before publishing.

**Mechanism and example:** Ignoring `.env` stops an untracked local file from appearing in ordinary `git add`, but it does nothing for an `.env` already committed or staged explicitly. Secrets must be removed from history or rotated if exposed, according to incident policy. Keep ignore patterns specific enough not to hide source files. Demonstrate `git check-ignore` for generated artifacts and `git ls-files` for tracked secrets or build output.

## Git tags and releases

A tag names a particular commit; a release can attach notes and distributable artifacts to that version. Tags make it possible to identify what was deployed or roll back to a known revision. **Apply and check:** tie release tags to immutable build artifacts, record migration and compatibility notes, and verify the deployed artifact corresponds to the tagged source.

**Mechanism and example:** A tag points to a commit, while a release can add notes and artifacts. If deployment rebuilds from moving dependencies, the same tag may produce a different binary, so record artifact digest and dependency lockfile. Protect release credentials and tags where appropriate. Show a trace from customer-visible version to deployed artifact, source commit, migration, and changelog, plus the artifact used for rollback.

## Semantic versioning

Semantic versioning uses major, minor, and patch numbers to communicate compatibility for a public interface. It is useful only when the project defines its API and follows the stated rules. **Apply and check:** classify behavior changes against that contract, document breaking changes, and test supported clients rather than assuming a version number guarantees compatibility.

**Mechanism and example:** Under SemVer, a breaking public contract change increments major, compatible feature increments minor, and compatible bug fix increments patch. The scheme depends on a clearly defined public API; internal code changes do not determine it. A patch that changes observable error semantics may still break clients. Explain the contract for your project, classify three example changes, and test supported clients rather than relying only on labels.

## Changelogs

A changelog summarizes meaningful changes for users or operators across releases. It should explain migration or action required, not duplicate every commit message. **Apply and check:** record features, fixes, compatibility changes, security notes where appropriate, and rollout or rollback requirements; keep entries tied to actual shipped versions.

**Mechanism and example:** A release note should tell users what changed, whether action is required, and which version contains the change. “Updated dependencies” may be relevant to operators but not necessarily customers; “export files now include timezone offsets” is actionable. Separate user-visible changes, migrations, and known issues. Compare the changelog with actual deployed behavior and tag, and correct entries that describe planned but unshipped features.

## Technical debt

Technical debt is a known design or implementation compromise whose future maintenance cost is understood. The label should not be a way to hide an unmeasured defect. **Apply and check:** record impact, owner, trigger for remediation, and accepted risk; revisit it when the relevant system area changes.

**Mechanism and example:** A synchronous provider call inside a request may be acceptable at low volume but create a future latency limit. Calling it debt is useful only if the impact, trigger, and remediation path are explicit. Some shortcuts are simply defects and should be fixed promptly. Record the tradeoff, expected cost, owner, and the condition that would justify work, such as p95 exceeding the SLO or provider timeout frequency rising.

## Reading documentation

Documentation describes intended behavior and supported usage for a version of a tool or API. Search results and old examples may be stale. **Apply and check:** read primary vendor or project docs for the exact version in use, compare against runtime behavior when ambiguity matters, and record assumptions in the change review.

**Mechanism and example:** A tutorial written for an earlier framework release may use a deprecated authentication API. Read the official documentation for the exact installed version, including migration notes and security caveats, then verify behavior in a small reproducible test. Search results are pointers, not authority. In a project report, cite the versioned primary source behind an implementation decision and distinguish documented behavior from behavior observed locally.

## Reading error messages

An error message is evidence about where an operation failed, though it may describe a symptom rather than the cause. Ignoring the exact message often leads to speculative fixes. **Apply and check:** preserve safe context, reproduce the failure, inspect the first meaningful cause in the chain, and verify the fix addresses that cause rather than silencing the error.

**Mechanism and example:** “Connection refused” means the client reached a host that did not accept the connection; changing JSON validation will not fix it. An error chain may contain a more precise underlying cause than the top-level message. Record the operation, environment, and safe context, form a testable hypothesis, then inspect the failing boundary. Avoid suppressing the message just to make tests green; replace it with a useful public error while preserving internal diagnostics.

## Code linting

A linter flags suspicious patterns and style inconsistencies without running the application. Rules can catch mistakes but also produce false positives. **Apply and check:** configure the linter for the language and codebase, run it in CI, use targeted suppressions with a reason, and review whether a warning represents a real risk.

**Mechanism and example:** A linter may flag an unused variable, unreachable branch, unsafe call, or style violation without running the program. Rules need configuration appropriate to the codebase and can be wrong in a specific context. Use a targeted suppression with a reason rather than globally disabling a useful check. Show CI output for a clean run and one example where a warning led to a real correction.

## Code formatting

A formatter applies consistent whitespace and layout rules automatically. It reduces review noise but should not be mixed into unrelated changes without reason. **Apply and check:** use one agreed formatter, pin its version, run it before merge, and inspect the diff so formatting does not obscure a behavior change.

**Mechanism and example:** A formatter rewrites layout deterministically, reducing arguments over whitespace and making behavior changes easier to see. Pin its version so local and CI output agree. Running it on the entire repository during a narrow fix can obscure the logical diff. Show the command in project instructions, run it on touched files, and verify the formatted result does not change runtime behavior.

## Static typing

Static typing describes expected data shapes for a checker before runtime. It can catch mismatched calls and missing cases but cannot prove business correctness or validate external input. **Apply and check:** type public boundaries and important domain values, run the checker in CI, and parse untrusted data into validated types at runtime.

**Mechanism and example:** Type annotations can distinguish `UserId` from arbitrary text or make a function's optional return explicit, allowing a checker to find missing handling before runtime. They do not validate JSON received over the network, because runtime data can violate annotations. Parse and validate at boundaries, then use types inside trusted code. Show a checker catching an invalid call and a runtime test catching malformed external input.

## Type safety

Type safety makes invalid combinations harder to represent or use. Constrained types, enums, and explicit state transitions can help, while unchecked casts or broad `any` values undermine the benefit. **Apply and check:** identify impossible states, encode them in models where practical, and test that deserialization rejects unsupported values.

**Mechanism and example:** An order state represented by any string permits impossible values such as `"nearly paid"`; an enum and transition function narrow what code can express. Yet a cast or `any` can bypass the guarantee, and the database may still contain bad historical data. Model invariants at boundaries and storage, then test invalid deserialization and forbidden transitions. Explain which guarantees are compile-time and which remain runtime checks.

## Pre-commit hooks

Pre-commit hooks run fast local checks before a commit, such as formatting or secret scans. Developers can bypass local hooks, so they are a convenience rather than the final gate. **Apply and check:** keep hooks quick and reproducible, run equivalent authoritative checks in CI, and verify a fresh clone can install and use them.

**Mechanism and example:** A hook can format changed files and scan for accidental secrets before a commit, giving fast feedback to a developer. Hooks can be bypassed or missing on another machine, so CI must enforce the important checks. Keep the hook quick to avoid encouraging bypass. Demonstrate installation from a clean clone, one intentional failure, and the same result from the authoritative CI gate.

## Configuration drift

Configuration drift is the difference between declared or expected settings and what an environment actually runs. It can make a tested artifact behave differently in production. **Apply and check:** version configuration schemas, compare deployed values without exposing secrets, detect manual changes, and test startup failure for invalid or missing required settings.

**Mechanism and example:** Staging may allow a single CORS origin while production accidentally allows `*` because someone changed a console setting. Source control then no longer describes the running system. IaC and startup schema validation reduce drift, but secrets and provider settings also need inventory. Compare declared and deployed settings without exposing secret values, detect manual overrides, and test that an unexpected difference triggers review before release.

## Applied case: reviewable security fix

Suppose a bug allows a user to request a record owned by another account. A strong change is a focused branch with a regression test that fails on the old behavior, a server-side authorization fix, and an integration test showing the forbidden request leaves data unchanged. The PR explains affected routes, why the boundary was missed, compatibility impact, test commands and results, and deployment or rollback notes. It does not reformat unrelated files.

Before merge, inspect the staged and final diff, run lint, types, tests, and secret scans applicable to the repository, and verify the reviewed commit is the one CI built. Tag the release artifact if the deployment process uses tags. The paper can include the defect reproduction and evidence trail without publishing sensitive customer records. [Pro Git's branch and merge documentation](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) explains the history mechanics; the quality gate is a team policy demonstrated by actual checks.

## Further reading

- [Pro Git: Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) and [Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing).
- [Python `unittest` documentation](https://docs.python.org/3/library/unittest.html) for repeatable verification in Python projects.
- [Docker build best practices](https://docs.docker.com/build/building/best-practices/) for release artifact construction.
