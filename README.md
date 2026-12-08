# G-U-R-U/.github

Shared GitHub settings for the G-U-R-U organisation.

- `profile/README.md` is the public organisation profile.
- `.github/workflows/` holds reusable workflows that other repositories call.

This repository is public, so any repository in the organisation can call its workflows. Never put
secrets or internal details in it.

## Reusable workflows

| Workflow | What it does | Inputs |
| --- | --- | --- |
| `assign-owner.yml` | Assigns the owner to the issue or pull request. Skips runs Dependabot started. | `owner` (default `manouk-van-draanen`) |
| `dependabot-merge.yml` | Merges a Dependabot pull request for `uv.lock` after CI passed on it, if every update is a minor or patch release or a raised lower bound of `uv_build`. Majors, other updates with no stated type and every GitHub Actions update wait for the owner. | `min-jobs` (required) |
| `gitleaks.yml` | Scans the full Git history of the calling repository for secrets. | none |

None of the workflows needs a secret from the caller.

Notes:

- `assign-owner.yml` needs `issues: write` and `pull-requests: write`. The calling job must grant
  both, because a called workflow can't get more permissions than its caller.
- Dependabot can't assign its own PRs through a workflow. Set `assignees` in the calling
  repository's `dependabot.yml`.
- `dependabot-merge.yml` needs `actions: read`, `contents: write` and `pull-requests: write`. The
  caller runs on `workflow_run` of its CI workflow, because a CI run that Dependabot starts gets a
  read-only token. `min-jobs` is how many jobs that CI run has on a Dependabot pull request; a run
  with fewer, or with any job that didn't succeed, is left for the owner. Keep the `concurrency`
  block at the top of the caller, so it holds back whole runs. The workflow file's header lists
  every check.
- Pair it with a `cooldown` in the calling repository's `dependabot.yml`, so a version update
  waits until the release is a few days old. Repositories that only update GitHub Actions need
  the cooldown but not this workflow: Actions updates always wait for the owner.

## Calling a workflow

Pin each workflow by full commit SHA, with the release tag as a comment. Dependabot then updates
the pin when a new release comes out.

```yaml
# .github/workflows/triage.yml
name: Triage

on:
  issues:
    types: [opened, reopened]
  pull_request_target:
    types: [opened, reopened]

permissions: {}

jobs:
  assign-owner:
    permissions:
      issues: write
      pull-requests: write
    uses: G-U-R-U/.github/.github/workflows/assign-owner.yml@<sha> # v2.1.0
```

```yaml
# In the repository's CI workflow
jobs:
  gitleaks:
    permissions:
      contents: read
    uses: G-U-R-U/.github/.github/workflows/gitleaks.yml@<sha> # v2.1.0
```

```yaml
# .github/workflows/dependabot-merge.yml
name: Merge Dependabot update

on:
  workflow_run:
    workflows: [CI]
    types: [completed]

permissions: {}

# At the top of the caller, so it holds back whole runs: one merge at a time, and queue: max keeps
# every pending run instead of replacing it with a newer one.
concurrency:
  group: dependabot-merge
  cancel-in-progress: false
  queue: max

jobs:
  merge:
    permissions:
      actions: read
      contents: write
      pull-requests: write
    uses: G-U-R-U/.github/.github/workflows/dependabot-merge.yml@<sha> # v2.1.0
    with:
      min-jobs: 4 # jobs in a CI run on a Dependabot pull request
```

## Releases

Releases are tagged `vMAJOR.MINOR.PATCH`. A breaking change, such as removing or renaming an
input, bumps MAJOR.

v2.0.0 removed `add-to-project.yml`: the organisation no longer adds pull requests to a project
board automatically. Callers on v1.x that still call it must drop that job before moving to v2.0.0.

v2.1.0 added `dependabot-merge.yml`. `assign-owner.yml` and `gitleaks.yml` are unchanged.
