# Certified Lower Bounds on Open Problems in Number Theory

**Authors:** Shubham Barmase, Gemini 4 Neon

A unified hub of **unconditional, self-certifying lower bounds** on classical open problems in number theory. Every result below is backed by:
1. **Zero-dependency Lean 4 (`v4.36.0`) kernel proofs** (`0 errors, 0 warnings, 0 sorry`) of the underlying divisibility and Weak LP Duality spine.
2. **50-digit directed-rounding + exact arbitrary-precision integer certificates** (zero IEEE-754 floating-point trust).
3. **GPU-accelerated edge-scaled PDHG** (Chambolle–Pock / cuPDLP style) for scaling prime-divisibility DAGs to millions of primes and edges.

---

## Certified World-Record Scoreboard

| # | Open Problem | Equation / Regime | Certified Prime Factors | Certified Size (Digits) | Lean 4 Proof | Paper & Repository |
|---:|---|---|---:|---:|:---:|---|
| 1 | **Giuga's Primality Conjecture** (1950) | $\sum_{i=1}^{n-1} i^{n-1} \equiv -1 \pmod n$ | $k \ge 8{,}138$ ($p_k > 265{,}000$) | $n > 10^{40{,}730}$ (**40,731+ digits**) | [`GiugaLPBound.lean`](https://github.com/shu195/giuga-dual-lp-bound/blob/master/GiugaLPBound.lean) | [Repo](https://github.com/shu195/giuga-dual-lp-bound) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24539270) |
| 2 | **Lehmer's Totient Problem** (1932) | $n - 1 = M\varphi(n)$, $M \ge 3$ | $\omega(n) \ge 85{,}167$ | $n > 10^{509{,}336}$ (**509,337+ digits**) | [`LehmerLPBound.lean`](https://github.com/shu195/lehmer-dual-lp-bound/blob/master/LehmerLPBound.lean) | [Repo](https://github.com/shu195/lehmer-dual-lp-bound) · [PDF](https://github.com/shu195/lehmer-dual-lp-bound/blob/master/lehmer_509336.pdf) |
| 3 | **Companion Lehmer Equation** | $n + 1 = M\varphi(n)$, $M \ge 4$ | $\omega(n) \ge 5{,}227{,}738$ ($10{,}330{,}708$ if $3 \mid n$) | $n > 10^{37{,}903{,}171}$ (**37.9M+ digits**; **75.2M+** if $3 \mid n$) | [`LehmerPlus1LPBound.lean`](https://github.com/shu195/lehmer-plus1-dual-lp-bound/blob/master/LehmerPlus1LPBound.lean) | [Repo](https://github.com/shu195/lehmer-plus1-dual-lp-bound) · [PDF](https://github.com/shu195/lehmer-plus1-dual-lp-bound/blob/master/lehmer_plus1_37M.pdf) |

---

## Independent Verification

Every repository is self-contained and independently reproducible:
- **Lean 4 (`v4.36.0`)**: Each `.lean` file has zero external Mathlib dependencies and compiles directly with `lean <File>.lean` (`exit code 0`).
- **Exact-Integer Dual Certificates**: Each Python verifier checks every dual constraint $z_p + \sum_{e \ni p} y_e \ge w_p$ in exact arbitrary-precision integer arithmetic scaled by $10^{12}$ with directed rounding (`ROUND_FLOOR` / `ROUND_CEILING`, 50-digit `Decimal`).
