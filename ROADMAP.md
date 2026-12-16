# Implementation roadmap

This is an incremental delivery plan, not a promise of future completion by any agent. A new agent should read the brief and AGENTS.md, inspect the current repository, then perform the first incomplete slice. Implement vertical slices, not a large scaffold of empty modules. Each milestone must remain runnable. Keep a live `docs/STATUS.md` recording completed, verified, blocked and deferred items and actual test commands/results. Proposed version numbers describe capability gates, not dates.

**Decision — agent-first (Jason Donnelly, Dec 16 2026):** the headless engine and CLI are the primary product; the Qt editor stays in scope but moves later. v0.1 is now "engine + agent interface" (see PROJECT_BRIEF §2.10). Local agents (small local LLMs on Windows, often text-only) are the dev priority. Remote agents (Grok Bots etc.) get a thin MCP wrapper over the CLI once the CLI is solid: milestone "MCP wrapper", scheduled after v0.1. The v0.2 Qt editor waits until the MCP wrapper passes its exit gate. Existing milestone numbers are unchanged, so references such as "v0.3" in ACCEPTANCE and the brief still hold.

## M0 — Foundation and baseline

- Initialize private/local repository or use the supplied one without overwriting work. Check Python and wheels on Windows; select a supported baseline. Set up pyproject, dependency lock, src package, pytest, Ruff, typing and CI. Document one-command or short reproducible environment setup for Windows and headless test platform.
- Define exact source/color/alpha/coordinate contracts and canonical typed models; document algorithm/version IDs and default values. Use synthetic tiny fixtures (ramps, checkerboards, transparency, color patches). Record third-party license review before importing any code/assets.
- Establish minimal headless render and PNG I/O through real engine, with a smoke test opening the resulting file. No need to build unused stubs.
- Exit: reproducible clean install, passing baseline tests, real PNG artifact and diff. No GUI required.

## v0.1 — Engine + agent interface

- True quantization (median cut and fixed palette), Floyd–Steinberg, Atkinson, Bayer 2/4/8/16, deterministic white-noise dithering. Gaussian/disk blur, basic pixelation, seeded grain; required basic tone controls. Reference numerical tests.
- Point/ellipse and shape-derived EDT field from supplied rasterized polygon or mask; directional generator, curves, mask math. Normal alpha, hard contour, ordered dissolve, white-noise dissolve and error-diffused mask. Implement exact opaque/transparent endpoint semantics and protected original.
- Model/layer stack with source and pre-mask layer reference, dependency validation, deterministic source and render identities. Implement simple cache separation, headless CLI and minimal versioned project manifest + safe save/load (enough for every v0.1 feature). Built-in default preset and synthetic sample assets.
- Agent interface (PROJECT_BRIEF §2.10): strict inputs (photo, mask PNGs, small JSON recipe) with byte-identical output for identical inputs; recipes and presets as editable JSON text with a published schema; `rds describe --json` covering every processor, parameter, range and default, generated from the validation registry; fix-it error messages, `--json` output and stable documented exit codes; sketch input in strict colour-legend mode (engine diffs the sketch against the original and writes masks + recipe) and loose mode (a vision-capable calling agent converts marks to strict inputs; the engine does not interpret loose marks); fast proxy previews labelled as proxy; `rds variants` contact sheet with JSON index; fixed seeds in the recipe. `rds --help` must be enough, with a marked-up photo, for a fresh agent to reach the right render.
- Exit: headless renders demonstrate radial protection, contour protection, discrete palette-exact output, processor-order differences and saved project reproducibility. Real artifacts and tests. All engine tests in ACCEPTANCE applicable to these features pass. Agent-interface gates D08–D09 and the fresh-agent gate G01/G02 in ACCEPTANCE pass, on Windows for the local text-only path.

## MCP wrapper — remote agents (after v0.1)

- Thin MCP server exposing the v0.1 CLI commands (`describe`, `render`, sketch parsing, `variants`, `validate`, `inspect`) as tools, passing through the same JSON results, fix-it errors and exit codes. No rendering logic of its own; it calls the CLI or the same engine entry points. Runs locally, no network service required. Check the MCP SDK license before adding it.
- Exit: every wrapped command returns the same JSON and output pixels as the CLI for the same inputs (compared in tests); errors and exit codes map one-to-one; the fresh-agent gate G03 in ACCEPTANCE passes through MCP with a remote agent that has only the marked-up photo and the tool list. Starts only after v0.1 exit is met.

## v0.2 — Functional desktop editor

Stays in scope; no longer the primary product (decision Dec 16 2026). Starts after the MCP wrapper milestone passes its exit gate (Jason, Dec 16 2026). The editor calls the same engine and produces the same full-resolution pixels as the CLI.

- Qt canvas, import/export, zoom/pan and before/after/split; original/processed/mask inspection; editable point/ellipse and directional geometry; layer stack and processor controls, per-layer masks, basic curve editor and numeric entry, presets, palette selection/editing and GPL import/export.
- Undo/redo for all exposed document edits, save/open and dirty state; clipboard/drag/drop. Background render jobs, cancellation, stale result rejection, proxy and accurate preview, cache separation, responsive edits. No blank controls for future functionality. UI error and progress states, render revision visibility.
- Exit: real desktop session loads a photo, moves focal point, changes palette, reorders processors, edits curve, undoes, saves, reopens and exports full-resolution PNG; verify file pixels and same snapshot CLI equivalence. Test standard and HiDPI zoom/coordinate transforms. Provide run instructions and real GUI evidence.

## v0.3 — Creative edition

- Complete arbitrary freehand/polygon/Bézier shape editing, holes and multiple regions, hybrid masks, imported grayscale/depth and luminance, mask brush reveal/conceal and independent composition, refined curve editor. Include all masks in persistence and undo.
- Add JJN, Stucki, Burkes, Sierra, Sierra Lite, clustered dot and verified blue noise for dithering; blue-noise dissolve, advanced threshold controls and transition inspector. Add optional disk/motion blur and bloom if not already present. Native-resolution inspection and palette diagnostics.
- Ship useful preset library showing nonradial fields, strict discrete dissolution, arbitrary shape and progressive black. Validate artistic workflow with varied real photographs supplied locally or licensed examples, plus synthetic fixtures. Keep examples licensed and separate from private user images.
- Exit: actual shape and brush session, undo/redo and save/load equivalence, verified dither kernels, palette-union and discrete replacement tests, deterministic seed behavior; complete creative workflow in ACCEPTANCE. No claim that visual examples alone prove algorithm fidelity.

## v0.4 — Production foundation

- Complete photographic controls (temperature/tint, curves, vibrance, highlights/shadows); advanced extraction (octree and k-means), noise/edge masks; optional non-normal conventional blends and composite-below source if validated. Print techniques (halftone, stipple, crosshatching) may be implemented here if they fit the core; not a v1.0 blocker unless explicitly promised in release notes.
- Robust native project versioning/migrations, atomic writes, recovery strategy, all required presets, mask assets, integrity checks and negative tests. ICC handling with true high-bit-depth path, TIFF/JPEG, appropriate indexed PNG. WebP export if supported and tested. OpenRaster export with documented appearance-preserving fallback. Test real external application import; if unavailable, mark interoperability not host-verified.
- Optimize measured bottlenecks; cache budgeting, indexed intermediates, cancellation and memory accounting. Benchmark representative 24MP stack and 48MP stress input. Review dependency licenses and distribution obligations. User documentation of editing, color guarantees, formats and limitations.
- Exit: full production acceptance suite for exposed functions, measurable benchmark results, real format/export samples, actual host validation where available.

## v1.0 — Verified release candidate

- Complete all mandatory scope in PROJECT_BRIEF; ensure no placeholder features, abandoned UI paths or contradictory documentation. Run full tests in clean environments, test real Windows packaging and clean launch with no Python preinstalled, test portable platforms before claiming them.
- Regression suite across opaque/transparent, grayscale/RGB, profiles, orientations, odd dimensions, high resolution, project corruption, cancellation, undo/reopen. Validate actual artistic outputs and workflow usability, error messages, shortcuts, HiDPI, export dimensions and fidelity.
- Provide source tree, local package/build artifact, pinned dependencies, checksums, README/user guide, known limitations, test evidence, license/NOTICE inventory and status report. Do not publish or push without owner permission.
- Exit: every mandatory acceptance row passes or is explicitly recorded as a blocker preventing release-ready status. A release candidate can be delivered locally while awaiting host tests, but it must be labeled unverified for those claims.

## Post-v1 candidates (not core scope)

GIMP 3 plugin/integration, layered export enhancements, chromatic decomposition, spatial palette mapping and multi-scale/iterative degradation, more print/texture algorithms, more advanced batch interface, browser port, GPU acceleration only after equivalence and performance proof. General-purpose node editor, AI editing, painting/retouching and video remain excluded unless the owner revises scope.

## Practical planning estimates

Earlier concept estimates were approximately 9–19k lines of custom code for the mature app (excluding tests/docs/dependencies) and 250–450 conventional engineering hours, with a usable early editor much smaller. These are broad planning assumptions, not fixed budget, benchmarks or delivery commitments. Optimize for correctness, usability and maintainability, not line count. AI-assisted implementation is likely to reduce some coding effort but cannot remove the need for actual testing, host validation, design iteration and licensing review.
