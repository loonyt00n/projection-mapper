# projection-mapper
Tool to work with projectors to map real world objects and selectively project on objects and also to observe and interact with objects in the physical 


# Spatial Projection Mapping Platform — Project Debrief & Architecture

An economical, offline-capable dual-path projection mapping system designed for middle-to-upper-middle-class Indian homes. The project prioritizes a practical, zero-compute physical calibration workflow first, while maintaining a unified data schema that supports remote 3D LiDAR simulation and real-time interactive camera physics in future tracks.

---

## 1. Core Hardware & Constraints

### Target POC Hardware: **EGate Atom 7X**
* **Native Resolution:** `1920 × 1080` (Full HD 1080p native; 4K input is downscaled)
* **Brightness:** 700 ISO Lumens
* **Throw Ratio:** `1.25:1` (e.g., at 2.0 m distance → 1.60 m × 0.90 m image; at 2.5 m → 2.00 m × 1.125 m)
* **Power:** Dual input (standard DC adapter + 72W USB-C PD `24V/3A` for portable testing)
* **Connectivity:** HDMI 2.1 ARC, USB, Wi-Fi 6, Bluetooth 5.4

### Mandatory Hardware Setup Rules
1. **Disable Auto-Keystone & 4P/6D Correction:** All electronic keystone and obstacle avoidance must be turned **OFF** (reset to `0`) so the projector passes warped content 1:1 without double-warping.
2. **No Wi-Fi Screen Mirroring for Calibration:** Always drive the projector via **HDMI** (for calibration/live preview) or **USB drive** (for offline H.264 MP4 `yuv420p` playback) to prevent compression artifacts and scaling drift.

---

## 2. Key Architectural Decisions & Pivots

1. **Direct On-Site Calibration First (Deferring Scaniverse/LiDAR):**
   * *Initial thought:* Scan every room with iPhone Pro LiDAR (Scaniverse/Polycam) and simulate in 3D before projecting.
   * *Pivot:* Since you must physically visit the room to scan it anyway, direct live calibration (similar to *Lazy Lighting* / *ILW Light Mapper*) is significantly faster and simpler—using the projector itself as the measuring instrument.
   * *Result:* Scaniverse/3D simulation was moved to **Track 2** for remote pre-sales and mount planning when physical site access isn't available.

2. **Custom Open-Source Pipeline Over Forking Live VJ Apps:**
   * Forking real-time performance tools like *MapMap* or *Splash* introduces massive Qt/C++ overhead and live-show UIs without offering offline baking.
   * Instead, the system is built as a lean custom pipeline using **Python + OpenCV + NumPy + FFmpeg** (desktop/offline baker) and **HTML5/CSS `matrix3d()`/SVG** (phone-only PWA).

3. **Phone-Only Standalone Deployment (No Laptop Required):**
   * Because Electron cannot run on iOS and iOS cannot run local Python/Node servers in the browser, the live calibration and playback experience was ported into a **single-file, offline-installable iPhone PWA** (`index.html`, `manifest.json`, `sw.js`).
   * The phone connects directly to the EGate Atom 7X via a **USB-C to HDMI adapter**.

---

## 3. Unified 3-Track System Architecture

All three tracks share a single **Scene Project Bundle** (`project.json` v1.1) and the same `1920×1080` coordinate space.

| Track | Purpose | Calibration / Input | Output / Playback | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Track 1: On-Site Static & Video Mapping** | Fast, zero-compute room mapping on painted walls | Live 2D multi-surface corner-pinning + global obstacle masks | Offline baked `1920×1080` MP4 via FFmpeg **or** live HDMI via Python/PWA | **Built & Ready** |
| **Track 2: Remote 3D Simulation** | Pre-sales quoting & mount planning without site access | Scaniverse / Polycam `.OBJ`/`.GLB` mesh + virtual projector SKU catalog | Virtual frustum preview + exported STMap EXR / calibration JSON | **Deferred (Phase 2)** |
| **Track 3: Real-Time Interactive Physics** | Surfaces that react live to hands, bodies, or physical objects | Camera-to-projector homography (`H_cam_to_proj`) + iPhone RGB/LiDAR contours | Live `1920×1080` Matter.js / WebGL physics canvas (<100 ms latency) | **Spec Defined (Hook Reserved)** |

---

## 4. Shared Data Contracts

### A. Scene Project Bundle (`project.json` v1.1)
Supports unlimited independent surfaces (`surfaces[]`), per-surface media assignments (image or looping video), a global feathered obstacle mask, and a reserved `interactive` block for Track 3.

```json
{
  "schema_version": "1.1",
  "projector": {
    "sku": "egate_atom_7x",
    "resolution": [1920, 1080],
    "throw_ratio": 1.25
  },
  "surfaces": [
    {
      "id": "surface_1",
      "label": "S1",
      "dst_corners_px": [[120, 100], [900, 100], [900, 620], [120, 620]],
      "H_content_to_proj": [[1, 0, 0], [0, 1, 0], [0, 0, 1]],
      "media_path": "media/hero_loop.mp4"
    }
  ],
  "calibration": {
    "mode": "multi_surface_2d",
    "obstacle_mask_png": "masks/global_mask.png",
    "feather_px": 3
  },
  "interactive": {
    "enabled": false,
    "sensor_type": null,
    "H_cam_to_proj": null,
    "transport": "websocket://localhost:8765",
    "physics_engine": "matter_js"
  }
}
```

### B. Track 3 Real-Time WebSocket Payload (`websocket://localhost:8765`)
To keep end-to-end latency under **100 ms**, the iPhone sensor sends only simplified convex hulls/contours (8–24 vertices via Douglas-Peucker, <1 KB/frame) in normalized `[0..1]` camera space (`cam_norm`):

```json
{
  "t": 1735600123456,
  "seq": 4821,
  "frame": [1920, 1080],
  "space": "cam_norm",
  "bodies": [
    {
      "id": 1,
      "kind": "hand",
      "pts": [[0.42, 0.51], [0.45, 0.48], [0.49, 0.53], [0.44, 0.58]],
      "vel": [0.12, -0.04],
      "touch": true
    }
  ]
}
```
* **Optical Feedback Mitigation:** Use MediaPipe/AI segmentation (ignores light flashes) or IR-pass filtering in future permanent installs so bright animated projections don't trigger false motion detection.

---

## 5. Implemented Components

### A. Desktop / Laptop Pipeline (`track1_mapper.py`)
* **`calibrate`**: Fullscreen `1920×1080` HDMI calibrator supporting multiple color-coded surfaces (`N` new, `TAB` cycle, `D` delete) and global black obstacle polygons (`M` mask mode, `U` undo, `C` clear). Saves `project.json` + Gaussian-feathered `masks/global_mask.png`.
* **`set-media`**: Assigns an image (`.png`/`.jpg`/`.webp`) or video (`.mp4`/`.mov`) to any surface ID.
* **`preview`**: Live fullscreen HDMI preview of all mapped surfaces with **real-time corner-drag fine-tuning** (`SPACE` pause, `M` toggle mask, `H` toggle HUD, `S` save updated corners & homographies).
* **`bake`**: Composites all warped surfaces and the feathered global mask frame-by-frame in OpenCV, piping raw frames straight to **FFmpeg** to export a USB-ready `1920×1080` H.264 MP4 (`yuv420p`, `crf 18`, `+faststart`).

### B. Local Network Mobile Tuner (`web_preview.py`)
* Lightweight **FastAPI + Uvicorn** MJPEG streamer with a touch-friendly HTML5 Canvas overlay.
* Allows dragging surface corners from a phone on the same Wi-Fi and posting updates straight back to the laptop's `project.json`.

### C. Standalone Offline iPhone PWA (`atom7x-mapper/`)
* **`index.html`**: Self-contained single-file web app using GPU-accelerated CSS `matrix3d()` homography warping, local iPhone Photos/Files video & image loading, SVG obstacle polygon masking, `localStorage` persistence, and `project.json` export.
* **`manifest.json` & `sw.js`**: Configures standalone full-screen landscape display with zero Safari toolbars and caches all assets for offline use.

---

## 6. Deployment & Quick Start

### Option 1: Phone-Only via GitHub Pages (Recommended First Test)
1. Create a public GitHub repo named `atom7x-mapper`.
2. Add `index.html`, `manifest.json`, and `sw.js` to the root.
3. Enable **Settings → Pages → Branch: `main` / `/(root)` → Save**.
4. Open the generated HTTPS link in **Safari** on your iPhone → **Share → Add to Home Screen**.
5. Connect iPhone to **EGate Atom 7X** via USB-C to HDMI, launch the app offline, calibrate surfaces/masks, and tap **Hide UI**.

### Option 2: Desktop Offline Bake (`track1_mapper.py`)
```bash
pip install opencv-python numpy
python track1_mapper.py calibrate --project ./room_01
python track1_mapper.py set-media --project ./room_01 --surface surface_1 --media hero.mp4
python track1_mapper.py preview --project ./room_01
python track1_mapper.py bake --project ./room_01 --output room_01_final.mp4 --duration 20
```
Copy `room_01_final.mp4` onto a USB drive and play natively on the EGate Atom 7X with Auto Keystone OFF.