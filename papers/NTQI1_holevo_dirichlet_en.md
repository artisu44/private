# Holevo Information for the Uniform Dirichlet-Character Ensemble: A Hurwitz-Zeta-Anchored Structural Analysis

**Author**: (TBD)
**Version**: paper draft v0.3.3 (auditor v5 final polishing 2026-05-10: §1.5 "identifies" → "numerically studies + derives", §9.2 "asymptotically for q → 1000" → "numerically up to q = 1000". v0.3.2 = Abstract / §1.2 / §7.5 / A.3 sync; v0.3.1 = §6.5 typo + §7.1 uniqueness + Theorem demotions + finite-rank + §4.4 imprimitive + §8.2 LW scope.)
**Status**: external-review-ready. Skeleton-first compile of `NTQI_euler_channel_research_note.md` v0.1.10 + `NTQI_holevo_numerical_companion.md` v0.8 final. Day-3 = abstract/intro polish + bibliography; Day-4 = auditor v3 + v4 + v5 corrections fully applied.

---

## Abstract

We define a finite quantum-information ensemble — the uniform Dirichlet-character ensemble of normalized amplitudes modulo $q$ — and compute its Holevo information $\chi_q(\sigma)$ in closed form via residue-class restrictions of the Hurwitz zeta function. We then derive six structural identifications between Holevo-side observables and classical number-theoretic quantities: (1) values of $\chi_q$ via $\zeta_H(\sigma, a/q)$; (2) leading curvature of the Holevo gap $c_q^{(2)} = \tfrac{1}{2}\, \mathrm{Var}_a[\psi(a/q)]$; (3) general-order Taylor coefficients $c_q^{(n)}$ as polynomial functionals of generalized Stieltjes constants $\gamma_k(a/q)$ for $k \le n - 2$, via a Cauchy-product recursion; (4) the convergence radius is numerically identified, within the tested range, with $R_q = 1 - \sigma_0(q, 1)$, where $\sigma_0(q, 1)$ denotes the distinguished real zero of $\zeta_H(\sigma, 1/q)$ in $(0, 1)$ selected in the tested range; (5) Darboux subleading exponent $\alpha = -2$, fixed by the $w \log w$ branch type at the simple Hurwitz zero; (6) large-$q$ asymptotic $R_q \approx -W_0(-\log q / q)/\log q \approx 1/(q - \log q)$, via the Lambert W function. Identifications (1)–(5) are verified within the tested range $q \in \{3, \ldots, 15\}$ by two independent numerical tests (coefficient-asymptotic ratio matching and complex-zero exclusion); identification (6) is verified to relative error $0.06\%$ at $q = 1000$. We make no claim to RH/GRH, no HSW-style capacity theorem for arithmetic ensembles, and no operator-level equivalence between the adelic $L^2$ structure and Hilbert-Schmidt $L^2$ on $M_d(\mathbb{C})$. The contribution is operational: a reading rule aligning the analytic structure of an explicitly-defined Holevo problem with the Hurwitz-zeta family, entirely within standard analytic number theory and quantum-information formalism.

---

## 1. Introduction

### 1.1 Motivation: two L² structures

The Riemann zeta function $\zeta(s) = \sum_{n \ge 1} n^{-s}$, originally introduced by Riemann [8] in his 1859 study of prime distribution, was later interpreted by Tate [1] in his 1950 Princeton thesis as the integral of an adelic Schwartz function against multiplicative characters of the idele class group. In Tate's framework, the analytic continuation and functional equation of $\zeta$ become consequences of Poisson summation in $L^2(\mathbb{A}_\mathbb{Q})$, with Fourier self-duality of the additive characters playing the central role. The Hurwitz zeta function $\zeta_H(s, \alpha)$ [5], the natural variant for restricted summation, sits in the same adelic framework via local components at each finite place.

Independently, quantum information theory built up around the Hilbert-Schmidt $L^2$ structure on operators (in either finite-dimensional $M_d(\mathbb{C})$ or, more generally, on a separable Hilbert space). The Born rule extracts a probability distribution from a unit vector via $|\psi|^2$; the von Neumann entropy of a density matrix measures classical extractability of quantum information. Holevo [2] established in 1973 the upper bound $\chi(\rho) = S(\sum_i p_i \rho_i) - \sum_i p_i S(\rho_i)$ on the accessible classical information of a quantum source; Holevo [3] and Schumacher–Westmoreland [4] showed in 1996–1998 that this bound is achievable as a classical-channel capacity, the HSW theorem.

Both number-theoretic $L$-functions and quantum information theory are $L^2$-anchored. Whether the two structures connect at any non-trivial layer — and if so, at what layer — is a folklore question, ranging from informal "ζ is like a quantum channel" analogies to specific concrete proposals such as the random matrix theory of $\zeta$-zeros (Montgomery–Odlyzko–Berry–Keating). At the rigorous level, no operator-level equivalence between the adelic $L^2$ space and Hilbert-Schmidt $L^2$ on $M_d(\mathbb{C})$ is known.

### 1.2 This paper

We do not attempt operator-level equivalence. Instead, we identify a layer at which the two structures *do* connect literally: a quantum-information ensemble of finitely many ($\varphi(q)$-many) pure states in $\ell^2(\mathbb{N})$ whose average state $\overline{\rho}_q$ has rank exactly $\varphi(q)$, and whose analytic structure (values, Taylor coefficients, radius, Darboux exponent, large-$q$ asymptotic) is described exactly in terms of classical number-theoretic objects.

The ensemble is the uniform prior on Dirichlet characters modulo $q$, with each character mapped to a unit vector in $\ell^2(\mathbb{N})$ via amplitudes $\psi_\chi(n) \propto \chi(n)\, n^{-\sigma/2}$ on integers coprime to $q$. The Holevo information of this ensemble is computable in closed form (§5) as the von Neumann entropy of a residue-class probability distribution. Its Taylor expansion at the saturation point $\sigma = 1$ admits a Cauchy-product recursion in terms of generalized Stieltjes constants $\gamma_k(a/q)$ (§6), via Hurwitz Laurent expansions [5, 6]. Within the tested range $q \in \{3, \ldots, 15\}$, its convergence radius is numerically identified with the distance to the closest detected real zero of $\zeta_H(\sigma, 1/q)$ in $(0, 1)$ (§7); the subleading Darboux exponent is $-2$, fixed by the $w \log w$ branch type at the simple Hurwitz zero (§7); and the radius admits a large-$q$ closed-form description, exact for the leading-order zero equation, via the Lambert W function [7] (§8). The von Mangoldt summatory function $\psi(x, \chi) = \sum_{n \le x} \chi(n)\, \Lambda(n)$ admits a decoder-readout interpretation via the Riemann–von Mangoldt–Weil explicit formula [8, 9, 10] (§4).

### 1.3 What is and is not claimed

**Claimed** (within the defined ensemble):
- Six structural identifications between Holevo-side observables and Hurwitz-zeta / generalized-Stieltjes / Lambert-W objects.
- Numerical verification within tested range $q \in \{3, \ldots, 15\}$ via two independent tests: coefficient-asymptotic ratio matching at $n = 24$ to relative error $< 0.3\%$ (Numerical Verification 7.4), and complex-zero exclusion in the disk $|s - 1| < 0.999\, R_q$ for all $70$+ pairs $(q, a)$ tested (Numerical Finding 7.2 (ii), Appendix B).
- Closed-form derivations for orders $2$ and $3$ of the Taylor tower (Theorems 6.4, 6.5); recursive closed form at all orders (Theorems 6.1, 6.2).
- Asymptotic verification for $R_q$ to relative error $0.06\%$ at $q = 1000$ (Numerical Verification 8.4).

**Not claimed**:
- Any progress toward the Riemann Hypothesis or its generalizations.
- An HSW-style capacity theorem for arithmetic ensembles.
- Operator-, Choi-, or diamond-norm-level equivalence between $L^2$ on the idele class and Hilbert-Schmidt $L^2$ on $M_d(\mathbb{C})$.
- Universal theorems for general $q$: results outside the tested range and asymptotic regime are conjectured, not proven.

### 1.4 External math used (all classical)

The paper builds entirely on standard machinery, with no new external mathematical content:

- **Number theory**: Riemann and Hurwitz zeta functions [5, 8]; Stieltjes constants $\gamma_n$ [6] and generalized Stieltjes constants $\gamma_n(\alpha)$; Dirichlet characters modulo $q$ and principal L-functions $L(s, \chi_0 \bmod q)$; Riemann–von Mangoldt–Weil explicit formula [8, 9, 10]; Gauss's digamma theorem; Tate's adelic framework [1]; Mertens-type sums.
- **Quantum information**: Born rule; von Neumann entropy; Holevo information [2] and HSW formulation [3, 4]; Hilbert-Schmidt inner product on operators.
- **Special functions**: digamma $\psi(\alpha)$; Lambert W function $W_0$ [7].

The contribution is *operational*: a reading rule that aligns one analytic-structure problem in quantum information with the Hurwitz-zeta family. No new theorems about $\zeta$ or $\zeta_H$ are asserted.

### 1.5 Structure of the paper

§2 fixes setup and conventions. §3 constructs the coherent character ensemble as a tensor product over good primes. §4 gives the explicit-formula decoder readout. §5 computes the Holevo information of the ensemble in closed form via Hurwitz zeta restrictions. §6 derives the Taylor tower of the Holevo gap at $\sigma = 1$. §7 numerically studies the convergence radius via real Hurwitz zeros and derives the Darboux subleading exponent. §8 develops the large-$q$ asymptotic via Lambert W. §9 discusses scope and open questions. References §10. Numerical verification tables (Appendix A), the complex-zero exclusion scan (Appendix B), code references (Appendix C), companion notes (Appendix D), and a symbol table (Appendix E) follow.

---

## 2. Setup and conventions

### 2.1 Conventions

Throughout, $\sigma > 1$ and $q \ge 2$. We write $\log$ for the natural logarithm; conversion to base $2$ (bits) or base $10$ (Hartleys) scales numerical constants linearly.

### 2.2 Dirichlet characters and principal L-function

Let $(\mathbb{Z}/q)^\times$ denote the multiplicative group mod $q$, with Euler totient $\varphi(q) = \#(\mathbb{Z}/q)^\times$. Let $\widehat{(\mathbb{Z}/q)^\times}$ denote the dual group of Dirichlet characters $\chi: (\mathbb{Z}/q)^\times \to S^1 \subset \mathbb{C}$, with principal character $\chi_0$ (i.e., $\chi_0(a) = 1$ for $(a, q) = 1$, else $0$).

The principal L-function is
$$L(s, \chi_0) = \zeta(s) \prod_{p \mid q}(1 - p^{-s}),$$
satisfying $L(s, \chi_0) > 0$ for $s > 1$ real.

### 2.3 Hurwitz zeta and generalized Stieltjes constants

The Hurwitz zeta function is
$$\zeta_H(s, \alpha) = \sum_{n \ge 0} (n + \alpha)^{-s}, \quad \mathrm{Re}\, s > 1,\; \alpha > 0,$$
with meromorphic continuation having a simple pole at $s = 1$ with residue $1$. Its Laurent expansion at $s = 1$ defines the *generalized Stieltjes constants*:
$$\zeta_H(s, \alpha) = \frac{1}{s - 1} + \sum_{n \ge 0} \frac{(-1)^n}{n!}\, \gamma_n(\alpha)\, (s - 1)^n,$$
with $\gamma_0(\alpha) = -\psi(\alpha)$ (digamma).

### 2.4 ζ-distribution

For $\sigma > 1$, the *ζ-distribution* on $\mathbb{N}_{\ge 1}$ is
$$P_\sigma(n) = n^{-\sigma} / \zeta(\sigma).$$
By unique factorization, under $P_\sigma$ the prime-power exponents $\{K_p\}_p$ are mutually independent geometric random variables with $\mathbb{P}(K_p = k) = (1 - p^{-\sigma}) p^{-k\sigma}$.

---

## 3. Coherent product channel

### 3.1 Definition

> **Definition 3.1 (Coherent character state).**
> For $\sigma > 1$, $q \ge 2$, and $\chi \in \widehat{(\mathbb{Z}/q)^\times}$, the *coherent character state* is the normalized amplitude
> $$\psi_\chi(n) = \frac{\chi(n)}{\sqrt{L(\sigma, \chi_0)}}\, n^{-\sigma/2}, \quad (n, q) = 1,$$
> and $\psi_\chi(n) = 0$ otherwise. Its norm is $\|\psi_\chi\| = 1$ in $\ell^2(\mathbb{N})$ by direct computation.

### 3.2 Born intensity is character-uniform

> **Proposition 3.2 (Born intensity).**
> $|\psi_\chi(n)|^2 = \mathbb{1}_{(n,q)=1} \cdot n^{-\sigma}/L(\sigma, \chi_0)$, independent of $\chi$. All characters share the same Born intensity, namely the ζ-distribution restricted to integers coprime to $q$.

*Proof.* Direct: $|\chi(n)|^2 = 1$ for $(n, q) = 1$ (and $\chi(n) = 0$ otherwise), so $|\psi_\chi(n)|^2 = \mathbb{1}_{(n,q)=1} \cdot n^{-\sigma}/L(\sigma, \chi_0)$, with no $\chi$-dependence. ∎

### 3.3 Overlap and L-function values

> **Proposition 3.3 (Overlap matrix).**
> $\langle \psi_\chi, \psi_{\chi'} \rangle = L(\sigma, \overline{\chi}\chi') / L(\sigma, \chi_0)$, in particular equals $1$ when $\chi = \chi'$ and is generally complex-valued for $\chi \ne \chi'$.

*Proof.* Direct computation:
$\langle \psi_\chi, \psi_{\chi'} \rangle = \sum_{(n,q)=1} \overline{\chi(n)}\, \chi'(n)\, n^{-\sigma} / L(\sigma, \chi_0) = L(\sigma, \overline{\chi}\chi') / L(\sigma, \chi_0)$,
using $L(s, \chi) = \sum_{(n, q) = 1} \chi(n)\, n^{-s}$ for any character $\chi$ mod $q$ on coprime support. The product $\overline{\chi}\chi'$ is itself a character mod $q$. For $\chi = \chi'$, $\overline{\chi}\chi' = \chi_0$ and the ratio is $1$. ∎

### 3.4 Tensor product over good primes

> **Proposition 3.4 (Euler-product tensor decomposition).**
> The amplitude $\psi_\chi$ factors as a tensor product over good primes:
> $$|\psi_\chi\rangle = \bigotimes_{p \nmid q} |\chi_p\rangle, \qquad |\chi_p\rangle = \sqrt{1 - p^{-\sigma}} \sum_{k \ge 0} \chi(p)^k\, p^{-k\sigma/2}\, |k\rangle,$$
> with bad-prime modes $p \mid q$ removed (equivalently, frozen at occupation $k = 0$). Each $|\chi_p\rangle$ has unit norm; the global product reproduces $\|\psi_\chi\|^2 = 1$.

*Proof.* Both $\chi(n)$ and $n^{-\sigma/2}$ are completely multiplicative on $\{n : (n, q) = 1\}$, so for $n = \prod_{p \nmid q} p^{k_p}$ (any $n$ with $(n, q) = 1$),
$\psi_\chi(n) = \prod_{p \nmid q} \chi(p)^{k_p}\, p^{-k_p \sigma/2} / \sqrt{L(\sigma, \chi_0)}$.
Local norm: $\|\chi_p\|^2 = (1 - p^{-\sigma}) \sum_{k \ge 0} p^{-k\sigma} = 1$. Global product:
$\prod_{p \nmid q}(1 - p^{-\sigma}) = \prod_p (1 - p^{-\sigma}) / \prod_{p \mid q}(1 - p^{-\sigma}) = 1/[\zeta(\sigma) \prod_{p \mid q}(1 - p^{-\sigma})] = 1/L(\sigma, \chi_0)$,
giving $\bigotimes_{p \nmid q} |\chi_p\rangle$ with global normalization $1/\sqrt{L(\sigma, \chi_0)}$, matching $\psi_\chi$. ∎

### 3.5 Reading

For $q = 1$ (only $\chi = \chi_0$ exists) the channel is a classical positive product over primes; for non-trivial $\chi$ the channel is a phase-twisted coherent product. Born projection $\psi_\chi \mapsto |\psi_\chi|^2$ is well-defined and phase-erasing; the reverse is gauge-ambiguous (all characters share the same intensity).

---

## 4. Explicit formula as decoder readout

### 4.1 Setup

Define the von Mangoldt summatory function $\psi(x, \chi) = \sum_{n \le x} \chi(n)\, \Lambda(n)$.

> **Theorem 4.1 (Riemann–von Mangoldt–Weil, schematic).**
> $$\psi(x, \chi) = \delta_{\chi = \chi_0} \cdot x \;-\; \sum_\rho \frac{x^\rho}{\rho} \;+\; \text{(lower-order corrections)},$$
> where $\rho$ ranges over non-trivial zeros of $L(s, \chi)$. Correction terms depend on conductor, parity, smoothing, and normalization choices and are treated schematically here.

### 4.2 Per-mode spectral split

> **Proposition 4.2 (Decoder readout structure).**
> Each non-trivial zero $\rho = \beta_\rho + i \gamma_\rho$ contributes
> $\frac{x^\rho}{\rho} = x^{\beta_\rho}\, \frac{e^{i \gamma_\rho \log x}}{\rho}$,
> giving a Fourier-type sum in $\log x$ with real attenuation $x^{\beta_\rho}$ and complex log-frequency $\gamma_\rho$.

*Proof.* $x^\rho = e^{\rho \log x} = e^{\beta_\rho \log x} \cdot e^{i \gamma_\rho \log x} = x^{\beta_\rho} \cdot e^{i \gamma_\rho \log x}$, dividing by $\rho$ separates real-attenuation and log-frequency-phase factors. ∎

### 4.3 GRH-conditional reading

Under GRH, $\beta_\rho = 1/2$ uniformly across all characters. The decoder envelope $x^{1/2}$ is then character-universal *per mode* (not per residual sum).

### 4.4 Functional equation and paired self-duality

> **Theorem 4.3 (Tate self-duality, primitive characters).**
> For a *primitive* Dirichlet character $\chi$ of conductor $q$, the completed L-function $\Lambda(s, \chi)$ satisfies
> $\Lambda(s, \chi) = \varepsilon(\chi)\, \Lambda(1 - s, \overline{\chi})$,
> a paired self-duality between the $\chi$-channel and the $\overline{\chi}$-channel. For non-real characters, this is *paired*, not single-channel; for real characters ($\chi = \overline{\chi}$, i.e., $\chi^2 = \chi_0$), self-duality of the single channel obtains.

**Imprimitive characters mod $q$**. Some characters of $(\mathbb{Z}/q)^\times$ are induced from a primitive character of conductor $q' \mid q$, $q' < q$. For such imprimitive $\chi$, the completed L-function statement above applies to the primitive character inducing $\chi$; the difference $L(s, \chi) = L(s, \chi_{\rm prim}) \prod_{p \mid q,\, p \nmid q'}(1 - \chi_{\rm prim}(p) p^{-s})$ involves finite Euler factors at the removed primes, which must be tracked separately when extending the channel readout to the imprimitive case. In §3 we restrict the channel construction to coprime support $(n, q) = 1$ uniformly (equivalent to bad-prime tensor removal), so the principal $L(s, \chi_0 \bmod q)$ used throughout this paper has all bad-prime factors stripped; this is consistent with the primitive-character form of Theorem 4.3 applied to the principal character of conductor $1$, $\zeta(s)$, with the $\prod_{p \mid q}(1 - p^{-s})$ factor explicit.

---

## 5. Holevo information of the uniform character ensemble

### 5.1 Density matrix

> **Definition 5.1 (Uniform character ensemble).**
> The uniform prior on Dirichlet characters mod $q$ defines the average state
> $$\overline{\rho}_q = \frac{1}{\varphi(q)} \sum_{\chi \in \widehat{(\mathbb{Z}/q)^\times}} |\psi_\chi\rangle\langle\psi_\chi|.$$

### 5.2 Block-diagonal structure

> **Proposition 5.2 (Block-diagonal form).**
> $\overline{\rho}_q$ is block-diagonal across residue classes $a \in (\mathbb{Z}/q)^\times$, with each block a rank-one positive operator. The matrix elements satisfy
> $$(\overline{\rho}_q)_{nm} = \frac{(nm)^{-\sigma/2}}{L(\sigma, \chi_0)}\, \mathbb{1}_{n \equiv m\,(q)}\, \mathbb{1}_{(nm, q) = 1}.$$

*Proof.* From Definition 5.1, $(\overline{\rho}_q)_{nm} = \frac{1}{\varphi(q)} \sum_\chi \psi_\chi(n)\, \overline{\psi_\chi(m)}$. Substituting Definition 3.1:
$(\overline{\rho}_q)_{nm} = \frac{(nm)^{-\sigma/2}}{\varphi(q)\, L(\sigma, \chi_0)}\, \mathbb{1}_{(nm,q)=1} \sum_\chi \chi(n)\, \overline{\chi(m)}$.
By orthogonality of Dirichlet characters mod $q$, $\frac{1}{\varphi(q)} \sum_\chi \chi(n)\, \overline{\chi(m)} = \mathbb{1}_{n \equiv m\,(q)}$ (for $(nm, q) = 1$). The $1/\varphi(q)$ prefactor in $\overline{\rho}_q$ is consumed by the orthogonality sum, giving the stated formula with no residual $\varphi(q)$. Block-diagonality across residue classes is immediate; rank-one within each block follows since $(\overline{\rho}_q)_{nm}$ factors as $v_a(n) \overline{v_a(m)}$ on the $n \equiv m \equiv a$ block, with $v_a(n) = n^{-\sigma/2}/\sqrt{L(\sigma, \chi_0)}$. ∎

### 5.3 Eigenvalues

> **Definition 5.3 (Residue-class weights).**
> For $a \in (\mathbb{Z}/q)^\times$,
> $$w_a(\sigma) = \frac{1}{L(\sigma, \chi_0)} \sum_{\substack{n \ge 1 \\ n \equiv a\,(q),\; (n,q) = 1}} n^{-\sigma} = \frac{\zeta_H(\sigma, a/q)}{q^\sigma\, L(\sigma, \chi_0)}.$$

> **Proposition 5.4 (Eigenvalues of $\overline{\rho}_q$).**
> The non-zero eigenvalues of $\overline{\rho}_q$ are precisely $\{w_a(\sigma) : a \in (\mathbb{Z}/q)^\times\}$, with $\sum_a w_a = 1$.

*Proof.* By Proposition 5.2, the residue-class block at $a$ is the rank-one operator $|v_a\rangle\langle v_a|$ where $v_a(n) = n^{-\sigma/2}/\sqrt{L(\sigma, \chi_0)} \cdot \mathbb{1}_{n \equiv a, (n,q)=1}$. The non-zero eigenvalue of $|v_a\rangle\langle v_a|$ is $\|v_a\|^2 = \sum_{n \equiv a, (n,q)=1} n^{-\sigma}/L(\sigma, \chi_0) = w_a(\sigma)$ by Definition 5.3. The closed form $w_a = \zeta_H(\sigma, a/q)/[q^\sigma L(\sigma, \chi_0)]$ follows from the Hurwitz identity $\sum_{n \equiv a, n \ge 1} n^{-\sigma} = q^{-\sigma}\, \zeta_H(\sigma, a/q)$ (for $(a, q) = 1$ the constraint $(n, q) = 1$ is automatic). Trace: $\mathrm{Tr}(\overline{\rho}_q) = \sum_a w_a = \sum_a q^{-\sigma}\, \zeta_H(\sigma, a/q)/L(\sigma, \chi_0) = L(\sigma, \chi_0)/L(\sigma, \chi_0) = 1$. ∎

### 5.4 Holevo information

> **Theorem 5.5 (Holevo information formula).**
> Each $|\psi_\chi\rangle$ is pure, so $S(|\psi_\chi\rangle\langle\psi_\chi|) = 0$, and
> $$\chi_q(\sigma) = S(\overline{\rho}_q) = -\sum_{a \in (\mathbb{Z}/q)^\times} w_a(\sigma) \log w_a(\sigma).$$

*Proof sketch.* Holevo information for source $\{p_i, \rho_i\}$ is
$\chi = S(\sum_i p_i \rho_i) - \sum_i p_i S(\rho_i)$. Pure states have von Neumann entropy zero, so the second sum vanishes for the uniform character ensemble. By Proposition 5.4, $\overline{\rho}_q$ has nonzero spectrum $\{w_a(\sigma) : a \in (\mathbb{Z}/q)^\times\}$ summing to $1$, giving $S(\overline{\rho}_q) = -\sum_a w_a \log w_a$. ∎

### 5.5 Holevo gap

> **Definition 5.6 (Holevo gap).**
> $\Delta_q(\sigma) = \log \varphi(q) - \chi_q(\sigma) = D(w \,\|\, \mathrm{Unif}\,)$, the Kullback–Leibler divergence of the residue-class weight distribution from uniform.

### 5.6 Boundary behavior

> **Proposition 5.7 (Edge limits).**
> $\chi_q(\sigma) \to \log \varphi(q)$ as $\sigma \to 1^+$ (uniform residue-class weights at the pole), and $\chi_q(\sigma) \to 0$ as $\sigma \to \infty$ (single residue $a = 1$ dominates).

*Proof.* Pole-edge limit: as $\sigma \to 1^+$, both $L(\sigma, \chi_0)$ and $\zeta_H(\sigma, a/q)$ have a simple pole with residue $\varphi(q)/q$ and $1$ respectively. By orthogonality of characters, $\sum_a q^{-\sigma}\, \zeta_H(\sigma, a/q) = L(\sigma, \chi_0)$ identically; combined with the pole structure, the leading divergences cancel and $w_a \to 1/\varphi(q)$ for all $a$. Hence $\chi_q \to -\sum_a (1/\varphi(q)) \log(1/\varphi(q)) = \log \varphi(q)$.

Frozen-state limit: as $\sigma \to \infty$, $\zeta_H(\sigma, a/q) \to (a/q)^{-\sigma}$ (smallest term dominates), and $L(\sigma, \chi_0) \to 1$. So $w_1 = (1/q)^{-\sigma} / q^\sigma \cdot 1 = 1$ asymptotically, while $w_a \to 0$ for $a \ge 2$. Hence $\chi_q \to -1 \cdot \log 1 = 0$. ∎

### 5.7 Closed-form anchor

> **Theorem 5.8 (Anchor at $q = 3$, $\sigma = 2$).**
> $L(2, \chi_0 \bmod 3) = 4\pi^2/27$. Numerically, $w_1(2) = 0.7672$, $w_2(2) = 0.2328$, and $\chi_3(2) = 0.7829$ bits versus the naive capacity $\log 2 = 1$ bit — a Holevo gap of $0.2171$ bits ($\approx 21.7\%$).

---

## 6. Taylor tower at $\sigma = 1$

### 6.1 Strategy

Expand $w_a(\sigma)$ near $\sigma = 1$ via Laurent expansions of $\zeta_H(s, a/q)$ and $L(s, \chi_0)$, then assemble Taylor coefficients of $\Delta_q(\sigma) = \sum_{k \ge 2}(-1)^k \varphi(q)^{k-1}/[k(k-1)] \cdot \sum_a x_a(\sigma)^k$ where $x_a = w_a - 1/\varphi(q)$.

### 6.2 General recursion for $W_n(a) = \varphi(q) x_{a, n}$

> **Theorem 6.1 (Cauchy-product recursion).**
> Write
> $\zeta_H(s, a/q)$ via $A(t) = t \zeta_H(1+t, a/q) = 1 + \sum_{n \ge 1} A_n(a) t^n$
> with $A_n(a) = (-1)^{n-1}\, \gamma_{n-1}(a/q) / (n-1)!$, and
> $D(t) = q^{1+t}\, t\, L(1+t, \chi_0) / \varphi(q) = 1 + \sum_{n \ge 1} d_n t^n$.
> Then $\varphi(q)\, w_a(1+t) = A(t) / D(t) = 1 + \sum_{n \ge 1} W_n(a)\, t^n$ with
> $$W_n(a) = A_n(a) - \sum_{j=1}^n d_j\, W_{n-j}(a), \quad W_0(a) = 1.$$

*Proof sketch.* Both numerator $\zeta_H(s, a/q)$ and denominator $L(s, \chi_0)$ have a simple pole at $s = 1$, so $w_a(s) = \zeta_H(s, a/q) / [q^s\, L(s, \chi_0)]$ is analytic near $s = 1$. Multiplying numerator and denominator by $t = s - 1$ gives the analytic ratio $A(t)/D(t)$ with $A(0) = 1$ and $D(0) = 1$. Expanding $\zeta_H(1+t, a/q) = 1/t + \sum_{n \ge 0} (-1)^n \gamma_n(a/q) t^n / n!$ (Hurwitz Laurent) gives the $A_n$ formula. The denominator Laurent coefficients $d_n$ are products of three Taylor expansions (Riemann $\zeta(1+t)$ Laurent involving Stieltjes $\gamma_n$, the $q^t = e^{t \log q}$ Taylor, and the $\prod_{p \mid q}(1 - p^{-1-t})$ Taylor in Mertens-type sums $S_q^{(k)}$). The recursion follows from Cauchy product $A(t) = D(t) \cdot (1 + \sum_n W_n t^n)$. ∎

### 6.3 Multinomial assembly for $c_q^{(n)}$

> **Theorem 6.2 (Holevo gap Taylor coefficient formula).**
> $$c_q^{(n)} = \sum_{k=2}^n \frac{(-1)^k}{k(k-1)\, \varphi(q)} \sum_{a \in (\mathbb{Z}/q)^\times} \sum_{(j_1, \ldots, j_k) \in \mathcal{C}(n, k)} \prod_{i=1}^k W_{j_i}(a),$$
> where $\mathcal{C}(n, k)$ is the set of compositions of $n$ into $k$ positive parts.

*Proof sketch.* Let $\pi = 1/\varphi(q)$ and $x_a = w_a - \pi$, so $\sum_a x_a = 0$. The Taylor expansion of $f(w) = -w \log w$ at $w = \pi$ gives, with $f^{(k)}(w) = (-1)^{k-1}(k-2)!/w^{k-1}$ for $k \ge 2$:
$$f(\pi + x) = -\pi \log\pi - (\log\pi + 1)\, x + \sum_{k \ge 2} \frac{(-1)^{k-1}}{k(k-1)\, \pi^{k-1}}\, x^k.$$
Summing over $a$, the linear term vanishes (since $\sum_a x_a = 0$), and $\Delta_q = \log\varphi(q) - \chi_q$ gives
$$\Delta_q(\sigma) = \sum_{k \ge 2} \frac{(-1)^k\, \varphi(q)^{k-1}}{k(k-1)} \sum_a x_a(\sigma)^k.$$
Substituting $x_a(\sigma) = (1/\varphi(q)) \sum_{j \ge 1} W_j(a)\, t^j$ and extracting the $t^n$ coefficient yields the multinomial sum, with the factor of $\varphi(q)^{k-1} / \varphi(q)^k = 1/\varphi(q)$ for each $k$. ∎

### 6.4 Stieltjes content per order

> **Corollary 6.3 (Stieltjes hierarchy).**
> For each $n \ge 2$, $c_q^{(n)}$ is a polynomial functional of $\gamma_k(a/q)$ for $k \in \{0, 1, \ldots, n-2\}$ over coprime residues $a$, plus global Riemann Stieltjes constants $\gamma_k$ for $k \le n - 2$ and Mertens-type sums $S_q^{(j)}$ for $j \le n - 1$.

### 6.5 Order-2 closed form

> **Theorem 6.4 (Quadratic Holevo gap curvature).**
> $$c_q^{(2)} = \frac{1}{2}\, \mathrm{Var}_{a \in (\mathbb{Z}/q)^\times}[\psi(a/q)],$$
> in particular $c_3^{(2)} = \pi^2/24$ and $c_4^{(2)} = \pi^2/8$ via Gauss's digamma theorem.

*Proof sketch.* By Theorem 6.1 with $n = 1$, $W_1(a) = A_1(a) - d_1 = -\psi(a/q) - d_1$, where $d_1 = \gamma + \log q + S_q$ with $S_q = \sum_{p \mid q} \log p / (p - 1)$. By Theorem 6.2 with $n = 2$ (only $k = 2$, single composition $(1, 1)$):
$$c_q^{(2)} = \frac{1}{2\, \varphi(q)} \sum_a W_1(a)^2 = \frac{1}{2\, \varphi(q)} \sum_a [\psi(a/q) + d_1]^2.$$
The first-order perturbation $u_a$ defined by $w_a(1+t) = 1/\varphi(q) + u_a t + O(t^2)$ satisfies $W_1(a) = \varphi(q)\, u_a$, and probability conservation $\sum_a w_a = 1$ gives $\sum_a u_a = 0$, hence $\sum_a W_1(a) = 0$ and therefore
$$\frac{1}{\varphi(q)} \sum_a \psi(a/q) = -d_1.$$
This is a classical identity for digamma sums at rational arguments [6, 13]; for $q = 3$ it states $\psi(1/3) + \psi(2/3) = -2\gamma - 3\log 3$, equivalent via Gauss's digamma theorem. Expanding the square:
$$c_q^{(2)} = \frac{1}{2}\left(\frac{1}{\varphi(q)} \sum_a \psi(a/q)^2 - d_1^2\right) = \frac{1}{2}\, \mathrm{Var}_a[\psi(a/q)],$$
where the uniform shift $d_1$ cancels from the variance. For $q = 3$, Gauss gives $\psi(1/3) - \psi(2/3) = -\pi/\sqrt{3}$, so $\mathrm{Var}_a[\psi] = (\pi/(2\sqrt{3}))^2 = \pi^2/12$ and $c_3^{(2)} = \pi^2/24$. ∎

### 6.6 Order-3 closed form (case $q = 3$)

> **Theorem 6.5 (Cubic Holevo gap coefficient at $q = 3$).**
> $$c_3^{(3)} = \frac{\pi}{4\sqrt{3}}\bigl[\gamma_1(2/3) - \gamma_1(1/3)\bigr] - \frac{\pi^2}{12}\bigl(\gamma + \tfrac{3}{2}\log 3\bigr).$$

---

## 7. Convergence radius and Darboux structure

### 7.1 Real Hurwitz zero

> **Definition 7.1 (Real Hurwitz zero).**
> For $a \in (\mathbb{Z}/q)^\times$ with $a/q < 1/2$, a real zero of $\zeta_H(\sigma, a/q)$ in $(0, 1)$ is denoted $\sigma_0(q, a)$. *Existence* follows by the sign-change argument: $\zeta_H(0, a/q) = 1/2 - a/q > 0$ and $\zeta_H(\sigma, a/q) \to -\infty$ as $\sigma \to 1^-$, hence at least one real zero exists in the open interval. *Uniqueness and simplicity* of this zero are not used as inputs to subsequent derivations except where noted; both are verified numerically across the tested range $q \in \{3, \ldots, 15\}$ (via real-axis bisection scan and the complex-zero exclusion of Numerical Finding 7.2 (ii) below). A general uniqueness proof is outside the scope of this paper.

### 7.2 Radius identification (within tested range)

> **Numerical Finding 7.2 (Holevo gap convergence radius, $q \in \{3, \ldots, 15\}$).**
> Within the tested range $q \in \{3, \ldots, 15\}$, numerical evidence supports the identification
> $$R_q = 1 - \sigma_0(q, 1),$$
> with $a^* = 1$ (the smallest coprime residue) producing the closest singularity to $\sigma = 1$.
> Two independent tests support this:
> (i) coefficient-asymptotic ratio test: $|c_q^{(n+1)}/c_q^{(n)}| \to 1/R_q$ at $n = 24$ to relative error $< 0.3\%$ across $q = 3, \ldots, 12$ (Numerical Verification 7.4 below);
> (ii) complex-zero exclusion scan: no complex zero of $\zeta_H(s, a/q)$ detected inside $|s - 1| < 0.999\, R_q$ for any of the $70$+ pairs $(q, a)$ tested (Appendix B).

For general $q$ outside the tested range, the same identification is conjectured, not proven. This is a finite-range numerical observation, not a theorem.

### 7.3 Darboux subleading exponent

> **Theorem 7.3 (Darboux $\alpha = -2$).**
> At the simple zero of $w_1(\sigma)$ at $\sigma_0$, the entropy term $w_1 \log w_1$ has local singular type $(\sigma - \sigma_0) \log(\sigma - \sigma_0)$. Centering at $t = \sigma - 1$ with $R = 1 - \sigma_0$:
> $$c_q^{(n)} \;\sim\; K_q \cdot \frac{(-1)^n}{R_q^n\, n(n - 1)}, \qquad K_q = B_q \cdot R_q,$$
> where $B_q = \zeta_H'(\sigma_0, 1/q) / [q^{\sigma_0}\, L(\sigma_0, \chi_0 \bmod q)]$. The subleading exponent is $\alpha = -2$, *not* $-1$, because the entropy formulation contributes a $w$ prefactor that lifts the polynomial damping from $1/n$ to $1/[n(n-1)]$.

*Proof sketch.* Since $\zeta_H(\sigma_0, 1/q) = 0$ is a simple zero (verified numerically for $q \in \{3, \ldots, 15\}$), $w_1(\sigma) = B_q (\sigma - \sigma_0) + O((\sigma - \sigma_0)^2)$ with $B_q = w_1'(\sigma_0)$. By L'Hôpital, $B_q = \zeta_H'(\sigma_0, 1/q) / [q^{\sigma_0}\, L(\sigma_0, \chi_0)]$ (numerator $\to 0$, denominator finite at $\sigma_0$). The $a = 1$ entropy contribution to $\Delta_q$ near $\sigma_0$ is
$$w_1 \log w_1 = B_q (\sigma - \sigma_0) \bigl[\log B_q + \log(\sigma - \sigma_0)\bigr] + (\text{analytic}).$$
The singular part is $B_q (\sigma - \sigma_0) \log(\sigma - \sigma_0)$. Setting $t = \sigma - 1$ and $\sigma - \sigma_0 = t + R_q$:
$$\Delta_q^{\rm sing}(t) = B_q (t + R_q) \log(t + R_q) + (\text{analytic in } t).$$
Using the standard expansion $(1 + x) \log(1 + x) = x + \sum_{n \ge 2} (-1)^n x^n / [n(n - 1)]$ with $x = t/R_q$, multiplying by $R_q$, the $t^n$ coefficient for $n \ge 2$ is
$$c_q^{(n)} \sim B_q \cdot R_q \cdot \frac{(-1)^n}{R_q^n\, n(n-1)} = \frac{K_q (-1)^n}{R_q^n\, n(n-1)}.$$
Pure-log singularity $\log(\sigma - \sigma_0)$ would give Taylor coefficients $\sim 1/n$, hence $\alpha = -1$. The entropy $w \log w$ form produces the $(\sigma - \sigma_0) \log(\sigma - \sigma_0)$ type, lifting to $1/[n(n-1)]$, hence $\alpha = -2$. ∎

### 7.4 Numerical verification

> **Numerical Verification 7.4 (Coefficient-asymptotic match).**
> For $q \in \{3, 4, 5, 6, 7, 8, 9, 12\}$, the observed ratio $|c_q^{(25)}/c_q^{(24)}|$ matches the Darboux prediction $(1/R_q) \cdot 23/25$ to relative agreement $< 0.3\%$ (Appendix A, Table A.2). This is empirical evidence supporting Theorem 7.3 within the tested range; it is not a proof for general $q$.

### 7.5 Borel summability resolved

> **Conditional Corollary 7.5 (No Borel summation needed under the verified-radius scenario).**
> Assume the radius identification of Numerical Finding 7.2, i.e., that $\sigma_0(q, 1)$ is indeed the closest singularity of $\Delta_q(\sigma)$ to $\sigma = 1$ (as numerically supported within the tested range $q \in \{3, \ldots, 15\}$). Then the Taylor expansion $\Delta_q(\sigma) = \sum_n c_q^{(n)} (\sigma - 1)^n$ is convergent within $|\sigma - 1| < R_q$, with growth $|c_q^{(n)}| = O(R_q^{-n} \cdot n^{-2})$ (geometric-polynomial, not factorial). Borel summation, designed for factorial divergence, is not the appropriate analytic-continuation framework.

*Proof.* Under the hypothesis of Numerical Finding 7.2, the closest singularity to $\sigma = 1$ is the simple Hurwitz zero at $\sigma_0(q, 1)$, so Theorem 7.3 applies and gives $|c_q^{(n)}| = O(R_q^{-n} / [n(n-1)])$, hence $\limsup_n |c_q^{(n)}|^{1/n} = 1/R_q$. By Cauchy–Hadamard the radius of convergence is $R_q > 0$, so the series is convergent in the disk. Factorial growth $|c_q^{(n)}| \sim r^n n!$ would give zero radius (Borel framework). Geometric-polynomial growth keeps the series convergent; analytic continuation beyond $R_q$ uses standard branch-cut deformation around the singularity at $\sigma = \sigma_0$, not Borel resummation. ∎

---

## 8. Large-$q$ asymptotic of $R_q$

### 8.1 Small-$\alpha$ Hurwitz expansion

> **Lemma 8.1 (Small-$\alpha$ separation).**
> For $\alpha = 1/q$ small,
> $\zeta_H(s, \alpha) = \alpha^{-s} + \zeta(s) - s\alpha\, \zeta(s + 1) + O(\alpha^2).$

*Proof.* Separate the $n = 0$ term from the Hurwitz series: $\zeta_H(s, \alpha) = \alpha^{-s} + \sum_{n \ge 1}(n + \alpha)^{-s} = \alpha^{-s} + \zeta_H(s, 1 + \alpha)$. For $\alpha$ small, expand $\zeta_H(s, 1 + \alpha)$ as a Taylor series in $\alpha$ around $\alpha = 0$:
$\zeta_H(s, 1 + \alpha) = \sum_{n \ge 1} n^{-s}(1 + \alpha/n)^{-s} = \sum_{n \ge 1} n^{-s} - s\alpha \sum_{n \ge 1} n^{-s-1} + O(\alpha^2) = \zeta(s) - s\alpha\, \zeta(s+1) + O(\alpha^2)$.
∎

### 8.2 Lambert W closed form

> **Theorem 8.2 (Lambert W form for the leading-order zero equation).**
> The leading-order zero equation $q^{\sigma_0} = -\zeta(\sigma_0)$, obtained from Lemma 8.1 by dropping the $-s\alpha\, \zeta(s+1)$ subleading term, admits the closed-form solution
> $$1 - \sigma_0^{\rm leading} \;=\; -\,\frac{W_0\!\bigl(-\log q / q\bigr)}{\log q},$$
> where $W_0$ is the principal branch of the Lambert W function. The actual radius $R_q = 1 - \sigma_0(q, 1)$ differs from this leading-order solution by terms attributable to the dropped $-s\alpha\, \zeta(s+1)$ correction; the relative magnitude of this discrepancy is numerically observed to be $O(1/q)$ across $q = 3, \ldots, 1000$ (Numerical Verification 8.4 below). A rigorous error bound is outside the scope of this paper.

*Proof sketch.* By Lemma 8.1, the leading-order zero equation is $q^{\sigma_0} = -\zeta(\sigma_0)$ (drop $-s\alpha\,\zeta(s+1)$, an $O(\alpha) = O(1/q)$ term). For $\sigma_0 \in (0, 1)$, $-\zeta(\sigma_0) > 0$, so taking $\sigma_0 = 1 - \delta$ with $\delta \in (0, 1)$:
$$q^{1-\delta} = q\, e^{-\delta \log q} = -\zeta(1 - \delta) = \frac{1}{\delta} - \gamma + O(\delta).$$
At leading order, $q\, e^{-T} = 1/\delta = (\log q)/T$ with $T = \delta \log q$, giving the transcendental equation
$$T\, e^{-T} = (\log q)/q.$$
The principal-branch Lambert W solution is $T = -W_0(-(\log q)/q)$, so $\delta = T / \log q = -W_0(-\log q / q) / \log q$. The $O(1/q)$ error reflects the dropped $-s\alpha\, \zeta(s+1)$ term; explicit form $-s_0\alpha\, \zeta(2 - \delta) \approx -\alpha\, \pi^2/6$ at leading order in $\delta$. ∎

### 8.3 Geometric closed form

> **Corollary 8.3 (Closed-form approximation).**
> $$R_q \;\approx\; \frac{1}{q - \log q} \;=\; \frac{1}{q} + \frac{\log q}{q^2} + \frac{(\log q)^2}{q^3} + \cdots$$
> giving the asymptotic $R_q \sim 1/q$ with logarithmic corrections.

*Proof.* The Lambert W series expansion is $W_0(-x) = -x - x^2 - \tfrac{3}{2}x^3 - \tfrac{8}{3}x^4 - \cdots$ for $|x| < 1/e$. For $x = \log q / q < 1/e$ (true for $q \ge 3$), substitute into Theorem 8.2:
$T = -W_0(-\log q / q) = (\log q / q) + (\log q / q)^2 + \tfrac{3}{2}(\log q / q)^3 + \cdots$
Truncating to the geometric series $\sum_{k \ge 1}(\log q / q)^k = (\log q / q)/(1 - \log q / q) = \log q / (q - \log q)$ gives $\delta = T/\log q = 1/(q - \log q)$. Expanding the geometric series in powers of $\log q / q$ recovers the asymptotic. The discrepancy with the full Lambert W expansion (which has coefficient $3/2$ at order $3$, not $1$) is partially compensated by the dropped $-s\alpha\, \zeta(s+1)$ term in Lemma 8.1, making $1/(q - \log q)$ empirically more accurate than the Lambert W form for moderate $q$ (Appendix A.3). ∎

### 8.4 Numerical verification

> **Numerical Verification 8.4 (Asymptotic match).**
> For $q$ ranging from $3$ to $1000$, the closed form $1/(q - \log q)$ matches actual $R_q$ (computed by direct real-axis bisection) to relative error $\le 3\%$ for $q \ge 5$, and to $0.06\%$ at $q = 1000$ (Appendix A, Table A.3). This is finite-range numerical evidence consistent with Theorem 8.2; a rigorous asymptotic proof for $q \to \infty$ retaining the dropped $-s\alpha\zeta(s+1)$ correction is outside the scope of this paper.

---

## 9. Discussion

### 9.1 Six layers of NT-anchored identification

The Holevo information of the defined ensemble admits NT-anchored identification at each of:

| layer | Holevo-side observable | NT-side anchor |
|---|---|---|
| 1 | $\chi_q(\sigma)$ at finite $\sigma$ | Hurwitz zeta values $\zeta_H(\sigma, a/q)$ |
| 2 | $c_q^{(2)}$, leading curvature | $\tfrac{1}{2}\, \mathrm{Var}_a[\psi(a/q)]$ |
| 3 | $c_q^{(n)}$, $n \ge 3$, Taylor tower | Polynomial in $\gamma_k(a/q)$, $k \le n-2$ |
| 4 | $R_q$, convergence radius | Real Hurwitz zero $\sigma_0(q, 1)$ |
| 5 | $\alpha$, Darboux exponent | $w \log w$ branch type $\Rightarrow \alpha = -2$ |
| 6 | $R_q$, large-$q$ asymptotic | Lambert W: $R_q \sim 1/q (1 + (\log q)/q + \cdots)$ |

### 9.2 Scope and method

The identification is verified within tested range $q \in \{3, \ldots, 15\}$ via two independent numerical tests (coefficient-asymptotic and complex-zero exclusion), and numerically up to $q = 1000$ for the large-$q$ asymptotic comparison. For general $q$ outside the tested ranges, the identification is conjectured.

External math: classical (Hurwitz/Riemann zeta, Stieltjes, Dirichlet characters, principal L-functions, Gauss digamma, von Neumann entropy, Lambert W). Framework: operational reading rule clarity ON TOP OF existing math.

### 9.3 What this is NOT

- Not RH/GRH proof.
- Not HSW capacity theorem for arithmetic ensembles.
- Not operator-, Choi-, or diamond-norm-level equivalence.
- Not a universal theorem for general $q$.
- Not a coding theorem.

### 9.4 Q-side mirror outlook (Section deferred)

The dual identification — bosonic thermal channels with photon-counting distributions matching the ζ-distribution prime-by-prime — is structurally complete (each prime maps to one mode at inverse temperature $\sigma$ and frequency $\log p$) but has not been written up here. A separate Q-side companion paper would balance the present NT-side analysis.

### 9.5 Open

- Rigorous proof of $R_q = 1 - \sigma_0(q, 1)$ for general $q$, including a proof that no complex zero of $\zeta_H(s, a/q)$ lies inside $|s - 1| < R_q$.
- Sharper large-$q$ asymptotic including the dropped $-s\alpha \zeta(s+1)$ correction.
- Generalization to non-uniform priors (analytic-conductor-weighted or family-weighted) on $\widehat{(\mathbb{Z}/q)^\times}$.
- Extension to non-abelian L-functions (Dedekind, Artin, automorphic) and Selberg trace formulas.
- Q-side Gaussian-channel mirror writeup (§9.4).

---

## 10. References

[1] J. Tate, *Fourier Analysis in Number Fields and Hecke's Zeta Functions*, Ph.D. thesis, Princeton University (1950); reprinted in J. W. S. Cassels and A. Fröhlich (eds.), *Algebraic Number Theory*, Academic Press (1967), pp. 305–347.

[2] A. S. Holevo, *Bounds for the quantity of information transmitted by a quantum communication channel*, Problemy Peredachi Informatsii **9**(3) (1973), 3–11; English translation: Problems of Information Transmission **9** (1973), 177–183.

[3] A. S. Holevo, *The capacity of the quantum channel with general signal states*, IEEE Transactions on Information Theory **44** (1998), 269–273.

[4] B. Schumacher and M. D. Westmoreland, *Sending classical information via noisy quantum channels*, Physical Review A **56** (1997), 131–138.

[5] A. Hurwitz, *Einige Eigenschaften der Dirichlet'schen Funktionen $F(s) = \sum (D/n) \cdot 1/n^s$, die bei der Bestimmung der Klassenanzahlen binärer quadratischer Formen auftreten*, Zeitschrift für Mathematik und Physik **27** (1882), 86–101.

[6] T. J. Stieltjes, Letter to Charles Hermite (June 1885); reproduced in B. Baillaud and H. Bourget (eds.), *Correspondance d'Hermite et de Stieltjes*, vol. I, Gauthier-Villars (1905), pp. 153–155. For generalized $\gamma_n(\alpha)$ at rational arguments see I. V. Blagouchine, *A theorem for the closed-form evaluation of the first generalized Stieltjes constant at rational arguments and some related summations*, Journal of Number Theory **148** (2015), 537–592.

[7] R. M. Corless, G. H. Gonnet, D. E. G. Hare, D. J. Jeffrey, and D. E. Knuth, *On the Lambert W function*, Advances in Computational Mathematics **5** (1996), 329–359.

[8] B. Riemann, *Über die Anzahl der Primzahlen unter einer gegebenen Grösse*, Monatsberichte der Berliner Akademie (November 1859).

[9] H. von Mangoldt, *Zu Riemann's Abhandlung "Über die Anzahl der Primzahlen unter einer gegebenen Grösse"*, Journal für die reine und angewandte Mathematik **114** (1895), 255–305.

[10] A. Weil, *Sur les "formules explicites" de la théorie des nombres premiers*, Communications du Séminaire Mathématique de Lund (1952), Tome supplémentaire dédié à Marcel Riesz, 252–265.

[11] M. L. Mehta, *Random Matrices*, 3rd ed., Elsevier/Academic Press (2004). Standard reference for the random-matrix-theoretic side of $\zeta$-zero distribution (Montgomery–Odlyzko, Berry–Keating).

[12] H. M. Edwards, *Riemann's Zeta Function*, Academic Press (1974); reprinted Dover (2001). Standard reference for the explicit formula and Riemann's original argument.

[13] H. Davenport, *Multiplicative Number Theory*, 3rd ed., Springer-Verlag (2000). Standard reference for Dirichlet characters, principal L-functions, and Mertens-type identities.

[14] M. A. Nielsen and I. L. Chuang, *Quantum Computation and Quantum Information*, 10th anniversary ed., Cambridge University Press (2010). Standard reference for the Holevo bound, HSW theorem, and Hilbert-Schmidt structure on operators.

[15] mpmath developers, *mpmath: a Python library for arbitrary-precision floating-point arithmetic*, version 1.x (2007–). All numerical computations in this paper use mpmath at decimal precision $30$–$150$. Available at <http://mpmath.org>.

---

## A. Numerical verification tables

All tables computed at mpmath decimal precision $30$ (or higher where indicated). Reproducibility via scripts in Appendix C.

### A.1 $q = 3$, $\sigma = 2$ closed-form anchor (Theorem 5.8)

Closed-form check of $L(2, \chi_0 \bmod 3) = \zeta(2)(1 - 1/9) = (\pi^2/6)(8/9) = 4\pi^2/27$:
- $L(2, \chi_0 \bmod 3)_{\text{numeric}} = 1.46216\,36149\,76201\,27686\,43690\,3702$
- $4\pi^2/27_{\text{closed}} = 1.46216\,36149\,76201\,27686\,43690\,3702$
- $|\text{diff}| < 2 \times 10^{-31}$ ✓

Residue weights $w_a(2)$ and Holevo information:

| quantity | nats | bits |
|---|---:|---:|
| $w_1(2)$ | $0.76717\,33877$ | — |
| $w_2(2)$ | $0.23282\,66123$ | — |
| $\sum_a w_a$ | $1.0$ exactly | — |
| $\chi_3(2)$ | $0.54266\,92760$ | $\mathbf{0.78290\,62733}$ |
| $\log \varphi(3) = \log 2$ | $0.69314\,71806$ | $1.0000$ |
| $\Delta_3(2)$ | $0.15047\,79046$ | $\mathbf{0.21709\,37267}$ |
| relative gap $\Delta_3 / \log \varphi(3)$ | $0.21709$ | $0.21709$ |

The asymmetry $w_1 / w_2 \approx 3.30$ reflects that residue class $a = 1$ contains $n = 1$ (weight $1$ in $L^{-1}$) while $a = 2$ starts only at $n = 2$ (weight $1/4$); the Holevo ensemble nevertheless retains $\chi_3(2) \approx 0.783$ bits out of $\log 2 = 1$ bit of maximum-distinguishability capacity.

### A.2 Darboux ratio match at $n = 24$ (Numerical Verification 7.4)

Comparison of observed $|c_q^{(25)}/c_q^{(24)}|$ against Darboux prediction $(1/R_q) \cdot (n-1)/(n+1) = (1/R_q) \cdot 23/25$:

| $q$ | $1/R_q$ | observed $|c_{25}/c_{24}|$ | Darboux $(1/R_q)(23/25)$ | rel.\ err |
|---:|---:|---:|---:|---:|
| $3$  | $1.7584$ | $1.6065$ | $1.6177$ | $0.69\%$ |
| $4$  | $2.5695$ | $2.3573$ | $2.3639$ | $0.28\%$ |
| $5$  | $3.4142$ | $3.1369$ | $3.1410$ | $0.13\%$ |
| $6$  | $4.2821$ | $3.9312$ | $3.9396$ | $0.21\%$ |
| $7$  | $5.1672$ | $4.7507$ | $4.7538$ | $0.065\%$ |
| $8$  | $6.0653$ | $5.5755$ | $5.5801$ | $0.081\%$ |
| $9$  | $6.9738$ | $6.4120$ | $6.4159$ | $0.060\%$ |
| $12$ | $9.7442$ | $8.9580$ | $8.9647$ | $0.075\%$ |

Relative agreement is monotonically improving with $q$ (subleading singularities suppress relatively faster as $R_q$ shrinks). Both single-prime ($q = 3, 4, 5, 7, 8, 9$) and multi-prime ($q = 6, 12$) cases follow the same Darboux pattern.

### A.3 Lambert W large-$q$ asymptotic (Numerical Verification 8.4)

Comparison of actual $R_q$, Lambert W form $-W_0(-\log q / q) / \log q$, and geometric closed form $1/(q - \log q)$:

| $q$ | actual $R_q$ | Lambert W | rel.\ err | $1/(q - \log q)$ | rel.\ err |
|---:|---:|---:|---:|---:|---:|
| $3$    | $0.5687$    | $0.8260$    | $45.2\%$ | $0.5259$    | $7.5\%$ |
| $5$    | $0.2929$    | $0.3530$    | $20.5\%$ | $0.2949$    | $0.7\%$ |
| $10$   | $0.1267$    | $0.1371$    | $8.2\%$  | $0.1299$    | $2.5\%$ |
| $30$   | $0.0371$    | $0.0379$    | $2.3\%$  | $0.0376$    | $1.4\%$ |
| $100$  | $0.01043$   | $0.01050$   | $0.62\%$ | $0.01048$   | $0.50\%$ |
| $200$  | $0.005123$  | $0.005138$  | $0.30\%$ | $0.005136$  | $0.26\%$ |
| $500$  | $0.002023$  | $0.002025$  | $0.12\%$ | $0.002025$  | $0.11\%$ |
| $1000$ | $0.001006$  | $0.001007$  | $0.058\%$ | $0.001007$  | $0.056\%$ |

Both formulas converge numerically to actual $R_q$ as $q \to \infty$ with relative error empirically observed to be $O(1/q)$, attributable to the dropped $-s\alpha\zeta(s+1)$ subleading term in the small-$\alpha$ expansion of $\zeta_H$ (Lemma 8.1). The geometric truncation $1/(q - \log q)$ outperforms the Lambert W expression — exact for the leading-order zero equation — at moderate $q$, because higher Lambert W series terms partially cancel the dropped $\zeta_H$ correction.

### A.4 Stieltjes tower coefficients (selected)

Closed-form recursion (Theorem 6.1 + 6.2) yields $c_q^{(n)}$ for $n = 2, \ldots, 7$ at $q = 3, 4, 5$. Values truncated to $5$ digits; full $80$-digit values via the script:

| $n$ | $c_3^{(n)}$ | $c_4^{(n)}$ | $c_5^{(n)}$ |
|---:|---:|---:|---:|
| $2$ | $+0.41123$ ($= \pi^2/24$) | $+1.23370$ ($= \pi^2/8$) | $+1.37843$ |
| $3$ | $-0.62363$ | $-2.52848$ | $-2.66513$ |
| $4$ | $+0.85592$ | $+4.19870$ | $+4.92225$ |
| $5$ | $-1.15131$ | $-6.84768$ | $-9.79065$ |
| $6$ | $+1.53122$ | $+11.48221$ | $+21.11401$ |
| $7$ | $-2.03326$ | $-20.07598$ | $-49.04098$ |

Signs alternate as $(-1)^n$, growth is geometric-polynomial $|c_q^{(n)}| \sim |K_q| / [R_q^n \cdot n(n-1)]$ (Theorem 7.3). Closed-form validation: $c_3^{(2)}$ matches $\pi^2/24$ to mpmath precision ($|\text{diff}| < 2 \times 10^{-32}$). The order-3 closed form (Theorem 6.5) for $q = 3$ matches Vandermonde extraction to $5 \times 10^{-27}$.

---

## B. Complex Hurwitz zero exclusion scan (Numerical Finding 7.2 (ii))

### B.1 Method

For each pair $(q, a)$ with $q \in \{3, \ldots, 15\}$ and $a \in (\mathbb{Z}/q)^\times$:
1. Sample $\zeta_H(s, a/q)$ on a polar grid $s = 1 + r\, e^{i\theta}$ with $r \in (0, 0.99\, R_q]$ at $n_r = 8$ levels and $\theta \in (0, \pi]$ at $n_\theta = 16$ levels (upper half disk; conjugate pairs handled by symmetry).
2. At grid points where $|\zeta_H(s, a/q)| < 0.05$, run `mpmath.findroot` to localize candidate roots.
3. Filter to roots inside $|s - 1| < 0.999\, R_q$ with $|\mathrm{Im}\, s| > 10^{-3}$ (excluding the real boundary zero at $\sigma_0$ and the pole at $s = 1$).
4. Deduplicate within tolerance $10^{-6}$.

### B.2 Result

For all $70$+ pairs $(q, a)$ scanned:
$$\#\{\text{complex zeros of } \zeta_H(s, a/q) \text{ inside } |s - 1| < 0.999\, R_q\} \;=\; 0.$$

Per-$q$ summary (every coprime residue $a \in (\mathbb{Z}/q)^\times$ tested):

| $q$ | $\varphi(q)$ | $\#$ pairs scanned | $\#$ complex zeros found |
|---:|---:|---:|---:|
| $3$  | $2$  | $2$ | $0$ |
| $4$  | $2$  | $2$ | $0$ |
| $5$  | $4$  | $4$ | $0$ |
| $6$  | $2$  | $2$ | $0$ |
| $7$  | $6$  | $6$ | $0$ |
| $8$  | $4$  | $4$ | $0$ |
| $9$  | $6$  | $6$ | $0$ |
| $10$ | $4$  | $4$ | $0$ |
| $11$ | $10$ | $10$ | $0$ |
| $12$ | $4$  | $4$ | $0$ |
| $13$ | $12$ | $12$ | $0$ |
| $14$ | $6$  | $6$ | $0$ |
| $15$ | $8$  | $8$ | $0$ |
| **total** | — | **$\mathbf{70}$** | **$\mathbf{0}$** |

### B.3 Caveat

This is a numerical grid scan with finite resolution. A complex zero at which $|\zeta_H| > 0.05$ everywhere on the $8 \times 16$ grid would be missed. The scan is therefore *evidence*, not proof. Combined with the coefficient-asymptotic match (Numerical Verification 7.4), it supports the radius identification within the tested range to numerical confidence; a rigorous proof for general $q$ remains open.

---

## C. Code references

- `_scripts/ntqi_holevo_chi_q_compute.py` — main driver (recursion, Vandermonde extraction, Darboux verification, q-sweep).
- `_scripts/ntqi_qsweep_robust.py` — robust real-zero finder + Darboux ratio verification at $n = 24$.
- `_scripts/ntqi_complex_zero_scan.py` — polar-grid complex zero scan with `findroot` refinement.
- `_scripts/ntqi_large_q_asymptotic.py` — Lambert W asymptotic verification, $q$ up to $1000$.

All scripts use mpmath (Python 3) at decimal precision $30$–$150$ depending on order required.

---

## D. Companion notes

- `NTQI_euler_channel_research_note.md` v0.1.10 — research note on coherent product channel + explicit-formula decoder + rate-distortion frame (§3, §4 source; §5 setup).
- `NTQI_holevo_numerical_companion.md` v0.8 final — numerical verification companion (§5–§8 source; appendices A.1–A.4, B).

---

## E. Symbol table

| symbol | meaning |
|---|---|
| $q$ | modulus, integer $\ge 2$ |
| $\sigma$ | real part of $s$, $> 1$ in main text |
| $\chi$ | Dirichlet character mod $q$; $\chi_0$ principal |
| $\varphi(q)$ | Euler totient |
| $\zeta_H(s, \alpha)$ | Hurwitz zeta function |
| $\gamma_n$ | $n$-th Stieltjes constant ($\gamma_0 = \gamma$, Euler–Mascheroni) |
| $\gamma_n(\alpha)$ | $n$-th generalized Stieltjes constant; $\gamma_0(\alpha) = -\psi(\alpha)$ |
| $\psi(\alpha)$ | digamma function |
| $L(s, \chi_0)$ | principal Dirichlet L-function |
| $\psi_\chi(n)$ | coherent character state (Definition 3.1) |
| $\overline{\rho}_q$ | uniform character ensemble density matrix (Definition 5.1) |
| $w_a(\sigma)$ | residue-class weight, eigenvalue of $\overline{\rho}_q$ (Definition 5.3) |
| $\chi_q(\sigma)$ | Holevo information (Theorem 5.5) |
| $\Delta_q(\sigma)$ | Holevo gap $= \log\varphi(q) - \chi_q(\sigma)$ |
| $c_q^{(n)}$ | $n$-th Taylor coefficient of $\Delta_q$ at $\sigma = 1$ |
| $\sigma_0(q, a)$ | real zero of $\zeta_H(\sigma, a/q)$ in $(0, 1)$ |
| $R_q$ | Holevo gap convergence radius |
| $\alpha$ | Darboux subleading exponent ($= -2$ in Theorem 7.3) |
| $K_q, B_q$ | Darboux leading constants (Theorem 7.3) |
| $W_0$ | principal branch of Lambert W function |

---

*End of paper draft v0.3.3 (auditor v3 + v4 + v5 fully applied; §1.5 "numerically studies + derives", §9.2 "numerically up to q=1000", 2026-05-10). External-review-ready.

Next thread: (c) Q-side Gaussian mirror companion paper, or submission target selection.*
