# Git, code quality, and release discipline

Good engineering workflow keeps changes understandable, reproducible, and reversible. Tools such as linters and hooks reduce routine mistakes, but reviewers still need to inspect behavior and risk. A rule belongs in the workflow only when it helps the team deliver correct changes.

## Git

Git is a version-control system that records snapshots of source history and supports collaboration through branches and merges. A commit is an auditable unit of change, not a backup of every local artifact. **Apply and check:** commit focused changes, inspect staged files before committing, protect shared branches, and keep secrets and generated bulk output out of history.

## Branching strategy

A branching strategy defines where work starts, how it is reviewed, and how it reaches a release branch. Short-lived branches often reduce integration drift; long-lived release branches need explicit maintenance. **Apply and check:** document the path for fixes and releases, avoid overlapping ownership of the same change, and verify CI runs on the commit that will actually merge.

## Pull requests

A pull request proposes a set of commits for review and integration. It is a place to explain behavior, evidence, risks, and rollout rather than simply asking someone to approve code. **Apply and check:** keep scope reviewable, include tests and migration or rollback notes, and ensure required reviewers and checks apply to the final diff.

## Code review

Code review examines whether a change meets its intended behavior safely and maintainably. It is most valuable when it challenges assumptions and failure paths, not only style. **Apply and check:** review inputs, authorization, data effects, concurrency, performance, tests, deployment, and documentation as applicable; resolve comments with evidence and inspect the final revision.

## Commit messages

A commit message records the purpose of a change for future readers. A clear subject names the behavior changed, while a body can explain motivation and consequences when they are not obvious. **Apply and check:** compare the message to the actual diff, separate unrelated changes, and avoid claiming a test or outcome that was not verified.

## Merge conflicts

A merge conflict occurs when Git cannot safely combine overlapping changes automatically. Resolving syntax is not enough: both branches may have changed the same behavior in compatible-looking ways. **Apply and check:** understand both intentions, inspect the merged file and diff, run affected tests, and search for conflict markers before completion.

## Rebasing

Rebasing replays commits onto another base, producing a new commit history. It can make a local branch easier to review but rewrites commit identities. **Apply and check:** rebase unpublished or coordinated work, inspect conflict resolutions and test again, and avoid rewriting shared history without agreement.

## `.gitignore`

`.gitignore` prevents matching untracked files from being added by default. It does not remove secrets or generated files already tracked in Git. **Apply and check:** ignore local credentials, caches, build output, and large model or data artifacts as appropriate; inspect `git status` and tracked files before publishing.

## Git tags and releases

A tag names a particular commit; a release can attach notes and distributable artifacts to that version. Tags make it possible to identify what was deployed or roll back to a known revision. **Apply and check:** tie release tags to immutable build artifacts, record migration and compatibility notes, and verify the deployed artifact corresponds to the tagged source.

## Semantic versioning

Semantic versioning uses major, minor, and patch numbers to communicate compatibility for a public interface. It is useful only when the project defines its API and follows the stated rules. **Apply and check:** classify behavior changes against that contract, document breaking changes, and test supported clients rather than assuming a version number guarantees compatibility.

## Changelogs

A changelog summarizes meaningful changes for users or operators across releases. It should explain migration or action required, not duplicate every commit message. **Apply and check:** record features, fixes, compatibility changes, security notes where appropriate, and rollout or rollback requirements; keep entries tied to actual shipped versions.

## Technical debt

Technical debt is a known design or implementation compromise whose future maintenance cost is understood. The label should not be a way to hide an unmeasured defect. **Apply and check:** record impact, owner, trigger for remediation, and accepted risk; revisit it when the relevant system area changes.

## Reading documentation

Documentation describes intended behavior and supported usage for a version of a tool or API. Search results and old examples may be stale. **Apply and check:** read primary vendor or project docs for the exact version in use, compare against runtime behavior when ambiguity matters, and record assumptions in the change review.

## Reading error messages

An error message is evidence about where an operation failed, though it may describe a symptom rather than the cause. Ignoring the exact message often leads to speculative fixes. **Apply and check:** preserve safe context, reproduce the failure, inspect the first meaningful cause in the chain, and verify the fix addresses that cause rather than silencing the error.

## Code linting

A linter flags suspicious patterns and style inconsistencies without running the application. Rules can catch mistakes but also produce false positives. **Apply and check:** configure the linter for the language and codebase, run it in CI, use targeted suppressions with a reason, and review whether a warning represents a real risk.

## Code formatting

A formatter applies consistent whitespace and layout rules automatically. It reduces review noise but should not be mixed into unrelated changes without reason. **Apply and check:** use one agreed formatter, pin its version, run it before merge, and inspect the diff so formatting does not obscure a behavior change.

## Static typing

Static typing describes expected data shapes for a checker before runtime. It can catch mismatched calls and missing cases but cannot prove business correctness or validate external input. **Apply and check:** type public boundaries and important domain values, run the checker in CI, and parse untrusted data into validated types at runtime.

## Type safety

Type safety makes invalid combinations harder to represent or use. Constrained types, enums, and explicit state transitions can help, while unchecked casts or broad `any` values undermine the benefit. **Apply and check:** identify impossible states, encode them in models where practical, and test that deserialization rejects unsupported values.

## Pre-commit hooks

Pre-commit hooks run fast local checks before a commit, such as formatting or secret scans. Developers can bypass local hooks, so they are a convenience rather than the final gate. **Apply and check:** keep hooks quick and reproducible, run equivalent authoritative checks in CI, and verify a fresh clone can install and use them.

## Configuration drift

Configuration drift is the difference between declared or expected settings and what an environment actually runs. It can make a tested artifact behave differently in production. **Apply and check:** version configuration schemas, compare deployed values without exposing secrets, detect manual changes, and test startup failure for invalid or missing required settings.

## Further reading

- [Pro Git: Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) and [Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing).
- [Python `unittest` documentation](https://docs.python.org/3/library/unittest.html) for repeatable verification in Python projects.
- [Docker build best practices](https://docs.docker.com/build/building/best-practices/) for release artifact construction.
