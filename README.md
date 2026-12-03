# GasBench plugin

Helps Claude work with [GasBench](https://github.com/joeampon/gasbench), the benchmark for predicting syngas composition on gasification studies a model has not seen.

## Skills

- **gasbench-guide**: answers questions about GasBench, its 336 runs from 25 studies, its splits, scores and reporting rules, and catches common setup mistakes.
- **gasbench-evaluate**: tests a model by holding out whole studies, reports skill with its interval, studies beating the mean and a paired comparison with a GasBench baseline, and saves a score card.
- **gasbench-check-card**: checks a saved score card and explains any problem in plain words.
- **gasbench-check-range**: says which inputs of new runs lie outside the 336 training runs before a prediction is trusted.

## Install

In Claude Code, type this inside a session:

```
/plugin install gasbench --marketplace joeampon/gasbench-claude-plugin
```

Or run these two commands in a terminal:

```
claude plugin marketplace add joeampon/gasbench-claude-plugin
claude plugin install gasbench@gasbench-joeampon
```

To get a newer version later: `claude plugin update gasbench@gasbench-joeampon`.

## Requirements

Python 3.10 or newer with GasBench installed (`pip install gasbench`). The skills run the user's own Python; no account or server is needed.

## Licence

MIT.
