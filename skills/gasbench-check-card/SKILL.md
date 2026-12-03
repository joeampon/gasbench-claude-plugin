---
name: gasbench-check-card
description: Checks a saved GasBench score card (a .json file) and explains in plain words whether it is accepted and, if not, why. Use when the user asks to check, verify or validate a GasBench score card or result file, asks whether a reported GasBench score can be trusted, or when a reviewer wants to confirm a submitted card.
argument-hint: "[path to the score card .json]"
---

# Check a GasBench score card

1. Locate the card file and the user's Python with GasBench (see the gasbench-evaluate skill, step 1).
2. Run `gasbench check <card.json>` (or `python -m gasbench check <card.json>`). Run it from a folder that has no `gasbench.py` in it.
3. Read the output. "Accepted" means: made with the official splits and data of the installed release, and its scores follow from its predictions. Otherwise each line is a reason; explain each one:
   - "not official": the card was made with custom folds, a changed dataset or partial corrections; its scores are not GasBench results.
   - "made with GasBench X, this is Y": the card comes from another release; check it with that release (`pip install gasbench==X`) or remake it.
   - "benchmark data differ" or "folds differ": the data or splits were changed.
   - "measured values in the card are not the benchmark's": the observed gases were altered.
   - "... does not follow from the predictions": a number in the card was changed after it was made, or the card was edited by hand.
   - "baseline predictions are not the training-fold means" or "bootstrap groups are not the official ones" (newer than 1.0.0): the yardstick or the interval was altered.
4. If accepted, report the card's split, mean skill with interval and studies beating the mean, read from the file: `python -c "import gasbench as gb; c = gb.ScoreCard.load('<card.json>'); print(c)"`.
5. Version caveat: GasBench 1.0.0 checks the per-gas skills but not the headline mean skill or its interval. When the installed version is 1.0.0, also recompute the mean skill from the per-gas skills and compare it with the card's `summary["mean_skill_vs_mean"]`; report any difference.
