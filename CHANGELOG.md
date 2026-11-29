# Changelog

All notable additions to this living survey are documented here. Versions are
date-based (`YYYY.MM`).

## 2026.11

Adds **20 new papers** (mostly May–November 2026, plus two 2024 papers that
were missed earlier), bringing the database from 118 to **137** references (138 minus SPARC,
removed because its preprint was withdrawn).
Papers known to be under review are held back until a decision is published;
they will be considered in the next release.

### Added

| Section | # Additions |
|---------|:--:|
| Enhancing other MAPF solvers (OQ 5,6) | 3 |
| Learning-based Policies - Decentralized (OQ 7–12) | 11 |
| Learning-based Policies - Centralized (OQ 7–12) | 2 |
| Simulation Environments and Testbeds | 2 |
| LLM-driven Algorithm Design *(new)* | 1 |
| Surveys & Benchmarks | 1 |

### New sections
- **LLM-driven Algorithm Design**: LLMs (e.g., coding agents) that design,
  search or tune MAPF algorithms.

### Changed
- Preprints updated to their publication venues:
  Simulation-Informed Diffusion for Decentralized Multi-robot Motion Planning
  (NeurIPS 2026), Advancing Learnable MAPF Solvers with Active Fine-Tuning
  (IROS 2025), MAPF-World (RAL 2026), Should I Replan? (ICRA 2026).
- Venue labels unified: `RA-L` → `RAL`.
- README tables and `references.bib` sections are now ordered by publication
  date, newest first, and the bib follows the README order.

### Links
Every paper was checked for officially released artifacts (links in the paper
itself, the authors' repositories and pages, Hugging Face): **23 code
repositories, 7 project pages, 12 model-weight releases, 3 datasets and 12
videos added**
(e.g., GRACE, DyMAB, BALANCE, LC-MAPF, HiMAP, Robots as Tokens, Akule,
MAPF-World, the CBS-ML and LNS-ML repositories). Code links now cover 83 of
138 papers.
- New `talk` links to recorded presentations: **28 papers** now link to a talk,
  given at the paper's conference (Underline for AAAI and AAMAS, the ICAPS and
  DARS recordings) or uploaded by its authors. Three Underline recordings
  previously filed as `video` are now labelled `talk`. Underline talk pages
  also show the slides.
- Slides (CTRMs, GGO) and posters (GGO, Discrete-Guided Diffusion)
  added where the authors or the venue publish them.
- Rows list links in a fixed order: paper, code, project, weights, dataset,
  video, talk, slides, poster.

### Removed
- **SPARC** (arXiv 2603.02845): the preprint was withdrawn by its first author
  for revision; it can come back once the revised version is posted.

### Fixed
- **Graph Neural Networks for Decentralized Multi-Robot Path Planning**: code
  link pointed to the MAGAT repository; now proroklab/gnn_pathplanning.
- **MAPF-GPT**: the weights link pointed to the dataset; now the model repository
  (huggingface.co/aandreychuk/MAPF-GPT).
- `references.bib`: ORION (RAL 2026), Decentralized MCTS / MATS-LP (AAAI 2024)
  and Minigrid & Miniworld (NeurIPS 2023) were still listed as arXiv preprints;
  MAPF-World author order corrected to the published version; the PRIMAL₂
  title no longer prints a literal `$_2$`.
- **SCRIMP**: venue corrected from AAMAS to IROS 2023, where the full paper
  appeared (doi:10.1109/iros55552.2023.10342305).
- **Graph Neural Networks for Decentralized Multi-Robot Path Planning**: year
  corrected from 2019 (arXiv) to IROS 2020 (doi:10.1109/iros45743.2020.9341668).
- **Flatland-rl**: code link moved from the unreachable AIcrowd GitLab to the
  maintained repository (github.com/flatland-association/flatland-rl).
- `CONTRIBUTING.md`: row format updated to the current README layout
  (title, then a `[paper]` link under Links).

## 2026.06

First catch-up release since the original survey 2024.04.
Adds **79 new papers** published between 2024 and mid-2026,
bringing the database from 39 to **118** references.

### Added

| Section | # Additions |
|---------|:--:|
| Representation for Planning (OQ 1) | 0 |
| Environment Optimization (OQ 2) | 8 |
| Environment Generation for MAPF Algorithm Evaluation *(new)* | 1 |
| Representation for Selection (OQ 3,4) | 3 |
| Enhancing Conflict-Based Search (OQ 5,6) | 3 |
| Enhancing Prioritized Planning (OQ 5,6) | 2 |
| Enhancing other MAPF solvers (OQ 5,6) | 10 |
| Learning-based Policies - Decentralized (OQ 7–12) | 32 |
| Learning-based Policies - Centralized (OQ 7–12) *(new)* | 8 |
| Travel and Action Time Modeling (OQ 13) | 3 |
| Failure Prediction (OQ 14) | 1 |
| Simulation Environments and Testbeds *(renamed)* | 4 |
| Interpretable ML for MAPF *(new)* | 1 |
| Surveys & Benchmarks *(new)* | 3 |

### New sections
- **Learning-based Policies** (Planning): the former "Learning Decentralized
  Policies" section was renamed and split into **Decentralized** and
  **Centralized** subsections.
- **Environment Generation for MAPF Algorithm Evaluation** (under Representation)
  Environment generation aimed at evaluating/benchmarking solvers.
  This would include research on what it means for an instance to be hard for a solver.
- **Interpretable ML for MAPF**: explainability/policy distillation.
- **Surveys & Benchmarks**: learning-relevant surveys and evaluation studies.
- **Failure Prediction (OQ 14)** is now populated (was nearly placeholder).
- **Simulation Environments** was renamed **Simulation Environments and Testbeds**
  considering that some papers like SMART are meant for better benchmarking.

### Fixed
- **Learn to Follow**: title corrected to the published AAAI 2024 form
  ("...Decentralized Lifelong ... via Planning and Learning") in README and bib.
- **POGEMA**: bib entry replaced (was the 2022 arXiv "grid environment"
  version) with the ICLR 2025 "A Benchmark Platform for Cooperative MAPF" paper.
- Pre-existing `references.bib` syntax errors (missing comma after `Kita2023`;
  stray braces in venue macros).
- **From Discrete Plans to Real-World Execution** (REMAP): entry initially
  carried the stale arXiv v1 title ("Bridging Planning and Execution: ...Under
  Real-World Deadlines"); corrected to the current title and the author list
  fixed (the revision added He Jiang).
- **Confidence-Based Curricula**: its Semantic Scholar link initially pointed
  to a *different* 2024 paper ("Confidence-Based Curriculum Learning...");
  repointed to the correct JAAMAS paper.
- **Neural Neighborhood Search for MAPF** (ICLR 2024, Yan & Wu): back-filled
  the missing `references.bib` entry for this pre-existing README row.
- Replaced all preprints with their respective publication venues where applicable.

## 2024.04

The 2024.04 release is a 1-to-1 replica of [the original review paper](https://ieeexplore.ieee.org/abstract/document/10506521)
