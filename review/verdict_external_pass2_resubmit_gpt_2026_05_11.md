---
title: External Pass 2 Resubmit Verdict (Track α, GPT) — NTQI1 §8 Addendum v0.7
date: 2026-05-11
reviewer: external LLM (GPT, same-reviewer continuity from pass 1)
target: NTQI1_section8_addendum_en.md v0.7
verdict: READY_WITH_MINOR_FIXES
sibling_files: verdict_external_pass1_2026_05_11.md, verdict_external_pass2_fresh_grok_2026_05_11.md
---

# External Pass 2 (Track α, same reviewer GPT) Verdict: NTQI1 §8 Addendum v0.7

**Overall**: **READY_WITH_MINOR_FIXES**.

数学の主要ブロッカーは解消。残るは 2 wording fix のみ (conditional theorem の Abstract / Table A.1 後の文の无条件読み)。

---

## Pass 1 → v0.7 fix confirmation

| Pass 1 item | v0.7 fix | Confirmed in v0.7? |
|---|---|---|
| Q3 FAIL — missing $-\gamma_1/q^3$ in Cor A.3 | Added $-\gamma_1$ to coefficient + remainder $O((\log q)^2/q^4)$ | ✓ confirmed |
| Q2 PARTIAL — Step 4 derivative formula general | Split into general (A.4) + fixed-point (A.4') | ✓ confirmed |
| Q2 PARTIAL — Step 3 $T_q < 1$ circular | $T_q < 1$ added to working assumption | ✓ confirmed |
| Q5/Q6/Q7/Q8 PARTIAL — various | Surgical fixes applied | ✓ confirmed |
| §A.5 "supersedes" → "partially sharpens" | Wording softened | ✓ confirmed |

All pass 1 flagged items resolved.

---

## Remaining minor fixes (must-do for READY promotion)

### Fix 1: Abstract Theorem A.2 description still reads unconditional

Current (Abstract item 2): "$|F'(T_q)| < 1$ uniformly for $q \ge 3$, with $|F'(T_q)| \to \gamma/q$ as $q \to \infty$."

This wording reads as unconditional, whereas the body's Theorem A.2 is now conditional on working assumptions (existence/uniqueness + $T_q < 1$).

Recommended fix: rewrite Abstract item 2 to make the conditional framing explicit, e.g.:
> "(Theorem A.2, Banach contraction) Conditionally on the working assumptions of Theorem A.2 (existence/uniqueness of $\sigma_0(q,1) \in (0,1)$ and $T_q < 1$, both verified numerically across $q \in [3, 10^5]$), the fixed-point map is a $c_q$-contraction with $c_q = |F'(T_q)| + O(\epsilon_q)$ on a neighborhood $B_q$ of $T_q$; $|F'(T_q)| < 1$ in the verified range, asymptotically $-\gamma/q$ as $q \to \infty$. Existence and uniqueness of $T_q$ in $B_q$ follow."

### Fix 2: Table A.1 後の文

Current (after Table A.1): "The largest observed $|F'(T_q)| = 0.287$ occurs at $q = 3$; $|F'(T_q)| < 1$ for all $q \ge 3$."

The "$q \ge 3$" reads as a universal claim. The Theorem A.2 framing is conditional / numerically verified in tested range.

Recommended fix: replace "for all $q \ge 3$" with "for all tested $q$" or "for all $q \in [3, 10^5]$ tested" to keep consistency with the conditional framing.

---

## Final verdict

**READY_WITH_MINOR_FIXES**: math content is at READY level; the 2 wording fixes above are surface polish to keep the Abstract / Table-A.1 commentary consistent with the conditional Theorem A.2 framing in v0.7.

After applying the 2 fixes (which can be v0.8 surgical pass), the addendum should be **READY** for external publication.

---

## Reviewer's parting note

> v0.6 の NEEDS_REVISION から、v0.7 はかなり綺麗に復旧してる。主数学はもう READY_WITH_FIXES 圏内。残りは "conditional theorem なのに abstract/table 周辺だけ少し無条件っぽく見える" 問題だけ。
