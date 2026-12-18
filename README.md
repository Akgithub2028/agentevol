# Agent Evolution — a small-scale Huxley-Gödel Machine reimplementation

Agent Evolution is an independent Python reimplementation of selected mechanisms from the **Huxley-Gödel
Machine** ([arXiv:2510.21614](https://arxiv.org/abs/2510.21614)). It explores a tree of
self-modifying coding agents using clade-based metaproductivity (CMP), Thompson sampling,
and separate expansion and evaluation steps.

The project combines a synthetic simulator with budget-limited live experiments using
[mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) and the official
[SWE-bench](https://github.com/SWE-bench/SWE-bench) evaluation harness in Docker.
The experiments focus on implementing the search mechanism and exploring its behavior
at small scale. Reported total live LLM spend is approximately $46.2.

## Reported experimental results

- **Synthetic simulation.** CMP-guided search achieved a mean hidden-skill advantage of
  0.055 over an own-fitness (greedy/DGM-style) search baseline across 40 seeds with equal
  evaluation budgets. The advantage peaked at intermediate lineage-productivity variance.
- **Live evaluation of a deliberately weakened agent.** One of three search seeds yielded
  an agent that solved 7 of 20 held-out SWE-bench Lite tasks, up from 0 of 20 for the base
  (paired McNemar p=0.016). The other two searches generated no new variants.
- **Larger held-out evaluation.** With a less restricted base agent, the follow-up on 50
  tasks recorded 26% for the base, 26% for one discovered agent and 22% for another. A third
  evaluation timed out. No statistically significant improvement was observed.
- **Self-modification behavior.** Observed edits included increasing the agent's step
  budget (5 to 12 to 20) and revising prompts. The live experiments have yet to establish
  an advantage attributable specifically to CMP over compute-matched alternatives.

See [RESULTS.md](RESULTS.md) for the experiment details, limitations, and comparison with
published results. The original run artifacts are absent from this checkout.

Read the [Agent Evolution research manuscript](paper/agent-evolution.pdf) and explore the
[LaTeX source and synthetic analysis](paper/).

## How it works

```
        ┌──────────────────────────────────────────────┐
        │ HGMSearch (HGM-inspired search loop)         │
        │  tree of agent variants; each step either:     │
        │   EXPAND  pick a node by CMP (clade) Thompson  │
        │           sampling → self-improve it           │
        │   MEASURE pick a node by its own outcomes →    │
        │           evaluate it on one more task         │
        └───────────────┬───────────────┬───────────────┘
            Evaluator ───┘               └─── SelfImprover     ← pluggable protocols
        ┌───────────────────────┐   ┌──────────────────────────┐
        │ Simulated ($0)         │   │ Real (Architecture D)    │
        │ hidden-skill landscape │   │ mini-swe-agent + gpt-5.4 │
        └───────────────────────┘   │ SWE-bench scoring (Docker)│
                                     └──────────────────────────┘
```

The core search implementation — `tree.py` (CMP), `bandit.py` (Thompson sampling),
and `search.py` (expand/measure loop) — is shared by the simulated and live backends.
An agent variant is a directory snapshot of the agent's own files
(`agent.py` + `config.yaml`); self-improvement runs a meta-agent that edits those files in
a sandboxed container.

## Quickstart ($0, no API key, no Docker)

```bash
uv sync                                   # numpy + pytest + mini-swe-agent
uv run pytest -q                          # 21 tests
uv run python experiments/run_simulated.py    # CMP vs greedy, 40 seeds
uv run python experiments/sweep_drift.py      # the inverted-U
```

## Live experiments (cost money + need Docker)

Require Docker and an OpenAI key (`OPENAI_API_KEY`, or `OAI_KEY` in a gitignored `.env`).
Every run is bounded by a global `SpendGuard` plus a per-run `cost_limit`.

```bash
uv run python experiments/validate_scoring.py   # $0: gold patch -> resolved (Docker only)
uv run python experiments/baseline.py 30 42 6   # base agent pass@1 on 30 Lite instances
uv run python experiments/hard_loop.py 50 12     # small-scale HGM loop on hard repos
uv run python experiments/significance.py 8      # 3-seed matched held-out + McNemar
```

## Layout

```
src/hgm/
  tree.py         Node + CMP (clade-pooled descendant evals)
  bandit.py       Beta-Bernoulli Thompson Sampling
  search.py       expand/measure outer loop (use_cmp flag toggles HGM vs greedy)
  interfaces.py   Evaluator / SelfImprover protocols
  simulated.py    hidden-skill landscape ($0 backend)
  variant.py      file-based agent variants + dynamic agent-class loader
  mini_runner.py  run a variant on a task
  self_improve.py meta-agent that edits a variant's own files
  real_eval.py    SWE-bench scoring via the official harness in Docker
  real_backend.py litellm model + Docker env factories + the base config
  spend.py        hard global spend cap
experiments/      simulation + all live runs
tests/            21 tests ($0)
```

Design notes and the algorithm spec read from the reference implementation are in
[`findings.md`](findings.md); plan and status in `task_plan.md` / `progress.md`.

## Scope and relationship to the paper

The published experiments used SWE-bench Verified and Polyglot and evaluated transfer to
SWE-bench Lite, with search budgets of 800 or 8,000 task evaluations. This project uses
selected SWE-bench Lite tasks, mostly GPT-5.4, a different base agent, and search budgets of
6 to 50 evaluations in the reported live experiments.

The scope is a **small-scale reimplementation and exploratory experimental study**.
Direct benchmark comparisons require the paper's datasets, initial agents, backbone models,
search budgets, evaluation protocol, and baseline comparisons. The paper's headline scores,
runtime comparisons, and cross-model generalization tests remain unreplicated here. The
simulation gives evidence about the implemented search policy in its synthetic setting.
The live findings include an improvement in one weakened-agent run and null results in
larger held-out comparisons.

A compute-matched live comparison with greedy search and flat best-of-N is described in
[docs/ABLATION.md](docs/ABLATION.md).

## Credits

The paper: *Huxley-Gödel Machine* (Wang et al., 2025). Coding agent:
[mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent). Evaluation:
[SWE-bench](https://github.com/SWE-bench/SWE-bench). The search-loop structure is adapted in
spirit from the authors' reference code and [DGM](https://github.com/jennyzzt/dgm); this
implementation is clean-room (their code was used only as a spec and is not included here).
