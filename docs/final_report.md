# Neural Spectral Capacity with Cumulative Capacity Discounting

CS5491 Artificial Intelligence — Final Report
Group G045: Congyang Feng · Langqi Zhong · Zijian Yang

> Source: development numbers are quoted from `docs/role_b_development.md`
> (role B) and `docs/report_pack.md` (role A). The §6.4 final-split slot is
> filled only after role B runs the single authorized `--split final` export
> following the `freeze` tag.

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
2.36e-11 on all configurations.

α and β are chosen on the development split only, over the grid
{0, 0.25, 0.5, 1, 2}, by the frozen rule: canonical 12-significant-digit
scores, maximum average-rank Spearman ρ against negative PPL, ties → smaller
value. The matched position-only control M3 discounts by the layer index
*l*/*L* alone, using the same grid, rule and tie-break.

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
| Pearson(*c_l*, (*l*+1)/*L*) per config (min / median) | 0.98673 / 0.99865 |
| max_l \|*c_l* − (*l*+1)/*L*\|, all 200 (median / max) | 0.14122 / 0.60393 |
| dev configs with max_l \|*c_l* − (*l*+1)/*L*\| > 0.10 | 71 of 100 |
| Pearson(*S*(2)/*S*0, n_layer) | −0.469 |

The discount is a small perturbation of the NSC ordering: *S*0 spans two
orders of magnitude, so even the strongest grid value keeps the rank
correlation with *S*0 near one. Deeper models are discounted more, and M2
(accumulated capacity) is nearly collinear with M3 (layer index only), so the
attribution test has low power; the two-layer configurations separate them
most (median M2/M3 at α = β = 2 is 1.501 for n_layer = 2 vs 1.076 for
n_layer ≥ 3).

**Figure 2** (*docs/figures/m2_m3_scores.svg*): M2 vs M3 scores at the
reference strength α = β = 2, log–log with the y = x line, two-layer
configurations highlighted. Caption: the strength is a grid reference, not a
tuned value.

## 5. Normalization side effect

Because *c_l* divides by the architecture's own total, changing only the last
layer's FFN moves every earlier ratio (Δ*c_l* = *C*<sub>&lt;l</sub>·(1/*S*0′ −
1/*S*0)). The label-free probe scales the last FFN of three configurations;
on config_12_j5 (α = 1) the untouched earlier layers' factors move by up to
6.775e-03 and their contributions by up to 3.734 (identity verified per row,
worst relative residual 1.37e-16, 0 violations); the two shallower
configurations show zero earlier-layer displacement.

| config | last-layer variant | max \|Δ factor\| | max \|Δ contribution\| |
|---|---|---|---|
| config_11_j5 | ×0.5 / ×1.25 / ×2 | 0 | 0 |
| config_11_j2 | ×0.5 / ×1.25 / ×2 | 0 | 0 |
| config_12_j5 | ×0.5 | 0.004576 | 2.521830 |
| config_12_j5 | ×1.25 | 0.001938 | 1.067986 |
| config_12_j5 | ×2 | 0.006775 | 3.733976 |

This is a structural side effect of normalizing by total capacity, reported
separately — not evidence for the mechanism.

## 6. Results

### 6.1 Development ranking

| Method | Spearman ρ | Kendall τ-b | Controlled τ-b |
|---|---|---|---|
| M1 Original NSC | 0.969745 | 0.861414 | 0.622222 |
| M2 Cumulative discount (α = 2) | 0.972745 | 0.871919 | 0.611111 |
| M3 Position discount (β = 1) | 0.971185 | 0.864242 | 0.611111 |
| M4 Positional example | 0.970069 | 0.865051 | 0.622222 |
| M5 Total parameters | 0.727873 | 0.575758 | 0.133333 |
| M6 Reference FLOPs | 0.967948 | 0.858471 | 0.622222 |
| Ablation (= M1) | 0.969745 | 0.861414 | 0.622222 |

Both grids select α = 2 (M2) and β = 1 (M3), with no tie-break triggered. M2
improves overall Spearman ρ by 0.003000 over NSC, but the size-controlled τ-b
drops from 0.622222 to 0.611111; M3 shows the same controlled τ-b. Given the
near-collinearity of M2 and M3 (Section 4), this null M2-vs-M3 difference is
uninformative about the mechanism. Reference FLOPs has one tied score pair
among 4,950; the other methods have none; there are no PPL ties.

### 6.2 Selection under parameter caps

Mean development regret over 1,000 trials (best revealed PPL minus the pool's
lowest PPL):

| cap (M) | k | NSC | M2/M3/M4 | Total params | Ref FLOPs | Random |
|---|---|---|---|---|---|---|
| 10 | 1 | 1.9408 | 0.0000 | 0.0000 | 1.9408 | 12.4053 |
| 10 | 3 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 3.7677 |
| 20 | 1 | 3.1748 | 3.1748 | 2.4933 | 3.1748 | 16.4647 |
| 20 | 3 | 0.5650 | 0.5650 | 0.0000 | 0.5650 | 6.7281 |
| 30 | 1 | 1.8061 | 1.8061 | 1.8061 | 1.8061 | 15.3987 |
| 30 | 3 | 0.0846 | 0.0846 | 1.0745 | 0.0000 | 5.9090 |
| 50 | 1 | 0.0886 | 0.0886 | 0.0886 | 0.0886 | 15.4899 |
| 50 | 3 | 0.0886 | 0.0886 | 0.0886 | 0.0886 | 5.9171 |

M2, M3 and M4 share one column (equal mean regret in every cell); ablation
matches NSC. M2 improves on NSC only at 10M with k = 1 (best revealed PPL
39.541755 → 37.600963); the other seven cells are unchanged — selection does
not attribute the gain specifically to cumulative capacity. All scored
methods have zero trial SD in these cells; random SD ranges from 4.307430 to
12.348153 PPL. The feasible pools are 24 / 65 / 83 / 96 architectures at caps
10M / 20M / 30M / 50M.

**Figure 3** (drawn from `results/selection_1000.json`): mean regret by cap,
one line per method (M1–M6, ablation, random), panels k = 1 and k = 3.

### 6.3 Failure cases

| cap and k | chosen | pool optimum | regret |
|---|---|---|---|
| 20M, k = 1 | config_3_j1 | config_16_j0 | 3.174776 |
| 30M, k = 1 | config_15_j0 | config_10_j4 | 1.806138 |
| 20M, k = 3 | config_3_j1, config_11_j6, config_7_j0 | config_16_j0 | 0.565041 |

The extractor identifies 43 failures among 56 non-random method–budget–k
entries (not 43 independent architectures). The optimum ranks fourth under M2
at 20M and sixth at 30M — high global ranking correlation need not identify
the best feasible choice.

### 6.4 Final split (held-out)

`[[B: final split results — M1–M6 ranking (ρ, τ-b, ties, size-controlled),
selection regret at caps 10/20/30/50M × k 1/3 over 1,000 trials, final
failure cases, and the scoring cost; run once after the freeze tag via a
separately reviewed final export.]]`

## 7. Limitations

The score uses `d_model` while `d_embed` differs in 141 of 200 configurations,
and the selection cap uses reported totals that include adaptive embeddings —
up to 57.85× the scored parameters — so budget scope and scoring scope differ
(the smallest cap's pool has no width-512 design). The archive has one outcome
per architecture, so the 1,000-trial variance measures selection and
tie-breaking randomness only, never training-seed uncertainty. M2 and M3 are
nearly collinear, so attribution has low power; the final split is evaluated
once, after freezing.

## References

[1] C. Zhu, R. Zhao and Z. Lu. *Neural Spectral Capacity: Measuring and
Designing Architectures from Network Specification Alone.* arXiv:2609.23087,
2026.

[2] M. Javaheripi et al. *LiteTransformerSearch: Training-free Neural
Architecture Search for Efficient Language Models.* NeurIPS 2022.
arXiv:2203.02094.

[3] CS5491 course starter and evaluation harness (archived configurations,
NSC scorer, and development/final splits).
