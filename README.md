# Misinformation Dynamics: A Two-Variable Model

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/darcy0408/misinformation-dynamics-model/blob/main/misinformation_two_variable.ipynb)

A discrete-time, two-variable Python model of how a false rumor ("the air is dangerous today") spreads through a population in Portland — exploring when belief settles, when it oscillates, and what it takes to reverse it with debunking.

Built for the PSU REU "Computational Modeling Serving Portland" (Mini-Project 1, dynamical systems — joint work with Yvonna).

## The model

Each day the population splits into three groups:

- **pb** — fraction who believe the rumor
- **pn** — fraction who don't
- **pu = 1 − pb − pn** — undecided

Two conversion rates move people between camps: **pnb** (non-believer → believer: the rumor spreading) and **pbn** (believer → non-believer: correction/debunking). A **majority rule** pulls undecided people toward whichever group is currently larger, with strength **s**.

## Questions and findings

1. **Does it converge?** With moderate rates, yes — and the long-run believer level is set by the rates alone: **pb\* = pnb / (pnb + pbn)**. The simulation matches the closed-form prediction.
2. **Can it oscillate?** Yes. At very high conversion rates each day overshoots, and opinion swings back and forth instead of settling.
3. **Do initial conditions matter?** Only when correction is weak. With conversion active, every starting point converges to the same rate-determined level — the starting majority changes the *path*, not the *outcome*. With majority rule alone, whoever starts ahead wins.
4. **What counters the spread?** Raise the debunk rate or make the rumor less convincing. In the campaign scenario, debunking starting on day 18 drops believers from ~87% to ~47%.

## Run it

Open the notebook in Colab (badge above) or run locally — the only dependency is `matplotlib`. The final cell invites parameter play: change `pbn`, `pnb`, `s`, and the starting fractions and re-run.

*AI acknowledgment: model and code developed with help from Claude (Anthropic).*
