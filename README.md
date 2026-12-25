<div align="center">

<img src="public/assets/aistudio/Rekor_OS_Cybersecurity_Banner_f641a894.png" alt="Rekor/OS Banner — Detect | Track | Analyse" width="100%" />

<br/>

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

Rekor/OS runs a complete, zero-backend computer vision pipeline inside your browser—from video capture or upload to YOLOv10 inference, IoU tracking, and export.

### End-to-End System Flow

```mermaid
flowchart TD
    Start["Home Session Chooser (/)"] -->|"Upload Video (MP4 / MOV / WEBM)"| Store["In-Memory File Handoff (trackerStore)"]
    Start -->|"Record Live Clip (/record)"| Rec["MediaRecorder Capture & Preview"]
    Rec -->|"Track / Detect"| Store
    Start -->|"Live Camera (/live)"| LiveCam["getUserMedia Stream"]

    Store --> TrackPage["Tracking Workspace (/track)"]
    Start -.->|"Background Idle Preload"| Probe

    TrackPage --> Probe["Hardware Probe & Model Loader (detector.ts)"]
    LiveCam --> Probe

    Probe -->|"WebGPU (Capable Device)"| M1["onnx-community/yolov10s (fp32)"]
    Probe -->|"WebGPU (Low-End Device)"| M2["onnx-community/yolov10n (fp32)"]
    Probe -->|"CPU / No WebGPU Fallback"| M3["onnx-community/yolov10n (WASM fp32 / q8)"]

    M1 & M2 & M3 -->|"Warm-up 640×640 Pass"| ModeSplit{"Execution Mode"}

    ModeSplit -->|"Offline Clip (/track)"| Sample["Seek & Sample Frames<br/>(WebGPU: ≤240 frames @ 0.2s+ · WASM: ≤60 frames @ 0.5s+)"]
    ModeSplit -->|"Real-Time Stream (/live)"| DualLoop["Decoupled Dual Loops<br/>(rAF 30 FPS Render Loop + Async Inference Loop)"]

    Sample --> Infer["YOLOv10 Forward Pass (640×640)"]
    DualLoop --> Infer

    Infer -->|"Raw Boxes + Scores + Labels"| Tracker["IoU Multi-Object Tracker (tracker.ts)<br/>1. Pairwise IoU Greedy Match<br/>2. Exponential Box & Score Smoothing<br/>3. Rolling Majority-Vote Label Stabilization<br/>4. Short-Dropout Coasting"]

    Tracker -->|"Offline Output (/track)"| Review["Side-by-Side Original vs. Tracked Review<br/>+ Linear Box Interpolation"]
    Tracker -->|"Live Output (/live)"| LiveHUD["Live Annotated Canvas + FPS / OBJ HUD"]

    Review --> Export1["Export Annotated Video (.webm) & JSON Report (.json)"]
    LiveHUD --> Export2["Capture Still (.png) & Record Annotated Feed (.webm)"]
```

### Detailed Pipeline Stages

#### 1. Session Selection & Background Preloading
- Users start on `/` (`VideoUpload`), choosing either **Upload Video** (up to `500 MB`) or **Start Live Video Detection** (`/live` or `/record`).
- Selecting an input triggers `preloadDetector()` during browser idle time so model weights begin downloading and caching in the background before processing starts.

#### 2. Hardware Probing & Automatic Model Selection
- `loadDetector()` inspects `navigator.gpu`, `navigator.deviceMemory`, and `navigator.hardwareConcurrency` and attempts backends in descending order of accuracy and speed:
  1. **`onnx-community/yolov10s`** (`webgpu`, `fp32`) — selected on capable WebGPU machines.
  2. **`onnx-community/yolov10n`** (`webgpu`, `fp32`) — selected on lighter WebGPU devices.
  3. **`onnx-community/yolov10n`** (`wasm`, `fp32`) — worker-proxied single-threaded WebAssembly fallback.
  4. **`onnx-community/yolov10n`** (`wasm`, `q8`) — quantized WebAssembly fallback.
- A `640 × 640` warm-up pass runs immediately after load so GPU shaders / WASM kernels are compiled before frame 1.

#### 3. Frame Extraction & Inference
- **Uploaded / Recorded Videos (`/track`):** A hidden `<video>` element seeks sequentially across calculated timestamps and draws each frame onto a single reusable offscreen `<canvas>` (avoiding per-frame allocations).
- **Live Camera (`/live`):** Two independent loops prevent UI stutter:
  - **Render Loop (`requestAnimationFrame`):** Draws camera frames and eases bounding boxes smoothly toward the latest target coordinates.
  - **Inference Loop (`async`):** Captures downscaled frames onto a reusable offscreen canvas and updates tracked targets continuously.

#### 4. IoU Tracking & Stabilization (`src/lib/tracker.ts`)
- **IoU Association:** Matches incoming detections to existing tracks greedily by highest Intersection over Union (`iouThreshold`).
- **Coordinate & Confidence Smoothing:** Blends bounding boxes (`alpha`) and confidence scores (`0.6 * prev + 0.4 * curr`) to eliminate box jitter.
- **Majority Label Voting:** Stores a sliding vote window (`voteWindow`) per track so labels remain stable even if a single frame misclassifies an object.
- **Dropout Coasting:** Keeps tracks alive briefly (`maxMisses`) during short occlusions before retiring exited objects.

#### 5. Review, Interpolation & Export
- On `/track`, `detectionsAt(results, video.currentTime)` linearly interpolates bounding box coordinates between neighboring sampled timestamps by track ID.
- Users can compare **01 · Original** and **02 · Tracked** side-by-side, inspect per-class counts, and export either a composited **WEBM** video or a structured **JSON** report (`_tracks.json`).

### Processing Stages on `/track`

| Stage | Indicator | What Happens |
| :--- | :--- | :--- |
| **01 · Loading model** | Progress ring (`0–100%`) | Fetches or loads cached YOLOv10 ONNX weights and runs the warm-up pass. |
| **02 · Analyzing frames** | Progress ring (`0–100%`) | Seeks through sampled timestamps, detects objects, and assigns persistent track IDs. |
| **03 · Framing detections** | Progress ring (`0–100%`) | Finalizes the cached frame-by-frame track timeline for smooth playback interpolation. |
| **04 · Tracking successful** | Completion check | Unlocks the side-by-side comparison workspace and download buttons. |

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

### 1. What kinds of objects can Rekor/OS detect?
**Answer:** Rekor/OS uses YOLOv10 ONNX models (`yolov10s` and `yolov10n`) trained on the **COCO dataset**, enabling detection across **80 common object classes** including people, cars, trucks, buses, motorcycles, bicycles, animals (dogs, cats, birds), and everyday items.

### 2. Does Rekor/OS upload my videos or camera stream to a server?
**Answer:** No. All video decoding, frame sampling, AI inference, and IoU tracking run **100% locally inside your browser**. No footage, frames, or detection reports are uploaded to any backend server. Closing or refreshing the tab clears all in-memory session files.

### 3. Do I need a dedicated GPU or CUDA setup?
**Answer:** No. Rekor/OS requires zero driver or CUDA installation. If your browser supports **WebGPU**, it automatically accelerates inference on your GPU; otherwise, it falls back seamlessly to **WebAssembly (WASM)** on your CPU.

### 4. Does it require an internet connection?
**Answer:** An internet connection is only needed the **first time** you load the detector so your browser can download the YOLOv10 ONNX model files via Transformers.js. Once downloaded, the weights are stored in browser cache (`env.useBrowserCache = true`) for much faster subsequent loads.

### 5. Which video formats and file sizes are supported?
**Answer:** The uploader accepts browser-playable video formats such as **MP4**, **MOV**, and **WEBM**, with a listed maximum file size of **500 MB**. Clips recorded directly via `/record` are captured as **WEBM**.

### 6. What export formats are available?
**Answer:**
- **Tracking Workspace (`/track`):** Export an annotated **WEBM** video (original footage composited with bounding boxes and labels) and a structured **JSON** report (`_tracks.json`) containing per-timestamp bounding boxes, labels, confidence scores, and track IDs.
- **Live Camera (`/live`):** Capture an annotated **PNG** still frame or record and download an annotated **WEBM** clip.

### 7. Why are some fast-moving or tiny objects missed, or why can a tracking ID reset?
**Answer:** Detection accuracy depends on lighting, motion blur, resolution, occlusion, and whether the object belongs to one of the 80 COCO classes. Because tracking links detections across sampled frames via IoU bounding-box overlap, heavy occlusion, rapid camera movement, or an object leaving and re-entering the frame can cause a new track ID to be assigned. Treat outputs as confidence-scored model predictions rather than absolute ground truth.

---

## License

There is currently **no `LICENSE` file** in this repository. All rights remain with the repository owner until an open-source license (such as MIT or Apache-2.0) is explicitly added.
