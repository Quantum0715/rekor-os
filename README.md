<div align="center">

# Rekor/OS

### Browser-Based Object Detection & Tracking

**Detect · Track · Review**

[![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![TanStack Start](https://img.shields.io/badge/TanStack-Start-ff4154?logo=tanstack&logoColor=white)](https://tanstack.com/start)
[![TanStack Router](https://img.shields.io/badge/TanStack-Router-ff4154?logo=tanstack&logoColor=white)](https://tanstack.com/router)
[![Vite](https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-Components-111827)](https://ui.shadcn.com/)
[![Radix UI](https://img.shields.io/badge/Radix-UI-161618)](https://www.radix-ui.com/)
[![Bun](https://img.shields.io/badge/Bun-Package_Manager-f9f1e1?logo=bun&logoColor=black)](https://bun.sh/)
[![Transformers.js](https://img.shields.io/badge/Hugging_Face-Transformers.js-ffd21e?logo=huggingface&logoColor=black)](https://huggingface.co/docs/transformers.js)
[![YOLOv10](https://img.shields.io/badge/Model-YOLOv10-ef4444)](https://huggingface.co/onnx-community)
[![ONNX](https://img.shields.io/badge/Model_Format-ONNX-005ced)](https://onnx.ai/)
[![COCO](https://img.shields.io/badge/Classes-COCO-4b5563)](https://cocodataset.org/)
[![WebGPU](https://img.shields.io/badge/Acceleration-WebGPU-7c3aed)](https://developer.mozilla.org/docs/Web/API/WebGPU_API)
[![WebAssembly](https://img.shields.io/badge/Fallback-WebAssembly-654ff0?logo=webassembly&logoColor=white)](https://webassembly.org/)
[![IoU Tracking](https://img.shields.io/badge/Tracking-IoU_Association-2563eb)](#technology-stack)
[![Browser Media APIs](https://img.shields.io/badge/Browser-MediaRecorder_%7C_getUserMedia-0f766e)](https://developer.mozilla.org/docs/Web/API/MediaRecorder)
[![Canvas API](https://img.shields.io/badge/Overlay-HTML_Canvas-e34f26)](https://developer.mozilla.org/docs/Web/API/HTMLCanvasElement)

[Open Rekor/OS](https://rekor-os.lovable.app)

</div>

Rekor/OS is a browser-based computer vision workspace for detecting and tracking objects in video. Analyze a video from your device or use a live camera, review visual detections, and export results—all with inference performed in the browser.

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Workflow](#workflow)
- [Workspace and Interface](#workspace-and-interface)
- [Technology Stack](#technology-stack)
- [Advantages](#advantages)
- [Getting Started](#getting-started)
- [Privacy and Processing](#privacy-and-processing)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [License](#license)

## Introduction

Rekor/OS combines an object detection model with a lightweight tracking layer to help users inspect video footage. It can analyze an uploaded clip, process a clip recorded from the camera, or detect objects in a live camera feed.

Detections include a label, confidence score, and bounding box. For processed clips, the workspace can associate detections between sampled frames and display a tracked review alongside the original video.

## Features

- Upload video files in MP4, MOV, or WEBM format (the upload screen lists a 500 MB maximum).
- Run object detection from a live camera feed.
- Record a camera clip and send it to the video-processing workspace.
- View detection boxes, labels, confidence scores, and tracking IDs.
- Compare the original clip with its annotated review.
- See live FPS and detected-object counts in camera mode.
- Capture a still image from the live feed as PNG.
- Export tracked detections as JSON and annotated video as WEBM.
- Use WebGPU when available, with a WebAssembly (WASM) inference fallback.
- Keep video analysis in the browser instead of uploading footage to an application server.

## Workflow

1. **Choose an input:** select an existing video, start the live camera, or record a clip first.
2. **Load the detector:** Rekor/OS loads the model in the browser. The first model load requires an internet connection.
3. **Analyze frames:** for an uploaded or recorded clip, the app samples frames and runs object detection locally.
4. **Associate detections:** a lightweight IoU-based tracker matches nearby detections between sampled frames and assigns session IDs.
5. **Review and export:** inspect the original and annotated video, then download the JSON detection report or tracked WEBM video.

The video workspace shows four processing stages: **Loading model**, **Analyzing frames**, **Framing detections**, and **Tracking successful**.

## Workspace and Interface

| Area | What it is for |
| --- | --- |
| **Home / Session chooser** | Start a live camera session, upload a clip, or choose the record-then-process flow. |
| **Tracking workspace** | Follow processing progress, compare original and annotated footage, review detections, and export results. |
| **Live camera** | View detections as the camera runs, monitor FPS and object counts, capture a PNG still, or record an annotated WEBM. |
| **Record and upload** | Record a camera clip, preview it, and send it to the tracking workspace for analysis. |

The interface is designed as a focused analysis workspace. Labels and bounding boxes are drawn over the video, while progress and status indicators show what the app is doing.

## Technology Stack

### Application and interface

| Layer | Technology |
| --- | --- |
| Language | TypeScript |
| UI | React 19 |
| Application framework | TanStack Start |
| Client-side navigation | TanStack Router |
| Development and build tool | Vite 8 |
| Styling | Tailwind CSS 4 |
| UI primitives | shadcn/ui-style components built with Radix UI |
| Package manager | Bun |

### Computer vision and media

| Layer | Technology |
| --- | --- |
| Model runtime | Hugging Face Transformers.js |
| Detection model | YOLOv10 ONNX models: `onnx-community/yolov10s` and `onnx-community/yolov10n` |
| Model input | 640 × 640 pixels |
| Detection categories | COCO object categories (80 classes) |
| Hardware acceleration | WebGPU when supported; WASM fallback |
| Tracking | Project tracker using Intersection over Union (IoU), label voting, and box smoothing |
| Video and camera | Browser MediaRecorder API and `getUserMedia` |
| Detection overlays | HTML Canvas API |

The detector selects a model and inference backend based on browser and device capabilities. Performance depends on the device, browser, video, and available acceleration.

## Advantages

- **Local video analysis:** video frames and detection results are processed in the browser rather than sent to an application backend.
- **Flexible inputs:** work with an uploaded clip, a live camera, or a newly recorded clip.
- **Clear visual review:** boxes, labels, confidence scores, and tracking IDs make detections easier to inspect.
- **Hardware-aware inference:** the app can use WebGPU or fall back to WASM.
- **Useful exports:** save structured detection data as JSON and annotated footage as WEBM.
- **No separate desktop installation:** use the web app in a supported modern browser.

## Getting Started

### Requirements

- [Bun](https://bun.sh/) installed on your computer.
- A modern browser. Camera features require camera permission.
- An internet connection for the initial model download.

### Run locally

```bash
bun install
bun run dev
```

Open the local address printed in the terminal.

### Create a production build

```bash
bun run build
```

## Privacy and Processing

Detection and tracking run in the user's browser. The application does not upload selected video files or per-frame detection results to an application backend. Model files are downloaded when needed, so an internet connection is required when the model is not already cached by the browser.

Camera access is requested by the browser and can be denied in browser settings. Captured or exported files are downloaded to the user's device.

## Project Structure

```text
src/
├── components/
│   └── VideoUpload.tsx       # Video selection and session chooser
├── lib/
│   ├── detector.ts           # Model loading and browser inference
│   ├── tracker.ts            # IoU-based object association
│   ├── tracker-store.ts      # Selected clip handoff to the workspace
│   └── transformers-ssr-stub.ts
└── routes/
    ├── index.tsx             # Home and session chooser
    ├── track.tsx             # Uploaded-video processing and review
    ├── live.tsx              # Live camera detection and capture
    └── record.tsx            # Record a clip, then process it
```

## FAQ

### What kinds of objects can Rekor/OS detect?

The configured YOLOv10 models use the 80 COCO object categories, such as people, vehicles, and common animals and objects. Detection quality depends on visibility, lighting, motion blur, and the model's training data.

### Does Rekor/OS upload my video for analysis?

No. Video inference and tracking run in the browser. The model itself may need to be downloaded the first time it is used.

### Does it need a GPU?

No. Rekor/OS uses WebGPU when available and can fall back to WASM. Inference speed varies by device and browser; WASM may be slower.

### Are tracking IDs guaranteed to identify the same object forever?

No. IDs are assigned by a lightweight tracker that matches detections across sampled frames. Occlusion, fast movement, missed detections, or an object leaving the frame can affect ID continuity.

### What can I export?

The tracking workspace exports a JSON report and an annotated WEBM video. Live camera mode can save a PNG still and a WEBM recording. CSV export is not currently listed as a supported option.

### Why are some objects missed or mislabeled?

Detection is not perfect. Small or obscured objects, poor lighting, motion blur, and low confidence can affect results. Treat the output as an aid for review, not as guaranteed ground truth.

## License

There is currently no `LICENSE` file in this repository. No open-source license has been specified, so do not assume permission to reuse, modify, or redistribute the project. Add a license file once the project owner chooses the terms.


