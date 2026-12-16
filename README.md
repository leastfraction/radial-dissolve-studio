# Radial Dissolve Studio — developer handoff

This package is a complete project specification for a new local-first Python desktop image-processing application. It is not the completed Python application. It requires no previous conversation to interpret.

## Start here

1. `AGENTS.md` — mandatory rules for coding agents and contributors. Read first and keep at repository root.
2. `PROJECT_BRIEF.md` — authoritative product scope, implementation semantics, architecture, data model, UI, performance and interoperability.
3. `ROADMAP.md` — implementation milestones, concrete exit gates and scope boundaries.
4. `ACCEPTANCE.md` — numerical, integration, persistence, performance and host-validation test plan.
5. `reference/radial_dissolve_v0.1.html` — original browser proof-of-concept supplied with this handoff. Open locally to see the initial aesthetic and interaction concept. It is not the Python implementation, not a reference for numerical correctness, and need not be ported. Preserve it unchanged. Its WebGL path was not verified in the original test environment; Canvas fallback was previously reported tested. That historical claim is not a fresh test of the included file. Verify embedded sample image provenance before redistributing publicly.

## Suggested first instruction to a coding agent

> Read AGENTS.md, PROJECT_BRIEF.md, ROADMAP.md and ACCEPTANCE.md completely. Treat them as the governing specification. Inspect the repository and existing state, then implement the first incomplete milestone in coherent, tested vertical slices. Make ordinary reversible decisions independently. Prioritize authentic algorithms, independent masks and discrete transitions, a single rendering engine, deterministic state and real verification. Do not merely scaffold or mock the application. Run real tests, provide observed evidence and a focused diff, record decisions and blockers, and leave the repository in a runnable state for a fresh agent. Do not delete irreversibly, push or publish without permission. Continue with independent work if a host-specific test is unavailable; label that gate unverified.

## Status and assumptions

The approved concept includes spatially controlled degradation beyond radial fields, true indexing/dithering, layer-based editing, shape/brush masks, independent curves, palette-preserving discrete transitions and professional photographic adjustments. Windows-first Python/Qt, the proposed `.rds` format, initial numerical defaults, CLI names, provisional performance targets and staged milestones are engineering design choices documented in the brief; they may be refined with evidence while preserving product intent. No Python code has yet been delivered or tested in this handoff. Candidate third-party projects are reference leads, not audited dependencies. No release license has been selected. All implementation and validation remains to be performed.
