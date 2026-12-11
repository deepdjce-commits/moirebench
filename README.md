# moirebench

Browser tool for designers: apply lo-fi effects (stippling, halftone dots, dithering, edge, ASCII, CRT) to images and video with live controls, then export PNG, JPG, WebP, SVG or WebM/MP4. One self-contained HTML file. Everything runs on your device.

## Files

| File | Purpose |
|---|---|
| `moirebench.html` | The whole app (HTML, CSS, JS, SVG logo). Open it directly or upload it anywhere static. |
| `social-preview.png` | 1200×630 image referenced by the Open Graph / Twitter tags. Upload it next to the HTML. |
| `src/` | Readable sources: `engine.js` (compute, runs in a Worker), `app.js` (UI, rendering, export), `style.css`, `template.html`, and for Animate type `kin-core.js` (stroke font, layout, display list, camera), `kin-modes.js` / `kin-modes2.js` (the 23 modes), `kin-defs.js` (shared controls), `kin-run.js` (player, controls, exports). |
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

## Animate: kinetic type (1.6.0)

The **Animate** group in the left nav, next to Slide and Stack, holds 22 kinetic-type modes. They are built into the same app, so they reuse the exact same panel, sliders, export bar, undo/redo, presets, theme and routing as the image effects. They need no image: type text, pick a preset, press Pause/Play.

Every mode has: a multi-line text box (data only, never HTML; 600 characters, 12 lines), a Preset menu (6 to 8 original presets each), Randomise (stays inside the slider ranges, keeps readable contrast and a minimum letter size), Reset, Pause/Play (button, play bar or Space), a **Timeline length** (3 to 120 seconds, the length of one full loop; it also sets the exported video length, and Slide and Stack's loop length goes up to 120 s too), a light/dark "Picture theme", sections with small headings, a unit tooltip on every slider, a 5-slot palette (per-slot on/off, Invert, Flag palette), a Background colour, an aspect choice and a Transparent option for PNG/SVG/PNG sequence. Typed values beyond a slider's range are kept exactly in the settings and drawn clamped to about three times the slider span so a typo cannot freeze the tab.

Engine facts:

- **Type**: an original single-line stroke font (A–Z, 0–9 and common punctuation, drawn as strokes, lowercase maps to capitals) is built in. System fonts (sans, serif, mono) can be picked for **preview and raster export only**; they have no outlines here, so SVG is disabled for them.
- **Time**: a fixed 1/60 s timestep. The loop is the Timeline length (default 6 s); every motion speed is a whole number of cycles per loop, so the loop closes seamlessly. The status bar shows the loop length and frame count. Randomness is seeded and deterministic.
- **Physics modes** (Collision, Tick) re-run a deterministic simulation from frame 0 and fade/restart at the loop end. They are not mathematically seamless; Pile uses seeded placement instead of physics. Flash and Snap cut between lines on purpose.
- **3D modes** (Drum, Field, Banner, Strip, Layers, Hazard, Cord, Badge, Vessel) have Rotate X/Y/Z, Zoom, a Reset camera button and drag-to-orbit on the picture.
- **Performance**: 60 fps was measured in headless Chrome with a 30-character line in Drum; the preview resolution drops automatically (down to 40%) if frames take too long.
- **Photosensitivity**: Flash shows a permanent warning and has a limiter (3 flashes per second at most) that is on by default; Snap warns when Colour flash and Beats are both high.
- **Sharing**: "Copy settings link" puts the changed settings into the URL after `?s=` (`#/drum?s=...`). The link is validated like an imported preset; a bad link leaves your settings untouched.
- **Presets/JSON**: the usual `preset ↓/↑` buttons and the JSON export format save everything (schema 1); imports are validated (finite numbers only, size caps, hex colours, 600 characters of text) and a failed import changes nothing.

### Exports for the kinetic-type modes

| Format | What you get |
|---|---|
| PNG | Current frame at 1×, 2× or 4×; transparent when ticked |
| SVG | Current frame as real stroke paths (stroke font only; system-font letters are never included; Badge's picture is not included) |
| WebM / MP4 | One loop, 2, 3 or 5 loops at 24, 30 or 60 fps, recorded in real time with progress and Cancel; MP4 only where the browser's MediaRecorder supports it |
| GIF | Animated GIF (max 600 frames, so short timelines only) at up to 640 px, 24/30 fps cap, adaptive palette of at most 256 colours, infinite loop |
| PNG seq | Zip of numbered PNG frames (max 600 frames) at the chosen fps (store-only zip written in the page) |
| JSON | Versioned preset file |

Buttons that cannot work (SVG with a system font, WebM/MP4 where the browser cannot record) are disabled with a tooltip that says why.

### The 22 modes

Controls listed per mode are the mode's own; all modes also have the common controls above. The settings of the modes were designed for this project (the brief named panels, not parameters), so the names and ranges below are this project's own.

| # | Mode | Route | Own controls (sections: controls) | Presets |
|---|---|---|---|---|
| 1 | Drum | #/drum | Size; drum: Radius, Count (rings), Rotate, Offset; wave: Count, Speed, Latitude, Longitude, Ripple, X-scale, Y-scale; type: X-scale, Y-scale, Weight, Tracking; tweak: Rotate X, Rotate Y, Rotate Z; camera: Rotate X, Rotate Y, Rotate Z, Zoom | Classic, Slot reel, Barrel roll, Tight coil, Wobble drum, Top view, Sideways, Heavy |
| 2 | Field | #/field | grid: Columns, Rows, Tracking, Line space, Fill text; type: X-scale, Y-scale, Weight; wave: Speed, X-size, Y-size; amplitude: Z, Z offset, X, X offset, Y, Y offset, X-stretch, Y-stretch, Z-smooth; camera: Rotate X, Rotate Y, Rotate Z, Zoom; tweak: Rotate X, Rotate Y, Rotate Z | Ripple, Flat grid, Swell, Shear, Matrix, Poster, Single line |
| 3 | Bands | #/bands | Size; ribbons: Ribbon count, X-space, Y-space, Size, Offset; wave: Size, Speed, Wavelength, Slope, Text scroll; type: X-scale, Y-scale, Weight, Tracking | Classic, Calm, Heavy, Waterfall, Sheared stack, Tight, Thin lines |
| 4 | Spiral | #/spiral | Size; ribbon: Ribbon count, Size, Caps, No stripes; spiral: Start, Spacing, Radius, Spin; wave: Size, Count, Speed, Slope; type: X-scale, Weight, Tracking; camera: Rotate X, Rotate Y, Rotate Z, Zoom; tweak: Rotate X, Rotate Y, Rotate Z | Classic, Single arm, Triple, Naked type, Flat ends, Squirm, Tilted, Tight coil |
| 5 | Banner | #/banner | text: Type X, Type Y, Weight, Padding, Tracking; grid: Rows, Banner width, Banner height; wave: X-size, Y-size, Z-size, Offset, Speed, Row offset, Timing, Type & stripe adjust, No stripes; camera: Rotate X, Rotate Y, Rotate Z, Zoom; tweak: Rotate X, Rotate Y, Rotate Z | Classic, Still air, Gale, Flag stripes, Naked type, Cinema, Billboard |
| 6 | Lens | #/lens | rows: Rows, Hint, Tracking, Line space, Weight, X-scale; motion: Scroll speed, Matte, Mirror, Flip speed, Row flux, Type | Classic, Even rows, Deep lens, One way, No mirror, Soft centre, Bold |
| 7 | Steps | #/steps | type: X-scale, Weight, Tracking, Line space, No stripes, Gradient mode; grid: Rows, Mirror; wave: Length, Speed, Phase, Step depth | Cascade, Checker, Mosaic, Ticker, Sparkle, Pixel gradient, Mirror steps |
| 8 | Strip | #/strip | segments: Segment space, Segment count; type: Type height, Tracking, Type stroke; ribbon: Speed, Ribbon height, Stretch, Ribbon count, Spacing, Offset, Alternate, Scale, Twists, Gradient mode, No stripes, A-side colour, B-side colour, B-side / text colour; camera: Rotate X, Rotate Y, Rotate Z, Zoom; tweak: Rotate X, Rotate Y, Rotate Z | Classic, Slow twist, Corkscrew, Triple, Rainbow, Naked, Long |
| 9 | Layers | #/layers | Size; layers: Layer count, Layer spacing, Offset X, Offset Y, Scale step, Opacity step, Tint per layer; motion: Motion speed, Depth wobble; type: X-scale, Y-scale, Weight, Tracking; camera: Rotate X, Rotate Y, Rotate Z, Zoom; tweak: Rotate X, Rotate Y, Rotate Z | Classic, Extrude, Echo, Tunnel, Parallax, Flutter, Hairline |
| 10 | Hazard | #/hazard | tape: Stripe angle, Stripe width, Colour A, Colour B, Scroll speed, Tape width, Tape tilt, Edge style; type: Text size, Tracking, X-scale, Weight, Perspective, Wobble, Text; camera: Rotate X, Rotate Y, Rotate Z, Zoom; tweak: Rotate X, Rotate Y, Rotate Z | Classic, Flat tape, Barricade, Slow roll, Twisted, Red alert, Thin tape |
| 11 | Cord | #/cord | Size; cord: Anchor A X, Anchor A Y, Anchor B X, Anchor B Y, Slack, Gravity, Stiffness, Damping, Wind, Show cord, Tracking, Weight | Clothesline, Taut, Deep sag, Gusty, Vertical, Diagonal, Bouncy |
| 12 | Badge | #/badge | Main radius; strip: Text size, Strip width, Weight, Tracking; orbit: Orbits, Orbit radius, Tilt, Speed; tunnel: Rings, Depth, Spacing; ring: Radius, Count, Direction; gates: Gates, Gap, Size; spread: Fan-out, Angle; track: Path shape, Speed, Offset; image: Image size, Placement, Image opacity; colour: Ink; camera: Rotate X, Rotate Y, Rotate Z, Zoom; export: Tweak X, Tweak Y, Tweak Z | Seal, Atom, Tunnel, Gates, Fan, Figure eight, Dark, Squircle |
| 13 | Pile | #/pile | Amount, Auto-add (keep dropping), Avoid collisions; look: Min size, Max size, Max rotation, Weight, X-scale, Tracking, Seed | Classic, Slow heap, Big and few, Chaos, Neat, Storm, Heavy ink |
| 14 | Strips | #/strips | Size; strips: Strip height, Strip length, Tracking, X-scale; assembly: Assembly speed, Easing, Scatter, Seed, Ink, Colour set | Classic, Thick slats, Fine thread, Slow build, Explosive, Rainbow, Per strip, Linear |
| 15 | Snap | #/snap | timing: Beats per loop, Hold time; snap: Snap style, Strength, Colour flash, Size, X-scale, Weight, Tracking, Type, Seed | Classic, Fast cuts, Shaky, Rubber, Calm, Strobe-free, Big type |
| 16 | Flash | #/flash | Show warning in the preview, Limit flash rate (3 per second); timing: Flash by, Flashes per loop, Size, X-scale, Weight, Tracking; scenes: Scenes | Classic, Slow words, Letters, Mono, Pastel, Long hold |
| 17 | Burst | #/burst | style: Size, Outline weight, X-scale, Tracking, Fill, Outline, Shadow, Shadow offset; blast: Rays, Inner radius, Burst size, Ray jitter, Repeat, Shake, Seed | Classic, Whack, Soft pop, Night, Pink, Rapid, Big words |
| 18 | Collision | #/collision | Size, X-scale, Weight, Tracking, Drop interval, Seed; physics: Gravity, Bounce, Friction, Mass, Walls; debris: Fragments, Fragment size, Fragment life | Classic, Rubber, Lead, Moon, Shatter, No walls, Rain, Tiny |
| 19 | Tick | #/tick | type: Size, Weight, X-scale; clock: Hours, Show seconds, Time zone, Custom start (hh:mm:ss); physics: Gravity, Bounce, Friction, Mass, Walls; debris: Fragments, Fragment size, Fragment life | Classic, Digital, Hours only, Heavy drop, Bouncy, Confetti, Local clock |
| 20 | Vessel | #/vessel | style: Size, Radius, Weight, Tracking, Fill vessel, Outline, Inner rings; motion: Morph speed, Easing, Amplitude, Rotation; camera: Rotate X, Rotate Y, Rotate Z, Zoom; tweak: Rotate X, Rotate Y, Rotate Z | Classic, Pebble, Squircle, Jelly, Single ring, Whirl, Dense, Tilted |
| 21 | Gleam | #/gleam | Cycle random (new gleam each loop), All the sliders (also vary the look); style: Size, X-scale, Weight, Tracking, Base, Shade, Highlight, Gleam width, Gleam angle, Intensity, Metal shading; acceleration: Ease X1, Ease Y1, Ease X2, Ease Y2; scrub: Scrub by hand, Timeline | Chrome, Gold, Neon, Quick flash, Slow sweep, Upright, Steep |
| 22 | Thrust | #/thrust | text: Size, X-scale, Weight, Tracking; style: Trail copies, Trail spacing, Streak length, Lean in motion, Type, Trail; acceleration: Ease X1, Ease Y1, Ease X2, Ease Y2, Hold, Seed | Classic, Launch, Smooth glide, Overshoot, Ghosts, Lean, Park |

Default texts and preset names are invented for this project.

### Kinetic-type limitations

- Only Chrome (headless, software rendering) has been tested. Firefox and Safari were not.
- Cord's end points are set with sliders; they cannot be dragged on the picture yet.
- Collision and Tick are deterministic but only loop by fading and restarting; very long texts in Collision make the physics step slower.
- Gleam's "Cycle random" and "All the sliders" toggles change the look every loop in the live preview; exports use the first loop's values.
- Video is recorded in real time from the canvas, so a 5-loop export takes 30 s. Quality depends on the browser's encoder.
- GIF colours are an adaptive palette taken from a few frames; gradients can band.
- The stroke font is a single weight with only capitals; accents and non-Latin scripts are drawn as a box. Use a system font for preview of those.
- The photosensitivity limiter is a safeguard, not a certification; the tool does not claim to meet any accessibility standard for flashing content.
- This README makes no claim that the code is bug-free or legally original.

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
