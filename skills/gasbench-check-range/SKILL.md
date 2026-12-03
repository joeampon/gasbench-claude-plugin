---
name: gasbench-check-range
description: Checks whether new gasification runs (conditions and feedstock analysis) lie inside the range of GasBench's 336 training runs, and flags inputs and categories the training data never had, before a prediction is trusted. Use when the user asks whether a model trained on GasBench can predict their gasifier, feedstock or experiment, whether inputs are in range or out of distribution, or before predicting runs with unusual feeds such as plastic, waste or coal.
argument-hint: "[CSV of inputs, or the run conditions in words]"
---

# Check inputs against GasBench's training range

1. Get the inputs. If the user gives a paper or conditions in words, build a CSV with the GasBench input columns (listed in `../gasbench-guide/references/api.md`, relative to this skill's base directory). Convert the feed analysis to GasBench's bases first: C, H, N, S, O dry-ash-free (x_daf = 100·x_dry / (100 − ash_dry)); ash, volatile matter and fixed carbon dry (x_dry = 100·x_ar / (100 − moisture_ar)). Leave unknown values blank rather than guessing; a blank catalyst means none. Show the user the converted values before checking.
2. Read `references/check-range-code.md` (relative to this skill's base directory), save its code as `check_gasbench_range.py` in the user's folder, and run it with the user's Python on the inputs CSV. It uses `gasbench.check_range` when available and the same rule on GasBench 1.0.0.
3. Report per run: inside, or which inputs are outside and by how much, and which are missing (filled by the model with training medians).
4. Explain what it means: for runs outside the range, any GasBench-trained model is extrapolating; tree models such as random forests cannot predict beyond the training values at all. Inside the range does not guarantee accuracy; on held-out studies models score close to the training mean (skill −0.07 to +0.10).
5. Name the cause when it is clear, for example plastic-rich feeds have far more carbon and hydrogen and far less oxygen than any GasBench feed (highest carbon 65.25 %, lowest oxygen 20.74 % dry-ash-free).
