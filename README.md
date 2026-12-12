# Exact geometric thresholds for mixed Gauss–Bonnet and Chern–Pontryagin couplings on Kerr and Kerr–Newman black holes

**Author:** David S. Edgeley, Independent Researcher

**Version 2** (2026-12-12; changes since version 1, [doi:10.5281/zenodo.25122908](https://doi.org/10.5281/zenodo.25122908)): Proposition 6
(Kerr–Newman onset location and monotonicity) is now verified in Lean (rows 47–49); the description of Hod's results is made more precise (his inverse-square
law and WKB coefficient; the horizon-pole value of 𝒢 vanishes at both a/M = 1/2 and a/M = 1); the extremal-Kerr
β = 0 exception is repeated in the abstract and Discussion; one reference added (Hod, JHEP 09 (2023) 140);
`check_paper_C.py` now has 79 checks; three wording corrections in the Supplemental Material.

## Summary

For a scalar field coupled to the Gauss–Bonnet density 𝒢 and the Chern–Pontryagin density 𝒫 through the
combination 𝒢 + β𝒫, the effective mass term of the scalar changes sign where 𝒢 + β𝒫 becomes negative.
The paper determines exactly where this happens outside Kerr and Kerr–Newman black holes. On Kerr, 𝒢 + β𝒫
is negative somewhere outside the horizon if and only if the spin ratio χ = a/M exceeds an explicit
threshold χ_c(β), given in closed form and by a cubic. The paper also gives the later shape transitions of
the negative region and, on paper, the sharp near-threshold critical coupling and the associated spectral
statements for the axisymmetric sector. On Kerr–Newman, it proves the exact criterion for every β and every
charge, and locates the onset and its monotonicity in the charge (Proposition 6). The threshold statements for
Kerr and Kerr–Newman, Proposition 6 and a Wald-entropy computation are machine-checked in Lean 4; the remaining statements are proved on paper, checked in exact arithmetic with
SymPy, or supported numerically. Each claim below is tagged with its evidence level.

## Files in this record

| File | Content |
|---|---|
| `src/paper_C.pdf` | The paper. |
| `src/supplement_C.pdf` | Supplemental Material: full proofs of Theorem 3 (S1), Theorem 4 (S2) and Proposition 6 (S3), and what remains open (S4). |
| `src/paper_C.tex`, `src/supplement_C.tex`, `src/references.bib` | LaTeX sources and bibliography. Compile with `pdflatex paper_C; bibtex paper_C; pdflatex paper_C; pdflatex paper_C` (class `revtex4-2`), and likewise for `supplement_C`. |
| `src/check_paper_C.py` | Exact and 40-digit spot-check of the displayed formulas, table entries and constants of the paper (79 checks). |

The software record that holds the Lean library and the other scripts is the companion record
[doi:10.5281/zenodo.25128119](https://doi.org/10.5281/zenodo.25128119) (GitHub `drdedge/pseudo-riemannian-lean`, release `v0.5.0-research.0926c31`). All Lean file paths and script paths below are relative to the
root of that archive.

## Evidence levels

- **L**: Lean, kernel-checked. The declaration is in the library and is covered by the axiom audit.
- **S**: exact symbolic identity (SymPy) or a high-precision evaluation (mpmath), by a script named in the table.
- **N**: numerical evidence only.
- **P**: proof on paper only, at the location given.

"Lean" below means the Lean file inside `PseudoRiemannian/`. In the table, `chk` is
`check_paper_C.py` from this record, `A01` is `research/verification/A01_sympy_check.py`, `E07` is
`research/verification/E07_kn_mixed_invariant.py`, `E08` is `research/verification/E08_kn_mixed_threshold.py`,
`Z` is `research/verification/Z_zeta_calculus_check.py` and `WALD` is
`research/verification/HIJ_H_wald_entropy.py`.

## Claim → evidence table

Section numbers refer to the paper. Theorem 1 is the Kerr threshold theorem, Proposition 2 the shape
transitions, Theorem 3 the sharp near-threshold coupling, Theorem 4 the axisymmetric instability and
stability statement, Theorem 5 the Kerr–Newman criterion and Proposition 6 the Kerr–Newman onset location
and monotonicity.

### II. Setting and Kerr invariants

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 1 | 𝒢 = K on Kerr (Ricci-flat) | L | `kerr_gaussBonnetDensity_eq_kretschmann` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | none |
| 2 | Ψ₂ = −M/(r − ia cos θ)³ | L | `kerr_psi2_closed` in `PseudoRiemannian/NP/Kerr.lean` | `chk` (dictionary), `A01` |
| 3 | K − i𝒫 = 48Ψ₂² | L | `kerr_kretschmann_sub_I_pontryagin` in `PseudoRiemannian/NP/Kerr.lean` | `chk` (dictionary), `A01` |
| 4 | 𝒢 + β𝒫 = 48 Re[(1+iβ)Ψ₂²] | L | `kerrMixedInvariant_eq_re_psi2` in `PseudoRiemannian/NP/KerrLinks.lean` | `chk` (dictionary) |
| 5 | 𝒢 + β𝒫 = 48M² Q_β(r, a cos θ)/Σ⁶ with Q_β = Re[(1+iβ)ζ⁶] (the sextic form and eq. GbP) | L | `kerr_gaussBonnet_add_pontryagin_eq` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean`; `mixedSextic_eq_re` in `PseudoRiemannian/NP/KerrLinks.lean` | `chk` (sextic, GbP), `A01` |
| 6 | Phase form of the sextic | L | `mixedSextic_mul_tan` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | `Z` (6e, 6f), `A01` |
| 7 | \|a\|/r₊ = tan(α/2) | S and L (used inside the proofs) | `sin_two_mul_arctan_outerHorizon` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | `chk`, `A01` (4b, 4c) |
| 8 | Orientation convention: ε₀₁₂₃ = +1 in the Carter frame; the opposite convention sends β to −β | L (definition of the dual) and N (agreement with the coordinate contraction, 40 digits at six points; not a Lean theorem) | `lorentzLeftDual` in `PseudoRiemannian/Solutions/KerrInvariants.lean` | none |
| 9 | Kerr (resp. Kerr–Newman) with Φ ≡ 0 solves the full theory when f′(0) = 0; μ²_eff = η(𝒢 + β𝒫) | P | Sec. II of the paper | none |

### III. Kerr threshold (Theorem 1, Proposition 2)

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 10 | Thm 1(i): 𝒢 + β𝒫 < 0 somewhere in r > r₊ iff χ > χ_c(β); polynomial form | L | `kerr_gaussBonnet_add_pontryagin_exterior_neg_iff` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | `chk` (polynomial criterion), `A01` (random cases) |
| 11 | Thm 1(i): closed form of the criterion in χ_c(β) | L | `kerr_gaussBonnet_add_pontryagin_exterior_neg_iff_threshold` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | `chk` |
| 12 | Thm 1(i): the negative set is open | L | `isOpen_kerrMixedInvariant_neg` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | none |
| 13 | Thm 1(ii): strict positivity at and below threshold | L | `kerr_gaussBonnet_add_pontryagin_pos_of_le_threshold` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | none |
| 14 | Thm 1(ii): Q_β ≥ 0 on the closed exterior, with its exact zero set | L | `mixedSextic_nonneg_of_le_threshold`, `mixedSextic_eq_zero_iff_of_le_threshold` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | none |
| 15 | Thm 1(iii): first negative points satisfy β a cos θ > 0; positivity on β a cos θ ≤ 0 up to the second threshold | L | `exists_kerrMixedInvariant_neg_of_nonneg`, `exists_kerrMixedInvariant_neg_of_nonpos`, `kerrMixedInvariant_pos_of_mul_nonpos` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | none |
| 16 | Thm 1(iv): 0 < χ_c ≤ ½; χ_c(0) = ½; χ_c(1) = (√6 − √2)/4; strictly decreasing in \|β\|; the cubic for χ_c | L | `kerrMixedThreshold_pos`, `kerrMixedThreshold_le_half`, `kerrMixedThreshold_zero`, `kerrMixedThreshold_one`, `kerrMixedThreshold_strictAntiOn`, `kerrMixedThreshold_lt_of_abs_lt`, `kerrMixedThreshold_cubic` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | `chk` |
| 17 | Thm 1(iv): χ_c(β) → 0 as β → ∞ (β → −∞ by evenness) | L | `tendsto_kerrMixedThreshold_atTop` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | none |
| 18 | The alternative form of the criterion (eq. 6′) | L | `kerr_mixedInvariant_exterior_neg_iff'` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | `chk` (eq. 6′) |
| 19 | χ_c ≈ 1/(3\|β\|) for large \|β\| | P (elementary) and S | none | `E08` (N6b), `chk` (large-β law at q = 0) |
| 20 | Special values: β = 0 reproduces Hod's ½; β = 1 gives ≈ 0.26 (Zou–Myung); pure 𝒫 has no threshold | L (the values) | `kerrMixedThreshold_zero`, `kerrMixedThreshold_one` as in row 16 | `chk` |
| 21 | Prop 2: χ^(1), χ^(2), χ^(3) are the roots in (0, 1] of (1+β²)χ²(3 − 4χ²)² = 1 | S | none | `chk` (transitions) |
| 22 | Prop 2 remark: at β = 0, χ^(1) = χ^(2) = ½ and χ^(3) = 1 | S | none | `chk` (β = 0 rows) |
| 23 | Prop 2: no south-hemisphere negativity for χ ≤ χ^(2) | L | `kerrMixedInvariant_pos_of_mul_nonpos`, `kerrMixedInvariant_pos_of_cos_nonpos` in `PseudoRiemannian/Solutions/KerrMixedInvariant.lean` | none |
| 24 | Prop 2: component count, convexity, disc-to-annulus transition at cos(γ/3), positive pocket | P and N | Sec. III of the paper | none |
| 25 | Hod's 0.7818 is a location transition of the minimum of 𝒢, distinct from χ^(k) | S | none | `chk` (re-derived: 0.78183) |

### IV. Sharp critical coupling and spectral statements (Theorems 3 and 4; none is formalised)

| # | Claim | Level | Lean | SymPy script |
|---|---|---|---|---|
| 26 | Reduction to m = 0, no first-order time derivative; Hardy bound, zero capacity of horizon and axis, η_c = 1/ν_max | P | none | none |
| 27 | Thm 3(i): η_c < ∞ iff χ > χ_c(β) (uses Theorem 1) | P | none | none |
| 28 | Thm 3(ii): lim δ² η_c = C(β), with the stated rates | P (proof: appendix of the paper and Supplemental Material S1) and N | none | `chk` (Taylor coefficients, closed form and oscillator form of C) |
| 29 | Closed form of C(β) equals the oscillator form; C depends on α_c only | S | none | `chk` |
| 30 | C(0) = 0.2050494, C(0.3) = 0.1902616, C(1) = 0.1060754, C(3) = 0.0215204 | S (mpmath) | none | `chk` |
| 31 | Hod's WKB coefficient π(3+2√3)/96 = 0.2115372 lies 3.2 % above C(0) | S (unit conversion) | none | `chk` |
| 32 | Table I: η_c at δ = 10⁻¹ … 10⁻⁴ from finite elements | N | none | `chk` checks the 10⁻⁴ rows against C + C₁δ. The finite-element solver and the data are in the software record under `research/experiments/A22_critical_coupling/`. |
| 33 | Thm 4(a): σ_ess ⊂ [0, ∞); negative spectrum iff η > η_c; finitely many eigenvalues | P (Supplemental Material S2, modulo Weyl, Rellich and min–max) | none | none |
| 34 | Thm 4(b): growing mode; purely imaginary unstable frequencies; generic-data growth ‖u(t)‖ ≥ c e^{kt}; k → 0 as η ↓ η_c | P (Supplemental Material S2, modulo elliptic regularity) | none | none |
| 35 | Thm 4(c): q_η ≥ (1 − η/η_c)D; energy bound; the case η = η_c | P (Supplemental Material S2) | none | none |

### V. Kerr–Newman (Theorem 5, Proposition 6)

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 36 | 𝒵 = (Mζ − Q²)ζ²/Σ³; 𝒢 + β𝒫 = 48 Re[(1+iβ)𝒵²] − 8Q⁴/Σ⁴ and the polynomial form | L | `knCurv_complex`, `kn_gaussBonnet_add_pontryagin_eq_re`, `kn_gaussBonnet_add_pontryagin_eq_poly`, `kn_ricci_contract`, `kn_pontryagin` in `PseudoRiemannian/Solutions/KerrNewmanInvariants.lean` | `E07` (three independent pipelines), `chk` |
| 37 | Horizon-pole identity | L | `knMixedPoly_horizon_pole`, `knMixedPoly_outerHorizon_north`, `knMixedPoly_outerHorizon_south`, `min_knHorizonPoleH` in `PseudoRiemannian/Solutions/KerrNewmanThreshold.lean` | `chk`, `E08` |
| 38 | Thm 5: exact criterion, both directions, general M, every β, with the stated exception | L | `kn_gaussBonnet_add_pontryagin_exterior_neg_iff` in `PseudoRiemannian/Solutions/KerrNewmanThresholdConverse.lean` | none |
| 39 | Thm 5: non-negativity on the closed exterior when the criterion fails | L | `knMixedPoly_nonneg_of_horizon_poles` in `PseudoRiemannian/Solutions/KerrNewmanThresholdConverse.lean` | none |
| 40 | Thm 5: for a = 0, negativity iff Q²/M² > (18 + 2√6)/25 | L | `rn_gaussBonnet_add_pontryagin_exterior_neg_iff` in `PseudoRiemannian/Solutions/KerrNewmanThreshold.lean` | none |
| 41 | Extremal Kerr with β = 0 is a genuine exception (the hypothesis in Theorem 5 is necessary) | L (the hypothesis is used) and P | `kn_gaussBonnet_add_pontryagin_exterior_neg_iff` as in row 38 | none |
| 42 | β_c(χ, q); reduction to cot 3α at q = 0 | S | none | `chk` (β_c rows), `E08` (S4c, S4d, N7a) |
| 43 | Degree-8 polynomial Π of the boundary; reduction at q = 0; spurious branches | S | none | `chk` (Π rows), `E08` (S6a, S6b) |
| 44 | q_RN = √(18 + 2√6)/5 | S and L | `rn_gaussBonnet_add_pontryagin_exterior_neg_iff` as in row 40 | `chk` |
| 45 | Small-q slope (3 − √3)/6 at β = 0 | S | none | `chk`, `E08` (S7b) |
| 46 | Large-β law c(q) | S and N | none | `chk`, `E08` (S4f, N6a) |
| 47 | Prop 6(a): at threshold the only zeros of Σ⁶(𝒢 + β𝒫) on the closed exterior are the horizon poles with zero pole value, only the pole with sign(a cos θ) = sign β if βa ≠ 0; the smaller pole value vanishes at χ_c(q; β). Stated for the polynomial: the continuous extension of 𝒢 + β𝒫 to the horizon and axis is not formalised | L (polynomial form); also P (Supplemental Material S3) and N | `knMixedPoly_eq_zero_iff_of_horizon_poles`, `knMixedPoly_eq_zero_imp_horizon_pole` in `PseudoRiemannian/Solutions/KerrNewmanThresholdConverse.lean`; `knCriticalSpin_poleH_min_eq_zero` in `PseudoRiemannian/Solutions/KerrNewmanThresholdMonotone.lean` | `E08` (N3) |
| 48 | Prop 6(b): negativity iff χ ∈ (χ_c(q; β), √(1 − q²)]; χ_c² < (1 − q²)/2 | L; also P (Supplemental Material S3) and N | `kn_gaussBonnet_add_pontryagin_exterior_neg_iff_criticalSpin_lt_abs`, `knCriticalSpin_sq_lt` in `PseudoRiemannian/Solutions/KerrNewmanThresholdMonotone.lean` | `E08` (N4c, N4e) |
| 49 | Prop 6(c): χ_c(0; β) = χ_c(β); χ_c strictly decreasing in q on [0, q_RN); ∂_q χ_c(0) = 0; χ_c → 0 as q ↑ q_RN | L; also P (Supplemental Material S3) and N | `knCriticalSpin_charge_zero`, `knCriticalSpin_strictAntiOn`, `hasDerivAt_knCriticalSpin_zero`, `tendsto_knCriticalSpin_rnThreshold` in `PseudoRiemannian/Solutions/KerrNewmanThresholdMonotone.lean` | `chk` (grid of 59 points, four values of β), `E08` (N4a) |
| 50 | Table II (25 entries) and agreement with the Zhang–Jiang point (0.41748 at q = 0.58263) | N (roots of the exact criterion) | none | `research/verification/C_kn_table.py` (generates the table), `chk` (all 25 entries to 6 decimals), `E08` |

### VI. Wald entropy (Discussion)

| # | Claim | Level | Lean declaration(s) and file | SymPy script |
|---|---|---|---|---|
| 51 | For constant Φ_H with f(Φ_H) ≠ 0 and the normalisation R/16π + f(Φ)(λ_G 𝒢 + λ_P 𝒫): the 𝒫 contribution to the Wald entropy is zero | L (the computation; Wald's formula, constancy of Φ on the horizon and the horizon identification are inputs) | `kerr_waldEntropy_pontryagin_eq_zero` in `PseudoRiemannian/Thermo/KerrWaldEntropy.lean` | `WALD` |
| 52 | The 𝒫 density on the horizon is nonzero off the equator for a ≠ 0 | L | `waldContraction_pontryagin_kerrHorizonFrameR_ne_zero` in `PseudoRiemannian/Thermo/KerrWaldEntropy.lean` | `WALD` |
| 53 | The 𝒢 contribution is 64π² λ_G f(Φ_H); total entropy | L | `kerr_waldEntropy_gaussBonnet`, `kerr_waldEntropy` in `PseudoRiemannian/Thermo/KerrWaldEntropy.lean` | `WALD` |

Counts: 53 rows. Level L: rows 1–7, 10–18, 20, 23, 36–41, 44, 47–49 and 51–53 (some with an S cross-check); all
other rows are S, N or P as marked. Every Lean declaration listed above was found in the archive at the
path given.

## Reproduce

**Lean.** The toolchain is the one in `lean-toolchain` at the archive root (`leanprover/lean4:v4.36.0`),
with Mathlib as pinned in `lake-manifest.json`. From the archive root:

```
lake build PseudoRiemannian PseudoRiemannian.Test.Audit PseudoRiemannian.Test.FullAudit
python scripts/kernel_replay.py
```

The first command builds the library and runs two axiom audits. `Test/Audit.lean` runs `#print axioms` on
the selected declarations, including every theorem of Table III of the paper. `Test/FullAudit.lean` checks
every constant of every library module. The second command replays each compiled leaf module through the
Lean kernel (`leanchecker`). `python scripts/kernel_replay.py --list` prints the plan, and `-j N` runs `N`
modules in parallel.

**SymPy scripts.** They need Python 3 with SymPy 1.14 and mpmath. From the archive root, run each script
named in the table with `python <path>`, for example:

```
python research/verification/A01_sympy_check.py
python research/verification/E07_kn_mixed_invariant.py
python research/verification/E08_kn_mixed_threshold.py
python research/verification/Z_zeta_calculus_check.py
python research/verification/HIJ_H_wald_entropy.py
```

Each prints a pass/fail summary. Under SymPy 1.14 the scripts `A01`, `E07`, `E08` and `Z` report 15/15, 30/30,
41/41 and all checks passed; `chk` reports 79/79. If SymPy is installed in the user site-packages,
do not use `python -I`.

**Paper formulas.** In this record, `cd src` and run `python check_paper_C.py`. It checks the displayed
formulas, the constants C(β), the Kerr–Newman boundary and the tables, and prints `79/79 PASS`.

**Companion software record:** [doi:10.5281/zenodo.25128119](https://doi.org/10.5281/zenodo.25128119)

## Trust base

Every Lean theorem listed here depends only on the axioms `propext`, `Classical.choice` and `Quot.sound`.
The library contains no `sorry`, no added axioms and no `native_decide`. The audits above check this.

The Lean statements are about the library's definitions: the Boyer–Lindquist Kerr and Kerr–Newman metrics
in the chart {Σ > 0, Δ > 0, sin θ ≠ 0}, the coordinate Gauss–Bonnet density, and 𝒫 as the Carter-frame
contraction with ε₀₁₂₃ = +1. The paper states that the identification of this 𝒫 with the coordinate
contraction is not itself a Lean theorem (row 8). Statements on the horizon and the axis are made through
polynomials defined on the closed exterior. Theorems 3 and 4 are not formalised.
Proposition 6 is formalised, with part (a) stated for the polynomial Σ⁶(𝒢 + β𝒫); the continuous extension of
𝒢 + β𝒫 to the horizon and the axis is not formalised. See Sec. VI of the paper.

## Use of AI systems

See the AI-use statement in the Acknowledgments of the paper.

## Licence

The paper, its LaTeX sources and the files in this repository are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0); see `LICENSE`.
