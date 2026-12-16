# Acceptance and regression specification

All mandatory tests below must have executable evidence where practical. Add tests as each feature lands. Use independently calculated expected values and small fixtures, not goldens generated solely by the same faulty code. Numerical tolerances must reflect precision and be documented; do not use loose tolerances for exact properties. Maintain mapping from requirement IDs to actual test paths and run results in `docs/STATUS.md` or `docs/evidence/`. This document is a test plan, not test results.

## A. Core numerical contracts (v0.1+)

| ID | Test | Required outcome |
|---|---|---|
| A01 | Import synthetic opaque RGB and RGBA, odd dimensions and known EXIF orientation | Correct canonical dimensions/coordinates, no source mutation; exact identity export in same canonical profile/bit depth |
| A02 | Neutral processors and zero strength where specified | Neutral identity for adjustments, no-dither palette mapping for zero diffusion strength; no unintended extra colors |
| A03 | Exposure ±1 EV on low values | Linear RGB doubles/halves before explicit clipping; all values finite |
| A04 | Black/white/gamma/contrast/brightness and saturation test vectors | Match documented formula, neutral defaults, expected pivot and monotonicity where promised; invalid params rejected |
| A05 | Gaussian impulse, constant image, blur near transparent edge | Normalized kernel, symmetry, declared border policy, no invisible-color fringe; true filtering rather than overlay |
| A06 | Nearest-neighbor coarse pixelation and resize with odd dimensions | Correct dimensions and cell anchoring; exact swatches where nearest upsample is used |
| A07 | Seeded grain/noise | Same seed & settings equal across rerenders/session; changed seed changes suitable fixture; measured correlation/size consistent with design |
| A08 | Linear vs encoded RGB conversion and ICC profile boundary | Known sRGB transfer values, correct roundtrip quantization, known profile reference conversion; unsupported profile visibly reported |
| A09 | Palette mapping on exact swatches and tie cases | Exact swatch output; first entry wins defined tie; no out-of-palette opaque pixel |
| A10 | Palette extraction on known two-color and multicolor fixtures | Valid count and values, deterministic seed/tie behavior; not more than requested size |
| A11 | Floyd–Steinberg/Atkinson tiny grayscale and RGB fixtures | Independently hand-computed output and error weights; Atkinson distributes only 6/8, serpentine mirrors offsets; discard edge error |
| A12 | JJN/Stucki/Burkes/Sierra/Sierra Lite (v0.3) | Compare reference scan with actual implementation, kernel denominators/offsets and serpentine verified; all outputs are palette members |
| A13 | Bayer matrix recursion 2/4/8/16 and flat ramp | Each rank 0..N²−1 appears once; exact threshold phase/coverage; all values palette members |
| A14 | Clustered-dot and blue-noise methods (v0.3) | Rank distribution and deterministic phase; blue-noise power-spectrum or equivalent validated metric vs white noise, document provenance; no fake blue noise |
| A15 | Every registered processor | Parameter validation and finite output on tiny/odd/transparent/constant images; no advertised algorithm is a stub; reference vs acceleration equivalence if used |

### Reference numerical examples

- sRGB white over black at alpha .5: linear RGB .5 → encoded 8-bit RGB approximately (188,188,188), not (128,128,128).
- Straight-alpha red (1,0,0,A=.5) over opaque blue: premultiplied linear (.5,0,.5), A=1. Test transparent over transparent as well.
- Floyd–Steinberg black/white grayscale in a documented linear mapping: row [.4,.4], no serpentine, choose nearest and discard out-of-bounds. First pixel black, corrected second .4+.4×7/16=.575, so second white. Atkinson same row: .4+.4/8=.45, second black. Test wider 2D fixtures independently too.
- Bayer 2×2 with centered thresholds [.125,.625;.875,.375] and w=.5, ordered selection B=[[1,0],[0,1]]; w=0 all zero; w=1 all one.
- Black/white level mapping with b=.1,w=.9, input .5 gives .5 in chosen linear levels domain; inputs below b/above w follow declared clipping policy.

## B. Fields and compositing (v0.1, extend v0.3)

| ID | Test | Required outcome |
|---|---|---|
| B01 | Point center off-center, inner radius, outer reach; non-square input and rotation | t=0 inside, t=1 outside reach; equal geometric radii produce expected values, no aspect stretch; exact transform |
| B02 | Polygon/concave silhouette EDT, hole, disconnected shapes, inverted field | Distances match reference within documented raster convention; interior protected; actual contour, not bounding circle |
| B03 | Curve endpoints, plateau, decreasing/nonmonotonic curves, invalid duplicate x | Expected interpolation, clamped range, exact endpoints, invalid inputs rejected |
| B04 | Mask combination a=.2,b=.7 | multiply .14, max .7, min .2, subtract 0, add .9, inversion .8; verify explicit composition order |
| B05 | Continuous alpha normal with known opaque/transparent values | Correct alpha and premultiplied color; no gamma-space error; zero coverage exactly D; opaque full coverage exactly S |
| B06 | All discrete operators at varying masks, palettes, partial alpha | Every output RGBA exactly one input pixel at same coordinate; no blend-generated intermediate values; endpoints forced exactly |
| B07 | Constant 0/.25/.5/.75/1 masks, large image | Ordered coverage exact on complete tiles where representable; white/blue noise coverage within preregistered statistical bound; diffusion coverage consistent with selected kernel, not assumed perfect conservation for Atkinson |
| B08 | Seeds/phase and moved focus, repeated rerenders | No temporal shimmer; stable pattern anchoring and reproducible output; seed change has expected effect |
| B09 | Default full stack on opaque and transparent source | Source pixels exact inside protected region including alpha; outside reach exactly opaque black; intervening masks match preset and layer order |
| B10 | Multiple palette-exact layers with discrete transitions only | Composite color set subset of union of input colors (including background); continuous blend and post-tone tests demonstrate loss of guarantee honestly |
| B11 | Reorder blur→dither vs dither→blur; cross-layer pre-mask input | Known fixture yields different output; dependencies correct, no unintended mutation or hidden compositing |
| B12 | Invalid dependency cycles and missing refs | Reject before commit, keep previous valid document; meaningful errors |
| B13 | Brush strokes, hole/multiple Bézier contours, hybrid masks (v0.3) | Correct image coordinates across zoom levels, deterministic stroke replay, undo exact mask state; reveal/conceal override works both directions |
| B14 | Luminance/imported mask/directional/edge/noise generators as implemented | Expected output on reference ramps/edges, explicit alignment/resampling, deterministic noise, no hidden radial constraint |

## C. Rendering, caching, responsiveness (v0.2+, benchmark v0.4)

- C01: instrument processor invocations. Change only a layer mask, curve or opacity; expensive unchanged processed raster runs zero additional times. Change only a palette; only consumers and transitive dependencies rerender. Change source, effect order, seed, geometry, resolution and algorithm version separately; confirm exact invalidation. No stale cache on new document.
- C02: delay worker A and submit newer revision B, finish B first then A; UI never displays A over B. Repeat under rapid slider drag, export snapshot during edit, load new source and close application while jobs active. Cancellation must not leave half-written files, corrupted caches or busy UI.
- C03: compare full-res CLI, accurate GUI render and exported PNG decoded back to pixels; equality in canonical output domain. Proxy clearly marked and never used for export. Exact native crop matches full image crop including ordered/noise phase and diffusion boundary history. Tiled blur, if used, matches reference within declared tolerance.
- C04: verify source/cache read-only and thread-safe ownership; bounded memory, cache eviction and cancellation behavior. Test failure paths (allocation refusal, decode error, invalid params). Last valid frame and document remain available.
- C05: measure 1.2k proxy, 24MP 6-layer stack, 48MP stress. Record actual hardware, OS, Python/dependencies, input dimensions, algorithms, cache budget, cold/warm durations, p95 interaction latency and peak RSS. Compare against provisional goals in brief. Document failures and mitigation; do not assert performance goals based on small synthetic tests alone.

## D. Persistence, exports and security (v0.1+, complete v0.4)

- D01: save nontrivial document with multiple layers, seeds, references, arbitrary shapes/brushes and custom palettes; close and reopen from separate location with original source unavailable. State and full export pixels match. Test source hash validation. Presets portable and distinct from projects.
- D02: undo/redo across layer reorder, enable, processor changes, brush stroke, path drag, preset apply, layer removal; compare model and render after each. Redo cleared after divergent edit; saved dirty state accurate; no mutation of original bytes.
- D03: truncated/corrupt archives, unsupported schema, duplicate IDs/names, dangling refs, malicious traversal/absolute paths/symlink entries, decompression bombs, invalid dimensions and invalid numbers. Fail before replacing live document; no unsafe extraction/execution.
- D04: inject interruption/write error/permission error/disk-full/overwrite cancellation; prior project/export remains valid, no unwanted overwrite. Validate atomic writes on Windows. Test Unicode paths, spaces and long path behavior. Recovery cannot silently overwrite saved project.
- D05: PNG dimensions, alpha, ICC and bit depth verified by an independent decoder. 16-bit ramp retains >256 distinct levels if advertised. TIFF/JPEG/WebP only claim supported tested paths; JPEG correct matte and quality. Indexed export correct palette table, pixel index values and transparency where representable; reject or explicitly quantize otherwise. Export does not include guides or private metadata by default.
- D06: ORA valid structure, layer order, names, merged image and representation mode; open in real GIMP/Krita and compare visible appearance, report differences and flattened fallback. No false claim of procedural editability. If external host unavailable, record blocked, not passed.
- D07: CLI validate/inspect/render/preset path with real files and nonzero exit on bad input. Same core and same full-resolution output as desktop. No network required.
- D08 (v0.1): agent-interface commands. `rds describe --json` parses as JSON and lists every registered processor, field, mask operation and transition with each parameter's type, range and default; a test compares it against the validation registry so they cannot drift. Strict render from photo + mask PNGs + JSON recipe run twice, and from a different working directory, gives byte-identical PNG output (SHA-256 equal); changing a seed changes stochastic output. Unknown recipe keys, unknown IDs and out-of-range values fail with nonzero exit. `--json` writes one JSON object to stdout. Each documented error class returns its documented exit code, and every error JSON names the bad file/key/value and a suggested fix. `rds render --proxy` output is labelled proxy and is not full resolution. `rds variants` writes a contact sheet whose cells match individual proxy renders of the listed recipes, plus a JSON index.
- D09 (v0.1): strict sketch mode. Synthetic sketch = original plus legend-colour marks (protect region, degrade region, focal point as defined in the legend). Diffing against the original recovers the marked pixels; emitted mask PNGs match the drawn regions exactly on hard-edged marks, and within a documented tolerance on antialiased edges. Sketch with a non-legend colour, wrong dimensions, or lossy recompression gives a fix-it error and nonzero exit. Same sketch gives identical masks and recipe.
- D10 (MCP wrapper milestone): each wrapped MCP tool returns the same JSON and output pixels as the equivalent CLI call; errors map to the same codes.

## E. Manual GUI acceptance (real desktop, v0.2 onward)

Run the following using an ordinary photograph and a synthetic fixture, not just an automated widget mock. Record environment, screenshot(s), actual interaction and export evidence. For Windows release use a real Windows session. Automated Qt tests supplement but do not replace this.

1. Open source via dialog, drag/drop, clipboard; navigate fit/100%, zoom around cursor, pan, resize/high DPI. Focal marker and shape geometry follow pixels accurately. Inspect original, split, composite and individual mask. No vanishing canvas or guide in export.
2. Apply default radial preset; place point on subject, adjust inner radius, reach and curve; inspect exact protected pixels and dark edge. Switch algorithm and custom palette, change palette size, enable/disable and reorder processors/layers, solo and edit mask. Verify expensive layers remain cached for mask changes.
3. Draw irregular shape with hole and second region; edit handles, invert and choose directional/luminance mask; combine and paint reveal/conceal; undo/redo one stroke and one slider drag; save and reopen. Verify shape protection and nonradial field visibly and numerically.
4. Choose discrete transition and inspect sample colors; export and programmatically verify palette/selection property. Switch to alpha and observe expected intermediate values. Verify transition warnings about palette guarantee.
5. Test save/open, unsaved-close, invalid import, cancellation, stale job, error dialog, keyboard shortcuts, inspector scrolling and layout restore. On 16GB target or documented alternative, test responsiveness on large photo while rendering/exporting.
6. Open exported PNG in external viewer, ORA in actual supported editor (v0.4+); compare dimensions, orientation, colors and transparency. Inspect source original hash unchanged.
7. On clean Windows environment run packaged executable offline without development Python; open sample, render, save project, reopen, export, close/relaunch. Verify all bundled libraries and licenses, absence of unexpected outbound activity. If not run, Windows packaged release claim is blocked.

## F. Evidence and release gate

A milestone passes when its required features are implemented end-to-end, applicable tests pass in actual runs, known regressions are fixed or disclosed as blocking, and required host evidence exists. Store concise reproducible reports, e.g.:

```
Revision/commit: <actual>
OS/hardware/Python/dependency lock: <actual>
Command: python -m pytest ...
Exit/status: <actual>
Assertion/value: <actual measured count or pixel values>
Artifact: <relative path + SHA256, where useful>
Diff: <actual files + summary>
Not run/blocked: <actual reason>
```

Never fill these placeholders with invented values. Automated checks should run from clean checkout; CI includes core tests, lint/type checks, CLI smoke, and optional real Qt offscreen smoke once the editor exists. Maintain host/manual checklist separately. Do not claim passing tests that were skipped, xfailed or run on mocks alone. Release requires explicit sign-off for public distribution; local handoff can be delivered with clearly identified unverified work.

## G. Fresh-agent gate (v0.1; MCP path at the MCP wrapper milestone)

A fresh agent, given only a marked-up photo and `rds --help` (plus the unmarked original photo; no PROJECT_BRIEF, no examples, no prior session), produces the right render. Run with an agent that has not seen this repository before; record agent/model name, whether it is text-only or vision-capable, and the full command transcript.

Fixtures (prepared before the run, stored under `tests/fixtures/agent_gate/` with provenance recorded): one real photograph `photo.png` and a task statement in plain words, e.g. "keep the face untouched; let the surroundings fall off into 8-colour Atkinson dither, then black". Expected masks and a reference recipe are prepared by a human and kept hidden from the agent.

- G01 Text-only local-model path (strict legend), v0.1. Inputs: `photo.png`, `sketch.png` (a copy of the photo marked by a human in the strict colour legend), the task statement, and `rds --help`. The agent may run `rds describe --json` and any command help it discovers. Right means: exit code 0; full-resolution output PNG; pixels inside the expected protected region exactly equal the canonical source; pixels in the expected degraded region are palette members of the recipe's palette and differ from the source; the far region reaches the recipe's final state (black in the example task); the agent's emitted recipe matches the reference recipe in processors, palettes and transitions (geometry within the mask tolerance of D09); a rerun with the same recipe is byte-identical. Verified by a script that checks pixels and recipe, not by looking at the image. Run on Windows with a small local text-only model where available; otherwise record the model used and mark Windows unverified.
- G02 Vision path (loose mode), v0.1. Inputs: `photo.png`, `sketch_loose.png` (a copy marked with free circles/arrows/handwriting, no legend), the same task statement, and `rds --help`. The vision-capable calling agent interprets the marks and writes mask PNGs and a recipe; the engine renders only those strict inputs. Right means the same pixel and determinism checks as G01, with mask overlap against the expected masks at or above a preregistered IoU threshold (record the threshold before the run). Also check that the engine rejects the loose sketch if passed to strict sketch parsing, with a fix-it error.
- G03 MCP path, MCP wrapper milestone. Repeat G02 (and G01 if the remote agent is text-only) with a remote agent driving the MCP wrapper instead of the shell. Same checks; also record that results equal the CLI results for the agent's final inputs.

A path fails if the agent needs information beyond its inputs and `rds --help`/`describe`, or if any pixel check fails. Record failures as fix-it items for help text, error messages or `describe` output; do not fix them by adding interpretation to the engine.
