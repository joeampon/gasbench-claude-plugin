# GasBench API (version 1.0.0 unless marked)

## Data
- `gb.load(track="core", check=True)` returns a Dataset with `X`, `y`, `meta`, `track`, `corrections`; `len(d)` is the number of runs; `d.fingerprint()` identifies the data.
- `gb.load_raw()`: the frozen table before corrections (470 rows); not the benchmark values.
- `gb.verify()` or `gasbench verify`: checks every data file against the release checksums.
- `gb.FEATURE_SETS`: `"conditions"` (8 inputs), `"conditions+composition"` (16).
- `gb.TARGETS`: `["h2_vol", "co_vol", "co2_vol", "ch4_vol"]`.
- `gb.silence_core_count_message()`: hides the message printed when the core track loads.

## Models
- A model is any object with `fit(X, Y)` and `predict(X)` returning an array of shape (n, 4), or a class or zero-argument factory. If `fit` accepts `groups`, it receives the study of each training run.
- `from gasbench.baselines import preprocessor, make_baseline`. `preprocessor(features)` fills missing numbers with the training median and scales them, and one-hot encodes categories with a "missing" level. Typical model: `make_pipeline(preprocessor(features), RandomForestRegressor(...))`.
- `make_baseline(name, features)`; names: `mean`, `median`, `agent_mean`, `ridge`, `random_forest`, `gradient_boosting`, `hist_gradient_boosting`, `ridge_log_ratio`, `within_study_ridge`, `equilibrium_recalibrated`, `equilibrium_residual_ridge`, `equilibrium_residual_forest`, `equilibrium_restricted`.

## Evaluation
- `card = gb.evaluate(model, split="loso", features=features, name="my_model")`; splits `loso`, `loso_strict`, `random_5fold`.
- `print(card)`: per-gas table and the mean skill with its 95 % interval.
- `card.summary["mean_skill_vs_mean"]`, `card.summary["mean_skill_vs_mean_ci95"]`, `card.table()`, `card.targets[gas]` (fields include `skill_vs_mean`, `studies_beating_mean`, `studies_total`, `trend_spearman_median`).
- `card.predictions`: one row per scored run with `run_id`, `split_group`, `bootstrap_group`, `fold`, and `obs_<gas>`, `pred_<gas>`, `base_<gas>` for each gas.
- `card.save("file.json")`, `gb.ScoreCard.load("file.json")`.
- `from gasbench.uncertainty import card_arrays, skill_difference_interval`; `skill_difference_interval(card_arrays(a), card_arrays(b))` returns `difference`, `interval`, `share_of_draws_above_zero`.

## Checking
- `gasbench check card.json` or `from gasbench.leaderboard import check_card; check_card(dict)` returns a list of reasons; an empty list means accepted. In 1.0.0 it checks the official flag, version, data and fold digests, the measured values and the per-gas skills. Newer than 1.0.0: it rebuilds every number of the card from its predictions and also checks the baseline values and bootstrap groups.
- Command line (1.0.0): `gasbench verify | info | baselines | leaderboard | check CARD`.

## Newer than 1.0.0 (may be missing)
- `gb.check_range(X, reference=None, warn=True)`, `gb.training_ranges()`, `gb.training_levels()`, `gasbench range FILE.csv`.
- `gb.load_plastics()`: 12 plastic-rich runs kept apart from the benchmark as an outside test set.
