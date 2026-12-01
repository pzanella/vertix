# Vertix

[![Live demo](https://img.shields.io/badge/demo-live-2dd4bf?style=flat-square)](https://pzanella.github.io/vertix/)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square)](LICENSE)

Turn a 16:9 video into 9:16, right in your browser. Vertix finds faces,
works out what kind of shot is on screen, and frames it the way an editor
would: a close shot of one speaker gets a comfortable chest-up crop, two
people sitting still get a stacked split-screen, and a wide shot (a crowd,
a pitch, a group on the move) or a shot with nobody in it is shown whole
instead of cropped by guesswork. A short lookahead makes every crop change
land on the exact frame of a cut in the source. Nothing is uploaded.
Everything runs on your machine.

![Vertix reframing a two-speaker conversation: the original 16:9 shot on the left, the live 9:16 stacked split it produces on the right](docs/demo.gif)

*Captured from Vertix's real output canvas, frame by frame, next to the
source, on the [`2-speakers-c.mp4`](#sample-clips) sample clip, sourced from
[Pexels](https://www.pexels.com/).*

## Why

A simple center-crop often cuts off the person who matters most, especially
with more than one person on screen. And footage with nobody in it at all
(a cutaway, an establishing shot) shouldn't be cropped by guesswork; it's
better left alone. Neither should a crowd: a grid of ten small faces loses
the scene. Getting this right comes down to a few smaller problems, solved
in order: find the faces, work out which of them matter, decide what kind
of shot this is, lay it out, move the crop smoothly instead of jittering on
every small gesture, and change it on the right frame.

**Finding faces** takes a real detector, not a guess based on color or
brightness. Vertix runs a small pretrained model
([UltraFace](https://github.com/Linzaer/Ultra-Light-Fast-Generic-Face-Detector-1MB),
MIT license, ~1.2MB) in Rust compiled to WebAssembly. It's a good small
model reused as-is, not one Vertix trained itself.

**Deciding who matters** means filtering out background people. Each face
gets a stable track ID, and a face has to be at least 35% of the largest
face's area and mostly inside the frame to count; someone far away in a
crowd, or half cut off at the edge, doesn't.

**Deciding the shot type** looks at how big the largest face is in the
frame. A close shot (one or two large people) is cropped; a wide shot
(faces small in the frame) or a shot with no face is shown whole, the 16:9
frame centred on a blurred copy of itself.

**Laying out** a close shot follows a few rules. One person fills the whole
9:16 frame. Several panes (a stacked split for two, a grid for more) are
used only for a still panel: people who have held still for a second, as
in an interview. A group that moves around is shown whole instead. With
three or more people, Vertix first tries to pick one active speaker (by
size, then by mouth motion).

**Moving the crop** relies on a dead zone that ignores small, ordinary
movement, plus a gentle glide toward any position that drifts far enough
to matter. In a still panel each pane's crop doesn't move at all while its
face stays near the centre. The result holds still through normal head and
body motion instead of constantly micro-adjusting.

**Changing on the right frame** needs to know the future. Vertix detects
hard cuts in the source and, with lookahead on, shows the video (and plays
the audio) a fraction of a second late, so the new crop is ready on the
exact frame of the cut instead of a few frames after it.

Running a face detector on every single frame is too slow for real-time
video, so Vertix only re-detects a few times a second. The crop itself is
still drawn straight from the video at full resolution on the GPU, with no
manual pixel copying.

## Features

- **Face-aware reframing** — a real face-detection model finds people;
  stable track IDs, size and visibility checks decide which of them count.
- **Shot-type aware** — close shots are cropped; wide shots (crowds,
  pitches) and shots with nobody in them are shown whole, on a blurred
  copy of the frame, instead of a grid of small faces or a guessed crop.
- **Panel layouts only for panels** — a stacked split or a grid only once
  the people in it have held still for a second; panes keep their seats
  (a face missing for up to 2.5 s keeps its pane) and follow track IDs,
  so they don't swap places.
- **Stable camera** — a dead zone plus smoothing means the crop only moves
  for a real, intentional reposition, not every small gesture; in a still
  panel the crops don't move at all.
- **Scene cuts and lookahead** — hard cuts in the source are detected in
  WebAssembly; with lookahead on, video and audio are delayed by a fraction
  of a second so the crop changes on the exact frame of the cut.
- **Smooth transitions** — layout changes inside a shot cross-dissolve
  between two crops of the live frame instead of cutting instantly.
- **Portrait sources shown as they are** — a video that is already
  vertical (for example from a phone, rotation included) is never
  stretched or cropped.
- **Built-in benchmark** — one button runs every sample clip with both
  WASM builds and exports JSON/CSV; see [Performance](#performance).
- **Live analytics dashboard** — frame callback rate, detection confidence,
  motion activity, frame interval, detection-worker latency, and main-thread
  stalls, each with a live trend chart.
- **Two views** — the original 16:9, or the reframed 9:16 — toggle at any
  time, even mid-playback.
- **Three ways to load a video** — drag and drop a local file (nothing
  leaves your browser), paste a direct video URL (MP4/WebM/Ogg), or paste
  an adaptive stream URL (HLS/DASH), all through [Shaka
  Player](https://github.com/shaka-project/shaka-player). No footage
  handy? Pick one of the six built-in [sample clips](#sample-clips) right
  from the app.
- **Live network telemetry** — for URL and stream sources, buffer health,
  estimated bandwidth, dropped/decoded frames, the active ABR variant,
  bytes downloaded, stalls, and quality switches, behind a button
  overlaid on the video itself.
- **Switch sources anytime** — a "Change source" control in the header
  drops back to the picker without a page reload.
- **Responsive layout** — works down to a phone-sized screen, with the
  analytics panel moving above the video and tucking away behind a toggle.
- **Face mesh (demo)** — an optional overlay that draws a face mesh on the
  recognised faces, in both views. Visual only; see [Face mesh
  demo](#face-mesh-demo).

## Architecture

The reframing logic and the web app around it are two separate things:

- **`src/core/`** is the reframe engine — face detection, tracking, the
  shot-type and layout decision, lookahead, smoothing, and the canvas
  render loop.
  It has **zero dependency on React** (or any UI framework): it's plain
  TypeScript that reads frames from an `HTMLVideoElement` and draws to an
  `HTMLCanvasElement`. It's written this way on purpose, so it can
  eventually ship as its own package and drop into any video player —
  including ones managed by something like Shaka Player or hls.js. It is
  not published to npm yet; today you use it from this repo. See
  [`src/core/README.md`](src/core/README.md) for the engine's own API, and
  [`docs/player-integration.md`](docs/player-integration.md) for a worked
  integration example.
- **`src/hooks/useWasmReframe.ts`** is a thin React adapter around the
  engine. It owns everything specific to *this app's* playback UI —
  loading a source (local file, direct URL, or HLS/DASH stream) via a
  [Shaka Player](https://github.com/shaka-project/shaka-player) instance,
  play/pause/seek, mute, the scrub bar — and mirrors both the engine's and
  Shaka's own state into React state for the components to render. The
  engine itself never knows Shaka exists; see
  [`docs/player-integration.md`](docs/player-integration.md).
- **`src/App.tsx`** and **`src/components/Player/`** are the actual UI:
  the source picker (upload / sample / URL), the canvas (with the network
  telemetry overlay on top of it), the transport bar, the live status
  badge, and the analytics dashboard with its trend charts.

Changing how the reframing decides what to show happens in `src/core/`.
Changing how the app looks or behaves as a web page happens in
`src/hooks/` or `src/components/`.

Face detection (the one genuinely expensive step in the pipeline) — both
the WASM inference and the pixel readback that feeds it — normally runs in
a Worker (`src/core/faceDetectionWorker.ts`, pre-bundled by
`npm run build:worker`), falling back to the main thread if the worker
doesn't prove itself ready in time. See [Known Limitations](#known-limitations)
for how that ended up taking a few attempts, and what's still unconfirmed
about this one.

## Project Structure

```
.
├── index.html                    # Vite entry point
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.js
├── public/
│   ├── favicon.svg
│   ├── samples/                    # Sample clips, served as static assets (see Sample Clips below)
│   │   └── posters/                  # Poster thumbnails for the sample picker
│   └── workers/                    # Generated by `npm run build:worker` (esbuild), gitignored
├── scripts/
│   ├── build-wasm.mjs              # Builds the SIMD and scalar WASM variants with wasm-pack
│   ├── build-worker.mjs            # Pre-bundles the detection and cut-trigger workers to public/workers/
│   └── compare-wasm-builds.mjs     # Checks that both WASM builds detect the same faces
├── src/
│   ├── main.tsx                    # React entry point
│   ├── App.tsx                     # Layout, file loading, player state
│   ├── core/                       # Framework-agnostic reframe engine (see src/core/README.md)
│   │   ├── VertixEngine.ts           # Detection loop, layout decisions, canvas rendering
│   │   ├── layoutEngine.ts           # Pure layout math: crop rects, dead zone, smoothing
│   │   ├── faceDetectionWorker.ts     # Runs WASM inference + pixel readback off the main thread
│   │   ├── wasmBuild.ts              # SIMD support probe; picks and imports the SIMD or scalar build
│   │   ├── audioActivity.ts          # Voice-activity signal from the video's own audio track
│   │   ├── tracking/                 # Face tracks, foreground filter, shot type, panel evidence, layout planner
│   │   ├── lookahead/                # Frame buffer, delay schedule, per-frame cut trigger, decision timeline
│   │   ├── bench/                    # Benchmark mode: recorder, stats, environment, report, clip runner
│   │   ├── index.ts                  # Public exports
│   │   └── wasm/                     # Generated by `npm run build:wasm`, gitignored
│   │       ├── simd/                   # wasm-pack output built with simd128 (wasm.js, wasm_bg.wasm, ...)
│   │       ├── scalar/                 # wasm-pack output built without SIMD
│   │       └── buildInfo.json          # Size in bytes of each .wasm, for the benchmark
│   ├── hooks/
│   │   ├── useWasmReframe.ts       # Thin React adapter: VertixEngine + Shaka Player
│   │   └── useBenchmark.ts         # Runs benchmark suites and keeps the report
│   ├── components/Benchmark/       # Gauge button, run/results panel, benchmark settings
│   └── components/Player/
│       ├── Canvas.tsx                 # <canvas> the video is drawn into, with an overlay slot
│       ├── Controls.tsx               # Play/pause/replay, mute, mode toggle, scrub bar
│       ├── Timeline.tsx               # Scrub bar (rendered inside Controls)
│       ├── LiveStatusPanel.tsx        # Small "Status: ..." badge
│       ├── SourceTabs.tsx             # Upload / Sample / URL source picker tabs
│       ├── SamplePicker.tsx           # Sample-clip card grid, with poster thumbnails
│       ├── sampleClips.ts             # Sample-clip list (files, posters, frame rates)
│       ├── UrlSourceInput.tsx         # Direct video / HLS / DASH URL input
│       ├── AnalyticsDashboard.tsx     # Live metrics sidebar panel
│       ├── LiveAnalyticsCharts.tsx    # Sparkline trend charts
│       ├── StreamHealthOverlay.tsx    # Network-telemetry button+panel overlaid on the video
│       ├── MetricSection.tsx          # Titled group of metric rows (dashboard + stream health)
│       ├── MetricRow.tsx              # One label/value metric line
│       └── dashboardFormat.ts         # Shared formatting/tone helpers
├── wasm/
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs                  # ReframeEngine: WASM entry points
│       ├── face.rs                 # Face detection, filtering, scoring
│       └── models/
│           ├── ultraface-slim-320.onnx  # Pretrained face detector (MIT)
│           └── ATTRIBUTION.md
└── docs/
    ├── architecture-pipeline.svg  # Diagram: frame processing pipeline
    ├── benchmark.md               # Benchmark mode: metrics, method, limits
    └── player-integration.md      # How to attach the engine to Shaka Player / hls.js / Video.js
```

## Prerequisites

- [Node.js](https://nodejs.org/) 20 or newer
- [Rust](https://rustup.rs/) stable
- [wasm-pack](https://rustwasm.github.io/wasm-pack/installer/) —
  `cargo install wasm-pack`

## Getting Started

```bash
npm install
npm run build:wasm    # compiles wasm/ twice (SIMD and scalar) into src/core/wasm/
npm run build:worker  # bundles the detection and cut-trigger workers to public/workers/
npm run dev           # starts the Vite dev server (http://localhost:5173)
```

`src/core/wasm/` and `public/workers/` are both generated and gitignored —
re-run `npm run build:wasm` after cloning or after changing anything in
`wasm/src/`, and `npm run build:worker` after that (it needs
`src/core/wasm/` to already exist) or after changing
`src/core/faceDetectionWorker.ts`. `npm run build` runs `build:worker`
automatically; `npm run dev` doesn't, the same as it doesn't re-run
`build:wasm` automatically either.

The face-detection model is bundled into the WASM file, so it's a few MB
(around 5MB, ~2MB gzipped) instead of a few KB. There are two WASM files (see
[Browser Support](#browser-support)), but a browser only downloads one. That's the trade-off for
running real face detection fully in the browser instead of a much smaller,
cruder color-based guess.

## Sample Clips

`public/samples/` has six short clips so you can try Vertix without
hunting for your own footage, shown as a card grid (with poster
thumbnails from `public/samples/posters/`) on the Sample tab of the
source picker:

| File                 | Speakers | Audio | Duration |
| --------------------- | :------: | :---: | -------: |
| `1-speaker.mp4`       | 1        | no    | ~35s     |
| `2-speakers-a.mp4`    | 2        | yes   | ~16s     |
| `2-speakers-b.mp4`    | 2        | no    | ~10s     |
| `2-speakers-c.mp4`    | 2        | no    | ~10s     |
| `2-speakers-d.mp4`    | 2        | no    | ~8s      |
| `3-speakers.mp4`      | 3        | yes   | ~12s     |

`1-speaker.mp4` exercises the single chest-up crop, the four `2-speakers-*`
clips exercise the stacked split, and `3-speakers.mp4` exercises the grid
layout. None of them contains a cut; `node scripts/make-cut-clips.mjs`
builds test clips with known cuts from them. They're served straight from `public/`, so they also work as-is
once the app is deployed — no separate hosting needed.

Sourced from [Pexels](https://www.pexels.com/), free to use under the
[Pexels License](https://www.pexels.com/license/).

## Scripts

| Command               | Description                                          |
| ---------------------- | ----------------------------------------------------- |
| `npm run dev`          | Start the Vite dev server with hot reload              |
| `npm run build`        | Type-check, then build for production into `dist/`     |
| `npm run preview`      | Serve the production build locally                     |
| `npm run build:wasm`   | Rebuild the Rust crate with `wasm-pack` (SIMD and scalar builds) |
| `npm run compare:wasm` | Check that both WASM builds give the same detections (needs ffmpeg) |
| `npm run build:worker` | Rebuild the worker bundles with esbuild                 |
| `npm test`             | Run the unit tests (Vitest)                            |
| `npm run check:library` | Check that the library build contains nothing of the face mesh demo (after `build:worker`) |

## How It Works

![Vertix frame processing pipeline: a decoded video frame flows through pane smoothing, cross-dissolve, and canvas draw every rendered frame, while face detection, filtering, debounce, and layout decision run every Nth frame and feed new pane targets back into the smoothing step](docs/architecture-pipeline.svg)

1. `VertixEngine.attach(video, canvas)` starts a frame loop driven by
   `requestVideoFrameCallback`. With lookahead on (on by default with the
   SIMD WASM build, off with scalar; the dashboard has a switch) each decoded frame in 9:16 is copied into a
   short buffer and drawn a fixed delay later (a whole number of frames,
   about 0.2 s on desktop, 0.3 s on a phone), with the audio delayed by
   the same amount through Web Audio, so every frame's detection result is
   known before it is shown and a crop change lands on the exact frame of
   a source cut. With lookahead off, frames are drawn as they are decoded.
   The engine never touches the video's own playback (`.play()`, `.src`,
   `.currentTime`); it only reads frames and reacts to the element's own
   `play`/`seeking`/`loadedmetadata` events. Whatever's driving playback,
   whether this app's own controls or a media framework like Shaka Player,
   stays in full control.
2. Every few frames, a small (320×240) copy of the current frame is drawn
   to a hidden canvas, read back as pixels, and handed to the WASM face
   detector (`ReframeEngine.update_faces`, in `wasm/src/`) — normally in a
   dedicated Worker, with only the result (not this thread) waited on; a
   main-thread fallback exists if the worker doesn't check in ready in
   time. This runs the UltraFace model, removes overlapping boxes, and
   returns every detected face's position, size, and a couple of extra
   signals (how much the mouth area is moving, the model's own
   confidence).
   The same WASM call scores the frame against the previous one (a colour
   histogram and a coarse luminance grid) to detect hard cuts; with
   lookahead on, a cheap per-frame check triggers an immediate detection on
   the cut frame.
3. Faces get stable track IDs (`src/core/tracking/faceTracker.ts`), and only
   foreground faces count: at least 35% of the largest face's area and not
   cut off at an edge (`foregroundFilter.ts`). This is what keeps a stadium
   full of distant fans from being read as "50 speakers".
4. The shot type (`tracking/shotType.ts`) comes from the largest
   foreground face: at least 0.25 of the frame → close, under 0.15 → wide,
   no face → none; in between the shot keeps its type. The first detection
   after a cut decides at once; inside a shot a change has to hold for 1 s.
   Wide and none show the whole frame.
5. In a close shot, `tracking/layoutPlanner.ts` picks the layout: one
   person → a single chest-up crop; three or more → one active speaker if
   size, then mouth motion, can tell (`mainActiveSpeaker.ts`). Several
   panes (stacked for two, a grid for more) need panel evidence
   (`panelEvidence.ts`): the faces held still for 1 s. Without it, at the
   start of a clip and for about a second after each cut, the whole frame
   is shown. Layout changes are debounced, so a single misdetection doesn't
   flip the layout and back; after a hard cut the new layout applies at
   once.
6. Within a stable layout, each pane's crop only moves once its face has
   drifted past a dead zone, then glides toward the new position. In a
   still panel the crop stays put while the face stays inside the middle
   50% × 40% of its pane.
7. When the layout changes inside a shot, or the active speaker switches to
   someone on the other side of the frame, the engine cross-dissolves from
   the old framing into the new one instead of cutting instantly or
   panning. On a source cut it snaps, on the cut frame itself when
   lookahead is on.

## Performance

Vertix has a built-in benchmark. Load any video (a sample clip is fine), then
press the **gauge button** that appears at the right end of the header (on <https://pzanella.github.io/vertix/>, or on
`http://localhost:4173/` after `npm run build && npm run preview`), adjust the
warm-ups if needed, then press **Run suite**. It plays every sample clip from
start to end at normal speed in 9:16, once with the SIMD WASM build and once
with the scalar one (alternating which goes first, each switch followed by a
short unrecorded warm-up), then one 16:9 baseline run without detection. On a
browser without WebAssembly SIMD it runs the scalar build only. At the end the panel reopens on the
results, with JSON (environment + summary + raw samples) and CSV (raw samples)
downloads; the summary is also printed with `console.table`.

Keep the tab visible during the run and start from a freshly loaded page.
What each metric measures, how, and its limits (timer precision,
`requestVideoFrameCallback` support, warm-up) are in
[`docs/benchmark.md`](docs/benchmark.md).

Measured results (production builds: GitHub Pages or `build` + `preview`; sample
clips at 24–30 fps, default settings). They hold for these devices and
clips; run the suite on yours.

| | Desktop (Mac, 10 cores, Chrome) | Phone (Android, Nothing Phone (3a), Chrome) |
| --- | --- | --- |
| WASM call p50, scalar → SIMD | ~69–74 → ~40–49 ms (~1.5×) | ~165–173 → ~72–81 ms (~2.2×) |
| Skipped detections per clip, scalar → SIMD | 0 → 0 | 4–37 → 0 |
| Detection total p95, SIMD (v0.1.0) | — | ~110–125 ms |
| Detection rate | ~5 Hz | ~4.5–5.6 Hz (SIMD) |
| Dropped frames, 9:16 (v0.1.0) | 0 (built-in display) | 0–8 per run |
| Frames between a source cut and the crop change, lookahead off → on | 2–7 → 0 | 3–9 → 0 |

SIMD figures: 9 October 2026, before lookahead. Cut figures: the 25 fps
test clips with known cuts, October 2026; at 50 fps the change lands within
−2…+1 frames. With lookahead off the delay varies by device and run: a
frame-by-frame capture of v0.1.0 on desktop showed 1 frame late.
The phone drops about as many frames in 16:9 without detection, and does
not play 50 fps clips smoothly with any setting. Details and the shot-type
results are in [`docs/benchmark.md`](docs/benchmark.md).

## Browser Support

Vertix needs `requestVideoFrameCallback` (Chromium 83+, Safari 15.4+,
Firefox 132+) and WebAssembly.

The face detector ships as two WebAssembly builds of the same code:

- a **SIMD** build, compiled with WebAssembly SIMD (`simd128`), used when the
  browser supports it: Chrome and Edge 91+, Firefox 89+, Safari 16.4+
  (iOS/iPadOS 16.4+), and current Chromium-based Android browsers;
- a **scalar** build, used everywhere else.

The app checks SIMD support at start-up with `WebAssembly.validate` on a
tiny SIMD module and loads only the matching build, in the detection worker
and in the main-thread fallback alike. Both builds return the same
detections; `npm run compare:wasm` verifies that on the sample clips. The
benchmark records which build ran (see [`docs/benchmark.md`](docs/benchmark.md)).

The whole-frame view (wide shots, shots without faces) draws the 16:9 frame
over a blurred copy of itself. Browsers that ignore canvas `filter` blur
(Safari today) show black bands above and below instead.

## Face mesh demo

The dashboard's **Face mesh (demo)** switch draws a face mesh over the
recognised faces, for presentations. It is part of the demo app
(`src/features/faceMesh/`), not of the library: the library only offers
generic hooks (see [`src/core/README.md`](src/core/README.md)), and nothing
Vertix decides depends on the mesh.

- **What runs**: [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker)
  (`@mediapipe/tasks-vision` 1.1.1, CPU, one face per crop) in its own
  worker, on a square crop around each confirmed foreground face of every
  detection tick (at most 3, largest first).
- **Smoothness**: each mesh point is interpolated between the two ticks
  around the frame on screen. To have the next tick's mesh in time, the
  switch raises the lookahead on desktop to tick interval + mesh latency +
  one frame + 30 ms (about 0.35 s), measured, not fixed. Without enough
  lookahead (lookahead off, 16:9, phones) the mesh moves in steps. It is
  never interpolated or held across a scene cut.
- **Turned heads**: the model finds no mesh beyond about 80° of head turn.
  The last mesh is held for 0.5 s, then fades out over 0.25 s; a new mesh
  fades in over 0.15 s.
- **Loading**: nothing is downloaded until the switch is first turned on;
  then about 7.5 MB gzip (the SIMD WASM and the model), from this site
  only. If loading takes more than 30 s or fails, the switch shows the
  reason and Vertix keeps running as before.
- **License**: Apache 2.0 for the library and the model; see
  [`public/face-mesh/NOTICE`](public/face-mesh/NOTICE).

### Privacy and the Content Security Policy

MediaPipe Tasks [sends usage metrics to Google](https://developers.google.com/edge/mediapipe/solutions/tasks#mediapipe_tasks_privacy_notice):
`@mediapipe/tasks-vision` 1.1.1 posts them to `odml.pa.googleapis.com`
every 60 seconds. Vertix stops that in two layers:

1. **The page** has a Content Security Policy (a `<meta>` tag in the
   production build): scripts, styles, fonts, images and workers come from
   this site only. Media and connections also allow `https:`, so a stream
   URL you paste (Shaka loads manifests and segments with `fetch` and plays
   them through `blob:` MSE URLs) keeps working.
2. **The face mesh worker** has a stricter policy of its own,
   `connect-src 'self'`: it is created from a `blob:` URL inside a hidden
   page, [`public/face-mesh/host.html`](public/face-mesh/host.html), and so
   inherits that page's policy rather than the app's. A network guard in
   the worker also stops any request to another origin before it is made;
   the dashboard shows how many it stopped.

The app's fonts are self-hosted, so with the switch on the page makes no
request outside this site except the video URLs you load yourself.
`node scripts/check-face-mesh.mjs` checks this in Chrome.

## Known Limitations

**Face detection runs in a Worker**, shared across every `VertixEngine`
instance on the page. The main thread only resizes the frame to the
detector's input size via `createImageBitmap()` (browser-internal, doesn't
block JS) and hands the result over — even the pixel readback
(`drawImage`+`getImageData`) that used to run on the main thread now
happens inside the worker. Falls back to running both synchronously on the
main thread if the worker can't be built, errors, or doesn't report ready
within `WORKER_READY_TIMEOUT_MS` (4s) — and that fallback isn't just a
startup check: a crash discovered well after the worker reported ready
(not just an initial-load failure) is recovered from the same way, via
`getSharedDetectionWorker`'s `fail()`.

Getting there took a few rounds. Vite's own worker-bundling hung
indefinitely with no error for this specific file — fixed by pre-bundling
the worker with esbuild instead (`scripts/build-worker.mjs`, served as a
plain static file). After that, the worker still hung, but only when
created from the app's own code — never from a manual console call. Turned
out React StrictMode constructs two `VertixEngine`s per mount, and two
near-simultaneous `new Worker()` calls against the same script reliably
left one of them stuck forever. Fixed by making the worker a page-level
singleton (`getSharedDetectionWorker()`) instead of one per instance.

**Rapid layout changes could tear a frame**, found on chaotic press-scrum
footage: a second layout change landing mid-fade would snapshot an
already-blended frame instead of a clean one, compounding into visibly
torn panes. Fixed by cutting cleanly to the new layout instead of starting
a second fade on top of an unfinished one.

**Shot type and panels are visual guesses.** A group at medium distance
(largest face between 0.15 and 0.25 of the frame) is treated as close. A
group that moves while talking is shown whole rather than split (the
`2-speakers-b` sample is shown whole for this reason). A flash or a cut
inside an interview shows about a second of the whole frame before the
panes come back. Who is speaking is read from faces only: a voice-over or
an off-screen speaker can't be found.

**Active-speaker resolution.** Faces get stable track IDs, and small faces
behind (below 35% of the largest face's area) never count. Once 3 or more
foreground faces are tracked, a plain grid isn't trustworthy on its own — a
press-scrum bystander or a reporter holding a mic into frame reads the same
as a genuine multi-person conversation. The engine tries to lock onto a
single active speaker: first by who's clearly the largest face in frame
(works without audio), then by mouth motion if sizes are too close to call.
If no single speaker wins, the panes are used only with panel evidence;
otherwise the whole frame is shown.
Neither signal is a trained model — framing size and mouth motion are
proxies, not ground truth, and a large-but-silent bystander or an animated
talker can still fool it.

A second set of rules for 3+ faces (follow one main subject scored from
size, centre, stability and mouth activity; frame the group when it fits
in 9:16; a grid only for a still panel) is in `src/core/tracking/` behind
`MANY_FACES_RULES = "tracker"`. It is off by default: on a two-person news
interview with a recurring false third detection it made more layout
changes than the rules above.

This was tried at 2 faces as well and reverted: on a real interview clip,
the size check locked onto a reporter's mic-holding arm/shoulder (facing
away from camera) instead of the actual on-camera subject, and held the
crop there — facing away, subject not shown — for several seconds before
anything else won by enough margin to take the lock back. At 2 faces, a
plain split at least always keeps the real subject visible in their own
pane; a confidently-wrong single-speaker lock is strictly worse than that
trade, so this now only runs at 3+, matching the range it was originally
validated against. The same failure mode is still structurally possible
at 3+ — it just hasn't been observed there yet.

**Voice-activity detection depends on the `<video>`'s own audio track**
(`src/core/audioActivity.ts`), and degrades to "unavailable" — never
throws — if there's no audio track, the browser blocks `AudioContext`
before a user gesture, or the source is muted (videos autoplay with sound
when the browser allows it, and fall back to muted when it refuses
audible autoplay, until the viewer unmutes). Cross-origin
sources also read as silence unless the `<video>` element is marked
`crossOrigin="anonymous"`, which this app now sets for HLS/DASH sources
specifically (not plain progressive URLs, where an untested CORS setup
could break loading altogether). This is exactly why the size-based check
above doesn't need audio to work at all.

**Testing this live needs an actual foregrounded browser tab.** A `<video>`
fed through Shaka's `player.attach()` never fires `MediaSource`'s
`sourceopen` while the tab is backgrounded, independent of network, CORS,
or focus — so real playback can only be verified by hand, not through this
project's own browser-automation tooling.

## Rebuilding the WASM Module

If you change anything in `wasm/src/`:

```bash
npm run build:wasm
```

This runs `wasm-pack build --target web` twice, through
`scripts/build-wasm.mjs`: once with `RUSTFLAGS="-C target-feature=+simd128"`
into `src/core/wasm/simd/` and once without into `src/core/wasm/scalar/`,
each with its own Cargo target directory. It then checks that only the SIMD
build contains SIMD instructions and writes the binary sizes to
`src/core/wasm/buildInfo.json`. Vite emits each build as a separate chunk,
and `npm run build:worker` copies both `.wasm` files next to the worker.

## License

Copyright (c) 2026 Pietro Zanella.

Vertix is licensed under the [Apache License 2.0](LICENSE). See
[NOTICE](NOTICE) for attribution requirements.

The bundled face-detection model
([UltraFace](https://github.com/Linzaer/Ultra-Light-Fast-Generic-Face-Detector-1MB))
is also MIT-licensed; see
[wasm/src/models/ATTRIBUTION.md](wasm/src/models/ATTRIBUTION.md).

The face mesh demo's MediaPipe library and model are Apache-2.0-licensed
(Copyright Google LLC); see [public/face-mesh/NOTICE](public/face-mesh/NOTICE).
The fonts are from [Fontsource](https://fontsource.org) under the SIL Open
Font License 1.1.
