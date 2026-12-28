# PHYSBO vs random search

Question: can Bayesian optimization find a high value in fewer experiments than random search?

Setup: a made-up two-variable "strength" function (temperature and time) with two peaks,
961 candidates, 5 random starting points, 30 experiments in total, 20 runs per method.

Result (average best after 30 experiments): PHYSBO 82.2, random 66.9.
Worst run: PHYSBO 59.9, random 29.9.

Limitations: this is synthetic data, not real materials. Only one test function and one
scoring rule (EI) were tried.

Help used: an AI assistant wrote the starter code.
