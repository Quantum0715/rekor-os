<div align="center">

# Rekor/OS

### Browser-Based Multi-Object Detection & Tracking Workspace

**Detect · Track · Review · Export**

[![React](https://img.shields.io/badge/React-19-149eca?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![TanStack Start](https://img.shields.io/badge/TanStack_Start-SSR-ff4154?style=for-the-badge&logo=tanstack&logoColor=white)](https://tanstack.com/start)
[![TanStack Router](https://img.shields.io/badge/TanStack_Router-Routing-ff4154?style=for-the-badge&logo=tanstack&logoColor=white)](https://tanstack.com/router)
[![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-ff4154?style=for-the-badge&logo=reactquery&logoColor=white)](https://tanstack.com/query)
[![Vite](https://img.shields.io/badge/Vite-8-646cff?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Nitro](https://img.shields.io/badge/Nitro-Node_Server-00dc82?style=for-the-badge&logo=nuxtdotjs&logoColor=white)](https://nitro.build/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Radix UI](https://img.shields.io/badge/Radix_UI-Primitives-161618?style=for-the-badge&logo=radixui&logoColor=white)](https://www.radix-ui.com/)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-Components-09090b?style=for-the-badge&logo=shadcnui&logoColor=white)](https://ui.shadcn.com/)
[![Lucide](https://img.shields.io/badge/Lucide-Icons-f56565?style=for-the-badge&logo=lucide&logoColor=white)](https://lucide.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)

<br/>

[![Transformers.js](https://img.shields.io/badge/Hugging_Face-Transformers.js-ffd21e?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/docs/transformers.js)
[![YOLOv10](https://img.shields.io/badge/Model-YOLOv10s_%2F_YOLOv10n-ef4444?style=for-the-badge)](https://huggingface.co/onnx-community)
[![ONNX](https://img.shields.io/badge/Format-ONNX-005ced?style=for-the-badge&logo=onnx&logoColor=white)](https://onnx.ai/)
[![COCO](https://img.shields.io/badge/Dataset-80_COCO_Classes-4b5563?style=for-the-badge)](https://cocodataset.org/)
[![WebGPU](https://img.shields.io/badge/Acceleration-WebGPU-7c3aed?style=for-the-badge)](https://developer.mozilla.org/docs/Web/API/WebGPU_API)
[![WebAssembly](https://img.shields.io/badge/Fallback-WebAssembly-654ff0?style=for-the-badge&logo=webassembly&logoColor=white)](https://webassembly.org/)
[![IoU Tracking](https://img.shields.io/badge/Tracker-IoU_Association-2563eb?style=for-the-badge)](#workflow)
[![HTML Canvas](https://img.shields.io/badge/Overlay-HTML5_Canvas-e34f26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/API/HTMLCanvasElement)
[![MediaRecorder](https://img.shields.io/badge/Browser_APIs-MediaRecorder_%7C_getUserMedia-0f766e?style=for-the-badge)](https://developer.mozilla.org/docs/Web/API/MediaRecorder)

<br/>

*Rekor/OS is a privacy-first computer vision workspace for detecting, tracking, reviewing, and exporting objects in uploaded or live video — powered entirely inside the browser.*

</div>

---

## Table of Contents

- [Introduction](#introduction)
- [Key Features](#key-features)
- [Workflow](#workflow)
- [Workspace and Interface](#workspace-and-interface)
- [Tech Stack](#tech-stack)
- [Advantages](#advantages)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Privacy and Local Processing](#privacy-and-local-processing)
- [FAQ](#faq)
- [License](#license)

---

## Introduction

**Rekor/OS** is a browser-based computer vision workspace built for multi-object detection, tracking, and visual review. Designed with an analyst-focused interface, it allows users to analyze pre-recorded video clips, capture live camera feeds, or record new footage directly in the browser without uploading video data to an external server.

Under the hood, Rekor/OS runs **YOLOv10 ONNX** object detection models (`onnx-community/yolov10s` and `onnx-community/yolov10n`) via **Hugging Face Transformers.js**, paired with a lightweight **IoU-based Multi-Object Tracker** (`Tracker`). Every detected object is assigned a persistent session tracking ID, a smoothed bounding box, a majority-voted COCO class label, and a confidence score — ready for side-by-side inspection and export.

---

## Key Features

- **Three Input Modes:** Analyze uploaded video clips (`MP4`, `MOV`, `WEBM` up to `500 MB`), run real-time detection on a live camera stream, or record a new camera clip and process it immediately.
- **In-Browser YOLOv10 Inference:** Runs NMS-free YOLOv10 object detection locally across **80 COCO classes** at `640 × 640` model input resolution.
- **Hardware-Aware Acceleration:** Automatically selects **WebGPU** (`yolov10s` / `yolov10n`) on supported devices and gracefully falls back to worker-proxied **WebAssembly (WASM)** (`fp32` / `q8`) on constrained hardware.
- **Persistent Multi-Object Tracking:** Associates detections across frames using Intersection over Union (IoU), exponential box smoothing, confidence blending, and majority label voting to minimize label flicker.
- **Side-by-Side Forensic Review:** Compare the untouched original clip alongside the tracked canvas-annotated playback with smooth linear box interpolation between sampled frames and fullscreen support.
- **Live Camera Telemetry & Capture:** Monitor live inference FPS, object counts, and class breakdowns in real time, capture PNG stills, or record annotated WEBM video directly from the live canvas.
- **Structured Data & Video Exports:** Download frame-by-frame detection reports as **JSON** (`_tracks.json`) and annotated footage as **WEBM** (`_tracked.webm`).

---

## Workflow

Rekor/OS follows a deterministic, client-side pipeline from video ingestion to visual review and export:

```mermaid
flowchart LR
    A["1. Input Source<br/>Upload · Live Camera · Record"] --> B["2. Hardware Probe & Model Load<br/>WebGPU (yolov10s/n) or WASM (fp32/q8)"]
    B --> C["3. Frame Sampling & Inference<br/>Offscreen Canvas · 640×640 · YOLOv10 ONNX"]
    C --> D["4. Multi-Object Association<br/>IoU Matching · Label Voting · Box Smoothing"]
    D --> E["5. Review & Export<br/>Side-by-Side Playback · WEBM · JSON · PNG"]
```

### Step-by-Step Pipeline

1. **Input Selection & Model Preloading**
   - From the home workspace (`/`), choose **Upload Video** or **Start Live Video Detection** (`Live Camera` or `Record & Upload`).
   - Selecting a file or live option immediately triggers `preloadDetector()` during browser idle time so the model downloads in the background before processing begins.

2. **Hardware Detection & Model Initialization**
   - `loadDetector()` checks `navigator.gpu`, device memory, and CPU core count to pick the fastest compatible runtime in priority order:
     1. `onnx-community/yolov10s` (`webgpu` / `fp32`) — high-accuracy default on capable WebGPU devices
     2. `onnx-community/yolov10n` (`webgpu` / `fp32`) — lightweight WebGPU fallback
     3. `onnx-community/yolov10n` (`wasm` / `fp32`) — single-threaded worker-proxied WASM
     4. `onnx-community/yolov10n` (`wasm` / `q8`) — quantized WASM fallback
   - A `640 × 640` warm-up pass compiles shaders/kernels before the first real frame is processed.

3. **Frame Sampling & Detection**
   - **Uploaded / Recorded Clips (`/track`):** A hidden `<video>` element seeks through the clip (up to 240 sampled frames on WebGPU at `0.2s+` intervals, or up to 60 frames on WASM at `0.5s+` intervals), draws each frame onto a reusable offscreen `<canvas>`, and runs `detector.detect()`.
   - **Live Camera (`/live`):** Runs two decoupled loops — a `requestAnimationFrame` render loop for smooth `30 FPS` canvas compositing + box interpolation, and an async inference loop that feeds downscaled frames without blocking the UI thread.

4. **IoU Tracking & Stabilization**
   - Raw frame detections are passed to `Tracker.update()`:
     - Computes pairwise **Intersection over Union (IoU)** between active tracks and incoming detections and matches pairs greedily from highest IoU downward.
     - Smooths bounding box coordinates and confidence scores across frames (`alpha` smoothing factor).
     - Maintains a rolling label vote window (`majority()`) so transient misclassifications do not flicker on screen.
     - Coasts briefly across missed frames (`maxMisses`) before retiring exited objects.

5. **Synchronized Review & Export**
   - On `/track`, `detectionsAt(results, currentTime)` linearly interpolates bounding boxes between the two nearest sampled timestamps by track ID for smooth playback over the video.
   - Export structured detections as **JSON** or composite the video + bounding box overlay into a downloadable **WEBM** file.

### Processing Stages on `/track`

| Stage | Indicator | Description |
| :--- | :--- | :--- |
| **01 · Loading model** | Progress ring (`0–100%`) | Downloads/loads the YOLOv10 ONNX weights and processor from cache or Hugging Face Hub. |
| **02 · Analyzing frames** | Progress ring (`0–100%`) | Seeks through sampled video frames, runs object detection, and updates track IDs. |
| **03 · Framing detections** | Progress ring (`0–100%`) | Finalizes cached frame-by-frame detection tracks and prepares overlay synchronization. |
| **04 · Tracking successful** | Completion check | Unlocks the dual-player review workspace and export controls. |

---

## Workspace and Interface

Rekor/OS is organized into four focused routes, each built around a high-contrast dark analyst aesthetic (`#0B0B0C` canvas with `#FF5C00` telemetry accents and monospaced readouts):

| Route | Panel Name | Purpose & Key Capabilities |
| :--- | :--- | :--- |
| **`/`** | **Home & Session Chooser** | Landing workspace with toolchain overview, pipeline visualization, benchmark table, and interactive drag-and-drop upload / live session launcher (`VideoUpload`). |
| **`/track`** | **Tracking Workspace** | Displays the 4-stage processing tracker, side-by-side **01 · Original** vs. **02 · Tracked** synchronized video players, fullscreen toggles, per-class object counts, **Download Video (`.webm`)**, and **Download JSON (`.json`)**. |
| **`/live`** | **Live Camera Detection** | Real-time webcam detection canvas with smoothed bounding boxes, `LIVE` / `RECORDING` indicator, live **FPS** and **OBJ** counters, per-class pill breakdown, **Capture Frame (`.png`)**, and **Start/Stop Recording (`.webm`)**. |
| **`/record`** | **Record & Upload** | Camera recorder with live elapsed timer (`MM:SS`), instant clip preview, retake support, and one-click handoff into the `/track` pipeline. |

---

## Tech Stack

### Application & Interface

| Category | Technology | Role in Project |
| :--- | :--- | :--- |
| **Language** | TypeScript 5 | End-to-end type safety across routes, detector, and tracker modules |
| **UI Library** | React 19 | Component architecture, hooks, and concurrent rendering |
| **Framework** | TanStack Start | Full-stack SSR application shell with CSRF-protected server entry |
| **Routing & State** | TanStack Router & TanStack Query | File-based type-safe routing (`/`, `/track`, `/live`, `/record`) and query context |
| **Build & Server** | Vite 8 + Nitro (`node-server`) | Fast development server, client/SSR bundling, and Node.js production server |
| **Styling** | Tailwind CSS 4 + `tw-animate-css` | Utility-first dark forensic design tokens and custom keyframe animations |
| **UI Primitives** | Radix UI + shadcn/ui + Lucide React | Accessible component primitives, CVA variants, and crisp iconography |
| **Runtime & Tooling** | Node.js 22, ESLint 9, Prettier 3 | JavaScript runtime, static linting, and consistent formatting |

### Computer Vision & Media Pipeline

| Category | Technology | Role in Project |
| :--- | :--- | :--- |
| **ML Runtime** | `@huggingface/transformers` | Browser-side ONNX model loading, preprocessing, and inference |
| **Detection Models** | `onnx-community/yolov10s` & `yolov10n` | NMS-free YOLOv10 object detection at `640 × 640` resolution across 80 COCO classes |
| **Hardware Backends** | WebGPU & WebAssembly (WASM) | GPU-accelerated inference with automatic worker-proxied WASM fallback |
| **Tracking Engine** | Custom `Tracker` (`src/lib/tracker.ts`) | IoU association, coordinate/score smoothing, and majority-vote class stabilization |
| **Video & Camera** | `getUserMedia` + `MediaRecorder` API | Live camera capture and client-side WEBM video encoding |
| **Annotation Layer** | HTML5 `<canvas>` 2D API | Real-time bounding boxes, confidence labels, and composited video export |

---

## Advantages

- **Zero Server Upload & Full Privacy:** Video files, camera streams, and detection results stay inside your browser tab — nothing is uploaded to a backend.
- **No GPU Drivers or CUDA Setup:** Works directly in modern desktop and mobile browsers using WebGPU or WebAssembly.
- **Reduced Flicker via Tracking Layer:** Combines YOLOv10 detections with IoU matching, coordinate smoothing, and label voting instead of raw, jittery per-frame boxes.
- **Graceful Hardware Scaling:** Automatically adapts model size (`yolov10s` vs. `yolov10n`), backend (`webgpu` vs. `wasm`), and frame sampling density to match device capability.
- **Dual Comparison & Ready-to-Use Exports:** Side-by-side original vs. tracked inspection plus instant JSON, WEBM, and PNG downloads for reports, demos, or research notebooks.

---

## Getting Started

### Prerequisites

- **Node.js** `v20+` (recommended `v22`) and **npm**
- A modern browser with **WebGPU** or **WebAssembly** support (Chrome, Edge, Safari, or Firefox)
- Internet access on the first run to download and cache the YOLOv10 ONNX model files in the browser
- Camera permission if using **Live Camera** (`/live`) or **Record & Upload** (`/record`)

### Installation & Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/Quantum0715/rekor-os.git
   cd rekor-os
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

### Production Build & Start

```bash
# Build client and Nitro node-server bundle
npm run build

# Run the production Node.js server
npm start
```

### Additional Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts Vite dev server on `0.0.0.0:3000` |
| `npm run build` | Builds the production client and server output |
| `npm run start` | Runs the compiled Nitro server (`.output/server/index.mjs`) |
| `npm run lint` | Runs ESLint across the codebase |
| `npm run format` | Formats source files with Prettier |

---

## Project Structure

```text
rekor-os/
├── public/
│   ├── favicon.ico
│   └── rekor-os-logo.png              # Brand mark served locally
├── src/
│   ├── assets/
│   │   └── rekor-os-logo.png.asset.json
│   ├── components/
│   │   ├── VideoUpload.tsx            # Interactive session chooser & drag-and-drop uploader
│   │   └── ui/                        # Radix + shadcn/ui component primitives
│   ├── hooks/
│   │   └── use-mobile.tsx             # Responsive viewport hook
│   ├── lib/
│   │   ├── detector.ts                # YOLOv10 ONNX loader, WebGPU/WASM fallback & inference
│   │   ├── tracker.ts                 # IoU-based multi-object tracker with label voting
│   │   ├── tracker-store.ts           # In-memory File handoff between upload/record and /track
│   │   ├── transformers-ssr-stub.ts   # Server-side stub preventing SSR module-scope PRNG errors
│   │   ├── error-capture.ts           # Out-of-band server error capture utility
│   │   ├── error-page.ts              # Static fallback error HTML renderer
│   │   └── utils.ts                   # Tailwind class merge helper
│   ├── routes/
│   │   ├── __root.tsx                 # Root shell, fonts, metadata, and error/404 boundaries
│   │   ├── index.tsx                  # Home workspace (hero, toolchain, pipeline, comparison, footer)
│   │   ├── track.tsx                  # 4-stage video processing, side-by-side review & exports
│   │   ├── live.tsx                   # Real-time webcam detection, PNG capture & WEBM recording
│   │   └── record.tsx                 # Live clip recorder & handoff to /track
│   ├── router.tsx                     # TanStack Router initialization
│   ├── server.ts                      # SSR server fetch wrapper
│   ├── start.ts                       # TanStack Start CSRF & error middleware
│   └── styles.css                     # Tailwind CSS v4 theme tokens and animations
├── package.json
├── tsconfig.json
└── vite.config.ts                     # Vite, TanStack Start, Nitro node-server & SSR stub config
```

---

## Privacy and Local Processing

- **100% Client-Side Inference:** All frame decoding, canvas rendering, object detection, and IoU tracking run locally in the user's browser.
- **No Footage Uploaded:** Selected video files, camera frames, and generated detection JSONs are never transmitted to an application server. Closing or refreshing the browser tab clears in-memory session state.
- **Model Caching:** On first use, the browser fetches the YOLOv10 ONNX weights via Hugging Face Transformers.js and stores them in browser cache (`env.useBrowserCache = true`) for faster subsequent runs.

---

## FAQ

<details>
<summary><strong>1. What objects can Rekor/OS detect?</strong></summary>

Rekor/OS uses YOLOv10 models trained on the **COCO dataset**, supporting **80 common object categories** including people, cars, trucks, buses, motorcycles, bicycles, animals, and everyday objects.

</details>

<details>
<summary><strong>2. Does Rekor/OS upload my videos or camera feed to a server?</strong></summary>

No. All video processing and AI inference run locally inside your browser using WebGPU or WebAssembly. The only network request required is downloading the ONNX model files on first load (which are then cached by your browser).

</details>

<details>
<summary><strong>3. Do I need a dedicated GPU to use this app?</strong></summary>

No. If your browser supports WebGPU, Rekor/OS automatically uses GPU acceleration (`yolov10s` or `yolov10n`). If WebGPU is unavailable, it automatically falls back to WebAssembly (`wasm`) so it still runs on standard CPUs.

</details>

<details>
<summary><strong>4. What export formats are supported?</strong></summary>

- **Tracking Workspace (`/track`):** Annotated video (**WEBM**) and structured frame-by-frame detections (**JSON**).
- **Live Camera (`/live`):** Annotated still image (**PNG**) and recorded feed (**WEBM**).

</details>

<details>
<summary><strong>5. Why might some fast-moving or tiny objects be missed or lose their tracking ID?</strong></summary>

Detection and tracking depend on lighting, motion blur, resolution, occlusion, and COCO training classes. Because the tracker associates objects between sampled frames using IoU overlap, rapid movement or full occlusion can cause a new track ID to be assigned when the object reappears.

</details>

---

## License

There is currently **no `LICENSE` file** in this repository. All rights remain with the repository owner until an open-source license (such as MIT or Apache-2.0) is explicitly added.
