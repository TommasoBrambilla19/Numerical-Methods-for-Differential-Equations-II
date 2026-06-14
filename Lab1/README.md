# Lab 1: The Finite Element Method

This section explores the implementation and mathematical analysis of the Finite Element Method (FEM) for 1D and 2D boundary value problems.

### Implementations


* **`ex1_lab1.ipynb`**: Implementation of P1-FEM for a 1D Poisson problem. Includes rigorous benchmarking of $L_\infty$, $L_2$, and $H_1$ error convergence rates against the exact analytical solution.
* **`ex2_lab1.ipynb`**: Analysis of the discrete 1D Laplacian, deriving the weak (Galerkin) formulation and computing its eigenvalues and eigenvectors using P1-FEM.
* **`ex3_lab1.ipynb`**: Extension to higher-order P$k$-FEM ($k=2, 3$) in 1D. Solves a convection-diffusion-reaction equation utilizing Gaussian quadrature for integral approximations.
* **`ex4_lab1.ipynb`**: Investigates a 1D convection-dominated problem ($-u'' + \beta u' = 0$), analyzing error convergence and numerical stability for varying magnitudes of the advection parameter $\beta$.
* **`ex5_lab1.ipynb`**: Implementation of P1-FEM in 2D. Solves a Poisson problem on a square domain, validating quadratic and linear convergence rates for $L_2$ and $L_\infty$ errors respectively.
* **`ex6_lab1.ipynb`**: Simulates a general advection-diffusion-reaction problem in 2D. Models the transport of a pollutant concentration, visualizing how variations in the advection vector shape the spread.