# Movies software factory template

Start with a working Go movie catalog API, sample data, tests, and
[GitHub Actions CI](.github/workflows/ci.yml). Use the
[software factory design](docs/swf.md) to add AI-assisted issue review
and implementation, with a human deciding what starts and what ships.

**This revision contains the design, not the intake or worker workflows.**
Creating an issue or applying a label does not run an agent yet. The goal
for the completed template is a first reviewed, tested, merged feature in
under an hour.

## Start with CI

1. Choose **Use this template > Create a new repository** on GitHub. Use
   `main` as the default branch. Enable Issues and GitHub Actions.
2. Clone your copy and run the following from its root. Use the Go version
   in [go.mod](src/go.mod) or a compatible newer release, Make, and a C
   compiler for the race detector.

   ```sh
   make build test
   go -C src vet ./...
   go -C src run ./cmd/movies-api --movies-data-dir ./data
   ```

3. In another terminal, run `curl -fsS http://127.0.0.1:8080/readyz`.
   Expect `pass` after the catalog loads. Stop the server with Ctrl+C.
4. Verify **Build and test** under **Actions** after a push to `main`.
   It also runs on PRs targeting `main` and includes the
   [HTTP integration suite](src/webv/test.yaml). No cluster is needed.

## Prepare the factory

These are per-repository settings. They are not copied by **Use this
template**. You need repository admin access, a GitHub plan that supports
protected branches for your repository, and a Copilot account with agent
access. For CI alone, skip this section.

### 1. Create the labels

Install [GitHub CLI](https://cli.github.com/), authenticate with `gh auth login`,
and confirm you are in your own clone before creating labels:

```sh
gh repo view --json nameWithOwner
gh label create needs-review --color FBCA04 --description "Author clarification required"
gh label create implement --color 0E8A16 --description "Maintainer authorizes implementation"
```

### 2. Configure credentials

When installing the agent workflows, use [GH-AW](https://github.github.com/gh-aw/)
and enter tokens at the secure prompts, not in a file or issue. The prototype
used these two Actions secrets on a personal repository:

| Secret | Purpose and minimum intended scope |
| --- | --- |
| `COPILOT_GITHUB_TOKEN` | Fine-grained token with **Copilot Requests** permission for model access. |
| `GH_AW_CI_TRIGGER_TOKEN` | Separate fine-grained token with **Contents: Read and write** on this repository only, for triggering CI on bot PRs. |

```sh
gh extension install github/gh-aw  # if not already installed
gh aw secrets set COPILOT_GITHUB_TOKEN
gh aw secrets set GH_AW_CI_TRIGGER_TOKEN
gh secret list
```

### 3. Configure permissions and review

- **Settings > Actions > General > Workflow permissions:** keep the default
  token read-only. Enable **Allow GitHub Actions to create and approve pull
  requests** so the worker can open PRs. Do not give the agent an approval
  tool. Keep write access in the controlled safe-output jobs.
- **Settings > General > Pull Requests:** allow squash merging and auto-merge.
- **Settings > Branches:** protect `main`. Require a pull request, one
  approving review, dismissal of stale approvals on new commits, and the
  `build-and-test` status check from GitHub Actions. Select **Do not allow
  bypassing the above settings**. Run CI first if the check isn't listed.

Protection also applies to administrators. Before enabling it, make sure
another reviewer can approve any PR you author yourself. The planned worker
opens PRs as `github-actions[bot]` so you can review them.

### 4. Verify the handoff once workflows are installed

Check that **SWF intake** and **SWF worker** appear under **Actions** before
opening an issue. Use one [feature brief](docs/features/) at a time:

```sh
gh issue create --title "Movie discovery filters" --body-file docs/features/movie-discovery.md
```

Answer intake questions by editing the issue body. Remove `needs-review`,
then add `implement` when ready. Don't also click **Assign to agent**.
Review the resulting PR and its test results. If GitHub asks you to approve
workflow execution, inspect the diff first; that action is separate from
approving the PR. Confirm that passing CI alone cannot merge the PR and that
human approval leads to auto-merge and issue closure.

## Project references

- [API specification](docs/spec.md) and [implementation guide](IMPL-README.md)
- [Project skills](.agents/skills/) and [tracking artifacts](.agents/tracking/)
- [Original Movies experiment](EXPERIMENT-README.md) and [retrospective](RETRO.md)
- [MIT license](LICENSE)
