---
tags:
  - ecsi
  - journey
  - todo
  - index
course: Evolutionary Computation & Swarm Intelligence (FUM 2026)
---

# 🧭 Study Journey & Master Todo List

> **How to use this file:** Follow the phases in order. Check off each lesson as you read the slides in `Not_Include/Slides/`, fill in the structured `.md` note, and review its Excalidraw diagram. Update `status: todo` $\to$ `status: in-progress` $\to$ `status: complete` in each note's frontmatter!

---

## 📊 Progress Tracker

### Phase 1: Foundations & Classical Baseline *(Module 1)*
- [ ] **[[01.1 - Course Overview and Biological Foundations]]** *(Slides 00 & 01)*
  - [ ] Understand EA loop & Genotype/Phenotype mapping
  - [ ] Inspect & customize `![[EA-General-Loop.excalidraw]]`
- [ ] **[[01.2 - Classical Optimization Methods]]** *(Slide 02)*
  - [ ] Review Gradient Descent, Hessian/Newton, and Conjugate Gradient
- [ ] **[[01.3 - Main Approaches of Evolutionary Computation]]** *(Slide 03)*
  - [ ] Compare ES, EP, GA, GP, DE & understand No Free Lunch (NFL) Theorem

### Phase 2: Canonical GA & Theoretical Guarantees *(Module 2)*
- [ ] **[[02.1 - Canonical Genetic Algorithm (CGA)]]** *(Slide 04)*
  - [ ] Trace CGA by hand/Python on $f(x) = x^2$
- [ ] **[[02.2 - Schema Theorem and Exploration vs Exploitation]]** *(Slide 05)*
  - [ ] Derive Schema Theorem & Bandit allocation bound
- [ ] **[[02.3 - Building Block Hypothesis and Schema Critiques]]** *(Slide 06)*
  - [ ] Understand Royal Road ($R_1$), Hitchhiking, and Epistasis critiques

### Phase 3: Operators & Selection Dynamics *(Module 3)*
- [ ] **[[03.1 - Representations and Search Operators]]** *(Slide 07)*
  - [ ] Implement/trace Gray code, SBX, Polynomial mutation, OX, and PMX
- [ ] **[[03.2 - Selection Mechanisms and Selection Pressure]]** *(Slide 08)*
  - [ ] Compare Roulette Wheel, $q$-Tournament, Ranking, Boltzmann, and Elitism

### Phase 4: Multi-Objective & Constrained Optimization *(Module 4)*
- [ ] **[[04.1 - Multi-Objective Optimization Foundations and Algorithms]]** *(Slide 09)*
  - [ ] Inspect & annotate `![[Pareto-Front-MOO.excalidraw]]`
  - [ ] Trace NSGA-II (Fast Non-Dominated Sort + Crowding Distance), SPEA2, MOEA/D
- [ ] **[[04.2 - Multi-Objective Metrics, Benchmarks and Many-Objective Opt]]** *(Slide 10)*
  - [ ] Master GD, IGD, Hypervolume (HV), DTLZ/WFG, and NSGA-III
- [ ] **[[04.3 - Constrained Evolutionary Optimization]]** *(Slide 11)*
  - [ ] Compare Penalty functions, Decoders, Repair methods, and Constraint-Preserving operators

### Phase 5: Diversity, Coevolution & Hybridization *(Module 5)*
- [ ] **[[05.1 - Population Structures, Niching and Island Models]]** *(Slide 12)*
  - [ ] Study Fitness Sharing, Crowding, Speciation, Island, and Cellular EAs
- [ ] **[[05.2 - Coevolution and Parameter Control]]** *(Slide 13)*
  - [ ] Study Competitive/Cooperative Coevolution & Self-Adaptive Parameter Control
- [ ] **[[05.3 - Memetic Algorithms and Lifetime Adaptation]]** *(Slide 18)*
  - [ ] Contrast Lamarckian adaptation vs. Baldwin Effect

### Phase 6: Modern Continuous EAs, Surrogates & AutoML *(Module 6)*
- [ ] **[[06.1 - CMA-ES, Differential Evolution and Compact EAs]]** *(Slide 16)*
  - [ ] Study CMA-ES covariance adaptation, `DE/rand/1/bin`, cGA, and ODE
- [ ] **[[06.2 - Surrogate-Assisted Evolutionary Computation]]** *(Slide 14)*
  - [ ] Inspect & annotate `![[SAEC-Framework.excalidraw]]`
  - [ ] Understand Kriging/GP and Infill Sampling (Evolution Control)
- [ ] **[[06.3 - Evolutionary Neural Architecture Search (NAS)]]** *(Slide 15)*
  - [ ] Compare Global vs. Cell-Based (NASNet) spaces & Weight Sharing

### Phase 7: Swarm Intelligence & Industrial Modeling *(Module 7)*
- [ ] **[[07.1 - Particle Swarm, Gravitational Search, ABC and Cuckoo Search]]** *(Slide 17)*
  - [ ] Inspect & annotate `![[PSO-Velocity-Update.excalidraw]]`
  - [ ] Compare PSO, GSA, ABC, and Cuckoo Search update rules
- [ ] **[[07.2 - Ant Colony Optimization (ACO)]]** *(Slide 19)*
  - [ ] Inspect & annotate `![[ACO-Stigmergy-TSP.excalidraw]]`
  - [ ] Compare AS, EAS, $\text{AS}_{\text{rank}}$, MMAS, and ACS
- [ ] **[[07.3 - Real-World EA Modeling Case Studies]]** *(Slide 20)*
  - [ ] Formulate decision variables, constraints, and encodings for all 3 case studies

---

## 🎨 Excalidraw Diagrams Checklist (`Assets/`)
- [ ] `[[Assets/EA-General-Loop.excalidraw.md|EA-General-Loop]]` — Core EA cycle & Genotype/Phenotype
- [ ] `[[Assets/Operators-OX-PMX-Trees.excalidraw.md|Operators-OX-PMX-Trees]]` — Permutation OX/PMX & GP Parse Trees
- [ ] `[[Assets/Pareto-Front-MOO.excalidraw.md|Pareto-Front-MOO]]` — Decision vs. Objective space & Hypervolume
- [ ] `[[Assets/NSGA-II-Crowding-Sort.excalidraw.md|NSGA-II-Crowding-Sort]]` — Fast Non-Dominated Sort & Crowding Distance
- [ ] `[[Assets/Island-Cellular-Topology.excalidraw.md|Island-Cellular-Topology]]` — Island Migration vs. Cellular 2D Grid
- [ ] `[[Assets/SAEC-Framework.excalidraw.md|SAEC-Framework]]` — Surrogate-assisted EA & infill loop
- [ ] `[[Assets/PSO-Velocity-Update.excalidraw.md|PSO-Velocity-Update]]` — Inertia, Cognitive, and Social vectors
- [ ] `[[Assets/ACO-Stigmergy-TSP.excalidraw.md|ACO-Stigmergy-TSP]]` — Pheromone reinforcement & evaporation
- [ ] `[[Assets/Case-Studies-Formulation.excalidraw.md|Case-Studies-Formulation]]` — Freight Train, Leather Cutting & Workshop Scheduling

---

## 🏷️ Obsidian Tag Hierarchy

Use these tags consistently across notes for filtering in Obsidian Search & Graph View:
- **Course root:** `#ecsi`
- **Modules:** `#module-1` through `#module-7`
- **Meta:** `#syllabus`, `#journey`, `#todo`, `#index`, `#excalidraw`
- **Topics:** `#foundations`, `#cga`, `#schema-theorem`, `#representation`, `#selection`, `#moo`, `#constrained-optimization`, `#niching`, `#coevolution`, `#memetic-algorithms`, `#cma-es`, `#differential-evolution`, `#saec`, `#nas`, `#swarm-intelligence`, `#pso`, `#gsa`, `#aco`, `#case-studies`
