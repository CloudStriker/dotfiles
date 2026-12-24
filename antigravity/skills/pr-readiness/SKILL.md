---
name: pr-readiness
description: Validate changes and pull requests through merge readiness using local gates, two-axis local code-review, clean PR publication with the pr skill, and GitHub CI/review checks via gh CLI.
---

# PR readiness

Match the requested milestone: **local validation**, **PR publication**, or **merge readiness**. For local work, skip remote GitHub steps. Do not commit, push, open, edit, or merge a PR unless the user asked for it. Reuse a completed `code-review` if the diff has not changed since it ran.

## Workflow

### 1. Scope and hygiene

1. Inspect `git status`, active branch, target base branch (`main` unless specified), and `git diff --merge-base <base>` (plus untracked files via `git ls-files --others --exclude-standard`).
2. Confirm the diff contains no secrets, tokens, credentials, debug leftovers, generated junk (`PR.md`, `__pycache__`), or unrelated edits. Stop and report if any are found.

### 2. Local gates

1. Run targeted checks for the touched files first, then the repository's required local checks (tests, lint, typecheck, build, or syntax checks).
2. Record the exact commands run, pass/fail results, anything skipped, and any residual risks. Never claim a check passed without running it on the current diff.

### 3. Local independent review

1. Run the `code-review` skill against `<base>` (`Correctness, Security & Standards` + `Spec`).
2. Fix confirmed issues, then re-run affected local checks and verify the updated diff.
3. Stop here if the requested milestone is **local validation**.

### 4. PR publication (when requested)

1. Commit cleanly on a feature/fix/chore branch (never force-push or amend published history unless asked).
2. Push to the remote and open or update the PR via `gh pr create` / `gh pr edit`.
3. Write the PR body using the `pr` and `humanizer` skills (`Summary`, `Intent`, `Evidence`, optional `Design Choices`, `Merge Danger`) with real execution or screenshot evidence.
4. Do not create a draft PR unless the user asked for a draft.
5. Stop here if the requested milestone is **PR publication**.

### 5. Merge readiness (remote gates via `gh`)

1. Inspect CI checks on the current PR head:
   ```bash
   gh pr checks <pr>
   ```
   If checks are still running, wait with `gh pr checks <pr> --watch` (bounded timeout) rather than polling in a loop.
2. Inspect PR state, mergeability, reviews, and comments:
   ```bash
   gh pr view <pr> --json state,isDraft,mergeStateStatus,reviewDecision,reviews,comments,statusCheckRollup
   ```
3. If reviews exist, check for unresolved review threads via `gh api graphql`. Address valid comments, re-run local checks, push fixes, and re-check CI.
4. If waiting for a new human review or state change, use `gh event listen --resource <pr-url> --event com.github.pull_request.review.submitted.v1,com.github.pull_request.state.changed.v1 --timeout 30m` instead of polling.

## Hard gates

A PR is **not** merge-ready if any of these hold:

- Required local checks fail or were not run after the last edit.
- Unresolved high/medium findings remain from `code-review` or GitHub reviewers.
- Any required CI check is failing or pending.
- The branch has merge conflicts (`mergeStateStatus` is `DIRTY` or `BEHIND` when up-to-date branch is required).
- Secrets, debug leftovers, or unrelated files are present in the branch diff.

## Final report

Return a short report covering:

- **Milestone:** local validation, PR publication, or merge readiness (ready / blocked).
- **Local checks:** exact commands and outcomes.
- **Review status:** `code-review` findings resolved + any GitHub review/thread status.
- **Remote status (if applicable):** PR URL, branch, CI checks, and `mergeStateStatus`.
- **Blockers / residual risks:** anything still open or unchecked.
