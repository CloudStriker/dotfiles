---
name: pr
description: "Use when writing a PR body."
metadata:
  credits:
    - mattpocock (https://github.com/mattpocock/skills)
    - Dex Horthy / show-me (https://github.com/humanlayer/humanlayer)
    - 0xEljh & roshansada (https://github.com/0xEljh/dotfiles)
---

Use this template for writing a PR body:

```markdown
## Summary

<diagram, diff-sketch, tree, or image>

## Intent

<1-3 sentences: what problem this solves and why now>

## Evidence

- **Before:** <screenshot/output/failing test run>
- **After:** <screenshot/output/passing test run>

## Design Choices

<optional: 2-3 critical decisions and trade-offs accepted>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

Skip preambles and keep prose concise. Use the repo's domain language (`GLOSSARY.md` if present).

### Summary

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid. For GitHub Mermaid blocks, omit color legends and express important distinctions in words rather than colors:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the reader needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to explain the change.

### Intent

State in 1 to 3 sentences what problem this PR solves and why the change is needed now. Keep the context inside the PR body rather than pointing at private notes or internal docs.

### Evidence

Answer one question: "why should we trust this code?"

- For visible UI changes, include screenshots (before and after under comparable conditions for existing UI, or the rendered result for new UI; use a short clip when timing or interaction matters).
- For non-UI changes, include concrete before/after execution evidence (test output, CLI runs, benchmarks, or verified failure modes eliminated).
- Do not spam. All tests passing is expected, and reviewers do not care about raw test counts or how you worked through drafts. Do not cite internal notes reviewers cannot access.
- Focus on the 2 to 3 strongest pieces of evidence, described qualitatively for what they prove, in at most 12 sentences.

### Design Choices

Include this section when the PR makes non-obvious trade-offs; omit it for trivial changes. Cover only the 2 to 3 critical decisions with enough context in the PR body for a reviewer to evaluate them, and name the trade-offs accepted.

### Merge Danger

State whether merging is a one-way or two-way door (cheap to roll back vs destructive or hard to reverse).

Name the blast radius in one word, followed by a brief note on what could break or shift after merge (layout shift, downstream consumers, broken symlinks, host behavior).

---

## Be creative; enable understanding

This template is the floor, not the ceiling. Deviate with intent when another view makes the diff clearer for a busy reviewer: a small state diagram, a table of input-to-output pairs, a commit timeline, a per-file confidence note, or a single callout with details collapsed.
