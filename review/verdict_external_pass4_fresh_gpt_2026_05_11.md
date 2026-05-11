---
title: External Pass 4 Verdict (fresh GPT, full v0.8) — NTQI1 §8 Addendum v0.8
date: 2026-05-11
reviewer: external LLM (GPT, fresh independent on v0.8 — distinct from pass 2α same-reviewer continuity)
target: NTQI1_section8_addendum_en.md v0.8
verdict: READY_WITH_FIXES (downgrade from "TRIPLE-CONFIRMED READY" claim)
sibling_files: verdict_external_pass1..3, verdict_external_pass5_gate_corA3_gpt_2026_05_12.md
---

# External Pass 4 (Fresh GPT, Full v0.8) Verdict: NTQI1 §8 Addendum v0.8

**Overall**: **READY_WITH_FIXES**.

This is a **fresh cross-model independent pass** on v0.8 (distinct from Track α pass 2 which was same-reviewer GPT continuity for v0.7→v0.8 fix mapping). The fresh re-read caught **5 substantive findings** that pass 2-3 (Grok manual + Grok Git, both same-model) missed, demonstrating that **cross-pass with same model ≠ cross-model independence**.

The "TRIPLE-CONFIRMED READY" claim previously recorded was **premature** — only 1 distinct model (Grok) had done independent fresh read on v0.7/v0.8; the GPT pass 2α was fix-confirmation track on the same model that did pass 1.

---

## Per-item verdict

| Item | Verdict | Justification |
|---|---|---|
| Q1 Theorem A.1 | PASS | — |
| Q2 Theorem A.2 | PARTIAL | Contraction extension to general $q \ge 3$ has gap between tested range and asymptotic; Step 3 $T_q < 1$ argument was circular until working-assumption-flagged |
| Q3 Corollary A.3 | PARTIAL | Proof says "1 iteration" but $\gamma^2$ requires fixed-point self-consistency or 2+ iterations |
| Q4 Proposition A.7 | PASS | — |
| Q5 Numerical verification | PARTIAL | Adequate but Stieltjes tail uniform bound estimate weak (only pointwise on individual $\gamma_k$) |
| Q6 Cross-reference | PASS | — |
| Q7 Public-release neutralization | PARTIAL | Repo state — verdict file `verdict_grok_fresh_v0.8_2026_05_11.md` is 274-byte placeholder, not full verdict |
| Q8 Structural overclaim | PARTIAL | "uniform $q \ge 3$", "rigorous $O(\log q/q^4)$" need softening |

---

## Critical findings (5)

### Finding 1 (P1): Cor A.3 proof "1 iteration" claim
The proof body claims a single Picard iteration from $T^{(0)} = -W_0(-L/q)$ produces all terms in (A.3) including $\gamma^2/q^3$. **Mathematically incorrect**: 1 iteration uses $t_2^{(0)} = L^2$ (Lambert-W leading) and misses the $\gamma^2 L$ term that arises from $-\gamma\,t_2$ self-coupling in the $\eta^3$ coefficient-matching equation.

**Internal numerical verification** (`verify_gamma2_one_iteration_2026_05_11.py`, mp.dps=80, $q \in \{100, 10^3, 10^4\}$): $(R^{\text{true}} - R^{(1\text{-iter})}) \cdot q^3 \to \gamma^2 = 0.333\ldots$, confirming the missing term is exactly $\gamma^2$ (constant, NOT $\gamma^2 L$).

Fix: rewrite proof to coefficient matching of the fixed-point equation.

### Finding 2 (P1/P2): Theorem A.2 general $q \ge 3$ extension
Numerical table covers $q \in [3, 10^5]$; asymptotic guarantees large $q$ only. The middle range needs either explicit threshold $Q_0$ or addition of $|F'(T_q)| < 1$ to working assumption.

### Finding 3 (P2): Stieltjes tail uniform bound weak
Pointwise bound on individual $\gamma_k$ insufficient for tail uniform estimate. Need rewrite using compact parameter range + bounded $T/L$.

### Finding 4 (P2): Repo placeholder file
`verdict_grok_fresh_v0.8_2026_05_11.md` is a 274-byte placeholder (committed 2026-05-11 13:59 UTC by repo owner; the Grok Issue#2 verdict was never copied in).

### Finding 5 (P3): review_request stale at v0.7
README invites v0.8 review but request file is `review_request_v07_2026_05_11.md` with Q1-Q8 written for v0.7. Cross-pass triggers should target the correct version explicitly.

---

## Framework lesson (recorded)

The pre-pass-4 "TRIPLE-CONFIRMED READY" claim was **premature** because:
- Pass 2α GPT was **same-reviewer continuity** (v0.6 → v0.7 fix mapping confirmation), not fresh independent read
- Pass 2β Grok and Pass 3 Grok Git were **same-model** (different trigger vector, same reasoning)
- Real cross-model independence requires **fresh different-model read on the current version**

**Rule (candidate `feedback_external_review_cross_model_required.md`)**:
> N reviewer instances ≠ N independent verdicts unless each is a different model AND fresh re-read (not fix-confirmation continuity). Cross-pass with same model gives high confidence in fix-correctness but cannot catch errors the model itself doesn't see.

Pass 4 GPT caught what pass 2-3 Grok could not. Forward: cross-pass with 2+ distinct models (e.g., GPT + Grok + Claude or Copilot) is the recommended pattern for external review of mathematical artifacts.

---

## Forward

v0.9 surgical fix bundle:
- Patch A: Cor A.3 proof rewrite (coefficient matching, $\gamma^2$ source explicit) [LANDED 2026-05-11; gate PASS by GPT on 2026-05-12 — see `verdict_external_pass5_gate_corA3_gpt_2026_05_12.md`]
- Patch B: Theorem A.2 working assumption $|F'(T_q)| < 1$, repo placeholder replace, review_request_v09 creation, tail wording soften, status bump v0.8 → v0.9
