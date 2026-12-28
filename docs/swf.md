# Software factory (SWF)

**Design, not installed automation.** The [template](../README.md) ships CI.
The proposed GitHub Agentic Workflows (GH-AW) review issues and implement
features. Humans decide when work starts and whether it ships.

The onboarding goal is **under one hour** from creating a repository to
merging the first tested, human-approved feature. Measure that full interval,
not just installation time.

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

**Latency target:** less than 60 seconds from issue creation to the first
actionable intake comment. Record the issue and comment timestamps, including
queue and startup time. Measure model execution and output processing separately
to identify delays. Keep threat detection and safe outputs enabled. Use only
the context and tools needed for review; benchmark before choosing a model.

## 3. Authorize implementation

When ready, a maintainer adds `implement`. The worker starts only on that
label event, after intake has finished and `needs-review` is absent. Read
the current issue body, not comments. Serialize authorization per issue and
check for an active worker or open PR linked to that issue before starting.
Use GitHub's closing issue references, not a generated branch prefix. If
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

## Alternative to evaluate: Assign to agent

Keep `implement` as the default. GitHub's **Assign to agent** starts a
separate Copilot cloud agent session, not the GH-AW worker. Do not use both
for one issue. A future handoff must enforce the same intake and maintainer
gates before assignment, prevent duplicate work across engines, and preserve
CI and human review. Direct UI assignment alone does not enforce those gates.

The person who initiates a Copilot task cannot supply its required approval.
Evaluate this option only with a second eligible human reviewer. See
[Copilot review rules](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output)
and [GH-AW assignment requirements](https://github.github.com/gh-aw/reference/copilot-cloud-agent/).

## Required setup

Create `needs-review` and `implement`, enable auto-merge, and protect `main`
with required CI, human approval, and dismissal of stale approvals. The
factory must open PRs under an identity distinct from the human reviewer
and must not be able to approve its own changes or bypass these rules.
See the [setup checklist](../README.md#prepare-the-factory) before activation.
