# Corrected nonstationary root/dependency-order sweep

This directory contains the **paper-scale corrected sweep results** used for the
root-placement/dependency-order study in Example 2. These files are committed so
that the sweep figure and tabulated selection can be reproduced without repeating
all 900 GCBN fits.

Sweep settings (from `metadata.json`):

- master seed: 42
- fitting samples: 20,000
- dependency orders: k = 1, 2, 3
- root-set sizes: 1 through 12
- placements per root-set size: 25
- total fits: 900
- graph definition: base BFS/same-layer DAG plus ancestors within directed graph distance <= k
- same-layer parent cap: none

Files:

- `runs.csv`: all 900 fitted cases;
- `summary.csv`: mean/std/min/max standardized Gaussian W2 by root-set size and k;
- `best_by_order.csv`: best case at each dependency order;
- `metadata.json`: sweep settings and graph definition.

The best corrected k=3 case is roots **[401, 489]**, and this root set is stored as
`selected_roots` in `configs/diffusion_nonstationary.yaml`.

Average arc counts over all root placements/root-set sizes in this sweep are
approximately 820.89, 1820.34, and 2876.47 for k=1, 2, and 3, respectively.

To regenerate the sweep from scratch instead of using these archived values:

```bash
python scripts/run_root_sweep.py --jobs 8
```

Newly generated outputs are written to `results/generated/root_sweep/` and take
precedence in the post-processing notebook when present.
