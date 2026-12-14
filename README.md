# Balitsky–Kovchegov Equation

A C++17 numerical solver for a one-dimensional version of the **Balitsky–Kovchegov (BK) equation**, which describes the evolution in rapidity of the dipole–target scattering amplitude in high-energy QCD, including the non-linear effects that lead to gluon saturation.

## Theoretical background

### The BK equation

At leading order and fixed coupling, the scattering amplitude $N$ of a quark–antiquark dipole evolves with rapidity $y$ as

$$\frac{\partial N(y,\mathbf{r})}{\partial y} = \frac{\bar\alpha_s}{2\pi} \int d^2\mathbf{r}'\,\frac{r^2}{r'^2\,(\mathbf{r}-\mathbf{r}')^2} \left[ N(\mathbf{r}') + N(\mathbf{r}-\mathbf{r}') - N(\mathbf{r}) - N(\mathbf{r}')\,N(\mathbf{r}-\mathbf{r}') \right]$$

where $\mathbf{r}$ is the transverse size of the parent dipole, $\mathbf{r}'$ and $\mathbf{r}-\mathbf{r}'$ are the sizes of the daughter dipoles, and $\bar\alpha_s = \alpha_s N_c/\pi$. The linear terms describe the growth of the gluon density, and the quadratic term tames it, so that $N$ saturates at 1.

### One-dimensional version

This code neglects the angular dependence of the kernel. The size of the second daughter dipole is taken as $|r - r'|$ and the measure becomes $d^2\mathbf{r}' \to 2\pi r'\,dr'$:

$$\frac{\partial N(y,r)}{\partial y} = \frac{\bar\alpha_s}{2\pi} \int_{r_{\min}}^{r_{\max}} 2\pi r'\,dr'\,\frac{r^2}{r'^2\,(r-r')^2} \left[ N(r') + N(|r-r'|) - N(r) - N(r')\,N(|r-r'|) \right]$$

### Initial condition

The evolution starts at $y = 0$ from the Golec-Biernat–Wüsthoff (GBW) model:

$$N(0,r) = 1 - \exp\left(-\frac{r^2 Q_{s0}^2}{4}\right), \qquad Q_{s0}^2 = 0.24\ \mathrm{GeV}^2$$

## Numerical method

| Step | Method |
|---|---|
| Dipole size | Uniform grid in $z = \ln r$ with 800 points, from $10^{-6}$ to $10^{2}\ \mathrm{GeV}^{-1}$ |
| Integral over $r'$ | Trapezoidal rule in $\ln r'$, setting the singular point $r' = r$ to zero |
| $N$ between grid points | Linear interpolation in $\ln r$ |
| $N$ outside the grid | $N \propto r^2$ below $r_{\min}$, constant above $r_{\max}$ |
| Evolution in $y$ | Fourth-order Runge–Kutta with $\Delta y = 0.05$ |

## Requirements

- A C++17 compiler and CMake 3.28 or later, both provided by the conda environment in `env/environment.yml`
- [gnuplot](http://www.gnuplot.info/), only needed for the plots

To create the conda environment:

```bash
conda env create -f env/environment.yml
```

## 1. Setup (first time only, or if you add/rename/remove source files)

```bash
conda activate bk_eq

cmake -S . -B build
```

## 2. Compile and run (every time you edit existing code)

```bash
cmake --build build

./build/main
```

## Programs

| Executable | Purpose |
|---|---|
| `main` | Tests the Runge–Kutta and trapezoidal methods |
| `main2` | Integral of the BK equation at $y = 0$ as a function of its limits, on a uniform grid in $r'$ |
| `main3` | Same study on a uniform grid in $\ln r'$ |
| `main4` | Evolution of $N(y,r)$ from $y = 0$ to $y = 10$ with $\bar\alpha_s = 0.2$ |

The programs write to standard output. To reproduce the data and the plots, run from the root of the repository:

```bash
# Evolution in rapidity -> plots/evolucion.pdf
./build/main4 > plots/evolucion.txt
gnuplot first_sol.gp

# Dependence on the integration limits -> I_vs_rmin.pdf, I_vs_rmax.pdf
./build/main2 > integral.txt
gnuplot graficas.gp

# Same, on a logarithmic grid -> I_vs_rmin_log.pdf, I_vs_rmax_log.pdf
./build/main3 > integral_log.txt
gnuplot graficas_log.gp
```

## Results

Solution of the one-dimensional BK equation for different values of the rapidity $y$:

![Dipole amplitude N(y, r) as a function of r for y = 0, 1, 5 and 10](plots/evolucion.png)

Between $y = 1$ and $y = 10$ the amplitude moves towards smaller dipole sizes, which corresponds to a saturation scale that grows with rapidity.

All the figures are available as PDF:

| Figure | Description |
|---|---|
| [`evolucion.pdf`](plots/evolucion.pdf) | $N(y,r)$ at $y = 0, 1, 5, 10$ |
| [`I_vs_rmin.pdf`](plots/I_vs_rmin.pdf), [`I_vs_rmax.pdf`](plots/I_vs_rmax.pdf) | Integral at $r = 1/Q_{s0}$ against its lower and upper limits |
| [`I_vs_rmin_log.pdf`](plots/I_vs_rmin_log.pdf), [`I_vs_rmax_log.pdf`](plots/I_vs_rmax_log.pdf) | Same, on the logarithmic grid |

## Repository structure

```
.
├── CMakeLists.txt
├── env/environment.yml      # conda environment
├── include/bk/              # headers
├── src/
│   ├── BKec.cpp             # right-hand side of the BK equation
│   ├── RungeKutta4.cpp      # evolution in rapidity
│   ├── dipole.cpp           # logarithmic grid, GBW condition, interpolation
│   ├── function.cpp         # integrand at y = 0 and test functions
│   ├── trapezoid.cpp        # trapezoidal rule
│   └── main.cpp, main2.cpp, main3.cpp, main4.cpp
├── plots/                   # data and figures
└── *.gp                     # gnuplot scripts
```

## References

1. I. Balitsky, *Operator expansion for high-energy scattering*, Nucl. Phys. B **463**, 99 (1996). [arXiv:hep-ph/9509348](https://arxiv.org/abs/hep-ph/9509348)
2. Y. V. Kovchegov, *Small-x F₂ structure function of a nucleus including multiple pomeron exchanges*, Phys. Rev. D **60**, 034008 (1999). [arXiv:hep-ph/9901281](https://arxiv.org/abs/hep-ph/9901281)
3. K. Golec-Biernat and M. Wüsthoff, *Saturation effects in deep inelastic scattering at low Q² and its implications on diffraction*, Phys. Rev. D **59**, 014017 (1998). [arXiv:hep-ph/9807513](https://arxiv.org/abs/hep-ph/9807513)
