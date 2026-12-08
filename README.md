# 🔁 Dynamical Systems: Matrices, Jacobians and Stability

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-linear%20algebra-013243?logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-solve__ivp-8CAAE6?logo=scipy&logoColor=white) ![Gillespie](https://img.shields.io/badge/stochastic-Gillespie-purple)

> Predicting whether a population, an ecosystem or an epidemic returns to balance from the **eigenvalues of its Jacobian**, then checking where that prediction breaks.

**[Notebook](dynamical_systems_stability.ipynb)** · **[Figures](figures/)** · **[Portfolio](https://nomize.github.io/Nneoma_Portfolio/)** · *Dynamics of Complex Systems course, M1 AIRE, Université Paris Cité, 2026*

## At a glance

| | |
|---|---|
| **Question** | Can we predict local behaviour (return, explode, oscillate) without simulating every scenario? |
| **Workflow** | signed interactions → ODEs → matrix / Jacobian → eigenvalues and eigenvectors → stability |
| **Models** | fish harvesting, competition, Lotka–Volterra predator–prey, SIR / SIRD epidemics, vaccination |
| **Headline** | eigenvalues predict stability **near** equilibrium; far from it, nonlinear terms and chance take over |

## Results

| Model | Analysis | Result |
|---|---|---|
| Fish harvesting (logistic − 50) | equilibria + sign of f′ | ≈112 **unstable**, ≈888 **stable** |
| Euler vs RK4 on dy/dt = −2y | integration error | RK4 more accurate; at h = 1 Euler flips sign every step |
| 2 × 2 linear systems | eigenvalue classes | stable/unstable node, saddle, stable spiral (Re λ = −0.2) |
| Competition model | Jacobian J* = [[−2/3, −1/3], [−1/3, −2/3]] | λ = −1/3, −1 → **stable node** |
| Linearisation check | linear vs nonlinear trajectories | accurate close to the equilibrium, drifts far from it |
| Lotka–Volterra at (20, 10) | J = [[0, −2], [0.75, 0]] | λ = ±1.22i → **centre**, closed orbits |
| SIR, β = 0.6, γ = 0.2 | λ_I = βS* − γ = γ(R_eff − 1) | S* = 0.2 → λ = −0.08 (dies out); S* = 0.8 → λ = +0.28 (grows); threshold **S* = 1/3** |
| Vaccination extension | R₀ = β/γ = 4 | herd-immunity threshold **75%** |
| ODE vs Gillespie | Lotka–Volterra and SIRD | stochastic runs jump, vary in peak size and timing, and can die out early |

**Key insight:** the real part of an eigenvalue sets growth or decay and the imaginary part sets rotation, so "complex eigenvalues" do not mean instability. The epidemic threshold R_eff = 1 is the same event as an eigenvalue crossing zero.

## Figures

| Lotka–Volterra phase plane | SIR threshold |
|---|---|
| ![](figures/lotka_volterra.png) | ![](figures/sir_threshold.png) |
| **ODE vs stochastic SIRD** | **Stochastic replicates** |
| ![](figures/sird_ode_vs_stochastic.png) | ![](figures/sird_replicates.png) |

More in [`figures/`](figures/): matrix transformations, eigenvectors, signed graphs, feedback loops, linearisation check, vaccination.

## What I learned

- Linear algebra (eigenvectors as "natural directions") is the language behind stability in ecology and epidemiology.
- The Jacobian is a **local** tool; simulation is still needed far from equilibrium and in borderline cases (Re λ = 0).
- Deterministic models describe averages; **stochastic** models show the variability and extinction risk of small populations.

## Repository

```
dynamical_systems_stability.ipynb   guided notebook with my answers and extensions A–D
figures/                            15 exported figures
```

**Run:** open the notebook in Google Colab and run all cells.
