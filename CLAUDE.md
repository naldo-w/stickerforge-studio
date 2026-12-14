# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

StickerForge Studio is a **single static HTML file** (`index.html`, ~7.9k lines) that converts pixel-art GIFs into messaging-platform sticker formats, and Telegram `.tgs` (gzipped Lottie) stickers back into raster formats. Everything — markup, CSS, and JS — lives in that one file. There is no build step, no server, no bundler, no package manager, and no dependencies to install. It runs entirely client-side; user files are never uploaded.

The only external network calls the page makes: Google Fonts (Faculty Glyphic, Sometype Mono), and — only when a `.tgs` file is loaded — a one-time CDN fetch of `lottie-web` to render Lottie frames to canvas.

## Running / developing

There is no build or install step. Either:

```sh
open index.html                 # or double-click it
```

or serve it (needed if you hit CORS/file:// restrictions while testing):

```sh
python3 -m http.server 4173
# → http://localhost:4173
```

There is no test suite, linter, or CI configured in this repo — validate changes by opening the page in a browser and exercising the affected pipeline (drop a GIF or `.tgs` file and check the relevant output panel/cell).

Because everything is one file, use line-anchored search (`grep -n`) rather than assuming stable line numbers — the file is large and line numbers shift as edits land elsewhere in the file.

## Big-picture architecture

`index.html` contains exactly two `<script>` blocks:

1. **`PixelCore`** (first `<script id="pixelcore-src">`, isomorphic — runs under `window`, `module.exports`, or inside a Worker with no DOM at all) — the core, UI-agnostic encoding/decoding pipeline: GIF LZW decode + disposal-method compositing, integer nearest-neighbor scaling, APNG/PNG encoding (palette + delta + adaptive filter via `CompressionStream` deflate), Lottie/TGS building (pixel → vector rect → gzip), animated WebP muxing, and shared helpers (`quantizeFrames`, `fit3sDelays`, `boundingBox`/`cropRgba`/`diffBox`). Exposed as `global.PixelCore`. Shared canvas constant `CANVAS_SIZE = 512` (aliased as `CS` in the UI script). Because its exact source text is also reused verbatim to build the APNG encode Worker pool (see below), **PixelCore must never reference `window`/`document`/any DOM API** — that constraint is what keeps it worker-safe, not just a style preference. `resampleFramesToFps`/`fitDurationDelays`/`_normalizeLineFrameCount` are pure too but still live in the UI script (second `<script>`) — they run before dispatch, never inside the worker itself.
2. **UI logic** (second `<script>`) — DOM wiring, panel construction, per-file state, settings, scheduling/debouncing, caching, and export. Consumes `PixelCore` via `const C = window.PixelCore`.

### Two independent pipelines, shared encoders

| | Input | Per-item state array | Panel builders |
|---|---|---|---|
| **GIF pipeline** | pixel-art GIF | `items[]` | `panelHtml` / `addFiles` |
| **TGS pipeline** | Telegram `.tgs` (gzipped Lottie) | `tgsItems[]` | `_tgsPanelHtml` / `_addTgsFiles` |

Both pipelines drive the same underlying encoders (`encodeApng`, `muxAnimatedWebp`, `quantizeFrames`, etc.) but have separate settings objects, caches, schedulers, and reset logic — when changing behavior that should apply to "both directions," check both pipelines rather than assuming shared code covers it.

### Output formats (current scope)

The app currently ships only these outputs:

| Pipeline | Output key | Output | Canvas | File name |
|---|---|---|---|---|
| GIF | `tgs` | Telegram TGS | 512×512, ≤64 KB (post-gzip), pixels as vector rects | `base.tgs` |
| GIF | `apng` | Signal 512APNG | 512×512, ≤300 KB, AUTO-FIT | `base.png` |
| GIF | `frame` | 512PNG (static) | 512×512 | `base.png` |
| GIF | `pad` | 512PNG no padding | cropped to content bounds | `base.png` |
| TGS | `apng` | Signal 512APNG | 512×512, ≤300 KB, AUTO-FIT | `base.png` |
| TGS | `frame` | 512PNG (static) | 512×512, frame by FRAME MODE or slider | `base.png` |
| TGS | `pad` | 512PNG no padding | cropped | `base.png` |

**Scope is an allowlist, not deleted code.** `GIF_FORMATS` / `TGS_FORMATS` (defined right after `G`) are the single source of truth. `_enforceFormatScope()` pins every other key in `G.cells` / `G.tgsCells` to `false` wherever those can change — defaults, `loadSettings`, settings import, Restore Defaults, and `applyCellToggles`. Out-of-scope Settings sections, custom-folder rows, and workspace tabs get the `.out-of-scope` class (`display:none`). The encoders for **Discord 320APNG, LINE 270, iMessage, WebP and Lottie JSON are still in the file but dormant**. To bring one back, add its key to the allowlist; its scheduling, cell, Settings section, and ZIP export are all still wired. GIF scheduling (`_scheduleAllGifOutputs`) gates every format on its cell flag, so a dormant format never builds. The static PNG cell defaults are also driven by the toggle checkboxes' `checked` attribute in the Settings markup — `applyCellToggles()` reads the DOM before `loadSettings` runs — so keep that markup in sync with the allowlist.

A one-time migration (`formatScopeV: 1` in saved settings) switches every in-scope format on for settings saved before the scope cut, because the old defaults had GIF 512PNG / no padding off.

**APNG is exported with a `.png` extension** (`image/png`); APNG is a valid PNG and sticker platforms accept it under that name. Every output is a plain `base.ext`; outputs are told apart **only by their ZIP folder**: `APNG/`, `512PNG/`, `512PNGNOPADDING/`, `TGS/` (format-named; the old Platform preset with SIGNAL/TELEGRAM folders is retired and migrated to Format on load). FRAME TAG, when enabled, adds the 1-based frame number to the static PNG names. Single-file downloads of APNG / 512PNG / no-padding therefore share a name, and the browser de-duplicates them.

**JSON → TGS** (top-bar button, `initJson2Tgs`) is a separate utility, not part of either pipeline: drop Lottie `.json` on the window, it gzips each to `.tgs` (`_compressTgs`), with per-file download/remove and a ZIP. While any `.modal.on` is open, the global GIF/TGS drop overlay is suppressed so that modal owns the drop.

### Key pipeline behaviors worth knowing before touching encoding code

- **GIF decode** composites every frame to a full RGBA buffer (disposal methods 2/3 resolved against the previous frame) — downstream code always receives complete, ghost-free frames, never deltas.
- **Scaling** is always integer nearest-neighbor (`maxFitScale` = largest integer scale that fits the target canvas), then centered on a transparent square canvas.
- **TGS encoding**: same-color opaque runs become vector rects (`frameRects`), optionally merged; two stacked copies of the same precomp are rendered with the second nudged by `0.4px` diagonally to fill anti-aliasing hairline seams between adjacent rects.
- **AUTO-FIT** (`_encodeUnderBudget`, used by the 512APNG output in both pipelines): shrinks output to fit a platform's byte budget by first walking an fps ladder (`[native, 60, 30, 20, 10]`), then a color/quality ladder — fps changes before color changes, always.
- **Debounced rebuild + cache invalidation**: every settings change clears the relevant per-item cache (`it.lastApng`/`lastDc`/`lastWebp`/etc.) synchronously, then a debounced (250–400ms) rebuild runs with a monotonically incrementing token so stale async results are discarded if settings change again mid-build. Exports read from cache first and only rebuild on a cold cache.
- **`quantizeFrames`/`resampleFramesToFps`** never mutate their input and are no-ops when the request wouldn't reduce fidelity (e.g. resampling never upsamples fps).
- **APNG encode Worker pool** (`_ensureEncWorkers`/`_apngEncodeInWorker`, `ENC_POOL_SIZE = 2`): the quantize→fit3s→scaleAndCenter→encodeApng step for the 512APNG output (both pipelines) runs in a small fixed-size Worker pool instead of the main thread, so a big batch doesn't freeze the UI. The pool is deliberately capped at 2 rather than sized to `navigator.hardwareConcurrency` — unbounded concurrency here is exactly what crashed the app before `_encGate` existed (see below), so worker count is a fixed, explicit number, not one that scales with the machine. Input frames are structured-cloned into the worker (not transferred) because the same cached frame array can be read concurrently by another format's build on the main thread; only the freshly-allocated encoded output bytes are transferred back. The pool must answer a `ping` within 4s before it's trusted; if a Worker can't be constructed, errors, or never starts (e.g. Safari on `file://`, strict CSP), `_markEncWorkersBroken` flips every APNG encode to `_apngEncodeMain` (same pipeline on the main thread) and logs `ENC_WORKER_FALLBACK` to the diagnostic report. Without this, a blocked worker leaves those cells stuck at PROCESSING forever and export produces nothing.
- **`_encGate`/`_pumpEncQueue`** is the single shared priority queue both pipelines' heavy builds go through, sorted by DOM file order then by `QUEUE_FORMAT_ORDER`. It now runs up to `ENC_POOL_SIZE` jobs concurrently (`_encActive` is an array, not a single job) — still a small fixed bound, not unbounded, for the same memory-safety reason as the worker pool above.
- Settings persist to `localStorage` (key `stickerforge_studio_v1`) via `saveSettings`/`loadSettings`; this is separate from the user-facing Export/Import JSON feature — the two persistence paths are not guaranteed to carry the same fields, so check both when changing what state needs to survive a reload vs. an explicit export.
- **iMessage (dormant)** — `MSStickerSize` is a pick-one (small 300 / regular 408 / large 618 @3x; the system downscales). If re-enabled, it is a single output with a 3-value size picker (`it.settings.imessageSize`), built through the generic machinery like any other cell.

### `docs/pipeline-logic.md`

A detailed (Traditional Chinese) deep-dive into the GIF and TGS pipelines, written by cross-checking three parallel sub-agent extractions against the source. It's a useful reference for pipeline internals and historical known-issues, but **line-number references inside it drift** (it says so itself) and some of the issues it lists have since been fixed by later commits (e.g. Export/Import losing TGS settings, APNG duplicate-frame dedup, LINE's dedicated 270 canvas were all called out as gaps there and have since landed) — verify against current code rather than trusting it as ground truth.

### `docs/DESIGN.md`

The canonical design-system reference for this app's own UI — the "BatchFrame Design System" (colors, type scale, components, spacing) reverse-engineered from the CSS custom properties and class rules in `index.html`'s `<style>` block (`--paper`, `--ink`, `--accent`, `.bf-btn`, `.cell`, etc.). Treat it as the default `design.md` for any future design work on this app; cross-check against `index.html` directly for pixel-level detail it doesn't call out.

## Licensing

GPLv3 (see `LICENSE`). Keep the license header in `index.html` intact when editing.
