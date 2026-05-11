---
title: External Pass 2 Fresh Verdict (Track β, Grok) — NTQI1 §8 Addendum v0.7
date: 2026-05-11
reviewer: external LLM (Grok, fresh independent cross-check)
target: NTQI1_section8_addendum_en.md v0.7
verdict: READY
sibling_files: verdict_external_pass1_2026_05_11.md, verdict_external_pass2_resubmit_gpt_2026_05_11.md
---

# External Pass 2 (Track β, fresh reviewer Grok) Verdict: NTQI1 §8 Addendum v0.7

**Overall**: **READY**.

すべての項目で PASS。一切のブロッカーなし、math content rigorous、numerical claims solidly supported、scope flags accurate、presentation clean for external release alongside NTQI1 §8。

---

## Per-item verdict table

| Item | Verdict | Justification |
|---|---|---|
| Q1 | **PASS** | (A.1)/(A.2) 導出は完全 rigorous (Hurwitz Laurent substitution + δ-multiplication + algebraic rearrangement)。Stieltjes series 収束は Thm A.2 Step 2 entire-function argument で正しく justified。 |
| Q2 | **PASS** | 7-step Banach proof rigorous。v0.7 surgical fix で general (A.4) / fixed-point (A.4') split 正しく入った。Working-assumption framing (existence/uniqueness + $T_q<1$) is conservative and appropriate。Step 5 Lipschitz $\delta$ choice motivated correctly。 |
| Q3 | **PASS** | Per-channel decomposition exact: $-\gamma/q^2$, $+\zeta(2)/q^3$, $\gamma^2$/$-3\gamma\log q$, $-\gamma_1/q^3$ 全て正しい。Remainder $O((\log q)^2/q^4)$ from $k=2$ Stieltjes tail $\sim L^2/q^4$。Numerical ratios $1.00031 \to 1.00004$ consistent with prediction。 |
| Q4 | **PASS** | Linearization $\mu = N(q)/D(q)$ asymptotic 表現として valid。Cleanup $\zeta(2)\beta = \zeta(2) + \zeta'(2)$ で $1/q^4$ constant unambiguous。Remark A.8 "observation, not theorem" 明示済。 |
| Q5 | **PASS** | All precision claims backed by cited §A.7 scripts。dps = 80-120 conservative。Tested ranges ($q \le 10^6$ asymptotic / $q \le 10^5$ contraction) adequate。§A.3.1 pre-/post-$\gamma_1$ comparison correctly identifies $+0.0728$ fingerprint as $-\gamma_1$ exact。 |
| Q6 | **PASS** | Cross-references accurate and non-circular: Thm A.2 Step 1 adopts working assumption citing NTQI1 §7 numerical verification。Remark A.5 "partially sharpens / conditionally replaces" precisely calibrated。 |
| Q7 | **PASS** | No framework-internal jargon、author line "(NTQI1 author group)" neutral、§A.5.1 public vocabulary、version history professional。 |
| Q8 | **PASS** | No overclaims: Banach conditional に明示、$O((\log q)^2/q^4)$ $q\to\infty$ correctly scoped、Stieltjes bounds tested-range で flagged、"beats bisection" conditional on common precision target。 |

---

## Critical issues

**None.** All mathematical content is rigorous, all numerical claims are reproducible from cited scripts and consistent with stated precision, all scope limitations and working assumptions are clearly flagged, and presentation is appropriate for external publication.

---

## Surgical fixes recommended (typical auditor-pass scope; none blocking)

1. **Thm A.2 (iii) annotation**: $O(\log q/q^2)$ term could be annotated "arising from the $T\cdot\psi(1+1/q)$ sub-leading contribution" for immediate clarity (already implicit in the proof).

2. **Cor A.3 proof tail**: after "higher $k$ are sub-leading", add one parenthetical: "(with implicit constant controlled by $\sup_{a \in [1, 4/3]} |\gamma_k(a)|$ for $k \ge 2$, which is finite by real-analyticity)".

3. **§A.3.1 table caption**: change "Channel ratios" to "Isolated-channel ratios (leading-order prediction vs. observed)" to avoid momentary ambiguity with the combined-asymptotic table immediately below.

---

## Optional improvements (nice-to-have, not required)

- Cor A.3 後 remark: "implicit constant in the $O((\log q)^2/q^4)$ remainder is uniform for $q$ in any compact subset of $[3, \infty)$ (follows immediately from the uniform boundedness of $\gamma_k(a)$ on $a \in [1, 4/3]$)."
- §A.2.1 practical contraction-rate table 配置 (purely presentational)

---

## Overall assessment

**READY** — v0.7 has fully incorporated the surgical fixes from external pass 1; every derivation is rigorous, every numerical claim is solidly supported and appropriately scoped, all cross-references and disclaimers are accurate and conservative, and the document is clean for immediate external release alongside NTQI1 §8.

---

## Cross-check with Track α (GPT) verdict

Track α (GPT, same-reviewer continuity): READY_WITH_MINOR_FIXES (2 wording fixes: Abstract + Table A.1 後).
Track β (Grok, fresh independent): READY (3 optional polish, none blocking).

**Convergent reading**:
- Math content: both reviewers agree READY at Q1-Q8 (all PASS in Grok, all PASS or surgical-PARTIAL in GPT).
- 2 GPT must-do fixes are wording: keep Abstract / Table A.1 commentary consistent with the conditional Theorem A.2 framing.
- 3 Grok optional polish: presentational improvements, none blocking.

**Recommended v0.8 surgical pass** would incorporate 2 GPT must-do + 3 Grok optional = 5 small wording polish, after which the addendum is **READY** confirmed by both independent reviewer tracks.
