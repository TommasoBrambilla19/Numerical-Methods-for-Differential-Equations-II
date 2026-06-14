# Numerical Methods for Differential Equations II (SF2528)

This repository contains computational implementations and lab reports developed for the SF2528 Numerical Methods for Differential Equations II course as part of the MSc in Applied and Computational Mathematics at KTH Royal Institute of Technology.

The projects focus on advanced numerical techniques for solving partial differential equations (PDEs), primarily exploring the theory, implementation, and error analysis of the Finite Element Method (FEM) and Discontinuous Galerkin (DG) methods.

**Co-author:** Matilde Reina (Lab 2)

---

## Repository Structure

### 📁 [Lab 1: The Finite Element Method (FEM)](./Lab_1_Finite_Element_Method)
An extensive exploration of P1 and Pk Finite Element Methods applied to Poisson and convection-diffusion-reaction equations. Features rigorous error convergence analysis ($L_2, L_\infty, H_1$) and simulations of 2D pollutant transport.

### 📁 [Lab 2: Discontinuous Galerkin (DG) Methods](./Lab_2_Discontinuous_Galerkin)
Implementation of DG methods for 1D hyperbolic conservation laws. Explores both linear wave propagation and non-linear dynamics (Burgers' equation), featuring numerical flux calculations (Lax-Friedrichs) and shock formation analysis.

---
**Tools & Languages:** Python, Jupyter Notebooks, NumPy, Matplotlib, SymPy