---
name: coding-job
description: Use when starting a new coding job, feature, or task from scratch and you want it taken all the way through to a PR. Triggers on "start a coding job", "build this feature end to end", "do the full workflow", "take this from spec to PR".
---

# Coding Job Workflow

## Overview

End-to-end orchestrator for a coding job. It chains your existing skills into one disciplined cycle:

**Setup → Spec → Design → Develop → Review → (loop until done) → Verify → Sync spec → PR → (archive)**

This skill's job is to run the phases **in order**, enforce the **loop** until the spec is fully implemented and tests pass, and not skip phases.

## When to Use

- Starting a brand-new feature, change, or coding task you want done properly end to end
- You want spec files written before coding, and the spec synced + a PR opened after

**When NOT to use:** tiny one-line fixes, pure investigation/debugging (use `superpowers:systematic-debugging`), or work where no spec is wanted.

## The Workflow

Create a TodoWrite list with one todo per phase below, then work them in order.

**Resuming an existing job?** If an OpenSpec change already exists for this work, skip Phase 1. Read its `tasks.md`, then jump into Phase 3 using `openspec-apply-change` to continue from the next unchecked task.

### Phase 0 — Setup
Establish an isolated workspace before writing any code.
- If you are on `main`/`master` (or a shared branch), create a feature branch now — do **not** develop on the default branch.
- For larger or parallel work, prefer an isolated worktree: `superpowers:using-git-worktrees`.
- Quick pre-flight: confirm the tools this skill calls are available (OpenSpec, `frontend-design`, gstack `/review` + QA skill, `/create-pr`).

### Phase 1 — Spec
Write the spec/change artifacts with OpenSpec.
- Run `/openspec-propose` (or `Skill: openspec-propose`) to create the change with design, specs, and `tasks.md`.
- The generated `tasks.md` is the **source of truth** for "is everything done" in the loop below.

### Phase 2 — Design
Design the UI from the Phase 1 spec, before implementation.
- Run `frontend-design:frontend-design` to produce the interface design from the spec's requirements (layouts, components, states, visual direction).
- **Platform note:** `frontend-design` is web/React-oriented. For a native/iOS app, use it for visual direction and mockups, and plan to validate the built UI with `/ios-design-review` during Review (Phase 4).
- Output of this phase (designs/mockups/design notes) becomes a direct input to development.

### Phase 3 — Develop
Implement with test-driven development, driven by **both** the Phase 1 spec and the Phase 2 designs.
- Use `superpowers:test-driven-development`: write the test first from the spec's acceptance criteria, then implement to match the spec and the agreed design.
- For multi-task changes, execute task-by-task with `superpowers:subagent-driven-development`.
- Implement the **next unchecked tasks** from the OpenSpec `tasks.md`; the UI should match the Phase 2 designs.
- **Commit as you go:** make a focused commit each time a task (or small group) lands and its tests pass. Don't leave a pile of uncommitted work for the PR phase — `/create-pr` ships commits, not a dirty tree.

### Phase 4 — Review
Two reviews, in this order. The QA tool is **platform-dependent** — pick the right one:

1. **Engineer review** — `/review` (gstack pre-landing code review). For language-specific depth you may also run the matching reviewer (e.g. `ecc:swift-reviewer`, `ecc:typescript-reviewer`).
2. **QA review** — choose by platform:
   - **iOS / Swift app** → `/ios-qa` (live-device QA), plus `/ios-design-review` to confirm the build matches the Phase 2 design.
   - **Web app** → `/qa` (systematic QA testing; fixes bugs it finds).
   - **Other (CLI, library, backend)** → run the project's own test/QA suite.

Address every CRITICAL/HIGH finding before moving on. Treat fixes as more development — re-commit them, and they feed the loop.

### Phase 5 — Loop until done
This is the step most likely to be cut short. Do not stop early.

```dot
digraph loop {
    "Review done" [shape=box];
    "tasks.md all checked\nAND no open CRITICAL/HIGH\nAND tests green?" [shape=diamond];
    "Back to Phase 3:\nimplement remaining tasks / fixes\n(re-review after)" [shape=box];
    "Proceed to Phase 6" [shape=box];

    "Review done" -> "tasks.md all checked\nAND no open CRITICAL/HIGH\nAND tests green?";
    "tasks.md all checked\nAND no open CRITICAL/HIGH\nAND tests green?" -> "Back to Phase 3:\nimplement remaining tasks / fixes\n(re-review after)" [label="no"];
    "tasks.md all checked\nAND no open CRITICAL/HIGH\nAND tests green?" -> "Proceed to Phase 6" [label="yes"];
}
```

"Done" means **all three**: every item in the OpenSpec `tasks.md` is checked off, no unresolved CRITICAL/HIGH review findings remain, and the verification gate (Phase 6a) is green. If any is false, return to Phase 3. After fixing, **re-run the relevant review** — don't assume a fix is clean.

**The loop is a gate, not a suggestion.** Under deadline or manager pressure you will be tempted to jump ahead with work outstanding. Do not. Specifically:

- A **draft / do-not-merge PR** does **not** satisfy the loop. Opening one early is still skipping the remaining phases — the same shortcut wearing a different label.
- "We'll mop up the rest next week" is a decision for the human to make explicitly, not a default you take. Surface the real state (which tasks are unchecked, which findings are open) and let them choose.
- Only the user/owner — never a hurried "looks basically done" — can authorize shipping with the gate unmet. If they do, ship honestly: see the spec-sync integrity rule in Phase 6.
- **Loop not converging?** If two or more review/fix cycles keep surfacing new CRITICAL/HIGH findings, stop and escalate to the human with a summary — don't grind indefinitely. It usually signals a design problem (revisit Phase 2 / the spec).

| Rationalization | Reality |
|-----------------|---------|
| "It's basically done, just open the PR" | Unchecked tasks or a HIGH finding = not done. The gate is literal. |
| "I'll open a draft PR and finish later" | Draft PR with outstanding tasks still skips the loop. Same violation. |
| "The manager said ship now" | Surface real state and offer options. Don't silently misrepresent completeness. |
| "The remaining tasks are small" | Small ≠ done. Finish them or get explicit sign-off to defer. |
| "Tests are probably fine, I tested manually" | "Done" requires the suite actually green (Phase 6a). Run it. |

### Phase 6 — Sync spec

**6a. Verify first (gate).** Before syncing, prove the work actually holds together: run the build and the full test suite (`superpowers:verification-before-completion`). A checked `tasks.md` box is not proof — green tests are. If anything fails, go back to Phase 3.

**6b. Sync.** Reflect what was actually built back into the main specs.
- Run `/openspec-sync-specs` (or `Skill: openspec-sync-specs`) to fold the change's delta specs into main specs.
- **Integrity rule:** the spec and `tasks.md` must reflect reality, not intent. Never check off a `[ ]` task that wasn't actually implemented, and never sync a delta spec as landed when its tasks are unchecked. If the owner authorized shipping with work outstanding (Phase 5), sync only the parts truly done and leave the rest visibly unchecked — do not paper over the gap.

### Phase 7 — Ship (PR)
Open the PR to GitHub.
- Ensure everything is committed (Phase 3) and you're on the feature branch from Phase 0 — never PR straight from `main`.
- Run `/create-pr` to push the branch and open the pull request.

### Phase 8 — Archive (optional, after merge)
Once the PR is merged, finalize the OpenSpec change so it's no longer "in flight".
- Run `openspec-archive-change` to archive the completed change.
- Skip this if you intentionally keep changes open for later batching.

## Quick Reference

| Phase | Action | Tool |
|-------|--------|------|
| 0 Setup | Branch / worktree + pre-flight | `superpowers:using-git-worktrees` |
| 1 Spec | Write spec/change | `/openspec-propose` |
| 2 Design | Design UI from spec | `frontend-design:frontend-design` |
| 3 Develop | TDD from spec + design, commit | `superpowers:test-driven-development` (+ `subagent-driven-development`) |
| 4 Review | Engineer + QA (platform-aware) | `/review`, then `/ios-qa` \| `/qa` \| project suite |
| 5 Loop | Repeat 3–4 until done | (decision, see flowchart) |
| 6 Sync | Verify (tests green) → update main specs | tests → `/openspec-sync-specs` |
| 7 Ship | Open PR | `/create-pr` |
| 8 Archive | Finalize change (optional) | `openspec-archive-change` |

## Common Mistakes

- **Developing on `main`** — branch in Phase 0, not at PR time.
- **Skipping the spec** and going straight to code — Phase 1 is required; `tasks.md` defines "done".
- **Coding before designing the UI** — Phase 2 turns the spec into a design that Phase 3 builds against.
- **Wrong QA tool** — `/qa` is for web apps; iOS uses `/ios-qa`. Match the platform.
- **One review pass then ship** — run both engineer + QA, and re-review after fixes.
- **Uncommitted work at PR time** — commit per iteration in Phase 3.
- **Trusting checkboxes over tests** — Phase 6a runs the suite; green tests, not ticks, mean done.
- **Exiting the loop with unchecked tasks** — Phase 5 is not optional; check `tasks.md` literally.
- **Forgetting to sync** — Phase 6 keeps main specs honest about what shipped; do it before the PR.
