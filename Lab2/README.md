# Lab 2: Discontinuous Galerkin (DG) Methods

This section explores the construction and mathematical analysis of Discontinuous Galerkin (DG) methods for solving one-dimensional hyperbolic conservation laws.

### Contents
* **`Lab2_Report.pdf`**: Comprehensive analytical report covering the derivation of characteristic curves, weak DG formulations, and the application of the Lax-Friedrichs (Rusanov) numerical flux to couple adjacent elements.

### Implementations


* **`DG_linear_ex6.ipynb`**: Constructs a DG method for a linear 1D hyperbolic conservation law ($u_t + au_x = 0$) with periodic boundary conditions. Includes detailed error convergence testing ($L_2$ and $L_\infty$) to verify the theoretical order of accuracy.
* **`DG_non_linear_ex7.ipynb`**: Extends the DG framework to non-linear hyperbolic conservation laws, specifically solving Burgers' equation ($u_t + (u^2/2)_x = 0$). Simulates wave steepening, shock formation, and compares inflow versus outflow edge errors.