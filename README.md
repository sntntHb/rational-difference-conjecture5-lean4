# Global Convergence for Conjecture 5 of Ladas, Lugo, and Palladino (2012) (`FORM-20501`, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543085.svg)](https://doi.org/10.5281/zenodo.25543085)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](Conjecture5.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #5002](https://img.shields.io/badge/Unsolved%20Science-PR%20%235002-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5002)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) complete proof of **Conjecture 5 (p. 314)** from:

> G. Ladas, G. Lugo, and F. J. Palladino, *Open problems and conjectures on rational systems in three dimensions*, *Sarajevo Journal of Mathematics*, Vol. 8 (21), No. 2 (2012), pp. 311窶・21, DOI `10.5644/SJM.08.2.11` (catalog ID `FORM-20501`).

This simultaneously resolves **Special Cases #68** ($A = 0$) and **#141** ($A > 0$) of M. R. S. Kulenoviﾄ・and G. Ladas, *Dynamics of Second Order Rational Difference Equations: With Open Problems and Conjectures* (Chapman & Hall/CRC, 2001).

## Problem Statement (Conjecture 5, p. 314)

> For the difference equation
>
> $$z_{n+1} = \frac{\alpha + \beta z_n}{A + z_n + C z_{n-1}}, \qquad n = 0, 1, \dots,$$
>
> assume $A \ge 0$, all other parameters positive ($\alpha, \beta, C > 0$), and nonnegative initial conditions ($`z_{-1}, z_0 \ge 0`$) such that the denominators $`A + z_n + C z_{n-1}`$ are never zero. Show that every solution converges.

## Proof Architecture

Over any Archimedean ordered field $R$ with square roots (`RealField R`, in particular $\mathbb{R}$), after normalizing by the unique positive equilibrium $\bar{z} > 0$ and shifting by $2$ steps ($`u_n = z_{n+2}/\bar{z} > 0`$, $a + b = d + 1 + c$ with $a, b, c > 0$, $d \ge 0$), the parameter space splits exhaustively into three regimes:

1. **Case 1 ($b \le d + 1$, `case1_converges`):** Global Cayley窶溺ﾃｶbius contraction via $`w_n = (u_n - 1)/(u_n + 1)`$.
2. **Case 2 ($b > d + 1$ and $a > d$, `case2_converges`):** Parametric Lyness Lyapunov function $V(x,y) = (x+r)(y+r)(s+x+y)/(xy)$ with exact 1-step decrease outside the trapped region, 2-step quantitative drops in both trapped subcases (kernel-verified polynomial certificates `check_2i` and 2,468-term `check_2ii`), and 3-block quantitative LaSalle telescoping.
3. **Case 3 ($b > d + 1$ and $a \le d$, `case3_converges`):** Classic Lyness invariant $L(x,y) = (1+x)(1+y)(x+y)/(xy) \ge 8$ with same-side monotonicity (`case3_above_step`, `case3_below_step`), 2-step quantitative crossing drops (kernel-verified 3,410-term `check_3up` and 2,410-term `check_3dn`), and crossing/non-crossing dichotomy telescoping.

## Repository Contents

- [`Conjecture5.lean`](Conjecture5.lean): Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 7,532 lines, zero external imports, zero custom axioms 窶・`#print axioms Conjecture5.conjecture5_ladas_lugo_palladino_2012` shows strictly `[propext, Classical.choice, Quot.sound]`).
- [`lean-toolchain`](lean-toolchain): `leanprover/lean4:v4.36.0`.
- [`verify_all.py`](verify_all.py): Portable Python 3 stdlib-only verifier (toolchain & hygiene audit, live Lean 4 compilation + `#print axioms` check, and 8 independent numerical orbit/Lyapunov tests across Cases 1窶・ and boundary regimes).
- [`REPORT.md`](REPORT.md): Full technical report with exact paper quote, Dec 2026 literature audit, mathematical proof, and Lean 4 theorem mapping.
- [`LICENSE`](LICENSE): MIT License.

## Verification

```bash
lean Conjecture5.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543085](https://doi.org/10.5281/zenodo.25543085)
- **Concept DOI (all versions):** [10.5281/zenodo.25543084](https://doi.org/10.5281/zenodo.25543084)
- **Zenodo Record:** https://zenodo.org/record/25543085
