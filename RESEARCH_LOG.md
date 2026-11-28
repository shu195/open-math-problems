# Research Program Log — Shubham Barmase (`shu195`, `barmase32@gmail.com`)

**Hub Repo:** `https://github.com/shu195/open-math-problems` (`C:\Users\Admin\.gemini\antigravity\scratch\open_math_problems\`)

## Published & Verified Breakthroughs (6 Papers)
All papers are by **Shubham Barmase** and **Gemini 4 Neon**, backed by **zero-dependency Lean 4 (`v4.36.0`) kernel proofs** (`0 errors, 0 warnings, 0 sorry`) and exact arbitrary-precision arithmetic.

1. **Giuga's Primality Conjecture (1950) — LIVE on Zenodo + GitHub**
   - Bound: $k \ge 8{,}138$ distinct prime factors, $p_k > 265{,}000$, $n > 10^{40{,}730}$ (`40,731+` digits; >2× Borwein–Maitland–Skerritt 2013).
   - Zenodo DOI: `https://doi.org/10.5281/zenodo.24539270` | GitHub: `https://github.com/shu195/giuga-dual-lp-bound`
   - Local: `C:\Users\Admin\.gemini\antigravity\scratch\giuga_paper\` | arXiv `math.NT` endorsement code: `TEPSMB`.
2. **Lehmer's Totient Problem ($n - 1 = M\varphi(n)$, $M \ge 3$)**
   - Bound: $\omega(n) \ge 85{,}167$, $n > 10^{509{,}336}$ (`509,337+` digits) at $X = 2.9\text{M}$ (Tesla T4 PDHG).
   - GitHub: `https://github.com/shu195/lehmer-dual-lp-bound` | Local: `C:\Users\Admin\.gemini\antigravity\scratch\lehmer_paper\`.
3. **Companion Lehmer Equation ($n + 1 = M\varphi(n)$, $M \ge 4$)**
   - Bound: $\omega(n) \ge 5{,}227{,}738$, $n > 10^{37{,}903{,}171}$ (`37.9M+` digits; `75.2M+` if $3 \mid n$, $M \ge 5$).
   - GitHub: `https://github.com/shu195/lehmer-plus1-dual-lp-bound` | Local: `C:\Users\Admin\.gemini\antigravity\scratch\lehmer_plus1_paper\`.
4. **Giuga $E_8$ Lorentzian Unimodular Lattice ($M = 1$)**
   - Result: $G(n) = \operatorname{diag}(p_1,\dots,p_k) - \mathbf{1}\mathbf{1}^T \in \mathrm{GL}_k(\mathbb{Z})$ ($\det = -1$, signature $(k-1,1)$) is even unimodular Lorentzian $\implies k \equiv 2 \pmod 8$, $G(n) \cong E_8^{\oplus m} \oplus U$ ($m \ge 1{,}017$), null-vector height $> 10^{20{,}360}$, $n \equiv 1 \pmod 4$.
   - GitHub: `https://github.com/shu195/giuga-e8-lorentzian-lattice` | Local: `C:\Users\Admin\.gemini\antigravity\scratch\giuga_e8_paper\`.
5. **Odd Quasiperfect Numbers ($\sigma(n) = 2n + 1$, $3 \nmid n$)**
   - Bound: $\omega(n) \ge 10$ (breaks Hagis & Cohen's 44-year-old 1982 bound $\omega(n) \ge 9$), proved via $\mathbb{Z}[\sqrt{-2}]$ UFD norm admissibility, $\Phi_3$ divisibility, exact `Fraction` + OpenMP C++ (`0` capped, `0` solutions), and Lean 4 `Quasiperfect3Nmid.lean` (`0 errors, 0 warnings, 0 sorry`).
   - GitHub: `https://github.com/shu195/quasiperfect-3nmid-bound` | Local: `C:\Users\Admin\.gemini\antigravity\scratch\quasiperfect_3nmid\` (includes 3-slide SVG carousel `slide1_problem.svg`, `slide2_mechanism.svg`, `slide3_verified.svg`).
6. **Squarefree Odd Weird Numbers ($\sigma(n) > 2n$, $n$ odd squarefree, not semiperfect)**
   - Bound: **Unconditional $\omega(n) \ge 8$** — proved via exact `__int128` C++17 exhaustion of all `87` ($\omega=5$, $p_5 \le 384$), `14,172` ($\omega=6$, $p_6 \le 29{,}952$, all divisible by `15`), and `48,267,148` ($\omega=7$, $p_7 \le 500{,}000$) squarefree OPANs, plus exact subset-sum interval closure of all `293` tail prefixes ($p_7 > 500{,}000$, up to $271{,}878{,}144$; only `8` prime gap-edges, all semiperfect, `3.0 s`).
   - Lean 4 (`v4.36.0`): `OddWeirdBound.lean` (6 theorems including `semiperfect_mul`, `sqfree_four_primes_deficient`, `opan_max_prime_bound`, `tail_abundance_formula`, `divisor_of_prefix_is_proper`, `0 errors, 0 warnings, 0 sorry`).
   - GitHub: `https://github.com/shu195/odd-weird-sqfree-bound` | Local: `C:\Users\Admin\.gemini\antigravity\scratch\odd_weird_paper\` (`odd_weird_sqfree.pdf`, 6 pages).

## Additional Completed Drafts
- **Odd Primary Pseudoperfect Numbers ($E_8 \oplus E_8 / D_{16}^+$ Companion to Paper #4):** Local `C:\Users\Admin\.gemini\antigravity\scratch\odd_ppn\` (`odd_ppn_e8.pdf`, `OddPPNBound.lean`; proves $G(n)$ positive-definite even unimodular, $k \equiv 0 \pmod 8$, $\omega(n) \ge 16$, exact root-counting identity, forced $15 \mid n$ and $n \equiv 195 \pmod{225}$ for $k = 16$).

## Environment & Hard Constraints
- **LaTeX (MiKTeX 4.21):** Always compile with `pdflatex --disable-installer -interaction=nonstopmode`. Only use `geometry`, `amsmath`, `amssymb`, `amsthm`, `graphicx`, and `\hline` (NO `mathtools`, `booktabs`, `hyperref`).
- **Lean 4:** Verify `.lean` files on Google Colab via `elan` (`leanprover/lean4:v4.36.0`).
- **Gmail CLI (`gmail`):** Authenticated as `barmase32@gmail.com`. Always pass multi-line bodies via `--body-file <utf8_file> --md`, use pure Unicode (no `$...$`), and confirm before sending or publishing to Zenodo.
- **Quota:** Do NOT spawn `Model: "pro"` subagents.
- **Publication rule:** Never mention `solver.exe` or `solver-mcp` in published papers.
