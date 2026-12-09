# Neural Spectral Capacity with Cumulative Capacity Discounting

CS5491 Artificial Intelligence — Final Report
Group G045: Congyang Feng · Langqi Zhong · Zijian Yang

> Source: development numbers are quoted from `docs/role_b_development.md`
> (role B) and `docs/report_pack.md` (role A); final-split numbers are quoted
> from `results/final_results.json`, `results/final_ranking.json`,
> `results/final_selection_1000.json` and `docs/final_selection_failures.md`
> (role B's post-freeze export).

## 1. Motivation and problem

Neural Spectral Capacity (NSC) estimates a network's capacity from its
specification alone by summing Marchenko–Pastur matrix capacities, and is
blind to computation-graph structure: permuting FFN widths across layers
leaves NSC unchanged, although a later FFN block reads a residual stream that
earlier blocks have already populated. We hypothesize that capacity that
accumulates before layer *l* dilutes the marginal value of that layer's FFN,
so we discount each FFN term by the architecture's own preceding-capacity
share and ask two independent questions — does the change distinguish graphs,
and does it improve ranking or fixed-budget selection of trained
architectures? Sensitivity is not predictive validity, and a careful negative
result is a valid outcome.

## 2. Method

We keep the starter's NSC conventions (per-head Q/K/V, the attention output
projection, both FFN projections, init std 0.02, and the starter's
Marchenko–Pastur integral ψ) and discount each FFN term by the strict-prefix
share *c_l* = *C*<sub>&lt;l</sub> / *S*0:

```
A_l = 3·h_l·ψ(d, d//h_l) + ψ(d, d)      F_l = 2·ψ(d, f_l)
S0  = Σ_l (A_l + F_l)                   C_<l = Σ_{i<l} (A_i + F_i),  C_<1 = 0
c_l = C_<l / S0                         S(α) = Σ_l [ A_l + F_l / (1 + α·c_l) ]
```

| quantity | includes | excludes |
|---|---|---|
| `A_l` | `3·h_l·ψ(d, d//h_l)` + `ψ(d, d)` | bias, LayerNorm, dropout, softmax |
| `F_l` | `2·ψ(d, f_l)` (one block) | bias, activation |
| `C_<l` | layers `i < l` only; `C_<1 = 0` | current layer; embeddings; vocab head |
| `S0` | all layers `1..L` | embeddings, bias, norms, vocab head |
| `c_l` | `C_<l / S0` with the architecture's own `S0` | constants, panel means, clamps, epsilons |

Three structural facts hold, each machine-checked: the zero-strength ablation
is exact — *S*(0) equals the starter's `original_nsc` bit-for-bit on all 200
archived configurations with no special-case branch; the per-layer
decomposition matches the starter elementwise and bitwise; and the limit is
lim<sub>α→∞</sub> *S*(α) = ΣA + *F*<sub>1</sub> — not the attention-only sum —
because *c*<sub>1</sub> = 0, verified at α = 10¹² with worst relative error
2.36e-11 on all configurations. α and β are chosen on the development split
only, over the grid {0, 0.25, 0.5, 1, 2}, by the frozen rule (canonical
12-significant-digit scores, maximum average-rank Spearman ρ against negative
PPL, ties → smaller value); the matched position-only control M3 discounts by
the layer index *l*/*L* alone.

## 3. Controlled checks

The official toy pair (d = 128, FFN [256, 512] vs [512, 256]) has identical
NSC 121.820169804, identical projection parameters 327,680 and reference MACs
524,288 in both orders, while *S*(0.5) separates them — 116.244184 vs
113.889275 (Δ = +2.354910). The direction lemma (moving the larger FFN earlier
strictly raises *S*(α)) holds on every differing layer pair across all
archived structures — 9,845 pairs with 0 violations — reading no outcome
labels. A single-layer architecture is invariant for every α; all scores are
finite and positive; and *S*(α) decreases strictly in α.

**Figure 1** (*docs/figures/reorder_alpha_curve.svg*): the two *S*(α) curves of
the toy pair meet at the α = 0 tie and separate as α grows. Caption:
sensitivity to FFN order — not predictive validity.

## 4. Effect sizes

| diagnostic | value |
|---|---|
| *S*(2)/*S*0 (min / median / max) | 0.617 / 0.718 / 0.899 |
| Spearman(*S*(α), *S*0), α = 0.25 / 0.5 / 1 / 2 | 0.99945 / 0.99864 / 0.99760 / 0.99574 |
| Pearson(M2, M3), α = β = 0.25 / 0.5 / 1 / 2 | 0.99998 / 0.99995 / 0.99988 / 0.99974 |
| Pearson(*c_l*, (*l*+1)/*L*) (min / median); max_l \|*c_l* − (*l*+1)/*L*\| (median / max) | 0.98673 / 0.99865; 0.14122 / 0.60393 |
| dev configs with max_l \|*c_l* − (*l*+1)/*L*\| > 0.10; Pearson(*S*(2)/*S*0, n_layer) | 71 of 100; −0.469 |

The discount is a small perturbation of the NSC ordering: *S*0 spans two
orders of magnitude, so even the strongest grid value keeps the rank
correlation with *S*0 near one. Deeper models are discounted more, and M2
(accumulated capacity) is nearly collinear with M3 (layer index only), so the
attribution test has low power.

**Figure 2** (*docs/figures/m2_m3_scores.svg*): M2 vs M3 scores at the
reference strength α = β = 2, log–log with the y = x line, two-layer
configurations highlighted. Caption: the strength is a grid reference, not a
tuned value.

## 5. Normalization side effect

Because *c_l* divides by the architecture's own total, changing only the last
layer's FFN moves every earlier ratio (Δ*c_l* = *C*<sub>&lt;l</sub>·(1/*S*0′ −
1/*S*0)). On config_12_j5 (α = 1) the untouched earlier layers' factors move
by up to 6.775e-03 and their contributions by up to 3.734 (identity verified
per row, worst relative residual 1.37e-16, 0 violations); two shallower
configurations show zero earlier-layer displacement.

| config_12_j5 last-layer variant | max \|Δ factor\| | max \|Δ contribution\| |
|---|---|---|
| ×0.5 | 0.004576 | 2.521830 |
| ×1.25 | 0.001938 | 1.067986 |
| ×2 | 0.006775 | 3.733976 |

This is a structural side effect of normalizing by total capacity, reported
separately — not evidence for the mechanism.

## 6. Results

### 6.1 Parameter selection

On the development split, both grids maximize average-rank Spearman ρ against
negative PPL at the boundary values — α = 2 (M2, ρ = 0.972745) and β = 1
(M3, ρ = 0.971185) — with no tie-break triggered.

### 6.2 Ranking (development and final)

| Method | Dev ρ | Dev τ-b | Dev cτ-b | Final ρ | Final cτ-b |
|---|---|---|---|---|---|
| M1 Original NSC | 0.969745 | 0.861414 | 0.622222 | 0.965941 | 0.329730 |
| M2 Cumulative (α = 2) | 0.972745 | 0.871919 | 0.611111 | 0.970285 | 0.318919 |
| M3 Position (β = 1) | 0.971185 | 0.864242 | 0.611111 | 0.967417 | 0.329730 |
| M4 Positional example | 0.970069 | 0.865051 | 0.622222 | 0.968977 | 0.318919 |
| M5 Total parameters | 0.727873 | 0.575758 | 0.133333 | 0.741854 | 0.275676 |
| M6 Reference FLOPs | 0.967948 | 0.858471 | 0.622222 | 0.965101 | 0.329730 |
| Ablation (= M1) | 0.969745 | 0.861414 | 0.622222 | 0.965941 | 0.329730 |

M2 improves overall ρ over NSC on both splits (+0.003000 dev, +0.004344
final) but lowers the size-controlled τ-b on both (0.622222→0.611111 dev;
0.329730→0.318919 final) and matches the positional control M4 — a mixed
result, not a uniform improvement. M2 and M3 are nearly collinear (Section 4),
so the null M2-vs-M3 difference is uninformative about the mechanism.

### 6.3 Selection under parameter caps (mean regret, 1,000 trials)

| cap (M) | k | dev NSC | dev M2 | final NSC/M2/M3/M4/M6 | final M5 | final random |
|---|---|---|---|---|---|---|
| 10 | 1 | 1.9408 | 0.0000 | 0.0000 | 3.7219 | 12.1766 |
| 10 | 3 | 0.0000 | 0.0000 | 0.0000 | 3.7219 | 3.9713 |
| 20 | 1 | 3.1748 | 3.1748 | 1.1363 | 8.4421 | 15.3630 |
| 20 | 3 | 0.5650 | 0.5650 | 0.8499 | 1.4938 | 6.2924 |
| 30 | 1 | 1.8061 | 1.8061 | 1.6209 | 0.0000 | 15.5329 |
| 30 | 3 | 0.0846 | 0.0846 | 0.7717 | 0.0000 | 5.9301 |
| 50 | 1 | 0.0886 | 0.0886 | 1.3715 | 1.1297 | 15.3593 |
| 50 | 3 | 0.0886 | 0.0886 | 1.3291 | 1.1297 | 5.8445 |

The development-split gain at 10M/k = 1 (NSC 1.9408 → M2 0.0000) does not
generalize: on the final split M2, M3, M4 and M6 have regret identical to NSC
in all eight cells, so selection does not attribute the gain specifically to
cumulative capacity. Feasible pools are 24/65/83/96 (dev) and 25/57/79/96
(final). Figure 3 plots mean regret by cap, one line per method, panels k = 1
and k = 3.

### 6.4 Failure cases

| method, cap, k | chosen | optimum | gap |
|---|---|---|---|
| total params, 20M, k = 1 | config_4_j7 | config_8_j7 | 8.442 |
| total params, 10M, k = 1 | config_13_j3 | config_14_j1 | 3.722 |
| M2, 30M, k = 1 | config_13_j1 | config_13_j4 | 1.621 |

42 of 56 final scored entries miss the oracle; the pool optimum ranks as low
as #13 under total parameters. High global ranking correlation need not
identify the best feasible choice. Scoring one 100-config panel costs ≈ 0.20 s
for NSC/M2 and ≈ 0.003 s for the cached baselines (shared MP cache;
diagnostic, not a benchmark).

## 7. Limitations

The score uses `d_model` while `d_embed` differs in 141 of 200 configurations,
and the selection cap uses reported totals that include adaptive embeddings —
up to 57.85× the scored parameters — so budget scope and scoring scope differ
(the smallest cap's pool has no width-512 design). The archive has one outcome
per architecture, so the 1,000-trial variance measures selection and
tie-breaking randomness only, never training-seed uncertainty. M2 and M3 are
nearly collinear, so attribution has low power. Across both splits the method
yields a small overall Spearman ρ improvement over NSC but no size-controlled
or selection gain — a careful negative result.

## References

[1] C. Zhu, R. Zhao and Z. Lu. *Neural Spectral Capacity: Measuring and
Designing Architectures from Network Specification Alone.* arXiv:2609.23087,
2026.

[2] M. Javaheripi et al. *LiteTransformerSearch: Training-free Neural
Architecture Search for Efficient Language Models.* NeurIPS 2022.
arXiv:2203.02094.

[3] CS5491 course starter and evaluation harness (archived configurations,
NSC scorer, and development/final splits).
