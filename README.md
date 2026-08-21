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
│   ├── mesh.py                  # Gmsh mesh readers and adjacency
│   ├── random.py                # deterministic random streams
│   ├── io.py                    # result-file loading helpers
│   ├── plotting.py              # shared paper plotting helpers
│   └── fem/
│       ├── pullout.py
│       └── diffusion.py
├── configs/                     # paper-scale settings
├── meshes/                      # frozen meshes used in the manuscript
├── scripts/                     # numerical experiment runners
├── notebooks/                   # paper figures and sweep post-processing
├── results/README.md            # generated-output conventions
├── environment.yml
├── pyproject.toml
├── CITATION.cff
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
source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\activate       # Windows
python -m pip install --upgrade pip
python -m pip install --editable ".[notebooks]"
```

The GCBN fitting implementation uses the released package `py-banshee==1.1.2`; no modified copy is vendored in this repository.

### PyBANSHEE large-parent compatibility

For larger GCBN parent sets, PyBANSHEE 1.1.2 can overflow when constructing an internal conditioning-set cache key using fixed-width integer arithmetic. `gcbn_fe.gcbn` applies an in-memory compatibility patch that keeps the same cache-key definition but stores it as a Python arbitrary-precision integer. The package installation itself is not modified.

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

Independent deterministic random streams are used for model fitting, Monte Carlo propagation, root-set generation and metric evaluation. Within each Monte Carlo model comparison, common Gaussian base realizations are used for GT, GP and GCBN so that model differences are not obscured by avoidable sampling variability.

The Wasserstein metric is stage-specific:

- **latent Gaussian models:** standardized closed-form Gaussian Wasserstein-2 distance, `W2^G`;
- **propagated responses:** standardized sliced Wasserstein-2 distance, `W2^S`;
- for the scalar pullout-tip quantity, sliced Wasserstein reduces to ordinary one-dimensional Wasserstein-2;
- the 2D response comparisons use 256 common random projection directions.

The geometry-aware benchmark first constructs the intended material-path pre-covariance pattern. Because this matrix is not positive semidefinite on the supplied mesh, it is spectrally corrected and normalized to unit diagonal before being used as the latent Gaussian reference correlation.

## Reproducing the paper calculations

The numerical runs and plotting are deliberately separated. Scripts write arrays/tables to `results/generated/`; notebooks consume those saved results and export figures to `results/figures/`.

### Example 1 — 1D pullout

Selected paper case and the four physical-marginal pairs:

```bash
python scripts/run_pullout.py
```

The dependency-order study used for the latent `k`-convergence figure is separate:

```bash
python scripts/run_pullout_order_sweep.py
```

Paper figures are produced from:

```text
notebooks/01_pullout.ipynb
```

The selected model uses `k=7`. On the one-dimensional line mesh, the general mesh-supported construction is exactly equivalent to the corresponding order-`k` Markov-chain parent structure.

### Example 2 — nonstationary 2D diffusion

The full root-count/dependency-order study contains 12 root-set sizes, 25 placements per size and `k=1,2,3` (900 GCBN fits). The corrected paper-scale sweep outputs are already archived in:

```text
results/reference/root_sweep_nonstationary/
```

`notebooks/04_root_sweep_nonstationary.ipynb` reads these values by default and reproduces the sweep figure without refitting. To regenerate the complete sweep from scratch:

```bash
python scripts/run_root_sweep.py --jobs 8
```

`--jobs` controls the number of parallel worker processes. Newly generated values in `results/generated/root_sweep/` take precedence over the archived reference tables.

The best corrected `k=3` configuration from the archived sweep is roots **401 and 489**; these are stored as `selected_roots` in `configs/diffusion_nonstationary.yaml`. Run the selected forward benchmark with:

```bash
python scripts/run_nonstationary_diffusion.py
```

The figures, including the root-wave schematic, root-placement sensitivity and propagated response fields, are generated from:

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

The selected roots in `configs/diffusion_nonstationary.yaml` are already synchronized with the corrected archived sweep. The standard reproduction script uses the archived root sweep and runs the selected numerical examples:

```bash
bash scripts/reproduce_all.sh
```

To additionally regenerate the complete 900-fit root sweep from scratch:

```bash
REGENERATE_ROOT_SWEEP=1 JOBS=8 bash scripts/reproduce_all.sh
```

## Main output files

The exact set depends on the example, but the runners primarily produce:

- `summary.json` — fitted GP parameters, adopted GCBN topology and reported W2 values;
- `latent_covariances.npz` — GT, GP and GCBN latent covariance/correlation matrices;
- `mc_*.npz` — Monte Carlo response moments;
- `pert_*.npz` — first-order response moments;
- root/order sweep CSV files and saved root-sensitivity artifacts for Example 2.

See `results/README.md` for loading `.npz` files.

## Paper-figure notebooks

The notebooks do not rerun the expensive 20,000-sample forward Monte Carlo calculations. They read saved outputs and reproduce the manuscript visualizations.

- `01_pullout.ipynb` — Example 1 latent/input and propagated-response figures, including the four marginal-pair comparison;
- `02_nonstationary_diffusion.ipynb` — Example 2 mesh/root wave, covariance, root sensitivity and response plots;
- `03_geometry_aware.ipynb` — Example 3 geometry/path-distance, root wave, covariance and response plots;
- `04_root_sweep_nonstationary.ipynb` — root/order sweep execution and post-processing (`RUN_SWEEP=False` by default).

The notebooks export PDF figures through the common formatting routines in `gcbn_fe.plotting`.

## Meshes

The exact meshes used in the manuscript are stored under `meshes/`. The canonical reproduction therefore does not require Gmsh and preserves the element numbering/order used by the graph construction. See `meshes/README.md` for formats.

## Citation

`CITATION.cff` is included so GitHub can expose a **Cite this repository** entry. The paper DOI/repository DOI can be added once available.

## License

- Software and executable code authored for this repository: **MIT License** (`LICENSE`).
- Documentation, supplied meshes and non-software assets authored for this work: **CC BY 4.0** (`LICENSES/CC-BY-4.0.txt`).

Third-party dependencies are not redistributed and remain under their own licenses.
