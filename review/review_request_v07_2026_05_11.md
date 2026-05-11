# External Review Request: NTQI1 §8 Addendum v0.7

**Created**: 2026-05-11
**Target reviewer**: external LLM (ChatGPT / Claude / Gemini) — fresh independent reviewer, cross-check pass
**Pass type**: independent external auditor pass (parallel to pass 2 resubmit on same-reviewer track)
**Polish history**: v0.3 → v0.4 → v0.5 → v0.6 internal + v0.7 post external pass 1 surgical fixes

---

## Reviewer briefing

You are conducting an **independent external auditor pass** of NTQI1 §8 Addendum v0.7, a companion document to *Holevo Information for the Uniform Dirichlet-Character Ensemble* (NTQI1 v0.3.3, external-review-ready with 5 prior auditor passes on the main paper).

The addendum's purpose: partially sharpen NTQI1 §8.2's "rigorous error bound is outside the scope of this paper" disclaimer by establishing a **nested Lambert W fixed-point form** for the Hurwitz radius $R_q = 1 - \sigma_0(q, 1)$, with full Banach contraction proof and explicit asymptotic expansion to $O((\log q)^2/q^4)$ conditionally on working assumptions.

The addendum is ~370 lines, ~33 KB, self-contained relative to NTQI1's §8.

### Scope (in)
- Mathematical content: Theorem A.1 (nested fixed-point form) + Theorem A.2 (Banach contraction, conditional on working assumptions $\sigma_0(q,1)$ exists/unique + $T_q < 1$) + Corollary A.3 (asymptotic expansion with $-\gamma_1/q^3$ term) + Corollary A.4 (numerical method) + Definition A.6 + Proposition A.7 ((b)-channel sub-leading) + Remark A.5/A.8
- Numerical evidence: mp.dps = 80–120 across $q \in [3, 10^6]$
- Cross-references to NTQI1 §7 (existence/uniqueness of $\sigma_0(q,1)$) and §8 (Lambert W leading form)

### Out of scope
- Stieltjes/RS conductor law (Phase 1+2 of side-cycle, separate review track)
- Framework-internal unification note (only the public §A.5 "Connection to NTQI1 §6 Taylor tower" is in scope)
- Research artifacts in `sigmaphi/research/p1_section8_addendum/` other than the addendum itself
- Translation status (English only is in scope; Japanese translation deferred)

---

## Specific review questions

For each item, please answer **PASS / PARTIAL / FAIL** with brief justification.

### Q1: Theorem A.1 derivation (nested fixed-point form, §A.1)

The derivation goes: Hurwitz Laurent at $s=1$ → substitute $s = 1 - \delta$ with $\delta = T/L$ → multiply zero condition by $\delta$ to remove $1/\delta$ pole → rearrange to (A.1):
$$T_q\, e^{-T_q} = \frac{1}{q}\left[L + T_q\,\psi(1+1/q) - \sum_{k\ge 1} \frac{T_q^{k+1}}{k!\,L^k}\,\gamma_k(1+1/q)\right].$$

Equivalently (A.2) in Lambert W form $T_q = -W_0(-\tilde L(T_q,q)/q)$.

**Assess**: is the derivation rigorous? Is the convergence claim of the Stieltjes series (absolute convergence for $|T| < L$; rapid convergence for $T \sim L/q$ at $q \ge 3$) correctly justified by Step 2's entire-function argument ($\zeta_H(s,a) - 1/(s-1)$ entire ⇒ Hurwitz Laurent infinite radius)?

### Q2: Theorem A.2 Banach contraction proof (§A.2, 7 steps)

The proof has 7 steps + a conditional hypothesis. Working assumption: $\sigma_0(q, 1) \in (0, 1)$ exists and is unique, and $T_q := (1 - \sigma_0)\log q$ satisfies $T_q < 1$ (verified across $q \in [3, 10^5]$ in Table A.1).

- **Step 1**: Existence of $T_q$ from the working assumption
- **Step 2**: Stieltjes series convergence via entire-function argument
- **Step 3**: Well-definedness of $F$ near $T_q$ (uses $T_q < 1$ from working assumption)
- **Step 4**: General derivative formula (A.4) $F'(T) = F(T)\tilde L'(T)/[\tilde L(T)(1 - F(T))]$ + fixed-point specialization (A.4') $F'(T_q) = e^{T_q}\tilde L'(T_q)/[q(1-T_q)]$
- **Step 5**: Lipschitz bound on $B_q := [T_q - \epsilon_q, T_q + \epsilon_q]$ via continuity of $F'$ on neighborhood
- **Step 6**: $F$ maps $B_q$ to itself
- **Step 7**: Banach fixed-point theorem → unique fixed point + $c_q^n$ convergence

**Assess**: For each step, is the argument rigorous? Specific focus:
- Step 4's distinction between general (A.4) and fixed-point (A.4') derivative forms — is it correctly invoked in Step 5's continuity argument?
- Step 1's working-assumption framing (existence/uniqueness + $T_q < 1$) — appropriate for external publication, with the numerical verification clearly limited to tested range?
- Step 5's Lipschitz $\delta = (1 - |F'(T_q)|)/2$ choice — correctly motivated by Step 4's $F'(T_q) \to -\gamma/q$ asymptotic?

### Q3: Corollary A.3 asymptotic expansion (§A.3)

The asymptotic to $O((\log q)^2/q^4)$:
$$R_q = -\frac{W_0(-\log q/q)}{\log q} - \frac{\gamma}{q^2} + \frac{\zeta(2) + \gamma^2 - \gamma_1 - 3\gamma\log q}{q^3} + O\!\left(\frac{(\log q)^2}{q^4}\right)$$
where $\gamma_1 \approx -0.0728$ is the standard first Stieltjes constant of $\zeta(s)$.

Derivation: 1 iteration of the nested form from $T^{(0)} = -W_0(-L/q)$ with $\tilde L$ truncated at the first Stieltjes term (i.e., keep $\psi$ and $\gamma_1$, drop $\gamma_{k \ge 2}$), then Taylor-expand the Lambert W series.

**Assess**:
- Does the per-channel decomposition (digamma + first Stieltjes truncation + Lambert W Taylor) correctly produce the stated $1/q^3$ coefficient $\zeta(2) + \gamma^2 - \gamma_1 - 3\gamma\log q$?
- Each named contribution in the proof body: $-\gamma/q^2$ (from $-\gamma$ in $\psi$), $+\zeta(2)/q^3$ (from $\zeta(2)/q$ in $\psi$ series), $\gamma^2/q^3$ (self-coupling), $-3\gamma\log q/q^3$ (cross with $W_0$ $x^2$), $-\gamma_1/q^3$ (from first Stieltjes term) — does each derivation step land correctly?
- The remainder $O((\log q)^2/q^4)$ — is the analysis of higher Stieltjes ($\gamma_{k\ge 2}$) tail consistent with this?
- §A.3.1 numerical table: predicted vs observed ratios $1.00031 / 1.00009 / 1.00004$ at $q = 10^5 / 3\times 10^5 / 10^6$ — consistent with the stated asymptotic + next-order $O((\log q)^2/q^4)$?

### Q4: Proposition A.7 ((b)-channel sub-leading, §A.3.2)

Stage A vs Stage B linearization, kernel $D(q)$ + source $N(q)$ with $\beta = 1 + \zeta'(2)/\zeta(2)$:
$$\Delta^{(b)}(q) = R_B - R_A = \frac{\zeta(2)}{q^3} + \frac{3\zeta(2)\log q - 2\gamma\zeta(2) - \zeta(2) - \zeta'(2)}{q^4} + O(\log^2 q/q^5).$$

**Assess**:
- Is the linearization framed correctly? Is the kernel/source decomposition $\mu = N(q)/D(q)$ a valid asymptotic representation of $\Delta^{(b)}$?
- Does the cleanup $\zeta(2)\beta = \zeta(2) + \zeta'(2)$ remove all ambiguity in the $1/q^4$ constant term?
- Remark A.8's "structural reading" — clearly framed as observation only (not theorem)?

### Q5: Numerical verification adequacy

Numerical claims:
- Theorem A.2 contraction: $|F'(T_q)|/(\gamma/q) \to 1$ at $q = 10^5$, measured $1.0002$, mp.dps = 80, $q \in [3, 10^5]$
- Corollary A.3 combined asymptotic: ratio observed/predicted $1.00004$ at $q = 10^6$ (mp.dps = 120) after $\gamma_1$ inclusion
- Cor A.4 numerical method: 3 iterations at mp.dps = 80, $q = 10^5$ yields residual $\sim 10^{-17}$
- Prop A.7: ratio $1.00004$ at $q = 10^6$ (mp.dps = 120)

**Assess**:
- Are precision claims adequately backed by the cited scripts (§A.7)?
- Are mp.dps levels (80–120) appropriate for the digit precision claimed?
- Are tested ranges adequately wide for the asymptotic claims, or is $q \to \infty$ inference overstepping?
- The §A.3.1 numerical comparison note (showing pre-fix vs post-fix predictions) — is the $\gamma_1$ identification supported by the table's $+0.0728$ residual fingerprint?

### Q6: Cross-reference accuracy (to NTQI1 main paper)

The addendum cross-references NTQI1 §7 and §8.

**Assess**:
- Theorem A.2 Step 1 adopts existence/uniqueness as a working assumption with NTQI1 §7 verification cited. Is this circular dependency handling appropriate for external publication?
- Remark A.5's reading guide ("partially sharpens / conditionally replaces") — does this accurately position the addendum relative to the main paper's claims, given the working-assumption framing of Theorem A.2?
- The addendum's reading of NTQI1 §8.2's "outside the scope" disclaimer — correctly identifies what's being filled in vs what remains conditional?

### Q7: Public-release presentation (v0.7 wording)

**Assess** (read for):
- Any framework-internal jargon, undefined symbols, or assumed reader context that wouldn't be appropriate for first-time external readers
- Author line: "(NTQI1 author group)" — neutral?
- §A.5 title ("Connection to NTQI1 §6 Taylor tower") and content — neutral framing, no private vocabulary?
- Version history: free of internal-cycle terminology?

### Q8: Structural overclaim and scope checks

Flag any of the following as overclaims:
- **Banach contraction** claimed for $q \ge 3$ under the working assumption — is the $q \ge 3$ bound + working-assumption framing adequate?
- **Asymptotic $O((\log q)^2/q^4)$**: claimed in Cor A.3 — is the implicit constant addressed, or should it be flagged as "as $q \to \infty$" with implicit constant dependent on Stieltjes uniform bound?
- **Stieltjes uniform bound** $|\gamma_k(1+1/q)| \le 0.073$ ($k=1$), $0.014$ ($k=2$) on $q \in [3, 10^5]$: tested-range or general?
- **Convergence rate $c_q^n$ with $c_q \to \gamma/q$**: any hypotheses missing?
- **Cor A.3 leading correction $-\gamma/q^2$** "after the Lambert-W leading term": properly relativized?
- **Cor A.4 "beats bisection"** (§A.4.2): qualified with "at common precision target and working precision" — sufficient?
- **§A.5 "partially sharpens / conditionally replaces"** (v0.7 softening from earlier "supersedes"): adequately conservative?

---

## Output format

Please provide:

1. **Per-item verdict table** (Q1–Q8: PASS / PARTIAL / FAIL with 1-2 sentence justification per item)
2. **Critical issues** (anything that would block external publication)
3. **Surgical fixes recommended** (small wording / notation fixes; typical auditor-pass scope)
4. **Optional improvements** (nice-to-have)
5. **Overall assessment**: one of {READY / READY_WITH_FIXES / NEEDS_REVISION / NOT_READY}, with one-line justification

---

## Attachments (when sending)

When sending this review request to an LLM reviewer, paste the following along with this file:

### Attachment 1: NTQI1 main paper §8 (context, ~50 lines)
Source: `sigmaphi/papers/publication/ntqi/NTQI1_holevo_dirichlet_en.md` v0.3.3, **Section 8 only** (Lemma 8.1, Theorem 8.2 with "outside the scope" disclaimer, Corollary 8.3, Numerical Verification 8.4 — approximately lines 332–371 of that file).

### Attachment 2: §8 Addendum full text (main artifact, ~370 lines)
Source: `sigmaphi/papers/publication/ntqi/NTQI1_section8_addendum_en.md` v0.7, **entire file**.

### Context-only reference:
NTQI1 §7 establishes the existence of the real Hurwitz zero $\sigma_0(q,1) \in (0,1)$ within tested range $q \in \{3, \ldots, 15\}$ via real-axis bisection (Numerical Finding 7.2). The addendum's Theorem A.2 Step 1 adopts existence/uniqueness as a working assumption with NTQI1 §7 verification cited, for $q \ge 3$ in general; $T_q < 1$ is added to the working assumption with Table A.1 verification across $q \in [3, 10^5]$.

---

## Notes on the polish history

This is an **independent external pass** of v0.7. For context, the addendum has prior history:
- v0.1–v0.3 (2026-05-12): initial drafts with all 5 results in place (Thm A.1 + Thm A.2 + Cor A.3 + Cor A.4 + Prop A.7).
- v0.4 (2026-05-12, internal surgical fixes): 4 fixes — Abstract count, $F'(T_q)$ formula form, working-assumption framing, entire-function convergence argument, $T_q < 1$ initial justification.
- v0.5 (2026-05-12): §A.5.1 connection to NTQI1 §6 Taylor tower added.
- v0.6 (2026-05-12): presentation polish — author line, §A.5.1 title, wording cleanup.
- **v0.7 (2026-05-11)**: post external pass 1 surgical fixes — math fix: $-\gamma_1/q^3$ added to Cor A.3 with remainder softened to $O((\log q)^2/q^4)$ (caught by external auditor; numerically visible as $+0.0728 \approx -\gamma_1$ gap in §A.3.1 table). Plus 8 wording/scope fixes: Step 4 derivative split, Step 3 working-assumption framing, §A.5 "supersedes" softening, etc. Math content otherwise unchanged from v0.6.

If your verdict identifies any new issues not addressed by v0.7's surgical fixes, please flag them in **Critical issues** for potential v0.8 revision.
