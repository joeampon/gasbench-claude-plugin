---
name: gasbench-evaluate
description: Tests a user's syngas prediction model on GasBench the honest way, by holding out whole studies, and reports the skill with its interval, the studies it beats the mean in, and a paired comparison with GasBench baselines. Use when the user asks to test, evaluate, benchmark or score a model on GasBench, to compare their model with GasBench baselines, or to find out whether their gasification ML model generalizes to new studies.
argument-hint: "[path to the user's model code, or a description of the model]"
---

# Test a model on GasBench

## 1. Find the user's Python and GasBench

- Run `python -c "import gasbench, sys; print(gasbench.__version__, gasbench.__file__, sys.executable)"` (on Windows try `py` if `python` fails). If GasBench is missing, ask before installing, then run `python -m pip install gasbench`.
- If `gasbench.__file__` is not inside `site-packages`, a local `gasbench.py` or `gasbench` folder is shadowing the package: stop and ask the user to rename it.

## 2. Get the model into the right shape

- The model needs `fit(X, Y)` and `predict(X)` returning shape (n, 4) in the order `h2_vol, co_vol, co2_vol, ch4_vol`. `X` is a DataFrame with missing values and text columns, so wrap scikit-learn regressors as `make_pipeline(preprocessor(features), regressor)` (`from gasbench.baselines import preprocessor`); wrap single-output regressors in `MultiOutputRegressor`.
- Choose the feature set with the user: `gb.FEATURE_SETS["conditions"]` (8 inputs) or `["conditions+composition"]` (16). Do not add study identity or anything derived from the targets.
- If the user's model was trained on outside data, ask what data: it may contain GasBench's own studies, which the report must state (rule 5).
- Fix all settings before scoring. Do not try settings on `loso` and keep the best; if the user wants tuning, put it inside the model, so it runs inside each training fold: for example a small class whose `fit(X, Y, groups)` runs a grid search with `GroupKFold` over those groups (GasBench passes the study of each training run to a `fit` that accepts `groups`).

## 3. Score it

Write a script in the user's folder (never named `gasbench.py`) and run it:

```python
import gasbench as gb
from gasbench.baselines import make_baseline
gb.silence_core_count_message()
features = gb.FEATURE_SETS["conditions+composition"]
model = ...
hard = gb.evaluate(model, split="loso", features=features, name="my_model")
easy = gb.evaluate(model, split="random_5fold", features=features, name="my_model")
print(hard)
hard.save("my_model_loso.json")
ref = gb.evaluate(make_baseline("random_forest", features), split="loso", features=features, name="random_forest")
ref.save("random_forest_loso.json")
```

- Use the baseline with the same feature set. `ridge` is quick; `random_forest` takes under a minute; tell the user when a run will take longer.
- Then read `references/compare-cards-code.md` (relative to this skill's base directory), save its code as `compare_gasbench_cards.py` in the user's folder, and run it with the user's Python on `my_model_loso.json` and `random_forest_loso.json` for the paired difference and its verdict.

## 4. Report

Report, in plain words and in this order:

1. The `loso` mean skill with its 95 % interval, and what 0 means (no better than the training mean).
2. The `random_5fold` score beside it, labelled as the leaky reference, and the gap between the two.
3. Per gas: skill and studies beating the mean (for example 16 of 25).
4. The paired difference from the baseline and the verdict: better only if the interval excludes zero (rule 6).
5. Where the score card was saved, with its full path, and that `gasbench check <file>` verifies it.

Never call a model better on a higher point estimate alone, never present the random-split score as the result, and say how many configurations were scored on the test folds (rule 4). For the full rules read `../gasbench-guide/references/reporting-rules.md`, relative to this skill's base directory.
