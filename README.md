# GasBench plugin

Helps Claude work with [GasBench](https://github.com/joeampon/gasbench), the benchmark for predicting syngas composition on gasification studies a model has not seen.

## Skills

- **gasbench-guide**: answers questions about GasBench, its 336 runs from 25 studies, its splits, scores and reporting rules, and catches common setup mistakes.
- **gasbench-evaluate**: tests a model by holding out whole studies, reports skill with its interval, studies beating the mean and a paired comparison with a GasBench baseline, and saves a score card.
- **gasbench-check-card**: checks a saved score card and explains any problem in plain words.
- **gasbench-check-range**: says which inputs of new runs lie outside the 336 training runs before a prediction is trusted.

## Install

### Claude desktop app or claude.ai

1. Open **Customize**, then **Plugins**.
2. Click **Add**, then **Add marketplace**.
3. Type `joeampon/gasbench-claude-plugin` and confirm.
4. Find **GasBench** in the list and click **Add**.

The plugin is then saved to your account, so it also works in Cowork and in Claude Code signed in to the same account. To use it, ask about GasBench in a chat, or type `/` and pick a GasBench skill.

### Claude Code

Type this inside a session:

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

## What this plugin runs and sends

The plugin adds instructions for Claude and two small readable Python scripts (`skills/gasbench-check-range/scripts/check_range.py` and `skills/gasbench-evaluate/scripts/compare_cards.py`). When a skill is used, Claude runs Python with the user's own installed GasBench package, on the user's own data and score card files. If GasBench is not installed, Claude asks before running `python -m pip install gasbench`, which downloads the package from PyPI. The plugin sends no data anywhere, contacts no server of its own, stores nothing, and needs no account, key or password.

## Licence

MIT.
