# Probe 2D Engine — Automated Benchmark Report (`v0.14.4`)

<p align="left">
  <img src="https://playwright.dev/img/playwright-logo.svg" alt="Playwright" width="45" valign="middle" />
   
  <a href="https://playwright.dev/"><img src="https://img.shields.io/badge/Tested_with-Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Tested with Playwright" /></a>
  
 ![Benchmarks Passing](https://img.shields.io/badge/Benchmarks-9%2F9_Passing-22c55e?style=flat-square)
  
  ![Mode](https://img.shields.io/badge/Mode-Chromebook_Simulation-f5b800?style=flat-square)
  
  <img src="https://img.shields.io/badge/Version-v0.14.4-0e639c?style=flat-square" alt="Probe 2D Version" />
</p>

> **Testing Transparency Notice:** This run executed under **Chromebook Simulation (4x CPU Throttle, 512 MB V8 Heap, 1366×768)** on `Linux 6.8.0-149-generic (x64)` (`12th Gen Intel(R) Core(TM) i5-1235U`, 12 logical CPUs, 11.4 GB host RAM, Renderer: `WebGL2`, GPU: `ANGLE (Intel, Mesa Intel(R) Graphics (ADL GT2), OpenGL 4.6)`). Simulated Chromebook results model entry-level hardware constraints via Chromium DevTools Protocol throttling (4× slower than this host CPU) and are intentionally labeled separately from physical Chromebook hardware submissions.

## 1. Run Metadata & Artifacts

| Field | Value |
| :--- | :--- |
| **Detected Probe 2D Version** | `v0.14.4` *(read from `src/index.html (#top-bar brand badge)`; live `#top-bar`: `v0.14.4`)* |
| **Execution Profile** | Chromebook Simulation (4x CPU Throttle, 512 MB V8 Heap, 1366×768) |
| **Sprite Sheet Fixtures** | 4 sheet(s), 23 slices (`benchmarks/sprites/`: Attack_1.png (640×128), Attack_3.png (512×128), Idle.png (768×128), Walk.png (1024×128)) |
| **Timestamp (UTC)** | `2026-12-21T03:58:51.497Z` |
| **Testing Container** | Microsoft Playwright (Chromium CDP) + Node.js `v24.13.0` (`--expose-gc`) |
| **Raw Telemetry JSON** | [`results/v0.14.4-chromebook-sim.json`](results/v0.14.4-chromebook-sim.json) |
| **Interactive HTML Dashboard** | [`results/v0.14.4-chromebook-sim-dashboard.html`](results/v0.14.4-chromebook-sim-dashboard.html) *(download & open locally in any browser)* |

## 2. Visual Performance Graphs

![Probe 2D Frame Time Comparison](results/charts/v0.14.4-chromebook-sim-frame-times.svg)

![Probe 2D Memory Stability Profile](results/charts/v0.14.4-chromebook-sim-memory-profile.svg)

## 3. Categorized 9-Suite Scorecard

| Suite | Feature Benchmark | Category | Status | Measured Result |
| :---: | :--- | :--- | :---: | :--- |
| **`S-01`** | **Cold Boot, Header Version Sync & Zero-Error Smoke** | Core Startup | ✅ PASS | 1116.5 ms boot • WebGL2 • 19 modules • 0 errors |
| **`S-02`** | **Zero-Idle Editor CPU (Animation + Sprite Editor Open)** | Editor Efficiency | ✅ PASS | 0 active redraws • 0.28% JS CPU over 2.5s idle |
| **`S-03`** | **WebGL2 Batcher & Frustum Culling (500 Textured Sprites)** | Rendering | ✅ PASS | 60 FPS (P95 16.7 ms) • 1 draw calls • 200 culled • 1.44 MB VRAM |
| **`S-04`** | **Planck.js Physics2D Solver (100 Dynamic Bodies)** | Physics | ✅ PASS | 59.4 FPS (P95 16.8 ms) • 103 active bodies |
| **`S-05`** | **AnimationSystem 150-Actor Textured Multi-Object Stress** | Animation | ✅ PASS | 60 FPS (P95 16.7 ms) • 0.38 ms/frame anim CPU • 150 actors • 1.44 MB VRAM |
| **`S-06`** | **Authoring Tools, Sprite Editor & HistoryTree (50x Distinct Undo/Redo)** | Editor Tools | ✅ PASS | SpriteEd 25.2 ms • AnimWin 113 ms • Shortcuts 169.8 ms • 50× Undo 3.8 ms/op |
| **`S-07`** | **Storage (ProbeFS), Texture RAM/VRAM & 128 MB Budget Guard** | Memory & Storage | ✅ PASS | Peak Heap 104.57 MB • Texture RAM 1.44→0 MB / 128 MB • VRAM 1.44→0 MB • ProbeFS 34.3 ms |
| **`S-08`** | **12-Hour Headless Soak & Modulo Precision (2,592,000 Frames)** | Long-Session Stability | ✅ PASS | 2.59M frames in 323 ms • Drift 6.71e-11 s • Heap Δ 113 KB • Events 43201 |
| **`S-09`** | **Standalone Export Boundary Static Audit (Tier 1 vs Tier 2)** | Export Integrity | ✅ PASS | 28 runtime files (1034.6 KB raw) • 0 editor boundary leaks |

## 4. Reproducibility & Upcoming Public Verification

> **Pre-Release Availability Note:** Probe 2D Engine is currently in active pre-release development, and the full source repository is not yet publicly available. The exact verification commands used to produce this report are documented below ahead of our public release so developers and physical Chromebook owners will be able to independently reproduce these same 9 suites on launch day.

```bash
# (Available upon public source release)
# 1. Install Playwright and Chromium once
npm install
npx playwright install chromium

# 2. Run the full 9-suite Chromebook Simulation (4x CPU throttle, 512 MB V8 heap, 1366x768)
npm run benchmark

# 3. Run on a physical Chromebook or desktop without synthetic throttling
npm run benchmark:hardware

# 4. Run a single suite (e.g., Animation 150-Actor stress or 12-Hour Soak)
npm run benchmark -- --suite=S-05
```

---

*Automated testing container powered by **Microsoft Playwright** (Apache-2.0). Generated automatically by `benchmarks/run-chromebook-sim.mjs`.*
