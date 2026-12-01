# Sod Shock Tube CFD Solver — Python

## Overview

This project implements a one-dimensional Computational Fluid Dynamics (CFD) solver for the classical Sod Shock Tube problem.

The solver uses the compressible Euler equations and the Finite Volume Method to simulate the propagation of shock waves, contact discontinuities and rarefaction waves.

## Numerical Methods

- One-dimensional compressible Euler equations
- Finite Volume Method
- First-order Rusanov numerical flux
- CFL-based adaptive time stepping
- Transmissive boundary conditions

## Simulation Parameters

| Parameter | Value |
|---|---:|
| Ratio of specific heats (\(\gamma\)) | 1.4 |
| Computational domain | [0, 1] |
| Initial diaphragm position | 0.5 |
| Main grid resolution | 400 cells |
| CFL number | 0.5 |
| Final simulation time | 0.20 |

## Verification and Validation

The solver is evaluated using:

- Comparison against the exact Riemann solution.
- Mass and total energy conservation checks.
- Physical validity checks for density and pressure.
- Grid convergence study with 100, 200, 400 and 800 cells.
- L1, L2 and L-infinity error metrics.

The numerical results show decreasing L1 errors with mesh refinement.

## Main Results

The simulation captures the three characteristic wave structures of the Sod problem:

1. Rarefaction wave
2. Contact discontinuity
3. Shock wave

Numerical diffusion is observed near discontinuities, as expected from the first-order Rusanov scheme.
### Density Evolution

The following figure illustrates the density distribution at different simulation times.

![Density Evolution - Sod Shock Tube](density_evolution.png)

### Grid Convergence Study

The following figure shows the L1 error reduction as the computational mesh is refined.

![Grid Convergence Study](final_grid_convergence.png)

### Grid Convergence Results

| Number of Cells | Density L1 Error | Velocity L1 Error | Pressure L1 Error |
|---:|---:|---:|---:|
| 100 | 0.02351 | 0.04151 | 0.02168 |
| 200 | 0.01648 | 0.02439 | 0.01332 |
| 400 | 0.01079 | 0.01406 | 0.00802 |
| 800 | 0.00692 | 0.00801 | 0.00472 |
## Requirements

- Python 3
- NumPy
- Matplotlib

## How to Run

The project is provided as a Jupyter Notebook and can be executed using Google Colab.

1. Open Google Colab.
2. Upload `Sod_Shock_Tube_CFD_Solver_Python.ipynb`.
3. Select Runtime → Run all.

## Future Work

- Higher-order spatial reconstruction.
- HLL and HLLC flux comparisons.
- Two-dimensional compressible flow simulations.
- Numerical performance optimization.

## Author

Developed as a Computational Fluid Dynamics learning and engineering project.
