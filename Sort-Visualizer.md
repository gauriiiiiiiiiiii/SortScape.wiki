**Sort Visualizer**   
A **real-time sorting algorithm visualizer** that animates how classic sorts (Bubble, Selection, Insertion, Merge, Quick, Heap, Shell, Counting, Radix, TimSort) operate It shows **live metrics**—comparisons, swaps/moves, execution time—so users see *why* algorithms differ, not just final results

**What problem does it solve?**  
Sorting is often taught with static diagrams. This tool makes it **interactive and measurable**: users change array size/speed, generate distributions (random/partial/reverse), and watch the algorithm’s actual steps, helping them internalize complexity trade-offs

**Motivation & Idea**  
From DSA prep/teaching: peers struggled to “see” pivoting, merging, or heapifying. I wanted a **no-dependency**, **in-browser** tool that’s fast enough to demo live and simple enough to embed in classrooms or blogs

---

**Technical Stack**

**Technologies**

* **Vanilla JavaScript (ES6+)** — algorithm implementations, animation loop, instrumentation (counters)  
* **HTML5 Canvas** — high-FPS rendering, driven by requestAnimationFrame  
* **CSS (Grid/Flex)** — responsive layout, color states (compare/swap/idle)

**Why this stack?**

* Canvas \+ rAF gives **buttery smooth redraws** for frequent updates; fewer layout thrashes than DOM/SVG  
* Vanilla JS keeps focus on **algorithm correctness & complexity** (no framework overhead)  
* Zero dependencies → **instant load**, easy to host on GitHub Pages

**Alternatives considered**

* **SVG/D3**: great for interactivity but heavier for per-frame bar redraws  
* **React**: component diffing is overkill for per-bar animations at 60fps  
* **WebGL**: fastest, but dev complexity isn’t worth it for 2D bars

**Database / Backend**  
None—**fully client-side**. No persistent data or server APIs.

**Design patterns**  
**Strategy**: each algorithm exposed behind a common sort(arr, onStep) interface  
**Observer/Pub-Sub (lightweight)**: algorithms emit “compare / swap / move” events the UI listens to  
**State machine** for run states: idle → running → paused → finished/aborted  
**Factory** for generating arrays (random/partial/reverse)

---

**Architecture & Design**

**System architecture (client-only)**  
 Controls Panel ⇄ **Controller** → **Algorithm Engine (Strategy)** → **Step Stream** → **Renderer (Canvas)**  
 ↘ **Metrics (counters, time)**

**Monolith or microservices?**  
Single-page, **monolithic front-end**

**APIs**  
No external APIs. Internal “API” is the **uniform algorithm contract** (inputs: array \+ callbacks; outputs: yielded steps)

**Codebase structure**

* main.js – app bootstrap, controller, run loop, metrics  
* algorithms/ – each algorithm module (shared helpers for partition/merge/heapify)  
* renderer/ – canvas drawing primitives, color policy  
* utils/ – array generators, shuffles, throttling/debouncing  
* style.css, index.html

**Flow of data**  
User sets size/speed → Controller creates array → runs selected algorithm → algorithm **yields steps** (compare(i,j), swap(i,j), write(i,val)) → Renderer paints → Metrics update in real time

**Scalability considerations**

* **Frame budgeting** with requestAnimationFrame to avoid jank  
* **Batching steps** per frame to cap draw calls  
* **Object reuse** to reduce GC  
* Clear separation of **compute vs render** so Web Workers/WASM can be added later

---

**Implementation & Features**

**Core features**

* Algorithms: **Bubble, Selection, Insertion, Merge, Quick, Heap, Shell, Counting, Radix, TimSort**  
* **Interactive controls**: size (5–100), speed (0.1×–5×), regenerate arrays (random/partial/reverse)  
* **Color cues**: red \= compare, green \= swap/move  
* **Live metrics**: time (ms), comparisons, swaps/moves

**How feature X is implemented (example: Quick Sort)**

* **Partition (Lomuto/Hoare)** wrapped to **emit steps** for every compare/swap  
* Stable timer starts on first step; metrics counters increment via callbacks  
* Tail recursion minimized; large inputs switch to **iterative stack** to avoid call-stack overflow

**Most challenging module**

* **TimSort** (hybrid of Insertion \+ Merge with runs) Tuning run detection and galloping while still **emitting granular steps** for visualization required careful instrumentation

**Auth/Authorization**  
N/A (no accounts)

**Caching**  
Not required. Arrays are generated in memory; rendering is CPU-bound

**Errors & exceptions**

* Guardrails on inputs (size bounds, speed range)  
* Safe-stop: “Abort” flips a flag the loop checks between batches  
* Try/catch around the animation loop; UI resets on failure

**Validation & sanitization**

* All inputs **clamped**; no HTML/JS injection surfaces (no user text)  
* If URL params are used, they’re parsed with allow-lists \+ numeric coercion

---

**Performance & Optimization**

* **requestAnimationFrame** synchronization to display’s refresh rate  
* **Batched drawing**: compute multiple algorithm steps per frame, then **single canvas redraw**  
* **No DOM churn**: canvas only; metrics update via minimal text nodes  
* **Memory reuse** in Merge/Counting to avoid repeated allocations  
* **Debounced controls** to prevent event storms  
* **Heapsort** uses in-place heapify (O(1) extra space)

**Pagination/Lazy loading**  
Not applicable (data stays in memory). **Lazy rendering** achieved via batched frames

**API latency**  
N/A (no network). UI latency minimized via batching \+ short tasks per frame

**High traffic**  
Static site can be CDN-served. Compute is client-side—**each user scales themselves**

---

**Security**

* **No server, no PII**: minimizes attack surface  
* Hosted on **HTTPS** (GitHub Pages)  
* If embedding elsewhere: recommend **CSP** \+ SRI for assets  
* XSS/CSRF/SQLi are not applicable without forms/server; still, UI uses **strict input clamping**

---

**Testing & Deployment**

**Testing**

* **Manual exploratory** test matrix (sizes, patterns, extreme speeds)  
* Oracle checks: after run, assert array is sorted and **metrics are consistent** (e.g., Counting/ Radix use moves, not swaps)  
   *(Planned)*: lightweight **Jest** unit tests for each algorithm with seeded arrays

**Deployment**  
**GitHub Pages** (static hosting)

**CI/CD**  
Simple GitHub Actions can build/lint and auto-deploy on main *(If needed, add ESLint \+ Prettier checks before deploy)*

**Version control & collab**  
Git/GitHub. Conventional commits & PR reviews if team grows

---

**Challenges & Problem Solving**

* **Keeping 60fps while instrumenting every step**: solved with **batched steps per frame** and a single canvas redraw  
* **Reconciling correctness vs showability**: e.g., Counting/Radix don’t do comparisons; I **count “moves”** to reflect work done and avoid misleading comparison counts  
* **Cancel/Restart mid-run**: added an **abort flag** checked between batches to safely stop animations and reset metrics

**Trade-offs**

* Chose Canvas for speed over SVG accessibility. Documented A11y limitations and offered slower “highlight-only” mode as a fallback

---

**Impact & Evaluation**

* **Audience**: students, instructors, interview prep  
* **Benchmarks** (on typical laptop/Chrome): with 100 bars, most algorithms render smoothly at 60fps except worst-case Bubble/Selection at very slow speed (intentionally slowed for learning)  
* **Feedback**: users find **speed control \+ distribution presets** especially helpful to reveal best/worst cases

**Tracked metrics**  
**Execution time (ms)**, **comparisons**, **swaps/moves**; shown live and reset per run

---

**Scalability & Future Work**

**To support huge arrays / side-by-side**

* Move compute to **Web Workers** to keep UI main thread free  
* Optional **WASM** kernels for tight loops (e.g., radix/counting)  
* **Snapshot diff rendering** (only repaint changed bars)  
* **Side-by-side comparison mode** (two canvases, sync’d seeds)

**Features to add**

* **Pause/step-through** debugger  
* **Export** results (CSV/GIF)  
* **A11y**: textual narration of steps; high-contrast/ colorblind palettes; keyboard only

**Architecture improvements**

* Formalize **Step DSL** (schema) for consistent rendering across algorithms  
* Add **plugin system** so others can drop in custom sorts

**Coupling**

* **Loosely coupled**: algorithms ↔ renderer (via events)  
* **Tighter**: controller ↔ renderer (UI timing), but still swappable

---

**Project Management & Collaboration**

* Solo project; iterative mini-sprints (feature → test → polish)  
* **GitHub Projects** for TODO/in-progress/done; **Issues** for bugs/ideas  
* Docs in README (how to run, supported algorithms, known limitations)

---

**Data Structures & Algorithms (DSA Angle)**

**Data structures used**

* Arrays (primary)  
* **Binary heap** (Heapsort)  
* **Counting buckets** (Counting/Radix)  
* Auxiliary arrays (Merge, Counting)

**Optimization examples**

* **Heapsort** in-place heapify reduces space;  
* **Merge** uses a single reusable buffer;  
* **Quick Sort** tail recursion elimination; median-of-three pivot is optional

**Time & space complexities**

| Algorithm | Time (avg) | Time (worst) | Space |
| ----- | ----- | ----- | ----- |
| **Bubble** | O(n²) | O(n²) | O(1) |
| **Selection** | O(n²) | O(n²) | O(1) |
| **Insertion** | O(n²) | O(n²) | O(1) |
| **Merge** | O(n log n) | O(n log n) | O(n) |
| **Quick** | O(n log n) | O(n²) | O(log n) stack |
| **Heap** | O(n log n) | O(n log n) | O(1) |
| **Shell** | \~O(n^1.3) (gap-seq dependent) | varies | O(1) |
| **Counting** | O(n \+ k) | O(n \+ k) | O(n \+ k) |
| **Radix (LSD)** | O(d·(n \+ k)) | O(d·(n \+ k)) | O(n \+ k) |
| **TimSort** | O(n log n) | O(n log n) | O(n) |

*Notes*: Counting/Radix use **moves** not comparisons; Heap/Quick are **in-place**; Merge is **stable**, Quick/Heap/Shell are **not** (vanilla versions)

**Why use a heap here?**  
Heapsort ensures O(n log n) worst-case with **in-place** memory—ideal to contrast with Quick’s worst-case but lower constants in practice

---

**Behavioral / HR**

**What did you learn?**  
Translating theory → **observable animations** sharpens understanding  
Balancing **performance vs. clarity** (batching, step DSL)  
Designing **uniform interfaces** (Strategy) accelerates extensibility

**How did you grow?**  
Stronger at performance profiling in the browser, writing **deterministic instrumentation**, and communicating algorithm trade-offs to non-experts

**A challenge & resolution**  
Early versions stuttered at large sizes. I profiled with DevTools, found the bottleneck in per-step redraws, then **batched steps** and reduced GC—fixing jank without dumbing down visuals

**If starting over**  
Add **unit tests per algorithm** on day one, and architect the step stream as a formal schema to simplify new algorithms

**Most proud of**  
The **live metrics \+ color semantics** that make invisible operations (like Counting’s writes) intuitive for learners

---

