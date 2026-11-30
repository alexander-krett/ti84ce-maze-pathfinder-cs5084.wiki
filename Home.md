# TI-84 Plus CE Pathfinding Sandbox Wiki

Welcome to the documentation hub for the **TI-84 Plus CE Pathfinding Sandbox** (`ti84ce-maze-pathfinder-cs5084`). This project implements interactive maze generation and graph pathfinding across four targets sharing one design:

1. **`PATHFIND.8xp` (C / eZ80 Edition)** — Native TI-84 Plus CE executable built with CE C Toolchain v15.0, rendering directly to dual 320x240 VRAM buffers with hardware keypad matrix scanning.
2. **`PATHBAS.8xp` (TI-BASIC Edition)** — Standalone, editable TI-BASIC program tokenized by `scripts/build_basic.py` for stock TI-84 Plus CE OS, using precomputed 32x20 mazes for instant loading.
3. **`pathfind_sim` (Desktop Terminal Simulator)** — Native C11 POSIX terminal application for macOS and Linux, paired with a native automated test suite (`test_runner`).
4. **WebAssembly Browser Sandbox** — Portable C11 core compiled with Emscripten to run interactively in the browser at [alexander-krett.github.io/ti84ce-maze-pathfinder-cs5084](https://alexander-krett.github.io/ti84ce-maze-pathfinder-cs5084/).

---

## Architecture

The codebase separates portable algorithmic logic from calculator hardware, web bindings, and desktop host I/O:

| Directory | Responsibility |
| --- | --- |
| `src/core/` | Portable C11 grid (`32x20`), binary min-heap (`minheap.c`), search engine (`pathfind.c`), maze generators (`maze.c`), and timing abstraction (`benchmark.h`). |
| `src/ce/` | TI-84 Plus CE backend: dual-buffered 320x240 LCD graphics (`gfx_ce.c`), bitmap font (`font_ce.h`), memory-mapped keypad scanning (`input_ce.c`), and main loop (`main.c`). |
| `src/host/` | Native desktop unit test suite (`test_main.c`) and ANSI terminal simulator (`sim_main.c`). |
| `src/basic/` | Plain-text TI-BASIC source (`PATHBAS.tibasic`) compiled into an editable `.8xp`. |
| `src/web/` & `web/` | WebAssembly C bindings (`web_api.c`) and browser canvas UI (`index.html`, `style.css`, `app.js`). |
| `scripts/` | TI-BASIC tokenizer (`build_basic.py`), CEmu setup/ROM assembler/AutoTester runner (`cemu.py`), and unit tests (`test_cemu.py`, `test_basic.py`). |
| `docs/` | Detailed guides for the [TI-BASIC edition](https://github.com/alexander-krett/ti84ce-maze-pathfinder-cs5084/blob/main/docs/ti-basic.md) and [CEmu ROM dumping & testing](https://github.com/alexander-krett/ti84ce-maze-pathfinder-cs5084/blob/main/docs/cemu.md). |

### Embedded & eZ80 Design Choices

- **Zero floating-point math in search loops:** Heuristics and step costs use integer arithmetic (`STEP_COST = 10` per grid move in `src/core/types.h`).
- **Static allocation:** Search state (`pathfind_context_t`) uses fixed-size arrays sized for `GRID_NUM_CELLS` (`640` cells on a `32x20` grid) and is declared `static` in `src/ce/main.c` to stay within calculator stack limits.
- **Explicit integer widths:** Core types use `<stdint.h>` (`uint8_t`, `uint16_t`, `uint24_t`, `int24_t`) suited to the 24-bit eZ80 architecture.

---

## Algorithms, Heuristics, and Mazes

### Search Algorithms (`algorithm_t`)
- **A\*** (`ALG_ASTAR`) — Optimal weighted search using `f = g + h`.
- **Dijkstra** (`ALG_DIJKSTRA`) — Uniform-cost optimal search (`h = 0`).
- **Greedy Best-First** (`ALG_GREEDY_BFS`) — Fast heuristic-driven search (`f = h`).
- **Breadth-First Search** (`ALG_BFS`) — Unweighted level-order shortest-path search.

### Heuristics (`heuristic_t`, used by A\* and Greedy Best-First)
- **Manhattan**
- **Euclidean**
- **Chebyshev**
- **Octile**

### Maze Generators (`maze_type_t`)
- **Prim's** (`MAZE_PRIMS`)
- **Kruskal's** (`MAZE_KRUSKALS`)
- **Recursive Division** (`MAZE_RECURSIVE_DIVISION`)
- **Open Grid / Clear** (`MAZE_CLEAR`)

Every search tracks **nodes expanded**, **peak open-set size**, **path length**, and **elapsed execution time**.

---

## Controls

### Calculator Editions (`PATHFIND.8xp` & `PATHBAS.8xp`)

| Key | Action |
| --- | --- |
| **Arrow keys** | Move cursor (or move Start/Goal when marker mode is active) |
| **2nd** or **Enter** | Toggle wall at cursor |
| **Alpha** | Cycle cursor mode: Wall editing -> Move Start -> Move Goal |
| **Y= (F1) / ALG** | Cycle search algorithm |
| **Window (F2) / HEUR** | Cycle heuristic (used by A\* and Greedy Best-First) |
| **Zoom (F3) / MAZE** | Cycle and generate maze (`PATHFIND` advances and generates the displayed maze; `PATHBAS` loads the `NEXT` precomputed maze) |
| **Trace (F4) / VIEW** | Toggle between Animated and Result-Only search modes |
| **Graph (F5) / RUN** | Start search, cancel while animating, or reset finished search |
| **Clear** | Clear active/finished search overlay; if idle, clear all walls |
| **Mode** | Cleanly restore hardware/display state and return to TI-OS |

### Desktop Terminal Simulator (`pathfind_sim`)

| Key | Action |
| --- | --- |
| **Arrow keys** or **W / a / s / d** | Move cursor |
| **Space** or **Enter** | Toggle wall at cursor |
| **S / O** | Move Start to cursor |
| **G** | Move Goal to cursor |
| **1 / A** | Cycle algorithm |
| **2 / H** | Cycle heuristic |
| **3 / M** | Generate maze |
| **4 / R** | Toggle Animated vs. Instant mode |
| **5 / X** | Run or clear search |
| **C** | Clear search overlay (`Shift+C` clears walls) |
| **Q** or **Esc** | Quit simulator and restore terminal |

---

## Building from Source

### Prerequisites
- **Native host build & tests:** `make`, `clang` (or `gcc`), Python 3
- **Calculator C build:** [CE C Toolchain v15.0](https://github.com/CE-Programming/toolchain/releases/tag/v15.0) (`cedev-config` on `PATH`)
- **Emulator tests (optional):** Dumped TI-84 Plus CE ROM (OS `5.4.0.0034`) via `scripts/cemu.py`

### Common Commands

```sh
make test          # Build and run native C unit tests (55,860 assertions)
make sim           # Build and launch the desktop terminal simulator
make               # Build and stage dist/ti84-plus-ce/PATHFIND.8xp
make basic         # Package dist/ti-basic/PATHBAS.8xp
make test-ce       # Run PATHFIND.8xp in headless CEmu (requires local ROM)
make test-basic    # Run PATHBAS.8xp fixtures in headless CEmu (requires local ROM)
make clean         # Remove bin/, obj/, and dist/ (preserves cemu/)
```

---

## CI, Pages, and Releases

- **Continuous Integration (`.github/workflows/ci.yml`):** Automatically runs on every push and PR to `main`, verifying host unit tests, simulator compilation, CEmu dump-assembler host checks (`scripts/test_cemu.py`), TI-BASIC packaging (`PATHBAS.8xp`), and the CE C Toolchain v15.0 build (`PATHFIND.8xp`).
- **GitHub Pages (`.github/workflows/pages.yml`):** Compiles `src/core/` and `src/web/web_api.c` with Emscripten on pushes to `main` and deploys the WebAssembly sandbox (`dist/web/`) to GitHub Pages.
- **Manual Releases (`.github/workflows/release.yml`):** Triggered from **Actions -> Release -> Run workflow** on `main` with a SemVer tag (for example `v1.0.0`). It runs all verification gates, builds the Linux (`x86_64`) and macOS universal (`arm64` + `x86_64`) terminal simulators, and publishes:
  - `PATHFIND.8xp`
  - `PATHBAS.8xp`
  - `ti84ce-pathfind-<version>-calculator.zip`
  - `ti84ce-pathfind-<version>-sim-linux-x86_64.tar.gz`
  - `ti84ce-pathfind-<version>-sim-macos-universal.tar.gz`