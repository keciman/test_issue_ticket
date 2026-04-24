# splunk-otel-flutter bug-template automation — test harness

This repo is a **throwaway sandbox** for validating the GitHub automation
that keeps `.github/ISSUE_TEMPLATE/bug.yml` in sync with the stable
release headings in the main SDK and session-replay CHANGELOGs.

It mirrors the directory structure the real automation expects. No SDK
code, no Flutter tooling — just what the workflow touches.

## Layout

```
.github/
  ISSUE_TEMPLATE/
    bug.yml                  # Issue form with the two version dropdowns
    config.yml               # Chooser config + contact_links
    enhancement.yml          # Feature-request template
  scripts/
    update-bug-template.sh   # Rewrites the dropdowns from the CHANGELOGs
  workflows/
    update-bug-template.yml  # Triggers the script and opens a PR

packages/
  splunk_otel_flutter/splunk_otel_flutter/CHANGELOG.md
  splunk_otel_flutter_session_replay/splunk_otel_flutter_session_replay/CHANGELOG.md
```

## One-time GitHub setup

1. Create a GitHub repo and push this folder to it.
2. Settings → Actions → General → Workflow permissions → tick **"Allow
   GitHub Actions to create and approve pull requests"**. Without this
   the workflow will fail with a 403 on the PR step.

## How to exercise the automation

The workflow triggers on:

- A push to `main` that touches either CHANGELOG.
- A manual **Run workflow** (`workflow_dispatch`) from the Actions tab.

### Scenario A — simulate a main-SDK release

```bash
# on main
printf '## 1.0.1\n\n* Simulated release.\n\n\n' \
  | cat - packages/splunk_otel_flutter/splunk_otel_flutter/CHANGELOG.md \
  > /tmp/CHANGELOG.new
mv /tmp/CHANGELOG.new packages/splunk_otel_flutter/splunk_otel_flutter/CHANGELOG.md

git add packages/splunk_otel_flutter/splunk_otel_flutter/CHANGELOG.md
git commit -m "chore: simulate 1.0.1 release"
git push origin main
```

Expected: the workflow runs, opens a PR titled
`chore(github): update bug template versions from CHANGELOG` that adds
exactly one line (`- 1.0.1`) under the `main-sdk-version` dropdown. The
`session-replay-version` dropdown is untouched.

### Scenario B — simulate a session-replay release

Same as A, but target the session-replay CHANGELOG:

```bash
printf '## 1.1.0\n\n* Simulated SR release.\n\n\n' \
  | cat - packages/splunk_otel_flutter_session_replay/splunk_otel_flutter_session_replay/CHANGELOG.md \
  > /tmp/CHANGELOG.new
mv /tmp/CHANGELOG.new packages/splunk_otel_flutter_session_replay/splunk_otel_flutter_session_replay/CHANGELOG.md

git add packages/splunk_otel_flutter_session_replay/splunk_otel_flutter_session_replay/CHANGELOG.md
git commit -m "chore: simulate SR 1.1.0 release"
git push origin main
```

Expected: PR adds one line under `session-replay-version` only.

### Scenario C — testing on a non-default branch

GitHub does not render issue templates from non-default branches, and
the workflow's `push` trigger is locked to `main`. To exercise the
automation on a feature branch before merging, temporarily add the
branch name to `.github/workflows/update-bug-template.yml`:

```yaml
on:
  push:
    branches: [main, my-test-branch]
    paths:
      - 'packages/splunk_otel_flutter/splunk_otel_flutter/CHANGELOG.md'
      - 'packages/splunk_otel_flutter_session_replay/splunk_otel_flutter_session_replay/CHANGELOG.md'
```

Revert before merging to `main`.

### Scenario D — dry-run locally

No network needed:

```bash
bash .github/scripts/update-bug-template.sh
```

Expected against pristine state: both targets report `version(s): 1.0.0`
and the script ends with `already up to date`.

## What to check in the opened PR

- The PR branch is `chore/update-bug-template-versions`.
- The diff touches only `.github/ISSUE_TEMPLATE/bug.yml`.
- Only the dropdown block for the package whose CHANGELOG changed is
  modified; the other dropdown is byte-identical.
- The `Other (please specify in "Additional Context")` option is still
  pinned last in every dropdown.
- The `Not using session replay` option is still pinned first in the
  session-replay dropdown.

## Structural-drift safety net

If anyone renames the `id:` of either version dropdown in `bug.yml`,
the script exits with a clear error, e.g.:

```
ERROR: dropdown id 'main-sdk-version' not found after rewrite; aborting
```

`bug.yml` is not overwritten in that case.

## Clean-up

This is a sandbox. When you're done, either delete the repo or reset
the CHANGELOGs back to their initial `## 1.0.0`-only state.
