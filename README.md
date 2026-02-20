# Adaptive Video Streaming

A full-stack application that demonstrates **Adaptive Bitrate Streaming (ABR)** using the HLS (HTTP Live Streaming) protocol. Upload any video and the system automatically transcodes it into multiple quality levels; the browser-based player then switches between them in real time based on available bandwidth.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [How It Works — Step by Step](#how-it-works--step-by-step)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend](#backend)
  - [Frontend](#frontend)
- [API Reference](#api-reference)
- [HLS Output Layout](#hls-output-layout)
- [Quality Levels](#quality-levels)

---

## Tech Stack

| Layer    | Technology |
|----------|-----------|
| Backend  | Node.js, Express 5, TypeScript |
| Transcoding | FFmpeg via `fluent-ffmpeg` |
| File upload | Multer |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS |
| HLS playback | hls.js |

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Browser (Next.js)                │
│                                                     │
│  /upload  ──POST multipart/form-data──►  /stream/:id│
│  (upload page)                          (player page)│
└────────────────────┬────────────────────────────────┘
                     │  HTTP
                     ▼
┌─────────────────────────────────────────────────────┐
│              Express API  (port 3001)               │
│                                                     │
│  POST /api/video/upload                             │
│    │  Multer saves raw file → uploads/              │
│    │  Spawns FFmpeg jobs (async, non-blocking)      │
│    └► returns 202 + { videoId, streamUrl }          │
│                                                     │
│  GET /outputs/:videoId/master.m3u8  (static files)  │
│  GET /outputs/:videoId/video_*p/playlist.m3u8       │
│  GET /outputs/:videoId/video_*p/segment_*.ts        │
└────────────────────┬────────────────────────────────┘
                     │  FFmpeg
                     ▼
┌─────────────────────────────────────────────────────┐
│             File System  (outputs/)                 │
│                                                     │
│  outputs/                                           │
│  └── <videoId>/                                     │
│      ├── master.m3u8          ← HLS master playlist │
│      ├── video_1080p/                               │
│      │   ├── playlist.m3u8                          │
│      │   └── segment_000.ts … segment_N.ts          │
│      ├── video_720p/  …                             │
│      ├── video_480p/  …                             │
│      └── video_360p/  …                             │
└─────────────────────────────────────────────────────┘
```

---

## How It Works — Step by Step

### 1 — Upload

The user picks a video file (MP4, MOV, AVI, WebM) on the `/upload` page. The `VideoUploadForm` component sends a `multipart/form-data` POST request to `POST /api/video/upload`.

### 2 — Receive & queue

The Express backend receives the file through **Multer**, which saves it to `uploads/` and attaches its path to `req.file`. The controller:

1. Generates a unique `videoId` (UUID v4).
2. Calls `processVideoForHLS(inputPath, outputPath, callback)` **asynchronously** — processing starts immediately in the background.
3. Returns **HTTP 202 Accepted** right away with `{ videoId, streamUrl }` so the client is not blocked.

### 3 — Transcode (FFmpeg)

`video.service.ts` iterates over four target resolutions and launches a separate FFmpeg process for each one **in parallel**:

| Resolution | Video Bitrate |
|-----------|--------------|
| 1920×1080 | 4,500 kbps |
| 1280×720  | 2,500 kbps |
| 854×480   | 1,200 kbps |
| 640×360   |   800 kbps |

Each FFmpeg invocation:
- Scales the video to the target dimensions with `vf scale=w=…:h=…`.
- Re-encodes video as **H.264** (`libx264`) and audio as **AAC**.
- Splits the output into **10-second `.ts` segments** (`-hls_time 10`).
- Writes a per-variant `playlist.m3u8` (`-hls_playlist_type vod`).

Once **all four variants** have finished encoding, the service writes the top-level **master playlist** (`master.m3u8`) that lists every variant with its bandwidth and resolution. This is the file the player uses as its entry point.

### 4 — Serve

The Express app mounts its `outputs/` directory as a **static file server** at `/outputs`. Any `.m3u8` playlist and `.ts` segment can therefore be fetched directly over HTTP — no special streaming endpoint is needed.

### 5 — Play

The browser navigates to `/stream/<videoId>`. The Next.js page:

1. Initialises an **hls.js** instance and loads `http://localhost:3001/outputs/<videoId>/master.m3u8`.
2. After `MANIFEST_PARSED`, hls.js reads the available quality levels and starts with the best match for the current bandwidth (ABR mode, `currentLevel = -1`).
3. The player UI exposes **Auto** and each discrete quality level as buttons — clicking one locks `hlsInstance.currentLevel` to that index.
4. As network conditions change, hls.js automatically selects a higher or lower quality level by fetching the corresponding playlist and segments.

---

## Project Structure

```
Adaptive-video-streaming/
├── backend/
│   ├── src/
│   │   ├── app.ts                  # Express app setup, CORS, static files
│   │   ├── index.ts                # HTTP server entry point
│   │   ├── controllers/
│   │   │   └── video.controller.ts # Upload endpoint handler
│   │   ├── middleware/
│   │   │   └── multer.middleware.ts # Multer config (saves to uploads/)
│   │   ├── routes/
│   │   │   ├── index.ts            # Root router (/api)
│   │   │   └── video.routes.ts     # /api/video routes
│   │   └── services/
│   │       └── video.service.ts    # FFmpeg transcoding logic
│   ├── outputs/                    # Generated HLS files (git-ignored)
│   ├── .env                        # PORT=3001
│   └── package.json
│
└── frontend/
    ├── app/
    │   ├── page.tsx                # Home / landing page
    │   ├── upload/
    │   │   └── page.tsx            # Upload page
    │   ├── stream/
    │   │   └── [videoId]/
    │   │       └── page.tsx        # HLS player page
    │   └── components/
    │       └── VideoUploadForm.tsx # File-picker + upload logic
    └── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** 18 or later
- **FFmpeg** installed and on `PATH`
  - macOS: `brew install ffmpeg`
  - Ubuntu/Debian: `sudo apt install ffmpeg`
  - Windows: download from [ffmpeg.org](https://ffmpeg.org/download.html)

### Backend

```bash
cd backend
npm install

# Start in development mode (TypeScript watch + nodemon)
npm run dev
```

The API listens on **port 3001** (configurable via `backend/.env`).

### Frontend

```bash
cd frontend
npm install

# Start the Next.js dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

> **Note:** The frontend expects the backend at `http://localhost:3001`. Override this with the `NEXT_PUBLIC_API_URL` environment variable if needed.

---

## API Reference

### `POST /api/video/upload`

Upload a video file for HLS transcoding.

**Request** — `multipart/form-data`

| Field | Type | Description |
|-------|------|-------------|
| `video` | file | The video file to upload |

**Response** — `202 Accepted`

```json
{
  "success": true,
  "message": "Video upload initiated. Processing has started.",
  "videoId": "550e8400-e29b-41d4-a716-446655440000",
  "streamUrl": "/api/video/550e8400-e29b-41d4-a716-446655440000/master.m3u8"
}
```

Transcoding continues in the background after this response is returned. The `master.m3u8` file will become available once all four quality variants have finished encoding.

### `GET /outputs/:videoId/master.m3u8`

Fetch the HLS master playlist for the given video (served as a static file).

### `GET /outputs/:videoId/video_<height>p/playlist.m3u8`

Fetch a per-quality variant playlist (served as a static file).

---

## HLS Output Layout

```
outputs/<videoId>/
├── master.m3u8
├── video_1080p/
│   ├── playlist.m3u8
│   ├── segment_000.ts
│   └── segment_001.ts …
├── video_720p/
│   ├── playlist.m3u8
│   └── segment_*.ts …
├── video_480p/
│   └── …
└── video_360p/
    └── …
```

A simplified `master.m3u8` looks like:

```m3u8
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=4500000,RESOLUTION=1920x1080
video_1080p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720
video_720p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1200000,RESOLUTION=854x480
video_480p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
video_360p/playlist.m3u8
```

---

## Quality Levels

| Label | Resolution | Target bitrate | Use case |
|-------|-----------|----------------|----------|
| 1080p | 1920×1080 | 4.5 Mbps | High-speed broadband |
| 720p  | 1280×720  | 2.5 Mbps | Standard broadband |
| 480p  | 854×480   | 1.2 Mbps | Mobile / moderate connection |
| 360p  | 640×360   | 0.8 Mbps | Slow / congested network |

The hls.js player selects quality **automatically** in `Auto` mode and switches seamlessly between levels without interrupting playback.
