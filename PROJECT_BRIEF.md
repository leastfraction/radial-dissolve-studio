# Radial Dissolve Studio
## Product and engineering specification — revision 1.0

**Status:** approved concept; implementation not yet commissioned or verified. Direction revised to agent-first on Dec 16 2026 (see decision note below).  
**Target:** a local-first Python headless engine and CLI, driven primarily by AI agents, Windows first, portable to macOS and Linux. A traditional Qt desktop editor stays in scope but comes later.  
**Audience:** human developers, autonomous coding agents, and AI agents that operate the finished CLI (small local models on Windows, often text-only, are the dev priority; remote agents such as Grok Bots are also supported).  
**Authority:** this document contains the complete product intent and requirements; no prior chat is required. `AGENTS.md` supplies mandatory contributor behavior.  
**Decision — agent-first (Jason Donnelly, Dec 16 2026):** the headless engine and CLI are the primary product. v0.1 is "engine + agent interface": strict deterministic inputs (photo, mask PNGs, small JSON recipe), sketch input, recipes and presets as editable text, `rds describe --json`, fix-it errors with JSON output and stable exit codes, fast proxy previews, a `variants` contact sheet, and fixed seeds. Local agents are the dev priority; remote agents are supported through a thin MCP wrapper over the CLI once the CLI is solid. The Qt editor stays in scope and moves later. Principle: fuzzy interpretation belongs to the calling agent, never the engine. Requirements are in §2.10; milestones in `ROADMAP.md`; the fresh-agent gate in `ACCEPTANCE.md` §G.

**Scope convention:** MUST = release requirement for the specified milestone; SHOULD = recommended default unless evidence supports a change; MAY = optional. Proposed numerical defaults and performance budgets are engineering starting points, not previously measured results.

## 1. Executive brief

Build a specialized photographic processing and compositing editor that can make a photograph progressively transform from its original high-fidelity representation into genuinely blurred, palette-restricted, dithered, grainy, pixelated, or otherwise degraded representations, and ultimately into darkness. Its original use case is a focal point or focal region that remains completely untouched while the surrounding image degrades with distance. This is a starting preset, not the limit of the product.

The essential innovation is to decouple **what processing is performed**, **where it applies**, and **how the resulting representations are combined**. The user may define arbitrary spatial fields, select genuine processing algorithms and palettes, and combine independent processed versions of the source through conventional alpha or discrete pixel replacement. The tool should feel like a focused creative instrument with substantial depth, rather than an ordinary editor with a novelty filter. Its primary interface is the headless CLI, built so that AI agents can drive it reliably for fast production and iteration; the Qt editor is a later front end over the same engine.

A standalone HTML prototype called Radial Dissolve v0.1 exists (included under `reference/` when available). It established the original visual direction and the usefulness of independently adjustable radial effects. It is an illustrative reference, not a required codebase or parity contract. Do not port its approximations mechanically. The Python product is a new implementation; preserve the prototype unchanged.

### 1.1 Example workflows

- Load a photograph of a face; click an eye or the center of the face; protect a small region. Outside it, progressively reveal optical defocus, then 32-color indexing, then genuine Atkinson dithering in eight colors, then a two-color Bayer dither, and finally black. Reposition the focus without rerunning cached quantization.
- Trace a silhouette around a tree with a freehand path. Preserve every pixel inside it, and let successive degradations follow its actual contour rather than a circular vignette.
- Protect multiple disconnected regions; use a luminance mask to push shadows toward two-color stippling while highlights remain photographic. Hand-paint exceptions.
- Build a deliberate transition between a four-color CGA-style representation and an eight-color custom palette using discrete ordered or stochastic dissolution. Inspect individual pixels to verify no new colors were synthesized by the transition.
- Create an irregular or directional degradation field, combine it with a drawn shape, edit its curve, and export a final image or a layered document for further work in GIMP/Krita.
- Agent, strict: give a local text-only model the photo, a sketch drawn in the strict colour legend, and `rds --help`. The engine diffs the sketch against the original, writes mask PNGs and a recipe, and renders; the model never has to see the image.
- Agent, loose: the user circles a face and scribbles "dither" on a copy of the photo in any editor. A vision-capable calling agent reads the marks, writes mask PNGs and a JSON recipe, and calls `rds render`.
- Agent, iteration: an agent renders a proxy preview, runs `rds variants` to compare palette sizes or dither methods on one contact sheet, edits the recipe text, and renders full resolution with the same seed.

### 1.2 Design principles and priorities

1. Authentic algorithmic processing, not a cosmetic imitation. A noise overlay is not error-diffusion dithering. A quantized layer actually maps pixels to a defined palette. A blur genuinely filters neighboring pixels. Grain is a legitimate independent effect, not a substitute for dithering.
2. Non-destructive, reproducible editing. One immutable source asset; processed layers are derived, not destructive duplicates on disk. The user can change parameters, reorder processors, revise masks, undo and reopen.
3. Independent effect, spatial mask, and transition semantics. No assumption that the focal point lies in the center or that degradation is radial, monotonic, or universally darkening.
4. Preserve original detail and color in the protected region by default. No accidental global adjustment, resampling, dithering, or tone mapping of protected pixels at native resolution.
5. The discrete transition operators are a first-class differentiator, not an afterthought. Never silently substitute ordinary alpha for a palette-preserving dissolve.
6. Fast interaction, honest previews, and faithful export. Cache expensive processed layers independently of mask edits. Show when a preview is approximate or a render is stale.
7. Local processing, no accounts, no telemetry, no cloud service or remote inference required; user images stay local by default.
8. Practical scope: specialized image-processing editor, not a replacement for Photoshop, GIMP or Krita. The UI is layer-oriented; internal dependency graphs need not be exposed as a node editor.
9. Agent-first interface. The engine takes strict, deterministic inputs and returns deterministic outputs. Fuzzy interpretation (reading loose sketches, guessing intent, choosing artistic settings) belongs to the calling agent, never the engine. Every input the engine accepts has one documented meaning.

### 1.3 Scope boundaries

In scope by v1.0: raster source import, procedural processed layers, independent masks and curve editors, authentic dithering and palette tools, conventional and discrete compositing, focused mask painting and path editing, photographic adjustments, preview, undo/redo, presets, project persistence, flat and OpenRaster export, Windows packaging, portable architecture.

Out of scope before v1.0: general-purpose illustration, text, typography, healing/cloning, content-aware retouching, RAW development engine, arbitrary external plugin execution, Photoshop plugin compatibility, AI-generated content, broad node-based editing, animation/video, remote collaboration. A GIMP 3 integration and advanced depth-map estimation may follow; support importing a pre-existing grayscale depth map without requiring AI. The headless engine and CLI, including the agent interface (§2.10), are the primary product; a sophisticated batch GUI is not required. The Qt editor stays in scope but is scheduled after v0.1.

## 2. Functional requirements

### 2.1 Source and project lifecycle (DOC)

- DOC-01: Open PNG, JPEG, TIFF and WebP (when decoder supports it); clipboard and drag/drop import. Respect EXIF orientation once. Preserve image dimensions, handle grayscale and alpha, and normalize supported embedded ICC profiles into a documented working space. Warn on unsupported/corrupt profiles; never silently interpret unknown profiles as correct. Unsupported formats fail gracefully.
- DOC-02: Maintain an immutable canonical source, original imported bytes when available, source profile and metadata. All raster operations derive from it or from explicitly selected upstream outputs. Do not write to imported originals. New/open/close prompts for unsaved changes; Save/Save As are atomic and support recovery.
- DOC-03: One document initially, with multiple documents optional later. Zoom/pan, fit, actual pixels, before/after and split comparison. Display dimensions, zoom, working profile, render status, and pixel RGB/alpha at cursor. Opening a new document must not inherit unrequested masks or history.
- DOC-04: Save an editable native project with parameters, source, palette data, paths, masks/brush data, seeds, settings and dependencies. Reopen offline and rerender without requiring original external paths or cached outputs. Offer explicit linked-source mode only if later justified.
- DOC-05: Export full native resolution, preserving orientation and supported alpha; PNG is mandatory, TIFF/JPEG/WebP optional by milestone as specified. JPEG flattens onto a user-selected matte; never silently discard transparency. A preset is distinct from a project and contains portable configuration only, unless the user explicitly includes source-specific assets.

### 2.2 Layer stack (LAY)

- LAY-01: Each layer has a stable ID, name, enabled state, source reference, ordered processor chain, mask configuration, opacity, transition configuration, optional conventional blend mode, and cache identity. A background may be a solid color (black by default), transparent, or a source-derived layer. Display topmost layer first; render bottom to top.
- LAY-02: Add, duplicate, rename, reorder, enable/disable, solo, and remove layers through undoable commands. Select a layer and inspect its processed output or mask in isolation. User operations on *image layers* are intentional product features; the contributor rule against unnecessary new software abstraction layers does not restrict them.
- LAY-03: Every processed layer defaults to the original source. Advanced source references may target another layer's processed (pre-mask) output. Do not conflate that output with the composite below. A user can also explicitly choose the composite below as input if supported in v0.4+; it creates dependencies on lower layers and must be validated. Detect cycles before commit, including after reorder or reference changes; explain rejected operations. Never silently fall back to another source.
- LAY-04: Processors are independently enabled, reorderable, duplicable, and parameterized. Order matters: blur → dither differs from dither → blur. Preserve intermediate precision when possible. A palette membership guarantee applies to the output of a quantizer/dither, not to later color-changing filters or alpha blending.
- LAY-05: Master/global adjustments are available but have explicit scope: upstream shared base, post-composite, or per-layer. Protected original regions bypass global changes by default. If a post-composite adjustment would violate a palette guarantee, identify this in the UI. Never silently mutate the immutable source.

**Default stack, bottom → top** (illustrative starting preset; all ranges editable):

| Layer | Processor chain | Mask weight over normalized outward distance t | Transition |
|---|---|---|---|
| Black | opaque solid black | 1 everywhere | normal |
| Coarse dither | blur → downsample → 2-color Bayer → nearest upsample | 1 until .78, fades to 0 by 1.0 | ordered dissolve |
| Fine dither | blur → 8-color Atkinson | 1 until .48, fades to 0 by .78 | stochastic dissolve |
| Indexed color | moderate blur → 32-color median-cut quantization | 1 until .30, fades to 0 by .48 | alpha |
| Optical defocus | Gaussian or disk blur | 1 until .12, fades to 0 by .30 | alpha |
| Original | identity | 1 at t=0, fades to 0 by .12 | alpha |

Weights are *layer opacities*, not exclusive bands. Upper layers cover lower layers wherever opaque. Ensure all layers except black have zero contribution at t=1, and original has exactly full contribution inside the protected region. Choose blur radii, palette and reach relative to image size; these preset values are tuneable defaults, not universal artistic rules. Include subtle photographic, nocturnal monochrome, terminal phosphor, and palette-dissolve presets. More expressive palettes and presets can be added without new engine code.

### 2.3 Image processors (FX)

All processors must declare parameter types/ranges/defaults/units, whether they are deterministic, input/output format, coordinate anchoring, and preview/full-resolution behavior. Enforce finite validated values. Unsupported algorithm/dependency errors are visible. No selectable placeholder algorithms.

**Optical and spatial:** true Gaussian blur (sigma, defined border policy), disk/defocus convolution (radius, normalized kernel), motion blur (length/angle), optional bloom (threshold, blur, additive strength), sharpen optional. Pixelation uses explicit downsample/upsample operations with selectable nearest, bilinear, bicubic, Lanczos where applicable; nearest upsample for hard pixel structure. Separate pixel cell dimensions from dither matrix size. Grain supports independent luminance/chroma noise, amplitude, spatial correlation/size, seed and optional luminance-dependent response. Grain should use reproducible random fields, not random state tied to frame redraws. Artistic print effects (halftone, stipple, crosshatch) are planned extensions; use their genuine definitions, not mislabeled dither.

**Photographic adjustment requirements:**

| Control | Required semantics and recommended implementation |
|---|---|
| Exposure | EV in scene/working linear RGB: multiply by 2^EV; retain overrange values until explicit display/output boundary where feasible. |
| Brightness | Separate perceptual midtone/brightness adjustment, neutral at zero; use documented monotone tone transform, not an alias for exposure. |
| Contrast | Documented pivot (default mid-gray in chosen domain), gain/curve with stable neutral and controllable highlight/shadow behavior. |
| Black / white point | Independent level remapping with validated black < white; neutral defaults; deliberate clipping only at the specified operation. |
| Gamma | Positive parameter, neutral 1; documented domain and exponent convention; stable near zero. |
| Saturation | Neutral 1; preserve working luminance using documented weights or perceptual color-space transformation. |
| Vibrance | Selective saturation change with smooth response; no requirement for undocumented proprietary behavior. |
| Temperature / tint | White-balance-style adjustment with documented chromatic adaptation or RGB gain model; no claim of physical RAW white balance. |
| Curves | Editable RGB/luminance curves, monotone interpolation where appropriate; bounded/validated points and clear endpoint behavior. |
| Highlights / shadows | Smooth luminance-selective tonal adjustment; avoid obvious discontinuities and halos. |

Exposure, brightness, contrast, black/white point, gamma and saturation are mandatory by v0.2; remaining controls by v0.4. Provide precise numeric entry and neutral reset. Use floating point rather than repeated 8-bit round trips. Display out-of-gamut/clip behavior as appropriate. Tests must establish neutral identity, monotonicity where promised, exposure ratios and reference sample outputs. Avoid claiming a proprietary editor's exact visual behavior.

### 2.4 Palette management and quantization (PAL)

- PAL-01: Define palettes as ordered exact RGB swatches in canonical working color space (store original representation/profile when importing). Support 2–256 colors initially; validate size, entries, duplicates and alpha policy. Preserve exact swatches during mapping. Deterministic tie break by first palette entry. Palette ID and contents/hash enter cache keys.
- PAL-02: User chooses fixed palette, automatically extracted palette, or generated monochrome/ramp palette. Palette extraction algorithms: median cut (mandatory), octree and k-means (mandatory by v0.4); libimagequant optional if compatible and installed. Fix seeds and convergence limits where applicable. Distinguish extraction from nearest-palette mapping. Never silently change an explicitly chosen palette. Fewer unique source colors may yield fewer distinct extracted colors; document behavior.
- PAL-03: Fixed palettes: grayscale ramps/1-bit, Game Boy-style, CGA variants, Commodore 64-style, green/amber phosphor, sepia/nocturne, custom artist palettes. Historical palette variants differ; identify source/version and avoid implying exact hardware fidelity without provenance. Include black where needed for a terminal fade. Import/export GIMP `.gpl`; edit/add/remove/reorder swatches, pick from source, enter hex/RGB, preview swatches and color usage. Record attribution/license where appropriate.
- PAL-04: Map to the nearest valid palette entry under selectable/documented RGB or perceptual distance (e.g. linear RGB and CIE Lab ΔE76 as baseline; advanced metrics optional). Define domain explicitly. Cache conversions and accelerate lookup; preserve deterministic tie behavior even with acceleration. Palette-limited layers may internally retain index arrays for efficiency. Provide diagnostic unique-color count/palette membership.
- PAL-05: A genuinely indexed *layer* has pixel colors in its palette (excluding fully transparent pixels). The whole composited document usually remains RGB; do not call it indexed unless it actually is. Offer indexed PNG export when the final RGB values and transparency are representable within a selected ≤256-entry palette, or as an explicitly requested final quantization that may alter protected pixels. No silent final quantization.

### 2.5 Authentic dithering (DIT)

Implement or adopt tested, licensed algorithms. Each output pixel must select an actual palette entry, rather than overlaying a texture on continuous RGB. If a user chooses reduced dither strength, it scales the propagated error or threshold perturbation, not an implicit blend with original RGB. Any optional wet/dry mixing is explicitly a separate composite operation and is not palette-exact.

**Error diffusion:** scan the image in deterministic row order (optional serpentine mirrored on alternating rows). For each pixel, take its corrected value, choose nearest palette color, emit the exact swatch, calculate the quantization error in the documented working domain, distribute weighted error to future pixels. Never distribute to already processed pixels. Define edge policy (discard out-of-bounds contributions by default; do not renormalize without an explicit mode). Standard diffusion weights are below, specified as (dx,dy,integer weight) relative to left-to-right scanning; divide by denominator, mirror dx for serpentine rows. Default strength 1. Clamp only for palette lookup if the algorithm requires it; document whether propagated errors use unclamped corrected values. Prefer float accumulators and row buffers.

| Algorithm | Denominator | Forward offsets and weights |
|---|---:|---|
| Floyd–Steinberg | 16 | (1,0,7), (-1,1,3), (0,1,5), (1,1,1) |
| Atkinson | 8 | (1,0,1), (2,0,1), (-1,1,1), (0,1,1), (1,1,1), (0,2,1) — intentionally diffuses 6/8 |
| Jarvis–Judice–Ninke | 48 | (1,0,7),(2,0,5); row 1 dx -2..2: 3,5,7,5,3; row 2: 1,3,5,3,1 |
| Stucki | 42 | (1,0,8),(2,0,4); row 1: 2,4,8,4,2; row 2: 1,2,4,2,1 |
| Burkes | 32 | (1,0,8),(2,0,4); row 1: 2,4,8,4,2 |
| Sierra (3-row) | 32 | (1,0,5),(2,0,3); row 1: 2,4,5,4,2; row 2 dx -1..1: 2,3,2 |
| Sierra Lite | 4 | (1,0,2),(-1,1,1),(0,1,1) |

**Ordered:** Bayer threshold matrices 2×2, 4×4, 8×8, 16×16. Define B2 = [[0,2],[3,1]], recurse with quadrants 4B+0, 4B+2, 4B+3, 4B+1. Centered normalized thresholds `(rank+0.5)/N²`. For uniform grayscale levels use thresholded fractional level; for arbitrary palettes choose and document a legitimate ordered palette mapping (e.g. project onto a candidate palette pair and select by threshold, or documented pre-quantization perturbation). Do not claim identical behavior between those methods. Clustered dot uses a documented rank matrix and stable phase.

**Stochastic:** white-noise thresholding with reproducible coordinate-derived random values; blue-noise thresholding using a verified tile with attribution or a documented generation method (e.g. void-and-cluster). White noise is not blue noise. Blue-noise validation includes spatial-spectrum or equivalent distribution checks, not merely a visually noisy output.

**Controls:** algorithm, palette, color metric, strength, serpentine (where applicable), cell size/scale (document whether image is resampled or threshold cells repeated), seed/phase, optional channel mode. Apply post-blur to keep patterns crisp unless user chooses another order. Error diffusion at reduced resolution followed by nearest upsample is explicit coarse dithering, not identical to full-resolution diffusion.

**Required by engine milestone:** no-dither mapping, median cut, Floyd–Steinberg, Atkinson, Bayer 2/4/8/16, deterministic white noise. By creative milestone add remaining diffusion kernels, clustered dot and verified blue noise. Do not use a generic noise filter as a fallback for any of these named algorithms.

### 2.6 Spatial fields, masks and curves (MSK)

Separate continuous scalar fields from final opacity masks. A field represents a spatial quantity (distance, luminance, noise etc.); a curve maps it to an opacity. Fields and masks are sampled in canonical source-image coordinates, not screen coordinates. All masks are finite float values in [0,1]. White reveals, black conceals. A visible mask inspector must expose this convention. The master spatial field is reusable across layers; individual layers can override it or combine it with other masks. Do not bake the master field into effect pixels.

**Required generators:**

- Point / ellipse: click any location, including off-center. Define `d = norm(R(-angle)(p-center) / axes)` in image coordinates; protected radius, outer reach, aspect ratio and rotation editable. Map `t = clamp((d-inner)/(outer-inner),0,1)` with strict positive reach. Radius/reach may be expressed in native pixels or fractions of the shorter image dimension; store unit explicitly. Handle non-square images without accidental stretching. Default protection covers a small disk, not just one pixel.
- Arbitrary closed shape: freehand path, polygon and editable Bézier segments. Rasterize filled geometry with deterministic fill rule (even-odd initially), optionally supersample for boundary coverage. Use Euclidean distance transforms on inside/outside masks; positive signed distance outside and negative inside. Default t=0 throughout the interior and t=clamp(d/reach,0,1) outside. Define distance convention at raster boundary and test within a pixel of it. Support holes, concavity, multiple disconnected regions, shape editing, inversion and optional inside/outside falloff. Never approximate an arbitrary shape by its bounding ellipse. Preserve original vector coordinates for rerendering.
- Hybrid: combine normalized point and boundary fields via an explicit weighted interpolation or min/max. Default shape protection overrides point distance inside the protected region. Provide a clear visualization of the hybrid behavior.
- Directional: projected coordinate along an arbitrary vector; offset, angle, span, reverse. Linear/radial/shape falloff are merely alternatives.
- Luminance, channel and imported grayscale/depth: derive values from original or explicitly selected source; expose inversion and range mapping. Define working luminance and alpha treatment. Imported masks have explicit alignment, size/fit policy and resampling. Missing assets are errors, not black masks.
- Noise: seeded, spatially coherent noise at adjustable native-pixel scale. Edge proximity: distance from a documented edge detector and threshold. Both optional until v0.4.
- Mask brush: paint reveal/conceal, adjustable diameter, hardness, opacity, flow, spacing; eraser removes paint contribution rather than destroying the source. Use interpolation between sampled stroke points. Mouse is mandatory, pressure support optional. Define brush in native image pixels with visible cursor; zoom does not alter mask geometry. Undo one stroke as one command. Keep sparse tiles or strokes, not full-image copies per event.

**Mask composition:** inversion `1-a`, multiply `a*b`, union `max(a,b)`, intersection `min(a,b)`, subtract `max(0,a-b)`, add `min(1,a+b)`. Distinguish subtraction from intersection with inverse. Multiple protection shapes union by default; multiple point fields use minimum normalized distance (nearest region). Brush overrides must be capable of restoring and suppressing any mask; recommend separate coverage c and paint target v with final mask `(1-c)*base+c*v`. Allow inspection of individual inputs and composed mask. Preserve explicit order of mask operations; validation must reject recursive references.

**Falloff editor:** editable piecewise-linear curve with x in [0,1], y in [0,1], fixed x endpoints, strictly increasing x, draggable interior points, numeric inputs, add/remove, reset, inversion and presets (linear, smoothstep, hard, ease-in/out). Optional shape-preserving cubic interpolation; never overshoot [0,1] or forbid deliberate nonmonotonic curves. Support plateaus, multiple peaks and reversals, not just one slider. Each layer has its own curve; shared curve presets may be copied or explicitly linked. Distinguish field inversion from mask inversion. One drag is one undo operation. For hard/step contours, define endpoint convention. Protection in the default preset must remain exact even if masks have soft edges; only the user may deliberately disable the protection.

### 2.7 Compositing and transitions (CMP) — core differentiator

Render a stack bottom to top. Let D be the accumulated destination, S the current processed layer, M its final spatial mask, O its opacity. Let w=clamp(M*O,0,1). Store straight RGB and alpha at the public processor boundary, but perform normal alpha-over in premultiplied linear light to avoid dark/bright fringes. Let `A_s` be intrinsic source alpha, `A_d` destination alpha, and `C_s`, `C_d` straight linear RGB.

**Continuous alpha:** effective source alpha `a=w*A_s`; output alpha `A=a+(1-a)*A_d`; premultiplied color `P=a*C_s+(1-a)*A_d*C_d`. Unpremultiply only when A>0; zero-alpha RGB has defined canonical representation. At w=0 return D exactly. At w=1 and A_s=1 return S exactly. Work with explicit linear-light color conversion; 50% white over opaque black is linear .5, approximately sRGB 188/255, not 128. Conventional normal blend mandatory; multiply/screen optional by v0.4, with documented domain and alpha semantics. Non-normal modes may synthesize new colors; never present them as palette-preserving.

**Discrete transitions:** selection bit B is chosen by one of the following operators using w. At B=0 return destination pixel; at B=1 return processed source pixel. For opaque S and D, this is literal pixel replacement, not interpolation. Treat discrete mode as a deliberate RGBA replacement (including intrinsic alpha); replacing with a transparent pixel can create a hole. Offer a separately named binary-gated source-over mode only if warranted, and document that semitransparent source pixels can then synthesize colors. Do not conflate the two. In discrete replacement, output RGBA must be one of the input pixels exactly. The protected-original overlay uses normal alpha over opaque regions and exact replacement for transparent protected pixels when preservation is enabled; test both.

| Transition | Selection rule | Properties |
|---|---|---|
| Hard contour | B=1 when w≥threshold; force w=0/1 endpoints | deterministic sharp edge; threshold default .5 |
| Ordered dissolve | B=1 if w>T(x,y), T centered Bayer or clustered thresholds | structured sparse replacement; no new colors |
| White-noise dissolve | B=1 if w>U(x,y,seed) | coordinate-derived reproducible threshold field; no temporal shimmer |
| Blue-noise dissolve | B=1 if w>T_blue(x,y,seed/phase) | verified blue-noise threshold distribution; avoids clustering |
| Error-diffused mask | quantize w to {0,1} via selected diffusion kernel | organic coverage patterns; diffusion across complete rows; exact endpoints |

For every discrete operator force B=0 at original w=0 and B=1 at original w=1, including error-diffused masks; specify how error is handled at forced endpoints (default: quantize to forced endpoint and do not propagate residual from that endpoint). Ordered/stochastic threshold fields are anchored to source pixels; seed, phase and scale are explicit. No random regeneration on repaint. When compositing multiple layers, do not claim union-of-palettes if an intermediate continuous blend or non-normal mode introduced colors. The guarantee is per discrete operation and propagates only when its inputs are palette-exact. A final post-adjustment may invalidate it. Provide a pixel/color inspector to verify. Allow intentional combinations: an alpha-blended photographic foreground, ordered transition into indexed imagery, stochastic dissolution into solid black. Export preview screenshots and fixtures demonstrating actual discrete color preservation.

### 2.8 GUI and interaction (UI)

Use a professional, restrained dark interface. The canvas dominates. Layout: top toolbar (new/open/save, undo/redo, presets, compare, export); left narrow tool strip (select, point, ellipse, freehand/path, brush, erase, pan, zoom); central image canvas; right dockable layer stack and contextual inspector; status bar with render state and image metrics. A palette editor and falloff editor may be docks or contextual panels. Avoid modal sequences for routine work. Persist window/dock preferences separately from projects; support restoring default layout.

- Layer rows show name, visibility, thumbnails, selected state, processor/mask/transition summaries. Drag reorder with keyboard alternatives; enable/solo, duplicate, rename. Clearly differentiate editing pixels/processors from editing a mask. Show source references and invalid dependency errors. Inspect original, isolated processor output, mask, transition selection and final composite.
- Parameter controls: slider + numeric entry, sensible units/ranges, keyboard navigation, reset, tooltip, neutral value; debounced updates; group related fields; advanced controls collapsible. Avoid hundreds of always-visible sliders. Changes apply to selected layer unless explicitly global. Color swatches include textual values and accessible names.
- Canvas tools: accurate image/screen transform, zoom centered on cursor, pan with space/middle mouse, fit/100%, keyboard shortcuts, hideable guides/focus markers; guides never export. Shift/Alt modifiers documented and discoverable. Freehand path close/edit, points/handles, holes/multiple shapes; brush overlay and mask preview. Handle high-DPI displays and resized windows without losing content.
- Undo/redo: one semantic edit per command, coalesce drag/slider/stroke gestures, redo cleared on new edit, document dirty state based on saved revision. Undo restores parameters, mask data, source refs and order, not a screenshot. No undo entries for zoom/pan or preview-only controls unless deliberately designed. Bound history memory; inform user if limits trim oldest history. All layer removal and editing operations undoable.
- Presets: built-in immutable defaults plus user presets, thumbnails optional. Apply as one undoable operation; show whether replacing stack or adding layers, and what source-specific geometry is copied. Normalized coordinates for portable focal points; do not silently include private photos.
- Accessibility: meaningful focus order, labels and shortcuts; contrast; avoid color-only status; sensible minimum size, scrollable inspectors, HiDPI; errors with actionable text. Long operations cancelable with progress; preserve current valid image on failure. No modal wait for every slider move.

### 2.9 Export and interoperability (EXP)

- Full-res output uses the same render engine and parameters as accurate preview, never an enlarged proxy. Export snapshot is immutable during the job. Show actual resolution/format/profile, transparency policy, and whether output is indexed. Cancellation or failure leaves existing target intact. Explicit overwrite confirmation or alternate filename. Use temporary sibling and atomic replace where supported.
- PNG: 8-bit RGB/RGBA, 16-bit where decoder/encoder path truly supports it; embed output ICC. Do not advertise 16-bit if an intermediate writer truncates. TIFF for lossless high bit depth; JPEG quality and matte; metadata stripped by default for privacy, optional preserve except corrected orientation. Output space defaults sRGB; avoid repeated profile conversion. Protected region equality defined against decoded, orientation-corrected canonical source in same output space/bit depth, not original compressed JPEG bytes.
- Native project `.rds` stores all procedural data. OpenRaster `.ora` export stores rendered layers, flattened preview/merged image and stack metadata per specification. For discrete replacement, conventional transparent-layer masks are not generally equivalent when source alpha is partial or when ORA blends in a different color space. Provide an appearance-preserving flattened fallback (and optional editable approximation or flattened groups); label any loss. Test actual import in GIMP or Krita and compare rendered appearance. Never advertise editable procedural round-trip via ORA. No GIMP integration required for v1.0.
- CLI (same engine): `rds render input.rds --output result.png`, `rds inspect input.rds`, `rds validate input.rds`, and a documented way to apply a preset to an input image; plus the agent-interface commands in §2.10. Machine-readable JSON output is required for agent-facing commands (§2.10). Nonzero exit on errors; progress to stderr, no GUI dependency in core. Explicit overwrite switch. CLI and GUI renders of identical snapshot must match.

### 2.10 Agent interface (AGT) — v0.1

The CLI is the product surface for AI agents. Design it for small local models first: few commands, small inputs, predictable outputs, no hidden state.

- AGT-01 Strict inputs: a render is fully determined by a photo, zero or more mask PNGs, and a small JSON recipe (processors, parameters, palettes, fields, layers, transitions, seeds). Same inputs, same engine version: byte-identical PNG output. Unknown keys, unknown IDs and out-of-range values are errors, never silently ignored or clamped.
- AGT-02 Recipes and presets as editable text: recipes and presets are plain JSON files a human or agent can read, diff and edit. A preset is a recipe without source-specific paths. Provide a documented JSON schema (or equivalent validation rules) and ship it with `rds describe --json`.
- AGT-03 `rds describe --json`: self-documents every processor, field, mask operation, transition, palette and CLI command, with each parameter's type, range, default, unit and determinism, plus recipe schema, sketch legend, exit codes and engine version. Generated from the same registry the engine validates against, so it cannot drift.
- AGT-04 Fix-it errors, JSON output, exit codes: every error names the offending file/key/value, the allowed values or range, and a suggested fix. Agent-facing commands accept `--json` and then write one JSON object (result or error) to stdout; human text and progress go to stderr. Exit codes are stable, documented numbers per error class (e.g. usage, input file, recipe validation, render failure), listed by `describe`.
- AGT-05 Sketch input: the user draws on a copy of the photo in any image editor and saves it as PNG. Two modes:
  - Strict mode: marks use a small documented colour legend (a handful of pure colours, each with one fixed meaning, e.g. protect, degrade region, focal point). The engine diffs the sketch against the original, classifies changed pixels by nearest legend colour within a documented tolerance, and writes mask PNGs plus a recipe (or a report of what it found) as JSON. Colours outside the legend, size mismatch or a recompressed/resized sketch are reported as fix-it errors. This path needs no vision, so small text-only local models can drive it.
  - Loose mode: free marks (circles, arrows, scribbles, handwriting) with no legend. A vision-capable calling agent reads the sketch, decides what the marks mean, and produces mask PNGs and a recipe in strict form. The engine does not interpret loose marks.
- AGT-06 Fast proxy previews: `rds render --proxy` (documented long-edge size, e.g. 1200 px) returns quickly and labels the output as proxy in its JSON result and filename/metadata convention. Proxy output is never used as final export (see §3.5).
- AGT-07 `rds variants`: renders a contact sheet of several recipe variations (e.g. palette size, dither method, seed, reach) in one call, each cell labelled with its variation, plus a JSON index mapping cells to recipes. Default to proxy resolution.
- AGT-08 Fixed seeds: every stochastic processor and transition takes an explicit seed with a documented default. Seeds live in the recipe. No time-, process- or platform-dependent randomness.
- AGT-09 Self-sufficient help: `rds --help` and each subcommand's `--help` name the strict inputs, the sketch workflow, `describe`, and where to find exit codes, so a fresh agent with only a marked-up photo and `rds --help` can reach the right render (ACCEPTANCE §G).
- AGT-10 Local and remote agents: local agents call the CLI directly (Windows command line, file paths with spaces and Unicode). Remote agents are supported later by a thin MCP wrapper that exposes the same CLI commands and JSON results without adding rendering logic (ROADMAP, MCP wrapper milestone).

## 3. Architecture and technical design

### 3.1 Technology choices

Python 3.12 is a proposed initial baseline; select a supported minor version after verifying binary wheels and packaging compatibility on Windows. Record rationale and lock the tested versions. PySide6 for Qt Widgets UI (QGraphicsView or a lean custom canvas; choose based on demonstrated fit). NumPy for array math; SciPy for EDT and filters; Pillow/LittleCMS for decoding, ICC and encoding; OpenCV optional for operations that benefit materially; Numba or a vetted compiled backend for sequential diffusion if benchmarked necessary. Start with simple CPU reference kernels and accelerate measured bottlenecks. Consider libvips only if real large-image tests justify it. Do not require all candidate libraries. Use no GPU dependency for correctness. Optional acceleration must pass reference equivalence tests and have explicit availability/failure behavior. Verify dependencies before adopting them; this brief does not assert their latest API/version or license compatibility.

Use `pyproject.toml`, src layout, pinned/locked reproducible dependency set, `pytest`, Ruff (lint/format), type checking for public interfaces and state models, Git and CI. Separate optional GUI/dev/accelerator dependencies as needed. Provide a Windows quickstart using a virtual environment, and eventual packaged application (e.g. PyInstaller, selected after build proof). No runtime network fetches. Audit distribution licensing (notably Qt/PySide terms and bundled algorithms/palettes); the project license is MIT, copyright Jason Donnelly (leastfraction); check every dependency's license before adding it (libimagequant is GPLv3, so optional only) and keep third-party notices transparent. Do not copy code merely because GitHub makes it visible.

### 3.2 Module boundaries — simple by default

Start with these logical boundaries, not dozens of packages or framework scaffolds. Split modules only when actual complexity demands it. Keep numerical code independent of Qt and IO; GUI must call the same renderer as CLI.

```text
radial-dissolve-studio/
  AGENTS.md  PROJECT_BRIEF.md  ROADMAP.md  ACCEPTANCE.md  README.md
  pyproject.toml
  src/radial_dissolve/
    model.py          # document/layer/effect/mask specs and validation
    color.py          # conversions, profile boundaries, precision contract
    processors.py     # optical, resampling, grain and tone processors
    palettes.py       # extraction, mapping and palette files
    dither.py         # reference kernels and optional acceleration
    masks.py          # scalar fields, curves, brush masks
    composite.py      # alpha and discrete transitions
    render.py         # dependency evaluation, caches, job snapshots
    project_io.py     # safe native persistence and exports
    cli.py
    sketch.py         # strict-legend sketch diff -> masks + recipe
    ui/               # Qt canvas, panels, commands, workers as needed
  tests/              # unit, integration, GUI, regression, benchmark
  assets/             # licensed built-in palettes/presets/fixtures
  docs/               # decisions, limitations, evidence, user guide
```

This is a proposed initial layout, not a mandate to create empty files. Data model is the source of truth. Prefer small typed dataclasses or equivalent explicit types; use plain functions for processors. No service locator, dependency injection framework, global mutable singleton, microservices, plugin bus or generic abstraction without demonstrated need. A simple registry mapping stable processor IDs to functions and parameter definitions is sufficient. Registry additions must be testable without Qt. No dynamic untrusted Python execution from presets/projects. Keep third-party wrappers thin and isolate format conversions at boundaries. Use descriptive names, type hints, explicit contracts, small cohesive functions, and comments explaining why. Document any intentional approximations. Do not add a parallel implementation path to avoid fixing a bug in the existing one.

### 3.3 Canonical representation and invariants

- Orientation-corrected source coordinates: x increases rightward, y downward; pixel centers `(x+0.5,y+0.5)`; geometry stored in native pixel units or normalized coordinates with explicit units. Arrays indexed `[y,x,channel]`. Screen transforms are UI-only. Every job has resolution, origin, source-to-render transform and preview mode. Masks and ordered patterns share canonical anchoring. Avoid mixing Qt logical/device pixels.
- Baseline working color space linear sRGB float32 RGB with straight alpha float32 in [0,1]; RGB can be temporarily overrange after exposure. Define policies for negatives, gamut, NaN and infinities; reject invalid parameters and sanitize only at documented boundaries. Cache indexed representations where useful; preserve exact swatches by storing index values or canonical swatch bit patterns. Palette values are encoded RGB swatches converted to working domain once. Float compositing may round; use explicit endpoint copies and output rounding tests. No unnecessary 8-bit round trips. Decode profiles into working space, preserve original canonical encoded values where needed to prove identity; support 16-bit inputs without pretending that Pillow paths always preserve them. Record actual bit depth and profile conversion. Filtering transparent images uses alpha-aware/premultiplied filtering to avoid invisible-color halos; define whether alpha is filtered or preserved per effect.
- Immutable source and immutable render snapshots; read-only cached buffers. Mutating a cached array is a bug. Color and alpha contracts tested at all boundaries. Seeded operations use documented RNG/coordinate hash; Python's randomized `hash()` is not a persistent seed. Random results reproducible across sessions for same algorithm version and parameters. Cross-platform floating results may differ by documented tolerance; discrete choices and palette guarantees must be tested on supported platforms.
- Source identity is a digest of canonical asset bytes + relevant decode settings; project references stable IDs. Cache keys include upstream output identity, ordered normalized processor params, palette content, algorithm/version, seed, dimensions/origin, render mode, profile/precision. Mask keys include geometry, coordinate scale, dependencies, strokes and curve. Composite keys include ordered layer identities, masks, opacity, transition settings. Use separate caches for processed raster, mask/selection and composite. Mask-only changes never invalidate unrelated effects; editing a palette invalidates its consumers and dependent outputs, not unrelated layers. Dependency changes propagate transitively; no cycle.

### 3.4 Document data contract

Illustrative JSON manifest (abbreviated, not executable API; choose exact schema and publish validation tests before implementing persistence):

```json
{
  "schema_version": 1,
  "render_semantics_version": 1,
  "document_id": "doc-uuid",
  "canvas": {"width": 4000, "height": 3000, "working_space": "linear-srgb"},
  "source": {"asset": "assets/source.png", "sha256": "<digest>", "orientation_applied": true},
  "palettes": [{"id": "mono", "colors": ["#000000", "#ffffff"]}],
  "fields": [{"id": "focus", "type": "ellipse_distance", "params": {"center": [0.45,0.5], "units": "normalized", "inner": 0.1, "outer": 0.6}}],
  "layers_bottom_to_top": [
    {"id": "black", "name": "Black", "source": {"type": "solid", "rgba": [0,0,0,1]}, "processors": [], "mask": {"type": "constant", "value": 1}, "opacity": 1, "enabled": true, "transition": {"type": "alpha"}},
    {"id": "dither", "name": "Atkinson", "source": {"type": "original"}, "processors": [{"id": "p1", "type": "atkinson", "params": {"palette_id": "mono", "strength": 1, "serpentine": true}}], "mask": {"field_id": "focus", "curve": [[0,1],[0.75,1],[1,0]]}, "opacity": 1, "enabled": true, "transition": {"type": "ordered", "matrix": 8, "phase": [0,0]}},
    {"id": "original", "name": "Original", "source": {"type": "original"}, "processors": [], "mask": {"field_id": "focus", "curve": [[0,1],[0.12,0],[1,0]]}, "opacity": 1, "enabled": true, "transition": {"type": "alpha"}}
  ],
  "settings": {"protect_original": true, "output_profile": "srgb"}
}
```

Actual schema must include typed geometry units, processor enabled state, blend mode defaults, algorithm IDs and versions, seeds, brush and path assets, mask composition order, global adjustments, original/normalized source references and asset metadata as needed. Persist no ephemeral job state. Validate all enum values, dimensions, parameter ranges, resource references, IDs, digests, path safety and dependency cycles before committing a load. Unsupported future versions fail clearly without altering current document. Migrations pure and tested against fixtures; do not auto-overwrite old project on open. Unknown optional metadata may be preserved where safe, unknown render-critical algorithms must not silently disappear. Record format in docs.

### 3.5 Render execution and performance

Single source of truth for render semantics; an intentionally slow reference path is acceptable for tests, not a second product engine. Evaluate required dependencies in topological order, skipping unused invisible layers unless referenced. For each layer compute or retrieve processed output; compute mask and selection separately; composite in stack order. Apply optional global operations at explicit stage; return image, revision, mode, diagnostics. Render snapshot records doc revision; workers never read live Qt state. UI accepts only results matching latest requested revision and preview viewport/mode. Export uses captured immutable revision independent of subsequent edits. Cancel stale jobs cooperatively between rows/tiles/operations; coalesce high-frequency updates and use bounded worker count. No GUI calls from worker threads; signals deliver result/error/progress. Do not use unbounded queue or launch a new thread per slider event. Keep last successful frame visible while rendering; report stale status honestly.

Preview tiers:
1. Interactive proxy (e.g. max 1200–1600px long edge): approximate diffusion/quantization at proxy resolution is explicitly labeled, radius/geometry scales correctly, visual response prioritized. Do not promise exact full-resolution pattern.
2. Accurate preview: compute full-resolution engine output, display scaled view; provide 1:1 crop inspection. Ordered/noise operations may use native-coordinate tiles if equivalent. Error diffusion has sequential dependencies; a cropped/tiled scan restarted at arbitrary boundaries is not exact. Compute required preceding scan state/full rows or full image for exact inspection. Blur tiles require halos and consistent border policy; global palette extraction from full snapshot must be shared by exact tiles.
3. Full export: identical render semantics to accurate preview, never proxy. Full dimensions and exact file values verified by tests.

Cache budget configurable (initial 512 MiB–1 GiB processed cache, subject to available RAM), LRU with measured byte accounting; never evict buffers in active use. Account for source, output, masks, temporaries and undo. One 24MP float32 RGBA buffer ~384 MB, so do not eagerly keep six uncompressed full frames in memory. Use indexed uint8 buffers where possible, row buffers for diffusion, reuse scratch storage safely, stream/tile when semantically valid, and memory-map temporary arrays only when benchmark warrants it. Estimate allocations before processing; give actionable warning or reduced preview rather than crash. Never silently lower export resolution. Guard huge files/decompression bombs. Initial goals on a documented Windows desktop, 16GB RAM and modern 6–8 core CPU: proxy mask-only updates p95 ≤100 ms, visible response to input ≤50 ms, 1200px proxy simple filter ≤500 ms, 24MP 6-layer export ≤60s on representative fixed palettes, peak RSS ≤4 GiB. These are provisional measurement targets, not existing benchmarks; record hardware, dimensions, algorithms, warm/cold timings, p50/p95, peak RSS, and revise only with evidence. Correctness wins over speculative optimization. Benchmark before/after changes and distinguish JIT cold start. Plan for 48MP as stress target rather than guarantee on all hardware.

### 3.6 Persistence, reliability, privacy and release

Native format recommended ZIP container with UTF-8 `manifest.json`, embedded original asset and canonical lossless asset if required, mask/stroke data, optional thumbnail. No pickles, eval or executable content. Restrict archive entries to expected relative paths; reject traversal, symlinks, duplicate names, unreasonable entry counts, sizes/ratios; validate all asset hashes; no extraction to uncontrolled locations. Read with bounded resource use; atomic write temp sibling + fsync where practical + replace; clean own temporary files safely. Keep previous saved file if interrupted, low disk or cancellation. Recovery journal optional by v0.4; document lifecycle and never overwrite source. User settings in standard platform location; no secrets/telemetry. Logs omit image pixels and unnecessary personal paths; diagnostics local by default. Do not publish artifacts, push code, or upload photos without explicit owner permission.

Maintain dependency lock, license/NOTICE inventory including palette/reference assets, reproducible build steps, release notes, supported OS/Python matrix, known limitations. Test a clean environment and a real packaged Windows launch before claiming support. Test macOS/Linux if claiming them; portable architecture alone is not platform certification.

## 4. Implementation references (starting points, not audited dependencies)

- Qt for Python: https://doc.qt.io/qtforpython-6/ — widgets, paths, painter, commands and threading.
- NumPy: https://numpy.org/doc/ ; SciPy: https://docs.scipy.org/doc/scipy/ — `ndimage.distance_transform_edt`, convolution and morphology.
- Pillow: https://pillow.readthedocs.io/ — Image, ImageCms, quantize, EXIF and formats; inspect actual behavior rather than assume a dither flag works for every path.
- OpenCV: https://docs.opencv.org/ — optional image-processing primitives; watch RGB/BGR and dtype conventions.
- Numba: https://numba.readthedocs.io/ ; libvips: https://www.libvips.org/ — acceleration candidates.
- G'MIC: https://gmic.eu/ — algorithm and visual reference; do not adopt wholesale without a need/license review.
- https://github.com/hbldh/hitherdither ; https://github.com/tensorhead/dithering ; https://github.com/Oslonline/dithering-studio ; https://github.com/ditherwave/ditherwave — candidate implementations/reference projects identified during concept discussion; verify availability, behavior, maintenance and licensing before use. No required dependency on these projects.
- OpenRaster: https://www.openraster.org/ — format specification and compositing interoperability.
- GIMP developer docs: https://developer.gimp.org/ — potential future integration; keep core Qt-independent.

Use original algorithm descriptions, independently generated fixtures and vetted upstream source. Cite exact version/commit and license in implementation decisions. Prefer a small independent implementation of a standard kernel if dependency overhead exceeds its benefit. Do not claim numerical fidelity solely from a plausible-looking image.

## 5. Delivery and authority

See `ROADMAP.md` for staged milestones, `ACCEPTANCE.md` for required evidence and `AGENTS.md` for mandatory operating rules. These documents are complementary; the project brief defines product semantics. When an ambiguity is reversible, make the simplest reasonable decision, document it and demonstrate it rather than ask for approval. If a decision contradicts an explicit requirement, do not silently override it. Record a proposed change and evidence; use the original requirement until the owner authorizes a material scope change. Never treat unimplemented features or unrun tests as complete. Deliver a usable engine and CLI (and later the editor) with source, not just a UI mockup. The initial HTML is reference-only and must not be mistaken for the desktop application.
