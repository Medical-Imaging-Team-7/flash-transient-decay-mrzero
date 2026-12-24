<div align="center">

# FLASH-zero

### Taming the transient signal of spoiled gradient-echo MRI, in simulation

*Team 7's reproduction and stress test of **MR-zero meets FLASH***

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![MRzero](https://img.shields.io/badge/MRzero-Core-6A5ACD?style=for-the-badge)](https://github.com/MRsources/MRzero-Core)
[![Colab](https://img.shields.io/badge/Runs%20on-Colab%20CPU-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![Paper](https://img.shields.io/badge/DOI-10.1002%2Fmrm.30318-0A7BBB?style=for-the-badge)](https://doi.org/10.1002/mrm.30318)

[Overview](#overview) •
[Results](#headline-results) •
[Quick start](#quick-start) •
[Analyses](#further-analyses) •
[Layout](#repository-layout) •
[Limitations](#limitations)

</div>

---

## Overview

A FLASH readout train should ideally decay like a pure **Look-Locker (LL)** signal. In practice, leftover transverse magnetisation causes deviations that show up as image artefacts. RF spoiling suppresses them, and **FLASH-zero** goes further by optimising the flip-angle and RF-phase trains through a differentiable MR simulation.

This repository compares six sequences against the LL reference on digital phantoms.

| Sequence | What varies |
|:--|:--|
| `Psi=117` | Conventional RF spoiling, 117° phase increment |
| `Psi=84` | RF spoiling, 84° |
| `Psi=50` | RF spoiling, 50° |
| `Task 1` | Optimised **flip angles** |
| `Task 2` | Optimised **RF phases** |
| `Task 3` | **Both**, optimised jointly |

```mermaid
flowchart LR
    A[".seq files"] --> C["MRzero<br/>simulation"]
    B["Digital phantoms<br/>brain · tube · voxel"] --> C
    C --> D["Signal and image"]
    E["Look-Locker reference"] --> F{"Error metrics"}
    D --> F
    F --> G["CSV tables<br/>and figures"]
```

## Headline results

**Task 3 is closest to the Look-Locker reference on all five metrics** in the brain setting at nominal B1.

<sub>Brain setting: α = 19.5°, TR = 6 ms, TE = 3.2 ms. Lower is better.</sub>

| Sequence | Signal mag. NRMSE | Signal phase RMSE | Image mag. NRMSE | Image phase RMSE |
|:--|--:|--:|--:|--:|
| Psi=117 | 0.1336 | 8.99° | 0.0151 | 5.49° |
| Psi=84 | 0.0637 | 2.34° | 0.0115 | 3.02° |
| Psi=50 | 0.0795 | 3.20° | 0.0117 | 3.57° |
| Task 1 | 0.0107 | 10.10° | 0.0125 | 4.76° |
| Task 2 | 0.0674 | 1.32° | 0.0097 | 2.13° |
| **Task 3** | **0.0094** | **1.03°** | **0.0074** | **1.47°** |

<div align="center">

<img src="FLASHzero_simulation_results/all_differences.png" width="100%" alt="Magnitude and phase differences to the Look-Locker reference for all six sequences">

<sub>Difference to Look-Locker. Top: relative magnitude. Bottom: phase (degrees). Flatter grey is better.</sub>

</div>

## Quick start

Both notebooks install their dependencies and download the phantom and the authors' sequence files, so an internet connection is all you need.

1. Open a notebook in [Google Colab](https://colab.research.google.com/) (**File → Upload notebook**).
2. Choose **Runtime → Run all**.
3. Download the zipped results from the final cell.

| Notebook | Contents | Output folder in Colab |
|:--|:--|:--|
| [`Team7_FLASHzero_simulation.ipynb`](Team7_FLASHzero_simulation.ipynb) | Reproduction: brain and tube-phantom experiments, B1 sweeps, extensions | `results/` |
| [`Team7_FLASHzero_analysis.ipynb`](Team7_FLASHzero_analysis.ipynb) | Additional analyses A to E, self-contained | `results_analysis/` |

> [!TIP]
> The full analysis notebook takes about **1 hour** on a Colab CPU. `QUICK = True` gives a short smoke test of the optimisation (Part D); its results are not converged.

<details>
<summary><b>Running locally</b></summary>

<br>

The notebooks are written for Colab (they use `!pip`, `!wget` and `!unzip`), so a local run needs a Unix-like shell with those tools. Main dependencies:

```bash
pip install pypulseq==1.3.1 MRzeroCore torch numpy pandas scipy matplotlib ipywidgets jupyter
```

The saved analysis run used MRzeroCore 1.6.1. The notebooks restore the `np.int`, `np.float` and `np.complex` aliases that pypulseq 1.3.1 still expects.

The simulation notebook caches signals in `cache/`. Delete that folder after changing simulation settings.

</details>

## Further analyses

| | Question | Finding |
|:-:|:--|:--|
| **A** | Which normalisation explains the paper's Table 1A magnitudes? | Dividing by the first LL sample at equilibrium gives a mean paper/ours ratio of **1.007**. |
| **B** | How robust are the sequences to B0 off-resonance? | **Task 3** has the lowest magnitude error at all 17 offsets (±193 Hz), in both brain and tube settings. |
| **C** | Is the simulated LL reference trustworthy? | Matches the analytic recursion closely for rB1 ≤ 1.0 (shape variation < 1.7 %). Deviates at high flip angles, up to about 10 %. |
| **D** | Can the optimisation be reproduced? | **Tube: yes**, all three tasks. **Brain: not within the 2× criterion**, although all three beat Psi=117. |
| **E** | Does Table 1B match the paper? | Closely, under one averaging definition. That definition was chosen *after* comparison, so it is a hypothesis. |

The simulation notebook adds these checks:

- **Signal threshold:** the default (`1e-2`) differs from a converged run by about 1.5 %.
- **Table 1A:** at threshold `1e-5`, sequence ranking in magnitude, phase and PSF matches the paper.
- **Tissue voxels:** Task 3 has the best mean rank in magnitude and phase over 15 voxels.
- **B1 dependence:** Task 3 is not best everywhere. At rB1 = 0.5, for example, `Psi=84` has a lower magnitude error.

<details>
<summary><b>B0 off-resonance sweep</b></summary>
<br>
<img src="FLASHzero_analysis_results/B_b0_sweep.png" width="100%" alt="Magnitude and phase error versus B0 offset">
</details>

<details>
<summary><b>B1 sensitivity sweep</b></summary>
<br>
<img src="FLASHzero_simulation_results/b1_sweep.png" width="100%" alt="Magnitude and phase error versus relative B1">
</details>

<details>
<summary><b>Own optimisation compared with the paper's trains</b></summary>
<br>
<img src="FLASHzero_analysis_results/D_parameters.png" width="100%" alt="Flip-angle and phase-increment trains, own optimisation and paper">
<img src="FLASHzero_analysis_results/D_loss.png" width="100%" alt="Optimisation loss curves">
</details>

## Repository layout

```text
.
├── Team7_FLASHzero_simulation.ipynb   # reproduction and extensions
├── Team7_FLASHzero_analysis.ipynb     # analyses A–E
├── FLASHzero_simulation_results/      # saved tables and figures
│   ├── metrics_all_sequences.csv
│   ├── table1A_sim.csv · table1B_*.csv
│   ├── b1_sweep*.csv · ext1–ext6_*.csv
│   └── *.png
└── FLASHzero_analysis_results/        # saved outputs, prefixed A_ to E_
```

## Limitations

- All results are **simulated on digital phantoms**. No scanner data are used.
- Each result is a single deterministic simulation.
- Differences below the truncation level (about 1.5 % at the default threshold) should not be over-interpreted.
- rB1 values of 0.9 and above lie outside the range of the simulated brain phantom.
- Intravoxel off-resonance dephasing, latent-signal plots and 2-shot experiments are not covered.

## Reference and credits

> Weinmüller S, Endres J, Dang HN, Stollberger R, Zaiß M. **MR-zero meets FLASH – controlling the transient signal decay in gradient- and RF-spoiled gradient echo sequences.** *Magn Reson Med.* 2025;93(3):942–960. [doi:10.1002/mrm.30318](https://doi.org/10.1002/mrm.30318)

Sequence files come from [MRsources/FLASHzero](https://github.com/MRsources/FLASHzero). The simulator and brain phantom come from [MRsources/MRzero-Core](https://github.com/MRsources/MRzero-Core).

<div align="center">
<br>
<sub><b>Team 7</b></sub>
</div>
