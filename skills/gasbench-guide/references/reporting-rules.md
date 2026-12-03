# Rules for reporting a GasBench result

These are the rules published in the GasBench README. Apply them when a user writes up a result.

1. Use the official splits unchanged, and report `loso`. Reporting only `random_5fold` is not a GasBench result.
2. Use only the allowed inputs. Do not use study identity, or anything derived from the targets, as a feature.
3. Fit everything (scaling, imputation, feature selection, tuning) inside the training fold. Never choose a model, a setting or a feature set by its score on the test folds.
4. Report the score card with its interval and the training mean's numbers on the same split, and say how many models or settings were scored on the test folds before the one reported.
5. Say what else the model was trained on: external data may contain the benchmark's own studies.
6. Call a model better than another only if the paired interval of the difference between their skills excludes zero (`gasbench.uncertainty.skill_difference_interval`; the leaderboard's tiers do this against the best model). A higher point estimate inside the same tier is not a result.

A sentence that follows the rules (the numbers are only an illustration):

> On GasBench (version X, split loso), the model scored a mean skill of +0.07 (95 % interval −0.03 to +0.22) against the training mean, beating the mean in 16 of 25 studies; its paired difference from the ridge baseline was +0.03 (−0.09 to +0.13), so the two cannot be told apart. It was the only configuration scored on the test folds.
