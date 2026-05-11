# External Review Request: NTQI1 §8 Addendum v0.9

**Created**: 2026-05-12
**Target reviewer**: external LLM (fresh, cross-model independent)
**Pass type**: post-Patch-A-gate full-document review on v0.9
**Polish history**: v0.3 → v0.4 → v0.5 → v0.6 internal; v0.7 (post pass 1 GPT, 9 fixes including $-\gamma_1/q^3$); v0.8 (post pass 2 cross-track, 5 wording fixes); **v0.9 (post pass 4 fresh GPT, Patch A + Patch B, 5 findings addressed)**

---

## Reviewer briefing

You are conducting a **fresh independent external auditor pass** of NTQI1 §8 Addendum v0.9, post the v0.8 → v0.9 surgical revision triggered by external pass 4 (fresh GPT). Pass 4 identified 5 findings on v0.8; v0.9 incorporates all of them as Patch A (math content: Cor A.3 proof rewrite, $\gamma^2$ source clarified) + Patch B (wording/scope: Thm A.2 working assumption, Stieltjes tail uniform estimate, repo cleanup).

The addendum is a companion to *Holevo Information for the Uniform Dirichlet-Character Ensemble* (NTQI1 v0.3.3, external-review-ready). Purpose: partially sharpen NTQI1 §8.2's "rigorous error bound is outside the scope of this paper" disclaimer by establishing a **nested Lambert W fixed-point form** for the Hurwitz radius $R_q = 1 - \sigma_0(q, 1)$, with full Banach contraction proof (conditional on working assumptions) and explicit asymptotic expansion to $O((\log q)^2/q^4)$.

### Scope (in)
- Mathematical content: Theorem A.1 (nested fixed-point form) + Theorem A.2 (Banach contraction, conditional on 3 working assumptions: $\sigma_0$ existence/uniqueness + $T_q < 1$ + $|F'(T_q)| < 1$) + Corollary A.3 (asymptotic expansion via **coefficient matching of the fixed-point equation**, with $\gamma^2$ source explicit) + Corollary A.4 + Definition A.6 + Proposition A.7 + Remark A.5/A.8
- Numerical evidence: mp.dps = 80-120 across $q \in [3, 10^6]$ (plus internal $\gamma^2$ verification at $q \in \{100, 10^3, 10^4\}$ for Cor A.3 derivation method check)
- v0.9 changes (vs v0.8): Cor A.3 proof rewrite, Theorem A.2 hypothesis update, Uniform Stieltjes tail estimate rewrite; formula (A.3) unchanged

### Out of scope
- Stieltjes/RS conductor law (separate research track)
- Repo state (covered separately in Patch B repo cleanup)

---

## Specific review questions (v0.9-targeted)

For each item, **PASS / PARTIAL / FAIL** with brief justification.

### Q1: Theorem A.1 (nested fixed-point form, §A.1)
Same as v0.7/v0.8; PASS confirmed in pass 1-4. Re-verify briefly if any v0.9 changes propagated.

### Q2: Theorem A.2 (Banach contraction, §A.2)
**NEW in v0.9**: Working assumption now includes (i) $\sigma_0(q,1)$ exists/unique, (ii) $T_q < 1$, **(iii) $|F'(T_q)| < 1$**. Assess:
- Is the conditional theorem framing now sufficient (no overclaim for general $q \ge 3$)?
- Step 4 general derivative formula (A.4) vs fixed-point (A.4') split — unchanged from v0.8, was PASS at pass 2β/3, PARTIAL at pass 4. Re-check?
- Step 5 Lipschitz argument with the strengthened working assumption — clean?

### Q3: Corollary A.3 (asymptotic expansion, §A.3)
**SUBSTANTIALLY REWRITTEN in v0.9 (Patch A)**: Proof body now uses **coefficient matching in the fixed-point equation**, NOT a single Picard iteration. The $\gamma^2$ source is explicit: $-\gamma\, t_2 = -\gamma(L^2 - \gamma L) = -\gamma L^2 + \gamma^2 L$ at the $\eta^3$ equation RHS.

Assess:
- Does coefficient matching at $\eta^1, \eta^2, \eta^3$ correctly produce $t_3 = (3/2)L^3 - 3\gamma L^2 + L(\gamma^2 + \zeta(2) - \gamma_1)$?
- Is the "1 Picard iteration does NOT produce $\gamma^2$" comment correct?
- Does the inline numerical cross-check (script `verify_gamma2_one_iteration_2026_05_11.py`) confirm the derivation?

(Gate already PASS on this rewrite by fresh GPT on 2026-05-12; this is the full-paper re-pass to confirm no integration issues.)

### Q4: Proposition A.7 ((b)-channel sub-leading, §A.3.2)
Same as v0.7/v0.8; PASS expected.

### Q5: Numerical verification adequacy
**NEW in v0.9**: Uniform Stieltjes tail estimate rewritten with corrected $q$-powers — tail in $\tilde L$ is $O(L\sum M_k/(k! q^{k+1}))$, in $\tilde L/q$ is $O(L/q^4)$, in $R_q$ is $O(1/q^4)$. Uniformity from real-analyticity of $\gamma_k(a)$ on $a \in [1, 4/3]$ + $|T/L| \le 1/3$. Assess:
- $q$-powers correct? (Pass 4 flagged the v0.8 version was off by 1)
- Uniformity argument adequate? (Pass 5 gate non-blocker noted "uniformly convergent" was too strong; softened in v0.9 Patch B)

### Q6: Cross-reference accuracy
Same as v0.7/v0.8; PASS expected.

### Q7: Public-release presentation
Repo cleanup (Patch B Finding 4, 5): placeholder `verdict_grok_fresh_v0.8_*.md` replaced with full content; `review_request_v09_*.md` (this file) created. Assess via repo if applicable.

### Q8: Structural overclaim and scope
**Updated in v0.9**: Theorem A.2 conditional framing strengthened (3 working assumptions); Stieltjes tail uniform estimate scoped to compact parameter range. Re-assess:
- "$|F'(T_q)| < 1$" added to working assumption — does this close the previous gap on general-$q$ extension?
- Any remaining unconditional claims that should be softened?

---

## Output format

1. Per-item verdict (Q1-Q8: PASS/PARTIAL/FAIL with brief reason)
2. Critical issues (none expected after Patch A gate PASS; flag if found)
3. Surgical fixes recommended (small wording/notation; typical auditor-pass scope)
4. Optional improvements
5. Overall assessment: {READY / READY_WITH_FIXES / NEEDS_REVISION / NOT_READY}

---

## Attachments (when sending)

1. **NTQI1 main paper §8** (context, ~50 lines): `papers/NTQI1_holevo_dirichlet_en.md` lines 332-371
2. **§8 Addendum v0.9** (main artifact, ~390 lines): `papers/NTQI1_section8_addendum_en.md` entire file
3. **(Optional context)** Pass 4 verdict + Pass 5 gate verdict: `review/verdict_external_pass4_fresh_gpt_2026_05_11.md` + `review/verdict_external_pass5_gate_corA3_gpt_2026_05_12.md` — for understanding v0.8 → v0.9 transition

---

## Notes

This v0.9 cycle was triggered by external pass 4 (fresh GPT) catching real findings that pass 2-3 (Grok manual + Grok Git, same-model) had missed. **Framework lesson recorded**: cross-pass with same model ≠ cross-model independence. Future external review cycles should invoke 2+ distinct models (e.g., GPT + Grok + Claude or Copilot) for genuine independence.

If your verdict identifies new issues not addressed by v0.9, please flag in **Critical issues** for potential v1.0 revision.
