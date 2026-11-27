---
tags:
  - ecsi
  - syllabus
  - index
course: Evolutionary Computation & Swarm Intelligence (FUM 2026)
---

# Evolutionary Computation & Swarm Intelligence — Course Syllabus

> **Vault Structure:** All diagrams and visual assets are stored in `Assets/`. Lesson notes are organized across 7 modules and linked below. Your step-by-step checklist is in [[Journey|Study Journey & Todo List]].
> **Local Slides:** Lecture PDFs reside in `Not_Include/Slides/` (excluded from Git via `.gitignore`).

---

## 📚 Core Reference Textbooks & Resources
* **Eiben, A. E., & Smith, J. E.** (2015). *Introduction to Evolutionary Computing* (2nd ed.). Springer.
* **Goldberg, D. E.** (1989). *Genetic Algorithms in Search, Optimization, and Machine Learning*. Addison-Wesley.
* **Deb, K.** (2001). *Multi-Objective Optimization Using Evolutionary Algorithms*. Wiley.
* **Engelbrecht, A. P.** (2007). *Computational Intelligence: An Introduction* (2nd ed.). Wiley.
* **Dorigo, M., & Stützle, T.** (2004). *Ant Colony Optimization*. MIT Press.
* **Mitchell, M.** (1998). *An Introduction to Genetic Algorithms*. MIT Press.

---

## Module 1: Foundations & Classical Optimization
* **[[01.1 - Course Overview and Biological Foundations|1.1 Course Overview & Biological Foundations]]** *(Slides 00 & 01)*
  * Course scope, population-based optimization, Darwin vs. Lamarck, DNA/genetics, Genotype vs. Phenotype, general EA pseudo-code.
* **[[01.2 - Classical Optimization Methods|1.2 Classical Optimization Methods]]** *(Slide 02)*
  * Problem taxonomy, Golden Section Search, Gradient Descent, Newton's Method (Hessian), Conjugate Gradient, LP/NLP basics.
* **[[01.3 - Main Approaches of Evolutionary Computation|1.3 Main Approaches of Evolutionary Computation]]** *(Slide 03)*
  * Evolution Strategies (ES), Evolutionary Programming (EP / FSMs), Genetic Algorithms (GA), Genetic Programming (GP), DE, Benchmark functions, No Free Lunch (NFL) Theorem.

---

## Module 2: Canonical GA & Schema Theory
* **[[02.1 - Canonical Genetic Algorithm (CGA)|2.1 Canonical Genetic Algorithm (CGA)]]** *(Slide 04)*
  * Binary encoding, fitness evaluation, Roulette Wheel selection, single-point crossover, bit-flip mutation, $f(x)=x^2$ trace.
* **[[02.2 - Schema Theorem and Exploration vs Exploitation|2.2 Schema Theorem & Exploration vs. Exploitation]]** *(Slide 05)*
  * Schema order $o(H)$ & defining length $\delta(H)$, Holland's Schema Theorem, Exploration vs. Exploitation, Two-Armed & $k$-Armed Bandit analysis.
* **[[02.3 - Building Block Hypothesis and Schema Critiques|2.3 Building Block Hypothesis & Schema Critiques]]** *(Slide 06)*
  * Building Block Hypothesis (BBH), sampling error & epistasis, Royal Road functions ($R_1$), SAHC/NAHC/RMHC vs. GA, Hitchhiking, Idealized GA.

---

## Module 3: Representations, Operators & Selection
* **[[03.1 - Representations and Search Operators|3.1 Representations & Search Operators]]** *(Slide 07)*
  * Binary & Gray code, Real-valued (Gaussian, Polynomial mutation, Arithmetic & SBX crossover), Permutations (Swap, Insert, 2-opt, OX, PMX), Parse Trees.
* **[[03.2 - Selection Mechanisms and Selection Pressure|3.2 Selection Mechanisms & Selection Pressure]]** *(Slide 08)*
  * Selection pressure & take-over time, Proportional selection flaws, $q$-Tournament, Linear/Nonlinear Ranking, Threshold / $(\mu,\lambda)$ / $(\mu+\lambda)$, Boltzmann, Generation Gap, Elitism.

---

## Module 4: Multi-Objective & Constrained Optimization
* **[[04.1 - Multi-Objective Optimization Foundations and Algorithms|4.1 Multi-Objective Optimization Foundations & Algorithms]]** *(Slide 09)*
  * Pareto dominance, Pareto Front, Aggregation vs. Pareto ranking, PAES, NSGA-II, SPEA2, MOEA/D.
* **[[04.2 - Multi-Objective Metrics, Benchmarks and Many-Objective Opt|4.2 MOO Metrics, Benchmarks & Many-Objective Optimization]]** *(Slide 10)*
  * GD, IGD, Hypervolume (HV), R2, MC-HV; DTLZ & WFG suites; Many-Objective ($M \ge 4$): Favour, $\varepsilon$-Dominance, Fuzzy Dominance, NSGA-III, MOGSA.
* **[[04.3 - Constrained Evolutionary Optimization|4.3 Constrained Evolutionary Optimization]]** *(Slide 11)*
  * Easy vs. hard constraints, Lagrange/KKT, Static/Distance/Dynamic/Adaptive Penalty Functions, Decoders, Repair Methods, Constraint-Preserving Operators, CSPs.

---

## Module 5: Population Dynamics, Coevolution & Adaptation
* **[[05.1 - Population Structures, Niching and Island Models|5.1 Population Structures, Niching & Island Models]]** *(Slide 12)*
  * Niching (Fitness Sharing, Crowding), Speciation (distance & tag-bits), Island/Migration models, Diffusion/Cellular EAs.
* **[[05.2 - Coevolution and Parameter Control|5.2 Coevolution & Parameter Control]]** *(Slide 13)*
  * Competitive & Cooperative Coevolution, Prisoner's Dilemma & Classification; Parameter Tuning vs. Control (Deterministic, Adaptive, Self-Adaptive).
* **[[05.3 - Memetic Algorithms and Lifetime Adaptation|5.3 Memetic Algorithms & Lifetime Adaptation]]** *(Slide 18)*
  * EA + Local Search, Pivot rules, Lamarckian vs. Baldwin Effect, Boltzmann MAs, Adaptive & Multi-Meme systems.

---

## Module 6: Advanced EAs, Surrogates & NAS
* **[[06.1 - CMA-ES, Differential Evolution and Compact EAs|6.1 CMA-ES, Differential Evolution & Compact EAs]]** *(Slide 16)*
  * CMA-ES, Differential Evolution (`DE/rand/1/bin`), Compact EAs (cGA, pe-cGA, rcGA, pe-cDE), Opposition-Based DE (ODE).
* **[[06.2 - Surrogate-Assisted Evolutionary Computation|6.2 Surrogate-Assisted Evolutionary Computation (SAEC)]]** *(Slide 14)*
  * Expensive optimization, Absolute vs. Relative surrogates, Kriging / Gaussian Processes, Model Management & Infill Sampling, SAEC for MOO/MaOO/HEPs/ECOPs.
* **[[06.3 - Evolutionary Neural Architecture Search (NAS)|6.3 Evolutionary Neural Architecture Search (NAS)]]** *(Slide 15)*
  * NAS dimensions, Global vs. Cell-Based (NASNet) search spaces, Evolutionary NAS, One-Shot & Weight Sharing, Early Termination.

---

## Module 7: Swarm Intelligence & Case Studies
* **[[07.1 - Particle Swarm, Gravitational Search, ABC and Cuckoo Search|7.1 PSO, Gravitational Search, ABC & Cuckoo Search]]** *(Slide 17)*
  * Swarm Intelligence, Particle Swarm Optimization (PSO), Gravitational Search Algorithm (GSA), Artificial Bee Colony (ABC), Cuckoo Search (CS/COA).
* **[[07.2 - Ant Colony Optimization (ACO)|7.2 Ant Colony Optimization (ACO)]]** *(Slide 19)*
  * Stigmergy, Ant System (AS) for TSP, EAS, $\text{AS}_{\text{rank}}$, MMAS, ACS; Scheduling & Bin Packing applications.
* **[[07.3 - Real-World EA Modeling Case Studies|7.3 Real-World EA Modeling Case Studies]]** *(Slide 20)*
  * Modeling Freight Train Wagon Loading, 2D Leather Shoe-Sole Cutting, and Energy-Aware Workshop Machine Scheduling.
