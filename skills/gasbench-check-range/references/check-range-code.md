# Range check code

Save the code below as `check_gasbench_range.py` in the user's folder and run it with the user's Python, passing the CSV of inputs as the only argument.

It uses `gasbench.check_range` when the installed GasBench has it, and the same rule otherwise: a numeric input is outside when it is below the lowest or above the highest value in the 336 core runs; a category level is outside when the core runs never have it. Blank inputs are listed as missing, and a blank catalyst means no catalyst.

```python
import sys

import pandas as pd

import gasbench as gb
from gasbench.data import ALLOWED_FEATURES, CATEGORICAL_FEATURES


def manual_check(X, core):
    numeric = [c for c in ALLOWED_FEATURES if c not in CATEGORICAL_FEATURES and c in X.columns]
    categorical = [c for c in CATEGORICAL_FEATURES if c in X.columns]
    low = core[numeric].apply(pd.to_numeric, errors="coerce").min()
    high = core[numeric].apply(pd.to_numeric, errors="coerce").max()
    levels = {c: set(core[c].dropna().astype(str)) for c in categorical}
    rows = []
    for _, row in X.iterrows():
        outside, missing = [], []
        for c in numeric:
            v = pd.to_numeric(pd.Series([row[c]]), errors="coerce").iloc[0]
            if pd.isna(v):
                missing.append(c)
            elif v < low[c]:
                outside.append(f"{c} {v:.4g} < lowest {low[c]:.4g}")
            elif v > high[c]:
                outside.append(f"{c} {v:.4g} > highest {high[c]:.4g}")
        for c in categorical:
            v = row[c]
            if pd.isna(v):
                if c != "catalyst":
                    missing.append(c)
            elif str(v) not in levels[c]:
                outside.append(f"{c} {v!r} not in the training runs")
        rows.append({"inside": not outside, "n_outside": len(outside),
                     "outside": "; ".join(outside), "missing": ", ".join(missing)})
    return pd.DataFrame(rows, index=X.index)


def main():
    if len(sys.argv) != 2:
        sys.exit("usage: python check_range.py inputs.csv")
    X = pd.read_csv(sys.argv[1])
    unknown = [c for c in X.columns if c not in ALLOWED_FEATURES]
    if not any(c in ALLOWED_FEATURES for c in X.columns):
        sys.exit("None of the columns are GasBench inputs: " + ", ".join(ALLOWED_FEATURES))
    if hasattr(gb, "silence_core_count_message"):
        gb.silence_core_count_message()
    if hasattr(gb, "check_range"):
        report = gb.check_range(X, warn=False)
        how = "gasbench.check_range"
    else:
        report = manual_check(X, gb.load("core").X)
        how = f"the same rule as gasbench.check_range (GasBench {getattr(gb, '__version__', '?')} does not have it)"
    print(f"Checked with {how}.")
    if unknown:
        print("Columns ignored (not GasBench inputs): " + ", ".join(unknown))
    inside = int(report["inside"].sum())
    print(f"{inside} of {len(report)} rows lie inside the range of the 336 core runs.")
    for index, row in report.iterrows():
        status = "inside" if row["inside"] else "OUTSIDE: " + row["outside"]
        extra = f" | missing: {row['missing']}" if row["missing"] else ""
        print(f"row {index}: {status}{extra}")


if __name__ == "__main__":
    main()
```
