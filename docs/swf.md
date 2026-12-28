# Software factory (SWF)

GitHub Agentic Workflows (GH-AW) review issues and implement features.
Humans decide when work starts and whether it ships.

## 1. Create an issue

Open an issue directly or use a [feature brief](features/) as the starting
point. Run the corresponding command from the repository root:

```sh
gh issue create --title "Movie discovery filters" --body-file docs/features/movie-discovery.md
gh issue create --title "Movie recommendations" --body-file docs/features/movie-recommendations.md
gh issue create --title "Six Degrees of Kevin Bacon" --body-file docs/features/six-degrees.md
```

After creation, the issue body is the source of truth. Editing a brief does
not update an existing issue.

## 2. Review the request

The intake agent reviews every new issue for a clear goal, scope, expected
behavior, and testable acceptance criteria. If anything needs clarification,
it posts one comment with questions and suggested answers, adds `needs-review`,
and assigns the issue to its author.

The author updates the issue body and removes `needs-review`. Removal does
not trigger another review or start implementation. Issues that pass intake
also wait for explicit authorization.

## 3. Authorize implementation

When ready, a maintainer adds `implement`. The worker starts only on that
label event, after intake has finished and `needs-review` is absent. If
blocked, it explains why in a comment; the maintainer must remove and reapply
`implement` to retry.

The worker implements the issue on a branch, updates tests and documentation,
and runs the build and tests. It opens a pull request against `main` with
the test results and `Closes #<issue-number>`. It never pushes to `main`.

## 4. Review and merge

A human reviews the PR. Requested changes or failed checks block merging.
GitHub auto-merges only after a human approves the latest changes and the
[build-and-test check](../.github/workflows/ci.yml) passes. Merging into
`main` closes the linked issue as completed. Closing an unmerged PR leaves
the issue open.

## Required setup

For each repository created from this template:

1. Configure `COPILOT_GITHUB_TOKEN` with `gh aw secrets set COPILOT_GITHUB_TOKEN`.
   Use a fine-grained token with Copilot Requests permission. Never commit it.
2. Create `needs-review` and `implement`. Allow Actions to create pull
   requests, enable squash merging and auto-merge, and protect `main` for
   everyone (including administrators). Require `build-and-test` from GitHub
   Actions, one approving review, and dismissal of stale approvals.
3. The worker opens PRs as `github-actions[bot]`. If GitHub displays
   **Approve workflows to run**, inspect the changes and authorize CI.
   This is separate from reviewing and approving the PR.

## Operating the factory

The [intake workflow](../.github/workflows/swf-intake.md) records completion
on its bot comment only after applying the review decision. If intake fails,
fix the cause and rerun the failed workflow before adding `implement`.
The [worker](../.github/workflows/swf-worker.md) checks the labeler's admin
or maintain role, review state, and existing factory PRs. Its changes are
limited to `src/`, `docs/`, and the two project READMEs. If a worker fails,
check its Actions log, resolve the blocker, and remove and reapply `implement`.

Edit the Markdown workflows, not their generated `.lock.yml` files. Rebuild
both with GH-AW v1.4.8 and commit the updated locks alongside the sources:

```sh
gh aw compile --action-mode action --action-tag 77d9990c6365a3aec005be071518ac236abafce5
```
