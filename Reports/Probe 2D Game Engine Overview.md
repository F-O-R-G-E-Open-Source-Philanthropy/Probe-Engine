# Probe 2D Game Engine — Overview, Architecture & Mission

**`Engine Overview`** · **`Probe 2D (v0.10.0 Baseline → Active)`** · **`Strictly 2D | Zero-WASM`** · **`Target: 4 GB Chromebook`** · **`Browser (PWA) + Tauri v2`** · **`Dec 7, 2026`**

> [!IMPORTANT]
> **Published:** December 7, 2026
>
> **Author & Lead Architect:** Cleon *(F.O.R.G.E. Open Source Philanthropy)*
>
> **Mission:** Build a lightweight, serious, strictly-2D game engine that runs smoothly on a **4 GB Chromebook**, helps beginners and students build real professional game-dev habits without capping their potential, and stands rock-solid for years without chasing industry bloat.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-07_222506660.png?raw=true" alt="Probe 2D Game Engine Workspace" width="100%" />
  <br />
  <em>Probe 2D Game Engine — Clean, high-contrast 2D workspace running identically in the Browser and Tauri v2 Desktop.</em>
</p>

---

## 1. Why "Probe"? (The Duality Behind the Name)

The name **Probe** wasn't picked at random—it came from two things that sit right at the heart of how this project started and how it is engineered:

1. **Curiosity Sparked by My WASM Video Editor (and a 3-Day Prototype):** While building features for my WASM Video Editor, I realized a lot of what I was putting together genuinely overlapped with what you need for a 2D Game Engine. I thought to myself, *"Wait—this might actually be possible."* So out of pure curiosity, I **probed** the idea and threw together a working prototype in **3 days** using those same techniques—without the patience or long-term planning. It actually worked, which proved the concept was real, **but** it couldn't scale. That's when I committed to tearing it down and rebuilding it properly from the ground up as a clean, pure-JavaScript, zero-WASM engine.
2. **Deep Admiration for the NASA Voyager Mission:** Voyager 1 and 2 are still running billions of miles away on 1970s hardware because of sheer engineering discipline—and because NASA engineers could beam fresh code across space so the spacecraft could **repair and adapt itself** without anyone physically touching it. That self-sustaining, modular, resilient mindset is the exact philosophy behind Probe's frozen Micro-Kernel (`engine.use()` / `hotSwap()`).

---

## 2. Why Strictly 2D? (Super Optimalism Over Feature Bloat)

A lot of engines try to be a 2D engine, a 3D AAA renderer, a VR suite, and a cinematic tool all crammed into one binary—and the user ends up paying for all of it in download size, RAM usage, and UI clutter even when they only want to make a 2D game.

Probe is **strictly 2D by design** so we can chase super optimalism:

* **Zero 3D Baggage:** No 3D depth buffers, no 4x4 projection matrix overhead in the hot loop (Probe uses a 2-instruction `vec4` orthographic camera uniform), no 3D shadow cascades, and no heavy 3D physics solvers.
* **Every Cycle Goes to 2D Polish:** Because we aren't splitting focus with 3D, every optimization—24-byte packed WebGL vertices, 2D opaque occlusion culling, exact 6-shape Box2D fixtures (including hollow compound donuts), and Unity-standard Pixels-Per-Unit (PPU) texture filtering—stays lean, fast, and focused.

---

## 3. Why a 4 GB Chromebook Is Our Benchmark

The industry has a habit of building for 32 GB RAM dev machines with dedicated GPUs and treating slow performance on normal laptops as the user's problem. I wanted to flip that completely: **if Probe 2D runs smoothly at 60 FPS on a 4 GB school Chromebook, it will fly on everything else.**

Every architectural rule in Probe exists to protect that benchmark:

* **Zero-WASM Pure JavaScript:** No heavy WebAssembly linear-memory heaps that leak across Play/Stop cycles or choke low-RAM devices.
* **Zero-GC Hot Loops:** Pre-allocated `Float32Array` staging buffers, object pools for rendering and physics, and `rAF`-coalesced UI updates so Garbage Collection pauses stay out of the game loop.
* **0% Idle Edit-Mode CPU/GPU:** When you aren't moving a gizmo or running Play Mode, the renderer throttles itself cleanly instead of spinning fans at 60 FPS redrawing a static canvas.
* **Zero Base64 Bloat:** Binary sprites and audio live as raw `Blob`s in IndexedDB / native disk, never inflated inside `project.json`.

---

## 4. Why Tauri v2 Over Electron

On paper, **Electron** would have given us easier out-of-the-box support for build creations—there's a decade of boilerplate for it. We deliberately chose **Tauri v2** anyway, because Electron directly contradicts our Chromebook and low-spec mission:

| Dimension | Electron | Tauri v2 (Probe's Choice) |
| :--- | :--- | :--- |
| **Runtime Footprint** | Bundles an entire standalone Chromium + Node.js copy inside every app (**150–300+ MB** installer). | Uses the OS's native WebView (WebKitGTK / WebView2 / WKWebView) + a tiny Rust core (**~10–20 MB** footprint). |
| **Idle RAM Usage** | Routinely burns **300–600+ MB** of RAM before you even open a project. | Starts at a fraction of the RAM—leaving breathing room on 4 GB machines. |
| **Browser PWA Parity** | Often drifts into Node-specific `fs` / `ipcRenderer` code that breaks in the browser. | Serves the exact same static `src/` ES6 codebase as our offline Browser PWA through one unified `ProbeFS` layer. |

---

## 5. Guiding Beginners Into Pro Habits (Without Capping Their Potential)

A big part of Probe's design is **quietly teaching real, professional game-development habits** right inside the workflow—removing beginner friction without turning the engine into a restricted toy. Here are four key ways we built that in:

### 5.1 Auto-Generated Project Folders & Strict `Scripts/` Governance
Every new Probe project automatically generates the core root folders that real game projects need (`Characters`, `Scripts`, `Environments`, `Audio`, `UI`, `Prefabs`, `Scenes`)—instilling in beginners from day one that clean file and folder structure actually matters.

We took that discipline one step further with **Scripts**: `Scripts/` is the **only** place where script files can live. Whenever a script is created or imported, Probe routes it straight into `Scripts/` automatically. Inside `Scripts/`, you can create as many sub-folders as you want to organize your code (`Player/`, `Enemies/`, `Systems/`), preventing messy script isolation or tackiness across random art folders.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-07_225204089.png?raw=true" alt="Probe 2D Project Panel Canonical Folders" width="85%" />
  <br />
  <em>Auto-generated canonical folders with knockout empty/filled visual states and dedicated Scripts/ governance.</em>
</p>

### 5.2 Zero-Friction Embedded Monaco Editor
Because Probe was built to work inside the browser first (moreso than just as a standalone desktop app), forcing users into an external IDE like Visual Studio would create way too much friction—you'd have to download the script, open and edit it in Visual Studio, and then re-upload it back into the browser just to test a one-line tweak.

To kill that friction completely, we embedded **Monaco Editor** (the exact editor powering VS Code) directly into Probe. Double-clicking any script opens it right inside the workspace with syntax highlighting, Probe snippets, and `Ctrl+S` saving—100% offline.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/Monaco%20Editor%20Open%20on%20Script%20Click.gif?raw=true" alt="Embedded Monaco Editor Opening on Script Double-Click" width="400" />
  <br />
  <em>Double-clicking a script launches the embedded offline Monaco Editor immediately—zero export/re-upload friction.</em>
</p>

### 5.3 Expanded 2D Primitives & Instant Physics-Ready Objects
Outside of the standard 2D primitives Unity normally ships with (Square, Circle), we built in **irregular primitives** right out of the box—including **Triangle**, **Right-Angle Triangle** (ramps/slopes), **Half Circle**, and **Hollow Donut**—giving creators way more range naturally when prototyping levels and mechanics.

We also included a dedicated **Physics Box 2D** preset that spawns pre-wired with both a `Rigidbody2D` and `Collider2D` already attached, so anyone can drop it in, hit Play, and test the physics system immediately without hunting through menus first.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/Primitives%20in%20Probe%202D.gif?raw=true" alt="Expanded 2D Primitives and Physics Box in Probe 2D" width="400" />
  <br />
  <em>Expanded 2D primitives (including Triangle, Right-Angle Triangle, Half Circle, and Donut) alongside instant Physics Box 2D testing.</em>
</p>

### 5.4 Real Box2D Physics Parity via Planck.js
Instead of trying to reinvent a mediocre 2D physics engine from scratch—and falling short of the solid feel developers expect—we integrated **Planck.js**, a pure-JavaScript port of **Box2D** (the exact same physics foundation Unity uses for 2D). Every primitive shape maps `1:1` in Unity World Units with exact convex polygon fixtures (including a 16-quad hollow compound `donut`), continuous collision detection, live runtime resizing, and `Raycast`/`Overlap` queries—all with zero WASM overhead.

---

## 6. What We Built Up Through `v0.10.0`

Probe isn't a quick canvas experiment anymore—by `v0.10.0`, the entire core foundation of a real 2D engine was already live, modular, and battle-tested:

| Subsystem | Live Implementation (Up to `v0.10.0`) | What It Delivers |
| :--- | :--- | :--- |
| **Frozen Micro-Kernel** | `src/core/Engine.js` (`use` / `unuse` / `hotSwap` + `ModuleScope`) | New features plug in cleanly with **zero edits to `Engine.js`** and automatic listener/service cleanup on teardown. |
| **Hybrid 2D WebGL Renderer** | `WebGLBatcher.js` + `Renderer.js` | Packed 24-byte vertices (33% bandwidth cut), hardware-adaptive multi-texture batching (up to 16 units), frustum + 2D opaque occlusion culling, Edit-Mode idle throttling, and automatic Canvas2D fallback. |
| **Unity World Units & PPU** | `AssetManager.js` + `SpriteRenderer.js` + `InspectorPanel.js` | True Unity Pixels-Per-Unit (`100 PPU` default + smart Auto-PPU for HD art) and live GPU `Point` (Pixel Art) / `Bilinear` / `Trilinear` texture filtering. |
| **Pure-JS Box2D Physics** | `src/physics/Physics2D.js` + `ShapeBuilder.js` + vendored `planck.min.js` | Unified Static/Kinematic/Dynamic solver mapped `1:1` to Unity World Units, exact geometry for all 6 shapes (including a 16-quad hollow compound `donut`), live runtime resizing with contact-flicker suppression, dual `Rigidbody2D` + `transform.translate()` sync, and `Raycast`/`Overlap` queries. |
| **Multi-Project Hybrid Storage** | `ProbeFS.js` + `ProjectManager.js` | Instant IndexedDB fast-load paired with async Tauri disk write-through to `<Documents>/Probe 2D Projects/`, isolated per-project namespaces, and external VS Code edit detection. |
| **Universal Docking System** | `src/ui/DockManager.js` | Dictionary Thumb-Index rails across Hierarchy (Left), Inspector (Right), and Project (Bottom) with magnetic drag-and-dock and non-destructive DOM swapping. |
| **Editor UX & Gizmos** | `HierarchyPanel.js`, `InspectorPanel.js`, `ProjectPanel.js`, `ContextMenu.js`, `ModalManager.js` | Schema-driven Inspector with live script variable extraction, drag-to-reorder components, 3-condition `activeSelection` gizmo priority, 360° radial pie Rotate gizmo with 90° magnetic snap, and zero native browser popups. |
| **Scripting, Input & Scenes** | `ScriptManager.js`, `Input.js`, `SceneManager.js` | Embedded offline Monaco IDE with fallback, keyboard/mouse/gamepad + platformer input buffering, and Unity-style `SceneManager` (`Single`, `Additive`, `Async`, `DontDestroyOnLoad`). |

---

## 7. The Crown Jewel: Atomic Delta + Text Node Tree History

One of the things I'm most excited about in Probe is the **History system** (`HistoryTree.js` + `HistoryPanel.js`).

Most creative software—even giant commercial engines—uses a **linear Undo stack**. Undo 8 steps, move one thing, and those 8 steps are gone forever. Why? Because snapshotting entire scenes and image assets on every click burns gigabytes of memory.

Probe flips that with a **text-based Atomic Delta Node Tree** paired with **Binary Asset Tombstoning**:

<p align="center">
  <img src="https://media2.dev.to/dynamic/image/width=1000,height=420,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fxkgkk18pubxv6p2l6dc9.png" alt="Git-Style Branching Node Graph Model" width="760" />
  <br />
  <em>Git-style branching node graph — the same parallel-timeline model powering Probe's non-linear History Tree, where edits fork into preserved branches instead of wiping out earlier work.</em>
</p>

* **Tiny File-Size Margins:** Instead of saving whole scenes, every edit is stored as a tiny plain-text JSON receipt (`prop`, `ent_add`, `comp_add`, `asset_meta`) weighing roughly **150 to 400 bytes**. Even **1,000+ edits** fit in a couple hundred kilobytes—smaller than a single uncompressed PNG sprite.
* **Non-Destructive Branching:** Undoing and making a new edit automatically forks a visual subway-track branch (`● Main` vs. `⑂ Branch 2`). Nothing is lost, and you can jump across timelines anytime (`Ctrl+H`) using Lowest Common Ancestor (LCA) traversal.
* **Survives Restarts:** Your entire Undo/Redo tree persists per project—up to **2,000 nodes** in Browser IndexedDB and **30,000+ nodes** via crash-safe append-only `.jsonl` journaling on Tauri Desktop.

> *Want the deep technical breakdown of how we hardened this system to 0 bytes of active RAM for tombstoned assets and constant-time virtual scrolling? Check out the follow-up **Branching History Spec Report** linked at the bottom.*

---

## 8. C# Strategy: Targeting Unity 5 – 2023 (With Unity 6 Guardrails)

JavaScript works out of the box today, and our next major compiler milestone brings **offline C# transpilation** directly onto Probe's live Entity-Component runtime (`GameObject`, `Component`, `Transform`, `MonoBehaviour`, `Rigidbody2D`, `Physics2D`, `SceneManager`).

Instead of chasing every breaking engine trend every six months, Probe deliberately anchors its C# target to **Unity's classic Entity-Component C# standard from Unity 5 through Unity 2023**:

* **Stable & Constant Target:** Unity 5–2023 is one of the most battle-tested, thoroughly documented game-dev APIs in history. Pinning to that fixed standard drastically reduces long-term maintenance issues while letting developers with an established framework use their knowledge as-is.
* **Smart Unity 6 Compatibility:** We also keep Unity 6's lightweight syntax updates in mind (such as `linearVelocity`, `linearDamping`, `angularDamping`, and `FindFirstObjectByType<T>()`) to prevent unnecessary syntax errors—while clearly recommending **Unity 5 – 2023** as the primary standard.

---

## 9. The Industry Shift, Rising RAM Prices & Probe's Real Mission

If you've been watching the game-engine landscape lately, you've seen the shift: **Unity's runtime fee controversy** shook trust across the indie community, and **Unreal moving to remove Blueprints in Unreal Engine 6** adds even more hesitation for beginners trying to figure out where to start. People don't want to spend months learning a tool only to feel locked out or rug-pulled.

Stack that on top of **advancing RAM prices** making decent laptops harder and harder for students and hobbyists to afford, and a lot of capable people on weaker devices get priced out of learning real game development before they even get a foot in the door.

**That is why Probe exists—and why I'm building it with this specific mindset:**

* **A Serious Stepping Stone, Not a Toy:** Probe is meant to give students and hobbyists on weaker devices genuine, polished, professional game-dev exposure—real scene hierarchies, components, Box2D physics, Monaco code editing, branching history, and dual-layer error diagnostics—without capping their ability to expand and make serious 2D work. When they eventually get stronger hardware and want to push into **Unity, Unreal, Godot, or Redot**, the habits and workflows they built in Probe carry straight over.

| <img src="https://github.com/Unity-Technologies.png?size=128" alt="Unity Logo" width="72" /> | <img src="https://github.com/EpicGames.png?size=128" alt="Unreal Engine / Epic Games Logo" width="72" /> | <img src="https://github.com/godotengine.png?size=128" alt="Godot Engine Logo" width="72" /> | <img src="https://github.com/Redot-Engine.png?size=128" alt="Redot Engine Logo" width="72" /> |
| :---: | :---: | :---: | :---: |
| **Unity** | **Unreal Engine** | **Godot Engine** | **Redot Engine** |

*Attribution: Engine logos and trademarks belong to their respective owners — Unity Technologies, Epic Games (Unreal Engine), Godot Engine (logo by Andrea Calabró, CC BY 4.0), and Redot Engine. Displayed for educational and ecosystem reference only.*

* **Built to Be Self-Sustaining (Ship Stable, Not Early):** I build other tools and carry other commitments, so I'm being realistic and accountable up front: I know I would struggle with a heavy constant-maintenance load. That is why Probe is being designed to be **self-sustaining for long stretches without needing me to babysit it**, backed by enough clear documentation so people can advance or extend it however they see fit. I will make sure I release it **stable and not a moment sooner**—fairly well-polished, with clean error reporting so I can address immediate bugs—and let people build in confidence.

### 8+ Years of Free Learning Ready Out of the Box

By aligning with classic Unity 5–2023 workflows and pairing industry-standard concepts with forgiving, beginner-minded features (like Plain-English Console explanations and branching Undo), newcomers immediately unlock **over 8 years of free tutorials** from key creators who taught a whole generation how to make games—lowering friction without limiting depth:

| [<img src="https://github.com/Brackeys.png?size=160" alt="Brackeys" width="110" />](https://www.youtube.com/@Brackeys) | [<img src="https://img.youtube.com/vi/L-81sc7Alx4/mqdefault.jpg" alt="Jimmy Vegas Unity Tutorials" width="175" />](https://www.youtube.com/@JimmyVegasUnity) | [<img src="https://github.com/BlackthornProd.png?size=160" alt="Blackthornprod" width="110" />](https://www.youtube.com/@Blackthornprod) |
| :---: | :---: | :---: |
| **[Brackeys](https://www.youtube.com/@Brackeys)** | **[Jimmy Vegas](https://www.youtube.com/@JimmyVegasUnity)** | **[Blackthornprod](https://www.youtube.com/@Blackthornprod)** |
| Classic 2D Movement, Animation & C# Fundamentals | Step-by-Step Beginner Unity Courses & Game Logic | 2D Combat, Particles, Polish & Indie Game Design |

*Attribution: Creator avatars, channel thumbnails, and tutorial trademarks belong to their respective creators (Brackeys, Jimmy Vegas, and Blackthornprod). Linked with gratitude for their free educational contributions to the game-dev community.*

---

## 10. Read the Latest Deep-Dive Engineering Report

> ### 🚀 Next Report: Branching History & Zero-Bloat Scaling (`v0.11.0`)
>
> See how we audited our branching Undo/Redo tree against real GC and memory limits—achieving **0 bytes active RAM** on tombstoned assets and **virtualized 30,000-node rendering** on a 4 GB Chromebook.
>
> [**Read the Spec Report Analysis → (`[2] Probe 2D Branching History Spec Report Analysis.md`)**](./%5B2%5D%20Probe%202D%20Branching%20History%20Spec%20Report%20Analysis.md)

---

**Signed:**

**Cleon** — *Author & Lead Architect, Probe 2D Engine*
*FORGE Open Source Philanthropy • December 7, 2026*

*Disclosure: All architectural design, engineering decisions, philosophy, and technical content in this overview are authored by Cleon (Probe 2D Engine). Gemini AI was used to assist with Markdown structuring, formatting, and presentation styling.*
