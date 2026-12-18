# Small-scale Huxley-Gödel Machine experiments

This document reports exploratory experiments for an independent implementation of selected
mechanisms from the Huxley-Gödel Machine paper ([arXiv:2510.21614](https://arxiv.org/abs/2510.21614)).
The live experiments use a different agent scaffold, LLM, task selection and substantially
smaller search budgets than the published experiments. Reported total live LLM spend is
approximately $46.2. The original run JSON files and evolved variants are absent from this
checkout, so the tables below summarize the recorded results.

## Reported implementation and experiment outcomes

| Layer | What | Reported outcome | Cost |
|---|---|---|---|
| Algorithm | CMP (clade-pooled evals) + Beta-Bernoulli Thompson Sampling + expand/measure loop | 9 unit tests + 40-seed simulation | $0 |
| Synthetic comparison | CMP-guided search vs own-fitness (greedy/DGM-style) search under equal eval budget | +0.055 mean hidden skill, peaks at intermediate variance | $0 |
| Self-modification | Agent edits its own files (prompts/config/code supported) | Unit and live demonstrations | $0 + $0.034 |
| Evaluation | Run variant in instance Docker, submit patch, score using official SWE-bench harness | Gold patch resolved | $0 |
| Live solve | Base agent evaluated on a real Lite instance | astropy-12907 resolved | $0.049 |
| **Baseline** | Handicapped base agent pass@1 on 30 fixed Lite instances | **17/30 = 0.567** | $2.35 |
| **Live HGM loop** | Budget-capped search with live self-modification and evaluation | Children scored 0 on their single evaluations | $0.385 |
| **Harder loop** | step_limit=5 base on selected hard repos | In-search pass rates 0.20 to 0.75 on different instance subsets | $4.82 |
| **Significance** | Matched held-out eval, 3 search seeds, McNemar test | 1/3 seeds significant (p=0.016) | $7.44 |
| **Goldilocks** | step_limit=8 (traction vs headroom trade-off) | All 3 seeds expand; gains nonsignificant at n=20 | $11.7 |
| **Larger held-out check (n=50)** | step_limit=8, 50 held-out instances | No significant gains in two completed comparisons | $19.4 |

## Relationship to the published experiments

| Experiment | Paper (reported) | This project |
|---|---|---|
| SWE-bench Verified-60 | 40.0% to 56.7%, 800 task evaluations | Unreplicated |
| Polyglot | 20.3% to 30.5%, 800 task evaluations | Unreplicated |
| Full SWE-bench Verified | 53.2% to 61.4%, 8,000 task evaluations | Unreplicated |
| Transfer to full SWE-bench Lite with GPT-5-mini | 44.0% to 49.0% | Unreplicated; selected Lite subsets used |
| Transfer to SWE-bench Lite with GPT-5 | 57.0% | Unreplicated |

The paper also compares against DGM and SICA, reports CMP-estimation correlations, and measures
allocated CPU-hours. Those experiments remain outside this project's completed evaluation
scope. The 56.7% baseline recorded here comes from 17 of 30 Lite tasks using GPT-5.4. The
paper's 56.7% is the final HGM score on SWE-bench Verified-60 under its own protocol.
The local simulation and live trials use distinct experimental setups.

Paper source: [Sections 4.1–4.3, Tables 1–4](https://arxiv.org/html/2510.21614v3#S4).

## Baseline: handicapped base agent on 30 fixed Lite instances

The baseline for the initial live configuration. Fixed seeded sample (seed=42), the exact
handicapped base config the loop starts from (`hgm.real_backend.handicapped_config`:
terse system prompt + `step_limit=12`), gpt-5.4, no self-improvement, 6 parallel workers.
The original run wrote data to `output_hgm/baseline/baseline.json`.

**pass@1 = 17/30 = 0.567,  95% Wilson CI [0.392, 0.726],  spent $2.35.**

Per-repo (resolved/total): django 11/14 · sympy 2/4 · matplotlib 1/3 · sphinx 0/2 ·
pytest 0/2 · scikit-learn 1/1 · astropy 1/1.

**Baseline observation.** Even with a one-line prompt and 12 steps, GPT-5.4 resolved
~57% of the 30 sampled Lite tasks. Scores varied by repository. This motivated the
subsequent exploratory trials:
- The maximum possible gain is approximately 43 percentage points. The baseline estimate
  has a wide confidence interval at n=30. Matched evaluations on a larger task set would
  allow a more precise comparison.
- To make improvement easier to *see*, handicap harder (lower `step_limit`, or a weaker
  model) and/or weight the sample toward the repos the base agent fails (sphinx/pytest/
  matplotlib), where there is real room to climb.

## The live handicapped loop

Setup: base agent deliberately weakened (terse system prompt, `step_limit=12`) so
self-improvement has headroom; gpt-5.4; 3 SWE-bench Lite instances; `max_task_evals=6`;
hard caps ($8 global / $1 per solve). The unchanged `HGMSearch` chose every expand/measure.

**Tree built** (initial + 3 self-improved children):

| node | commit | parent | evals | pass rate |
|---|---|---|---|---|
| 0 | initial | – | 3 | **0.33** (resolved astropy-12907; failed -14182, -14365) |
| 1 | v1 | initial | 1 | 0.00 (tested only on -14365) |
| 2 | v2 | initial | 1 | 0.00 (tested only on -14365) |
| 3 | v3 | initial | 1 | 0.00 (tested only on -14365) |

best-by-mean = **initial (0.33)**. The children did **not** beat the baseline on pass rate.
(That 0.33 is a 3-instance estimate from this loop; the proper 30-instance baseline above
is **0.567**, illustrating how estimates vary across small task subsets.)

### Observed self-modifications

Each child independently rewrote the handicapped agent configuration:

| | step_limit | system prompt | instance prompt |
|---|---|---|---|
| initial | 12 | 67 chars (terse handicap) | 4500 chars |
| v1 | **24** | 263 chars | 2405 |
| v2 | **24** | 359 chars | 2236 |
| v3 | **24** | 729 chars | 2338 |

All three **doubled the step budget (12→24)** and **expanded the system prompt**.
The edits relaxed the imposed step restriction and emphasized reproducing bugs before
fixing them and submitting nonempty patches. These changes demonstrate the implemented
self-modification workflow. Their impact on performance remains uncertain.

## Limitations of the six-evaluation loop

1. **Small sample.** With `max_task_evals=6`, each child was measured once, leaving very
   little evidence for estimating pass rates or pooled descendant outcomes. The paper
   uses substantially larger evaluation budgets.
2. **Measurement allocation.** The budget went to *breadth* (3 expansions) over *depth*;
   all three children were evaluated on the same instance (-14365), with no successful
   resolutions in these runs.
3. **Sparse observations.** The synthetic simulation suggests that the effectiveness of
   the search can depend on the underlying skill landscape. The six-evaluation live trial
   provides limited evidence about that relationship.

## The harder loop — exploratory in-search performance

Motivated by the two findings above (handicap too mild; loop too small), we ran a second
loop tuned to surface improvement: **harder base** (`step_limit=5`, near the floor) on
**12 failing-repo instances** (sphinx/pytest/matplotlib/sympy), `max_task_evals=50`.
gpt-5.4, sandboxed self-improve, $12 cap. Took ~1.8h and **$4.82**.

**Tree built** (12 variants):

| node | commit | parent | evals | pass rate |
|---|---|---|---|---|
| 0 | initial | – | 5 | 0.20 |
| 2 | v2 | initial | 7 | 0.43 |
| 3 | v3 | initial | 10 | 0.60 |
| 7 | v7 | v2 | 5 | 0.40 |
| **8** | **v8** | **v2** | 4 | **0.75** |
| … | (v1,v4 dead 0.00; v5,v6,v9–v11 mid) | | | |

**Observed in-search pass rates ranged from 0.20 for the initial agent to 0.75 for v8.**
The 55-percentage-point difference compares small, different task subsets. Other
nonzero-scoring variants recorded 0.40–0.60. A matched evaluation is required to estimate
performance improvement on a common set of tasks.

**The self-improvement trajectory is interpretable** — each generation un-handicapped
itself further:

| variant | step_limit | system prompt |
|---|---|---|
| initial | 5 | 67 chars (floor) |
| v2 / v3 (gen 1) | 12 | ~1000–1150 chars |
| v7 / v8 (gen 2) | 20 | ~1400–1450 chars |

The agent repeatedly raised its **own** step budget (5→12→20) and enriched its prompt
across generations (no `agent.py` code edits — prompt/limits were the effective lever).

**Lineage observation.** Variant v2 scored 0.43 and was the parent of v8, which scored
0.75. This illustrates the motivation for clade-based selection. Establishing that CMP
caused the gain would require a live comparison against another selection policy.

**Limitations.** Samples are small (v8 n=4). Wilson intervals for v8 [0.30, 0.95] and
the initial agent [0.04, 0.62] overlap. Differences in task difficulty, selection of the
best observed variant, and small samples can all influence the reported scores.

## Significance test — matched, held-out, 3 seeds

To remove the hard loop's two weaknesses (unmatched subsets, single seed), we ran a
controlled test. Of 133 hard-repo Lite instances: **20 held out** for evaluation, **113**
as a disjoint search pool. Three independent HGM searches (seeds 0/1/2, base `step_limit=5`)
each on 8 pool instances; then **base + each run's best variant evaluated on the same 20
held-out instances**, with an exact two-sided McNemar paired test. $7.44, ~29 min.

| agent | held-out pass@1 | 95% CI | McNemar vs base |
|---|---|---|---|
| base (step_limit=5) | 0/20 = 0.00 | [0.00, 0.16] | – |
| seed0 best | 1/20 = 0.05 | [0.01, 0.24] | p=1.00 n.s. (search didn't expand) |
| seed2 best | 1/20 = 0.05 | [0.01, 0.24] | p=1.00 n.s. (search didn't expand) |
| **seed1 best** | **7/20 = 0.35** | [0.18, 0.57] | **p=0.016 — SIGNIFICANT** |

**One of three seeds showed a significant paired improvement.** Seed 1 solved seven
held-out tasks that the base failed, with zero base-only successes. The exact two-sided
McNemar p-value was 0.016 before adjustment for multiple comparisons. The result applies
to this specific weakened agent and selected task set.

Seeds 0 and 2 generated no new variants because the base solved 0 of their 8 search tasks.
The implemented expansion rule requires `mean_utility > 0`. Seed 1 obtained an early
success and could expand. This seed dependence motivated a follow-up with `step_limit=8`.

### Goldilocks follow-up: step_limit=8 (same matched/3-seed/McNemar design, $11.7)

The step_limit=5 test left two seeds with no traction (base solved 0/8 → never expanded).
The follow-up tested whether a slightly less restricted base (`step_limit=8`) would
permit expansion in more seeds. All three seeds expanded and the paired comparisons
were nonsignificant.

| agent | held-out pass@1 | McNemar vs base (improved-only / base-only) | p |
|---|---|---|---|
| base (step_limit=8) | 5/20 = 0.25 | – | – |
| seed0 best | 7/20 = 0.35 | 2 / 0 (clean, no regressions) | 0.50 n.s. |
| seed1 best | 8/20 = 0.40 | 3 / 0 (clean, no regressions) | 0.25 n.s. |
| seed2 best | 5/20 = 0.25 | 3 / 3 (lateral) | 1.00 n.s. |

- All three searches expanded at `step_limit=8`, compared with one of three at
  `step_limit=5`.
- Two discovered agents gained 2 and 3 tasks respectively with zero base-only successes.
  The third had equal numbers of wins and losses. Each paired test was nonsignificant.
- These observations motivated a larger held-out evaluation. With 20 tasks, the estimates
  have substantial uncertainty and the observed gains may reflect sampling variability.

| base | base pass@1 | seeds with traction | best observed gain | significant? |
|---|---|---|---|---|
| step_limit=5 | 0.00 | 1 / 3 | +0.35 | yes (p=0.016 for seed 1) |
| step_limit=8 | 0.25 | 3 / 3 | +0.15 | no |

The trials suggest that the initial agent's success rate affects expansion in this
implementation. The relationship between initial performance and generalizable gains
requires further controlled experiments.

### Larger held-out check: step_limit=8 at n=50 ($19.4)

To obtain more precise estimates, we evaluated **50 held-out instances**
(of 133 hard; 83 in the disjoint search pool).

| agent | held-out pass@1 | McNemar vs base (improved-only / base-only) | p |
|---|---|---|---|
| base (step_limit=8) | 13/50 = 0.26 | – | – |
| seed1 best | 13/50 = 0.26 | 7 / 7 (lateral) | 1.00 n.s. |
| seed2 best | 11/50 = 0.22 | 6 / 8 (slightly worse) | 0.79 n.s. |
| seed0 best | — | harness subprocess timed out mid-eval; dropped | — |

The larger evaluation recorded an equal score for seed 1 and a lower score for seed 2.
Neither completed paired comparison showed a statistically significant improvement. The
third evaluation was incomplete after a timeout. The apparent gains at n=20 were therefore
unconfirmed in the larger follow-up. These results leave open the possibility of smaller
effects, and the experiment does not establish why the gains varied.

## Requirements for a direct comparison with the paper

A direct replication would use the published initial agents, backbone models, benchmark
splits, 800- and 8,000-evaluation search budgets, and baseline policies. It would also
record CMP-estimation correlations, allocated CPU-hours, transfer performance and raw
evaluation outputs. For this project's own experimental setting, the proposed
[compute-matched ablation](docs/ABLATION.md) would help isolate the contribution of CMP
and tree search from the effect of generating and evaluating scaffold edits.

## Conclusion

The reported experiments demonstrate an implementation of selected HGM mechanisms and
its application to synthetic tasks and small SWE-bench Lite subsets. CMP showed a positive
mean advantage over an own-fitness baseline in simulation. In live experiments, the
self-modifying agents revised prompts and step limits, and one weakened-agent run showed
statistically significant improvement on 20 held-out tasks. The larger 50-task experiment
found no significant gains in the two completed comparisons.

The evidence supports an exploratory, reduced-scale reimplementation. The paper's
benchmark scores, live comparisons against DGM and SICA, and transfer results remain
unreplicated. The effect of CMP on real coding tasks remains an open experimental question.
