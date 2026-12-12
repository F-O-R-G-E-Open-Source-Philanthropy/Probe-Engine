# Probe 2D Engine — From v0.10.0 to v0.13.2: UX Engineering, Core Frame-Loop Optimization & Sprite Editor Report

**`Progress Report`** · **`Probe 2D v0.10.0 → v0.13.2`** · **`Strictly 2D | Zero-WASM`** · **`Target: 4 GB Chromebook | 60 FPS`** · **`Browser (PWA) + Tauri v2`** · **`Dec 12, 2026 • 1:35 AM EST`**

> [!IMPORTANT]
> **Published:** December 12, 2026 — 1:35 AM EST
>
> **Author & Lead Architect:** Cleon Williams *(Forge™ Open Source Philanthropy)*
>
> **Prepared for:** Stakeholders, Indie Game Developers, Contributors & Newsletter Subscribers
>
> **Core Benchmark:** Keep Probe 2D Engine genuinely powerful while running smoothly at 60 [FPS](https://unity.com/blog/frame-rate-in-video-games-explained) on a **4 GB Chromebook**—both in the Browser ([PWA](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/What_is_a_progressive_web_app)) and on Desktop ([Tauri v2](https://www.youtube.com/watch?v=-X8evddpu7M)), with zero heavy installs and zero [WASM](https://www.youtube.com/watch?v=cbB3QEwWMlA) bloat.

*Reader Note: I want this report to make sense whether you have been coding games for years or you are just curious about how a 2D engine comes together. Whenever a technical term appears, I have linked it directly to a game-development guide, creator tutorial, or developer blog so you can click and explore it at your own pace.*

---

## 1. Catching Readers Up — From `v0.10.0` to Today & How C# Fits In

If you are joining the journey here, my earlier [Probe 2D Game Engine Overview](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/Reports/Probe%202D%20Game%20Engine%20Overview.md) laid out the `v0.10.0` core foundation and mission, and my follow-up [Branching History & Zero-Bloat Scaling Report](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/Reports/%5B2%5D%20Probe%202D%20Branching%20History%20Spec%20Report%20Analysis.md) walked through `v0.11.0`, where I hardened the non-linear Undo/Redo tree to keep soft-deleted assets at zero active memory and virtualized the History panel so it scrolls smoothly even at 30,000 steps. Since that `v0.11.0` report, I also polished the History rows to display full `Month Day, Year • Time` stamps so creative branches worked on across different days or months stay immediately distinguishable.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-11_225159020.png?raw=true" alt="History Window showing branches and full date/time timestamps" width="680" />
  <br />
  <em>The History Window showing full <code>Month Day, Year • Time</code> timestamps across branches and individual steps.</em>
</p>

Before diving into everything shipped across **`v0.12.0`** and **`v0.13.2`**, I want to give clear context on my **C# scripting roadmap** so nobody feels dropped into the middle of this conversation.

In the original [Engine Overview](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/Reports/Probe%202D%20Game%20Engine%20Overview.md), I shared my goal of letting developers write classic **Unity 5–2023 C#** scripts inside Probe 2D (while keeping light compatibility guardrails for newer Unity 6 syntax changes). Browsers and lightweight desktop WebViews run JavaScript natively, not C#. Most web tools bridge that gap by shipping a heavy .NET runtime compiled into [WebAssembly (WASM)](https://www.youtube.com/watch?v=cbB3QEwWMlA), which inflates downloads by tens of megabytes and puts real pressure on a 4 GB Chromebook.

My alternative is an offline [Transpiler](https://dev.to/suryaraj1/transpilers-vs-compilers-3ohj). Instead of bundling a giant runtime, Probe will read a developer's C# code, check it for mistakes, and translate it directly into clean JavaScript that talks straight to Probe's live engine. I broke that C# plan into two distinct halves:

* **Part 1** focused on getting the editor workspace ready for scripts of either language—extending the Inspector so it understands C# attributes, building smart cross-panel drag-and-drop wiring, and connecting script diagnostics smoothly alongside the dual-layer Console (which was already introduced back in `v0.11.0` to pair standard developer error codes with beginner-friendly plain-English guidance and click-to-jump inside [Monaco Editor](https://microsoft.github.io/monaco-editor/)).
* **Part 2** is the actual offline C#-to-JavaScript compiler worker and the full library of classic Unity 5–2023 runtime classes (`MonoBehaviour`, `Rigidbody2D`, `Animator`, `AudioSource`, `UnityEngine.UI`, and more) that translated C# scripts execute when you press Play.

Everything from `v0.12.0` through `v0.13.2` grew directly out of finishing Part 1, pausing to think hard about Part 2, and reshaping my build order to make the whole engine faster and cleaner.

---

## 2. `v0.12.0` — User Experience Engineering Across the Workspace

An engine can be technically sound under the hood and still feel tiring to work in if routine tasks demand constant menu hunting, mental math, or losing your place every time you click an object. Across **`v0.12.0`**, I approached the editor panels from a **User Experience Engineering** standpoint—looking closely at where newcomers stall, where experienced builders lose focus, and how small, thoughtful interactions can remove friction before it ever builds up.

### A Faster, More Tactile Inspector

<img align="right" width="270" src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-11_233727403.png?raw=true" alt="Inspector Panel showing Physics 2D Material header attribute and structured sections" />

Game developers spend more time adjusting numbers in the Inspector than almost anywhere else in an editor, so I wanted every control in `InspectorPanel.js` to feel immediate and forgiving.

Instead of tall stacked coordinate fields, the `Transform` card now groups position and scale into compact, color-coded dual-axis rows (`X` in red, `Y` in green). You can type values directly or click and drag across the axis badge itself to scrub numbers smoothly in real time. Every numeric box across built-in components and scripts also runs a safe inline [expression evaluator](https://craftinginterpreters.com/parsing-expressions.html). If you want a platform half as wide or a sprite offset by a third of a unit, you can type `2.4 / 2` or `3 * 1.5` right inside the box and hit Enter—no separate calculator needed, and zero unsafe `eval()`.

<p>
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_002517600.png?raw=true" alt="Compact Unity-style Transform component layout in the Inspector" width="300" />
  <br />
  <em>Compact <code>Transform</code> layout with color-coded, drag-scrubbable X/Y pills and inline math support.</em>
</p>

Scripts written in either JavaScript or C# now turn familiar Unity-style attributes into live Inspector widgets automatically. Adding `[Range(min, max)]` renders a single slider, `[MinMaxSlider(min, max)]` renders a dual-ended bar where you can drag either handle or slide the entire middle span together, and attributes like `[Header("...")]`, `[Tooltip("...")]`, `[Space]`, `[TextArea]`, `[Enum(...)]`, `Vector2`, and `[List(T)]` organize parameters into clean, readable sections with drag-to-reorder arrays—as seen in the Inspector screenshot on the right with clear section dividers like `Physics 2D Material` and structured script groups.

And whenever you find winning movement numbers during live testing, every component's `⋮` menu supports **Copy Component**, **Paste Component Values**, and **Paste Component as New** so you can carry tuned values across Play and Stop sessions effortlessly just as it is handled in Unity.

<br clear="both" />

### Unified Cross-Panel Drag-and-Drop & Voyager-Gold (`#f5b800`) Feedback

Building a scene should feel direct—when you have a sprite, prefab, or script sitting in your Project Panel, you should be able to drag it straight onto the GameObject you want in the Hierarchy or directly onto that object inside the Scene View without stopping to hunt through an "Add Component" dropdown.

One subtle pain point in Unity is that dragging a script onto a busy Scene View gives you no clear visual highlight of which GameObject sits underneath your cursor. When sprites overlap or sit in front of a background, it is surprisingly easy to release the mouse and accidentally attach your script to the wrong object. I wanted Probe 2D to remove that guesswork completely.

To make cross-panel dragging feel unmistakably clear across the Hierarchy, Project Panel, Scene View, and Inspector, I built a unified `DragDropManager` service (`ui.dnd`). Throughout Probe 2D, I use a warm gold highlight called **Voyager-Gold (`#f5b800`)**—an accent color modeled directly after the Probe logo that an AI dubbed "Voyager-Gold" while we were reflecting on the palette, a name I took a liking to—to mark valid drop targets and highlights, paired with clear red feedback whenever a target does not match.

* Dragging a script directly over the Scene View wraps whichever GameObject sits under your pointer in a glowing Voyager-Gold (`#f5b800`) target rim with crisp corner brackets and a live floating action label naming both the script and the exact target (`Attach "PlayerController.js" → "Player"`). You always see which GameObject will receive the script before you let go.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_002859497.png?raw=true" alt="Dragging a script from Project Panel onto a GameObject in Scene View with Voyager-Gold target rim" width="660" />
  <br />
  <em>Hovering a dragged script over a GameObject in the Scene View illuminates it with a Voyager-Gold (<code>#f5b800</code>) target rim and live attachment label.</em>
</p>

* Dragging scripts, sprites, or prefabs directly onto a GameObject row in the Hierarchy attaches the script immediately or spawns the sprite or prefab right inside that GameObject as a child. If you drag a duplicate copy of a script that reads player input onto an object that already has it, Probe pauses with a friendly confirmation dialog warning about doubled movement or conflicting controls before attaching it.

* Beginning a drag from the Hierarchy or Project Panel never steals your current Inspector selection, so any reference slot you want to fill stays right in front of you while you grab the target object. Dropping a `GameObject` onto a typed component or custom script slot automatically extracts the matching component (for example, pulling `Rigidbody2D` or a custom `Health` script off the `Player`), and component cards inside the Inspector can be dragged vertically to reorder or dragged sideways onto a compatible reference slot.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/Cross%20Panel%20Dragging%20of%20Script.gif?raw=true" alt="GIF showing cross-panel dragging of a script onto Scene View, Hierarchy, and Inspector Panel" width="720" />
  <br />
  <em>Live cross-panel dragging in action—targeting a GameObject in the Scene View, dropping into the Hierarchy, and attaching directly inside the Inspector Panel.</em>
</p>

* Dragging an image into the Scene View projects a snapped placement box sized using Unity-style [Pixels Per Unit (PPU)](https://docs.unity3d.com/6000.3/Documentation/ScriptReference/Sprite-pixelsPerUnit.html), or swaps an existing object's texture in place if you hold `Alt`. Dropping raw image files straight from your computer onto the Scene View imports and spawns them in one motion, and dragging any GameObject from the Hierarchy into the Project Panel saves it right away as a reusable `.prefab`.

* Every reference slot also includes a small target button (`⊙`) that opens a searchable **Object Picker** modal for mouse-only assignment, and single-clicking any filled slot navigates to that GameObject or asset and flashes it briefly in Voyager-Gold (`#f5b800`) without replacing whatever you currently have open in the Inspector.

### Quiet Asset Awareness ("Used In" & Project Usage Indicators)

<img align="right" width="260" src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_003905181.png?raw=true" alt="Inspector tab showing Used In section for an active script asset" />

Once a game grows past a couple dozen files, it becomes surprisingly easy to lose track of which sprites, prefabs, and scripts are actually used in a level and which ones are forgotten leftovers. Rather than burying that behind a separate audit window, I wove it quietly into the panels you already look at.

In the Project Panel, any asset actively referenced in your project displays a small Voyager-Gold (`#f5b800`) corner indicator—a solid dot if it is used in a Scene, a hollow ring if it is referenced only inside a Prefab, and nothing at all when unused so the grid stays calm. Typing `:used` or `:unused` into the Project search bar filters the whole project immediately.

<p>
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_003717329.png?raw=true" alt="Voyager-Gold corner dot on an active script in Project Panel" width="135" />
  <br />
  <em>A subtle Voyager-Gold (<code>#f5b800</code>) corner dot signals an actively referenced script in the Project Panel.</em>
</p>

Selecting an asset opens a **"Used In"** section in the Inspector—shown on the right for that same script—listing every Scene, GameObject, Prefab, and even code-level script reference that activates it (for example, a `GameManager` script spawning an `EnemyAI` script). Clicking any row jumps straight to that object in the Hierarchy or opens the activating script in Monaco. If you try to delete an asset or folder that is still referenced somewhere, Probe includes a quiet, non-blocking note inside the confirmation dialog showing exactly where it is used so you do not break a level by mistake.

<br clear="both" />

---

## 3. Why I Paused Transpiler Part 2 to Build Native Systems First

After wrapping up `v0.12.0`, I sat down with AI to compile an exhaustive, 38-section reference covering every classic Unity 5–2023 C# and [Entity-Component](https://gameprogrammingpatterns.com/component.html) API I want Probe 2D to understand. Being completely honest, I would not have been able to assemble a specification that thorough on my own—using AI to map out every class, physics joint, animation state call, audio method, and UI component gave me a bird's-eye view of the entire landscape in one place.

Stepping back and reading through those 38 sections sparked two realizations that completely changed how I sequenced the rest of the roadmap.

### Turning a Year-Long Guessing Game Into Weeks

Seeing every Unity system laid out side by side—sprite slicing, animation controllers, audio mixers, tilemaps, particles, UI text, and 2D physics joints—made a huge trap obvious. If I tried to build **Transpiler Part 2** *before* building the native Probe 2D subsystems it is supposed to compile down to, I would be guessing at function names, data structures, and edge cases for engine features I had not actually coded yet.

Writing a translator against a moving target almost guarantees painful rewrites down the road. Doing it in that order could easily drag Transpiler Part 2 out for months, or even a full year, as I constantly went back to patch old compiler guesses whenever a new subsystem took a different shape.

Flipping the sequence fixes that cleanly. By building Probe's native systems first—starting with the Sprite Editor, then moving into the Animator Window, Object Pooling, Particles, Audio, and UI—every native engine API becomes concrete, tested, and final. Once those native pieces are built and proven, connecting **Transpiler Part 2** to them drops from a drawn-out guessing game down to a focused stretch measured in weeks.

### Stepping Back From Isolated Optimization

My second realization hit while planning the Sprite Editor and looking ahead to the Animator Window. At first, I caught myself looking at the Sprite Editor too narrowly—focusing only on making the slicing canvas feel fast on its own. When I zoomed out to look at how sliced sprite sheets and animated characters would actually interact inside a busy scene on a 4 GB Chromebook, I saw the friction waiting to happen.

Even a super-fast Sprite Editor cannot protect your frame rate if the base game engine underneath is silently creating memory trash or repeating heavy math sixty times every second inside the main [FPS](https://unity.com/blog/frame-rate-in-video-games-explained) loop. The upcoming Animator Window will rely on instant frame swaps, cached bounds, and disciplined memory ceilings. That is why I opted to build the Sprite Editor ahead of the Animator—and why I first paused to tune how the base engine handles physics, transforms, rendering, and memory before building the Sprite Editor on top of it.

---

## 4. Earlier Drafts Abandoned — Stress-Testing Ideas Before Coding

Before writing a single line of code for the Sprite Editor, I stress-tested my own architectural drafts against demanding real-world gameplay—the kind of scenes where a game rapidly spawns dozens of active objects, processes constant collisions, and streams in new artwork mid-action on a 4 GB Chromebook. Double-checking those assumptions twice exposed several ideas that sounded clever on paper but would have caused real friction in production, so I abandoned them early.

### Earlier Drafts Abandoned — Runtime Dynamic Mega-Atlasing

One early draft explored stitching separate sprite sheets together into giant shared textures on the fly while a game is running, a technique called dynamic mega-atlasing (a runtime twist on a [Sprite Atlas](https://docs.unity3d.com/2020.1/Documentation/Manual/class-SpriteAtlas.html)). Looking closer showed three stacked headaches: repacking character and prop sheets at runtime clashes with pre-calculated [UV coordinates](https://learnopengl.com/Getting-started/Textures), leaves un-reclaimed holes in [VRAM](https://www.corsair.com/us/en/explorer/diy-builder/memory/pc-acronyms-explained-ram-vs-vram/) during long play sessions, and risks scrambling how overlapping transparent sprites draw.

Because Probe's WebGL renderer already binds 8 to 16 separate textures inside one [draw call](https://www.youtube.com/watch?v=IrYPkSIvpIw), keeping each sliced sprite sheet as its own standalone texture gives me untouched UVs, clean memory unloading, and fast multi-texture batching with zero runtime repacking cost.

### Earlier Drafts Abandoned — Wall-Clock Memory Timers & Full Off-Screen Sleep

Another early draft proposed unloading textures automatically if they had not been drawn for 10 to 30 seconds. Thinking through real play sessions caught the flaw right away: if a player pauses the game, visits a shop, or reads dialogue for half a minute, a wall-clock timer would wipe active-level artwork out of memory and make objects briefly turn invisible when gameplay resumed.

I replaced wall-clock timers with a high-water-mark [LRU eviction](https://dev.to/abdullahyasir/understanding-lru-cache-efficient-data-storage-and-retrieval-2jnc) ceiling. GPU textures stay warm until [VRAM](https://www.corsair.com/us/en/explorer/diy-builder/memory/pc-acronyms-explained-ram-vs-vram/) crosses 96 MB, at which point only the oldest off-screen textures evict back down to 72 MB. On the CPU side, decoded images stay cached until [RAM](https://www.corsair.com/us/en/explorer/diy-builder/memory/what-does-computer-memory-ram-do/) crosses 128 MB, trimming gently back to 96 MB. When switching levels, unused artwork from the departing scene clears out immediately in one clean sweep. I also capped mid-game GPU uploads to 2 MB or 1.5 milliseconds per frame so streaming a new sprite sheet during active gameplay never causes a visible hitch.

Similarly, while planning the upcoming Animator Window, I scrapped an early idea that put off-screen animated characters completely to sleep. In real games, an off-screen enemy or moving hazard still needs its animation timers and attack triggers to finish on time. Locking the default culling mode to visual-only skipping (`CullRenderOnly`) lets us skip off-screen graphics work while keeping gameplay timing accurate.

---

## 5. Hardening the Base Engine's 60 FPS Loop (`v0.13.0` Core Upgrades)

With those flawed drafts cleared off the board, I tackled the four core systems running on every frame of gameplay.

### Stopping Silent Physics Memory Churn (`src/physics/Physics2D.js`)

Previously, whenever two physics bodies touched or stayed in contact, the physics solver built brand-new JavaScript objects and `Vector2` instances to describe that collision. Across dozens of colliding objects at 60 physics steps per second, thousands of short-lived objects piled up every second and forced the [garbage collector](https://www.youtube.com/watch?v=ham_w48aRJ4) to pause frames while sweeping them away.

I rebuilt `Physics2D.js` around a zero-allocation contact pipeline. The solver now reuses one pre-allocated scratch collision payload, recycles internal contact records from a pool, and skips building collision details whenever neither touching object has a script listening for that event. I also added non-allocating [raycast](https://unitycodemonkey.com/tutorial_text_contents_tinymce.php?v=uDYE3RFMNzk) and overlap checks (`RaycastNonAlloc`, `OverlapCircleNonAlloc`, `OverlapBoxNonAlloc`, and `OverlapPointNonAlloc`) so scripts can scan the world repeatedly without generating temporary arrays.

```javascript
// BEFORE: Every touching pair built 4 brand-new objects on every physics frame.
// With 30 touching objects at 60 FPS, that created over 7,200 throwaway objects every second.
return {
    gameObject: otherEntity,
    relativeVelocity: new Vector2(rvx, rvy),
    normal: new Vector2(nx, ny),
    contactPoint: new Vector2(px, py)
};

// AFTER: The solver updates one reusable "scratch" object in place (zero new memory created).
const p = this._scratchCollision;
p.gameObject = otherEntity;
p.relativeVelocity.set(rvx, rvy);
p.normal.set(nx, ny);
p.contactPoint.set(px, py);
```

Because user scripts read properties like `collision.normal` or `collision.gameObject` right inside their collision handler, updating one shared object in place works identically for the programmer while eliminating collision memory churn completely.

### Zero-Trig Transforms & Cached Bounding Boxes (`src/components/Transform.js`)

Every visible sprite and collider asks its `Transform` where it sits in the world. I added a fast path that skips `Math.cos` and `Math.sin` trigonometry completely whenever an object's rotation is zero—which covers most tiles, walls, platforms, and upright characters.

I paired that with the [dirty flag](https://gameprogrammingpatterns.com/dirty-flag.html) pattern and cached [axis-aligned bounding boxes (AABBs)](https://developer.mozilla.org/en-US/docs/Games/Techniques/2D_collision_detection) that account for custom sprite pivots (the anchor point inside a sprite where rotation and positioning happen, such as the center or the bottom of a character's boots). When an object is standing still, the renderer reads its already-computed bounds directly instead of recalculating four corners every frame. The moment an object moves, its `Transform` marks sibling components like `SpriteRenderer` and `Collider2D` so their cached bounds refresh right away.

### Painter's Order Batching & GPU Budgets (`Renderer.js` & `WebGLBatcher.js`)

In 2D games with transparent edges, drawing overlapping sprites out of order makes characters and props pop visually in front of or behind each other. I updated `Renderer.js` to preserve strict [2D Painter's Order](https://docs.unity3d.com/2020.2/Documentation/Manual/2DSorting.html) (sorting layer, order in layer, and hierarchy order) rather than grouping transparent sprites by texture ID. On frames where nothing changed draw order, the renderer detects that the queue is already sorted and skips sorting altogether.

Inside `WebGLBatcher.js`, I upgraded `drawQuad` to support custom normalized pivots, added accurate [VRAM](https://www.corsair.com/us/en/explorer/diy-builder/memory/pc-acronyms-explained-ram-vs-vram/) tracking that accounts for mipmaps, and wired in the 96 MB high-water-mark eviction guard.

### Decoded Image RAM Accounting (`src/assets/AssetManager.js`)

Keeping uncompressed pixel buffers (`ImageBitmap`) sitting in system [RAM](https://www.corsair.com/us/en/explorer/diy-builder/memory/what-does-computer-memory-ram-do/) can quietly push a 4 GB Chromebook toward tab crashes even when GPU memory looks fine. `AssetManager.js` now tracks exact uncompressed image bytes (`width * height * 4`), trims the oldest unused bitmaps whenever decoded RAM crosses 128 MB, and exposes `releaseUnusedSceneAssets()` for clean level transitions. I also added an instant lookup map for sprite slices (`getSlice`) and automatic UV re-baking whenever a user switches a texture between crisp pixel art (`Point`) and smooth ([Bilinear](https://docs.unity3d.com/2021.3/Documentation/ScriptReference/FilterMode.html) / `Trilinear`) filtering.

---

## 6. Building the Sprite Editor (`v0.13.0`)

With the frame loop tuned and memory ceilings enforced, I built the Sprite Editor pipeline with both **UX Engineering** and low-spec Chromebook discipline guiding every choice.

### Lean Headless Slicing Kept Out of Exported Games (`src/assets/SpriteSlicer.js`)

All image-slicing algorithms live inside a pure, standalone file called `src/assets/SpriteSlicer.js`. Keeping slicing math completely separate from runtime rendering guarantees that exported games ship with zero kilobytes of editor code—they only read tiny pre-baked UV numbers.

Reading a large 4096 × 4096 sprite sheet into memory all at once can spike RAM by more than 64 MB. Instead, `SpriteSlicer.js` streams images in thin 256-row horizontal strips and packs pixel visibility into a compact 1-bit [bitmask](https://www.geeksforgeeks.org/javascript/what-is-bitmasking-in-javascript/) alpha buffer (1 bit per pixel instead of 32 bits), keeping peak slicing memory under 7 MB even on huge sheets. That mask powers Grid slicing by cell size or cell count (skipping blank cells 32 pixels at a time), Automatic slicing using a crash-safe Row-Run [Union-Find](https://cp-algorithms.com/data_structures/disjoint_set_union.html) island detector, tight bounding-box Trimming, and automatic half-texel bleed protection (`0.5 px` inward UV inset on smooth [bilinear-filtered](https://docs.unity3d.com/2021.3/Documentation/ScriptReference/FilterMode.html) textures so neighboring frames never leave faint colored seams along sprite edges).

### Float-First, Dock-Optional Window Design (`DockManager.js` & `SpriteEditorWindow.js`)

From a UX perspective, slicing a detailed sprite sheet inside a narrow bottom panel feels cramped, yet some builders love docking tool windows onto a side or bottom edge on wider screens. Rather than writing one-off docking code inside `HierarchyPanel`, `InspectorPanel`, or `ProjectPanel`, I upgraded `DockManager.js` as a self-contained service on Probe's frozen [Micro-Kernel](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch03.html). Any tool window can now register with `defaultFloating: true` and `allowFloating: true`—opening centered over the workspace with saved window bounds, illuminating magnetic drop guides when dragged to outer screen edges, and docking or undocking freely with zero edits to the core panels.

Inside `SpriteEditorWindow.js`, I chose an event-driven Canvas 2D viewport instead of spinning up a second WebGL context (protecting Chromebooks from browser WebGL context limits). Zoomed-in views use 9-argument source clipping so the browser only paints the pixels currently visible on screen, unselected slice outlines batch into one single stroke path, and idle CPU usage stays at 0%.

Artists can click-drag empty canvas space to draw custom slices, grab 8 corner and edge handles to resize, drag an interactive pivot crosshair (or pick clean presets like Bottom Center for platformer feet), preview Grid slices live inside the `Slice ▾` popover, and undo or redo local experiments safely before clicking **Apply** to commit one compact, UV-stripped step into `HistoryTree`.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_011927476.png?raw=true" alt="Probe 2D Sprite Editor open with a sliced Shinobi sprite sheet" width="760" />
  <br />
  <em>The floating Sprite Editor slicing a Shinobi pixel art sprite sheet (free artwork by <a href="https://craftpix.net/freebies/free-shinobi-sprites-pixel-art/">Craftpix.net</a>), showing slice outlines, resize handles, pivot crosshair, and the Selected Slice mini-inspector.</em>
</p>

### Why Sliced Sprites Add Zero Extra RAM or VRAM

One important question I verified before rolling this out was whether spawning individual frames from a sliced sheet multiplies memory usage. It does not:

```javascript
// A 1024x1024 sprite sheet occupies ONE texture in GPU VRAM (4 MB).
// Each GameObject stores only tiny coordinates pointing to a window inside that same texture:
spriteRenderer.assetId = "hero_sheet_uuid"; // Reuses the exact same 4 MB GPU texture
spriteRenderer.sliceId = "hero_run_0";      // Reads pre-baked u0, v0, u1, v1 (16 bytes)
```

Whether a scene places 1 frame or 100 different frames from the same sprite sheet, the GPU keeps that single texture in VRAM once and batches them together. Because a cropped frame covers fewer screen pixels than the whole sheet, GPU shading work actually drops.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_012239835.png?raw=true" alt="Player GameObject rendering Frame 1 with Inspector showing connected Sprite Asset and active Sprite Slice" width="740" />
  <br />
  <em>Frame 1 of the sliced sprite sheet active on the <code>Player</code> GameObject while the Inspector displays the connected Sprite Asset, active Sprite Slice dropdown, and cropped frame preview.</em>
</p>

---

## 7. Real-World UX Refinements & Bug Fixes (`v0.13.1` – `v0.13.2`)

Putting the Sprite Editor through actual scene-building workflows turned up a few subtle interactions and three real bugs that I tracked down and fixed immediately.

### Expandable Sub-Sprites & Frame-Aware Drag-and-Drop

Inside the Project Panel, any sliced image now shows a compact `▶ N` expand toggle rather than flooding the folder with dozens of tiles automatically. Expanding a sheet lazily creates individual cropped frame tiles that reuse the parent image's already-cached preview URL, costing zero extra image decodes.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_012521248.png?raw=true" alt="Sliced sprite sheet in Project Panel with mouse hovering over the slice expander badge" width="320" />
  <br />
  <em>A sliced sprite sheet stays tidy as a single tile in the Project Panel with a hoverable <code>▶ N</code> expander badge.</em>
</p>

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/image_2026-12-12_012757763.png?raw=true" alt="Expanded sprite sheet showing individual cropped frames inside the Project Panel" width="760" />
  <br />
  <em>Clicking the expander lazily reveals every sliced frame inline inside the Project Panel, ready to double-click or drag straight into the Scene or Inspector.</em>
</p>

I also aligned Scene View and Inspector drag behavior with how artists naturally expect sprite sheets to behave. Dragging a sliced sprite sheet into the Scene View now spawns **Slice 0** at its exact [PPU](https://docs.unity3d.com/6000.3/Documentation/ScriptReference/Sprite-pixelsPerUnit.html) world dimensions instead of dropping the whole uncropped sheet onto the level. Dragging any expanded frame directly into a `SpriteRenderer`'s **Sprite Asset** slot—even when swapping between two frames from the exact same sheet—immediately applies that frame's UVs, pivot, native PPU size, and cropped Inspector preview.

### Tracing & Fixing Three Interconnected Slice Bugs

1. Changing an image's PPU in the Asset Inspector caused sliced GameObjects in the scene to dissolve back into displaying the entire sprite sheet. `SceneManager.createSprite` had not been forwarding `sliceId` into the component schema, and the PPU refresh path reset UVs whenever `sliceId` was empty. Updating `SpriteRenderer.js`, `AssetManager.js`, and `SceneManager.js` locked active slice crops across every PPU adjustment.

2. Re-dragging the same frame onto a `Sprite Asset` slot to refresh a desynced crop was being ignored because the Inspector only compared texture IDs. Adding an `isSliceSynced(...)` check lets a frame drop re-sync right away without forcing the user to click Clear (`×`) first.

3. Reloading the application reverted sliced GameObjects to the full sprite sheet because scenes finished loading slightly before `AssetManager.deserialize()` finished baking slice metadata. Wiring a post-load [deserialization](https://docs.unity3d.com/2023.2/Documentation/Manual/script-Serialization.html) pass (`resolveAllSpriteSlices`) right after assets finish decoding ensures every sliced GameObject wakes up showing its exact saved frame after a reload.

### Context-Aware ("Relative") Component Resets

Clicking **Reset** in a component's `⋮` menu previously forced every property back to static hardcoded defaults. From a UX standpoint, that fought against the creator. If you dragged in a sliced character frame measuring `0.64 × 1.28` world units with its pivot anchored at its boots and clicked Reset on `Collider2D`, the hitbox snapped back to a generic `1 × 1` centered square that no longer matched the character at all.

I upgraded `_resetComponentToDefaults` in `InspectorPanel.js` so component resets understand the GameObject's live context:

```javascript
// When resetting Collider2D on a GameObject that has a SpriteRenderer:
const sr = entity.getComponent('SpriteRenderer');
if (sr) {
    // Match the sprite's real world width and height
    targetW = sr.width;
    targetH = sr.height;

    // Shift the collider center if the sprite's pivot is not in the middle (e.g. boots at y = 1.0)
    targetOffsetX = (0.5 - sr._pivotX) * sr.width;
    targetOffsetY = (0.5 - sr._pivotY) * sr.height;
}
```

In plain terms, when a character's anchor sits at the bottom of their boots (`pivotY = 1.0`), `(0.5 - 1.0)` shifts the collider upward by half the sprite's height so the hitbox wraps around the character cleanly. Resetting `Collider2D` keeps your chosen collider shape (`box`, `circle`, `triangle`, `donut`, etc.) while matching the sibling sprite's real dimensions and pivot offset, and a new **Fit to Sprite** option in the collider's `⋮` menu lets you refit bounds anytime without resetting custom friction or trigger settings. Resetting a `SpriteRenderer` that already has an image assigned preserves your chosen sprite and slice while restoring native PPU dimensions, clean white tint, and full opacity—all recorded as one atomic Undo step.

---

## 8. Where We Stand Today & What I Am Building Next

To make sure everything is easy to follow without wading through file lists or engine shorthand, here is a plain-English snapshot of what is **already finished and working today**, followed by what I am stepping into next.

### Already Completed & Live (`v0.11.0` → `v0.13.2`)

| Version | What Is Finished & Working Right Now |
| :--- | :--- |
| **`v0.11.0`** | **Branching History & Dual-Layer Console.** Full date and time stamps on history steps, smooth scrolling even with tens of thousands of edits, zero wasted memory on deleted images, and the dual-layer Console that jumps straight to problem lines in Monaco Editor. |
| **`v0.12.0` – `v0.12.1`** | **Workspace UX & Drag-and-Drop.** Compact `Transform` controls with inline math, automatic Unity-style Inspector sliders and headers for scripts, component Copy/Paste across Play and Stop, glowing Voyager-Gold (`#f5b800`) drag-and-drop across every panel (with live Scene View target highlighting), searchable Object Picker (`⊙`), click-to-ping navigation, and quiet "Used In" asset tracking. |
| **`v0.13.0`** | **60 FPS Engine Hardening.** Stopped hidden physics memory churn during collisions, sped up position and bounds math for still objects, locked true 2D layering order during rendering, and added automatic RAM and VRAM safety ceilings so big scenes stay steady on a 4 GB Chromebook. |
| **`v0.13.0` – `v0.13.2`** | **Sprite Editor & Smart Slice Workflow.** Floating-to-dockable Sprite Editor with Grid and Automatic slicing, interactive handles and pivots, zero extra memory per frame, expandable frame tiles in the Project Panel, reliable PPU and reload frame persistence, and smart relative component resets (`Collider2D` fitting to the active sprite). |

### What Comes Next — Starting the Animator Window (`v0.14.0`)

Because the Sprite Editor, memory safety ceilings, and fast frame-swapping foundation are all **already done and tested**, I am moving directly into the next major milestone:

1. **The Animator Window (`v0.14.0` — Up Next):** My immediate focus is starting the **Animator Window**—specifically the visual **state-machine** editor where you organize sliced frames into animation clips (like *Idle*, *Run*, *Jump*, and *Attack*) and wire up the rules and transitions between those states (this is the state-machine **Animator Window**, distinct from a timeline-based Animation keyframe window). Everything built in `v0.13.0`—sliced frames, custom character pivots, and fast zero-garbage frame swapping—was engineered specifically so the Animator can play dozens of animated characters smoothly on a Chromebook while keeping off-screen animation timers accurate.

2. **Object Pooling & 2D Particles:** After the Animator is up and running, I will build an engine-level Object Pool so rapidly spawned gameplay objects (like arrows, bullets, loot drops, and enemy waves) are recycled cleanly instead of being created and destroyed mid-action, alongside a lightweight 2D Particle System for sparks, dust, and hit effects.

3. **Native Audio & 2D UI Systems:** Next will be Probe's sound engine (with automatic overlap caps so dozens of simultaneous hits never distort or lag) and a unified 2D UI and text system for menus, HUDs, and dialogue.

4. **C# Transpiler Part 2:** Once those native Probe 2D systems are real, tested, and locked in place, I will circle back to wire up the offline C#-to-JavaScript compiler worker against finished engine targets—turning what would have been months of guesswork into a focused sprint of weeks.

---

## 9. Referenced Learning Resources & Acknowledgments

All inline learning links throughout this report point to independent game-development educators, developer handbooks, and official engineering documentation so readers can learn each concept straight from practical builders rather than dry encyclopedias. With gratitude to the creators, artists, and maintainers of these free resources:

* **Sprite Sheet Artwork Featured in Screenshots** — [**Craftpix.net — Free Shinobi Sprites Pixel Art**](https://craftpix.net/freebies/free-shinobi-sprites-pixel-art/) (used inside the Sprite Editor, Scene View, and Project Panel demonstrations).
* **Game Development Educators & Books** — [**Code Monkey**](https://unitycodemonkey.com/tutorial_text_contents_tinymce.php?v=uDYE3RFMNzk) (2D Raycasting & Layer Masks), **Robert Nystrom** ([*Game Programming Patterns*](https://gameprogrammingpatterns.com/component.html) & [*Crafting Interpreters*](https://craftinginterpreters.com/parsing-expressions.html)), [**LearnOpenGL**](https://learnopengl.com/Getting-started/Textures) (Textures & UV Coordinates), [**Lofi Dev**](https://www.youtube.com/watch?v=IrYPkSIvpIw) (Draw Calls), and [**git-amend**](https://www.youtube.com/watch?v=ham_w48aRJ4) (Memory & Garbage Collection).
* **Engine, Web & Systems Documentation** — [**Unity Documentation & Blog**](https://unity.com/blog/frame-rate-in-video-games-explained) (FPS, Pixels Per Unit, Sprite Atlas, 2D Sorting, Filter Modes, Serialization), [**MDN Web Docs**](https://developer.mozilla.org/en-US/docs/Games/Techniques/2D_collision_detection) (PWAs & 2D AABB Collision), [**Microsoft Monaco Editor**](https://microsoft.github.io/monaco-editor/), [**Fireship**](https://www.youtube.com/watch?v=-X8evddpu7M) (Tauri & WebAssembly), [**Corsair Explorer**](https://www.corsair.com/us/en/explorer/diy-builder/memory/pc-acronyms-explained-ram-vs-vram/) (RAM & VRAM), [**DEV Community**](https://dev.to/abdullahyasir/understanding-lru-cache-efficient-data-storage-and-retrieval-2jnc) (Transpilers & LRU Caching), [**GeeksforGeeks**](https://www.geeksforgeeks.org/javascript/what-is-bitmasking-in-javascript/) (JavaScript Bitmasking), [**CP-Algorithms**](https://cp-algorithms.com/data_structures/disjoint_set_union.html) (Disjoint Set Union), and **O'Reilly / Mark Richards** ([*Software Architecture Patterns*](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch03.html)).

*Attribution: All linked articles, videos, books, sprite artwork, documentation, and trademarks belong to their respective authors and organizations. Referenced for educational clarity, visual demonstration, and reader accessibility only.*

---

## 10. Read the Previous Reports in This Series

> ### ← Catch Up on the Earlier Probe 2D Reports
>
> Missed how this architecture started or want to see how the branching Undo/Redo tree scales to 30,000 steps with zero memory bloat on tombstoned assets? Jump back into the first two reports in the series:
>
> * **[← Read Report 2: Branching History & Zero-Bloat Scaling (`v0.11.0`)](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/Reports/%5B2%5D%20Probe%202D%20Branching%20History%20Spec%20Report%20Analysis.md)**
> * **[← Read Report 1: Probe 2D Game Engine Overview, Architecture & Mission (`v0.10.0`)](https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/Reports/Probe%202D%20Game%20Engine%20Overview.md)**

---

**Signed:**

**Cleon Williams** — *Author & Lead Architect, Probe 2D Engine*

*Forge™ Open Source Philanthropy • December 12, 2026*

*Disclosure: All architectural design, engineering decisions, benchmarks, and technical content in this report are authored by Cleon Williams (Probe 2D Engine). Gemini AI was used to assist with compiling the 38-section Unity API coverage reference, Markdown structuring, formatting, and presentation styling.*
