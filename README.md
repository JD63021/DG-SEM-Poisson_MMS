# 2D DGSEM Poisson Solver: Modal p-Refinement and Timing Analysis

## Description

This repository contains a high-order **Discontinuous Galerkin Spectral Element Method (DGSEM)** solver for the 2D Poisson equation. This specific script is designed to perform a "p-sweep," increasing the polynomial order from  up to  (or higher) to analyze spectral convergence and computational performance.

Unlike standard continuous FEM, this implementation uses a **modal basis** (Legendre polynomials) and the **Symmetric Interior Penalty Galerkin (SIPG)** method to handle the jumps across element interfaces.

## Mathematical Problem

The script solves the Poisson equation on a 2D domain:


* **Exact Solution:** A smooth product of sines: .
* **Source Term:** .
* **Discretization:** SIPG DG method with modal Legendre basis functions on quadrilateral elements.

## Required Dependencies

To run this solver, the following files must be present in your repository:

1. **mesh5_gmsh.m:** Utility to parse GMSH mesh files and extract connectivity, coordinates, and boundary tags.
2. **build_stiffness_operator_dg_modal_anyp.m:** The core assembly engine that builds the global DG stiffness matrix  and load vector  for a given polynomial degree .
3. **testCase.m:** A class or script defining the test configuration, specifically the path to the `.m` or `.geo` mesh file (`gmshVelFile`).
4. **gauleg.m:** (If not included as a local helper) A function to generate Gauss-Legendre quadrature points and weights.

## Technical Features

* **Modal Basis:** Uses tensor-product Legendre polynomials. This allows for hierarchical enrichment where increasing  simply adds higher-frequency modes to the solution space.
* **SIPG Formulation:** Implements the Symmetric Interior Penalty Galerkin method. The `penalty` and `theta` (set to 1 for SIPG) parameters control the enforcement of weak continuity and stability.
* **P-Agnostic Assembly:** The solver is designed to be degree-independent, allowing head-to-head comparisons of accuracy vs. cost from  to .
* **Timing Metrics:** The script includes high-precision timers (`tic/toc`) to separate **Assembly Time** (building the operator) from **Solve Time** (matrix inversion).
* **Convergence Scaling:** It calculates the "broken"  error (the  norm calculated element-by-element) to monitor the exponential decay of the error.

## Performance and Accuracy Diagnostics

The script outputs a summary for the final sweep (), providing:

* **Assembly vs. Solve Time:** Helps identify the computational bottleneck as  increases.
* **Log-Log Metrics:** Prints  and  for easy plotting of convergence slopes.
* **Local Alpha Rate:** (If enabled in diagnostics) Measures how many orders of magnitude in accuracy are gained for each increment in .

## Configuration

The primary "knobs" located at the top of the script are:

* `Pmax`: The maximum polynomial order to test (typically up to 12).
* `penalty`: The SIPG penalty coefficient. Note: For very high  (e.g., ), this value may need to be increased to maintain stability.
* `theta`: Set to  for the standard Symmetric (SIPG) formulation.

## How to Use

1. Ensure all dependent files (`mesh5_gmsh`, `testCase`, etc.) are in your MATLAB path.
2. Open `DGSEM12thordertest.m`.
3. Set `Pmax` to your desired upper limit.
4. Run the script.
5. View the Command Window for a sweep-by-sweep report of  error and a final summary of execution time.

