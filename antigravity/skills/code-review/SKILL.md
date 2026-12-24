---
name: code-review
description: "Review changes since a fixed point (commit, branch, tag, or merge-base) including uncommitted and untracked files along two parallel axes: Correctness, Security & Standards (bugs, security gaps, repo standards, and code smells) and Spec (faithfulness to the originating spec or user request). Use when reviewing a branch, a PR, work-in-progress changes, or asked to \"review since X\"."
---

Two-axis review of the changes since a fixed point:

- **Correctness, Security & Standards**: bugs, edge cases, security risks, repo coding standards, and code smells.
- **Spec**: faithfulness to the originating spec, issue, or agreed design.

Both axes run as **parallel sub-agents** with fresh context windows so one axis does not bias or mask the other, then this skill aggregates their findings side by side.

## Process

### 1. Capture the diff once

Resolve the fixed point (`main`, a commit SHA, branch name, or tag; default to `HEAD` when reviewing only uncommitted working-tree changes, or ask if unclear). Confirm `git rev-parse <fixed-point>` succeeds before spawning sub-agents.

Collect the exact change scope in the main session:

- Diff: `git diff --merge-base <fixed-point>` (or `git diff HEAD` for uncommitted-only review)
- Untracked files: `git ls-files --others --exclude-standard`
- Commits: `git log <fixed-point>..HEAD --oneline`

If the diff and untracked file list are both empty, stop and report that there are no changes to review.

Because read-only `reviewer` sub-agents may not have shell access, pass the captured diff (plus untracked file paths) directly into each sub-agent prompt. If the diff is very large, pass `git diff --stat`, the commit list, untracked paths, and the non-generated hunks, and tell the sub-agent to read full files with `read_file` as needed.

### 2. Identify the spec source

Look for the originating spec in this order:

1. An explicit path, issue, or spec passed by the user.
2. Agreed decisions from the current conversation (for example, a completed `grilling` session).
3. Planning docs in the repo (`SPEC.md`, `TASKS.md`, or files under `docs/` or `specs/` matching the branch or feature).
4. Issue references in commit messages.

If none exists, skip the Spec sub-agent and note `"no spec available"` under `## Spec`.

### 3. Identify the standards sources

Locate repo files that document how code should be written (such as `AGENTS.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, or active coding skills like `ponytail`).

On top of documented repo standards, the first axis carries this **smell baseline** (Fowler, _Refactoring_, ch. 3):

- **The repo overrides.** Where a documented standard endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Smells are labelled heuristics, never hard violations.

Match smells against the diff:

- **Mysterious Name**: name hides what the symbol holds or does -> rename it.
- **Duplicated Code**: same logic shape repeated across hunks or files -> extract and share.
- **Feature Envy**: method reaches into another object's data more than its own -> move it to that object.
- **Data Clumps**: same fields or params keep travelling together -> bundle into one type.
- **Primitive Obsession**: raw primitive or string stands in for a domain concept -> wrap in a small type.
- **Repeated Switches**: same `switch` or `if` cascade on one type recurs -> use a map or polymorphism.
- **Shotgun Surgery**: one logical change forces scattered edits across many files -> gather related logic.
- **Divergent Change**: one module changes for unrelated reasons -> split by reason to change.
- **Speculative Generality**: abstraction, params, or hooks added without a current caller -> delete until needed.
- **Message Chains**: long `a.b().c().d()` chains -> hide behind one method.
- **Middle Man**: wrapper that only forwards calls -> call the target directly.
- **Refused Bequest**: subclass ignores most of what it inherits -> use composition.

### 4. Spawn both sub-agents in parallel

Include these shared rules in both sub-agent prompts:

- **Evidence requirement:** Every finding must cite `file:line` within changed code (or an explicit omission), quote the relevant diff line(s) verbatim, and justify the issue. Bug findings must include a concrete failure trace ("when X, Y happens because Z"). Standards findings must cite the exact file and rule. Drop any finding that lacks concrete evidence.
- **False-positive exclusions:** Do not report pre-existing issues outside the diff, issues already caught by linters/typecheckers/compilers/CI, intentional behavior changes required by the spec, or pedantic nitpicks a senior engineer would skip.
- **Honesty:** If you agree with the approach and find no real issues, say so plainly. Do not invent problems. End with one line stating anything you could not verify.

**Axis 1 sub-agent prompt (`Correctness, Security & Standards`)** must include:

- The captured diff, commit list, and untracked file paths.
- The list of standards-source files from step 3, plus the **smell baseline** pasted in full.
- The brief: "Review the diff in priority order: (a) **Correctness & Security** bugs (logic errors, edge cases, missing error handling, concurrency/race bugs, secrets/permissions/injection risks) with a concrete failure trace for each; (b) **Documented-standard violations** citing the file and rule; (c) **Baseline smells** labelled as judgement calls. Apply the evidence requirement and false-positive exclusions."

**Axis 2 sub-agent prompt (`Spec`)** must include:

- The captured diff, commit list, and untracked file paths.
- The spec path or contents from step 2.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behavior in the diff that was not asked for (scope creep); (c) requirements that look implemented but are wrong. Quote the spec line and the relevant diff hunk for each finding. Apply the evidence requirement and false-positive exclusions."

### 5. Aggregate

Present both reports separately under `## Correctness, Security & Standards` and `## Spec`. Do **not** merge or rerank findings across the two axes.

End with a one-line summary: total findings per axis and the worst issue within each axis (if any).

## Why two axes

Code can follow every standard and have zero bugs while still implementing the wrong thing (Axis 1 pass, Axis 2 fail), or match the spec while introducing a security bug or violating repo conventions (Axis 2 pass, Axis 1 fail). Keeping the two reports separate prevents one axis from masking the other.
