# 🛋️ ComfyBlanket

A cozy, no-nodes frontend for [ComfyUI](https://github.com/comfyanonymous/ComfyUI),
plus a set of on-device AI generators and a real video editor — all running
locally on your Mac.

**No nodes, no wires.** Pick a template, flip a few switches, type a prompt, hit
Generate.

> **Status: alpha.** The install is heavy and you will find rough edges. See
> [Known limitations](#known-limitations) before you start.

![ComfyBlanket](docs/screenshot.webp)

## Why I made this

I decided to make ComfyBlanket as a wrapper for ComfyUI on Mac to take advantage
of the M-series silicon. For that reason I wired in the LTX MLX version for the
quickest gens and best results. I want to make video and media with local AI and
get away from the cloud. This is an early attempt and I expect there to be a ton
of bugs. Please send me feature requests and bug reports as I iterate. Hope you
enjoy ComfyBlanket!

## What it does

**Generate** — each with a simple panel, no graph:
- **Image** — via ComfyUI, or on-device through MLX (FLUX.1 schnell, SDXL, and your own SD1.5/SDXL checkpoints)
- **Video** — LTX and Wan 2.2, including a native Apple Silicon MLX backend for LTX
- **Audio** — music and sound via ACE-Step
- **3D models** — through the online workflow catalog
- **LLM chat** — local models via `mlx-lm`

![Generating a clip on-device](docs/generate.webp)

*Generating a clip with LTX on MLX — the model runs on the Mac's own GPU, with
live per-step progress. No ComfyUI process involved.*

**Edit** — a real timeline editor, not a preview pane:
- Multi-track NLE with trimming, transforms, and blend modes
- Colour grading with a WebGL pipeline, Looks presets, and `.cube` 3D LUTs
- Text Studio with CapCut-style templates and full typography controls
- ML upscale and denoise (Real-ESRGAN)
- Import timelines from FCP7 XML / FCPXML
- AI clip tools: extend a clip, regenerate a range, or fill a gap between two
  clips by interpolating between their frames

![The video editor](docs/editor.webp)

*Right-click any clip for **Extend with AI** or **Retake range** — the generator
and the timeline are the same app, so a clip that's a beat too short gets
extended in place instead of regenerated from scratch.*

**Manage**
- Use your existing ComfyUI model library, or browse and install from Civitai,
  Hugging Face, ComfyUI-Manager, and OpenModelDB
- Import any ComfyUI workflow JSON and get a generated control panel
- Browse the official ComfyUI workflow template catalog in-app
- Gallery, projects, and six themes

## Requirements

| | |
|---|---|
| **OS** | macOS 15 (Sequoia) or newer |
| **Chip** | Apple Silicon (M-series). Intel Macs are not supported. |
| **RAM** | 16 GB minimum · 24 GB recommended · 32 GB+ for the largest video models |
| **Disk** | ~30 GB free for the engine and a first model. A full video setup can exceed 90 GB. |
| **Network** | Required on first run and whenever you install a model. |

Video generation is genuinely demanding. A short clip can take minutes, and the
larger models will not fit on a 16 GB machine. ComfyBlanket checks your
machine on first run and tells you if it's under spec — it won't stop you, but
it will say so before you spend an hour downloading.

> Development happens on macOS 26. Versions 15 and 16 are supported but not
> regularly tested — if you hit something on an older release, please
> [open an issue](https://github.com/CGAlchemist/ComfyBlanket-releases/issues), it's
> genuinely useful.

## Install

### From a release build

1. Download the latest `.dmg` from
   [Releases](https://github.com/CGAlchemist/ComfyBlanket-releases/releases).
2. Drag ComfyBlanket to Applications.
3. Open it.

Builds are signed and notarized by Apple, so it opens normally — no Gatekeeper
warning and no "Open Anyway" detour. Once installed, ComfyBlanket updates
itself: **Settings → About → Check**.

With no engine installed, the app runs in **demo mode** — the whole interface is
clickable and generation returns a placeholder, so you can look around before
committing any disk space.

## First run — what to expect

ComfyBlanket sets up its own engine on first launch, in its own directory
(`~/Library/Application Support/com.moviestudio.comfyblanket`). It does not
touch any system Python.

It will:
- install [`uv`](https://github.com/astral-sh/uv) (via the official installer script)
- create isolated Python environments for the engine and each on-device backend
- clone ComfyUI and the MLX pipelines
- download `ffmpeg` if your system doesn't have one
- download model weights from Hugging Face **only** for models you choose

This takes a while and uses real bandwidth. Nothing is installed outside the
app's own folder, and nothing is removed when you delete the app except that
folder.

## How it works

There are two ways a generation can run, and the app picks the better one for
what you asked for.

### 1. Through ComfyUI — any workflow, no graph

A ComfyUI workflow is just JSON — a flat map of nodes in "API format".
ComfyBlanket keeps that graph out of your way by default. Each **template**
pairs a frozen workflow with a small list of **controls** (toggle / slider /
text / select). A control declares which node input(s) it edits; the JSON is
patched behind the scenes and POSTed to ComfyUI.

```
Template ("Portrait")  =  frozen workflow JSON  +  control map
   control "Quality: High"    →  patches node "3".inputs.steps = 40
   control "Aspect: Portrait" →  patches node "5".inputs.{width,height}
   text box                   →  patches node "6".inputs.text
        │
        ▼   buildWorkflow(template, values)
   patched workflow JSON  ──POST /prompt──▶  ComfyUI (headless, hidden)
        ◀──WebSocket: progress + live preview──┘
```

This is what makes *any* workflow usable: import someone else's JSON, and
ComfyBlanket works out which inputs are worth exposing and builds a panel for
them.

Out of your way isn't the same as hidden. The live graph sits behind every
generation panel, and **See nodes** brings it forward — so you can check exactly
what's being run, or keep working without ever looking at it.

![The node graph behind a generation](docs/nodes.webp)

### 2. Straight to the GPU — MLX, no ComfyUI at all

This is the part I built the app for. Where a native Apple Silicon path exists,
ComfyBlanket skips ComfyUI, PyTorch, and the whole HTTP round trip, and drives
the model directly through [MLX](https://github.com/ml-explore/mlx) — Apple's own
array framework, running on the Mac's unified memory and GPU.

```
Your settings ──▶ Rust ──spawn──▶ MLX sidecar (Python)
                   ▲                   │
                   └── PROGRESS| ──────┘   per-step, straight from the denoiser
                       LOG|
                       RESULT| /path/to/clip.mp4
```

Each backend is a small script speaking a `PROGRESS| / LOG| / RESULT|` line
protocol over stdout, supervised from Rust. That's the whole interface — which
is why a backend can be swapped or added without touching the UI.

Running today on MLX: **LTX** video (including first/last-frame interpolation,
clip extend, and retake), **FLUX.1 schnell** and **SDXL** images, and local
**LLM chat**. Everything else falls back to path 1.

## Architecture

| Layer | Tech | Role |
|-------|------|------|
| Shell | **Tauri 2** (Rust) | native window, engine supervision, model management, hardware detection |
| UI | **React + TypeScript + Tailwind v4** | panels, editor, gallery (`src/`) |
| Engine | **ComfyUI** (Python) | headless on localhost, for workflow-based generation |
| On-device | **MLX** (Python sidecars) | LTX video, FLUX/SDXL images, `mlx-lm` chat — no ComfyUI |

## Privacy

- **No telemetry, no analytics, no account.** Nothing about your prompts or
  output leaves your machine.
- Network access is used for: downloading models and the engine, and searching
  model catalogues (Civitai / Hugging Face) when you open that screen.
- ComfyBlanket can scan your disk to find existing model libraries. By default
  it skips protected macOS folders and external volumes. Broader scanning is
  opt-in and gated behind Full Disk Access.

## Known limitations

- **Alpha.** Expect bugs. Please report them.
- Apple Silicon only.
- The first run downloads several gigabytes before anything is generatable.
- Video generation is slow and memory-hungry on 16 GB machines.
- The editor's **Voice** tab is UI-only; no text-to-speech engine is wired up yet.

## Roadmap

- [x] Template + control-map system and workflow patcher
- [x] Bundled, supervised headless ComfyUI engine
- [x] Shared model folder — use your existing ComfyUI library
- [x] Import any workflow JSON → generated control panel
- [x] On-device MLX backends (LTX video, FLUX/SDXL images, LLM chat)
- [x] Video editor with grading, text, LUTs, and ML upscale
- [x] AI clip tools — extend, retake, and gap-fill by frame interpolation
- [ ] Text-to-speech for the editor's Voice tab
- [ ] "LTX Tools" — every LTX capability as a one-click tile
- [x] Notarized, signed release builds
- [x] In-app auto-update

## Reporting bugs & feedback

Found a bug or have an idea? Please
**[open a GitHub Issue](https://github.com/CGAlchemist/ComfyBlanket-releases/issues)**.
That's the best way to reach me — it keeps things tracked and notifies me
directly, no email needed.

Helpful things to include: your Mac model and RAM, what you were generating, and
anything from the log panel.

## Credits & licence

ComfyBlanket is **proprietary software**, © 2026 CGAlchemist — see
[LICENSE](LICENSE). The application is free to download and use; the source is
not open.

It stands on a lot of other people's work, including
[ComfyUI](https://github.com/comfyanonymous/ComfyUI),
[MLX](https://github.com/ml-explore/mlx),
[ltx-2-mlx](https://github.com/dgrauet/ltx-2-mlx),
[mflux](https://github.com/filipstrand/mflux), and
[Tauri](https://tauri.app).

Models downloaded through ComfyBlanket carry **their own licences**, which are
not covered by this project's. Some restrict commercial use. Please check the
licence of any model before using its output commercially.
