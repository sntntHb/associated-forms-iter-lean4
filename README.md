# Infinite-Family Resolution of Isaev's Open Problem 3.16 on Iterated Associated Forms (`arXiv:1803.04005v1`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4738](https://img.shields.io/badge/unsolved--science-PR%20%234738-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4738)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990776.svg)](https://doi.org/10.5281/zenodo.24990776)
[![Verify Lean 4](https://github.com/sntntHb/associated-forms-iter-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/associated-forms-iter-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) infinite-family resolution of **Open Problem 3.16** in A. V. Isaev, *Associated forms: current progress and open problems* (`arXiv:1803.04005v1`, `ARXM-30084`).

## Main Result

Open Problem 3.16 asks whether the $k$-th iterate $\Phi^k$ of the associated form morphism is a well-defined rational map for all $k \in \mathbb{N}$. Previously this was known only for the two involutive cases $(n, d) = (2, 4)$ and $(3, 3)$ (and $k = 1$ in general).

**Theorem:** For $n = 2$, every degree $d \ge 6$ with $d \equiv 0 \pmod 3$, and every degree $d \ge 8$ with $d \equiv 2 \pmod 6$, the $k$-th iterate $\Phi^k$ is a well-defined rational map on $\mathbb{C}[z_1, z_2]_d$ for **all** $k \in \mathbb{N}$.

The proof establishes a $\mu_3$-symmetric two-step Fermat return ($\mathcal{E}_K \to \mathcal{O}_K \to \mathcal{E}_{4K-1}$), derives the exact reciprocal power-series recurrence governing the $O(t)$ coefficients, and proves strict closure of an invariant cone $\mathcal{C}_K$ under $K \mapsto 4K - 1$ ($\frac{20}{421} + \frac{1}{10} = \frac{621}{4210} < \frac{1}{4}$), together with an even-step compressed recurrence for $d = 6$ and $d = 8$.

*Scope note:* Completely disjoint from Open Problems 5.1 and 5.5 (open PR `#2883`). Binary degrees $d \equiv 1, 5 \pmod 6$ and $n \ge 3$ non-involution cases remain open.

## Files

- [`AssociatedFormsIter.lean`](AssociatedFormsIter.lean) — 1,273-line standalone pure Lean 4 (`Init`-only) formalization (15 main theorems audited to standard axioms only).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier (all 5 verification suites: full Laurent-series $\Phi^k$, $O(t)$ agreement, cone closure, even-step trajectory, and Lean hygiene).
- [`REPORT.md`](REPORT.md) — complete mathematical proof and verification summary.

## Verification

```bash
lean AssociatedFormsIter.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.
