# Paired comparison code

Save the code below as `compare_gasbench_cards.py` in the user's folder and run it with the user's Python, passing two score card files made on the same split.

It prints each card's mean skill with its interval and the difference between the first and the second with its paired 95 % interval (studies resampled together). Under GasBench's reporting rule 6, one model is better only if this interval excludes zero.

```python
import sys

import gasbench as gb
from gasbench.uncertainty import card_arrays, skill_difference_interval


def main():
    if len(sys.argv) != 3:
        sys.exit("usage: python compare_cards.py card_a.json card_b.json")
    a, b = gb.ScoreCard.load(sys.argv[1]), gb.ScoreCard.load(sys.argv[2])
    if a.split != b.split:
        sys.exit(f"The cards use different splits ({a.split} and {b.split}); compare cards of one split only.")
    for card in (a, b):
        low, high = card.summary["mean_skill_vs_mean_ci95"]
        print(f"{card.name}: mean skill {card.summary['mean_skill_vs_mean']:+.3f} "
              f"(95 % interval {low:+.3f} to {high:+.3f}), split {card.split}")
    d = skill_difference_interval(card_arrays(a), card_arrays(b))
    low, high = d["interval"]
    print(f"difference {a.name} - {b.name}: {d['difference']:+.3f} (paired 95 % interval {low:+.3f} to {high:+.3f})")
    if low > 0:
        print(f"Verdict: {a.name} is better than {b.name} on this split.")
    elif high < 0:
        print(f"Verdict: {b.name} is better than {a.name} on this split.")
    else:
        print("Verdict: the interval includes zero, so the two cannot be told apart on this split.")


if __name__ == "__main__":
    main()
```
