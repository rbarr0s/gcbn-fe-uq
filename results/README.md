# Results

The experiment scripts create numerical outputs under `results/generated/`.
The post-processing notebooks read those files and export figures under
`results/figures/`.

The corrected paper-scale root/dependency-order sweep for Example 2 is committed
under `results/reference/root_sweep_nonstationary/`. These compact CSV/JSON files
are part of the reproducibility record and allow Figure 16 and the final root
selection to be reproduced without rerunning all 900 fits.

Both directories are ignored by Git by default because the paper-scale Monte
Carlo outputs can be large. For an archival paper release, the final numerical
outputs used for the manuscript can optionally be deposited separately (for
example with the repository release or a DOI-backed data archive).

Most dense arrays are stored as compressed NumPy archives (`.npz`). They can be
read with:

```python
import numpy as np

with np.load("results/generated/pullout/latent_covariances.npz", allow_pickle=False) as data:
    print(data.files)
    sigma_gt = data["E_GT"]
```

or with the repository helper:

```python
from gcbn_fe.io import load_npz

data = load_npz("results/generated/pullout/latent_covariances.npz")
sigma_gt = data["E_GT"]
```
