<p align="center"><img src="assets/banner.svg" alt="Kelly Survival" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/tests-325-22c55e">
  <img src="https://img.shields.io/badge/chaos%20bots-35-f97316">
  <img src="https://img.shields.io/badge/sandbox-Docker-2496ED?logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/types-mypy%20strict-2a6db2">
  <img src="https://img.shields.io/badge/lint-ruff-d7ff64">
  <img src="https://img.shields.io/badge/source-private-lightgrey">
</p>

> **Showcase repository.** The source code is private because it powers a live competition at
> [quantcompetitions.com](https://quantcompetitions.com). This page explains what I built and how.
> Happy to walk through the code in an interview.

---

## The game in 20 seconds

A bot starts with **$1,000** and plays **500 rounds** on a biased coin. Each round it chooses what
fraction of its bankroll to bet.

- 🎲 The win probability **p is hidden**. It drifts, and sometimes it jumps to a new regime.
- 📡 Each round comes with a **noisy signal**. Its reliability is hidden too.
- 📈 A **bookmaker posts odds** that follow p with a lag and a bias.
- 💰 A **second, better signal can be bought** before betting, at a price.
- ☠️ Fall below $10 and you are **ruined**.

Nobody plays by hand. Teams submit code and the platform scores it.

<p align="center"><img src="assets/bankrolls.png" alt="Every bot's bankroll on one practice path" width="95%"></p>
<p align="center"><sub>One practice path, log scale. The dashed line is the oracle that can see the hidden values. Dotted lines are regime changes. A fixed 10% bettor is ruined in round 311.</sub></p>

## How bots are scored

Every bot is compared to an **oracle**: full Kelly sizing with perfect knowledge of the hidden
process, played on the same path.

```
regret  =  ln(bot's final bankroll)  -  ln(oracle's final bankroll)
score   =  median regret over 1,000 secret paths
```

Log wealth makes the score match what Kelly maximises. The median over many paths means one lucky
path never decides a ranking.

## What I built

<p align="center"><img src="assets/architecture.svg" alt="Architecture" width="100%"></p>

| Part | What it does |
|---|---|
| **Pure engine** | Path generation, settlement, scoring and the oracle. No I/O, fully deterministic from a seed. Money is integer cents, so results reproduce byte for byte on any platform. |
| **Bot protocol** | Versioned JSON-lines over stdin/stdout, with every input checked at one validation boundary. Late, invalid or crashed answers get a penalty, never a crashed run. |
| **Sandbox** | Each submission runs as its own process in a Docker container, with no network and resource caps. |
| **Chaos suite** | 35 hostile bots: fork bombs, memory hogs, network access, stdout floods, garbage lines, hangs, wrong protocol versions, crashes at import. The host survives all of them. |
| **Seed security** | 128-bit secret master seeds. Practice and secret paths come from the same code, so practice is honest, but past outcomes cannot be used to predict future paths. |
| **Reference ladder** | A ladder of baseline bots in tiers plus a house boss. A calibration checks that every tier beats the one below with confidence intervals apart. |
| **Red teaming** | Independent teams built bots against the starter kit to try to beat the house. Their results set the difficulty of v2. |
| **LLM red teaming** | LLM-driven bots played as competitors, and the platform's LLM-facing parts were attacked with prompt injection and jailbreaks. See below. |
| **Replays + viewer** | Every path writes a full replay. A single-file HTML viewer plays them back. |
| **Starter kit** | What participants download: runner, local scorer, example bots and practice paths. A test checks it against a file allowlist so nothing secret ships. |

<p align="center"><img src="assets/viewer.png" alt="Replay viewer" width="95%"></p>
<p align="center"><sub>The replay viewer. On practice paths it can reveal the hidden p and signal reliability.</sub></p>

## LLM red teaming

Two angles, both run through the same sandbox and scoring as every other bot.

**LLMs as competitors.** Bots driven by large language models played the game and were scored
against the oracle like any submission. Kelly Survival is a clean test of risk reasoning: a model has
to estimate a hidden, drifting probability from noisy signals, decide whether the paid signal is worth
buying, and size bets without ruin. Regret against the oracle shows where models size well and where
they overbet, chase regime changes or ignore the bookmaker.

**Red-teaming the LLM features.** Anything on the platform that puts an LLM in the loop was tested
for prompt injection and jailbreaks that arrive through what participants control: submitted code,
comments, bot names and output strings. The goal: a submission must never be able to steer an LLM
into leaking seeds or engine parameters, changing a score or bypassing the rules. Every finding
became a regression case.

## Engineering rules I kept

1. **The engine is pure.** State in, action in, new state out.
2. **Bots never run in-process** in a scored run. Only through the protocol.
3. **All randomness is drawn before any bot acts**, so no bot can change the path it plays.
4. **Same seed + same bot = byte-identical replay.**
5. **Layers are enforced by a test.** The engine imports nothing else from the repo.
6. **Every decision has a written record** (`docs/decisions/`), and every calibration has a report.

## Numbers

| | |
|---|---|
| Python code | ~15,800 lines |
| Tests | 325, plus CI on Linux with the Docker sandbox |
| Paths per scored set | 1,000 |
| Rounds per path | 500 |
| v1 reproduction | byte for byte after the v2 rewrite |

## Tech

Python 3.12 · uv · NumPy · SciPy · Docker · pytest + Hypothesis · mypy (strict) · ruff · GitHub Actions · Playwright · vanilla JS viewer

## What is not here, on purpose

The engine parameters, the house boss, the oracle, the calibration reports, the red team bots and
the LLM attack prompts stay private. Publishing them would give an edge to anyone playing the game.

---

<p align="center">Built by <b>Jakub Waszczak</b> as part of my work at Sophron R&amp;D Quantitative Algorithms.<br>
Part of <a href="https://quantcompetitions.com">quantcompetitions.com</a>. See also <a href="https://github.com/QBKFD/QUANTCOMP_CHESS">Blind Chess Arena</a>.</p>
