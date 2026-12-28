# PHYSBO vs random search

**Question:** can Bayesian optimization (PHYSBO) find good candidates in fewer experiments than random search?

## 1. Real data: band gap near 1.4 eV

File: `bandgap_benchmark.ipynb`

- Data: `matbench_expt_gap` (4,604 experimental band gaps), loaded with matminer
- Features: composition-based Magpie features, standardized
- Goal: find a material with a band gap close to 1.4 eV
- Each run: 10 random starting points + 40 more trials (PHYSBO with EI, or random)
- 20 runs per method (seeds 0-19)

| After 50 trials | PHYSBO | Random |
|---|---|---|
| Runs within 0.02 eV of target | 17 of 20 | 8 of 20 |
| Average distance from target (eV) | 0.062 | 0.070 |

The average distances are close even though PHYSBO succeeded far more often, which suggests its few unsuccessful runs missed by a wider margin.

## 2. Synthetic test function

File: `physbo_benchmark.ipynb`

- Made-up two-variable function with two peaks, 961 candidates
- Each run: 5 random starting points + 25 more trials, 20 runs per method

| After 30 trials | PHYSBO | Random |
|---|---|---|
| Average best value | 82.2 | 66.9 |
| Worst run | 59.9 | 29.9 |

## Limitations

- "Experiments" are lookups in existing data or a formula, not lab work.
- Only one target value, one acquisition function (EI) and one feature set were tried.
- Only random search was used as a baseline.

## Help used

An AI assistant wrote the starter code and helped draft this README.
