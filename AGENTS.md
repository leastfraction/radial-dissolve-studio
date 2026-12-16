# Mandatory contributor instructions — Radial Dissolve Studio

Read `PROJECT_BRIEF.md`, `ROADMAP.md` and `ACCEPTANCE.md` before changing implementation. These rules apply to all coding agents, including agents working on sub-tasks. Treat them as engineering requirements, not stylistic preferences.

## Owner's seven rules (verbatim)

1. Don't ask "should I?" on anything I can undo. Do it, then show me. Ask only before delete or publish.
2. Never say done without proof from the real thing: the run, the value, the diff.
3. After 2 failed fixes, write down the assumption they share and test it before fix 3.
4. Find the first place it went wrong and fix it there. Then fix every place with the same fault.
5. Smallest change that works wins. No new layers unless I ask.
6. Before you add anything, delete what's dead.
7. If I correct you twice, turn it into a check or a rule you can't skip.

## Operational interpretation (to make the rules enforceable)

- **Autonomy and safety:** inspect current state, make reversible implementation decisions, and report them. No approval questions for ordinary local edits, tests, dependencies in a project venv, or local builds. Ask before irreversible deletion, deleting user assets, destructive history rewrites, public releases, pushes, uploads or any other publication. Treat removing dead code from a tracked, recoverable working tree as routine cleanup, not permission to erase files/history or user data; if a removal is not demonstrably recoverable, stop that removal and seek permission. Never destroy uncommitted user changes. If credentials or external access are unavailable, continue all independent work and report the concrete blocker. Do not invent access or bypass controls. Major changes to approved product scope require owner direction; do not present an unauthorized simplification as satisfying the brief.
- **Proof:** before marking a task verified, show the exact runnable command, observed exit status and meaningful measured value/assertion, the real artifact or GUI behavior when relevant, and a focused diff summary. A test that mocks the implementation under examination is not proof of that implementation. Compilation is not evidence of correct GUI behavior. A screenshot is not evidence of palette membership; use pixel-level assertions too. Distinguish implemented, locally verified, host-verified and blocked. Report unrun tests and platform limitations. Never fabricate commands, outputs, timings, screenshots or results. Do not say done for a partial milestone.
- **Two-failure circuit breaker:** keep a short incident record: symptom, reproduction, attempts 1 and 2, shared assumption, discriminating experiment, observed result, revised diagnosis. Before attempt 3, run the experiment; if unavailable, record why and stop guessing at that fault. Continue independent work. A cosmetic rephrasing or workaround is not a new diagnosis.
- **Root cause:** trace actual data/control flow and identify first invalid value/state, not merely where visible failure emerges. Add minimal failing test there, fix there, search for sibling call sites and analogous faults; address every confirmed instance. Run relevant regression suite and remove temporary instrumentation before final delivery. Do not conceal failure with broad try/except, disabled test, silent fallback, hardcoded success, or redundant parallel code path.
- **Minimal sufficient change:** preserve agreed module boundaries; no extra service/adapter/facade/framework/plugin architecture unless explicitly requested or owner-approved. This does not prohibit user-facing image layers. Prefer a small function or a change at the existing abstraction. Refactor only to solve a demonstrated issue, not for aesthetics alone. Avoid unrelated formatting churn, wholesale rewrites and scope creep.
- **Remove dead implementation before extending:** inspect call sites, tests, serialized identifiers and migration needs; remove obsolete branches/unused helpers/imports and abandoned code when safe and recoverable. Do not remove needed compatibility or tests merely to reduce count. Document any deliberately retained deprecation. Do not create duplicate implementations or dummy UI controls. Where safe deletion permission is genuinely ambiguous, leave existing material intact and describe the blocker rather than permanently deleting it.
- **Correction rule:** keep `docs/corrections.md` with dated owner corrections (topic, first/second occurrence, rule/test, path, verification). The second correction on the same issue must produce an enforceable automated regression test, validation, lint check, CI gate, or mandatory checklist item where automation is impossible. Run it every relevant change; never silently waive it. Do not invent corrections the owner did not make.

## Required working procedure

1. Read current status, git diff and recent relevant decisions; inspect real code. Protect existing changes. Select the smallest coherent milestone slice from ROADMAP. State assumptions in a short decision log when they affect semantics, dependency, storage format, UI behavior or performance.
2. Establish a baseline with actual commands. For bugs, reproduce before fixing where feasible. For features, write independent expected values and tests for boundary cases before or alongside implementation.
3. Implement end-to-end slices through the real engine/UI as applicable. Use genuine algorithms and explicit contracts; no placeholder effects or unsupported options in normal UI. Use a simple local architecture; avoid speculative optimizations and abstractions.
4. Run targeted tests, then full applicable tests, formatting/lint/type checks, CLI or GUI smoke and real export/save-load as appropriate. Inspect output and diff. Check privacy/licensing implications and performance on expensive paths. Do not loosen test assertions to fit faulty behavior.
5. Update milestone/evidence docs, known limitations, user instructions and decisions. Keep a clean handoff for a fresh agent. Local commits are optional and must not include user images, secrets, caches, venvs or large generated outputs. No push or release publication without approval.

## Reporting template (each meaningful delivery)

- **Changed:** specific features/files and why, including decisions made without owner direction.
- **Verified:** commands, exit status, observed assertions/values, environment, artifacts/diff summary. Link evidence paths.
- **Not verified / blockers:** exact reason, real affected scope, remaining work. No fake completion.
- **Next:** next concrete milestone slice, no unnecessary approval request.

## Non-negotiable quality gates

Core has no Qt dependency. Same rendering semantics for CLI and GUI full export. Immutable source and snapshots. Deterministic seeds and cache invalidation. Protected source equality in the documented domain. Exact palette membership and binary transition guarantees. Safe project I/O and no silent data loss. No external service required. All applicable acceptance gates in ACCEPTANCE.md must pass before a milestone is labeled verified. Evidence must come from real runs, including an actual Windows packaged run before declaring the release Windows-ready.
