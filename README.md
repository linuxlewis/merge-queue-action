# 🚦 Merge Queue Action

A lightweight GitHub Actions merge queue for teams that don't have GitHub Enterprise. Add a label, walk away — your PRs merge themselves.

## The Problem

GitHub requires branches to be up-to-date with the base branch before merging. With multiple PRs, this creates a painful cycle:

1. Update branch → wait for CI → try to merge
2. Someone else merged first → branch is outdated again
3. Repeat until you lose the will to live

GitHub's native merge queue solves this, but it's **Enterprise Cloud only** for private repos.

## Quick Start

Add this workflow to your repo at `.github/workflows/merge_queue.yml`:

```yaml
name: Merge Queue

on:
  schedule:
    - cron: "*/5 * * * *"
  pull_request:
    types: [labeled]
  workflow_dispatch: {}

permissions:
  actions: write
  checks: read
  contents: read
  statuses: read

concurrency:
  group: merge-queue
  cancel-in-progress: false

jobs:
  merge-queue:
    if: >
      github.event_name != 'pull_request' ||
      github.event.label.name == 'queue'
    runs-on: ubuntu-latest
    steps:
      - name: Generate GitHub App token
        id: app-token
        uses: actions/create-github-app-token@v1
        with:
          app-id: ${{ secrets.MERGE_QUEUE_APP_ID }}
          private-key: ${{ secrets.MERGE_QUEUE_APP_PRIVATE_KEY }}
          permission-contents: write
          permission-pull-requests: write
          permission-checks: read

      - name: Run merge queue
        uses: linuxlewis/merge-queue-action@v1
        with:
          github-token: ${{ steps.app-token.outputs.token }}
          read-token: ${{ secrets.GITHUB_TOKEN }}
          rerun-token: ${{ secrets.GITHUB_TOKEN }}
```

That's it. Create a `queue` label on your repo, and start labeling PRs that should enter the queue.

The action now bootstraps `gh` and `jq` automatically on Linux runners when they are missing, so it works on GitHub-hosted Ubuntu and self-hosted Linux systems such as Amazon Linux without requiring distro-specific install steps.

By default it installs pinned versions of those tools, and you can override the versions through action inputs if you want to move faster than the defaults.

## Setup

### 1. Create a GitHub App

Using a GitHub App token ensures branch updates trigger CI and don't dismiss approvals.

1. Go to your org's **Settings → Developer settings → GitHub Apps → New GitHub App**
2. Fill in:
   - **Name:** `Merge Queue Bot`
   - **Homepage URL:** your repo URL
   - **Webhook:** uncheck "Active"
   - **Permissions:**
     - `Actions: Read & write` if using the GitHub App token for reruns, or `Actions: Read` if passing `${{ secrets.GITHUB_TOKEN }}` as `rerun-token`
     - `Contents: Read & write`
     - `Pull requests: Read & write`
     - `Checks: Read`
3. Create the app, note the **App ID**
4. Generate a **private key** (downloads a `.pem` file)
5. Install the app on your repository
6. Add repo secrets:
   - `MERGE_QUEUE_APP_ID` — the numeric App ID
   - `MERGE_QUEUE_APP_PRIVATE_KEY` — full contents of the `.pem` file

The action reads active branch rules to decide whether approval is required. If you still rely on legacy branch protection instead of rulesets and want the action to pre-detect review requirements, grant the app `Administration: Read`; otherwise GitHub still enforces those protections when the merge is attempted.

### 2. Create the label

Create a `queue` label on your repository (green `#2EA44F` recommended).

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `github-token` | *required* | GitHub token (use a GitHub App token) |
| `read-token` | `github-token` | Token for reading check runs and commit statuses. Use `${{ secrets.GITHUB_TOKEN }}` if your App token lacks `checks:read`. |
| `rerun-token` | `github-token` | Token for rerunning failed GitHub Actions jobs. Use `${{ secrets.GITHUB_TOKEN }}` with `actions: write` if your App token cannot rerun workflows. |
| `base-branch` | `master` | Base branch to merge into |
| `label` | `queue` | Label that marks PRs for the queue |
| `merge-method` | `squash` | Merge method: `squash`, `merge`, or `rebase` |
| `max-ci-reruns` | `3` | Maximum number of failed GitHub Actions job reruns per PR head commit before dequeuing. Set to `0` to disable reruns. |
| `gh-version` | `2.89.0` | `gh` version to install on Linux runners when missing |
| `jq-version` | `1.8.1` | `jq` version to install on Linux runners when missing |

### Example with custom options

```yaml
      - name: Run merge queue
        uses: linuxlewis/merge-queue-action@v1
        with:
          github-token: ${{ steps.app-token.outputs.token }}
          read-token: ${{ secrets.GITHUB_TOKEN }}
          rerun-token: ${{ secrets.GITHUB_TOKEN }}
          base-branch: main
          label: ready-to-merge
          merge-method: rebase
          max-ci-reruns: 3
```

### Example with tool version overrides

```yaml
      - name: Run merge queue
        uses: linuxlewis/merge-queue-action@v1
        with:
          github-token: ${{ steps.app-token.outputs.token }}
          gh-version: 2.89.0
          jq-version: 1.8.1
```

## How It Works

```
Developer adds "queue" label
         │
         ▼
┌─────────────────┐
│ Reviews needed? │──No──▶ Skip approval gate
└────────┬────────┘
         │Yes
         ▼
┌─────────────────┐
│  Reviews OK?    │──No──▶ Skip, retry next cycle
└────────┬────────┘
         │Yes
         ▼
┌─────────────────┐
│ Merge conflicts? │──Yes─▶ Dequeue + comment
└────────┬────────┘
         │No
         ▼
┌─────────────────┐
│ Behind base?     │──Yes─▶ Update branch, wait for CI
└────────┬────────┘
         │No
         ▼
┌─────────────────┐
│   CI passing?    │──No──▶ Rerun failed GitHub Actions jobs
└────────┬────────┘        or dequeue after retry budget
         │Yes
         ▼
    ✅ Merge!
```

To update a branch, the action first calls `PUT /repos/{owner}/{repo}/pulls/{pull_number}/update-branch` with the expected PR head SHA. GitHub rejects this call for stacked pull requests with HTTP 403 ("Updating a stacked PR's branch via this endpoint is not supported."). Only for that specific error, and only when the PR branch is in the same repository, the action falls back to [merging the base branch into the PR branch](https://docs.github.com/rest/branches/branches#merge-a-branch) (`POST /repos/{owner}/{repo}/merges` with base set to the PR branch and head set to the base branch). The action then ends the cycle and checks CI on the next run. Fork PRs are never updated through this fallback and must be updated manually.

The merges endpoint does not accept an expected head SHA, so the action re-reads the PR just before calling it and skips the update if the PR changed. A 409 merge conflict, a 403 permission error, or any other failure logs a warning and leaves the PR queued for the next cycle. Conflicts detected by GitHub at the start of a cycle remove the PR from the queue. If the base branch changed `.github/workflows/` files, the token may also need `Workflows: Read & write` (add `permission-workflows: write` if you down-scope the GitHub App token).

This fallback creates a merge commit and does not update other branches above the PR in the stack. GitHub requires a linear history to merge a stack; if GitHub reports that the stack is not linear, use **Rebase stack** on GitHub or run `gh stack rebase` and `gh stack push`.

Merges go through GitHub's [asynchronous merge REST API](https://docs.github.com/rest/pulls/pulls#merge-a-pull-request-asynchronously) (`PUT /repos/{owner}/{repo}/pulls/{pull_number}/merge-async` with `merge_action: direct_merge` and the PR head SHA), which GitHub recommends for programmatic merges and which supports stacked pull requests. The action polls the returned merge request until it is merged or fails, then deletes the head branch unless it comes from a fork. If the merge is rejected or still pending after about 60 seconds, the PR stays queued and is retried on the next cycle.

PRs are processed one at a time, oldest first (FIFO). This avoids the exact problem of multiple PRs racing to merge and invalidating each other.

Review approval is not hard-coded. The action inspects active GitHub branch rules for the target branch and only requires `reviewDecision: APPROVED` when those rules require approval, code owner review, last-push approval, or required reviewers. Rulesets with `required_approving_review_count: 0` are treated as approval-optional.

Failed GitHub Actions jobs are retried before a PR is dequeued. The retry budget is tracked by GitHub's workflow run state: each workflow run has a `run_attempt`, and the action only reruns failed jobs while that attempt count is within `max-ci-reruns`. Because workflow runs are looked up for the current PR head SHA, pushing a new commit or updating the branch to the latest base creates new CI runs and naturally resets the retry budget. Failed third-party commit statuses cannot be rerun by this action, so they still cause the PR to be dequeued.

If reruns fail with `Resource not accessible by integration`, the token used for reruns does not have effective `Actions: write` permission for that repository. The recommended setup is to pass `${{ secrets.GITHUB_TOKEN }}` as `rerun-token` and grant `actions: write` in the workflow permissions block. If you use the GitHub App token for reruns instead, confirm both the app's repository permissions and the repository installation have accepted the updated permissions. If you down-scope `actions/create-github-app-token`, include `permission-actions: write`.

## Runner Compatibility

The action is designed for Linux runners. If `gh` or `jq` are not already on `PATH`, it downloads official release binaries into the runner temp directory and adds them to `PATH` for subsequent steps. This avoids package-manager assumptions and works across common Linux distributions, including Amazon Linux. The default installed versions are pinned in the action inputs, and you can override them per workflow.

## Why Not GitHub's Native Merge Queue?

GitHub's built-in merge queue requires **Enterprise Cloud** for private repos (~$21/user/month). This action works on any plan, including Free and Team.

## Why Not Mergify/Kodiak/etc?

Those are great tools, but they're paid services for private repos. This is free, runs on your own GitHub Actions minutes, and you own the code.

## License

MIT
