# moirebench

Browser tool for designers: apply lo-fi effects (stippling, halftone dots, dithering, edge, ASCII, CRT) to images and video with live controls, then export PNG, JPG, WebP, SVG or WebM/MP4. One self-contained HTML file. Everything runs on your device.

## Files

| File | Purpose |
|---|---|
| `moirebench.html` | The whole app (HTML, CSS, JS, SVG logo). Open it directly or upload it anywhere static. |
| `social-preview.png` | 1200×630 image referenced by the Open Graph / Twitter tags. Upload it next to the HTML. |
| `src/` | Readable sources: `engine.js` (compute, runs in a Worker), `app.js` (UI, rendering, export), `style.css`, `template.html`. |
| `build.py` | Assembles `moirebench.html` and refreshes the CSP hashes. |
| `test/` | Headless-Chrome test scripts (development only). |
| `LICENSE`, `THIRD_PARTY.md` | MIT licence; third-party credits (none embedded). |

## Use

1. Open `moirebench.html` (double-click works; no server, build step or account needed).
2. Upload, drop or paste a .jpg, .png, .webp or .mp4 (Ctrl/Cmd+O).
3. Pick an effect on the left, adjust the sliders (type a number to go past a slider's range), then Export (Ctrl/Cmd+S).

Presets (`preset ↓` / `preset ↑`) save and restore settings only, never media. Settings autosave in `localStorage`; if storage is blocked the app says so and keeps working.

## Hosting

Upload `moirebench.html` and `social-preview.png` to any static host. Before publishing, set your real address so the metadata is correct:

```
python3 build.py https://your.host/path/
```

This rewrites the canonical URL, `og:url` and the absolute `og:image` / `twitter:image` URLs (they default to the placeholder `https://example.com/moirebench/`), and the Support link in `src/app.js` (`SUPPORT_URL`) should point at your own page.

## Content Security Policy and script hashes

The page ships a `<meta http-equiv="Content-Security-Policy">` that allows only: the one inline script and one inline style (by SHA-256 hash), `blob:`/`data:` images, `blob:` media and `blob:` workers, and nothing else (`connect-src 'none'`).

**Any edit to `src/engine.js`, `src/app.js` or `src/style.css` changes those hashes.** Re-run `python3 build.py`; it recomputes both hashes and rewrites the policy. If you hand-edit `moirebench.html` instead, the browser will refuse to run the changed script and the page will stay blank. Do not use inline `style="…"` attributes or `onclick=` handlers; the policy blocks them.

## Effects

| Effect | Notes | SVG |
|---|---|---|
| Stippling | Rotatable lattice of square marks sized by brightness. Regular or offset ("benday") rows, X/Y cell counts (or square cells), min/max width, threshold. Lattice is generated analytically over the rotated canvas bounds, so it covers edge to edge with no rounding gaps. | yes |
| Dots | Circular to rounded-square dots, step size, grid type/angle, corner radius (0 = square, 100 = circle), seeded noise. | yes |
| Dithering | Floyd–Steinberg, Atkinson, Sierra Lite, Bayer 2/4/8; luma or colour mode; 2–8 colour palette; pixel size. | yes (merged rects per colour) |
| Edge | Sobel, Prewitt or Laplacian, threshold, line thickness. | yes (merged rects) |
| ASCII | Editable ramp (light → dark), cell size, invert, border, ink/paper. | yes (real `<text>`) |
| CRT | Scanlines, RGB mask, curvature, bloom, noise, vignette. WebGL2 shader with a Canvas 2D fallback. | no (raster look) |

All effects share an "Image preprocessing" group (blur, seeded grain, gamma, black/white point), a Canvas Size control (long edge in px) and a Show effect toggle (preview only; exports always include the effect).

Preview renders a downscaled draft while a slider moves and a full-quality pass shortly after. Stale renders are cancelled. Compute runs in a Web Worker (built from a Blob; falls back to the main thread if workers are blocked).

## Exports

- PNG / JPG / WebP at 1×, 2×, 4× (quality slider for JPG/WebP). Vector effects re-rasterise the same shapes at the larger scale; pixel effects use exact nearest-neighbour scaling.
- SVG: `viewBox` equals the working canvas, single ink colour (or palette colours for dithering), no embedded raster, shapes identical to the preview. ASCII uses real text with per-glyph x positions; the monospace font is chosen by the viewer's system, so glyph shapes can differ slightly between machines.
- Video: WebM (and MP4 where `MediaRecorder` supports it) recorded in real time at 1× from the processed canvas, with progress and cancel.
- File names: `<original-name>-<effect>-<W>x<H>[-<scale>x].<ext>`, letters/digits/`_`/`-` only.

## Privacy and security

No network calls, analytics, API keys or accounts. Files are read with the File API and decoded locally. File names and text are only ever inserted as text, never HTML. Image files are checked by size, extension and magic bytes before decoding; presets are size-limited and fully validated before they replace the current state.

## Keyboard

Ctrl/Cmd+O upload, Ctrl/Cmd+S export, Ctrl/Cmd+Z undo, Ctrl/Cmd+Shift+Z (or Y) redo. Everything is reachable by keyboard.

## Known limitations

- Patterns, Distort, Displace, Bevel, Recolor, Scatter, Gradients, Slide and Stack are raster-only (PNG/JPG/WebP, no SVG). Cellular Automata also exports SVG.
- Slide and Stack animate through a "Time (0–1 loop)" slider; there is no built-in play button or animated export beyond the video path of the shared pipeline. They were written from control names only and are not copies of any other tool.
- These ten effects have been checked in Chrome only; the "More effects" external nav link is not included.
- Video export records in real time. If effect processing is slower than the video frame rate, frames are skipped (the count is reported) rather than the clip being slowed. WebM from `MediaRecorder` has no duration header, so some players show no length or cannot seek; re-mux with ffmpeg if needed. Audio is not recorded.
- MP4 input depends on the browser's codecs (H.264 is not available in every Chromium build). MP4 output depends on `MediaRecorder` support.
- Transparent PNG/WebP input is composited on white. EXIF orientation is applied by the browser decoder.
- WebGL (CRT) and Canvas 2D renderers use different noise hashes and slightly different bloom, so CRT output differs a little between them. GPU hashing is deterministic on one device but not guaranteed identical across GPUs.
- Dither/edge SVGs are pixel-rect paths: exact, but large for big canvases (export is refused above ~3M rectangles).
- Draft previews of Dithering coarsen the pixel grid on very large canvases to stay responsive; the full pass after release is exact.
- Seeded grain is defined on the buffer pixel grid, so draft previews (smaller buffer) show different grain from the full render; exports are always full quality.
- Canvas limit 40 MP for processing; export limit 16384 px per side and 120 MP.
- Where two touching marks share a diagonal edge (Stippling at ~100% width on a rotated grid) the browser's anti-aliasing can leave isolated pixels with up to about a third paper showing. The geometry itself has no gaps; this is rasteriser behaviour (measured worst case: 0 pixels above 35% paper over 32 angle/grid combinations).
- CRT at very large canvas sizes uploads a big texture and reads it back; with software WebGL (no GPU) a 4000 px frame stalled the page for about 1.5 s. Real GPUs are far faster, but it was not measured here.
- Tested only in Chrome (headless, software rendering). Firefox and Safari were not tested; see TEST_REPORT.md.
- The name has not been checked for trademark clearance and this README makes no claim of legal originality.


## Source
`source.zip` holds `build.py` and `src/` (engine, app, style, template). Run `python3 build.py` to rebuild `index.html`.

`liquid-type.html` is the Liquid Type Grid editor, embedded under Type. Its bundled Clipper library keeps its Boost licence notice (see THIRD_PARTY.md).
