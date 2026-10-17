# 4D Face Ball Visualizer (`VISUALIZER.4D-FaceBall`)

> **Type**: `visualizer` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/faceball`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../SCANALYZER.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `APK:Softapps/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/faceball`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `4D Face Ball Visualizer` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Animated time-dimension spatial cloud. Samples move through space by acoustic envelope trajectory over time.
- **Arrays In**: `['time_series_trajectories', 'envelope_points']`
- **Data Out**: `['trajectory_frame', 'active_sample_node']`
- **Data Channels**: `['APK.audio/Gui/Display/Scanalyzer_4D', 'apkos/scanalyzer/handoff']`
