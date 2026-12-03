---
name: gasbench-guide
description: Explains GasBench, the benchmark for predicting syngas composition (H2, CO, CO2, CH4) from gasification conditions and feedstock, and answers questions about its data, splits, scores and rules. Use when the user mentions GasBench or gasbench, asks how to load or use the gasification benchmark, what its 336 runs or 25 studies contain, what skill, leave-one-study-out (loso) or a score card means, how to report a GasBench result, or why a model scores well on a random split but poorly on held-out studies.
---

# GasBench guide

GasBench is a Python package (`pip install gasbench`, Python 3.10+; source https://github.com/joeampon/gasbench, MIT code licence) that ships a checked dataset and a fixed test for syngas prediction. It does not contain a prediction model of its own: it judges models that users bring.

## Facts to state correctly

- Core data: 336 steady-state gasification runs from 25 studies, every value checked against the original paper. Load with `gb.load("core")`: `d.X` (16 inputs), `d.y` (4 targets), `d.meta` (study in `split_group`, run ID, DOI in `experiment_doi`, feed class).
- Targets: `h2_vol`, `co_vol`, `co2_vol`, `ch4_vol`, the four gases as percent of their sum (four-gas basis; C2+ and N2 are not targets).
- Inputs: conditions `temp_c`, `pressure_bar`, `equivalence_ratio`, `steam_biomass_ratio`; feed `feed_c_daf_wt`, `feed_h_daf_wt`, `feed_n_daf_wt`, `feed_s_daf_wt`, `feed_o_daf_wt` (dry-ash-free), `feed_ash_db_wt`, `feed_vm_db_wt`, `feed_fc_db_wt` (dry); categories `reactor_type`, `agent`, `bed_material`, `catalyst` (blank catalyst means none). `gb.FEATURE_SETS["conditions"]` has 8 inputs, `["conditions+composition"]` all 16.
- Splits: `loso` (leave one study out, the primary test), `loso_strict` (holds out groups of related studies), `random_5fold` (the leaky reference: runs of one study land in both training and test).
- Score: skill = 1 − RMSE(model) / RMSE(training mean of the same fold), per gas, averaged over the four gases. 0 means no better than always predicting the training mean; 1 is perfect. Each card carries a 95 % interval from resampling studies.
- The headline result: the 14 standard model configurations score +0.34 to +0.60 on `random_5fold` but −0.07 to +0.10 on `loso`. On held-out studies most models cannot be told apart (22 of 28 share the top tier of the leaderboard). The example ridge model in the GasBench paper scores 0.34 on the random split and −0.01 on held-out studies.
- Feeds are mostly biomass (307 of 336 runs); there is almost no plastic. Warn that predictions for plastic-rich or otherwise unusual feeds are extrapolations, and use the gasbench-check-range skill to show which inputs are outside.

## How to answer

- Teach in plain steps; many users are chemical engineers new to Python. Give code the user can paste into a `# %%` cell or a script.
- Always distinguish the random split from `loso`, and never present a random-split score as a GasBench result.
- When a user reports a score, ask for or compute the `loso` score, its interval and how many studies the model beat the mean in.
- Apply the six reporting rules in `references/reporting-rules.md` whenever the user is writing up a result.
- For exact function names and arguments, read `references/api.md` before writing code. Check the installed version with `python -c "import gasbench; print(gasbench.__version__)"`; functions marked "newer than 1.0.0" there may be missing.

## Pitfalls to catch

- A user file or folder named `gasbench.py` or `gasbench` in the working folder shadows the package (`AttributeError: module 'gasbench' has no attribute ...`). Tell the user to rename it and restart the kernel; confirm with `print(gasbench.__file__)`, which must point into `site-packages`.
- `pip install gasbench` typed inside a Python cell fails with `SyntaxError`; in a notebook or VS Code cell use `%pip install gasbench`, in a terminal `python -m pip install gasbench` (on Windows `py -m pip install gasbench`).
- Small differences (about 0.01 in skill) between computers come from library versions, mainly pandas and scikit-learn; `requirements-lock.txt` in the repository pins the versions of the official results.
- Choosing a model or setting by its `loso` score and then reporting that score is tuning on the test; say so if the user does it.
