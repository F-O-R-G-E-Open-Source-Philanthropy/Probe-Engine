# Probe 2D Engine: Branching History & Zero-Bloat Scaling Report

**`Spec Analysis`** · **`Probe 2D v0.11.0`** · **`Target: 4 GB Chromebook | 60 FPS`** · **`Browser (PWA) + Tauri v2`** · **`Dec 7, 2026 • 8:42 PM EST`**

> [!IMPORTANT]
> **Published:** December 7, 2026 — 8:42 PM EST  
> **Author & Lead Architect:** Cleon *(F.O.R.G.E. Open Source Philanthropy)*  
> **Prepared for:** Stakeholders, Indie Game Developers, Contributors & Newsletter Subscribers  
> **Core Benchmark:** Keep Probe 2D Engine genuinely powerful while running smoothly on a **4 GB Chromebook**—both in the Browser (PWA) and on Desktop (Tauri v2), with zero heavy installs and zero WASM bloat.

---

## 1. Why We Even Looked Into This (The Inspiration)

Most software—even massive industry-standard creative tools and game engines—sticks to a **linear Undo/Redo stack**. If you undo 10 steps to check something and accidentally nudge one object, those 10 steps of work are wiped out forever.

We already knew one big reason why most apps avoid non-linear branching history: **heavy asset bundling**. If you snapshot full images, scenes, and binary data on every undo step, memory explodes fast. That is why we built Probe's **`HistoryTree`** as a lightweight **text-based atomic delta node tree** paired with **binary asset tombstoning** from day one.

<p align="center">
  <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/Demonstrating%20Branching%20History%20Paths.gif?raw=true" alt="Demonstrating non-linear branching history paths in Probe 2D Engine" width="820" />
  <br />
  <sub><em>Non-linear branching in action: loading an existing history branch and jumping directly across timelines without losing prior work.</em></sub>
</p>

Still, I wanted to be honest with ourselves and ask a harder question:

> *"Other than heavy asset bundling—which we already solved with our text node tree—why do most apps STILL avoid branching Undo/Redo? Did we overlook something that could bite us later?"*

So we put our own architecture under the microscope against a full technical stress analysis covering **live runtime state**, **JavaScript Garbage Collection (GC)**, and **Tauri IPC bottlenecks**.

The result was eye-opening. About 70% of the scary warnings didn't apply to Probe because our Micro-Kernel and Edit-Mode isolation already neutralized them—**but the audit did expose 3 real scaling oversights** sitting in our live code that would have slowed down a Chromebook once a project grew into thousands of history steps.

Instead of sweeping them under the rug or chasing an over-engineered rewrite, we patched all three cleanly. This report breaks down what we found, how average applications handle it, and why our upgraded architecture puts Probe in a league of its own.

---

## 2. How the Average App Does It vs. How Probe 2D Does It

| Capability | The Average App / Game Engine | Probe 2D Engine (After This Upgrade) |
| :--- | :--- | :--- |
| **Undo/Redo Model** | **Linear Stack:** Undo 5 steps, make 1 edit, and your previous timeline is destroyed forever. | **Persistent Branching Tree:** Undoing and editing forks a new visual subway-track branch (`● Main` vs. `⑂ Branch 2`). Nothing is lost, and you can jump across timelines anytime (`Ctrl+H`). |
| **History Depth & Survival** | Typically capped at 20–50 steps in volatile RAM; wiped the moment you close the app. | Project-scoped & persistent across restarts: up to **2,000 nodes** in Browser IndexedDB and **30,000+ nodes** via append-only `.jsonl` journaling in Tauri Desktop. |
| **Deleted Asset Recovery** | Either hard-deletes assets (breaking Undo) or keeps uncompressed images hogging RAM/VRAM indefinitely. | **Zero-RAM Binary Tombstoning:** Soft-deleted assets immediately drop to **$0\text{ bytes}$ of active RAM/VRAM**, while the compressed original blob stays vaulted on disk/IDB for instant off-thread resurrection. |
| **History UI Rendering** | Mounts every history step as a live DOM element, stalling the UI once history grows large. | **Windowed Virtualization:** Keeps active DOM rows capped at **$\sim 25\text{–}35$ rows**, whether your project has 20 steps or 30,000 steps. |
| **Edit-Mode Runtime Overhead** | Often keeps physics colliders, live buffers, or heavy scene snapshots warm in memory while editing. | **Strict Play/Edit Isolation:** Zero physics bodies in Edit Mode (`planck.World` is destroyed on Stop), zero shader recompiles on branch switch, and idle-deferred safety baselines. |

---

## 3. Accountability Check: What We Already Had Right vs. What We Caught

Transparency matters. If you want to build serious tools, you don't pretend every part of your first pass was flawless—you audit it, call out the real gaps, and fix them properly.

### What Was Already Handled by Probe's Core Design
* **No Physics or Shader Stalls on Branch Switch:** Probe's `Physics2D.js` (Planck.js) only instantiates `planck.World` during Play Mode and tears it down completely on Stop. History navigation is strictly locked out during Play Mode, and our `WebGLBatcher` compiles one universal 2D shader once at boot. Jumping across 200 history nodes triggers **zero collider rebuilds** and **zero shader recompilations**.
* **No Heavy JSON IPC Payloads:** Our Tauri desktop bridge never ships full scene trees back and forth over JSON on branch switches—the `HistoryTree` lives right in memory with $O(1)$ `Map` lookups and writes compact append-only journal lines.
* **No Rust/WASM Rewrite Needed:** Rewriting the state tree in Rust + WebAssembly would have broken our **100% Browser PWA + Tauri v2 Desktop parity** and violated our zero-WASM Chromebook rule. The real fixes belonged right inside our clean ES6 modules.

### The 3 Real Scaling Oversights We Caught & Fixed

```mermaid
flowchart LR
    A[Audit Question:<br/>What did we overlook?] --> F1[1. AssetManager.js<br/>Tombstoned ImageBitmaps<br/>lingered in RAM]
    A --> F2[2. HistoryTree.js<br/>Sync JSON.stringify on every edit<br/>+ intermediate branch decodes]
    A --> F3[3. HistoryPanel.js<br/>Unbounded SVG DOM rows<br/>at 2k - 30k nodes]
    F1 --> S1[releaseDecodedAsset<br/>0 Bytes Active RAM/VRAM<br/>+ Off-Thread Restore]
    F2 --> S2[Idle Baseline + Deferred LCA Sync<br/>+ 150ms Debounced Tauri Head]
    F3 --> S3[Windowed Virtual Scroll<br/>~25-35 Mounted Rows Max]
```

---

## 4. Deep Dive Into the Three Upgrades

### Upgrade 1: Zero-RAM Binary Tombstoning (`src/assets/AssetManager.js`)
* **The Oversight:** When a user soft-deleted an image so Undo could still bring it back, we flipped `tombstoned = true` and invalidated the WebGL GPU texture—but the decoded `ImageBitmap` and browser `ObjectURL` stayed parked in active RAM. Delete 20 large HD sprites during a level-design session on a 4 GB Chromebook, and you'd quietly burn tens of megabytes of RAM on invisible assets.
* **The Fix:** We added **`releaseDecodedAsset(assetId)`**, wired directly into `deleteItem()`, `purgeTombstonedAsset()`, and `HistoryTree` re-tombstoning. The second an asset is tombstoned, Probe calls `ImageBitmap.close()`, revokes its `ObjectURL` via `ProbeFS`, clears the cache entries, and drops the GPU texture. We also guarded in-flight `preloadImage()` calls so an image deleted mid-decode closes immediately instead of leaking.
* **How Branch Return Stays Instant:** Only the *decoded* RAM/VRAM handle is freed—the compressed PNG/WebP/JPG stays safely vaulted in `ProbeFS` (IndexedDB `blobs` + Tauri disk). When you jump back to a branch where that image exists:
  1. Metadata flips `tombstoned = false` synchronously in $O(1)$ (`< 1 ms`), so the Hierarchy, Project Panel, and Inspector update right away.
  2. `createImageBitmap(blob)` decodes the image on a **background worker thread** (zero main-thread freeze).
  3. The moment decoding finishes ($\sim 2\text{–}8\text{ ms}$), `EVENTS.RENDER_REQUESTED` triggers a clean WebGL texture upload on the next frame.

---

### Upgrade 2: Zero-Churn Ledger & Smart LCA Traversal (`src/core/HistoryTree.js` `v3.1.0`)
* **The Oversight:** We spotted three subtle performance leaks that only show up during heavy, fast editing:
  1. Our self-observing safety net (`_captureBaselineSnapshot`) ran `JSON.stringify(serializeActiveScene())` synchronously after every single edit, undo, or redo—creating unnecessary short-lived string garbage during rapid `Ctrl+Z` bursts.
  2. During a cross-branch **Lowest Common Ancestor (LCA)** `jumpTo()` across dozens of nodes, if an image was deleted and restored multiple times along the path, it could trigger wasted intermediate `createImageBitmap()` decodes.
  3. Rapidly tapping `Ctrl+Z` / `Ctrl+Y` in Tauri Desktop fired unthrottled IPC writes to `.probe/history.head.json` on every keystroke.
* **The Fix:**
  1. **Idle-Deferred Baseline:** Replaced synchronous baseline stringification with an idle-deferred refresh (`250 ms` debounce + `requestIdleCallback`). Rapid edits, gizmo drags, and undo bursts now incur **zero `JSON.stringify` GC churn**, while keeping the unobserved-mutation safety net 100% intact.
  2. **Net-State Deferred Asset Sync (`_deferredAssetSync`):** During `jumpTo()`, Probe tracks every asset whose tombstone state flips across the entire `upPath` + `downPath` and executes **one single net-state pass** at the destination. Each touched image is decoded or released **at most once**.
  3. **Debounced Tauri Head Persistence (`150 ms`):** Coalesces rapid Undo/Redo/Branch-Jump bursts into a single clean disk write (and flushes immediately on explicit project save).

---

### Upgrade 3: Virtualized Subway-Track History Renderer (`src/ui/HistoryPanel.js` `v3.4.0`)

<table>
  <tr>
    <td width="56%" valign="top">
      <p><strong>The Oversight:</strong> Our History Panel draws a crisp, hierarchical subway-track branch graph with colored lanes and <code>&lt;svg&gt;</code> rails inside its docked tab. Previously, every node in the tree was mounted into <code>#history-node-list</code> at once. At 50 steps that feels instant—at 2,000 steps (Browser cap) or 30,000 steps (Tauri cap), mounting thousands of buttons and SVG elements would wreck layout performance on a Chromebook.</p>
      <p><strong>The Fix:</strong> We rebuilt the list into a <strong>windowed virtualized viewport</strong>:</p>
      <ul>
        <li><strong>Fixed-Height Windowing (<code>28 px</code> rows + <code>6</code>-row overscan):</strong> A virtual spacer keeps the exact native scrollbar height, while the inner viewport translates with <code>transform: translateY(...)</code> and mounts <strong>only the rows currently on screen</strong> (~25–35 DOM nodes max, even at 30,000 steps).</li>
        <li><strong>Zero-Churn Scroll Guard:</strong> Scroll events are passive and coalesced into <code>requestAnimationFrame</code>. If scrolling stays inside the same mounted slice, the renderer exits with <strong>zero DOM work</strong>.</li>
        <li><strong>Single Delegated Click Listener + <code>ResizeObserver</code>:</strong> Eliminated per-row listener allocations and added automatic slice recalculation whenever you drag-and-dock the History tab across Left, Right, and Bottom panels.</li>
      </ul>
    </td>
    <td width="44%" valign="middle" align="center">
      <img src="https://github.com/F-O-R-G-E-Open-Source-Philanthropy/Probe-Engine/blob/main/IMG's/report/History%20Tb%20View.gif?raw=true" alt="Probe 2D History Tab Hierarchical Branch View" width="100%" />
      <br />
      <sub><em>Docked History Tab showing permanent hierarchical lanes and virtualized subway-track navigation.</em></sub>
    </td>
  </tr>
</table>

---

## 5. Impact Summary: Protecting the Chromebook Benchmark

<details open>
<summary><strong>Before vs. After Engineering Metrics (At Scale: 2,000–30,000 History Nodes)</strong></summary>

| Metric | Before This Upgrade | After This Upgrade |
| :--- | :--- | :--- |
| **Active RAM/VRAM of Soft-Deleted Images** | Full uncompressed `ImageBitmap` + `ObjectURL` retained until pruned | **$0\text{ bytes}$** (immediately closed & revoked; compressed blob vaulted on disk/IDB) |
| **Sync `JSON.stringify` Allocations During Rapid Edits / `Ctrl+Z`** | 1 full scene serialization per edit/undo tick | **$0$** (deferred to browser idle time) |
| **Intermediate Image Decodes on Cross-Branch LCA Jumps** | Up to $N$ redundant decodes along path | **At most $1$** (net destination state only) |
| **Mounted DOM Rows in History Panel (at 30,000 Nodes)** | $30,000$ buttons + $30,000$ SVGs | **$\sim 25\text{–}35$ rows** (constant $O(1)$ viewport cap) |
| **Tauri IPC Head Writes During 20-Tap `Ctrl+Z` Burst** | $20$ sequential IPC writes | **$1$ coalesced write** (`150 ms` debounce) |
| **Edits Required to Frozen `Engine.js` Micro-Kernel** | — | **$0$ lines touched** |

</details>

---

## 6. What This Means Going Forward

This upgrade wasn't about chasing flashy buzzwords—it was about making sure the **foundation holds up under real game development** on modest hardware.

* **For Game Developers & Learners:** You can experiment freely, delete sprites, try wild level layouts on a side branch, and jump back to your main timeline hours or days later without worrying about losing work or lagging out your machine.
* **For Stakeholders & Enthusiasts:** Probe 2D Engine continues to prove that a pure-JavaScript, zero-WASM, dual-target (Browser PWA + Tauri v2) engine can ship desktop-grade capabilities—like persistent branching history, Planck.js 2D physics, and Unity-familiar workflows—while staying lean enough to run on a school Chromebook.

With the History and Asset memory pipeline hardened from top to bottom, we're in an awesome spot to roll right into our next major UX milestone: **Unity-grade Inspector sliders, typed component slots, and unified cross-panel drag-and-drop (`v0.12.0`).**

---

<table align="center">
  <tr>
    <td align="center">
      <strong>Missed the big picture on how Probe 2D Engine is built?</strong><br /><br />
      <a href="./Probe%202D%20Game%20Engine%20Overview.md"><strong>&larr;&nbsp;&nbsp;Read Previous Report: Probe 2D Game Engine Overview&nbsp;&nbsp;&rarr;</strong></a>
    </td>
  </tr>
</table>

---

**Signed:**  
**Cleon** — *Author & Lead Architect, Probe 2D Engine*  
*F.O.R.G.E. Open Source Philanthropy • December 7, 2026*

*Disclosure: All architectural design, engineering decisions, benchmarks, and technical content in this report are authored by Cleon (Probe 2D Engine). Gemini AI was used to assist with Markdown structuring, formatting, and presentation styling.*
