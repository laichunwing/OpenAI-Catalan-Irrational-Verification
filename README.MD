# OpenAI-Catalan-Irrational-Verification

Verification scripts for the audit report
"OpenAI's Claim Is Correct: Catalan Is Irrational" (Chun Wing Lai, 14 Dec 2026),
which audits OpenAI's preprint
"Catalan's constant is irrational" (24 Sep 2026, commit adc7f12).

## Programs

| Script | Source section | What it checks |
|---|---|---|
| `verify_rationality.py` | §2 (audit §4) | Parameters, δ=5/24 and 505/4608 (Prop. 2.2), recurrences for m_i, k_d^±, M^0, Z^0, Taylor contact tP_r/f − D_r = O(t^L) at N=1,2, ζ(2)-coefficient vanishing for every raw entry at N=1, integer filter T, rational determinant |
| `verify_finite_place.py` | §3 (audit §5) | p=2 constant 505/4608; piecewise d(x) on p. 17 and ∫_0^65 d = 8609/2; rational log 2 bound < 693149/10^6; exact comparison −10556055541/4608000000 > −2.29084; Lemma 3.1 digit identities for p ≤ 37 |
| `verify_nonvanishing.py` | §4 (audit §6) | Exact rational arrays Y, J are 65-smooth; agree with F_101 reductions; 144 pivots of Table 1; swap positions; det B0, det(B0±B1) nonzero mod 101; factorisation (60) at p=101 |
| `verify_real_place.py` | §6–7 (audit §7) | Eq. (61) constants; finite parts and exponential bases from p. 35; norm constants .778415976284 (κ=2) and .931985203901 (κ=1) to printed 12 decimals; derivative bounds 12852, 102001; relaxation .000024/.000048; five Y_1' root brackets; final comparison −2.290939875 < −2.2909 |
| `verify_table2.py` | §7 (audit §7) | All 50 Table 2 rows (pp. 39–40) satisfy computed ≤ tabulated; both norm constants |

Run with `python3 <script>.py`. Requirement: `pip install mpmath`.

## What the scripts check vs. what the report checks

Each script checks finite arithmetic and finite certificates. Analytic
steps — the interpolation/Hadamard estimates, the energy bound
(Proposition 6.1), the weighted prime-number-theorem passage, the
p > 260 reduction over Z_(p) — are verified in the report by matching
source pages, not by these scripts.

Corrections applied relative to the 11 Dec 2026 draft:

- 505/4608 is the p=2 contribution (Proposition 2.2), not an
  integration-by-parts order; source (5) is the Taylor-contact identity
  tP_r/f − D_r = O(t^L).
- 8609/4608 is the odd-prime piecewise integral; the total lower bound
  is −8609/4608 − (1/2 + 505/4608) log 2 > −2.29084.
- κ=1 has d=8 and 8 finite terms for p and v; κ=2 has d=10 and 10 terms.
- Y_1' has five root brackets, not a single stationary point.
- Norm constants .778415976284 and .931985203901 reproduce to the
  printed twelve decimals (diff < 1e-12).
- The hyperbolic-volume corollaries (Agol, Voight) are outside the
  irrationality proof and were deleted from the audit report.

## Reference

OpenAI, "Catalan's constant is irrational", 24 Sep 2026.
GitHub openai/math, path
preprints/Catalans-constant-is-irrational-September-24-2026/paper.pdf,
commit adc7f12.