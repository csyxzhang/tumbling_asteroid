# Tumbling Asteroid Photometry, OpenGL Visualization & Case 3 Inversion Data

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Platform](https://img.shields.io/badge/Platform-Linux%20(x86__64)-lightgrey)
![Visualization](https://img.shields.io/badge/Visualization-OpenGL-orange)

This repository provides the **synthetic photometry calculation code** for tumbling (non-principal axis rotating) asteroids, companion **OpenGL 3D visualization videos** demonstrating **SAM** and **LAM** rotational dynamics, as well as the **observational lightcurve dataset and full optimization logs** for **Case 3 (Asteroid 2012 TC4)** using a parallel differential evolution algorithm (`jSO-SHADE`).

---

## 📁 Repository Structure

> Please adjust the file paths below if your uploaded filenames differ:

```text
.
├── libtumbling_asteroid_photometry.so   # Precompiled C shared library (core dynamics & photometry engine)
├── asteroid_photometry_demo.ipynb       # Jupyter Notebook for single-epoch brightness & lightcurve plotting
├── videos/                              # OpenGL-rendered 3D tumbling motion animations
│   ├── SAM_demo.mp4                     # Short-Axis Mode (SAM) 3D visualization
│   └── LAM_demo.mp4                     # Long-Axis Mode (LAM) 3D visualization
├── case3/                               # Case 3 (2012 TC4) observational data & inversion logs
│   ├── 2012TC4_2017_4.txt               # 2017 lightcurve dataset (3,173 data points, 4 segments)
│   └── de_fit.log                       # Full execution log of parallel jSO-SHADE + Nelder-Mead polishing
└── README.md
```

---

## ⚙️ Requirements

- **Operating System**: Linux (`x86_64`) for loading `libtumbling_asteroid_photometry.so`
- **Python**: Python 3.10+ (tested with `Python 3.10.19` and `NumPy 1.26.4`)
- **Python Packages**:
  ```bash
  pip install numpy matplotlib jupyter
  ```

---

## 🚀 Synthetic Brightness Calculation & Lightcurve Synthesis

The Python wrapper uses `ctypes` to interface with the underlying C shared library (`libtumbling_asteroid_photometry.so`), supporting synthetic relative brightness computation and publication-quality lightcurve plotting for both **Short-Axis Mode (SAM)** and **Long-Axis Mode (LAM)** triaxial rigid-body tumbling.

### 1. 15-Dimensional Physical & Dynamical Model Parameters

The `model_params` input must be a 15-element sequence of finite floating-point numbers:

| Index | Parameter | Physical Meaning | Unit / Constraints |
| :---: | :---: | :--- | :--- |
| 0 – 5 | `a1, a2, b1, b2, c1, c2` | Six semi-axes of the asymmetric triaxial ellipsoid (Cellinoid) | Dimensionless (`> 0`) |
| 6 – 7 | `lambdaL, betaL` | Ecliptic longitude and latitude of the angular momentum vector $\mathbf{L}$ | Degrees (`betaL ∈ [-90, 90]`) |
| 8 – 9 | `Pphi, Ppsi` | Precession period $P_\phi$ and rotation/oscillation period $P_\psi$ | Hours (`> 0`) |
| 10 – 11 | `phi0, psi0` | Initial Euler angles $\phi_0, \psi_0$ at reference epoch $t_0$ | Degrees |
| 12 – 14 | `K, B, gamma` | Surface scattering and phase-function photometric parameters | `gamma ∈ [0, 1]` |

The apparent combined period $P_{\mathrm{obs}}$ for each rotational mode is defined as:
- **SAM**: $P_{\mathrm{obs}} = \left| \frac{1}{P_\phi} - \frac{1}{P_\psi} \right|^{-1}$
- **LAM**: $P_{\mathrm{obs}} = \left| \frac{1}{P_\phi} + \frac{1}{P_\psi} \right|^{-1}$

### 2. Single-Epoch Brightness Example

```python
AST_POS = (-1.0, -2.0, -1.0)    # Heliocentric Cartesian coordinates of the asteroid (X, Y, Z) in AU
EARTH_POS = (-1.0, -2.0, 0.0)   # Heliocentric Cartesian coordinates of the Earth (X, Y, Z) in AU
MODEL_PARAMS = [
    1.0, 0.59,           # a1, a2
    0.59, 0.6,           # b1, b2
    0.26, 0.29,          # c1, c2
    197.5, 14.1,         # lambdaL, betaL (deg)
    2.1, 6.2,            # Pphi, Ppsi (Hours)
    134.0, 151.3,        # phi0, psi0 (deg)
    -0.0023, 0.37, 0.12  # K, B, gamma
]

# Compute relative brightness at dt = 0.0 hours in LAM mode
brt = calculate_asteroid_brightness(AST_POS, EARTH_POS, MODEL_PARAMS, dt=0.0, mode="LAM")
print(f"LAM brightness: {brt}")
# Output: 0.03756201848997922
```

> **Validation & Error Handling**: The C backend enforces strict physical and numerical checks (status codes `-1` to `-10`), including non-finite inputs, degenerate Sun/Earth geometry, out-of-bounds parameters, non-positive-definite inertia tensors, rigid-body triangle inequality violations, near-axisymmetric degeneracy guard bands (`< 1e-3`), and non-existent dynamical solutions for the requested mode. When invalid, the wrapper prints a diagnostic message and returns `None`.

### 3. Full-Time-Series Lightcurve Synthesis & Plotting

The notebook provides `synthesize_and_plot_lightcurve()`, which automatically samples over $n \times P_{\mathrm{obs}}$ cycles and generates publication-ready figures with period boundary annotations (supporting high-DPI `.png` and vector `.pdf` export):

```python
fig, times_arr, brt_arr = synthesize_and_plot_lightcurve(
    MODEL_PARAMS,
    mode="SAM",          # "SAM" or "LAM"
    AST_POS=AST_POS,
    EARTH_POS=EARTH_POS,
    n_cycles=4,
    save_path="./output/sam_lightcurve",  # Optional: saves both .png and .pdf
)
```

---

## 🎬 OpenGL 3D Visualization Videos

The `videos/` directory contains companion 3D animations rendered with **OpenGL**, illustrating the complex attitude evolution and spin-axis dynamics of an asymmetric triaxial tumbling asteroid in inertial space:

- **SAM (`SAM_demo.mp4`)**: Demonstrates Short-Axis Mode tumbling with coupled precession and nutation around the shortest principal axis.
- **LAM (`LAM_demo.mp4`)**: Demonstrates Long-Axis Mode tumbling with coupled precession and rotation around the longest principal axis.

---

## 📊 Paper Case 3: Asteroid 2012 TC4 Dataset & Optimization Log

### 1. Lightcurve Data Format (`2012TC4_2017_4.txt`)

This dataset contains **3,173** photometric observations of near-Earth asteroid **2012 TC4** taken during its 2017 close approach, grouped into **4 observational segments** (cumulative indices: `[101, 410, 1478, 3173]`). Each row has 9 comma-separated columns:

| Column | Description | Example |
| :---: | :--- | :--- |
| 1 | Julian Date (JD) | `2458032.694802` |
| 2 | Normalized Relative Brightness / Flux | `9.392571e-01` |
| 3 – 5 | Position Vector 1 at Observation Epoch (AU) | `-0.99680923, -0.21716773, -0.00157955` |
| 6 – 8 | Position Vector 2 at Observation Epoch (AU) | `-0.02224207, 0.00571750, -0.00161408` |
| 9 | Data Point Weight | `1.0` |

### 2. Parallel Evolutionary Inversion Summary (`de_fit.log`)

Case 3 was inverted using a **64-worker parallel `jSO-SHADE` Differential Evolution** algorithm followed by **Nelder-Mead local simplex polishing** over 10 free parameters (with 5 parameters fixed):

- **Optimization Configuration**:
  - Mode: `SAM` | Accuracy Factor: `ACC = 22`
  - Population Size: `NP = 128` | Max Generations: `MAX_GEN = 2000` | Workers: `64`
  - Fixed Parameters: `a1 = 1.0`, `lambdaL = 103.0°`, `betaL = -89.0°`, `Pphi = 0.141252 h`, `Ppsi = 0.45845 h`
  - Search Bounds (10 Free Parameters):
    - `a2 ∈ [0.6, 0.9]`, `b1, b2 ∈ [0.5, 0.8]`, `c1, c2 ∈ [0.2, 0.5]`
    - `phi0, psi0 ∈ [0.0, 360.0]`
    - `K ∈ [-0.006054, -0.002054]`, `B ∈ [0.2, 0.8]`, `gamma ∈ [0.05, 0.6]`

- **Convergence & Runtime**:
  - Initial Best MSE (LHS population): `3.1160542832e-02`
  - Best MSE after DE (2,000 generations, 256,139 NFEs): `1.2034887904e-02`
  - Final Best MSE after Nelder-Mead Polishing (1,500 evaluations, `372.6 s`): **`1.2034887895e-02`**
  - Total Wall-Clock Time: **`3.986 h`**

- **Best-Fit Dynamical State & 15D Solution**:
  - **Dynamical State**: `[SAM] k² = 0.380721, θ_max = 41.205°, r2 = 1.80012, r3 = 2.24352`
  - **Best-Fit `PARAMS15`**:
    ```python
    PARAMS15 = [
        1.0, 0.8351484984,                  # a1, a2
        0.6987672407, 0.564619866,          # b1, b2
        0.305787227, 0.4761582573,          # c1, c2
        103.0, -89.0,                       # lambdaL, betaL (deg)
        0.141252, 0.45845,                  # Pphi, Ppsi (Hours)
        134.1884301, 151.2678435,           # phi0, psi0 (deg)
        -0.004946911638, 0.6752632178, 0.6  # K, B, gamma
    ]
    ```

---

## 📖 Citation

If you use this code, dataset, or visualization materials in your research, please cite our paper:

```bibtex
@article{Author2026TumblingAsteroid,
  title   = {Your Paper Title Here},
  author  = {Author, A. and Coauthor, B.},
  journal = {Journal Name},
  year    = {2026}
}
```

## 📄 License

This project is released under the MIT License.
