---
title: External Pass 1 Verdict — NTQI1 §8 Addendum v0.6
date: 2026-05-11
reviewer: external LLM (auditor pass)
target: NTQI1_section8_addendum_en.md v0.6
verdict: NEEDS_REVISION
sibling_files: review_request_v06_2026_05_11.md (request), verdict_v3_nested_2026_05_12.md (internal v3), verdict_v3_robustness_2026_05_12.md (internal v3 robustness)
---

# External Pass 1 Verdict: NTQI1 §8 Addendum v0.6

**Overall**: **NEEDS_REVISION**.

骨格は強い。修正後は **READY_WITH_FIXES** に戻せる見込み。

---

## Per-item verdict

| Item | Verdict | Critical |
|---|---|---|
| Q1 Theorem A.1 derivation | **PASS** | — |
| Q2 Theorem A.2 Banach contraction | **PARTIAL** | Step 4 general derivative + Step 3 $T_q < 1$ |
| Q3 Corollary A.3 asymptotic | **FAIL** | **missing $-\gamma_1/q^3$ term** |
| Q4 Proposition A.7 (b)-channel | **PASS-leaning PARTIAL** | "structural reading" → observation only |
| Q5 Numerical verification adequacy | **PARTIAL** | scripts not attached (re-submission); numerics consistent with missing $\gamma_1$ |
| Q6 Cross-reference accuracy | **PARTIAL** | "supersedes disclaimer" too strong → "partially sharpens" |
| Q7 Public-release neutralization | **PARTIAL** | version history retains `ΣΦ`, `sigmaphi`, `private archive` |
| Q8 Structural overclaim / scope | **PARTIAL / FAIL-leaning** | "uniform $q \ge 3$", "rigorous $O(\log q/q^4)$" need softening |

---

## Critical issues

### 1. Corollary A.3 missing $-\gamma_1/q^3$ (FAIL)

**Math**: The Stieltjes tail $-\gamma_1 T^2/L$ at $T \sim L/q$ gives $\sim L/q^2$ at $\tilde L$-level, $\sim L/q^3$ at Lambert W argument, hence **$\sim 1/q^3$ at $R = T/L$ level**. Current Cor A.3 drops this contribution but stops at $O(\log q/q^4)$, which is in the explicit $1/q^3$ range, not the $O$ part.

**Numerical evidence**: The addendum's own table shows observed vs predicted gap of $\approx +0.072$ at large $q$. This matches **$-\gamma_1(1) \approx +0.0728$** (standard Stieltjes constant, with sign $\gamma_1 \approx -0.0728 < 0$). The addendum's numerics confirm the missing term.

**Corrected formula**:
$$R_q = -\frac{W_0(-\log q/q)}{\log q} - \frac{\gamma}{q^2} + \frac{\zeta(2) + \gamma^2 - \gamma_1 - 3\gamma \log q}{q^3} + O\!\left(\frac{(\log q)^2}{q^4}\right)$$

**Surgical fix**: (i) add $-\gamma_1$ to the explicit $1/q^3$ coefficient; (ii) soften remainder to $O((\log q)^2/q^4)$ (the $O(\log q/q^4)$ requires additional cancellation analysis); (iii) revise proof body to keep $k=1$ Stieltjes term explicit while still dropping $\gamma_{k \ge 2}$ to remainder.

### 2. Step 4 derivative formula (PARTIAL)

**Math**: Current Step 4 writes
$$F'(T) = \frac{e^T \tilde L'(T)}{q(1-T)}$$
for general $T$. This is **incorrect** — the formula holds only at the fixed point $T = T_q$ where $F(T_q) = T_q$ + $\tilde L(T_q) = qT_q e^{-T_q}$.

The **general derivative** (via chain rule + Lambert W identity $W_0'(z) = W_0(z)/[z(1+W_0(z))]$):
$$F'(T) = \frac{F(T)\,\tilde L'(T, q)}{\tilde L(T, q)\,[1 - F(T)]}$$
Equivalently $F'(T) = e^{F(T)} \tilde L'(T,q)/[q(1-F(T))]$.

Substituting $T = T_q$ (where $F(T_q) = T_q$) recovers the addendum's stated formula.

**Surgical fix**: split Step 4 into "general derivative" + "fixed-point simplification". Step 5's Lipschitz argument uses $F'$ on a neighborhood $B_q$ of $T_q$, so the general formula is what's needed for the continuity argument; the simplified form is then used for the leading-order asymptotic $F'(T_q) = -\gamma/q + O(\log q/q^2)$.

### 3. $T_q < 1$ argument (PARTIAL)

**Math**: Step 3 currently shows $T_q \le -W_0(-L/q)$ to put $T_q$ in the principal branch's domain, but the inequality $T_q \le -W_0(-L/q)$ is itself proved by reference to the leading-order solution — close to circular.

**Surgical fix options**: (i) make Theorem A.2 a **conditional theorem** ("for $q \ge 3$ such that $T_q < 1$..."); (ii) prove $T_q < 1$ as a separate lemma using a $q$-independent bound (e.g., monotonicity of $\sigma_0(q,1)$ on the test range + asymptotic comparison for large $q$); (iii) handle small $q \in \{3, 4, 5\}$ via the verified Table A.1 + large $q$ via Lambert W inequality.

### 4. Theorem A.2 contraction-constant asymptotic (PARTIAL / surgical)

Current statement: $F'(T_q) = -\gamma/q + O(1/q^2)$. The next-order correction is actually $O(\log q/q^2)$ (from $T \psi(1+1/q)$ at sub-leading), so the safer form is:
$$F'(T_q) = -\gamma/q + O\!\left(\frac{\log q}{q^2}\right)$$

---

## Surgical fixes (priority order)

1. **A.3 statement**: add $-\gamma_1$ to $1/q^3$ coefficient; soften remainder to $O((\log q)^2/q^4)$
2. **A.3 proof body**: revise the "drop $\gamma_k$ for $k \ge 1$" step to "keep $\gamma_1$, drop $\gamma_{k \ge 2}$"
3. **Step 4 derivative**: split into general + fixed-point forms
4. **Theorem A.2 asymptotic**: $O(1/q^2) \to O(\log q/q^2)$
5. **Step 3 $T_q < 1$**: choose one of the three options above; recommend conditional theorem framing (option i) for safest external publication
6. **Status field**: `draft v0.1` (stale) → v0.7
7. **Version history cleanup**: framework-internal vocabulary (`ΣΦ`, `sigmaphi`, `private archive`) should be moved to a non-public changelog or deleted from the public version history
8. **§A.5 wording**: "supersedes the §8.2 disclaimer" → "partially sharpens / conditionally replaces the informal error comment"

## Optional improvements

- Make Theorem A.2 explicit "conditional local contraction theorem" framing
- Add Appendix with run-log key outputs from `sigmaphi/research/p1_section8_addendum/` scripts
- Specify "same precision target / same working precision" condition in Cor A.4's "beats bisection" comparison

---

## Forward

**v0.7 revision plan**:
1. Apply surgical fixes 1-8 above
2. Re-verify numerical claims against the corrected $1/q^3$ coefficient (predicted should now match observed to one more digit at the same mp.dps)
3. Re-submit for external pass 2 to confirm READY status

**Expected outcome after v0.7**: READY_WITH_FIXES if no new issues emerge. The math content is sound after these surgical fixes; the v0.4 surgical-fix cycle was on the right track but missed the $\gamma_1$ propagation.

**Framework lesson**: the $\gamma_1$ catch is a textbook case of `feedback_test_null` + `feedback_too_clean_result` — the predicted/observed gap of $+0.072$ should have been audited against named small constants (Stieltjes / Euler-Mascheroni-family) before being accepted as "next-order remainder". The gap was within the explicit $1/q^3$ range, not in the $O(\log q/q^4)$ tail — flagged by an external reviewer but should have been caught in internal v0.3-v0.6 cycles.

---

## Reviewer's parting note

> 構造は強い。修正後はかなり高確率で READY_WITH_FIXES まで戻せる。

(Math content is strong; surgical fixes alone should restore READY status.)
