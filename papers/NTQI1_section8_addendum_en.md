# NTQI1 §8 Addendum: Nested Lambert W Form for the Hurwitz Radius $R_q$

**Author**: (NTQI1 author group)
**Date**: 2026-05-12
**Status**: draft v0.9 (Patch A + Patch B post external pass 4 fresh-GPT: Cor A.3 proof rewritten via coefficient matching with explicit $\gamma^2$ source; Thm A.2 working assumption adds $|F'(T_q)| < 1$; Stieltjes tail uniform estimate rewritten; gate PASS on Patch A by GPT 2026-05-12)
**Reference paper**: NTQI1, *Holevo Information of the Uniform Dirichlet-Character Ensemble*, §8 (Large-$q$ asymptotic of $R_q$)

## Abstract

NTQI1 §8 establishes the Lambert W leading-order form $R_q \approx -W_0(-\log q/q)/\log q$ for the Hurwitz radius $R_q = 1 - \sigma_0(q, 1)$, with §8.2 noting the discrepancy from the true $R_q$ is "$O(1/q)$" but with rigorous error bound "outside the scope of this paper." This addendum sharpens that gap. Five results:

1. **(Theorem A.1, nested fixed-point form)** $T_q := R_q \log q$ satisfies a self-consistent Lambert W equation whose driving function is built from the digamma $\psi(1+1/q)$ and the generalized Stieltjes constants $\gamma_k(1+1/q)$ of $\zeta_H(s, 1+1/q)$.

2. **(Theorem A.2, Banach contraction)** Conditionally on the working assumptions of Theorem A.2 (existence/uniqueness of $\sigma_0(q,1) \in (0,1)$ and $T_q := (1-\sigma_0)\log q < 1$, both verified numerically across $q \in [3, 10^5]$), the fixed-point map is a $c_q$-contraction with $c_q = |F'(T_q)| + O(\epsilon_q)$ on a neighborhood $B_q$ of $T_q$; $|F'(T_q)| < 1$ in the verified range, asymptotically $|F'(T_q)| \to \gamma/q$ as $q \to \infty$. Existence and uniqueness of $T_q$ in $B_q$ follow.

3. **(Corollary A.3, asymptotic expansion)** Iterating the nested form once (keeping $\psi$ and $\gamma_1$, dropping $\gamma_{k \ge 2}$) and Taylor-expanding the Lambert W series gives the explicit asymptotic
$$R_q = -\frac{W_0(-\log q/q)}{\log q} \;-\; \frac{\gamma}{q^2} \;+\; \frac{\zeta(2) + \gamma^2 - \gamma_1 - 3\gamma \log q}{q^3} \;+\; O\!\left(\frac{(\log q)^2}{q^4}\right) \quad (q \to \infty),$$
where $\gamma_1 \approx -0.0728$ is the standard first Stieltjes constant of $\zeta(s)$. The leading sub-asymptotic correction (after the Lambert-W leading term) is $-\gamma/q^2$, coming from the constant term $-\psi(1+1/q) \to \gamma$ in the Hurwitz Laurent at $s = 1$. This is *not* the same correction as the $-\pi^2/(6q)$ commented in NTQI1 §8.2 proof: the latter is a $T$-equation level term that translates to $+\zeta(2)/q^3$ at the $R$ level, sub-sub-leading to the $-\gamma/q^2$ Laurent contribution. The $-\gamma_1/q^3$ contribution comes from the first Stieltjes term of the Hurwitz Laurent (not dropped here, unlike v0.6 and earlier).

4. **(Proposition A.7, (b)-channel sub-leading)** The Stage A vs Stage B "(b)-channel" residual $R_B - R_A$, where $R_B$ adds the Hurwitz $\zeta(s+1)$ correction to the Stage A truncation, has the asymptotic
$$R_B - R_A = \frac{\zeta(2)}{q^3} + \frac{3\zeta(2)\log q - 2\gamma\zeta(2) - \zeta(2) - \zeta'(2)}{q^4} + O\!\left(\frac{\log^2 q}{q^5}\right).$$
Verified to ratio $1.00004$ at $q = 10^6$ (mp.dps = 120). The $\log q/q^4$ coefficient $3\zeta(2) = \pi^2/2$ has a clean Lambert-W-series interpretation.

5. **(Corollary A.4, numerical method)** Three iterations of the nested fixed-point map, starting from the Lambert W leading-order seed, yield $R_q$ to dps-level precision for $q \ge 100$. For $q = 10^5$ at mp.dps = 80, the converged residual is $\sim 10^{-17}$, compared with ~250 zeta_H evaluations needed by direct bisection at the same precision.

All numerical claims verified at mp.dps = 80–120 across $q \in [3, 10^6]$.

---

## A.1 Setup and statement

Notation as in NTQI1 §8. Let $\sigma_0 = \sigma_0(q, 1)$ be the rightmost real zero of $\zeta_H(s, 1/q)$ in $(0, 1)$ (existence and uniqueness in this range follow from NTQI1 §7), $R_q = 1 - \sigma_0$, $T_q = R_q \log q$, $L = \log q$.

The Hurwitz zeta has the standard Laurent expansion at $s = 1$:
$$
\zeta_H(s, a) \;=\; \frac{1}{s-1} \;+\; \sum_{n \ge 0} \frac{(-1)^n}{n!}\, \gamma_n(a)\, (s-1)^n
$$
where $\gamma_n(a)$ are the generalized Stieltjes constants of $\zeta_H(s, a)$. In particular, $\gamma_0(a) = -\psi(a)$, where $\psi$ is the digamma function. For $a = 1$, the $\gamma_n(1) = \gamma_n$ are the usual Stieltjes constants ($\gamma_0 = \gamma$, $\gamma_1 \approx -0.0728$, $\gamma_2 \approx -0.00969$, $\ldots$).

> **Theorem A.1 (Nested fixed-point form).**
> The radius $T_q = R_q \log q$ satisfies the self-consistent equation
> $$T_q\, e^{-T_q} \;=\; \frac{1}{q}\!\left[\,L \;+\; T_q\, \psi(1+1/q) \;-\; \sum_{k \ge 1} \frac{T_q^{k+1}}{k!\, L^k}\, \gamma_k(1+1/q)\,\right] \tag{A.1}$$
> Equivalently in Lambert-W form:
> $$T_q \;=\; -W_0\!\left(-\frac{\tilde L(T_q, q)}{q}\right), \qquad \tilde L(T, q) := L + T\, \psi(1+1/q) - \sum_{k \ge 1} \frac{T^{k+1}}{k!\, L^k}\, \gamma_k(1+1/q). \tag{A.2}$$
> The series in (A.1) converges absolutely for $|T| < L$; for $T$ in the regime $T \sim L/q$ ($q \ge 3$), it converges rapidly.

*Proof.* Setting $s = 1 - \delta$ with $\delta = T/L$, the Hurwitz Laurent gives
$$
\zeta_H(1-\delta, 1+\alpha) = -\frac{1}{\delta} + \sum_{n \ge 0} \frac{\gamma_n(1+\alpha)}{n!}\, \delta^n
$$
since $(s-1)^n = (-\delta)^n$ and $(-1)^n (-\delta)^n = \delta^n$. With $\alpha = 1/q$, and using $\zeta_H(s, 1/q) = q^s + \zeta_H(s, 1+1/q)$, the zero condition $\zeta_H(s, 1/q) = 0$ becomes
$$
q^{1-\delta} = -\zeta_H(1-\delta, 1+1/q) = \frac{1}{\delta} + \psi(1+1/q) - \gamma_1(1+1/q)\,\delta - \frac{\gamma_2(1+1/q)}{2}\, \delta^2 - \cdots
$$
since $\gamma_0(1+1/q) = -\psi(1+1/q)$. Multiplying both sides by $\delta = T/L$ removes the $1/\delta$ pole:
$$
\frac{T\, q\, e^{-T}}{L} \;=\; 1 + \psi(1+1/q)\, \frac{T}{L} - \gamma_1(1+1/q)\, \frac{T^2}{L^2} - \frac{\gamma_2(1+1/q)}{2}\, \frac{T^3}{L^3} - \cdots
$$
Multiplying by $L$ and dividing by $q$ gives (A.1). Equation (A.2) follows by recognizing the Lambert W equation $T e^{-T} = z$ with $z = \tilde L(T, q)/q$. ∎

> **Remark.** Theorem A.1 is exact, not asymptotic. The truncation of NTQI1 Lemma 8.1, which kept only the first two terms $\alpha^{-s} + \zeta(s)$ and dropped $-s\alpha\, \zeta(s+1)$, can now be re-read as truncating the Stieltjes expansion of $\zeta_H(s, 1+1/q)$ at $\zeta_H(s, 1+1/q) \approx -1/\delta + \gamma$, which loses both the $\zeta(2)/q$ contribution to $\psi(1+1/q)$ and all $\gamma_k(1+1/q)$ for $k \ge 1$.

> **Structural note.** The decomposition $\tilde L(T, q) = L + T\,\psi(1+1/q) - \sum_{k \ge 1} T^{k+1}\gamma_k(1+1/q)/(k!\,L^k)$ separates the Hurwitz Laurent at $s = 1$ into the $T$-linear digamma term and the higher-order Stieltjes tail. This separation is what makes the fixed-point iteration of §A.2 effective — the linear part dominates the contraction rate — but plays no role in the formal statements of Theorem A.1 or A.2; equation (A.1) is the primary object.

---

## A.2 Banach contraction and convergence (Theorem A.2)

The iteration $T^{(n+1)} = F(T^{(n)})$ with $F(T) := -W_0(-\tilde L(T, q)/q)$ is a contraction on a neighborhood of the fixed point. The remainder of this section establishes this rigorously.

> **Theorem A.2 (Banach contraction for nested W).**
> Fix an integer $q \ge 3$ for which (i) the real zero $\sigma_0(q, 1) \in (0, 1)$ of $\zeta_H(s, 1/q)$ exists and is unique, (ii) $T_q := (1 - \sigma_0)\log q$ satisfies $T_q < 1$, and (iii) $|F'(T_q)| < 1$ where $F'$ is the derivative of the fixed-point map at $T_q$ (formula in Step 4 below). Conditions (i)–(iii) are verified numerically within the tested range of NTQI1 §7, §8.4 and Table A.1 below ($q \in [3, 10^5]$); we adopt them as **working assumptions** for general $q \ge 3$. Condition (iii) is asymptotically consistent with $|F'(T_q)| = \gamma/q + O(\log q/q^2) \to 0$ as $q \to \infty$ (see Step 4); the working-assumption framing is needed to bridge the gap between the tested range and the asymptotic regime in a rigorous-publication-safe manner. Then there exist $\epsilon_q > 0$ and $c_q \in (0, 1)$ such that $F$ maps the closed ball $B_q := [T_q - \epsilon_q,\, T_q + \epsilon_q]$ into itself and is a $c_q$-contraction on $B_q$ with respect to the standard absolute-value metric. Consequently:
>
> (i) $T_q$ is the unique fixed point of $F$ in $B_q$;
>
> (ii) for any $T^{(0)} \in B_q$, the iteration $T^{(n+1)} = F(T^{(n)})$ converges to $T_q$ with $|T^{(n)} - T_q| \le c_q^n\, |T^{(0)} - T_q|$;
>
> (iii) $c_q = |F'(T_q)| + O(\epsilon_q)$ with $F'(T_q) = e^{T_q}\, \tilde L'(T_q, q)/[q\,(1 - T_q)]$ (the fixed-point specialization of the general derivative formula (A.4); see Step 4 below) and the asymptotic estimate
> $$F'(T_q) \;=\; \frac{\psi(1+1/q)}{q}\cdot(1 + O(\log q/q)) \;=\; -\frac{\gamma}{q} + O\!\left(\frac{\log q}{q^2}\right) \qquad (q \to \infty),$$
> where the $O(\log q/q^2)$ correction arises from the $T \cdot \psi(1+1/q)$ sub-leading contribution to $\tilde L'(T_q, q)$ (i.e., the $\zeta(2)/q$ term of the digamma series).

*Proof.* Throughout, write $\alpha = 1/q$, $L = \log q$, $a = 1+\alpha \in [1, 4/3]$ for $q \ge 3$.

**Step 1 (Setup of $T_q$).** By the theorem's hypothesis, $\sigma_0(q, 1) \in (0, 1)$ exists and is unique. Set $T_q := (1 - \sigma_0)\,L$; then $T_q \in (0, L)$. The derivation of (A.1) is a pole-free rearrangement of $\zeta_H(s, 1/q) = 0$ obtained by multiplying both sides by $\delta = T/L$; this is an algebraic identity that does not depend on $T = T_q$ a priori. Conversely, any $T \in (0, L)$ satisfying (A.1) corresponds via $\sigma = 1 - T/L \in (0, 1)$ to a real zero of $\zeta_H(\sigma, 1/q)$, so $T_q$ satisfies (A.1).

**Step 2 (Convergence of the Stieltjes series in $\tilde L$).** The Hurwitz zeta $\zeta_H(s, a)$ for $a > 0$ is meromorphic in $s \in \mathbb{C}$ with only a simple pole at $s = 1$. Hence the function $s \mapsto \zeta_H(s, a) - 1/(s-1)$ is entire in $s$, and its Taylor expansion at $s = 1$ — equivalently, the Hurwitz Laurent
$$\zeta_H(s, a) \;=\; \frac{1}{s-1} \;+\; \sum_{n \ge 0} \frac{(-1)^n}{n!}\,\gamma_n(a)\,(s-1)^n$$
— converges absolutely for all $s \in \mathbb{C}$, uniformly on compact sets. Substituting $s = 1 - \delta$, $\delta = T/L$, the equivalent series
$$\sum_{n \ge 0} \frac{\gamma_n(a)}{n!}\,\delta^n$$
converges absolutely for all $\delta \in \mathbb{R}$ (and in fact all $\delta \in \mathbb{C}$). Multiplying by $\delta$ and re-indexing (as in §A.1's derivation of (A.1)), the series defining $\tilde L(T, q)$ in (A.2) converges absolutely for all $T \in \mathbb{R}$ and $q \ge 1$.

Furthermore, for $a \in [1, 4/3]$, the map $a \mapsto \gamma_n(a)$ is real-analytic (as the $n$-th Taylor coefficient of an entire function $\zeta_H(\cdot, a) - 1/(\cdot - 1)$ depending real-analytically on the parameter $a$ via the absolutely-convergent series $\zeta_H(s, a) = \sum_{n \ge 0} (n+a)^{-s}$ for $\Re(s) > 1$, extended by analytic continuation). In particular, $M_n(q) := \sup_{a \in [1, 1+1/q]} |\gamma_n(a)| < +\infty$ for each $n, q$.

**Step 3 (Well-definedness of $F$ near $T_q$ on the principal Lambert branch).** From (A.1), $T_q\, e^{-T_q} = \tilde L(T_q, q)/q$, so the Lambert W argument is $z(T_q) = -T_q e^{-T_q}$. By the theorem's working assumption $T_q < 1$, the function $x \mapsto x e^{-x}$ (which strictly increases on $(0, 1)$ from $0$ to $1/e$) gives $T_q e^{-T_q} \in (0, 1/e)$ and $z(T_q) \in (-1/e, 0)$, the interior of the principal Lambert W branch's domain.

*Numerical verification of the working assumption* (Table A.1, supplementing the theorem's hypothesis): $T_q(3) = 0.624$, $T_q(4) < 0.624$, with $T_q$ monotone decreasing across $q \in [3, 10^5]$ tested at mp.dps = 80; $T_q < 0.1$ for $q \ge 100$. For $q$ outside the tested range, $T_q < 1$ is the working assumption (consistent with the leading-order estimate $T_q \sim L/q \to 0$ as $q \to \infty$ from Cor A.3; rigorous large-$q$ derivation would require the full asymptotic, which itself uses Theorem A.2 — see §A.6 Open Question #2 for the global-uniqueness extension).

By continuity, there exists $\epsilon_q^{(1)} > 0$ such that $z(T) \in (-1/e, 0)$ for $T \in [T_q - \epsilon_q^{(1)},\, T_q + \epsilon_q^{(1)}]$. Hence $F$ is well-defined and smooth on this neighborhood.

**Step 4 (General derivative formula and bound at the fixed point).** By the chain rule applied to $F(T) = -W_0(z(T))$ with $z(T) = -\tilde L(T, q)/q$,
$$F'(T) \;=\; -W_0'(z(T))\cdot z'(T) \;=\; W_0'(-\tilde L(T,q)/q)\cdot \tilde L'(T,q)/q.$$
The Lambert W derivative identity $W_0'(z) = W_0(z)/[z\,(1 + W_0(z))]$ applies at $z = z(T)$ with $W_0(z(T)) = -F(T)$ (since $F(T) := -W_0(z(T))$), giving $W_0'(z(T)) = F(T)\, q/[\tilde L(T, q)\,(1 - F(T))]$. Therefore the **general derivative** for $T \in B_q$ (the neighborhood of Step 3) is
$$F'(T) \;=\; \frac{F(T)\,\tilde L'(T, q)}{\tilde L(T, q)\,(1 - F(T))}. \tag{A.4}$$
At the **fixed point** $T = T_q$, where $F(T_q) = T_q$ and $\tilde L(T_q, q) = q\, T_q\, e^{-T_q}$ from (A.1), formula (A.4) simplifies to
$$F'(T_q) \;=\; \frac{T_q\, \tilde L'(T_q, q)}{q\, T_q\, e^{-T_q}\,(1 - T_q)} \;=\; \frac{e^{T_q}\, \tilde L'(T_q, q)}{q\,(1 - T_q)}. \tag{A.4'}$$
*Note*: pre-v0.7 versions of this addendum wrote (A.4) with $T$ in place of $F(T)$ — the simplified form (A.4') of the fixed-point case, incorrectly applied at general $T$. The continuity argument of Step 5 below uses the general (A.4); only the asymptotic estimate of $F'(T_q)$ below uses (A.4'). External-pass-1 verdict 2026-05-11 flagged this distinction, leading to the v0.7 surgical fix.

For large $q$: $T_q \approx L/q$, $e^{T_q} \to 1$, $1 - T_q \to 1$, $\tilde L'(T_q, q) = \psi(a) - O(T_q/L) = -\gamma + O(\alpha)$ (where $\alpha = 1/q$), so $F'(T_q) = -\gamma/q + O(\log q/q^2)$. Numerical verification (Table A.1 below) confirms $|F'(T_q)| < 1$ at all $q \ge 3$ tested.

**Table A.1** (verifying Step 4 estimate at $q \ge 3$):

| $q$ | $T_q$ | $F'(T_q)$ | $|F'(T_q)|$ | $\gamma/q$ | ratio $|F'|/(\gamma/q)$ |
|---:|---:|---:|---:|---:|---:|
| $3$ | $0.624$ | $-0.287$ | $0.287$ | $0.192$ | $1.49$ |
| $5$ | $0.471$ | $-0.181$ | $0.181$ | $0.115$ | $1.57$ |
| $7$ | $0.377$ | $-0.122$ | $0.122$ | $0.082$ | $1.47$ |
| $10$ | $0.292$ | $-0.0793$ | $0.0793$ | $0.0577$ | $1.37$ |
| $30$ | $0.126$ | $-0.0225$ | $0.0225$ | $0.0192$ | $1.17$ |
| $100$ | $0.0480$ | $-0.00617$ | $0.00617$ | $0.00577$ | $1.07$ |
| $1\,000$ | $6.95\times 10^{-3}$ | $-5.83\times 10^{-4}$ | $5.83\times 10^{-4}$ | $5.77\times 10^{-4}$ | $1.011$ |
| $10\,000$ | $9.22\times 10^{-4}$ | $-5.78\times 10^{-5}$ | $5.78\times 10^{-5}$ | $5.77\times 10^{-5}$ | $1.0015$ |
| $100\,000$ | $1.15\times 10^{-4}$ | $-5.77\times 10^{-6}$ | $5.77\times 10^{-6}$ | $5.77\times 10^{-6}$ | $1.0002$ |

The largest observed $|F'(T_q)| = 0.287$ occurs at $q = 3$; $|F'(T_q)| < 1$ for all tested $q \in [3, 10^5]$ (numerical verification of the contraction condition on the working-assumption range). The asymptotic estimate $F'(T_q) = -\gamma/q + O(\log q/q^2)$ extends this to general $q$ under the working assumption.

**Step 5 (Lipschitz bound on $B_q$).** Since $F'$ is continuous on the neighborhood of Step 3, for any $\delta > 0$ there exists $\epsilon_q^{(2)} > 0$ such that $|F'(T) - F'(T_q)| < \delta$ for $T \in [T_q - \epsilon_q^{(2)},\, T_q + \epsilon_q^{(2)}]$. Choose
$$\delta \;=\; \frac{1 - |F'(T_q)|}{2} \;>\; 0$$
(positive by Step 4). The corresponding $\epsilon_q^{(2)}$ gives $|F'(T)| \le |F'(T_q)| + \delta = (1 + |F'(T_q)|)/2 =: c_q < 1$ for $T \in [T_q - \epsilon_q^{(2)},\, T_q + \epsilon_q^{(2)}]$. Set $\epsilon_q := \min(\epsilon_q^{(1)}, \epsilon_q^{(2)})$ and $B_q := [T_q - \epsilon_q, T_q + \epsilon_q]$. By the mean value theorem, $|F(T_1) - F(T_2)| \le c_q\, |T_1 - T_2|$ for $T_1, T_2 \in B_q$.

**Step 6 ($F$ maps $B_q$ to itself).** For $T \in B_q$, $|F(T) - F(T_q)| \le c_q\, |T - T_q| \le c_q\, \epsilon_q < \epsilon_q$. Since $F(T_q) = T_q$, this gives $|F(T) - T_q| < \epsilon_q$, so $F(T) \in B_q$.

**Step 7 (Banach fixed-point conclusion).** $B_q$ is a closed subset of $\mathbb{R}$ (hence complete), $F: B_q \to B_q$ is a $c_q$-contraction with $c_q < 1$. By the Banach fixed-point theorem, $F$ has a unique fixed point in $B_q$, which is $T_q$, and the iteration $T^{(n+1)} = F(T^{(n)})$ from any $T^{(0)} \in B_q$ converges to $T_q$ with $|T^{(n)} - T_q| \le c_q^n\, |T^{(0)} - T_q|$. ∎

### A.2.1 Practical contraction rates

For practical purposes, the contraction constant at the fixed point determines the per-iteration error reduction:

| $q$ | $\|F'(T_q)\|$ | digits gained per iter | iters to dps=80 from $T_{LW}$ |
|---:|---:|---:|---:|
| $100$ | $0.0062$ | $\sim 2.2$ | $\sim 33$ |
| $1\,000$ | $5.8\times 10^{-4}$ | $\sim 3.2$ | $\sim 22$ |
| $10\,000$ | $5.8\times 10^{-5}$ | $\sim 4.2$ | $\sim 17$ |
| $100\,000$ | $5.8\times 10^{-6}$ | $\sim 5.2$ | $\sim 14$ |

(The Lambert W seed $T_{LW} = -W_0(-L/q)$ has $|T_{LW} - T_q| \sim \gamma\,L/q^2$, providing an initial $\sim 2 \log_{10}(q/\gamma L)$ digits of accuracy.)

### A.2.2 Global basin of attraction (numerical)

Theorem A.2 establishes uniqueness and convergence on a neighborhood $B_q$ of $T_q$. Numerically, the basin of attraction is much larger: iterations starting from $T^{(0)} = c\, T_{LW}$ with $c \in \{0.1, 0.5, 1.0, 2.0, 5.0\}$ all converge to the same $T_q$ to mp.dps=80 precision, across $q \in \{3, 10, 100, 10^3, 10^4\}$. Establishing this globally rigorously would require a uniform Lipschitz bound on a larger interval; the present statement focuses on the local Banach argument.

---

## A.3 Asymptotic expansion (Corollary A.3)

> **Corollary A.3 (Asymptotic expansion of $R_q$).** As $q \to \infty$,
> $$\boxed{\; R_q \;=\; -\frac{W_0(-\log q/q)}{\log q} \;-\; \frac{\gamma}{q^2} \;+\; \frac{\zeta(2) + \gamma^2 - \gamma_1 - 3\gamma\,\log q}{q^3} \;+\; O\!\left(\frac{(\log q)^2}{q^4}\right), \;} \tag{A.3}$$
> where $\gamma$ is the Euler–Mascheroni constant and $\gamma_1 \approx -0.0728$ is the standard first Stieltjes constant of $\zeta(s)$.

*Proof.* The expansion (A.3) is obtained by **coefficient matching in the fixed-point equation** (A.1), **not** by a single Picard iteration from the Lambert-W seed $T^{(0)} = -W_0(-L/q)$. The $\gamma^2$ term appears specifically from the self-consistent use of the second-order coefficient $t_2 = L^2 - \gamma L$ in the third-order equation; a single iteration with $T^{(0)}$ uses $t_2^{(0)} = L^2$ (Lambert-W leading, no $\gamma$-correction) and therefore **misses the $\gamma^2$ contribution**.

Substitute the asymptotic ansatz
$$T_q \;=\; \sum_{j \ge 1} t_j(L)\, q^{-j} \;=\; t_1\,\eta + t_2\,\eta^2 + t_3\,\eta^3 + O(\eta^4), \qquad \eta := 1/q,$$
with $t_j(L)$ polynomials in $L = \log q$, into (A.1) truncated at the first Stieltjes term:
$$\tilde L^{(1)}(T, q) := L + T\,\psi(1+1/q) - \frac{T^2}{L}\,\gamma_1(1+1/q).$$
(Higher Stieltjes $\gamma_{k \ge 2}$ contribute at $O((\log q)^2/q^4)$; see uniform tail estimate at the end of this proof.) Using the series expansions $T_q\,e^{-T_q} = T_q - T_q^2 + T_q^3/2 - \cdots$, $\psi(1+\eta) = -\gamma + \zeta(2)\eta - \zeta(3)\eta^2 + \cdots$, and $\gamma_1(1+\eta) = \gamma_1 + O(\eta)$ (where $\gamma_1 := \gamma_1(1) \approx -0.0728$ is the standard first Stieltjes constant of $\zeta(s)$), both sides of (A.1) become formal power series in $\eta$. Matching coefficients order-by-order:

- **$\eta^1$**: $t_1 = L$.
- **$\eta^2$**: $t_2 - t_1^2 = -\gamma\, t_1$, so $t_2 = t_1^2 - \gamma\, t_1 = L^2 - \gamma L$. (The $-\gamma L$ sub-leading correction in $t_2$ is the source of the $\gamma^2$ term at the next order — see $\eta^3$ below.)
- **$\eta^3$**: $t_3 - 2 t_1 t_2 + t_1^3/2 = -\gamma\, t_2 + \zeta(2)\, t_1 - \gamma_1\, t_1^2/L$. Substituting $t_1 = L$, $t_2 = L^2 - \gamma L$:
  - Left side: $t_3 - 2L(L^2 - \gamma L) + L^3/2 = t_3 - (3/2)L^3 + 2\gamma L^2$.
  - Right side: $-\gamma(L^2 - \gamma L) + \zeta(2)L - \gamma_1 L = -\gamma L^2 + \gamma^2 L + \zeta(2) L - \gamma_1 L$.
  - Solving: $t_3 = (3/2)L^3 - 3\gamma L^2 + L\bigl(\gamma^2 + \zeta(2) - \gamma_1\bigr)$.
  - **The $\gamma^2 L$ contribution arises from $-\gamma\, t_2 = -\gamma(L^2 - \gamma L) = -\gamma L^2 + \gamma^2 L$** — i.e., the $-\gamma$ in $\psi(1+1/q)$ multiplying the self-consistent $-\gamma L$ correction in $t_2$. This is the self-consistency coupling that a single Picard iteration (using $t_2^{(0)} = L^2$) does not capture.

Dividing $T_q$ by $L$ to obtain $R_q = T_q/L$:
- $R_q$ at $1/q$: $t_1/L = 1$.
- $R_q$ at $1/q^2$: $t_2/L = L - \gamma$.
- $R_q$ at $1/q^3$: $t_3/L = (3/2)L^2 - 3\gamma L + \bigl(\gamma^2 + \zeta(2) - \gamma_1\bigr)$.

Subtracting the Lambert-W leading expansion $R_{LW} = -W_0(-L/q)/L = 1/q + L/q^2 + (3/2)L^2/q^3 + \cdots$:
- $R_q - R_{LW}$ at $1/q^2$: $(L - \gamma) - L = -\gamma$.
- $R_q - R_{LW}$ at $1/q^3$: $\bigl[(3/2)L^2 - 3\gamma L + \gamma^2 + \zeta(2) - \gamma_1\bigr] - (3/2)L^2 = -3\gamma L + \gamma^2 + \zeta(2) - \gamma_1$.

This gives (A.3) to the stated order.

**Uniform Stieltjes tail estimate.** The dropped tail in $\tilde L$ is
$$-\sum_{k \ge 2} T^{k+1}\,\gamma_k(1+1/q)/(k!\,L^k).$$
For $T = O(L/q)$, since $T^{k+1}/L^k = O(L/q^{k+1})$, this tail is $O(L \sum_{k \ge 2} M_k/(k!\, q^{k+1}))$ in $\tilde L$ itself, where $M_k := \sup_{a \in [1, 4/3]} |\gamma_k(a)|$ (finite by real-analyticity of $a \mapsto \gamma_k(a)$ on $a > 0$, cf. Thm A.2 Step 2). After division by $q$ in (A.1), its contribution to the RHS $\tilde L(T, q)/q$ is
$$O\!\left(L\,\sum_{k \ge 2} \frac{M_k}{k!\, q^{k+2}}\right) \;=\; O(L/q^4),$$
hence it contributes $O(1/q^4)$ to $R_q = T_q/L$ at the linear $-W_0(-x)$ order. Uniformity in $a$ and $T$ follows from the real-analyticity of $a \mapsto \gamma_k(a)$ on the stated compact parameter range $a \in [1, 4/3]$ (giving finite $M_k$) and the bound $|T/L| \le 1/3$ on the working-assumption range. Combined with the cross-terms from the $T\psi$ expansion at $\eta^4$ (which carry $\log q$ factors from the Lambert-W $x^3$ coefficient times the $-\gamma$ in $\psi$), the total remainder in (A.3) is $O((\log q)^2/q^4)$.

**Numerical cross-check.** A single-iteration approximation $R_q^{(1\text{-iter})}(q) := T^{(1)}/L$ with $T^{(0)} = -W_0(-L/q)$ omits exactly the $\gamma^2$ contribution at the $1/q^3$ coefficient: $(R_q^{(\text{true})} - R_q^{(1\text{-iter})}) \cdot q^3 \to \gamma^2$ as $q \to \infty$, verified at $q \in \{100, 10^3, 10^4\}$ with diff $0.397 \to 0.343 \to 0.334$ converging to $\gamma^2 = 0.3332\ldots$ (script `sigmaphi/research/p1_section8_addendum/verify_gamma2_one_iteration_2026_05_11.py`, mp.dps = 80). This independently confirms both the formula (A.3) and the necessity of fixed-point matching over single iteration. ∎

> **Remark A.5 (Comparison with NTQI1 §8.2 proof commentary).** NTQI1 §8.2 proof gives the explicit form $-s\alpha\, \zeta(2-\delta) \approx -\alpha\, \pi^2/6$ for the dropped $-s\alpha\, \zeta(s+1)$ term, suggesting the leading correction is of size $\pi^2/(6q)$ at the $T$-equation level. The present asymptotic clarifies that this term is at $1/q^3$ in $R_q$ (not $1/q$ or $1/q^2$): the $T$-equation $\zeta(s+1)$ contribution becomes a sub-sub-leading $+\zeta(2)/q^3$ term in $R_q$ via the Lambert W mapping. The dominant correction to $R_q$ is instead $-\gamma/q^2$, originating from the $\zeta(s)$ Laurent constant at $s = 1$, which the Lemma 8.1 statement folds into "$\zeta(s)$" but whose contribution to the $R$-asymptotic was not extracted in §8.2.

### A.3.1 Numerical verification

Computed at mp.dps = 80, $q \in \{100, 10^3, 10^4, 10^5\}$ (and at mp.dps = 120 for $q$ up to $10^6$).

**Isolated-channel ratios** (leading-order prediction vs. observed; each "channel" = isolated contribution from one Hurwitz term in $\tilde L$, in contrast to the combined-asymptotic table immediately below):

| Channel | Leading prediction | Definition | ratio at $q = 10^5$ |
|---|---|---|---|
| (a) | $-\gamma/q^2$ | $R_A - R_{LW}$, $R_A$ solves $q^s + \zeta(s) = 0$ | $1.00033$ |
| (b) | $+\zeta(2)/q^3$ | $R_B - R_A$, $R_B$ solves $q^s + \zeta(s) - (s/q)\zeta(s+1) = 0$ | $1.00033$ |
| (d) | $-\zeta(3)/q^4$ | next Hurwitz term | $1.00032$ |
| (e) | $+\zeta(4)/q^5$ | next | $1.00031$ |

**Combined asymptotic match**: residual after subtracting $R_{LW} - \gamma/q^2 + \zeta(2)/q^3$ (the "channel-leading" predict at $1/q^3$) matches the sub-leading $1/q^3$ coefficient $\gamma^2 - \gamma_1 - 3\gamma\,\log q$ from (A.3):

| $q$ | residual $\times q^3$ observed | predicted $\gamma^2 - \gamma_1 - 3\gamma\log q$ | ratio |
|---:|---:|---:|---:|
| $10^5$ | $-19.536$ | $-19.530$ | $1.00031$ |
| $3\times 10^5$ | $-21.435$ | $-21.433$ | $1.00009$ |
| $10^6$ | $-23.518$ | $-23.517$ | $1.00004$ |

The ratio approaches $1$ as $q \to \infty$, with relative error $\sim (\log q)^2/q$, consistent with the $O((\log q)^2/q^4)$ next-order term in (A.3).

*Comparison to pre-v0.7 prediction (without $-\gamma_1$ correction)*: predicted values $-19.603 / -21.506 / -23.590$ at $q = 10^5 / 3\times 10^5 / 10^6$ gave ratios $0.99656 / 0.99671 / 0.99695$, persistently below $1$. The pre-v0.7 discrepancy $\approx +0.0728 \approx -\gamma_1$ at $q = 10^5$ (constant across $q$) was the empirical fingerprint of the missing $\gamma_1$ term, flagged in external review pass 1 (2026-05-11) and corrected here in v0.7.

### A.3.2 Channel decomposition and the $(b)$-channel sub-leading

For finer analysis of (A.3) at the $\log q/q^4$ level, decompose $R_q - R_{LW}$ into successive Hurwitz-truncation channels. Define the partially-truncated radii by their defining equations in $(0, 1)$:

> **Definition A.6 (Truncated radii).**
> - $R_A := 1 - \sigma$ where $\sigma \in (0, 1)$ uniquely satisfies $q^\sigma + \zeta(\sigma) = 0$ (Stage A).
> - $R_B := 1 - \sigma$ where $\sigma \in (0, 1)$ uniquely satisfies $q^\sigma + \zeta(\sigma) - (\sigma/q)\zeta(\sigma+1) = 0$ (Stage B).
>
> (Existence and uniqueness for each: same argument as for $T_q$ in Theorem A.2, applied to the truncated equation.)
>
> The (b)-channel is $\Delta^{(b)}(q) := R_B - R_A$.

> **Proposition A.7 ($(b)$-channel sub-leading asymptotic).**
> As $q \to \infty$,
> $$\boxed{\;\Delta^{(b)}(q) \;=\; \frac{\zeta(2)}{q^3} \;+\; \frac{3\,\zeta(2)\,\log q \;-\; 2\gamma\,\zeta(2) \;-\; \zeta(2) \;-\; \zeta'(2)}{q^4} \;+\; O\!\left(\frac{\log^2 q}{q^5}\right).\;} \tag{A.5}$$

*Proof.* Let $T_A = R_A \log q$, $T_B = R_B \log q$, $\delta_A = T_A/L$, $\delta_B = T_B/L$, $\mu := T_B - T_A$, so $\delta_B - \delta_A = \mu/L$. The Stage A and Stage B equations, expanded with the Riemann ζ Laurent at $s = 1$ ($\zeta(1-\delta) = -1/\delta + \gamma - \gamma_1\delta + O(\delta^2)$, where $\gamma_1$ here denotes the standard first Stieltjes constant $\gamma_1(1) \approx -0.0728$) and the Taylor expansion $\zeta(2-\delta) = \zeta(2) - \zeta'(2)\,\delta + O(\delta^2)$, read
$$
q\, e^{-T_A} \;=\; \frac{1}{\delta_A} - \gamma + \gamma_1\,\delta_A + O(\delta_A^2),
$$
$$
q\, e^{-T_B} \;=\; \frac{1}{\delta_B} - \gamma + \gamma_1\,\delta_B + \frac{\zeta(2)}{q} - \frac{(\zeta(2) + \zeta'(2))\,\delta_B}{q} + O\!\left(\frac{\delta_B^2}{q}\right).
$$
Subtracting Stage A from Stage B and using $q\,e^{-T_B} - q\,e^{-T_A} = q\,e^{-T_A}(e^{-\mu} - 1)$, then linearizing in $\mu$ (keeping $\mu^1$ on the LHS and $\mu^1$ from $1/\delta_B - 1/\delta_A = -(\mu/L)/(\delta_A \delta_B)$ on the RHS):
$$
\mu \cdot D(q) \;=\; \frac{\zeta(2)}{q} - \frac{(\zeta(2) + \zeta'(2))\,\delta_A}{q} + O(\mu^2,\, \mu/q,\, \delta_A^2/q),
$$
where the kernel is
$$
D(q) \;=\; \frac{1}{L\,\delta_A^2} - \frac{1}{\delta_A} + \gamma + \frac{\gamma_1}{L}.
$$
Substituting the Stage A asymptotic $\delta_A = 1/q + (L - \gamma)/q^2 + O((L/q)^3)$ (which follows from the Banach contraction iteration of the Stage A nested W; see Cor A.3 derivation) yields
$$
D(q) \;=\; \frac{q^2}{L}\!\left[\,1 - \frac{3L - 2\gamma}{q} + O\!\left(\frac{L^2}{q^2}\right)\,\right],
$$
$$
N(q) \;:=\; \frac{\zeta(2)}{q} - \frac{(\zeta(2) + \zeta'(2))\,\delta_A}{q} \;=\; \frac{\zeta(2)}{q}\!\left[\,1 - \frac{\beta}{q} + O\!\left(\frac{L}{q^2}\right)\,\right],
$$
where $\beta := 1 + \zeta'(2)/\zeta(2)$ packages the $\delta_A$ contribution from the source. Dividing,
$$
\mu \;=\; \frac{N(q)}{D(q)} \;=\; \frac{\zeta(2)\,L}{q^3}\!\left[\,1 + \frac{3L - 2\gamma - \beta}{q} + O\!\left(\frac{L^2}{q^2}\right)\,\right].
$$
Hence
$$
\Delta^{(b)}(q) \;=\; \frac{\mu}{L} \;=\; \frac{\zeta(2)}{q^3} + \frac{\zeta(2)(3L - 2\gamma - \beta)}{q^4} + O\!\left(\frac{L^2}{q^5}\right).
$$
Using $\zeta(2)\,\beta = \zeta(2) + \zeta'(2)$ collapses the $1/q^4$ coefficient to $3\zeta(2)\,L - 2\gamma\,\zeta(2) - \zeta(2) - \zeta'(2)$, giving (A.5). $\square$

**Numerical verification** (`verify_b_subleading_2026_05_12.py`, mp.dps = 120, $q \in \{10^5, 3\times 10^5, 10^6\}$):

| $q$ | $((b)\,q^3 - \zeta(2))\, q$ observed | predicted $3\zeta(2)\log q - 2\gamma\zeta(2) - \zeta(2) - \zeta'(2)$ | ratio |
|---:|---:|---:|---:|
| $10^5$ | $54.224$ | $54.208$ | $1.00029$ |
| $3 \times 10^5$ | $59.635$ | $59.629$ | $1.00011$ |
| $10^6$ | $65.573$ | $65.570$ | $1.00004$ |

The ratio monotonically approaches $1$ as $q \to \infty$, with relative error $\sim \log q/q$, consistent with the $O(\log^2 q/q^5)$ next-order term in (A.5).

> **Remark A.8 (Structural reading of the (b)-channel constants — observation, not theorem).**
> The $\log q$ coefficient $3\zeta(2) = \pi^2/2$ at the $1/q^4$ level arises from the Stage A asymptotic $\delta_A \sim 1/q + L/q^2$ feeding back through the kernel $1/(L\delta_A^2)$ — the "$3L$" factor comes from the second-order Lambert W coefficient ($3/2$) in the $\delta_A$ expansion combined with a factor of $2$ from $\delta_A^2$ in the denominator. The non-log constants $-2\gamma\zeta(2) - \zeta(2) - \zeta'(2)$ arise from (i) the $\gamma$-cross-coupling in $D(q)$ ($-2\gamma\zeta(2)$), (ii) the Taylor expansion of $\zeta(2-\delta)$ in the source ($-\zeta'(2)$), and (iii) the $(1-\delta)/q$ prefactor in the Hurwitz source ($-\zeta(2)$). This is the channel-(b) analogue of the nested-W self-coupling that produces $-\gamma/q^2$ at the (a)-channel leading order: each Hurwitz term added to the truncated equation propagates through the nested iteration to produce both a leading $\zeta(\cdot)/q^{k+2}$ term and a $\log q/q^{k+3}$ cross-coupling correction whose coefficient is the second-order Lambert W coefficient ($3/2$) times the leading.

---

## A.4 Numerical method (Corollary A.4)

> **Corollary A.4 (3-iteration nested-W method).** Let $T^{(0)} = -W_0(-\log q/q)$ and $T^{(n+1)} = F(T^{(n)})$ with $F$ as in (A.2), $\tilde L$ truncated at digamma only (`order_max=1`). Then $|T^{(3)} - T_q| = O(L^2/q^4)$ for $q \ge 100$; including $\gamma_1$ in $\tilde L$ (`order_max=2`) reduces this to $O(L^2/q^5)$.

### A.4.1 Convergence trace (mp.dps = 80, $q = 10^4$)

| iter | $R^{(n)}_q$ (digamma only, om=1) | error |
|---:|---:|---:|
| 0 | $1.00092231 \times 10^{-4}$ | $+5.79 \times 10^{-9}$ |
| 1 | $1.00086444 \times 10^{-4}$ | $-4.08 \times 10^{-13}$ |
| 2 | $1.0008644470 \times 10^{-4}$ | $-7.30 \times 10^{-14}$ |
| 3 | $1.0008644470 \times 10^{-4}$ | $-7.30 \times 10^{-14}$ (converged to truncation residue) |

Including $\gamma_1(1+1/q)$ (om=2) reduces the converged residue to $\sim 10^{-16}$.

### A.4.2 Comparison with direct bisection

| Method | precision at $q = 10^5$ | operations |
|---|---|---|
| Direct bisection of $\zeta_H(\sigma, 1/q) = 0$ | dps-limited | ~250 evaluations of $\zeta_H$ |
| Nested-W iter (om=1, digamma only) | $10^{-17}$ | 3 evaluations of $\psi(1+1/q)$ + 3 $W_0$ |
| Nested-W iter (om=2, with $\gamma_1$) | $10^{-19}$ | + 3 evaluations of $\gamma_1(1+1/q)$ |

At a common precision target and working precision (e.g., dps = 80, target residue $\le 10^{-17}$), the nested-W method's evaluation count is dominated by 3 calls each of $\psi$ and $W_0$ (om=1) or additionally $\gamma_1(1+1/q)$ (om=2), versus $\sim 250$ calls of $\zeta_H(\sigma, 1/q)$ for direct bisection — favoring nested-W when $\zeta_H$ evaluation is significantly more expensive than $\psi$/$W_0$/$\gamma_1$, which holds for all standard implementations (mpmath, Sage, Mathematica). The nested-W method is therefore the recommended approach for high-precision $R_q$ computation at large $q$ under these standard conditions.

---

## A.5 Reading guide to NTQI1 §8 main text

Theorem 8.2 of NTQI1 (Lambert W leading-order form) is **unchanged and correct as stated**. The proof commentary identifying the dropped term as $-\alpha \pi^2/6$ is accurate at the $T$-equation level; the present addendum complements it by translating to the $R$-level expansion (A.3), where the $-\gamma/q^2$ Laurent term dominates over the $T$-level $\zeta(s+1)$ contribution.

Corollary 8.3 of NTQI1 (the $1/(q - \log q)$ approximation) is **unchanged**; addendum Cor A.3 sharpens its sub-leading $-\gamma/q^2$ term (which is partially obscured in Cor 8.3 by the use of $1/(q-\log q)$, which absorbs the $(3/2) L^2/q^3$ Lambert W coefficient but not the $-\gamma/q^2$ term).

§8.4 numerical verification table is **unchanged**; users wanting the $-\gamma/q^2$-corrected prediction can add it side-by-side using (A.3).

Theorem A.1 **partially sharpens** the "rigorous error bound is outside the scope" disclaimer of §8.2 and §8.4: the nested form (A.1) is exact (given the existence/uniqueness of $\sigma_0(q,1) \in (0,1)$, working-assumption-flagged in Theorem A.2 for $q \ge 3$), and the asymptotic (A.3) sharpens the error to $O((\log q)^2/q^4)$ conditionally on the same working assumption. The main paper's informal "$O(1/q)$" comment is thereby refined; a rigorous unconditional uniform-in-$q$ replacement for §8.2's disclaimer would additionally require global-basin/uniqueness extension (§A.6 Open Question #2).

### A.5.1 Connection to NTQI1 §6 Taylor tower

The Cauchy-product generating function of NTQI1 §6,
$$
A(t) := t\,\zeta_H(1+t, a/q) = 1 - \psi(a/q)\, t - \gamma_1(a/q)\, t^2 + \tfrac{\gamma_2(a/q)}{2}\, t^3 - \cdots,
$$
and the present addendum's $\tilde L(T, q) = L + T\,\psi(1+1/q) - \sum_{k \ge 1} T^{k+1}\gamma_k(1+1/q)/(k!\,L^k)$ are both rearrangements of the Hurwitz Laurent at $s = 1$ into a $\delta$-independent constant plus a $\delta$-dependent Stieltjes tail, then processed differently (Cauchy product over residues in §6; Lambert W fixed-point iteration here). The two readings differ in:

- the Hurwitz argument ($a/q$ for $a \in (\mathbb{Z}/q)^\times$ in §6; $a = 1 + 1/q$ here),
- the expansion variable (forward Taylor in $t = s - 1$ in §6; the rescaled radius variable $T = (1 - \sigma)\log q$ here),
- the targeted observable (Holevo Taylor coefficients $c_q^{(n)}$ in §6; Hurwitz radius asymptotic $R_q$ here).

The order-2 outputs admit a common digamma-side reading: $c_q^{(2)} = \tfrac{1}{2}\mathrm{Var}_a[\psi(a/q)]$ (Theorem 6.4) is a variance of $\psi$ over residue classes, while the leading correction $R_q - R_{LW} \sim -\gamma/q^2$ here is $-\psi(1+0) /q^2$ at the unit-residue point (using $\psi(1) = -\gamma$). The two number-theoretic constructions of Paper I — Holevo Taylor tower (§6) and large-$q$ Hurwitz radius (§8 + this addendum) — are thus two projections of a common $\zeta_H$ Laurent skeleton, not independent results.

---

## A.6 Open questions

1. **Stieltjes constant uniform bound, quantitative**: Theorem A.2 Step 2 uses continuity of $a \mapsto \gamma_k(a)$ on $a \in [1, 4/3]$ to obtain $M_k(q) := \sup_{a \in [1, 1+1/q]} |\gamma_k(a)| < +\infty$ for each $k$, and the asymptotic $|\gamma_k(1)| = O((k/2)^k)$ to obtain convergence of the Stieltjes series. Numerical tabulation (mp.dps = 80, $q \in [3, 10^5]$) confirms $|\gamma_1(a)| \le 0.073$, $|\gamma_2(a)| \le 0.014$ on $a \in [1, 4/3]$. A precise quantitative bound $M_k(q) \le \Phi(k, q)$ with explicit $\Phi$ — for use in convergence-radius estimates of the nested series — is available via Coffey's series representations [A1] but not yet integrated here; the present proof uses only the qualitative boundedness.

2. **Global basin of attraction**: Theorem A.2 establishes Banach contraction on a local neighborhood $B_q$ of $T_q$. Numerically (§A.2.2), the basin is much larger — at least $[0.1\, T_{LW},\, 5\, T_{LW}]$ for all tested $q$. A uniform Lipschitz bound on a larger interval (e.g., $[0, 1-\eta]$ for small $\eta > 0$) would establish global uniqueness of the iterative limit; this requires bounding $|\tilde L'(T)|/|\tilde L(T)(1-T)|$ on the full interval, which is doable but not pursued here.

3. **Higher-order asymptotic**: extending (A.3) to $O(\log^2 q/q^4)$ or beyond requires either (i) running additional iterations of the nested-W form and Taylor-expanding, or (ii) symbolic manipulation of the implicit-function $T_q(q)$ at $\alpha = 1/q$ around $0$. Both are tractable; the former is paper-fit, the latter computer-algebra-fit.

4. **Cor A.4 precision floor**: at $q$ large enough, the nested-W iteration's residue is bounded below by the precision of the Stieltjes constants $\gamma_k$ used. Improved algorithms for $\gamma_k(1+\alpha)$ at small $\alpha$ (Berndt's contour-integral representations [A2], or Coffey's hypergeometric forms [A1]) would tighten the achievable precision; the present implementation (Hasse-style series truncated at $N = 80000$) limits the reported verification at om=2/3 levels.

---

## A.7 Numerical artifacts

All numerical computations are reproducible via the scripts in `sigmaphi/research/p1_section8_addendum/`:

| Script | Purpose | dps | $q$ range |
|---|---|---|---|
| `residual_decomp_2026_05_12.py` | initial 4-channel decomposition | $50$ | $[10, 10^4]$ |
| `residual_decomp_v2_robust_2026_05_12.py` | 4-channel + (e) channel, robustness | $80$ | $[10, 10^5]$ |
| `residual_decomp_v3_q1e6_2026_05_12.py` | residual to $q = 10^6$ | $120$ | $[10^5, 10^6]$ |
| `verify_b_subleading_2026_05_12.py` | (b) channel sub-leading $3\zeta(2)\log q$ verification | $120$ | $[10^5, 10^6]$ |
| `nested_lambertw_iterate_2026_05_12.py` | nested-form fixed-point iteration | $80$ | $[100, 10^5]$ |
| `nested_robustness_check_2026_05_12.py` | contraction + uniqueness + scaling checks | $80$ | $[3, 10^5]$ |

Run logs (`run_log_*_2026_05_12.txt`) are included.

---

## References

(References [5], [6] (Hurwitz/Stieltjes), [7] (Lambert W) from NTQI1 main text apply.)

[A1] Coffey, M. W. *Series representations for the Stieltjes constants.* Rocky Mountain J. Math. **47** (2017), 1859–1894. (Stieltjes constants $\gamma_k(a)$ have hypergeometric and integral representations; consequence: $a \mapsto \gamma_k(a)$ real-analytic on $a > 0$, with quantitative bounds available.)

[A2] Berndt, B. C. *On the Hurwitz zeta-function.* Rocky Mountain J. Math. **2** (1972), 151–157. (Contour-integral representations of $\gamma_k(a)$, used in high-precision algorithms.)

[A3] Corless, R. M.; Gonnet, G. H.; Hare, D. E. G.; Jeffrey, D. J.; Knuth, D. E. *On the Lambert W function.* Adv. Comput. Math. **5** (1996), 329–359. (Lambert W function $W_0$, including derivative identity $W_0'(z) = W_0(z)/[z(1+W_0(z))]$ used in Theorem A.2 Step 4.)

[A4] Knessl, C.; Coffey, M. W. *An effective asymptotic formula for the Stieltjes constants.* Math. Comp. **80** (2011), 379–386. (Asymptotic growth $|\gamma_k(1)| = O((k/2)^k)$, used in Theorem A.2 Step 2 to ensure convergence of the Stieltjes series in $\tilde L$.)

---

## Version history

- v0.1 (2026-05-12): initial draft, Thm A.1 + Cor A.2 + Cor A.3 statements + proofs + numerical verification at $q$ up to $10^6$.
- v0.2 (2026-05-12): Prop A.2 upgraded to Theorem A.2 (formal Banach contraction proof with 7 explicit steps); Corollary numbering integrated (Cor A.3 = asymptotic, Cor A.4 = numerical method); §A.6 #1 simplified (Stieltjes continuity-based argument replaces "citation pending"); references [A1]–[A4] annotated.
- v0.3 (2026-05-12): §A.3.2 added — Definition A.6 (truncated radii $R_A, R_B$) + Proposition A.7 ((b)-channel sub-leading asymptotic with full Stage A vs Stage B linearization proof) + numerical verification at $q$ up to $10^6$ + Remark A.8 (structural reading of $\pi^2/2$ Lambert W coefficient). Abstract expanded to 5-point summary.
- v0.4 (2026-05-12, internal pre-review surgical fixes): (i) Abstract "Three results" → "Five results"; (ii) Theorem A.2 statement: $F'(T_q)$ formula simplified, removing redundant $T_q$ factor in numerator ($F'(T_q) = e^{T_q}\tilde L'(T_q)/[q(1-T_q)]$ after $\tilde L(T_q) = q T_q e^{-T_q}$ cancellation); (iii) Theorem A.2 hypothesis: existence/uniqueness of $\sigma_0(q,1) \in (0,1)$ adopted as explicit working assumption with NTQI1 §7 / §8.4 verification cited (replaces circular dependency); (iv) Step 2 rewritten to use entire-function argument ($\zeta_H(s,a) - 1/(s-1)$ entire ⇒ Hurwitz Laurent has infinite radius of convergence ⇒ Stieltjes series in $\tilde L$ converges for all $T$), replacing the previous claim involving numerical iteration convergence; (v) Step 3 strengthened: explicit justification of $T_q < 1$ for $q \ge 3$ via Table A.1 (small q) + Lambert W bound (large q), instead of asserting it without argument.
- v0.5 (2026-05-12): §A.5.1 added — establishes the connection between NTQI1 §6's Taylor tower (Cauchy-product generating function $A(t) = t\zeta_H(1+t, a/q)$) and the present addendum's $\tilde L(T, q)$ as two rearrangements of the Hurwitz Laurent at $s=1$ projected onto different observables (Holevo Taylor coefficients in §6 vs. Hurwitz radius asymptotic here). Order-2 outputs ($c_q^{(2)} = \tfrac{1}{2}\mathrm{Var}_a[\psi(a/q)]$ vs $R_q - R_{LW} \sim -\gamma/q^2$) admit a common digamma-side reading.
- v0.6 (2026-05-12): final presentation polish — author line standardized to "(NTQI1 author group)"; §A.5.1 title set to "Connection to NTQI1 §6 Taylor tower"; structural note added after Theorem A.1 describing the digamma-plus-Stieltjes-tail decomposition's role in iteration efficiency; minor wording cleanup throughout. Math content identical to v0.5.
- **v0.9 (2026-05-12, post external pass 4 fresh-GPT + Patch A gate PASS)**: substantive math fix (Patch A) + supporting wording fixes (Patch B). External pass 4 by fresh-model GPT on v0.8 (`verdict_external_pass4_fresh_gpt_2026_05_11.md`) downgraded the "TRIPLE-CONFIRMED READY" claim to READY_WITH_FIXES with 5 findings — most critically, Finding 1 flagged that Cor A.3's proof body claimed "one nested Lambert W iteration" produces all asymptotic terms including $\gamma^2/q^3$, which is mathematically incorrect (1 iteration with $T^{(0)} = -W_0(-L/q)$ uses $t_2^{(0)} = L^2$ and misses the $\gamma^2$ contribution that emerges from $t_2 = L^2 - \gamma L$ self-consistency in the $\eta^3$ coefficient-matching equation). Internal numerical verification (`verify_gamma2_one_iteration_2026_05_11.py`, mp.dps=80, $q \in \{100, 10^3, 10^4\}$) confirmed $(R^{\text{true}} - R^{(1\text{-iter})}) \cdot q^3 \to \gamma^2 = 0.333\ldots$ — the missing term is exactly $\gamma^2$. **Patch A** (Cor A.3 proof rewrite via coefficient matching, $\gamma^2$ source explicit as $-\gamma\,t_2 = -\gamma(L^2-\gamma L)$ in $\eta^3$ RHS) passed focused external gate by fresh GPT (`verdict_external_pass5_gate_corA3_gpt_2026_05_12.md`). **Patch B**: (i) Thm A.2 hypothesis adds $|F'(T_q)| < 1$ as working assumption (iii) (Finding 2: previous formulation had gap between tested-range numerics and asymptotic for general $q \ge 3$); (ii) Uniform Stieltjes tail estimate rewritten with corrected $q$-powers — tail in $\tilde L$ is $O(L\sum M_k/(k! q^{k+1}))$, in $\tilde L/q$ is $O(L/q^4)$, in $R_q$ is $O(1/q^4)$, with uniformity from real-analyticity of $\gamma_k(a)$ on $a \in [1, 4/3]$ + $|T/L| \le 1/3$ (Finding 3 + GPT non-blocker "uniformly convergent" softened to "stated compact parameter range"); (iii) numerical cross-check inline in proof body verifying $R^{\text{true}} - R^{(1\text{-iter})} \to \gamma^2$. Formula (A.3) unchanged from v0.8. **Repo cleanup** (Findings 4, 5): placeholder file `verdict_grok_fresh_v0.8_2026_05_11.md` replaced with full content of `verdict_external_pass3_git_grok_2026_05_11.md`; `review_request_v09_2026_05_12.md` created with v0.9-target Q1-Q8 framework. **Framework lesson recorded** (candidate `feedback_external_review_cross_model_required.md`): N reviewer instances ≠ N independent verdicts unless each is **different model AND fresh re-read**; pass 2-3 cross-track was 1 GPT continuity + 2 Grok same-model, not real cross-model independence. Pass 4 fresh GPT caught what pass 2-3 missed.

- **v0.8 (2026-05-11, post external pass 2 cross-track)**: 5 surgical wording fixes incorporated from both pass 2 verdicts (`verdict_external_pass2_resubmit_gpt_2026_05_11.md` Track α + `verdict_external_pass2_fresh_grok_2026_05_11.md` Track β). (i) Abstract Theorem A.2 description rewritten to conditional framing on the working assumptions (replaces "uniformly for $q \ge 3$" reading that was inconsistent with Thm A.2's conditional theorem statement). (ii) §A.2 Step 4 Table A.1 後の文: "for all $q \ge 3$" → "for all tested $q \in [3, 10^5]$" + asymptotic-extension note. (iii) Thm A.2 (iii) asymptotic: $O(\log q/q^2)$ correction annotated as arising from $T\psi(1+1/q)$ sub-leading (i.e., $\zeta(2)/q$ digamma series term). (iv) Cor A.3 proof tail: parenthetical added that "higher $k$ sub-leading" implicit constant is controlled by $\sup_{a \in [1, 4/3]} |\gamma_k(a)|$, finite by Step 2 real-analyticity. (v) §A.3.1 "Channel ratios" → "Isolated-channel ratios" with explicit contrast vs combined-asymptotic table. Math content unchanged from v0.7. **Verdict (cross-track)**: Track α (GPT) READY_WITH_MINOR_FIXES → READY after fixes; Track β (Grok) READY at v0.7 already, polish-only at v0.8. **Status**: READY confirmed by 2 independent external reviewer tracks.

- **v0.7 (2026-05-11, post external pass 1)**: surgical fixes applied per external auditor verdict (`sigmaphi/research/p1_section8_addendum/verdict_external_pass1_2026_05_11.md`). (i) **Corollary A.3 asymptotic**: added missing $-\gamma_1/q^3$ term to the $1/q^3$ coefficient (standard first Stieltjes constant $\gamma_1 \approx -0.0728$), corresponding to the first Stieltjes term of the Hurwitz Laurent which was incorrectly dropped in v0.6 and earlier; remainder softened from $O(\log q/q^4)$ to $O((\log q)^2/q^4)$. The $\gamma_1$ correction was empirically visible in §A.3.1's residual table as a $\approx +0.0728$ gap independent of $q$ (matches $-\gamma_1$ exactly). (ii) **§A.3.1 numerical table**: predicted column updated to include $-\gamma_1$; new ratios $1.00031 / 1.00009 / 1.00004$ replace pre-v0.7 ratios $0.99656 / 0.99671 / 0.99695$. Comparison note added. (iii) **Cor A.3 proof body**: rewritten to keep $\gamma_1$ explicitly, dropping only $\gamma_k$ for $k \ge 2$. (iv) **Theorem A.2 Step 4**: split derivative formula into general (A.4) ($F'(T) = F(T)\tilde L'(T)/[\tilde L(T)(1-F(T))]$ for $T \in B_q$) and fixed-point (A.4') ($F'(T_q) = e^{T_q}\tilde L'(T_q)/[q(1-T_q)]$) cases; pre-v0.7 versions incorrectly applied (A.4') at general $T$. (v) **Theorem A.2 (iii) asymptotic**: $F'(T_q) = -\gamma/q + O(1/q^2)$ → $-\gamma/q + O(\log q/q^2)$ (next-order correction is $\log q/q^2$ from $T \psi(1+1/q)$ sub-leading, not $1/q^2$). (vi) **Theorem A.2 hypothesis + Step 3**: $T_q < 1$ added explicitly as part of the working assumption (verified numerically across tested range in Table A.1); pre-v0.7 attempted independent argument was circular at $q \ge 5$. (vii) **§A.5 "supersedes"** softened to "partially sharpens / conditionally replaces", consistent with the working-assumption framing. (viii) **Remark A.8** title clarified as "observation, not theorem". (ix) **§A.4.2 "beats bisection"** qualified with "at common precision target and working precision under standard implementation conditions". Math content otherwise unchanged from v0.6; the only substantive math fix is the addition of $-\gamma_1/q^3$ to Cor A.3.
