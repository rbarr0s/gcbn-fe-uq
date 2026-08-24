# GCBN-FE-UQ

Reproducibility code for the manuscript on **mesh-supported Gaussian Copula-based Bayesian Networks (GCBNs) for forward uncertainty propagation in finite-element models**.

The repository contains the numerical implementation used for three paper examples:

1. a one-dimensional pullout/Winkler problem with smooth and sharply transitioning latent dependence;
2. a two-dimensional diffusion problem with a nonstationary reference covariance, including the root-placement/dependency-order study;
3. a two-dimensional geometry-aware diffusion problem using material-path distances around an X-shaped void.

The repository is intentionally limited to the code, fixed meshes, experiment configurations and post-processing notebooks needed to reproduce the manuscript results. Exploratory notebooks, development archives and regression tests are not included in this paper-facing version.

## Repository structure

```text
gcbn-fe-uq/
├── src/gcbn_fe/                 # numerical implementation
│   ├── graph.py                 # mesh-supported DAG and dependency order k
│   ├── gcbn.py                  # PyBANSHEE fitting interface
│   ├── gp.py                    # GP/reference dependence models
│   ├── copula.py                # latent-to-physical marginal mapping
│   ├── wasserstein.py           # Gaussian W2 and sliced W2 metrics
│   ├── linalg.py                # symmetric/PSD linear-algebra utilities
│   ├── mesh.py                  # Gmsh mesh readers and adjacency definition
│   ├── random.py                # deterministic random streams, master seed definition
│   ├── io.py                    # result-file loading helpers
│   ├── plotting.py              # shared paper plotting helpers
│   └── fem/
│       ├── pullout.py
│       └── diffusion.py
├── configs/                     # paper-scale settings
├── meshes/                      # meshes used in the manuscript
├── scripts/                     # numerical experiment runners for each example
├── notebooks/                   # paper figures and sweep post-processing
├── results/README.md            # generated-output conventions
├── environment.yml
├── pyproject.toml
└── LICENSE / LICENSES/
```

## Installation

The reference environment uses Python 3.10.

### Conda

```bash
conda env create -f environment.yml
conda activate gcbn-fe-uq
python -m pip install --editable "."
```

### Standard Python environment

```bash
python -m venv .venv
# source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\activate       # Windows
python -m pip install --upgrade pip
python -m pip install --editable ".[notebooks]"
```

The GCBN fitting implementation uses the released package `py-banshee==1.1.2`.

### PyBANSHEE compatibility

The rank-correlation matrix returned by the public PyBANSHEE interface is mapped back to the latent Gaussian Pearson correlation through

```text
rho_N = 2 sin(pi rho_S / 6).
```

## Reproducibility conventions

Paper-scale settings are stored in `configs/`. Unless overridden from the command line, the main calculations use

```text
master seed = 42
N_fit       = 20,000
N_MC        = 20,000
```

The Wasserstein metric depends on the nature:

- **latent Gaussian models:** standardized closed-form Gaussian Wasserstein-2 distance, `W2^G`;
- **propagated responses:** standardized sliced Wasserstein-2 distance, `W2^S`;

## Reproducing the paper calculations

The numerical runs and plotting are deliberately separated. Scripts write arrays/tables to `results/generated/`; notebooks consume those saved results and export figures to `results/figures/`.

### Example 1 — 1D pullout

Selected paper case and additional four physical-marginal pairs:

```bash
python scripts/run_pullout.py
```

The dependency-order study used for the latent `k`-convergence figure is separate:

```bash
python scripts/run_pullout_order_sweep.py
```

Paper figures, however, are produced from:

```text
notebooks/01_pullout.ipynb
```

The selected model uses `k=7`.

### Example 2 — nonstationary 2D diffusion

The full root-count/dependency-order study contains 12 root-set sizes, 25 placements per size and `k=1,2,3` (900 GCBN fits). The paper-scale sweep output is archived in:

```text
results/reference/root_sweep_nonstationary/
```

`notebooks/04_root_sweep_nonstationary.ipynb` reads these values by default and reproduces the sweep figure without refitting. To regenerate the complete sweep from scratch:

```bash
python scripts/run_root_sweep.py --jobs 8
```

`--jobs` controls the number of parallel worker processes.

The best `k=3` configuration from the archived sweep is root-set = **[401, 489]**; these are stored as `selected_roots` in `configs/diffusion_nonstationary.yaml`. Run the forward benchmark with:

```bash
python scripts/run_nonstationary_diffusion.py
```

The figures are generated from:

```text
notebooks/02_nonstationary_diffusion.ipynb
notebooks/04_root_sweep_nonstationary.ipynb
```

### Example 3 — geometry-aware 2D diffusion

```bash
python scripts/run_geometry_aware.py
```

The selected paper model uses `k=3`. Figures are generated from:

```text
notebooks/03_geometry_aware.ipynb
```

### Run all paper calculations

```bash
bash scripts/reproduce_all.sh
```

## Meshes

The exact meshes used in the manuscript are stored under `meshes/`.

## License

- Software and executable code authored for this repository: **MIT License** (`LICENSE`).
- Documentation, supplied meshes and non-software assets authored for this work: **CC BY 4.0** (`LICENSES/CC-BY-4.0.txt`).

Third-party dependencies are not redistributed and remain under their own licenses.
