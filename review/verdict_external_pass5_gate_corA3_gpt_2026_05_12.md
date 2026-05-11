---
title: External Pass 5 Gate Verdict (fresh GPT, Cor A.3 proof rewrite only) — NTQI1 §8 Addendum v0.9 Patch A
date: 2026-05-12
reviewer: external LLM (GPT, focused single-point gate on Patch A)
target: NTQI1_section8_addendum_en.md v0.9 Patch A — Cor A.3 proof body only
verdict: PASS
sibling_files: verdict_external_pass4_fresh_gpt_2026_05_11.md
---

# External Pass 5 (Gate, GPT on Patch A): Cor A.3 Proof Rewrite — PASS

**Overall**: **PASS**.

**Scope**: single-point review of the Cor A.3 proof body rewrite (v0.8 → v0.9 Patch A) responding to pass 4 Finding 1 ($\gamma^2$ requires fixed-point matching, not single Picard iteration). Formula (A.3) unchanged; only proof derivation method revised.

---

## Reviewer's verdict (verbatim)

> Verdict: PASS
>
> はい、この rewritten Cor A.3 proof は $\gamma^2/q^3$ 項を正しく justify できています。ポイントだった「1 Picard iteration では出ない」「fixed-point coefficient matching では $t_2 = L^2 - \gamma L$ が $\eta^3$ 式の $-\gamma t_2$ に入って $\gamma^2 L$ を生む」が、明示的かつ数式として整合しています。
>
> 係数照合も正しいです: $t_3 - 2 t_1 t_2 + t_1^3/2 = -\gamma t_2 + \zeta(2) t_1 - \gamma_1 t_1^2/L$ に $t_1 = L$, $t_2 = L^2 - \gamma L$ を入れると、$t_3 = (3/2) L^3 - 3\gamma L^2 + L(\gamma^2 + \zeta(2) - \gamma_1)$。Finding 1 はこれで閉じてよいです。

---

## Non-blocker (recorded for Patch B)

GPT noted one optional wording polish:
> Tail paragraph の `uniformly convergent Stieltjes generating expansion` は少し強い言い方。最終稿では "on the stated compact parameter range" などを残しておくとさらに安全。

This is a non-blocker for the gate but will be incorporated in Patch B v0.9 bundle.

---

## Gate outcome

Patch A (Cor A.3 proof rewrite) is **APPROVED** for v0.9. Finding 1 is **closed**.

Proceed with Patch B (Findings 2, 4, 5 + non-blocker wording soften) to complete v0.9 cycle.
