# Pass 2 Resubmit Cover Note: NTQI1 §8 Addendum v0.7

**Date**: 2026-05-11
**Target reviewer**: same as pass 1 (continuity track)
**Prior verdict**: NEEDS_REVISION (pass 1, 2026-05-11; see `verdict_external_pass1_2026_05_11.md`)
**Current version**: v0.7 (math content otherwise frozen relative to v0.6 except for the $\gamma_1$ fix)
**Action requested**: reconfirm per-item verdict (Q1–Q8) against v0.7; assess whether fixes resolve flagged items.

---

## Brief

The pass 1 verdict identified **Q3 FAIL (missing $-\gamma_1/q^3$ in Cor A.3)** as the single math-content error, plus Q2 PARTIAL (Step 4 derivative + Step 3 $T_q < 1$) and Q4–Q8 surgical wording/scope items. All flagged items have been addressed in v0.7 as **surgical fixes** (no restructuring of the theorem-level architecture).

The math content is unchanged from v0.6 except for the addition of the $-\gamma_1/q^3$ term to Corollary A.3 and the corresponding update to the §A.3.1 numerical table. Theorem A.1, Theorem A.2 (modulo Step 3/4 wording fixes), Cor A.4, Prop A.7 are unchanged.

---

## v0.7 surgical fixes (9 items, in order)

| # | Pass 1 item | Fix applied in v0.7 |
|---:|---|---|
| 1 | Q3 FAIL — missing $-\gamma_1/q^3$ in Cor A.3 | Cor A.3 statement updated: $1/q^3$ coefficient now reads $\zeta(2) + \gamma^2 - \gamma_1 - 3\gamma\log q$; remainder softened to $O((\log q)^2/q^4)$. Definition of $\gamma_1 \approx -0.0728$ as standard first Stieltjes constant of $\zeta(s)$ added. |
| 2 | Q5 PARTIAL — §A.3.1 table observation/predicted ratio $\sim 0.997$ | Predicted column updated to include $-\gamma_1$; new ratios $1.00031 / 1.00009 / 1.00004$ at $q = 10^5 / 3\times 10^5 / 10^6$. Pre-v0.7 comparison note added (the $+0.072$ gap was the $-\gamma_1$ fingerprint). |
| 3 | Q3 follow-up — Cor A.3 proof body | Proof rewritten to keep $\gamma_1$ explicitly: $\tilde L^{(1)}(T, q) := L + T\,\psi(1+1/q) - (T^2/L)\,\gamma_1(1+1/q)$ (truncate at first Stieltjes term, drop $\gamma_{k\ge 2}$). Explicit derivation of $-\gamma_1/q^3$ contribution to $R_q$. |
| 4 | Q2 PARTIAL — Step 4 general derivative formula | Step 4 split into general (A.4) and fixed-point (A.4') cases. General: $F'(T) = F(T)\tilde L'(T,q)/[\tilde L(T,q)(1-F(T))]$ for $T \in B_q$ (continuous, used in Step 5 Lipschitz argument). Fixed-point: $F'(T_q) = e^{T_q}\tilde L'(T_q)/[q(1-T_q)]$ (used in asymptotic estimate). Explicit note added about pre-v0.7 error (fixed-point form applied at general $T$). |
| 5 | Q2 PARTIAL — Theorem A.2 (iii) asymptotic | $F'(T_q) = -\gamma/q + O(\log q/q^2)$ (was $O(1/q^2)$; next-order correction is $\log q/q^2$ from $T \psi(1+1/q)$ sub-leading, not $1/q^2$). |
| 6 | Q2 PARTIAL — Step 3 $T_q < 1$ circularity | $T_q < 1$ added to Theorem A.2's working assumption (verified numerically across $q \in [3, 10^5]$ in Table A.1). Step 3 rewritten to invoke the working assumption rather than the circular leading-order argument. §A.6 Open Question #2 referenced for global-uniqueness extension. |
| 7 | Q6 PARTIAL — §A.5 "supersedes" too strong | "supersedes the disclaimer" → "**partially sharpens** the disclaimer conditionally on the working assumptions of Theorem A.2"; rigorous unconditional uniform-in-$q$ replacement noted as requiring global-basin/uniqueness extension. |
| 8 | Q4 PARTIAL — "structural reading" Remark A.8 | Remark A.8 title clarified: "(observation, not theorem)". |
| 9 | Q8 PARTIAL — Cor A.4 "beats bisection" | §A.4.2 qualified with "at common precision target and working precision under standard implementation conditions" (i.e., when $\zeta_H$ evaluation is significantly more expensive than $\psi$, $W_0$, $\gamma_1$ — true for mpmath / Sage / Mathematica). |
| — | Q7 PARTIAL — version-history neutralization | v0.5 and v0.6 entries re-written with neutral wording (removed `ΣΦ framework`, `sigmaphi`, `private archive` references). v0.4 reordered into correct chronological position (was between v0.6 and v0.7 in pre-v0.7 file). v0.7 entry added at end. |

---

## What did NOT change

- Theorem A.1 statement and proof (Q1 PASS at pass 1)
- Theorem A.2 7-step Banach proof architecture (Q2 PARTIAL items addressed without restructuring)
- Definition A.6, Proposition A.7 (Q4 PASS-leaning PARTIAL: only Remark A.8 title clarified)
- Corollary A.4 numerical method (§A.4.2 added qualifying note only)
- §A.5.1 connection to NTQI1 §6 Taylor tower
- §A.6 open questions
- §A.7 numerical artifacts table
- References [A1]–[A4]

---

## Per-item expected outcomes for v0.7

If the surgical fixes resolve the flagged items as intended, the v0.7 per-item verdicts should be:

| Item | Pass 1 verdict | Expected pass 2 verdict |
|---|---|---|
| Q1 Theorem A.1 | PASS | **PASS** (unchanged) |
| Q2 Theorem A.2 | PARTIAL | **PASS** (Step 4 split + Step 3 working assumption) |
| Q3 Corollary A.3 | **FAIL** | **PASS** ($\gamma_1$ included + softer remainder) |
| Q4 Proposition A.7 | PASS-leaning PARTIAL | **PASS** (Remark A.8 disclaimer added) |
| Q5 Numerical verification | PARTIAL | **PASS** (numerical table updated + matches new prediction) |
| Q6 Cross-reference accuracy | PARTIAL | **PASS** (working-assumption framing + softened "supersedes") |
| Q7 Public-release neutralization | NOT ASSESSABLE / PARTIAL | **PASS** (version history neutralized) |
| Q8 Structural overclaim / scope | PARTIAL / FAIL-leaning | **PASS** ("$O((\log q)^2/q^4)$" + conditional theorem framing + qualified "beats bisection") |

**Expected overall**: **READY** or **READY_WITH_FIXES**.

If any item remains PARTIAL or FAIL in pass 2, please specify what additional fix is needed for promotion to READY.

---

## Attachments

For pass 2 resubmit, please re-attach:
1. **NTQI1 main paper §8** (unchanged; same as pass 1, lines 332–371 of `NTQI1_holevo_dirichlet_en.md`)
2. **§8 Addendum v0.7** (`NTQI1_section8_addendum_en.md` — the updated full file; 356 lines plus the v0.7 fix expansions, ~32 KB)
3. (Optional, for cross-reference) **pass 1 verdict file** (`verdict_external_pass1_2026_05_11.md`) — so the reviewer can verify their own pass 1 items against v0.7

The original pass 1 review request file (`review_request_v06_2026_05_11.md`) Q1–Q8 questions remain applicable; this cover note adds the v0.7 fix mapping but does not modify the questions themselves.
