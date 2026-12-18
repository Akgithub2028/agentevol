# Proposed ablation: does CMP add value beyond compute-matched prompt optimization?

## Research question and scope

The reported small-scale live experiments found an improvement in one run from a
severely restricted agent. The larger 50-task follow-up showed no significant gains in
the two completed comparisons. Observed scaffold edits increased step limits and revised
prompts. This proposed ablation asks whether clade-guided tree search contributes an
additional benefit under matched compute and model conditions.

The study is an experimental design for the local implementation. Results for the full
comparison are pending. It will evaluate the selection strategies on a shared, disjoint
held-out task set.

## Arms (identical budget; differ ONLY in how self-improvements are selected)

| Arm | Self-improve selection | Isolates |
|---|---|---|
| **A. HGM (CMP)** | tree search, expand by *clade* Thompson sampling (`use_cmp=True`) | Local HGM-inspired search |
| **B. Greedy / DGM** | tree search, expand by *own-mean* Thompson sampling (`use_cmp=False`) | **CMP vs own-fitness** credit |
| **C. Flat best-of-N** | no tree: N independent depth-1 self-improvements of the base; keep the best on the search set | **search/lineage vs "sample N edits and pick best"** |
| **D. Base (no improvement)** | none | the floor everyone must beat |

Arm C provides a compute-matched comparison with independent scaffold edits. The
A-vs-C comparison tests the value of tree search, while A-vs-B tests the contribution of
clade-based credit. Similar observed scores would leave any advantage unestablished under
the tested conditions.

## Compute matching (the crux — without this the comparison is meaningless)

Every arm gets the **same** total self-improve steps `S`, the same in-search eval calls
`E`, and the same `K` seeds. The **meta (self-improve) model is held constant** across all
arms — only the *selection* differs. Arm C spends its `S` edits all at depth 1 and uses `E`
evals to rank them; A and B spend `S`/`E` via the search loop. Log actual LLM-call and
token counts per arm and assert they match within ~10%.

## Evaluation (fix the mistakes we already made)

- **Held-out + matched**: all arms' best agents *and* the base scored on the **same**
  disjoint instance set. (We learned this the hard way.)
- **Sample size**: target n ≥ 50 held-out instances. Earlier gains at n=20 were unconfirmed
  at n=50. Statistical power depends on effect size and paired disagreement rates.
- **Multi-seed**: K ≥ 3 (ideally 5) search seeds; report per-seed and pooled.
- **Stats**: per-arm pass@1 + Wilson CI; exact McNemar for A-vs-base, A-vs-C, A-vs-B.

## Proposed interpretation rules

- A significantly exceeds the base and C: evidence in favor of tree search in this setting.
- A and C have similar observed scores: the advantage of tree search remains unestablished.
- A and B have similar observed scores: the advantage of CMP remains unestablished.
- No arm significantly exceeds the base: the study provides insufficient evidence of a
  generalizing improvement in this setting.

Report effect sizes, confidence intervals, paired comparisons, and seed-level results.
Establishing equivalence would require a separate equivalence analysis.

## Use a weaker (mini) model — yes, and it makes the test *better*

Switching the **solver** from gpt-5.4 to a mid-tier mini (e.g. `gpt-5-mini`) is not just a
cost cut; it removes confounds:

1. **It dissolves the "we crippled it then un-crippled it" critique.** Run the mini with its
   *real, un-handicapped* config (full step_limit, normal prompt). If it sits at a genuine
   mid pass-rate (~15–35% on the hard repos), self-improvement has honest headroom that
   *isn't* just "give yourself more steps back."
2. **It tests a different starting point.** The GPT-5.4 follow-up found no significant
   improvement at n=50. Testing an unrestricted smaller model can help assess whether
   the findings depend on the starting agent and model.
3. **It makes the full matrix affordable.** ~10–30× cheaper per solve, so 4 arms × ~5 seeds
   × (search + 50 held-out matched evals) lands around **$10–25** instead of $100+.
4. **It separates model strength from method.** "HGM helps a weak model but not a strong
   one" would itself be a clean, publishable finding.

Keep the **meta/self-improve model capable** (e.g. gpt-5.4 or gpt-5-mini) and *constant
across arms* — give HGM its best shot at writing good edits; the controls get the same
advantage, so it stays fair.

### Step 0 (cheap, do first)

Baseline the chosen mini's **un-handicapped** pass@1 on the hard-repo held-out set. Proceed
only if it's mid-range (not ~0 → back to the rescue regime; not ~0.5 → near-ceiling like
gpt-5.4). If it floors/ceilings, pick a different mini or instance mix before spending on
the full matrix.

## Rough budget / time

`gpt-5-mini` solver, K=5 seeds, n=50 held-out, S≈15, E≈30: ~$10–25, a few hours
(parallelized). The expensive piece is the matched eval ((1 base + 3 arms) × 50 × 5 seeds),
which is embarrassingly parallel.

## Follow-up arm E: population-memory editor (run only after A–D report)

A–D share one blind spot we should name: the **self-improvement step is myopic**. The
meta-agent that edits a variant sees only its *parent's* files (a forked copy) plus a
weakness string — never the other variants, their edits, or their scores. Population
information reaches A/B *only* through the selection policy (CMP / Thompson sampling),
never into the edit itself. HGM is thus a genetic algorithm: **blind variation +
population-aware selection**; it does no explicit credit assignment *over edits* ("adding a
reproduce-step helped across lineages; raising temperature hurt"), so a child can
re-discover a cousin's dead end and can't stack a cousin's win onto its parent's.

**Arm E — best-of-N with a population-memory editor.** Maintain a shared running log of
every variant tried: a short summary of *what its edit changed* plus its val score. On each
`improve()` call, inject the top-k entries into the meta-agent's prompt: "here is what's
been tried and how it scored — propose a new edit that builds on what worked and avoids
what failed." Same compute budget (S edits, V evals) and same meta model as A–D.

What E isolates: **does information flowing into the *editor* matter more than search
structure?** Decision rules (on top of A–D):
- **E > A and E > C** → the lever is *editor memory* (explicit cross-population learning),
  not the tree/CMP. The biggest win is telling the mutator what's been tried.
- **E ≈ A** → at this scale, feeding the editor population history adds nothing over
  CMP-guided selection.

**Why it's a separate, later arm, not part of the core ablation:** E adds a *second* source
of population-learning (in-context memory) on top of selection, which would confound the
clean "is it CMP or just sampling?" question that A-vs-C answers. It's also arguably a
*different algorithm* — "HGM + population memory", not the paper's HGM. So run A–D first;
only if the baseline method is interesting (or interestingly null) is E worth the spend.
Sketch: a thread-safe `dict[variant_id -> (edit_summary, val_score)]`, top-k by score
injected into `MiniSelfImprover`'s diagnose/prompt; compute-matched to C.

## Relationship to the paper

This ablation would test the local small-scale stack of mini-swe-agent, a smaller solver,
and limited search budgets. Results would apply to that experimental setting. Direct
replication of the published HGM experiments requires the paper's models, benchmarks,
baselines, search budgets and transfer evaluations, as discussed in [RESULTS.md](../RESULTS.md).
