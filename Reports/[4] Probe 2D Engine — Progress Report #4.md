# Probe 2D Engine — Progress Report #4

**Project:** Probe 2D Engine (`Strictly 2D` · `Web Browser & Desktop App` · `Chromebook Ready`)

**Organization:** Forge™ Open Source Philanthropy

**Author:** Cleon Williams

**Date & Time:** December 20, 2026 — 3:50 PM *(Updated: December 21, 2026 — 12:38 PM)*

**Engine Versions Covered:** `v0.13.3` through `v0.14.4` *(continuing from `v0.13.2`)*

> **Previous Report:** [📄 Read Part 3 Progress Report (Dec 11, 2026 — v0.13.2)](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/Reports/%5B3%5D%20Probe%202D%20Engine%20Progress%20Report_dec_11_2026.md)

## 1. Overview & Development Journey

Since Progress Report #3 (`v0.13.2`), Probe 2D has moved through a complete visual-authoring arc—starting with a full **Sprite Sheet Slicer & Sprite Editor**, expanding into a dedicated **2D Animation Window**, and then pausing for a deliberate stability and platform upgrade pass.

Right after completing the Animation Window in `v0.14.0`, instead of rushing straight into a visual State-Machine Animator for blending multiple character animations, we pivoted to make sure the animation system could **reliably animate many GameObjects at once on entry-level Chromebooks** and that every editor tool shared one cohesive window, shortcut, and storage foundation. That work shaped `v0.14.1` through `v0.14.4`, culminating in a workspace-wide Play-Mode tint, a visual Keyboard Shortcut Preferences window, and a full Game Input & Controller Haptics Manager.

Every editor tool remains strictly separated from the gameplay runtime so exported standalone games carry $0\text{ KB}$ **of editor overhead**.

## 2. Version-by-Version Summary (`v0.13.3` – `v0.14.4`)

| Version | Focus Area | What Changed for Creators | 
| ----- | ----- | ----- | 
| **`v0.13.3` – `v0.13.9`** | **Sprite Editor, Asset Usage & Core Polish** | Added the visual Sprite Editor (Grid & Automatic slicing, tight trim, custom pivots), expandable sub-sprites in the Project panel, Asset `"Used In"` indicators, upgraded Rotate gizmo, and pluggable panel APIs. | 
| **`v0.14.0`** | **Animation Window & Clip System** | Added the visual 2D Animation Window, `.anim` clip assets, silent loose-frame sprite-sheet packing, UV-fitted previews, live Record Mode, and Onion Skinning. | 
| **`v0.14.1`** | **Multi-Object Animation Reliability** | Fixed camera visibility timing, mid-frame hitbox activation, and automatic playback on newly spawned gameplay objects. | 
| **`v0.14.2`** | **Workspace Play-Mode Clarity & Cleanup** | Extended the warm gold Play-Mode indicator across the entire workspace (while keeping buttons sharp) and automated unused sprite-sheet cleanup. | 
| **`v0.14.3`** | **Unified Windows, Shortcuts & Storage** | Built one shared foundation for floating/docked windows, context-aware hotkeys, and hybrid IndexedDB + desktop file persistence. | 
| **`v0.14.4`** | **Shortcut Preferences, Game Input & Haptics** | Shipped the interactive on-screen Keyboard Shortcut Preferences window and the Game Input & Controller Haptics Manager. | 

## 3. What's New in Detail

### A. Visual Sprite Editor, Sub-Sprites & Workspace Polish (`v0.13.3` – `v0.13.9`)

Before building 2D animation, we needed to ensure that creators have a fast way to slice sprite sheets and keep large projects organized:

* **Floating-to-Dockable Sprite Editor:** Open any image in the Sprite Editor to slice sheets automatically (detecting transparent sprite islands), slice by Grid Cell Size or Column/Row Count, tight-trim bounding boxes, and tune per-slice pivots with full Undo/Redo support.

* **Expandable Sub-Sprites & Unity-Style PPU:** Sliced sheets display a compact **`▶ N`** toggle right on their Project panel tile so individual frames can be expanded lazily and dragged straight into the Scene View at accurate Pixels-Per-Unit scale.

![Probe 2D Floating-to-Dockable Sprite Editor Slicing](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/rp4/Probe%202D%20Sprite%20Editor%20Slicing.gif?raw=true)

*Figure 1: The floating-to-dockable Sprite Editor and expandable sub-sprites inside the Project panel.*

* **Asset Usage Tracking (`"Used In"`) & Smarter Gizmos:** Assets referenced in any scene or prefab now display a subtle gold corner indicator in the Project panel (filterable via `:used` / `:unused`), while the Inspector lists every scene, GameObject, prefab, and script referencing that asset with one-click ping navigation. The Scene View also gained an upgraded **Rotate gizmo** with a radial sweep wedge and live $90^\circ$ snap readout, alongside improved sprite transparency sorting and texture memory budgeting.

![Project Panel Gold Usage Indicators and Inspector Used In References](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_003717329.png?raw=true)

*Figure 2: Project panel gold usage indicators, Inspector "Used In" references, and upgraded Scene View gizmos.*

### B. Visual 2D Animation Window & Clip Previews (`v0.14.0`)

Creators can author and preview 2D animations directly inside the editor via **`Windows → Animation`** (`Ctrl+6`):

* **Timeline Dopesheet & Bottom Docking:** Opens as a centered floating window that snaps cleanly into the bottom Project panel. Drag frame edges to adjust hold timing, reorder frames visually, add allowlisted property tracks (*Transform*, *SpriteRenderer*, and *Collider2D*), or drop event flags directly onto frames.

* **Zero-Friction Sprite Workflow:** Clicking any sliced Sprite Sheet loads its frames immediately for live preview and FPS tuning, while dragging loose standalone PNGs onto the timeline automatically packs them behind the scenes into a neat, edge-extruded Sprite Sheet—leaving original artwork untouched.

* **Live Record Mode, Onion Skinning & Non-Destructive Scene Preview:** Preview any animation directly on the selected GameObject in the Scene View (restoring its resting pose automatically when closed), toggle cyan/green Onion Skin ghosts, or click **Rec** to record property edits straight into keyframes.

![Probe 2D Animation Window Timeline Dopesheet in Action](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/rp4/Animation%20Window%20in%20action.gif?raw=true)

*Figure 3: The Animation Window timeline dopesheet with frame thumbnails, property tracks, and live UV-fitted preview.*

* **UV-Fitted Inspector Clip Preview:** Selecting any `.anim` asset in the Project panel displays a live preview inside the Inspector, zooming every frame cleanly to its exact sprite bounds over solid charcoal—with a one-click toggle to light white for dark sprites.

![Built-In Animation Clip Preview Inside the Inspector](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/rp4/Animation%20Preview%20in%20Inspector.gif?raw=true)

*Figure 4: Built-in `.anim` clip preview inside the Inspector with charcoal/white background invert.*

### C. Multi-Object Reliability & Workspace-Wide Play-Mode Tint (`v0.14.1` – `v0.14.2`)

* **Accurate Camera Visibility, Mid-Frame Hitboxes & Auto-Playing Spawns:** Animations now update positions, sprite bounds, and stepped hitbox switches *before* the camera checks screen visibility—preventing fast-moving attack sprites from flickering for a frame or missing mid-swing hits. Objects spawned mid-gameplay (like projectiles, explosions, or enemy waves) also begin playing automatically on Frame 1.

* **Workspace-Wide Play-Mode Tint:** Temporary edits made while testing in **Play Mode** revert automatically when you stop. To make that state unmistakable, the top menu bar, Hierarchy, Project panel, Inspector, and open tool window headers now shift cohesively into warm **Voyager-Gold**, while every interactive button remains sharp and un-tinted.

* **Automatic Sprite-Sheet Housekeeping:** Deleting a loose-frame `.anim` clip (or removing its final loose frame) now cleans up its auto-packed sheet automatically in the same undoable step.

![Unified Voyager-Gold Play-Mode Tint Across Workspace Panels](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/rp4/Probe%202D%20Editor%20Playmode%20Tint.gif?raw=true)

*Figure 5: Unified Voyager-Gold Play-Mode tint across workspace panels and headers while preserving sharp, un-tinted buttons.*

### D. Unified Windows, Context-Aware Hotkeys & Hybrid Storage (`v0.14.3`)

* **Shared Window Architecture:** Floating tool windows, centered settings dialogs, and docked panels now inherit from one lightweight window framework that handles focus trapping, resizing, and clean memory disposal.

* **Context-Aware Keyboard Shortcuts:** Editor hotkeys separate the **Main Editor** from **Focused Tool Windows**, so pressing keys inside a specialized tool never leaks into scene tools behind it, while universal commands (*Save*, *Undo*, *Redo*, *Play/Stop*, and *Console*) remain accessible everywhere.

* **Hybrid IndexedDB + Desktop Storage:** Project files, custom editor shortcuts, and window layouts now persist through a unified, pluggable storage layer using **IndexedDB** for fast offline loading and automatic background **native file mirroring** on the desktop app—designed to support future storage drivers such as OPFS (Origin Private File System).

### E. Visual Keyboard Shortcut Preferences (`v0.14.4`)

Accessible via **`File → Shortcut Preferences`** (`Ctrl+,`), creators can inspect and customize every editor hotkey visually:

* **Full-Scale On-Screen Keyboard:** Displays the full QWERTY, navigation, and numpad layout at 100% scale with zero horizontal scrolling. Toggling **`[CTRL]`**, **`[ALT]`**, or **`[SHIFT]`** reveals every binding on that modifier layer live.

* **Two-Way Lookup & Conflict-Safe Rebinding:** Clicking any bound key smoothly centers its command in the list on the right with a focus flash; hovering any command lights up its key on the keyboard. New bindings can be captured from your physical keyboard or by clicking on-screen keys without silently overwriting existing shortcuts.

![Full-Scale Visual Keyboard Shortcut Preferences](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/rp4/Visual%20Keyboard%20Shortcut%20Preference.gif?raw=true)

*Figure 6: Full-scale Visual Keyboard Shortcut Preferences with modifier layers and live two-way command lookup.*

### F. Game Input Manager, 4-Player Isolation & Controller Haptics (`v0.14.4`)

Accessible via **`Edit → Input Manager...`** (`Alt+I`), creators configure player controls that save inside `project.json` and ship directly with exported games:

* **Actions vs. Axes (Clear Control Types):**

  * **Actions** handle discrete on/off presses (*Jump*, *Fire*, *Interact*, *Pause*) checked with `Input.GetButtonDown("Jump")`.

  * **Axes** handle directional ranges from `-1.0` to `+1.0` (*Horizontal*, *Vertical*), pairing opposing keys together and reading analog thumbsticks via `Input.GetAxis("Horizontal")`.

  * Plain-English hover tooltips explain every tuning field (*Dead Zone*, *Gravity*, *Sensitivity*, *Snap*), and every Action, Axis, or Haptic preset can be added or renamed inline to update your live script API immediately.

* **Interactive Controller Mapper & 4-Player Isolation:** Toggle the on-demand **Visual Controller** drawer to switch between distinct **PlayStation**, **Xbox**, and **Nintendo** controller diagrams and bind buttons with or without a physical controller plugged in. At runtime, up to four connected controllers isolate automatically per player (`Input.GetPlayer(0)` through `Input.GetPlayer(3)`).

![Game Input Manager Showing Inline Customizable Controls and Interactive Controller Mapper](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/rp4/Input%20Manager%20Game%20Controller%20input.gif?raw=true)

*Figure 7: Game Input Manager showing inline customizable controls alongside the interactive PlayStation / Xbox / Nintendo controller mapper.*

* **Named Controller Haptics (Vibration Presets):** A dedicated **Haptics** tab lets developers author named vibration presets (such as `LightTap`, `HeavyImpact`, or `EngineRumble`) that are not tied to any button press, test light/medium/heavy intensities live on a connected controller, and trigger them from scripts via `Input.TriggerHaptic("HeavyImpact")` (with optional intensity overrides in code).

![Non-Button-Mappable Controller Haptics Presets With Live Intensity Testing](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/rp4/Screenshot%20from%202026-12-20%2017-32-09.png?raw=true)

*Figure 8: Non-button-mappable Controller Haptics presets with live intensity testing.*

## 4. Platform Health & Testing Status

To keep our progress reporting transparent, the table below reflects our updated **VERIFIED** testing status across the Desktop App, standalone Web Browser, and our automated 9-suite Playwright Chromebook simulation:

| Quality Benchmark | Current Status | 
| ----- | ----- | 
| **Idle Editor CPU Usage** | ✅ **VERIFIED (**$0.28\%$ **JS CPU • `0` Idle Redraws)** — Timeline canvases, shortcut listeners, and controller testers remain dormant until interacted with; confirmed via Chromium DevTools telemetry with both the Animation Window and Sprite Editor open simultaneously (`S-02`). | 
| **Standalone Export Overhead** | ✅ **VERIFIED (**$0\text{ KB}$ **Editor Boundary • `0` Leaks)** — Static import audit across all `28` Tier-1 runtime modules confirmed strict separation with zero imports from editor UI, windows, or slicing utilities (`S-09`). | 
| **Chromebook (**$4\text{ GB}$ **RAM) Performance** | ✅ **VERIFIED (Chromebook Simulation — `9/9` Suites Passing)** — Held locked `60 FPS` across `500` textured sprites (`1` WebGL2 draw call) and `150` animated actors (`0.38 ms/frame`) under $4\times$ CPU throttling, reclaimed Texture RAM and VRAM cleanly ($1.44\text{ MB} \rightarrow 0\text{ MB}$), and passed a 12-hour (`2,592,000`-frame) headless soak with $6.71 \times 10^{-11}\text{ s}$ drift; physical Chromebook verification scheduled next. | 
| **Cross-Platform Consistency** | ✅ **VERIFIED (Desktop App & Standalone Browser)** — Actively tested and verified working cleanly on both the Linux Tauri desktop build and standalone web browsers (`0` console/page errors, shared `src/` codebase, automatic `ProbeFS` IndexedDB storage); Windows verification pass upcoming. | 

## 5. What's Next (`v0.14.5` & `v0.15.0`)

1. **`v0.14.5` — Tool Window Streamlining & Batch Timeline Editing:** Move the existing **Animation Window** and **Sprite Editor** onto our new shared window foundation, extract reusable preview and timeline modules, and add multi-frame batch reordering and hold-duration resizing.

2. **`v0.15.0` — Visual State-Machine Animator Window:** Build the node-based **Animator Window** (`.controller` assets, parameters, transition conditions, and live state previews) on top of the `v0.14.x` platform.

Right after publishing this update, we put `v0.14.4` through a full 9-suite automated Playwright stress test with real multi-frame sprite sheets under $4\times$ CPU throttling—and the numbers honestly blew past what we expected. Watching `500` textured sprites lock at `60 FPS` in `1` WebGL2 draw call, `150` animated actors run at `60 FPS` using `0.38 ms/frame`, and Texture RAM & VRAM reclaim cleanly back to $0\text{ MB}$ is something you'll want to see for yourself in the full benchmark report:

[![View Automated Benchmark Report — BENCHMARK_REPORT_v0.14.4.md](https://img.shields.io/badge/View_Automated_Benchmark_Report-BENCHMARK__REPORT__v0.14.4.md-0e639c?style=for-the-badge&logo=github&logoColor=white)](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/Reports/benchmarks/BENCHMARK_REPORT_v0.14.4.md)

Signed:

**Cleon Williams** — Author & Lead Architect, Probe 2D Engine

Forge™ Open Source Philanthropy • December 20, 2026 *(Updated December 21, 2026 — 12:38 PM)*

*Disclosure: All architectural design, engineering decisions, testing notes, and technical content in this report are authored by Cleon Williams (Probe 2D Engine). Gemini AI was used to assist with drafting the progress summary, Markdown structuring, formatting, and presentation styling.*