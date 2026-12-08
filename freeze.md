# Freeze record — CS5491 G045

Frozen at the `freeze` tag on 2026-12-08. No analysis choice may change after
this tag without group consent and a dated note in the change log below.

## Frozen parameters

- **α\* = 2.0** — M2 (cumulative-capacity discount); from
  `results/dev_grid_cumulative.json` (`selected`).
- **β\* = 1.0** — M3 (matched position-only control); from
  `results/dev_grid_position.json` (`selected`).
- Grid `{0, 0.25, 0.5, 1, 2}` for both; `tie_break_used = false` for both.
- `student_score.ALPHA = 2.0` (the single source for the student scorer).

## Frozen conventions

C1–C8, plus D0-1, C3-tol and CH11, are signed in `CONVENTIONS.md` and are
not restated here.

## Frozen analysis choices (validated by CH18 `--freeze`)

- `selection_rule`: max dev Spearman ρ; ρ compared at 12 significant digits.
- `tie_break`: smaller α (or β).
- `tie_handling`: canonical 12 significant digits; shuffle then stable sort.
- `trials`: 1,000 (seed `202627 + cap + k`; `evaluate.py` `REPEATS=200` is the
  prefix-consistency appendix only).
- `pool_rule`: reported total ≤ cap; same pool for every method.
- `size_control_rule`: same d_model; min(total)/max(total) ≥ 0.90; 180 dev pairs.
- `metrics`: spearman_rho, kendall_tau_b, ties, best_ppl, regret.
- `figures`: reorder_alpha_curve, dev_grid_m2_m3, selection_regret.

## Ordering guarantee

`--split final` runs **once**, by role B, only after this `freeze` tag; the
final labels are never read by the scorer, the check suite or the tools before
that point.

## Change log

| date | change | consent |
|---|---|---|
| — | — | — |
