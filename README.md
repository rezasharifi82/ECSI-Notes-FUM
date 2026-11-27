# Evolutionary Computation & Swarm Intelligence Notes (FUM 2026) 🧬🐝

[![Obsidian](https://img.shields.io/badge/Notes-Obsidian-483699?logo=obsidian&logoColor=white)](https://obsidian.md/)
[![LaTeX](https://img.shields.io/badge/Math-LaTeX%20%2F%20MathJax-008080?logo=latex&logoColor=white)](https://www.mathjax.org/)
[![Excalidraw](https://img.shields.io/badge/Diagrams-Excalidraw-orange?logo=excalidraw&logoColor=white)](https://excalidraw.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A **scenario-driven, intuition-first** Obsidian vault for **Evolutionary Computation and Swarm Intelligence** (Ferdowsi University of Mashhad, Fall 2026). Every note starts from zero assumed knowledge with a concrete everyday scenario, builds step-by-step to the formal mathematics, analyzes embedded plots & Excalidraw diagrams, and ends with a colorful quick-review cheat sheet.

> [!IMPORTANT] Privacy & Git Exclusion
> Course slides and private PDFs in `Not_Include/` are **gitignored** via `.gitignore` and are never committed or pushed to GitHub.

---

## 🚀 How to Study This Vault (Your 3-Step Loop)

1. **Follow the Path:** Open [[Journey|Study Journey & Master Todo List]] and start at **Phase 1**.
2. **Read & Check Off:** Work through each lesson note sequentially, ticking `- [ ]` checkboxes as you master each concept and inspect its plots.
3. **Sync Safely:** Run `./sync.sh "Completed Module X"` (or `Ctrl+P` $\to$ `Git: Backup and sync` in Obsidian) to back up your notes without touching `Not_Include/`.

---

## 🗺️ Course Roadmap & Vault Structure

The complete curriculum and slide mappings are in [[Syllabus|Course Syllabus]].

```
ECSI-Notes-FUM
├── README.md                                    # Course guide, notation, & vault conventions
├── Syllabus.md                                  # Master 7-module syllabus & slide mappings
├── Journey.md                                   # Step-by-step todo checklist & tag hierarchy
├── Agents.md                                    # AI tutor / collaborator instructions
├── sync.sh                                      # Git backup & sync script (ignores Not_Include/)
├── 01 - Foundations & Classical Optimization
│   ├── 01.1 - Course Overview and Biological Foundations.md
│   ├── 01.2 - Classical Optimization Methods.md
│   └── 01.3 - Main Approaches of Evolutionary Computation.md
├── 02 - Canonical GA & Schema Theory
│   ├── 02.1 - Canonical Genetic Algorithm (CGA).md
│   ├── 02.2 - Schema Theorem and Exploration vs Exploitation.md
│   └── 02.3 - Building Block Hypothesis and Schema Critiques.md
├── 03 - Representations, Operators & Selection
│   ├── 03.1 - Representations and Search Operators.md
│   └── 03.2 - Selection Mechanisms and Selection Pressure.md
├── 04 - Multi-Objective & Constrained Optimization
│   ├── 04.1 - Multi-Objective Optimization Foundations and Algorithms.md
│   ├── 04.2 - Multi-Objective Metrics, Benchmarks and Many-Objective Opt.md
│   └── 04.3 - Constrained Evolutionary Optimization.md
├── 05 - Population Dynamics, Coevolution & Adaptation
│   ├── 05.1 - Population Structures, Niching and Island Models.md
│   ├── 05.2 - Coevolution and Parameter Control.md
│   └── 05.3 - Memetic Algorithms and Lifetime Adaptation.md
├── 06 - Advanced EAs, Surrogates & NAS
│   ├── 06.1 - CMA-ES, Differential Evolution and Compact EAs.md
│   ├── 06.2 - Surrogate-Assisted Evolutionary Computation.md
│   └── 06.3 - Evolutionary Neural Architecture Search (NAS).md
├── 07 - Swarm Intelligence & Case Studies
│   ├── 07.1 - Particle Swarm, Gravitational Search, ABC and Cuckoo Search.md
│   ├── 07.2 - Ant Colony Optimization (ACO).md
│   └── 07.3 - Real-World EA Modeling Case Studies.md
└── Assets
    ├── 9 Excalidraw Diagrams (*.excalidraw.md)
    └── 17 Vector SVG Plots (Plot-*.svg)
```

---

## 📐 Mathematical Notation & Conventions

| Concept | Standard Notation | Intuitive Meaning |
| :--- | :--- | :--- |
| **Decision Vector / Individual** | $\mathbf{x} \in \Omega \subseteq \mathbb{R}^n$ | One candidate solution in the search space |
| **Population / Offspring Size** | $\mu, \lambda$ | $\mu$ parents produce $\lambda$ children |
| **Objective / Fitness Function** | $f(\mathbf{x})$ or $\mathbf{F}(\mathbf{x})$ | Scoreboard measuring solution quality |
| **Crossover & Mutation Rates** | $p_c, p_m$ | Probability of combining parents / flipping genes |
| **Schema, Order, Defining Length** | $H \in \{0,1,*\}^L$, $o(H)$, $\delta(H)$ | Pattern template, fixed bits, and span width |
| **Pareto Dominance** | $\mathbf{x} \prec \mathbf{y}$ | $\mathbf{x}$ is at least as good in all objectives, strictly better in $\ge 1$ |
| **DE Scale & Crossover** | $F, CR$ | Step-size multiplier & binomial mixing rate |
| **PSO Velocity & Bests** | $\mathbf{v}_i(t), \mathbf{p}_{\text{best}}, \mathbf{g}_{\text{best}}$ | Momentum ($w$), personal memory ($c_1$), swarm pull ($c_2$) |
| **ACO Pheromone & Visibility** | $\tau_{ij}, \eta_{ij}, \rho$ | Trail scent, greedy heuristic ($1/d_{ij}$), evaporation rate |

---

## 🎨 Obsidian Features: Callouts, Plots & Excalidraw

### 1. Pedagogical Callout Boxes
Every note uses standardized callouts for fast scanning:
* `> [!intuition]` — Plain-English mental model before the math
* `> [!definition]` — Formal mathematical definitions
* `> [!theorem]` / `> [!lemma]` — Theoretical guarantees (Schema Theorem, NFL, KKT)
* `> [!algorithm]` — Step-by-step pseudo-code & operator mechanics
* `> [!example]` — Worked scenarios and numerical traces
* `> [!tip] Fun Fact` — Scientific & biological curiosities
* `> [!summary]` — Colorful end-of-note cheat sheet

### 2. Interactive Excalidraw & Vector SVG Plots (`Assets/`)
* **Excalidraw Diagrams:** Double-click any embedded `![[...excalidraw|800]]` in Obsidian to edit or annotate directly on the canvas.
* **Vector SVG Plots:** Crisp, zoomable mathematical plots (`Plot-*.svg` — 17 plots covering local minima, benchmark landscapes, roulette wheel, exploration/exploitation, Royal Road, SBX, selection pressure, Pareto/hypervolume, constrained penalties, niching, coevolution, memetic adaptation, CMA-ES/DE, Kriging GP, NAS, PSO/GSA, and ACO convergence).
* **Hands-On Python Snippets:** Runnable, self-contained Python/NumPy implementations embedded directly inside core algorithm notes (Gradient Descent, CGA, SBX/OX, Selection, Pareto Dominance, Fitness Sharing, DE, PSO, and ACO).

### 3. Tag Hierarchy for Graph View
Filter in Obsidian Search or Graph View using:
* `#ecsi` (root) $\to$ `#module-1` … `#module-7` $\to$ topic tags (`#cga`, `#schema-theorem`, `#moo`, `#pso`, `#aco`, `#saec`, `#nas`, etc.).

---

## 🔄 Syncing with GitHub

```bash
./sync.sh "Describe your changes"
```
`Not_Include/` is listed in `.gitignore`, so local slides are never committed or pushed.

---

## 📚 Primary Textbooks & References

1. **Eiben, A. E., & Smith, J. E.** (2015). *Introduction to Evolutionary Computing* (2nd ed.). Springer.
2. **Goldberg, D. E.** (1989). *Genetic Algorithms in Search, Optimization, and Machine Learning*. Addison-Wesley.
3. **Deb, K.** (2001). *Multi-Objective Optimization Using Evolutionary Algorithms*. Wiley.
4. **Engelbrecht, A. P.** (2007). *Computational Intelligence: An Introduction* (2nd ed.). Wiley.
5. **Dorigo, M., & Stützle, T.** (2004). *Ant Colony Optimization*. MIT Press.
