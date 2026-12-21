> Mirrored from [`docs/THEORY_NOTES.md`](https://github.com/Akshith-Gandham/attention-margin/blob/main/docs/THEORY_NOTES.md) by `make wiki`.
> Edit that file (and `HYPOTHESES.md`), not this page.

# Theory Notes: Feasibility Boundaries, Exact Asymptotics, and Empirical Mechanisms

Derivations and proofs accompanying `HYPOTHESES.md` (`AMENDMENT 9`, `11`, `13`, `13a`, `13b`, `14`, `16`, `16a`).

*This file is the source of truth. It is mirrored to the repository wiki (the "Theory Notes" tab) by `make wiki`, which overwrites the wiki page — so edit this file, not the wiki.*

**Status labels used throughout:**
* **Derived (CGMT), checked internally:** Self-contained argument under the Gaussian fixed-query model, read once by a second reader and numerically verified; not machine-verified and not externally refereed. (Earlier drafts of these notes and some entries in `HYPOTHESES.md` say "Proved" or "heuristic"; this is the single status used from 2026-12-20.) The short deductive argument for gate vacuity (Section 5) is an ordinary proof.
* **Heuristic / Open:** Unproved mechanism, $\text{finite-}d$ hypothesis, or conjecture pending further tests.

---

## Summary of Results

| Section | Result | Status | Plain-English Takeaway |
|---|---|---|---|
| 1.1 | Zero-signal threshold $\alpha&#95;c(T) = 1/\delta(C&#95;T^\circ)$ | Derived (CGMT), checked internally | Pure noise tokens stay separable by a single query direction up to $n/d = \alpha&#95;c(T)$, reproducing Cover's $\alpha&#95;c(2) = 2$. |
| 1.2 | $\text{Large-}T$ scaling $\delta(C&#95;T^\circ) = 2\ln T - 3\ln(2\ln T) + O(1)$ | Derived (CGMT), checked internally | Capacity shrinks only logarithmically with context length $T$, not linearly. |
| 2.1–2.3 | Signal-shifted threshold $\alpha&#95;c(\rho, T) = [\min&#95;{\tau \ge 0} f(\tau)]^{-1}$ | Derived (CGMT), checked internally | Adding a key signal $\rho > 0$ raises the feasibility limit strictly above $\alpha&#95;c(0, T)$; the value coordinate drops out under balanced labels. |
| 2.4 | $\text{Finite-}d$ offset of $-2/d = -0.50\%$ at $d=400$ | Refuted by `C1b` | The `-2/d` shift from separating 2 axes was not found: at $d = 400$, $d\,e = +0.19 \pm 0.30$ ($a&#95;v = \rho$) and $-0.11 \pm 0.32$ ($a&#95;v = 0$) against predicted $-2$ and $-1$ (T = 2, $\rho = 1$). The $-0.5\%$ bias in `RESULTS 5` is unexplained. |
| 3 | Exact 2D program for $\|p&#95;{\mathrm{mm}}\|&#95;2$, $\cos(p&#95;{\mathrm{mm}}, e&#95;{\mathrm{key}})$, and $F&#95;{\mathrm{test}}$ | Derived (CGMT), checked internally; numerically checked (`C1` `70/72`) | Below $\alpha&#95;c(\rho, T)$, norm, key alignment, and selection converge to a 2D convex program; `C1` at $d=400$ matches with mean signed norm error `+0.93%`. |
| 4 | Soft-margin Att-SVM CGMT for $\alpha > 0$ (`Theorem 4`, `Corollary 4.1`) | Derived (CGMT), checked internally (QP only); `C3a` not refuted | Sequence slack keeps convex QP finite past $\alpha&#95;c$ (collapsing at low $\rho$, high $\alpha$); 20-seed `C3a` confirms collapse (`3/3`) and $\rho \ge 2$ (`6/6`). `C3b`: the soft-margin QP collapses to $p \approx 0$ for $\rho \le 2$ on UNDER-test while the trained model does not, so it does not describe the non-convex ERM below $\rho = 4$. |
| 5 | OVER $\text{low-}\rho$ sparsity, Stage 2B excess feasibility, Stage 2D gate vacuity | Mixed | Single-window ($n&#95;b = 1$) and $d \ge T-1$ gate vacuity are proved; `OVER` local-SVM: `C2` passed (feasible 20/20, median cos 0.993 at all five $\rho$) but the planted token is selected only 3% to 55% of the time; Stage 2B heuristic tested by `R2b`. |
| 6 | Stage 2B Excess Mechanism: Copula vs. Heavy Tails & LayerNorm | Reconciled (`R2b`) | Same-day $\|r&#95;t\| \leftrightarrow (\log(H/L), z)$ copula drives raw excess (`+0.090`–`+0.176`); symmetric Pareto/Student-$t$ give zero excess; LayerNorm cancels real excess via $\|x&#95;t\|&#95;2$ denominator coupling. |
| 7–9 | Spot checks, internal second review, & `Corollary 3.3`/`Theorem 4` proofs | Internally read | Isotonic & 2D checks, second-reader review of Sec. 1–3, plus full proofs of `Corollary 3.3` (softmax accuracy) and `Theorem 4` (soft-margin CGMT). |
| 10 | Scored checks `C1`, `C1b`, `C2`, `C3a`, `C3b`, `R2b` | Scored | Clean manifests: `c1.json` (`70/72`), `c1b.json` (prediction refuted), `c2.json` (pass), `c3a.json` (not refuted; 3/9 norm misses at $\rho = 1$ vs seed 1, none vs seed 2), `c3b.json` (descriptive: QP collapses below $\rho = 4$), `r2b.json` (passes). |

---

## Notation Quick Reference

| Symbol | Dimension / Domain | Meaning |
|---|---|---|
| $n, T, d$ | $\mathbb{N}$ | Number of sequences, tokens per sequence, embedding dimension ($\alpha := n/d$). |
| $X&#95;i, G$ | $\mathbb{R}^{T \times d}, \mathbb{R}^{nT \times d}$ | Token matrix for sequence $i$, and all $n$ sequences stacked vertically. |
| $C&#95;T, C&#95;T^\circ$ | $\subset \mathbb{R}^T$ | Argmax cone $\{s : s&#95;1 \ge s&#95;t\ \forall t \ge 2\}$ and its polar cone $\mathrm{cone}\{e&#95;t - e&#95;1 : t \ge 2\}$. |
| $K, K^\circ$ | $\subset \mathbb{R}^{nT}$ | Product cones $C&#95;T^n$ and $(C&#95;T^\circ)^n$. |
| $\delta(C)$ | $\mathbb{R}&#95;{\ge 0}$ | Statistical dimension $\mathbb{E}[\|\Pi&#95;C(g)\|&#95;2^2]$ for $g \sim \mathcal{N}(0, I)$. |
| $a&#95;k, a&#95;v, \rho$ | $\mathbb{R}&#95;{\ge 0}$ | Key and value signal strengths on the planted token (in Stage 1/1c, $a&#95;k = a&#95;v = \rho$). |
| $p = (p&#95;{\mathrm{val}}, p&#95;{\mathrm{key}}, \tilde{p})$ | $\mathbb{R} \times \mathbb{R} \times \mathbb{R}^{d-2}$ | Attention key-query vector split into value axis, key axis, and residual noise subspace. |
| $\tilde{G}$ | $\mathbb{R}^{nT \times (d-2)}$ | Stacked Gaussian noise entries outside the key and value axes. |
| $\Xi&#95;{i,\mathrm{key}}, \Xi&#95;{i,\mathrm{val}}$ | $\mathbb{R}^T$ | Per-sequence signal-axis shifts with entry $1$ equal to $0$ and entry $t \ge 2$ equal to $-(a&#95;k + \xi&#95;{i,1,\mathrm{key}} - \xi&#95;{i,t,\mathrm{key}})$ (and analogously with $y&#95;i a&#95;v$). Stacked versions are $\Xi&#95;{\mathrm{key}}, \Xi&#95;{\mathrm{val}} \in \mathbb{R}^{nT}$. |
| $B&#95;\tau$ | $\mathbb{R}^T$ | Key shift written with positive sign on $t \ge 2$: $B&#95;\tau := -\tau \Xi&#95;{1,\mathrm{key}}$, so $g - B&#95;\tau = g + \tau \Xi&#95;{1,\mathrm{key}}$. |
| $F&#95;m(c&#95;v, c&#95;k, r)$ | $\mathbb{R}&#95;{\ge 0}$ | $\mathbb{E}[\mathrm{dist}^2(rg + c&#95;k \Xi&#95;{1,\mathrm{key}} + c&#95;v \Xi&#95;{1,\mathrm{val}} - m e&#95;1, C&#95;T)]$ for $m = 0$ (feasibility) or $m = 1$ (margin 1). |
| $f(\tau)$ | $\mathbb{R}&#95;{\ge 0}$ | $F&#95;0(0, \tau, 1) = \mathbb{E}[\|\Pi&#95;{C&#95;T^\circ}(g - B&#95;\tau)\|&#95;2^2]$. |

---

## 1. Zero-Signal Feasibility Boundary ($\rho = 0$)

### 1.1 Exact strict feasibility via Farkas polarity (Derived, checked internally, asymptotic with $\text{finite-}d$ concentration)

**Geometric picture.** A vector $p \in \mathbb{R}^d$ produces $nT$ token scores $s = Gp$, which span a uniformly random $d$-dimensional subspace $L = \mathrm{range}(G) \subset \mathbb{R}^{nT}$. Strict feasibility of the planted Att-SVM asks whether $L$ hits the open cone $\mathrm{int}(K)$ where the planted token beats every distractor token in every sequence. By duality, missing $\mathrm{int}(K)$ is equivalent to the orthogonal complement $L^\perp$ hitting the polar cone $K^\circ$.

**Setup.** Let $X&#95;1, \dots, X&#95;n \in \mathbb{R}^{T \times d}$ have i.i.d. $\mathcal{N}(0, 1)$ entries and planted indices $q&#95;i \in \{1, \dots, T\}$ independent of $X&#95;i$. By permutation symmetry within each sequence, set $q&#95;i = 1$ without loss of generality. Define

$$C&#95;T = \{s \in \mathbb{R}^T : s&#95;1 \ge s&#95;t\ \forall\, t = 2, \dots, T\}, \qquad K = C&#95;T^n \subset \mathbb{R}^{nT}.$$

Strict feasibility ($\exists\, p \in \mathbb{R}^d$ with $(x&#95;{i,1} - x&#95;{i,t})^\top p \ge 1$ for all $i, t \ge 2$) holds if and only if $L \cap \mathrm{int}(K) \neq \emptyset$.

1. **Polar cone.** The polar of $C&#95;T$ is

   $$C&#95;T^\circ = \{w \in \mathbb{R}^T : \langle w, s \rangle \le 0\ \forall\, s \in C&#95;T\} = \mathrm{cone}\{e&#95;t - e&#95;1 : t = 2, \dots, T\} \subset \mathbf{1}&#95;T^\perp.$$

   Every $w \in C&#95;T^\circ$ satisfies $w&#95;t \ge 0$ for $t \ge 2$ and $w&#95;1 = -\sum&#95;{t=2}^T w&#95;t \le 0$, so $C&#95;T^\circ$ is pointed and is not a linear subspace for $T \ge 2$. Its product polar is $K^\circ = (C&#95;T^\circ)^n$.
2. **Farkas/Gordan separation.** Because $K$ is a closed convex cone with nonempty interior, Hahn-Banach separation gives

   $$L \cap \mathrm{int}(K) = \emptyset \iff \exists\, w \in K^\circ \setminus \{0\} \text{ with } w \perp L \iff L^\perp \cap (K^\circ \setminus \{0\}) \neq \emptyset.$$

   (Working directly with $L^\perp$ and $K^\circ$ gives a clean statement of strict feasibility without separate boundary checks.)
3. **Kinematic threshold.**
   * If $d \ge nT$, $L = \mathbb{R}^{nT}$ almost surely, so feasibility holds with probability 1 (here $\alpha = n/d \le 1/T < 1/\delta(C&#95;T^\circ)$ since $\delta(C&#95;T^\circ) < T - 1$).
   * If $d < nT$, left-orthogonal invariance of $G$ makes $L^\perp$ uniform on the Grassmannian of $(nT - d)$-dimensional subspaces of $\mathbb{R}^{nT}$. Applying the approximate kinematic formula (Amelunxen, Lotz, McCoy, and Tropp 2014, Theorem I) with $\delta(K^\circ) = n\,\delta(C&#95;T^\circ)$ gives, for every $\epsilon > 0$:

     $$\alpha \le \alpha&#95;c(T) - \epsilon \implies \mathbb{P}(\text{feasible}) \ge 1 - C e^{-c&#95;\epsilon d / T}, \qquad \alpha \ge \alpha&#95;c(T) + \epsilon \implies \mathbb{P}(\text{feasible}) \le C e^{-c&#95;\epsilon d / T},$$

     where $\alpha&#95;c(T) = 1/\delta(C&#95;T^\circ)$ and the $\text{finite-}d$ transition width is $O(\sqrt{nT})/d = O(\sqrt{T/d})$ in $\alpha$. (Theorem 2 below also provides a self-contained proof covering $\rho = 0$.)

---

### 1.2 Fast exact evaluation and $\text{large-}T$ scaling of $\delta(C&#95;T^\circ)$ (Derived, checked internally)

**Geometric picture.** Projecting a Gaussian vector $g \sim \mathcal{N}(0, I&#95;T)$ onto $C&#95;T$ means picking a single ceiling $u = s&#95;1$ and clipping every larger distractor score $g&#95;t > u$ down to $u$. Raising $u$ costs $(u - g&#95;1)^2$ on the planted token but saves clipping cost on all distractors above $u$. At large $T$, the optimal ceiling $u^&#42;$ sits near the extreme value $\sqrt{2\ln T}$ of $T - 1$ Gaussians, so the squared distance $\delta(C&#95;T^\circ)$ grows as $2\ln T - 3\ln(2\ln T) + O(1)$.

**Exact $O(T \log T)$ projection.** By Moreau's decomposition ($g = \Pi&#95;{C&#95;T}(g) + \Pi&#95;{C&#95;T^\circ}(g)$ orthogonally),

$$\delta(C&#95;T^\circ) = \mathbb{E}\big[\|\Pi&#95;{C&#95;T^\circ}(g)\|&#95;2^2\big] = \mathbb{E}\big[\mathrm{dist}^2(g, C&#95;T)\big].$$

Fixing $s&#95;1 = u \in \mathbb{R}$, the closest $s \in C&#95;T$ sets $s&#95;t = \min(u, g&#95;t)$ for $t \ge 2$, which reduces the projection to isotonic regression on a $T$-node star graph:

$$\mathrm{dist}^2(g, C&#95;T) = \min&#95;{u \in \mathbb{R}} h(u; g), \qquad h(u; g) := (u - g&#95;1)^2 + \sum&#95;{t=2}^T (g&#95;t - u)&#95;+^2, \qquad (x)&#95;+ := \max(0, x).$$

Setting $h'(u; g) = 0$ gives the unique optimality condition

$$u^&#42; - g&#95;1 = \sum&#95;{t=2}^T (g&#95;t - u^&#42;)&#95;+.$$

Sorting the distractors $g&#95;{(1)} \ge g&#95;{(2)} \ge \dots \ge g&#95;{(T-1)}$ gives a closed-form algorithm with no `nnls` call: if $g&#95;1 \ge g&#95;{(1)}$, then $u^&#42; = g&#95;1$ (distance $0$); otherwise $u^&#42; = \bar{g}&#95;k := (g&#95;1 + \sum&#95;{j=1}^k g&#95;{(j)})/(k + 1)$ for the unique $k$ satisfying $g&#95;{(k)} > \bar{g}&#95;k \ge g&#95;{(k+1)}$.

**Proposition 1 ($\text{Large-}T$ scaling).** As $T \to \infty$,

$$\delta(C&#95;T^\circ) = 2\ln T - 3\ln(2\ln T) + O(1), \qquad \alpha&#95;c(T) = \frac{1}{2\ln T - 3\ln(2\ln T) + O(1)} \sim \frac{1}{2\ln T}.$$

*Proof.* Let $\bar{\Phi}(u) = \mathbb{P}(Z > u)$ and $\phi(u) = (2\pi)^{-1/2} e^{-u^2/2}$. Differentiating $\phi(u)(u^{-1} - u^{-3})$ and $\phi(u)(u^{-1} - u^{-3} + 3u^{-5})$ gives, for all $u > 0$,

$$\phi(u)\left(\frac{1}{u} - \frac{1}{u^3}\right) \le \bar{\Phi}(u) \le \phi(u)\left(\frac{1}{u} - \frac{1}{u^3} + \frac{3}{u^5}\right).$$

Substituting into $\mathbb{E}[(Z - u)&#95;+] = \phi(u) - u\bar{\Phi}(u)$ and $\mathbb{E}[(Z - u)&#95;+^2] = (1 + u^2)\bar{\Phi}(u) - u\phi(u)$ yields, for all $u \ge \sqrt{6}$:

$$\frac{\phi(u)}{2 u^2} \le \mathbb{E}[(Z - u)&#95;+] \le \frac{\phi(u)}{u^2}, \qquad \mathbb{E}[(Z - u)&#95;+^2] \le \phi(u)\left(\frac{2}{u^3} + \frac{3}{u^5}\right) \le \frac{3\phi(u)}{u^3}.$$

* **Upper bound:** Pick $u&#95;T \ge \sqrt{6}$ solving $(T - 1)\frac{\phi(u&#95;T)}{u&#95;T^2} = u&#95;T$, so $(T - 1)\phi(u&#95;T) = u&#95;T^3$ and $u&#95;T^2 = 2\ln T - 3\ln(2\ln T) + O(1)$. Plugging the deterministic point $u&#95;T$ into $h(\cdot; g)$ gives

  $$\delta(C&#95;T^\circ) \le \mathbb{E}[h(u&#95;T; g)] = u&#95;T^2 + 1 + (T - 1)\mathbb{E}[(Z - u&#95;T)&#95;+^2] \le u&#95;T^2 + 1 + 3 = 2\ln T - 3\ln(2\ln T) + O(1).$$

* **Lower bound:** Pick $u&#95;0 \ge \sqrt{6}$ solving $(T - 1)\frac{\phi(u&#95;0)}{2u&#95;0^2} = 2u&#95;0$, so $(T - 1)\phi(u&#95;0) = 4u&#95;0^3$ and $u&#95;0^2 = 2\ln T - 3\ln(2\ln T) + O(1)$. Let $Y&#95;t = (g&#95;t - u&#95;0)&#95;+$ ($t \ge 2$) and $S = \sum&#95;{t=2}^T Y&#95;t$, so $\mathbb{E}[S] \ge 2u&#95;0$ and $\sum&#95;{t=2}^T \mathbb{E}[Y&#95;t^2] \le 12$.
  By strict convexity of $h(\cdot; g)$, $u^&#42; < u&#95;0 \iff h'(u&#95;0; g) > 0 \iff S < u&#95;0 - g&#95;1$, which implies $\{u^&#42; < u&#95;0\} \subset \{g&#95;1 < -u&#95;0/2\} \cup \{S < \frac{3}{2}u&#95;0\}$. Using $e^{-x} \le 1 - x + \frac{x^2}{2} \le \exp(-x + \frac{x^2}{2})$ for $x \ge 0$ with $\lambda = 1/4$:

  $$\mathbb{P}\!\left(S < \frac{3}{2} u&#95;0\right) \le e^{\frac{3}{2}\lambda u&#95;0} \prod&#95;{t=2}^T \mathbb{E}[e^{-\lambda Y&#95;t}] \le \exp\!\left(\frac{3}{8} u&#95;0 - \frac{1}{4}\mathbb{E}[S] + \frac{1}{32}\sum&#95;{t=2}^T \mathbb{E}[Y&#95;t^2]\right) \le \exp\!\left(-\frac{u&#95;0}{8} + \frac{3}{8}\right).$$

  Combined with $\mathbb{P}(g&#95;1 < -u&#95;0/2) \le e^{-u&#95;0^2/8}$, this gives $\mathbb{P}(u^&#42; < u&#95;0) \le 2 e^{-u&#95;0/8 + 3/8}$. Finally, $h(u^&#42;; g) \ge (u&#95;0 - g&#95;1)&#95;+^2 \mathbf{1}&#95;{u^&#42; \ge u&#95;0}$, and Cauchy-Schwarz bounds $\mathbb{E}[(u&#95;0 - g&#95;1)&#95;+^2 \mathbf{1}&#95;{u^&#42; < u&#95;0}] \le \sqrt{\mathbb{E}[(u&#95;0 - g&#95;1)&#95;+^4]\,\mathbb{P}(u^&#42; < u&#95;0)} = o(1)$ as $T \to \infty$, leaving

  $$\delta(C&#95;T^\circ) \ge \mathbb{E}[(u&#95;0 - g&#95;1)&#95;+^2] - o(1) = u&#95;0^2 + 1 - o(1) = 2\ln T - 3\ln(2\ln T) - O(1). \qquad \blacksquare$$

*Why $\delta(C&#95;T^\circ)$ grows so slowly at small $T$:* The $-3\ln(2\ln T)$ correction offsets $2\ln T$, so $\delta(C&#95;T^\circ)$ only moves from $0.500$ ($T = 2$) to $2.507$ ($T = 16$).

---

## 2. Nonzero-Signal Feasibility ($\rho > 0$)

In `src/attnmargin/data.py`, each sequence (with $q&#95;i = 1$ WLOG) has

$$x&#95;{i,1} = \xi&#95;{i,1} + a&#95;v y&#95;i e&#95;{\mathrm{val}} + a&#95;k e&#95;{\mathrm{key}}, \qquad x&#95;{i,t} = \xi&#95;{i,t} \quad (t = 2, \dots, T),$$

where $y&#95;i \stackrel{\text{iid}}{\sim} \mathrm{Uniform}\{-1, +1\}$ and $\xi&#95;{i,t} \stackrel{\text{iid}}{\sim} \mathcal{N}(0, I&#95;d)$ (in Stage 1/1c, $a&#95;v = a&#95;k = \rho$). Split $p = (p&#95;{\mathrm{val}}, p&#95;{\mathrm{key}}, \tilde{p}) \in \mathbb{R} \times \mathbb{R} \times \mathbb{R}^{d-2}$ and let $\tilde{G} \in \mathbb{R}^{nT \times (d-2)}$ collect the remaining noise coordinates.

Define per-sequence shift vectors $\Xi&#95;{i,\mathrm{key}}, \Xi&#95;{i,\mathrm{val}} \in \mathbb{R}^T$ by

$$(\Xi&#95;{i,\mathrm{key}})&#95;1 = 0, \quad (\Xi&#95;{i,\mathrm{key}})&#95;t = -(a&#95;k + \xi&#95;{i,1,\mathrm{key}} - \xi&#95;{i,t,\mathrm{key}}) \quad (t \ge 2),$$

$$(\Xi&#95;{i,\mathrm{val}})&#95;1 = 0, \quad (\Xi&#95;{i,\mathrm{val}})&#95;t = -(y&#95;i a&#95;v + \xi&#95;{i,1,\mathrm{val}} - \xi&#95;{i,t,\mathrm{val}}) \quad (t \ge 2).$$

Because every $w&#95;i \in C&#95;T^\circ$ satisfies $\langle w&#95;i, \mathbf{1}&#95;T \rangle = 0$, shifting all $T$ scores of a sequence by a constant does not change inner products with $w&#95;i$. Thus $p$ is strictly feasible if and only if

$$\max&#95;{w \in K^\circ \cap B&#95;1} \langle \tilde{G}\tilde{p} + p&#95;{\mathrm{key}}\Xi&#95;{\mathrm{key}} + p&#95;{\mathrm{val}}\Xi&#95;{\mathrm{val}},\, w \rangle < 0.$$

### 2.1 Why the value coordinate drops out under balanced labels (Derived, checked internally in AO)

For $m \in \{0, 1\}$ (covering both feasibility at $m = 0$ and margin 1 at $m = 1$), define

$$F&#95;m(c&#95;v, c&#95;k, r) := \mathbb{E}&#95;{g,\xi,y}\Big[\big\|\Pi&#95;{C&#95;T^\circ}(r g + c&#95;k \Xi&#95;{1,\mathrm{key}} + c&#95;v \Xi&#95;{1,\mathrm{val}} - m e&#95;1)\big\|&#95;2^2\Big].$$

1. **Convexity:** $v \mapsto \|\Pi&#95;{C&#95;T^\circ}(v)\|&#95;2^2 = \mathrm{dist}^2(v, C&#95;T)$ is convex and its argument is affine in $(c&#95;v, c&#95;k, r)$, so $F&#95;m$ is jointly convex.
2. **Evenness in $c&#95;v$:** When $\mathbb{P}(y = +1) = 1/2$, flipping $c&#95;v \mapsto -c&#95;v$ has the exact same distribution as flipping $(y, \xi&#95;{\cdot,\mathrm{val}}) \mapsto (-y, -\xi&#95;{\cdot,\mathrm{val}})$ (and $-m e&#95;1$ is unchanged), so $F&#95;m(-c&#95;v, c&#95;k, r) = F&#95;m(c&#95;v, c&#95;k, r)$.
3. **Optimum at $c&#95;v = 0$:** By convexity and evenness,

   $$F&#95;m(0, c&#95;k, r) = F&#95;m\!\left(\frac{c&#95;v + (-c&#95;v)}{2}, c&#95;k, r\right) \le \frac{1}{2} F&#95;m(c&#95;v, c&#95;k, r) + \frac{1}{2} F&#95;m(-c&#95;v, c&#95;k, r) = F&#95;m(c&#95;v, c&#95;k, r).$$

Thus $c&#95;v = 0$ simultaneously minimizes $\|p\|&#95;2$ and minimizes the auxiliary constraint for all $a&#95;v \ge 0$. *(If class labels are imbalanced, $\mathbb{P}(y = +1) = \pi \neq 1/2$, symmetry breaks and $c&#95;v^&#42; \neq 0$, raising $\alpha&#95;c$ even at $a&#95;k = 0$.)*

### 2.2 Why any key signal strictly raises the threshold (Derived, checked internally)

Write $B&#95;\tau := -\tau \Xi&#95;{1,\mathrm{key}}$, so $(B&#95;\tau)&#95;1 = 0$, $(B&#95;\tau)&#95;t = \tau(a&#95;k + \xi&#95;{1,\mathrm{key}} - \xi&#95;{t,\mathrm{key}})$ for $t \ge 2$, and $g - B&#95;\tau = g + \tau \Xi&#95;{1,\mathrm{key}}$. Let

$$f(\tau) := F&#95;0(0, \tau, 1) = \mathbb{E}\big[\|\Pi&#95;{C&#95;T^\circ}(g - B&#95;\tau)\|&#95;2^2\big].$$

By Moreau's theorem, $\nabla&#95;w \big(\frac{1}{2}\|\Pi&#95;{C&#95;T^\circ}(w)\|&#95;2^2\big) = \Pi&#95;{C&#95;T^\circ}(w)$. Because $\xi$ is independent of $g$ with mean zero,

$$f'(0) = -2 a&#95;k\,\mathbb{E}\!\left[\sum&#95;{t=2}^T (\Pi&#95;{C&#95;T^\circ}(g))&#95;t\right] < 0 \qquad (\forall\, a&#95;k > 0),$$

since every $w \in C&#95;T^\circ$ has $w&#95;t \ge 0$ for $t \ge 2$ and $\mathbb{P}(g \notin C&#95;T) = 1 - 1/T > 0$. By convexity of $f$, $f(\tau) \ge f(0) = \delta(C&#95;T^\circ)$ for all $\tau \le 0$, whereas $\min&#95;{\tau \ge 0} f(\tau) < \delta(C&#95;T^\circ)$. Therefore

$$\alpha&#95;c(\rho, T) := \frac{1}{\min&#95;{\tau \ge 0} f(\tau)} > \frac{1}{\delta(C&#95;T^\circ)} = \alpha&#95;c(0, T) \qquad (\forall\, a&#95;k > 0),$$

and any feasible solution above $\alpha&#95;c(0, T)$ must have $p&#95;{\mathrm{key}} > 0$ with probability $1 - e^{-cd}$.

### 2.3 Exact phase transition for $\rho > 0$ (Derived, checked internally)

**Theorem 2 (Nonzero-signal feasibility phase transition).** Fix $T \ge 2$, $a&#95;v \ge 0$, $a&#95;k = \rho > 0$, and let $n, d \to \infty$ with $n/d \to \alpha \in (0, \infty)$. For any $\epsilon > 0$, there exist constants $C, c > 0$ (depending on $\alpha, \rho, a&#95;v, T, \epsilon$) such that for all sufficiently large $d$:
1. If $\alpha \le \alpha&#95;c(\rho, T) - \epsilon$, then $\mathbb{P}(\text{Att-SVM is strictly feasible}) \ge 1 - C e^{-c d}$.
2. If $\alpha \ge \alpha&#95;c(\rho, T) + \epsilon$, then $\mathbb{P}(\text{Att-SVM is strictly feasible}) \le C e^{-c d}$.

**Proof roadmap.** Both directions reduce feasibility to a minimax game over $\tilde{G}$ and apply Gordon's Gaussian comparison (CGMT).
* *Part 1 (feasible below $\alpha&#95;c$):* Fix $p&#95;{\mathrm{val}} = 0$, $p&#95;{\mathrm{key}} = 1$, and $\|\tilde{p}\|&#95;2 \le r^&#42; = 1/\tau^&#42;$, where $\tau^&#42;$ minimizes $f(\tau)$. CGMT Theorem 3(ii) compares the worst-case margin to a Gaussian auxiliary game whose value is negative as soon as $\alpha f(\tau^&#42;) < 1$.
* *Part 2 (infeasible above $\alpha&#95;c$):* Normalize any candidate solution so $\tilde{p}$ lies on the unit sphere $S^{d-3}$. Show the rescaled signal coordinates $(\tau&#95;v, \tau&#95;k)$ must stay inside a bounded $O(1)$ disk, cover that 2D disk with a constant-size $\eta$-net, and apply Gordon's inequality (which requires no convexity on the sphere) at every net point.

**Sub-exponential concentration lemma (used in both parts and Theorem 3).** For any fixed $(c&#95;v, c&#95;k, r) \in \mathbb{R}^2 \times \mathbb{R}&#95;{\ge 0}$ and $m \in \{0, 1\}$, set $Z&#95;i := \mathrm{dist}(r g&#95;i + c&#95;k \Xi&#95;{i,\mathrm{key}} + c&#95;v \Xi&#95;{i,\mathrm{val}} - m e&#95;1, C&#95;T)$. Since $\xi \mapsto (\xi&#95;1 - \xi&#95;t)&#95;{t=2}^T$ has Euclidean operator norm $\sqrt{T}$,

$$Z&#95;i \le r\|g&#95;i\|&#95;2 + |c&#95;k|\sqrt{T}(\|\xi&#95;{i,\mathrm{key}}\|&#95;2 + \rho) + |c&#95;v|\sqrt{T}(\|\xi&#95;{i,\mathrm{val}}\|&#95;2 + a&#95;v) + m.$$

Hence $Z&#95;1^2, \dots, Z&#95;n^2$ are i.i.d. sub-exponential random variables with uniformly bounded $\psi&#95;1$-Orlicz norm on any compact set of $(c&#95;v, c&#95;k, r)$. By Bernstein's inequality, for every $\delta > 0$:

$$\mathbb{P}\!\left(\left|\frac{1}{n}\sum&#95;{i=1}^n Z&#95;i^2 - \mathbb{E}[Z&#95;1^2]\right| \ge \delta\right) \le 2 \exp\!\left(-c&#95;B(\delta)\, n\right).$$

**Proof of Part 1 ($\alpha \le \alpha&#95;c(\rho, T) - \epsilon$: strict feasibility).**
* *Step 1 (Compact cone base and minimax formulation):* Since $f'(0) < 0$ (Section 2.2) and $f(\tau) \to \infty$ as $\tau \to \infty$ (with positive probability, $\rho + \xi&#95;1 - \xi&#95;t < 0$ for some $t \ge 2$, making $\mathrm{dist}(g - B&#95;\tau, C&#95;T)$ grow linearly in $\tau$), there exists a finite minimizer $\tau^&#42; \in (0, \infty)$. Set $r^&#42; := 1/\tau^&#42;$, and define the compact convex slice of $K^\circ$:

  $$\mathcal{W}&#95;1 := \left\{ w = (B&#95;m \lambda&#95;1, \dots, B&#95;m \lambda&#95;n) \in K^\circ : \lambda \ge 0,\ \sum&#95;{i=1}^n \sum&#95;{t=2}^T \lambda&#95;{i,t} = 1 \right\},$$

  where $B&#95;m \in \mathbb{R}^{T \times (T-1)}$ has columns $e&#95;t - e&#95;1$ ($t \ge 2$). Every $w \in \mathcal{W}&#95;1$ has $\sum&#95;{i=1}^n (-w&#95;{i,1}) = 1$, so Cauchy-Schwarz gives $\|w\|&#95;2 \ge \sqrt{\sum&#95;i w&#95;{i,1}^2} \ge 1/\sqrt{n}$. Moreover,

  $$\max&#95;{w \in \mathcal{W}&#95;1} \langle s, w \rangle = -\min&#95;{i \in [n],\, t \ge 2} (s&#95;{i,1} - s&#95;{i,t}),$$

  so $\Phi&#95;1(\tilde{G}) := \min&#95;{\|\tilde{p}\|&#95;2 \le r^&#42;} \max&#95;{w \in \mathcal{W}&#95;1} \langle \tilde{G} \tilde{p} + \Xi&#95;{\mathrm{key}}, w \rangle < 0$ guarantees that $(0, 1, \tilde{p}^&#42;)$ achieves positive margin $-\Phi&#95;1(\tilde{G}) > 0$ on all $n(T - 1)$ constraints.

* *Step 2 (CGMT comparison):* Both $B&#95;2^{d-2}(r^&#42;)$ and $\mathcal{W}&#95;1$ are compact and convex, so CGMT (Thrampoulidis, Oymak, and Hassibi 2015, Theorem 3(ii)) gives, for every $t \in \mathbb{R}$,

  $$\mathbb{P}\big(\Phi&#95;1(\tilde{G}) \ge t\big) \le 2\,\mathbb{P}\big(\phi&#95;1(g, h) \ge t\big),$$

  where $\phi&#95;1(g, h) := \min&#95;{\|\tilde{p}\|&#95;2 \le r^&#42;} \max&#95;{w \in \mathcal{W}&#95;1} \big(\|\tilde{p}\|&#95;2 \langle g, w \rangle - \|w\|&#95;2 \langle h, \tilde{p} \rangle + \langle \Xi&#95;{\mathrm{key}}, w \rangle\big)$ with independent $g \sim \mathcal{N}(0, I&#95;{nT})$ and $h \sim \mathcal{N}(0, I&#95;{d-2})$. Choosing the single feasible vector $\tilde{p} = r^&#42; h / \|h\|&#95;2$ (independent of $w$) bounds the minimum from above:

  $$\phi&#95;1(g, h) \le \max&#95;{w \in \mathcal{W}&#95;1} \big(\langle r^&#42; g + \Xi&#95;{\mathrm{key}}, w \rangle - r^&#42; \|w\|&#95;2 \|h\|&#95;2\big).$$

  Because $v = \Pi&#95;K(v) + \Pi&#95;{K^\circ}(v)$ and $\langle \Pi&#95;K(v), w \rangle \le 0$ for all $w \in K^\circ$, we have $\langle v, w \rangle \le \|\Pi&#95;{K^\circ}(v)\|&#95;2 \|w\|&#95;2$, hence

  $$\phi&#95;1(g, h) \le \max&#95;{w \in \mathcal{W}&#95;1} \|w\|&#95;2 \Big(\|\Pi&#95;{K^\circ}(r^&#42; g + \Xi&#95;{\mathrm{key}})\|&#95;2 - r^&#42; \|h\|&#95;2\Big).$$

* *Step 3 (Concentration):* For $\alpha \le \alpha&#95;c(\rho, T) - \epsilon$, we have $\alpha f(\tau^&#42;) \le 1 - \epsilon f(\tau^&#42;) < 1$. Since $\mathbb{E}[\|\Pi&#95;{K^\circ}(r^&#42; g + \Xi&#95;{\mathrm{key}})\|&#95;2^2] = n (r^&#42;)^2 f(\tau^&#42;)$ and $\|h\|&#95;2$ concentrates around $\sqrt{d - 2}$, Bernstein's inequality and $\chi^2$ concentration give $\|\Pi&#95;{K^\circ}(r^&#42; g + \Xi&#95;{\mathrm{key}})\|&#95;2 - r^&#42; \|h\|&#95;2 \le -\delta&#95;0 \sqrt{d}$ with probability $\ge 1 - 4e^{-cd}$ for a constant $\delta&#95;0 > 0$. Using $\|w\|&#95;2 \ge 1/\sqrt{n}$, on this event $\phi&#95;1(g, h) \le -\delta&#95;0 \sqrt{d/n} \le -\delta&#95;0 / (2\sqrt{\alpha})$. Setting $t = -\delta&#95;0 / (4\sqrt{\alpha})$ yields $\mathbb{P}(\Phi&#95;1(\tilde{G}) \ge -\delta&#95;0 / (4\sqrt{\alpha})) \le 8 e^{-cd}$, proving strict feasibility with margin $\ge \delta&#95;0 / (4\sqrt{\alpha})$. $\blacksquare$

**Proof of Part 2 ($\alpha \ge \alpha&#95;c(\rho, T) + \epsilon$: infeasibility).**
* *Step 1 (Sphere normalization and $O(1)$ bound on $(\tau&#95;v, \tau&#95;k)$):* For any unit vector $(\hat{\tau}&#95;v, \hat{\tau}&#95;k) \in S^1$, let $U&#95;t = \hat{\tau}&#95;k(\rho + \xi&#95;{1,k} - \xi&#95;{t,k}) + \hat{\tau}&#95;v(y a&#95;v + \xi&#95;{1,v} - \xi&#95;{t,v})$ ($t \ge 2$). Conditioned on $y \in \{\pm 1\}$, $(U&#95;2, \dots, U&#95;T)$ has Gaussian covariance $\succeq I&#95;{T-1}$, so by compactness of $S^1$, $c&#95;{\min}^2 := \min&#95;{S^1} \mathbb{E}[\mathrm{dist}^2(\hat{\tau}&#95;k \Xi&#95;{1,\mathrm{key}} + \hat{\tau}&#95;v \Xi&#95;{1,\mathrm{val}}, C&#95;T)] > 0$. A constant-size $S^1$ net plus Bernstein's inequality gives

  $$\inf&#95;{S^1} \|\Pi&#95;{K^\circ}(\hat{\tau}&#95;k \Xi&#95;{\mathrm{key}} + \hat{\tau}&#95;v \Xi&#95;{\mathrm{val}})\|&#95;2 \ge \frac{c&#95;{\min}}{2}\sqrt{n}$$

  with probability $\ge 1 - C&#95;1 e^{-c&#95;1 n}$. This immediately rules out $\tilde{p} = 0$ (which requires that projection norm to vanish). For $\tilde{p} \neq 0$, divide $p$ by $\|\tilde{p}\|&#95;2$ so that $\tilde{p} \in S^{d-3}$ and $(\tau&#95;v, \tau&#95;k) = (p&#95;{\mathrm{val}}/\|\tilde{p}\|&#95;2, p&#95;{\mathrm{key}}/\|\tilde{p}\|&#95;2)$. On the high-probability event $\|\tilde{G}\|&#95;{\mathrm{op}} \le C&#95;G \sqrt{d}$ (probability $\ge 1 - 2e^{-d/2}$), feasibility forces $\langle \tilde{G}\tilde{p} + \tau&#95;k \Xi&#95;{\mathrm{key}} + \tau&#95;v \Xi&#95;{\mathrm{val}}, w \rangle < 0$ for all $w \in K^\circ \cap B&#95;1$, so

  $$\|\Pi&#95;{K^\circ}(\tau&#95;k \Xi&#95;{\mathrm{key}} + \tau&#95;v \Xi&#95;{\mathrm{val}})\|&#95;2 \le \|\tilde{G}\tilde{p}\|&#95;2 \le C&#95;G \sqrt{d}.$$

  Dividing by $\frac{c&#95;{\min}}{2}\sqrt{n}$ bounds $\|(\tau&#95;v, \tau&#95;k)\|&#95;2 \le T&#95;0 := \frac{4 C&#95;G}{c&#95;{\min}\sqrt{\alpha}} = O(1)$, independent of $d$.

* *Step 2 (2D $\eta$-net over $B&#95;2^2(T&#95;0)$):* Define

  $$\Phi&#95;{\mathrm{sph}}(\tau&#95;v, \tau&#95;k; \tilde{G}) := \min&#95;{\tilde{p} \in S^{d-3}} \max&#95;{w \in K^\circ \cap B&#95;1} \langle \tilde{G}\tilde{p} + \tau&#95;k \Xi&#95;{\mathrm{key}} + \tau&#95;v \Xi&#95;{\mathrm{val}},\, w \rangle.$$

  Note that $\Phi&#95;{\mathrm{sph}} \ge 0$ (achieved at $w = 0$), and $\Phi&#95;{\mathrm{sph}} = 0$ if $(\tau&#95;v, \tau&#95;k)$ is feasible. On the event $\max(\|\Xi&#95;{\mathrm{key}}\|&#95;2, \|\Xi&#95;{\mathrm{val}}\|&#95;2) \le C&#95;\Xi \sqrt{d}$ (probability $\ge 1 - 4e^{-c&#95;2 d}$), $d^{-1/2}\Phi&#95;{\mathrm{sph}}(\cdot; \tilde{G})$ is $\sqrt{2}\,C&#95;\Xi$-Lipschitz on $B&#95;2^2(T&#95;0)$.
  By Sections 2.1 and 2.2, every $(\tau&#95;v', \tau&#95;k') \in \mathbb{R}^2$ satisfies

  $$F&#95;0(\tau&#95;v', \tau&#95;k', 1) \ge F&#95;0(0, \tau&#95;k', 1) = f(\tau&#95;k') \ge \min&#95;{\tau \ge 0} f(\tau) = \frac{1}{\alpha&#95;c(\rho, T)}.$$

  Hence for $\alpha \ge \alpha&#95;c(\rho, T) + \epsilon$, $\sqrt{\alpha F&#95;0(\tau&#95;v', \tau&#95;k', 1)} - 1 \ge \sqrt{1 + \epsilon/\alpha&#95;c(\rho, T)} - 1 =: 2\delta&#95;1 > 0$. Cover $B&#95;2^2(T&#95;0)$ by an $\eta$-net $\mathcal{N}&#95;\eta$ with $\eta := \delta&#95;1 / (2\sqrt{2}\,C&#95;\Xi)$, of constant size $M&#95;\eta = O(T&#95;0^2 / \eta^2)$. If any feasible point exists in $B&#95;2^2(T&#95;0)$, its nearest net point $(\tau&#95;v', \tau&#95;k') \in \mathcal{N}&#95;\eta$ satisfies $\Phi&#95;{\mathrm{sph}}(\tau&#95;v', \tau&#95;k'; \tilde{G}) \le \frac{\delta&#95;1}{2}\sqrt{d}$.

* *Step 3 (Gordon's inequality on the sphere and union bound):* Gordon's minimax inequality (Gordon 1985; Thrampoulidis et al. 2015, Lemma 3.1) holds for arbitrary compact sets $S&#95;u = S^{d-3}$ and $S&#95;w = K^\circ \cap B&#95;1$ without convexity on $S&#95;u$. In the auxiliary problem, $\tilde{p} = h / \|h\|&#95;2 \in S^{d-3}$ minimizes $-\|w\|&#95;2 \langle h, \tilde{p} \rangle$ simultaneously for all $w \in K^\circ \cap B&#95;1$, yielding

  $$\mathbb{P}\!\left(\Phi&#95;{\mathrm{sph}}(\tau&#95;v', \tau&#95;k'; \tilde{G}) \le \frac{\delta&#95;1}{2}\sqrt{d}\right) \le 2\,\mathbb{P}\!\left(\Big(\|\Pi&#95;{K^\circ}(g + \tau&#95;k' \Xi&#95;{\mathrm{key}} + \tau&#95;v' \Xi&#95;{\mathrm{val}})\|&#95;2 - \|h\|&#95;2\Big)&#95;+ \le \frac{\delta&#95;1}{2}\sqrt{d}\right).$$

  By Bernstein's inequality (uniformly on $B&#95;2^2(T&#95;0)$) and $\chi&#95;{d-2}$ concentration, each net point violates this event with probability $\le 4e^{-c&#95;3 d}$. A union bound over the $M&#95;\eta = O(1)$ net points gives $\mathbb{P}(\text{Att-SVM strictly feasible}) \le C e^{-cd}$. $\blacksquare$

### 2.4 $\text{Finite-}d$ offset of $-2/d$ at $d = 400$ (Heuristic / Open)

In `RESULTS 5` ($d = 400$, $a&#95;v = a&#95;k = \rho$), 7 of 8 empirical $\alpha&#95;{50}$ crossings fall below the $\text{infinite-}d$ prediction, with mean relative error `-0.55%` (standard error ~`0.22%`, about 2.4 SE from zero; consistent with `-0.53%` from the 1-decimal rounded table).

Because `KEY_AXIS` and `VALUE_AXIS` are separated out ($p&#95;{\mathrm{val}}^&#42; = 0$), the residual Gaussian matrix $\tilde{G}$ has $d - 2 = 398$ columns while `08_phase_l1.py` and `12_score_f3.py` define $\alpha = n/d$ with $d = 400$. Replacing $d$ by $\mathbb{E}[\|h\|&#95;2^2] = d - 2$ predicts an offset of

$$\frac{d - 2}{d} - 1 = -\frac{2}{400} = -0.50\%.$$

This is consistent with `RESULTS 5`, but not confirmed by existing data (the zero-signal $a = 0$ cells at $d = 400$ also had mean error `-0.2%`). Pre-registered check `C1b` tests $a&#95;v = 0$ vs. $a&#95;v = \rho$ at $d = 400$, predicting `-1/d = -0.25%` vs. `-2/d = -0.50%`.

---

## 3. Exact 2D Program for Norm, Alignment, and Test Selection ($\alpha < \alpha&#95;c$)

### 3.1 Derivation of the 2D convex program

**Geometric picture.** Below the feasibility boundary, the minimum-norm separator $p&#95;{\mathrm{mm}}$ trades off two components: its key-axis coordinate $c&#95;k = p&#95;{\mathrm{mm},\mathrm{key}}$ (which buys true signal margin) and its residual noise norm $r = \|\tilde{p}&#95;{\mathrm{mm}}\|&#95;2$ (which buys extra margin by overfitting noise coordinates). In the high-dimensional limit, $(c&#95;k, r)$ solves a 2-variable convex program.

Start from the Att-SVM primal:

$$\|p&#95;{\mathrm{mm}}\|&#95;2 = \min&#95;{p \in \mathbb{R}^d} \|p\|&#95;2 \quad \text{s.t.} \quad (x&#95;{i,1} - x&#95;{i,t})^\top p \ge 1 \ \forall\, i \in [n],\ t \ge 2.$$

Write $z&#95;i = B&#95;m \lambda&#95;i \in C&#95;T^\circ$ ($\lambda&#95;i \ge 0$), where $B&#95;m$ has columns $e&#95;t - e&#95;1$ ($t \ge 2$). Then $(z&#95;i)&#95;1 = -\mathbf{1}^\top \lambda&#95;i$, so $\mathbf{1}^\top \lambda&#95;i = \langle -e&#95;1, z&#95;i \rangle$. By Lagrangian duality (setting $p&#95;{\mathrm{val}} = 0$ per Section 2.1):

$$\frac{1}{2}\|p&#95;{\mathrm{mm}}\|&#95;2^2 = \min&#95;{c&#95;k \in \mathbb{R},\, \tilde{p} \in \mathbb{R}^{d-2}} \max&#95;{z \in (C&#95;T^\circ)^n} \ \frac{1}{2}(c&#95;k^2 + \|\tilde{p}\|&#95;2^2) + \sum&#95;{i=1}^n \langle z&#95;i,\, \tilde{G}&#95;i \tilde{p} + c&#95;k \Xi&#95;{i,\mathrm{key}} - e&#95;1 \rangle.$$

Applying the CGMT substitution to $\langle z, \tilde{G}\tilde{p} \rangle$ with $r = \|\tilde{p}\|&#95;2 \ge 0$ gives

$$\min&#95;{c&#95;k \in \mathbb{R},\, r \ge 0} \max&#95;{z \in (C&#95;T^\circ)^n} \ \frac{1}{2}(c&#95;k^2 + r^2) + \sum&#95;{i=1}^n \langle z&#95;i,\, r g&#95;i + c&#95;k \Xi&#95;{i,\mathrm{key}} - e&#95;1 \rangle - r \|h\|&#95;2 \|z\|&#95;2.$$

Because $K^\circ = (C&#95;T^\circ)^n$ is a cone, the supremum over $z$ is $0$ if $\|\Pi&#95;{K^\circ}(rg + c&#95;k \Xi&#95;{\mathrm{key}} - e&#95;1)\|&#95;2 \le r \|h\|&#95;2$ and $+\infty$ otherwise. Dividing by $\sqrt{d}$ yields the **2D convex program**:

$$M^&#42; := \min&#95;{c&#95;k \in \mathbb{R},\, r \ge 0} \sqrt{c&#95;k^2 + r^2} \quad \text{s.t.} \quad \sqrt{\alpha\, F&#95;1(0, c&#95;k, r)} \le r.$$

*(Convexity check: $v \mapsto \mathrm{dist}(v, C&#95;T)$ is convex and sublinear, so its $L&#95;2(\mathbb{P})$ norm $\sqrt{F&#95;1(0, c&#95;k, r)}$ is convex in $(c&#95;k, r)$ by Minkowski's inequality.)*

**Sanity checks:**
1. *Boundary limit ($r \to \infty$ with $\tau = c&#95;k / r$):* $e&#95;1 / r \to 0$, and the constraint becomes $\alpha f(\tau) \le 1$, recovering $\alpha&#95;c(\rho, T)$.
2. * $\text{Small-}\alpha$ binary limit ($T = 2, \rho = 0, \alpha \ll 1$):* Here $c&#95;k^&#42; = 0$ and $C&#95;2^\circ = \mathrm{ray}((e&#95;2 - e&#95;1)/\sqrt{2})$, so $\mathrm{dist}^2(rg - e&#95;1, C&#95;2) = (rZ + 1/\sqrt{2})&#95;+^2$ ($Z \sim \mathcal{N}(0, 1)$). As $r \to 0$, $F&#95;1(0, 0, r) \to 1/2$, giving $r^&#42; \approx \sqrt{\alpha/2} = \sqrt{n/(2d)}$. At $n = 1$, this equals $1/\sqrt{2d}$, matching $\|x&#95;1 - x&#95;2\|&#95;2^{-1}$ exactly.

### 3.2 Proof of convergence for $\alpha \le \alpha&#95;c(\rho, T) - \epsilon$ (Derived, checked internally)

**Theorem 3 (Norm, alignment, and fresh-data selection limits).** Assume $\alpha \le \alpha&#95;c(\rho, T) - \epsilon$ ($\epsilon > 0$). Let

$$S&#95;{\mathrm{2D}} := \{(c&#95;v, c&#95;k, r) \in \mathbb{R}^2 \times \mathbb{R}&#95;{\ge 0} : \sqrt{\alpha F&#95;1(c&#95;v, c&#95;k, r)} \le r\}.$$

Then $S&#95;{\mathrm{2D}}$ is closed and convex with nonempty interior, and minimizing $c&#95;v^2 + c&#95;k^2 + r^2$ over $S&#95;{\mathrm{2D}}$ has a unique minimizer $(0, c&#95;k^&#42;, r^&#42;)$ with $r^&#42; > 0$. Setting $M^&#42; := \sqrt{(c&#95;k^&#42;)^2 + (r^&#42;)^2}$ and $\cos\theta^&#42; := c&#95;k^&#42; / M^&#42;$, for every $\eta > 0$ there exist $C, c > 0$ such that with probability $\ge 1 - C e^{-cd}$, Att-SVM is feasible and its unique solution $p&#95;{\mathrm{mm}}$ satisfies

$$\big\|(p&#95;{\mathrm{mm},\mathrm{val}},\, p&#95;{\mathrm{mm},\mathrm{key}},\, \|\tilde{p}&#95;{\mathrm{mm}}\|&#95;2) - (0, c&#95;k^&#42;, r^&#42;)\big\|&#95;2 \le \eta.$$

Consequently, $\|p&#95;{\mathrm{mm}}\|&#95;2 \xrightarrow{\mathbb{P}} M^&#42;$, $p&#95;{\mathrm{mm},\mathrm{val}}/\|p&#95;{\mathrm{mm}}\|&#95;2 \xrightarrow{\mathbb{P}} 0$, $\cos(p&#95;{\mathrm{mm}}, e&#95;{\mathrm{key}}) \xrightarrow{\mathbb{P}} \cos\theta^&#42;$, and

$$F&#95;{\mathrm{test}}(p&#95;{\mathrm{mm}}) \xrightarrow{\mathbb{P}} \mathbb{P}\!\left(Z&#95;1 + \rho \cos\theta^&#42; > \max&#95;{t=2,\dots,T} Z&#95;t\right), \qquad Z&#95;1, \dots, Z&#95;T \stackrel{\text{iid}}{\sim} \mathcal{N}(0, 1).$$

*Proof.*
* *Step 1 (Well-posedness of $S&#95;{\mathrm{2D}}$ and an $O(1)$ norm cap):* Since $\alpha \le \alpha&#95;c(\rho, T) - \epsilon$, $(0, \tau^&#42; R, R)$ lies strictly inside $S&#95;{\mathrm{2D}}$ for large $R$, so $\mathrm{int}(S&#95;{\mathrm{2D}}) \neq \emptyset$. Strict convexity of $c&#95;v^2 + c&#95;k^2 + r^2$ gives a unique minimizer $(c&#95;v^&#42;, c&#95;k^&#42;, r^&#42;)$; evenness in $c&#95;v$ (Section 2.1) forces $c&#95;v^&#42; = 0$, and $F&#95;1(c&#95;v, c&#95;k, 0) > 0$ forces $r^&#42; > 0$. Meanwhile, Theorem 2 Part 1 produces a feasible vector $(0, 1, \tilde{p})$ with margin $\ge \delta&#95;0 / (4\sqrt{\alpha})$ and $\|\tilde{p}\|&#95;2 \le r&#95;0^&#42; := 1/\tau^&#42;$ with probability $\ge 1 - 8e^{-cd}$, capping $\|p&#95;{\mathrm{mm}}\|&#95;2 \le M&#95;1 := \frac{4\sqrt{\alpha}}{\delta&#95;0}\sqrt{1 + (r&#95;0^&#42;)^2}$.

* *Step 2 (Upper bound $\|p&#95;{\mathrm{mm}}\|&#95;2 \le M^&#42; + \delta/2$):* For any $\delta > 0$, because $S&#95;{\mathrm{2D}}$ is convex with nonempty interior, pick an interior point $(0, \bar{c}&#95;k, \bar{r}) \in \mathrm{int}(S&#95;{\mathrm{2D}})$ with $\sqrt{\bar{c}&#95;k^2 + \bar{r}^2} \le M^&#42; + \delta/2$ and $\sqrt{\alpha F&#95;1(0, \bar{c}&#95;k, \bar{r})} - \bar{r} = -\eta&#95;1 < 0$. Note that for any $w \in \mathcal{W}&#95;1$, $\langle s - e&#95;1, w \rangle = \sum&#95;{i, t \ge 2} \lambda&#95;{i,t}[1 - (s&#95;{i,1} - s&#95;{i,t})]$, so $\max&#95;{w \in \mathcal{W}&#95;1} \langle s - e&#95;1, w \rangle < 0$ iff $s&#95;{i,1} - s&#95;{i,t} > 1$ for all $i, t \ge 2$. Repeating Theorem 2 Part 1 verbatim on $B&#95;2^{d-2}(\bar{r}) \times \mathcal{W}&#95;1$ (with $-e&#95;1$ included) shows a margin-1 feasible vector exists with norm $\le M^&#42; + \delta/2$ with probability $\ge 1 - 8e^{-cd}$.

* *Step 3 (Excluding everything outside the $\eta$-ball around $(0, c&#95;k^&#42;, r^&#42;)$):* Fix $\eta > 0$ and define the compact exterior set

  $$K&#95;\eta := \{(c&#95;v, c&#95;k, r) \in B&#95;2^3(M^&#42; + \delta/2) : \|(c&#95;v, c&#95;k, r) - (0, c&#95;k^&#42;, r^&#42;)\|&#95;2 \ge \eta\}.$$

  Choose $\delta > 0$ smaller than the strict-convexity gap $\min&#95;{S&#95;{\mathrm{2D}} \cap \{\|\cdot - (0, c&#95;k^&#42;, r^&#42;)\|&#95;2 \ge \eta\}} \sqrt{c&#95;v^2 + c&#95;k^2 + r^2} - M^&#42;$ so that $K&#95;\eta \cap S&#95;{\mathrm{2D}} = \emptyset$. By continuity on compact $K&#95;\eta$,

  $$\zeta&#95;0 := \min&#95;{(c&#95;v, c&#95;k, r) \in K&#95;\eta} \Big(\sqrt{\alpha F&#95;1(c&#95;v, c&#95;k, r)} - r\Big) > 0.$$

  First exclude tiny $r$: on $B&#95;2^2(M^&#42; + 1)$, $c&#95;{\mathrm{low}}^2 := \min F&#95;1(c&#95;v, c&#95;k, 0) > 0$ (even at $c&#95;v = c&#95;k = 0$, $\mathrm{dist}^2(-e&#95;1, C&#95;T) = 1 - 1/T > 0$), so Bernstein's inequality plus $\|\tilde{G}\|&#95;{\mathrm{op}} \le C&#95;G \sqrt{d}$ rules out any feasible point with $r \le \eta&#95;0 := \frac{c&#95;{\mathrm{low}}\sqrt{\alpha}}{4 C&#95;G}$ with probability $\ge 1 - Ce^{-cd}$.
  On the remaining compact set $K&#95;\eta' := K&#95;\eta \cap \{r \ge \eta&#95;0\}$, define

  $$\Phi&#95;{\mathrm{sph}}^{(1)}(c&#95;v, c&#95;k, r; \tilde{G}) := \min&#95;{\tilde{p} \in S^{d-3}(r)} \max&#95;{w \in K^\circ \cap B&#95;1} \langle \tilde{G}\tilde{p} + c&#95;k \Xi&#95;{\mathrm{key}} + c&#95;v \Xi&#95;{\mathrm{val}} - e&#95;1, w \rangle.$$

  On the high-probability event $\|\tilde{G}\|&#95;{\mathrm{op}} \le C&#95;G\sqrt{d}$ and $\max(\|\Xi&#95;{\mathrm{key}}\|&#95;2, \|\Xi&#95;{\mathrm{val}}\|&#95;2) \le C&#95;\Xi\sqrt{d}$, $d^{-1/2}\Phi&#95;{\mathrm{sph}}^{(1)}$ is $(C&#95;G + \sqrt{2}\,C&#95;\Xi)$-Lipschitz in $(c&#95;v, c&#95;k, r)$. Cover $K&#95;\eta'$ by a constant-size 3D net $\mathcal{M}$ of mesh $\eta&#95;3 := \zeta&#95;0 / [4(C&#95;G + \sqrt{2}\,C&#95;\Xi)]$. Applying Gordon's sphere inequality at each net point $(c&#95;v', c&#95;k', r') \in \mathcal{M}$ gives

  $$\mathbb{P}\!\left(\Phi&#95;{\mathrm{sph}}^{(1)}(c&#95;v', c&#95;k', r'; \tilde{G}) \le \frac{\zeta&#95;0}{4}\sqrt{d}\right) \le 2\,\mathbb{P}\!\left(\Big(\big\|\Pi&#95;{K^\circ}(r' g + c&#95;k' \Xi&#95;{\mathrm{key}} + c&#95;v' \Xi&#95;{\mathrm{val}} - e&#95;1)\big\|&#95;2 - r'\|h\|&#95;2\Big)&#95;+ \le \frac{\zeta&#95;0}{4}\sqrt{d}\right).$$

  Since $\sqrt{\alpha F&#95;1(c&#95;v', c&#95;k', r')} - r' \ge \zeta&#95;0$, Bernstein's inequality and $\chi&#95;{d-2}$ concentration bound each net point by $4e^{-c&#95;3 d}$. A union bound over $|\mathcal{M}| = O(1)$ rules out all of $K&#95;\eta'$ with probability $\ge 1 - C' e^{-c' d}$.

* *Step 4 (Fresh-data selection limit):* Steps 2 and 3 trap $(p&#95;{\mathrm{mm},\mathrm{val}}, p&#95;{\mathrm{mm},\mathrm{key}}, \|\tilde{p}&#95;{\mathrm{mm}}\|&#95;2)$ inside the $\eta$-ball around $(0, c&#95;k^&#42;, r^&#42;)$ with probability $1 - O(e^{-cd})$. On an independent test sequence $X&#95;{\mathrm{test}}$,

  $$(x&#95;1 - x&#95;t)^\top p&#95;{\mathrm{mm}} = p&#95;{\mathrm{mm},\mathrm{key}}(\rho + \xi&#95;{1,\mathrm{key}} - \xi&#95;{t,\mathrm{key}}) + p&#95;{\mathrm{mm},\mathrm{val}}(y&#95;{\mathrm{test}} a&#95;v + \xi&#95;{1,\mathrm{val}} - \xi&#95;{t,\mathrm{val}}) + \|\tilde{p}&#95;{\mathrm{mm}}\|&#95;2(\tilde{g}&#95;1 - \tilde{g}&#95;t).$$

  Since the event $\{ (x&#95;1 - x&#95;t)^\top p&#95;{\mathrm{mm}} > 0 \ \forall t \ge 2 \}$ has probability continuous in $(p&#95;{\mathrm{mm},\mathrm{val}}, p&#95;{\mathrm{mm},\mathrm{key}}, \|\tilde{p}&#95;{\mathrm{mm}}\|&#95;2)$, $F&#95;{\mathrm{test}}(p&#95;{\mathrm{mm}})$ converges in probability to $\mathbb{P}(Z&#95;1 + \rho\cos\theta^&#42; > \max&#95;{t \ge 2} Z&#95;t)$. $\blacksquare$

### 3.3 Exact asymptotic test accuracy and temperature scaling (Derived, checked internally)

Recall the classifier logit in `src/attnmargin/model.py`: for a sequence $(X&#95;{\mathrm{test}}, y&#95;{\mathrm{test}})$ independent of training data and attention direction $\beta&#95;{\mathrm{temp}} p$ ($\beta&#95;{\mathrm{temp}} > 0$), $s(\beta&#95;{\mathrm{temp}} p) = \mathrm{softmax}(\beta&#95;{\mathrm{temp}} X&#95;{\mathrm{test}} p)$ and
$$f(X&#95;{\mathrm{test}}; \beta&#95;{\mathrm{temp}} p) = \sum&#95;{t=1}^T s&#95;t(\beta&#95;{\mathrm{temp}} p)\, (v^\top x&#95;t), \qquad \mathrm{Acc}&#95;{\mathrm{test}}(\beta&#95;{\mathrm{temp}} p) := \mathbb{P}\!\big(y&#95;{\mathrm{test}} f(X&#95;{\mathrm{test}}; \beta&#95;{\mathrm{temp}} p) > 0\big).$$

**Corollary 3.3 (Proportional-limit test accuracy under softmax and hard selection).** Suppose $p^{(d)} = (p^{(d)}&#95;{\mathrm{val}}, p^{(d)}&#95;{\mathrm{key}}, \tilde{p}^{(d)})$ is trained independently of $X&#95;{\mathrm{test}}$ and satisfies $(p^{(d)}&#95;{\mathrm{val}}, p^{(d)}&#95;{\mathrm{key}}, \|\tilde{p}^{(d)}\|&#95;2) \xrightarrow{\mathbb{P}} (0, c&#95;k^&#42;, r^&#42;)$ with $M^&#42; := \sqrt{(c&#95;k^&#42;)^2 + (r^&#42;)^2} > 0$ and $\cos\theta^&#42; := c&#95;k^&#42; / M^&#42;$ (in particular, $p&#95;{\mathrm{mm}}$ in Theorem 3 when $\alpha \le \alpha&#95;c(\rho, T) - \epsilon$, or non-degenerate $p&#95;{\mathrm{soft}}$ in Theorem 4 below). Set $u^&#42;&#95;t := M^&#42;(Z&#95;t + a&#95;k \cos\theta^&#42;\, \mathbf{1}&#95;{t=1})$ for $Z&#95;1, \dots, Z&#95;T \stackrel{\text{iid}}{\sim} \mathcal{N}(0, 1)$. Then:
1. For every fixed inverse temperature $\beta&#95;{\mathrm{temp}} \in (0, \infty)$:
   $$\mathrm{Acc}&#95;{\mathrm{test}}(\beta&#95;{\mathrm{temp}} p^{(d)}) \longrightarrow \mathbb{E}&#95;{Z \sim \mathcal{N}(0, I&#95;T)}\!\left[\Phi\!\left(\frac{a&#95;v\, s&#95;1(\beta&#95;{\mathrm{temp}} u^&#42;)}{\|s(\beta&#95;{\mathrm{temp}} u^&#42;)\|&#95;2}\right)\right],$$
   where $\Phi$ is the standard normal CDF.
2. For hard-argmax readout $\mathrm{Acc}&#95;{\mathrm{hard}}(p^{(d)}) := \mathbb{P}(y&#95;{\mathrm{test}} x&#95;{\hat{q},\mathrm{val}} > 0)$ with $\hat{q} = \arg\max&#95;t x&#95;t^\top p^{(d)}$ (equivalently the $\beta&#95;{\mathrm{temp}} \to \infty$ limit along any ray of alignment $\cos\theta^&#42;$):
   $$\mathrm{Acc}&#95;{\mathrm{hard}}(p^{(d)}) \longrightarrow \frac{1}{2} + \left(\Phi(a&#95;v) - \frac{1}{2}\right) F^&#42;&#95;{\mathrm{test}}, \qquad F^&#42;&#95;{\mathrm{test}} := \mathbb{P}\!\left(Z&#95;1 + a&#95;k \cos\theta^&#42; > \max&#95;{t=2,\dots,T} Z&#95;t\right).$$

*Proof.* Without loss of generality $q&#95;{\mathrm{test}} = 1$. Decompose the logit vector $u(p^{(d)}) := X&#95;{\mathrm{test}} p^{(d)} \in \mathbb{R}^T$ into the value-noise-free component $u^{(0)}&#95;t := p^{(d)}&#95;{\mathrm{key}}(a&#95;k \mathbf{1}&#95;{t=1} + \xi&#95;{t,\mathrm{key}}) + (\tilde{p}^{(d)})^\top \tilde{\xi}&#95;t$ and the residual $\Delta&#95;t := p^{(d)}&#95;{\mathrm{val}}(y&#95;{\mathrm{test}} a&#95;v \mathbf{1}&#95;{t=1} + \xi&#95;{t,\mathrm{val}})$. Conditioned on $(p^{(d)}, y&#95;{\mathrm{test}})$, $u^{(0)}$ is independent of $\xi&#95;{\cdot,\mathrm{val}}$ and distributed as $\mathcal{N}(p^{(d)}&#95;{\mathrm{key}} a&#95;k e&#95;1,\, ((p^{(d)}&#95;{\mathrm{key}})^2 + \|\tilde{p}^{(d)}\|&#95;2^2) I&#95;T)$. Since $p^{(d)}&#95;{\mathrm{val}} \xrightarrow{\mathbb{P}} 0$, $\|\Delta\|&#95;\infty \xrightarrow{\mathbb{P}} 0$, while $((p^{(d)}&#95;{\mathrm{key}}, \|\tilde{p}^{(d)}\|&#95;2)) \xrightarrow{\mathbb{P}} (c&#95;k^&#42;, r^&#42;)$ yields $u^{(0)} \xrightarrow{d} u^&#42;$. Because $\tilde{\zeta}&#95;t := y&#95;{\mathrm{test}} \xi&#95;{t,\mathrm{val}} \stackrel{\text{iid}}{\sim} \mathcal{N}(0, 1)$ is independent of $(y&#95;{\mathrm{test}}, u^{(0)}, p^{(d)})$ and $s(\beta&#95;{\mathrm{temp}} \cdot)$ is Lipschitz on $\mathbb{R}^T$, Slutsky's theorem and continuous mapping give
$$y&#95;{\mathrm{test}} f(X&#95;{\mathrm{test}}; \beta&#95;{\mathrm{temp}} p^{(d)}) = a&#95;v s&#95;1\big(\beta&#95;{\mathrm{temp}} (u^{(0)} + \Delta)\big) + \sum&#95;{t=1}^T s&#95;t\big(\beta&#95;{\mathrm{temp}} (u^{(0)} + \Delta)\big)\tilde{\zeta}&#95;t \xrightarrow{d} a&#95;v s&#95;1(\beta&#95;{\mathrm{temp}} u^&#42;) + \|s(\beta&#95;{\mathrm{temp}} u^&#42;)\|&#95;2 W,$$
with $W \sim \mathcal{N}(0, 1)$ independent of $u^&#42;$. Since $\|s(\beta&#95;{\mathrm{temp}} u^&#42;)\|&#95;2 \ge 1/\sqrt{T} > 0$ deterministically, the limiting distribution has zero mass at $0$, so Portmanteau's theorem gives $\mathbb{P}(y&#95;{\mathrm{test}} f > 0) \to \mathbb{P}(a&#95;v s&#95;1(\beta&#95;{\mathrm{temp}} u^&#42;) + \|s(\beta&#95;{\mathrm{temp}} u^&#42;)\|&#95;2 W > 0) = \mathbb{E}[\Phi(a&#95;v s&#95;1(\beta&#95;{\mathrm{temp}} u^&#42;)/\|s(\beta&#95;{\mathrm{temp}} u^&#42;)\|&#95;2)]$. For Part 2, because $M^&#42; > 0$, the top-two gap $u^{(0)}&#95;{(1)} - u^{(0)}&#95;{(2)}$ has a continuous atomless limit $\Omega&#95;{\mathbb{P}}(1)$ while $\|\Delta\|&#95;\infty \xrightarrow{\mathbb{P}} 0$, so $\mathbb{P}(\hat{q} \neq \arg\max&#95;t u^{(0)}&#95;t) \to 0$. Conditioning on $\{\arg\max&#95;t u^{(0)}&#95;t = 1\}$ (probability $\to F^&#42;&#95;{\mathrm{test}}$, independent of $\tilde{\zeta}$) yields $\Phi(a&#95;v)$ vs. $\Phi(0) = 1/2$ when $\hat{q} \ge 2$. $\blacksquare$

*Remark (Low-$a&#95;k$ softmax vs. hard sparsification):* At $\beta&#95;{\mathrm{temp}} \to 0^+$ (uniform pooling $s&#95;t = 1/T$), Part 1 gives $\Phi(a&#95;v/\sqrt{T})$. By concavity of $\Phi$ on $[0,\infty)$, when $a&#95;k$ is small ($F^&#42;&#95;{\mathrm{test}} \approx 1/T$) and $a&#95;v$ is small/moderate, hard selection yields $\frac{1}{2} + (\Phi(a&#95;v) - \frac{1}{2})/T \approx \frac{1}{2} + \frac{a&#95;v}{T\sqrt{2\pi}}$, losing a $\sqrt{T}$ margin factor compared with $\Phi(a&#95;v/\sqrt{T}) \approx \frac{1}{2} + \frac{a&#95;v}{\sqrt{2\pi T}}$—quantifying why premature sparsification onto non-signal tokens degrades test accuracy in $\text{low-}\rho$ `OVER` runs (`RESULTS 1`: test accuracy `0.50-0.52` at $\rho \le 1$).

---

## 4. Soft-margin Att-SVM CGMT across all $\alpha > 0$ (`Theorem 4`)

To obtain bounded, non-degenerate solutions on both sides of $\alpha&#95;c(\rho, T)$, consider the sequence-level soft-margin Att-SVM with $O(1/d)$ per-sample slack weight ($\tilde{C} > 0$ fixed, $n/d \to \alpha \in (0, \infty)$, $T \ge 2$, $a&#95;v \ge 0$, $a&#95;k = \rho \ge 0$):
$$\min&#95;{p \in \mathbb{R}^d,\, \xi \ge 0} \ \frac{1}{2}\|p\|&#95;2^2 + \frac{\tilde{C}}{d}\sum&#95;{i=1}^n \xi&#95;i \quad \text{s.t.} \quad (x&#95;{i,1} - x&#95;{i,t})^\top p \ge 1 - \xi&#95;i \ \forall\, i \in [n],\ t \ge 2.$$
Equivalently, $p&#95;{\mathrm{soft}}$ minimizes the $1$-strongly convex unconstrained objective
$$L&#95;{\mathrm{PO}}(p) := \frac{1}{2}\|p\|&#95;2^2 + \frac{\tilde{C}}{d}\sum&#95;{i=1}^n \max\!\Big(0,\, \max&#95;{t \ge 2}\big(1 - (x&#95;{i,1} - x&#95;{i,t})^\top p\big)\Big).$$

### 4.1 Exact rescaled minimax and 3D scalar problem

Using $z&#95;i = B&#95;m \lambda&#95;i \in C&#95;T^\circ$ with $\mathbf{1}^\top \lambda&#95;i = -(z&#95;i)&#95;1 \le \tilde{C}$ on the compact truncated cone
$$C^\circ&#95;{\le \tilde{C}} := \{z \in C&#95;T^\circ : -z&#95;1 \le \tilde{C}\}, \qquad \max&#95;{\tilde{z} \in C^\circ&#95;{\le \tilde{C}}} \|\tilde{z}\|&#95;2 \le \sqrt{2}\,\tilde{C},$$
we have the exact dual identity $\max&#95;{\tilde{z}&#95;i \in C^\circ&#95;{\le \tilde{C}}} \langle \tilde{z}&#95;i, X&#95;i p - e&#95;1 \rangle = \tilde{C}\,\max(0, \max&#95;{t \ge 2}(1 - (x&#95;{i,1} - x&#95;{i,t})^\top p))$ (since $\mathbf{1}&#95;T \perp C&#95;T^\circ$, $X&#95;i p$ can be replaced by $\tilde{G}&#95;i \tilde{p} + p&#95;{\mathrm{key}}\Xi&#95;{i,\mathrm{key}} + p&#95;{\mathrm{val}}\Xi&#95;{i,\mathrm{val}}$). Hence
$$L&#95;{\mathrm{PO}}(p) = \frac{1}{2}(p&#95;{\mathrm{val}}^2 + p&#95;{\mathrm{key}}^2 + \|\tilde{p}\|&#95;2^2) + \max&#95;{\tilde{z} \in (C^\circ&#95;{\le \tilde{C}})^n} \frac{1}{d}\Big(\langle \tilde{z}, \tilde{G}\tilde{p} \rangle + \sum&#95;{i=1}^n \langle \tilde{z}&#95;i,\, p&#95;{\mathrm{key}}\Xi&#95;{i,\mathrm{key}} + p&#95;{\mathrm{val}}\Xi&#95;{i,\mathrm{val}} - e&#95;1 \rangle\Big).$$
Define the scalar soft-margin function $\Psi&#95;{\mathrm{soft}} : \mathbb{R}^2 \times \mathbb{R}&#95;{\ge 0} \to \mathbb{R}$ by
$$\Psi&#95;{\mathrm{soft}}(c&#95;v, c&#95;k, r) := \frac{1}{2}(c&#95;v^2 + c&#95;k^2 + r^2) + \sup&#95;{\beta > 0} \left\{ -\frac{r \beta}{2} + \alpha\,\mathbb{E}\!\left[\max&#95;{\tilde{z} \in C^\circ&#95;{\le \tilde{C}}} \left( \langle \tilde{z},\, r g + c&#95;k \Xi&#95;{\mathrm{key}} + c&#95;v \Xi&#95;{\mathrm{val}} - e&#95;1 \rangle - \frac{r}{2\beta}\|\tilde{z}\|&#95;2^2 \right)\right] \right\}$$
(evaluated at $r = 0$ directly as $\frac{1}{2}(c&#95;v^2 + c&#95;k^2) + \alpha\,\mathbb{E}[\max&#95;{\tilde{z} \in C^\circ&#95;{\le \tilde{C}}} \langle \tilde{z}, c&#95;k \Xi&#95;{\mathrm{key}} + c&#95;v \Xi&#95;{\mathrm{val}} - e&#95;1 \rangle]$).

**Sanity check ($\tilde{C} \to \infty$ recovers Section 3):** Completing the square over the full cone $C&#95;T^\circ$ gives $\max&#95;{\tilde{z} \in C&#95;T^\circ}(\langle \tilde{z}, u \rangle - \frac{r}{2\beta}\|\tilde{z}\|&#95;2^2) = \frac{\beta}{2r}\mathrm{dist}^2(u, C&#95;T)$, and maximizing over $\beta > 0$ enforces $\sqrt{\alpha\,\mathbb{E}[\mathrm{dist}^2(u, C&#95;T)]} \le r$, recovering Section 3.1 identically.

### 4.2 Complete convergence proof (`Theorem 4` and `Corollary 4.1`)

**Theorem 4 (Soft-margin Att-SVM CGMT for all $\alpha > 0$).** Fix $T \ge 2$, $\tilde{C} > 0$, $a&#95;v \ge 0$, $a&#95;k = \rho \ge 0$, and let $n, d \to \infty$ with $n/d \to \alpha \in (0, \infty)$. Then $\Psi&#95;{\mathrm{soft}}$ is continuous and $1$-strongly convex on $\mathbb{R}^2 \times \mathbb{R}&#95;{\ge 0}$ with a unique global minimizer $(0, c&#95;k^{\mathrm{soft}}, r^{\mathrm{soft}})$. Moreover, for every $\eta > 0$ there exist $C, c > 0$ (depending on $\alpha, \tilde{C}, \rho, a&#95;v, T, \eta$) such that for all sufficiently large $d$, the unique minimizer $p&#95;{\mathrm{soft}} = (p&#95;{\mathrm{soft},\mathrm{val}}, p&#95;{\mathrm{soft},\mathrm{key}}, \tilde{p}&#95;{\mathrm{soft}})$ satisfies
$$\mathbb{P}\!\left(\big\|(p&#95;{\mathrm{soft},\mathrm{val}},\, p&#95;{\mathrm{soft},\mathrm{key}},\, \|\tilde{p}&#95;{\mathrm{soft}}\|&#95;2) - (0, c&#95;k^{\mathrm{soft}}, r^{\mathrm{soft}})\big\|&#95;2 \le \eta\right) \ge 1 - C e^{-c d}.$$

*Proof.*
1. *Deterministic norm bound and properties of $\Psi&#95;{\mathrm{soft}}$:* Testing $p = 0$ gives $L&#95;{\mathrm{PO}}(p&#95;{\mathrm{soft}}) \le L&#95;{\mathrm{PO}}(0) = \tilde{C} n / d$. Hence for all $d$ with $n/d \le 2\alpha$, $\|p&#95;{\mathrm{soft}}\|&#95;2 \le M&#95;{\mathrm{soft}} := \sqrt{4\alpha \tilde{C}} = O(1)$ **deterministically**. For $\Psi&#95;{\mathrm{soft}}$, note that for each fixed $(\tilde{z}, \beta > 0)$, $(c&#95;v, c&#95;k, r) \mapsto \langle \tilde{z}, rg + c&#95;k\Xi&#95;{\mathrm{key}} + c&#95;v\Xi&#95;{\mathrm{val}} - e&#95;1 \rangle - \frac{r}{2\beta}\|\tilde{z}\|&#95;2^2$ is affine, so taking $\max&#95;{\tilde{z}}$, $\mathbb{E}$, subtracting $r\beta/2$, and taking $\sup&#95;{\beta > 0}$ yields a convex function (for continuity at $r = 0$, note $\beta = \sqrt{r}$ gives $-\frac{r\beta}{2} = O(r^{3/2})$ and $\frac{r}{2\beta}\|\tilde{z}\|&#95;2^2 = O(\sqrt{r})$ uniformly on $C^\circ&#95;{\le \tilde{C}}$). Adding $\frac{1}{2}(c&#95;v^2 + c&#95;k^2 + r^2)$ makes $\Psi&#95;{\mathrm{soft}}$ **$1$-strongly convex** and coercive with a unique minimum $\Psi&#95;{\mathrm{soft}}^&#42;$ attained at $(c&#95;v^{\mathrm{soft}}, c&#95;k^{\mathrm{soft}}, r^{\mathrm{soft}})$. By balanced labels and symmetric $\xi&#95;{\cdot,\mathrm{val}}$, $\Psi&#95;{\mathrm{soft}}(-c&#95;v, c&#95;k, r) = \Psi&#95;{\mathrm{soft}}(c&#95;v, c&#95;k, r)$, so $c&#95;v^{\mathrm{soft}} = 0$.
2. *Auxiliary concentration (exact scaling with $\eta&#95;h := \|h\|&#95;2/\sqrt{d}$):* For $(c&#95;v, c&#95;k, r) \in B&#95;2^3(M&#95;{\mathrm{soft}})$, set $u&#95;i := r g&#95;i + c&#95;k \Xi&#95;{i,\mathrm{key}} + c&#95;v \Xi&#95;{i,\mathrm{val}} - e&#95;1$ and define the finite-$n$ CGMT auxiliary value
   $$\phi&#95;{\mathrm{AO}}(c&#95;v, c&#95;k, r; g, h, \Xi) := \frac{1}{2}(c&#95;v^2 + c&#95;k^2 + r^2) + \max&#95;{\tilde{z} \in (C^\circ&#95;{\le \tilde{C}})^n} \left( \frac{1}{d}\sum&#95;{i=1}^n \langle \tilde{z}&#95;i, u&#95;i \rangle - \eta&#95;h r \sqrt{\frac{1}{d}\sum&#95;{i=1}^n \|\tilde{z}&#95;i\|&#95;2^2} \right).$$
   Set $S := \frac{1}{d}\sum&#95;{i=1}^n \|\tilde{z}&#95;i\|&#95;2^2$. For $n/d \le 2\alpha$, $\|\tilde{z}&#95;i\|&#95;2^2 \le 2\tilde{C}^2$ gives $0 \le S \le 4\alpha \tilde{C}^2 =: \bar{B}^2$ where $\bar{B} = 2\sqrt{\alpha}\tilde{C} = O(1)$. Let $\phi&#95;{\mathrm{AO}}^{(1)}$ denote $\phi&#95;{\mathrm{AO}}$ with $\eta&#95;h$ replaced by $1$; deterministically, $|\phi&#95;{\mathrm{AO}} - \phi&#95;{\mathrm{AO}}^{(1)}| \le |\eta&#95;h - 1| M&#95;{\mathrm{soft}} \bar{B}$. Moreover, whenever $r > 0$, substituting $-\sqrt{S} = \sup&#95;{\beta \in (0, \bar{B}]}(-\frac{\beta}{2} - \frac{S}{2\beta})$ and interchanging the two suprema $\max&#95;{\tilde{z}}$ and $\sup&#95;{\beta}$ gives
   $$\phi&#95;{\mathrm{AO}}^{(1)}(c&#95;v, c&#95;k, r) = \frac{1}{2}(c&#95;v^2 + c&#95;k^2 + r^2) + \sup&#95;{\beta \in (0, \bar{B}]} Q&#95;n(\beta; r), \qquad Q&#95;n(\beta; r) := -\frac{r\beta}{2} + \frac{1}{d}\sum&#95;{i=1}^n m&#95;r(\beta; u&#95;i),$$
   with population counterpart $Q(\beta; r) := -\frac{r\beta}{2} + \alpha\,\mathbb{E}[m&#95;r(\beta; u&#95;1)]$, where $m&#95;r(\beta; u) := \max&#95;{\tilde{z} \in C^\circ&#95;{\le \tilde{C}}} (\langle \tilde{z}, u \rangle - \frac{r}{2\beta}\|\tilde{z}\|&#95;2^2)$ satisfies $0 \le m&#95;r(\beta; u) \le \min\big(\sqrt{2}\tilde{C}\|u\|&#95;2,\, \frac{\beta}{2r}\|u\|&#95;2^2\big)$. Fix $\eta > 0$; on the $\chi&#95;{d-2}$ tail event $|\eta&#95;h - 1| \le \frac{\eta^2}{16 M&#95;{\mathrm{soft}}\bar{B}}$ (probability $\ge 1 - 2e^{-c&#95;h d}$), $|\phi&#95;{\mathrm{AO}} - \phi&#95;{\mathrm{AO}}^{(1)}| \le \eta^2 / 16$.
3. *Upper bound at $(0, c&#95;k^{\mathrm{soft}}, r^{\mathrm{soft}})$:*
   - If $r^{\mathrm{soft}} = 0$, $L&#95;{\mathrm{PO}}(p&#95;{\mathrm{soft}}) \le L&#95;{\mathrm{PO}}(0, c&#95;k^{\mathrm{soft}}, 0) = \frac{1}{2}(c&#95;k^{\mathrm{soft}})^2 + \frac{1}{d}\sum&#95;{i=1}^n \max&#95;{\tilde{z}&#95;i \in C^\circ&#95;{\le \tilde{C}}} \langle \tilde{z}&#95;i, u&#95;{0,i} \rangle$ with $u&#95;{0,i} := c&#95;k^{\mathrm{soft}} \Xi&#95;{i,\mathrm{key}} - e&#95;1$, whose sub-Gaussian summands are bounded by $\sqrt{2}\tilde{C}\|u&#95;{0,i}\|&#95;2$, giving $L&#95;{\mathrm{PO}}(p&#95;{\mathrm{soft}}) \le \Psi&#95;{\mathrm{soft}}^&#42; + \eta^2/8$ w.p. $\ge 1 - 2e^{-c&#95;0 d}$.
   - If $r^{\mathrm{soft}} > 0$, apply Sion's minimax theorem on $B&#95;2^{d-2}(r^{\mathrm{soft}}) \times (C^\circ&#95;{\le \tilde{C}})^n$ in the PO followed by CGMT (Thrampoulidis et al. 2015, Theorem 3(ii)) to $\Phi&#95;{\mathrm{PO}}^{(r^{\mathrm{soft}})}(\tilde{G}) := \min&#95;{\|\tilde{p}\|&#95;2 \le r^{\mathrm{soft}}} L&#95;{\mathrm{PO}}(0, c&#95;k^{\mathrm{soft}}, \tilde{p})$:
     $$\mathbb{P}\big(\Phi&#95;{\mathrm{PO}}^{(r^{\mathrm{soft}})}(\tilde{G}) \ge t\big) \le 2\,\mathbb{P}\!\left(\max&#95;{\tilde{z} \in (C^\circ&#95;{\le \tilde{C}})^n} \min&#95;{\|\tilde{p}\|&#95;2 \le r^{\mathrm{soft}}} \mathcal{A}(\tilde{p}, \tilde{z}) \ge t\right),$$
     where $\mathcal{A}(\tilde{p}, \tilde{z}) = \frac{1}{2}((c&#95;k^{\mathrm{soft}})^2 + \|\tilde{p}\|&#95;2^2) + \frac{1}{d}(\|\tilde{p}\|&#95;2\langle g, \tilde{z} \rangle - \|\tilde{z}\|&#95;2\langle h, \tilde{p} \rangle + \sum&#95;i \langle \tilde{z}&#95;i, c&#95;k^{\mathrm{soft}}\Xi&#95;{i,\mathrm{key}} - e&#95;1 \rangle)$. Plugging in $\tilde{p}&#95;0 := r^{\mathrm{soft}} h / \|h\|&#95;2$ ($r^{\mathrm{soft}} e&#95;1$ if $h=0$) inside $\min&#95;{\|\tilde{p}\|&#95;2 \le r^{\mathrm{soft}}}$ upper-bounds the RHS by $\phi&#95;{\mathrm{AO}}(0, c&#95;k^{\mathrm{soft}}, r^{\mathrm{soft}})$. To bound $\sup&#95;{\beta \in (0, \bar{B}]} Q&#95;n(\beta; r^{\mathrm{soft}})$ uniformly: set $\beta&#95;{\min} := \frac{\eta^2 r^{\mathrm{soft}}}{64 \alpha \mathbb{E}[\|u&#95;1\|&#95;2^2]}$. Since $\frac{1}{d}\sum&#95;{i=1}^n \|u&#95;i\|&#95;2^2 \le 2\alpha \mathbb{E}[\|u&#95;1\|&#95;2^2]$ w.p. $1 - 2e^{-c&#95;u n}$ (Bernstein) and $\lim&#95;{\beta \downarrow 0} Q(\beta; r^{\mathrm{soft}}) = 0 \implies \sup&#95;{\beta > 0} Q(\beta; r^{\mathrm{soft}}) \ge 0$, every $\beta \in (0, \beta&#95;{\min}]$ satisfies $Q&#95;n(\beta; r^{\mathrm{soft}}) \le \frac{\beta&#95;{\min}}{2 r^{\mathrm{soft}}}\frac{1}{d}\sum&#95;i \|u&#95;i\|&#95;2^2 \le \frac{\eta^2}{64} \le \sup&#95;{\beta > 0} Q(\beta; r^{\mathrm{soft}}) + \frac{\eta^2}{64}$. On the bounded interval $[\beta&#95;{\min}, \bar{B}]$, $\beta \mapsto m&#95;{r^{\mathrm{soft}}}(\beta; u&#95;i)$ is deterministically $(r^{\mathrm{soft}}\tilde{C}^2 / \beta&#95;{\min}^2)$-Lipschitz in $\beta$ uniformly in $u&#95;i$ (because $\|\tilde{z}\|&#95;2^2 \le 2\tilde{C}^2$), so $Q&#95;n(\cdot; r^{\mathrm{soft}})$ has a $d$-independent Lipschitz constant; covering $[\beta&#95;{\min}, \bar{B}]$ by an $O(1)$-size 1D net and applying sub-Gaussian Hoeffding/Bernstein to $m&#95;{r^{\mathrm{soft}}}(\beta; u&#95;i)$ yields $\sup&#95;{\beta \in (0, \bar{B}]} Q&#95;n(\beta; r^{\mathrm{soft}}) \le \sup&#95;{\beta > 0} Q(\beta; r^{\mathrm{soft}}) + \frac{\eta^2}{32}$ w.p. $1 - C&#95;1 e^{-c&#95;1 d}$. Combining with Step 2 shows $L&#95;{\mathrm{PO}}(p&#95;{\mathrm{soft}}) \le \Phi&#95;{\mathrm{PO}}^{(r^{\mathrm{soft}})}(\tilde{G}) \le \Psi&#95;{\mathrm{soft}}^&#42; + \frac{\eta^2}{8}$ w.p. $\ge 1 - C&#95;2 e^{-c&#95;2 d}$.
4. *Lower bound on $K&#95;\eta$ via global $O(1)$-Lipschitz 3D net and Gordon's lemma:* Define $K&#95;\eta := \{(c&#95;v, c&#95;k, r) \in B&#95;2^3(M&#95;{\mathrm{soft}}) : \|(c&#95;v, c&#95;k, r) - (0, c&#95;k^{\mathrm{soft}}, r^{\mathrm{soft}})\|&#95;2 \ge \eta\}$. By $1$-strong convexity of $\Psi&#95;{\mathrm{soft}}$, $\Psi&#95;{\mathrm{soft}}(c&#95;v, c&#95;k, r) \ge \Psi&#95;{\mathrm{soft}}^&#42; + \frac{1}{2}\eta^2$ on all of $K&#95;\eta$. Define the sphere-constrained value (for all $r \ge 0$, with $S^{d-3}(0) = \{0\}$):
   $$L&#95;{\mathrm{sph}}(c&#95;v, c&#95;k, r; \tilde{G}) := \min&#95;{\hat{p} \in S^{d-3}} L&#95;{\mathrm{PO}}(c&#95;v, c&#95;k, r \hat{p}) \qquad (\forall\, (c&#95;v, c&#95;k, r) \in K&#95;\eta).$$
   On the high-probability event $\|\tilde{G}\|&#95;{\mathrm{op}} \le C&#95;G \sqrt{d}$ and $\max(\|\Xi&#95;{\mathrm{key}}\|&#95;2, \|\Xi&#95;{\mathrm{val}}\|&#95;2) \le C&#95;\Xi \sqrt{d}$ (prob $\ge 1 - 6 e^{-c&#95;G d}$), every term inside the $\max&#95;{\tilde{z}}$ for fixed $(\hat{p}, \tilde{z})$ has partial derivatives in $(c&#95;v, c&#95;k, r)$ bounded uniformly by $M&#95;{\mathrm{soft}} + 2\sqrt{\alpha}\tilde{C}(C&#95;G + C&#95;\Xi) =: L&#95;0 = O(1)$ **even at $r = 0$** (since $\frac{1}{d}\|\tilde{z}\|&#95;2 \|\tilde{G}\hat{p}\|&#95;2 \le \frac{\sqrt{2n}\tilde{C}}{d} C&#95;G\sqrt{d}$). Hence $L&#95;{\mathrm{sph}}(\cdot; \tilde{G})$ is $2 L&#95;0$-Lipschitz on $K&#95;\eta$. Cover $K&#95;\eta$ by a constant-size 3D net $\mathcal{M}$ of mesh $\eta^2 / (16 L&#95;0)$. At each net point $(c&#95;v', c&#95;k', r') \in \mathcal{M}$, Gordon's comparison lemma on $S^{d-3}(r') \times (C^\circ&#95;{\le \tilde{C}})^n$ (requiring no convexity of $S^{d-3}(r')$; trivial when $r' = 0$) yields
   $$\mathbb{P}\!\left(L&#95;{\mathrm{sph}}(c&#95;v', c&#95;k', r'; \tilde{G}) \le \Psi&#95;{\mathrm{soft}}^&#42; + \frac{5\eta^2}{16}\right) \le 2\,\mathbb{P}\!\left(\phi&#95;{\mathrm{AO}}(c&#95;v', c&#95;k', r'; g, h, \Xi) \le \Psi&#95;{\mathrm{soft}}^&#42; + \frac{5\eta^2}{16}\right).$$
   Because $\phi&#95;{\mathrm{AO}}^{(1)}$ is a $\sup&#95;{\beta > 0}$, choosing **one deterministic** $\beta&#95;0 = \beta&#95;0(c&#95;v', c&#95;k', r') > 0$ attaining within $\eta^2/16$ of $\Psi&#95;{\mathrm{soft}}(c&#95;v', c&#95;k', r')$ gives $\phi&#95;{\mathrm{AO}}^{(1)}(c&#95;v', c&#95;k', r') \ge \frac{1}{2}(c&#95;v'^2 + c&#95;k'^2 + r'^2) + Q&#95;n(\beta&#95;0; r')$ (or direct $r'=0$ sum when $r'=0$). By sub-Gaussian concentration at this fixed $\beta&#95;0$ and Step 2's $\eta&#95;h$ bound, $\phi&#95;{\mathrm{AO}}(c&#95;v', c&#95;k', r') \ge \Psi&#95;{\mathrm{soft}}(c&#95;v', c&#95;k', r') - \frac{3\eta^2}{16} \ge \Psi&#95;{\mathrm{soft}}^&#42; + \frac{5\eta^2}{16}$ w.p. $\ge 1 - 4 e^{-c&#95;3 d}$. A union bound over $|\mathcal{M}| = O(1)$ gives $\min&#95;{K&#95;\eta} L&#95;{\mathrm{sph}}(\cdot; \tilde{G}) \ge \Psi&#95;{\mathrm{soft}}^&#42; + \frac{\eta^2}{4}$ w.p. $\ge 1 - C&#95;3 e^{-c&#95;3 d}$. Comparing $\frac{\eta^2}{8} < \frac{\eta^2}{4}$ excludes $K&#95;\eta$. $\blacksquare$

**Corollary 4.1 (Non-degeneracy, high-$\alpha$ corner $p&#95;{\mathrm{soft}} = 0$, key alignment, and test accuracy).** Let $M&#95;{\mathrm{soft}}^&#42; := \sqrt{(c&#95;k^{\mathrm{soft}})^2 + (r^{\mathrm{soft}})^2}$.
1. *Non-degenerate regime ($M&#95;{\mathrm{soft}}^&#42; > 0$):* Whenever $\rho > \mathbb{E}[\max&#95;{t=2,\dots,T} Z&#95;t]$ (including every $\rho > 0$ at $T = 2$), moving along $+e&#95;{\mathrm{key}}$ strictly reduces $\Psi&#95;{\mathrm{soft}}(0, c&#95;k, 0)$ at $c&#95;k = 0^+$, ensuring $c&#95;k^{\mathrm{soft}} > 0$ and $M&#95;{\mathrm{soft}}^&#42; > 0$ for **all** $\alpha > 0, \tilde{C} > 0$. Setting $\cos\theta&#95;{\mathrm{soft}}^&#42; := c&#95;k^{\mathrm{soft}} / M&#95;{\mathrm{soft}}^&#42;$, Theorem 4 and Corollary 3.3 imply $\cos(p&#95;{\mathrm{soft}}, e&#95;{\mathrm{key}}) \xrightarrow{\mathbb{P}} \cos\theta&#95;{\mathrm{soft}}^&#42;$,
   $$F&#95;{\mathrm{test}}(p&#95;{\mathrm{soft}}) \xrightarrow{\mathbb{P}} \mathbb{P}\!\left(Z&#95;1 + \rho\cos\theta&#95;{\mathrm{soft}}^&#42; > \max&#95;{t \ge 2} Z&#95;t\right), \qquad \mathrm{Acc}&#95;{\mathrm{test}}(\beta&#95;{\mathrm{temp}} p&#95;{\mathrm{soft}}) \longrightarrow \mathbb{E}\!\left[\Phi\!\left(\frac{a&#95;v s&#95;1(\beta&#95;{\mathrm{temp}} u&#95;{\mathrm{soft}}^&#42;)}{\|s(\beta&#95;{\mathrm{temp}} u&#95;{\mathrm{soft}}^&#42;)\|&#95;2}\right)\right]$$
   for every fixed $\beta&#95;{\mathrm{temp}} \in (0, \infty)$, with $u&#95;{\mathrm{soft},t}^&#42; := M&#95;{\mathrm{soft}}^&#42;(Z&#95;t + \rho\cos\theta&#95;{\mathrm{soft}}^&#42; \mathbf{1}&#95;{t=1})$.
2. *Degenerate corner at large $\alpha$ when $\rho < \mathbb{E}[\max&#95;{t \ge 2} Z&#95;t]$:* Because every unit direction $\hat{p} \in S^{d-1}$ faces a $(T-1)$-way tie at $p = 0$ with $\mathbb{E}[\max&#95;{t \ge 2}(x&#95;{i,t} - x&#95;{i,1})^\top \hat{p}] \ge -\rho + \mathbb{E}[\max&#95;{t=2}^T Z&#95;t] > 0$, when $\alpha$ is sufficiently large ($0 \in \mathrm{int}(\partial L&#95;{\mathrm{PO}}(0))$ w.h.p.), $p&#95;{\mathrm{soft}} = 0$ identically w.h.p. (so $M&#95;{\mathrm{soft}}^&#42; = 0$).

**Important scope boundary (Check `C3`):** Theorem 4 and Corollary 4.1 cover this convex sequence-level soft-margin QP, **not** the non-convex `softmax`-inside-`softplus` ERM objective trained in `src/attnmargin/model.py` (whose finite minimizer in `UNDER` has a smooth nonzero gradient $\mathbb{E}[\nabla L(0)] \propto -a&#95;v a&#95;k e&#95;{\mathrm{key}}$ at $p = 0$ without the subdifferential corner of Part 2). In the infeasible regime ($\alpha > \alpha&#95;c$), trained softmax ERM must be analyzed by replica/AMP methods (Duranthon et al., `arXiv:2509.21936`) and tested empirically against Theorem 4 (`C3` in `HYPOTHESES.md`).

---

## 5. Mechanisms Behind Empirical Observations (Stage 1, Stage 2B, Stage 2D)

* **Why OVER sparsifies at low $\rho$ ($\rho \in \{0.1, 0.25\}$, Check `C2`, Heuristic / Open):** Both `plant_feasible` and `score_feasible` are `0/20`, yet GD drives top-token training mass $M \to 0.99999$. In a 24-token sequence, roughly $T/2 = 12$ tokens have positive label-aligned score $y&#95;i v^\top x&#95;{it} > 0$. GD does not need the global argmax token to be separable; it only needs *one* feasible assignment among those $\sim 12^n$ valid choices, converging to a locally optimal $\mathrm{SVM}(\mathrm{opt}^{\mathrm{GD}})$ (Tarzanagh et al., `2306.13596`, Section 2.2).
* **Why Stage 2B real windows look more selectable than Gaussian noise (Heuristic / Open):** Setting `opt = argmax_t (y_i r_t)` picks the largest signed-return day in each 20-day window. Unsigned intraday range (`log(H/L)`) and volume (`volume z-score`) correlate positively with $|r&#95;t|$ regardless of whether $y&#95;i = +1$ or $-1$. Weighting range and volume therefore makes `opt` easier to separate across batches even when labels carry zero signal, matching the near-equality of real (`0.245`) and label-permuted (`0.240`) feasibility over Gaussian (`0.1525`) at $n&#95;b = 4$.
* **Why a single-window ($n&#95;b = 1$) binary feasibility gate is vacuous (Proved):**
  1. When `opt = argmax_t (y_i v^\top x_{it})`, setting $p = y&#95;i v$ separates `opt` on $100\%$ of single windows automatically.
  2. When $d \ge T - 1$ (e.g., Stage 2A `all-MiniLM-L6-v2` with $d = 384, T \le 64$), tokens in general position are affinely independent, so *any* chosen token is a vertex of their convex hull and is feasible on $100\%$ of single windows.
  A non-vacuous Stage 2D test therefore requires normalized margin width $(\|p&#95;{\mathrm{mm}}\| \cdot \overline{\|x\|})^{-1}$, multi-window batches ($n&#95;b > 1$), or soft-margin slack.

---

## 6. Stage 2B Excess Mechanism: Copula Dependence vs. Heavy Tails & LayerNorm Reconciliation (2026-12-15)

**Background.** Stage 2B (`RESULTS 4`, `results/stage2b_test.json`) found real OHLCV return windows exceed the Gaussian Att-SVM feasibility baseline by up to `+0.092` at $n&#95;b = 4$ (`0.245` vs. `0.1525`), with label-permuted data matching real data (`0.240`). Two competing explanations appeared in subsequent runs:
1. *Superseded heavy-tail hypothesis (`scripts/20_ablation_layernorm_heavytail_ar1.py`, `results/ablation_multi.json`, `B = 400`, 5 seeds):* attributed the excess primarily to **marginal heavy-tailed norms** (`pareto_alpha2` CV = `2.89`, `+0.0700` at $n&#95;b=4$), claimed dependence plays a minor role (`ar1_rho09`: `0.0000`), and reported that LayerNorm removes the excess (`layernorm_pareto_alpha2`: `-0.0075`).
2. *Pre-registered `R2b` check (`scripts/22_check_r2b.py`, `results/checks/r2b.json`, `B = 4,000`):* kept real heavy tails intact while shuffling `(log(H/L), z)` within windows (`c2_shuffle_unsigned`) and saw excess collapse (`+0.0167` at $n&#95;b=4$, `-0.0075` at $n&#95;b=3$), while stripping heavy tails via rank-Gaussianization (`c1_rank_gauss`) **nearly doubled** excess (`+0.1742` at $n&#95;b=4$, `+0.2105` at $n&#95;b=3$).

To adjudicate both hypotheses quantitatively, `scripts/25_reconcile_stage2b_layernorm_copula.py` (`results/checks/stage2b_reconcile.json`, $B = 4,000$ batches, 99% Wilson/normal intervals) tested real OHLCV, rank-Gaussianized, unsigned-shuffled, symmetric vs. one-sided Pareto, Student-$t&#95;3$, and pure Gaussian $|r&#95;t|$-copula distributions both unnormalized and after per-token LayerNorm ($x&#95;t \leftarrow x&#95;t / \|x&#95;t\|&#95;2$), comparing every LayerNorm condition against the **same-geometry `ln_iid_gauss` null**.

### 6.1 Summary table ($T = 20, D = 5, B = 4,000$, excess vs. same-geometry i.i.d. Gaussian)

| Condition | Norm CV | Opt/Med Norm | Pairwise Cos | $n&#95;b = 3$ Excess | $n&#95;b = 4$ Excess [99% CI] | Survives LN (`vs ln_iid`) at $n&#95;b = 4$? |
|---|---|---|---|---|---|---|
| `real_full` (OHLCV) | `0.83` | `1.90` | `+0.0070` | `+0.0995` | **`+0.0898`** `[+0.0674, +0.1121]` | **No:** `-0.0003` `[-0.0192, +0.0187]` |
| `real_rank_gauss` (Gaussian marginals, real copula) | `0.43` | `1.50` | `+0.0067` | `+0.2067` | **`+0.1760`** `[+0.1522, +0.1998]` | **No:** `+0.0043` `[-0.0148, +0.0233]` |
| `gauss_absr_copula` ($\mathcal{N}(0,1)$ marginals, $\mathrm{Cov}=I&#95;5$, $|r&#95;t|\leftrightarrow\text{cols }1,4$) | `0.34` | `1.37` | `+0.0018` | `+0.1628` | **`+0.1270`** `[+0.1040, +0.1500]` | **No:** `+0.0030` `[-0.0160, +0.0220]` |
| `real_shuffle_unsigned` (real heavy tails, broken coupling) | `0.73` | `1.77` | `+0.0097` | `-0.0225` | **`+0.0028`** `[-0.0175, +0.0230]` | **No:** `-0.0003` `[-0.0192, +0.0187]` |
| `real_matched_cov` ($\mathcal{N}(0, \hat{\Sigma})$) | — | — | — | `-0.0170` | **`+0.0018`** `[-0.0185, +0.0220]` | **No:** `+0.0085` `[-0.0107, +0.0277]` |
| `pareto2_script20` / `pareto2_demeaned` (one-sided right skew) | `3.36` / `2.18` | `1.78` / `1.41` | `+0.071` / `+0.129` | `+0.0450` | **`+0.0423`** `[+0.0209, +0.0636]` | **No:** `+0.0068` / `+0.0020` |
| `pareto2_symmetric` ($\pm (1-u)^{-1/2}$, symmetric heavy tails) | `1.20` | `1.42` | `-0.0001` | `+0.0010` | **`+0.0095`** `[-0.0110, +0.0300]` | **No:** `+0.0005` `[-0.0184, +0.0194]` |
| `t_df3` (symmetric Student-$t$, $\nu=3$) | `0.68` | `1.47` | `-0.0001` | `-0.0098` | **`+0.0173`** `[-0.0034, +0.0379]` | **No:** `+0.0060` `[-0.0131, +0.0251]` |

*(Note: unnormalized `iid_gauss` is `0.3370` [$n&#95;b=3$], `0.1435` [$n&#95;b=4$]; spherical `ln_iid_gauss` is `0.2630` [$n&#95;b=3$], `0.1230` [$n&#95;b=4$], so `LN_null - raw_null = -0.0740` at $n&#95;b=3$ and `-0.0205` at $n&#95;b=4$.)*

### 6.2 What was wrong (kicked out) vs. what marries both results

* **Falsified and removed — "marginal heavy-tailed norms drive Stage 2B excess":**
  1. True zero-mean symmetric heavy tails produce **zero excess**: `pareto2_symmetric` (infinite variance, `norm_cv = 1.20`) yields `+0.0010` ($n&#95;b=3$) and `+0.0095` ($n&#95;b=4$), matching `t_df3` (`-0.0098`, `+0.0173`). The `+0.0450`/`+0.0423` excess of `pareto2_script20` (and `+0.0700` in small-sample `ablation_multi.json`) came solely from **one-sided right-skewed draws** (`(1-u)**(-0.5) - median`, leaving mean `+0.586`, pairwise cosine `+0.071`, and positive-orthant spike asymmetry between $y=+1$ and $y=-1$).
  2. Heavy-tailed marginals without same-day range/volume coupling (`real_shuffle_unsigned`, `norm_cv = 0.73`, `opt_norm/win_med = 1.77`) yield zero excess (`+0.0028` at $n&#95;b=4$, `-0.0225` at $n&#95;b=3$). Conversely, pure Gaussian marginals with same-day $|r&#95;t| \leftrightarrow (\log(H/L), z)$ copula (`real_rank_gauss` and `gauss_absr_copula`, zero heavy tails and zero linear return covariance) reproduce and exceed the Stage 2B effect (`+0.1760` and `+0.1270` at $n&#95;b=4$). Thus marginal heavy tails are neither necessary nor sufficient.
  3. In `results/ablation_multi.json`, comparing `layernorm_*` against *unnormalized* `gaussian` conflated the baseline sphere penalty (`ln_iid_gauss - iid_gauss = -0.0740` at $n&#95;b=3$) with the treatment effect; relative to `ln_iid_gauss`, `layernorm_ar1_rho09` actually sat at `+0.0675` at $n&#95;b=3$.

* **Reconciled mechanism — joint radial-and-unsigned co-movement (and why LayerNorm still removes it):**
  1. **Economic source (`R2b`):** Selecting `opt = argmax_t(y_i r_t)` picks extreme-$|r&#95;t|$ days whose unsigned range (`log(H/L)`) and volume (`z`) shift sharply upward (`Spearman(|r_t|, col) = 0.59, 0.37`; `opt_shift = [+1.02, -0.06, 0.00, +0.86]`). Weighting `(range, volume)` separates `opt` regardless of label sign. Rank-Gaussianizing marginals (`real_rank_gauss`) **doubles** the raw excess by curbing intraday reversal outliers (high `log(H/L)` on flat-return days) that otherwise violate the unsigned margin.
  2. **Why LayerNorm eliminates the real excess (`stage2b_reconcile.json`):** Although `opt_ln_shift` remains positive (`[+0.26, 0, 0, +0.26]` on `ln_real_full`, `[+0.30, 0, 0, +0.25]` on `ln_real_rank_gauss`), **per-token LayerNorm collapses excess feasibility to zero** on `ln_real_full` (`-0.0003` at $n&#95;b=4$), `ln_real_rank_gauss` (`+0.0043`), and `ln_gauss_absr_copula` (`+0.0030`). Because $|r&#95;t|$ co-moves *jointly* with `(log(H/L), z)` (`opt_norm/win_med = 1.90` real, `1.50` rank-gauss), normalizing $x&#95;t \leftarrow x&#95;t / \|x&#95;t\|&#95;2$ places the extreme-$|r&#95;t|$ coordinate in the denominator $\|x&#95;{\mathrm{opt}}\|&#95;2$. Moderate-$|r&#95;t|$ days with mildly positive range/volume keep small denominators and attain equally large spherical `(range, volume)` projections, eliminating `opt`'s separating vertex advantage on $S^4$.

---

## 7a. Verification status and exploratory spot checks (2026-12-15, original record kept verbatim)

The proofs in Sections 1–4 underwent two internal human readings (on 2026-12-15) plus two exploratory numerical checks (`scripts/17_check_isotonic.py`, `scripts/18_check_cgmt2d.py`; outputs in `results/theory_check/`, not pre-registered and not in `CLAIMS.csv`). Cited external theorems (ALMT 2014, Thrampoulidis-Oymak-Hassibi 2015, Gordon 1985) were used by statement rather than re-proved, and no outside audit has been done yet.

### Numerical spot checks
* **Star-cone sorting formula vs. stored NNLS values for $1/\delta(C&#95;T^\circ)$:** Exact agreement at $T = 4$ (`0.9242`), $T = 8$ (`0.5690`), and $T = 16$ (`0.3992`). Across $T \in \{64, 256, 1024, 4096\}$ (3,000 draws each), the residual $\delta(C&#95;T^\circ) - [2\ln T - 3\ln(2\ln T)]$ stays bounded at `2.2, 2.3, 2.3, 2.1`.
* **Value-axis suppression at finite $d$:** Exact SVM solves at $d = 300$ give $|p&#95;{\mathrm{val}}|/\|p\|&#95;2 \in [0.025, 0.062]$, matching the expected $O(1/\sqrt{d})$ scale.
* **2D CGMT program vs. exact Att-SVM solves ($d = 300$, 6 reps per cell; format: `program / solves`):**

| $T$ | $\rho$ | $\alpha$ | Norm $\|p&#95;{\mathrm{mm}}\|&#95;2$ | Key alignment $\cos(p&#95;{\mathrm{mm}}, e&#95;{\mathrm{key}})$ |
|---|---|---|---|---|
| 4 | 1 | 0.6 | `1.520 / 1.537 ± 0.124` | `0.404 / 0.398` |
| 8 | 1 | 0.3 | `1.066 / 1.178 ± 0.133` | `0.352 / 0.362` |
| 4 | 2 | 1.5 | `2.416 / 2.444 ± 0.428` | `0.691 / 0.686` |
| 2 | 0 | 0.5 | `0.683 / 0.698 ± 0.028` | `0.001 / 0.011` |

  The $T = 8$ norm is about 10% below the solves (about 2 standard errors); I take it as finite-$d$ ($n = 90$) until a larger-$d$ run says otherwise. The other seven values agree within noise. This is a spot check of four cells, not the pre-registered check C1.
- 4: the soft-margin dual, the rescaling and the $\tilde{C} \to \infty$ limit are algebraically right. The scope warning (convex QP only, not the softmax ERM) is correct and important.

**Overstated or open.**
- "Proved" in 1.1 is an asymptotic, high-probability statement from the kinematic formula (finite-$d$ width $O(\sqrt{T/d})$), not an exact finite-$d$ result.
- 2.3 is correctly marked "proof outline". The uniform-convergence step is missing, so $\rho > 0$ is not an L3 theorem. The heading "Rigorous L3 upgrade" in `AMENDMENT 13` is stronger than this.
- 2.4: the $-2/d = -0.50\%$ shift is consistent with the eight measured errors (mean $-0.53\%$, standard error about 0.22 points), but they are also about 2.4 standard errors from zero and the $a = 0$ cells have mean $-0.2\%$. This data cannot confirm the $d - 2$ mechanism; C1b has to. The README sentence saying the errors "match" it was too strong and is softened.
- 5: the three mechanism paragraphs (local Att-SVM in OVER, why real tokens are more selectable than Gaussian ones, the vacuous per-window gate) are plausible heuristics. The vacuity of the $n&#95;b = 1$ gate and of the $d \ge T - 1$ case is a correct short argument (a point of a set in general position is always a vertex). The volatility/volume explanation and the "$12^n$ valid assignments" count are untested.

---

## 7b. Resolution of the proof gaps (2026-12-15, original record kept verbatim; its "Section 6" refers to the audit above in 7a)

Following the Section 6 audit, Sections 1.1, 1.2, 2.3, and 3.2 above were upgraded so that every claimed theorem rests on a complete argument (keeping Section 6 verbatim above as the record of the initial draft's gaps):
* **Section 1.1 ($\rho = 0$):** Stated explicitly as an asymptotic/exponential high-probability theorem from ALMT (2014, Theorem I) with transition width $O(\sqrt{T/d})$ (not an exact finite-$d$ threshold), and the Farkas polar form is stated as a cleaner direct formulation rather than a tangency repair.
* **Section 1.2 (large-$T$ $\delta(C&#95;T^\circ)$ scaling):** Replaced the "$u^&#42; - u&#95;T = O&#95;P(1)$" sketch with an explicit two-sided proof combining the deterministic $u&#95;T$ upper bound and a Mill's-ratio + convex-derivative + Chernoff lower bound ($e^{-x} \le 1 - x + x^2/2$) on $Y&#95;t = (g&#95;t - u&#95;0)&#95;+$.
* **Section 2.3 (Theorem 2, $\rho > 0$ feasibility boundary):** Replaced the proof outline with a complete non-asymptotic proof for both $\alpha \le \alpha&#95;c - \epsilon$ ($\mathcal{W}&#95;1$ + CGMT Theorem 3(ii) + Bernstein concentration on $Z&#95;i^2$) and $\alpha \ge \alpha&#95;c + \epsilon$ ($S^{d-3}$ sphere normalization + $S^1$ net compactification + constant-size 2D net + Gordon's sphere inequality + Bernstein concentration), eliminating the unproved uniform-convergence gap.
* **Section 3.2 (Theorem 3, 2D norm/alignment/selection):** Added a complete proof via bounded margin-1 norm ($M&#95;1$), CGMT interior upper bound, and 3D net + Gordon's sphere lower bound on $K&#95;\eta'$ ($r \ge \eta&#95;0$).
* **Remaining unproved / heuristic items:** Section 2.4 (`-2/d` empirical explanation for `RESULTS 5`, pending check `C1b`), Section 4 (soft-margin CGMT connection to non-convex softmax ERM), and Section 5 (Stage 1 `C2` local-SVM heuristic and Stage 2B volatility/volume heuristic; only the $n&#95;b = 1$ / $d \ge T - 1$ gate-vacuity proof is deductive).


## 8. Second check, after the Section 7 revision (2026-12-15)

A second reading of the revised Section 1.2 (large-$T$ scaling), Section 2.3 (Theorem 2) and Section 3.2 (Theorem 3). This is a human-style read, not a formal verification, and I did not re-derive every constant or check the cited theorems (ALMT 2014, Thrampoulidis-Oymak-Hassibi 2015, Gordon 1985) beyond their statements.

**Found no error.** Specifically checked:
- Section 1.2 lower bound: the event inclusion $\{u^&#42; < u&#95;0\} \subset \{g&#95;1 < -u&#95;0/2\} \cup \{S < \tfrac32 u&#95;0\}$, the Chernoff exponent ($\tfrac38 u&#95;0 - \tfrac14\mathbb{E}S + \tfrac1{32}\sum\mathbb{E}Y&#95;t^2 \le -u&#95;0/8 + 3/8$), and the final reduction $h(u^&#42;; g) \ge (u&#95;0 - g&#95;1)&#95;+^2$ on $\{u^&#42; \ge u&#95;0\}$ are all correct.
- Theorem 2 Part 1: $\max&#95;{w \in \mathcal{W}&#95;1}\langle s, w\rangle = -\min(s&#95;{i,1} - s&#95;{i,t})$, the bound $\lVert w \rVert \ge 1/\sqrt{n}$, and the step from a negative $\Pi&#95;{K^\circ}$-gap to a margin of order $\delta&#95;0/\sqrt{\alpha}$ are correct. Part 2: the sphere normalisation, the bound $\lvert(\tau&#95;v,\tau&#95;k)\rvert \le T&#95;0$, the Lipschitz net argument and the use of Gordon's inequality (which needs no convexity of the sphere) are correct, and the net-point bound $F(\tau&#95;v', \tau&#95;k', 1) \ge f(\tau&#95;k') \ge 1/\alpha&#95;c$ follows from the evenness and convexity in Section 2.1.
- Theorem 3: the norm bound $M&#95;1$, the interior upper bound, the exclusion of small $r$, and the net plus Gordon lower bound on $K&#95;\eta'$ fit together, and the fresh-data selection limit follows from continuity.

**Wording to tighten.** In Theorem 2 Part 1 the auxiliary problem is written as "$\max&#95;w \min&#95;{\tilde p}$"; the CGMT statement used is for the min-max form, and the bound that follows (substituting one choice of $\tilde p$) is valid for it. It is a notation slip, not a gap. "Proved" here means a proof at the level of a standard CGMT paper argument, checked once by a second reader, not machine-verified and not externally refereed; the README says "not yet independently audited" and should keep saying it until someone outside this project has read it.

---

## 9. Completion of Corollary 3.3 and Theorem 4 (2026-12-15)

After the Section 8 check above, Sections 3.3 and 4 were completed (preserving Sections 6, 7, and 8 untouched as the historical check record):
* **Section 3.3 (`Corollary 3.3`):** Added a complete convergence proof for temperature-scaled softmax test accuracy $\mathrm{Acc}&#95;{\mathrm{test}}(\beta&#95;{\mathrm{temp}} p)$ and hard-selection accuracy $\mathrm{Acc}&#95;{\mathrm{hard}}(p)$ via orthogonalization of value-noise residual $\Delta&#95;t$, Slutsky's theorem, and Portmanteau's theorem, plus the explicit low-$a&#95;k$ softmax vs. hard sparsification $\sqrt{T}$ margin comparison.
* **Section 4 (`Theorem 4` and `Corollary 4.1`):** Replaced the soft-margin CGMT sketch with a complete non-asymptotic proof valid for all $\alpha > 0, \tilde{C} > 0, T \ge 2, a&#95;v \ge 0, a&#95;k = \rho \ge 0$ (deterministic $M&#95;{\mathrm{soft}} = \sqrt{4\alpha\tilde{C}}$, $1$-strong convexity and evenness of $\Psi&#95;{\mathrm{soft}}$, exact $\eta&#95;h = \|h\|&#95;2/\sqrt{d}$ scaling, upper bound via Sion's minimax + CGMT + two-regime uniform concentration in $\beta$, lower bound via global $O(1)$-Lipschitz 3D net down to $r=0$ + Gordon's sphere inequality + single-$\beta&#95;0$ Bernstein concentration), and characterized both the non-degenerate test-accuracy regime ($\rho > \mathbb{E}[\max&#95;{t \ge 2} Z&#95;t]$) and the high-$\alpha$ corner $p&#95;{\mathrm{soft}} = 0$ ($\rho < \mathbb{E}[\max&#95;{t \ge 2} Z&#95;t]$).
* **Audit status & remaining empirical boundary:** Sections 3.3 and 4 have **not yet been independently audited** externally (`C3a` and `C3b` are scored in Section 10). `C3b` shows the convex soft-margin Att-SVM (`Theorem 4`) does not describe the non-convex softmax ERM (`src/attnmargin/model.py`) below $\rho = 4$ on UNDER-test, and `C1b` refuted the `-2/d` explanation.

---

## 10. Scored checks C1, C1b, C2, C3a, C3b, R2b (2026-12-15)

* **`C1` (`results/checks/c1.json`, `scripts/20_check_c1.py`, $d = 400$, 12 cells $\times$ 30 seeds, `dirty: false`):**
  - **Passes `AMENDMENT 16`:** `70/72` (`97.2%` $\ge 80\%$ required) `(cell, metric)` pairs fall within tolerance; mean signed norm error is `+0.93%` (tolerance `< 10%`).
  - All 12 cells pass `cos` (`max |err| = 0.011 <= 0.03`), `F_test` (`max |err| = 0.005 <= 0.03`), and **all 36 `Corollary 3.3` accuracy predictions** at $\beta \in \{1, 4, \infty\}$ (`max |err| = 0.0064 <= 0.02`).
  - Two single-cell `norm` misses (`> 5%`): `T8_rho1_f0.7` (`2.6194` vs. `2.8367`, `-7.66%`) and `T8_rho2_f0.4` (`1.4300` vs. `1.3518`, `+5.78%`).
  - The 400k-draw prediction jitter between seeds reached `+5.35%` at `T4_rho2_f0.7`; the prediction is a Monte Carlo estimate with about 1% to 3% seed-to-seed error, so the two norm misses are within 2 to 3 times that error. A higher-precision recomputation was mentioned by another session but no script or result file backs it, so it is not used.
* **`R2b` (`results/checks/r2b.json`, `scripts/22_check_r2b.py`, `B = 4,000`, `dirty: false`):** Passes both `AMENDMENT 16` predictions (`b2_signed3` excess `+0.0090` and `c2_shuffle_unsigned` excess `+0.0167` at $n&#95;b = 4$, both $\le 0.02$; `b1_return_only` `+0.0118` and `d_matched_cov_gauss` `+0.0042` well below `75%` of `a_full`'s `+0.0972`), and together with `results/checks/stage2b_reconcile.json` refutes the old marginal heavy-tail claim (Section 6).
* **`C3a` (`results/checks/c3a.json`, `scripts/24_check_c3.py --part a`, $d=200, T=8, \alpha=2.0$, 12 cells $\times$ 20 seeds `3000..3019`, `523.15 s`, `dirty: false`, `git_sha: 0efbbc4`):**
  - **Collapse cells (`3/3` match):** At $\rho = 0.5$ (`C in {0.5, 2, 8}`), `soft_program` predicts collapse (`true`) and all 3 empirical norm medians collapse cleanly below `0.02` (`1.98e-9`, `1.07e-9`, `7.44e-10`), with test accuracy `0.5737` matching $\Phi(0.5/\sqrt{8}) = 0.5702$ (`+0.0035`). Note that on `0efbbc4` before our patch, unguarded `~1e-11` residual noise inside `soft_program` wrote spurious `cos = ±1.0` and shifted `pred.F_test` (`0.0567`/`0.2361`), while empirical `selection_rate` (`0.177`) reflected machine-precision `~1e-9` solver directions; fixed in `src/attnmargin/cgmt.py` (`nrm < 1e-3 -> 0`) and `scripts/24_check_c3.py` (`nrm < 1e-6 -> cos = 0, F_test = 1/T`).
  - **Non-collapsed cells (`9` cells, `AMENDMENT 16` rule: miss if norm err `> 10%` or `cos/F_test/acc > 0.05` in `> 1/3` cells):**
    - All `9/9` pass `cos` (`max |err| = 0.0168`), `F_test` (`max |err| = 0.0092`), and `acc_beta1` (`max |err| = 0.0027`) against `seed=1`.
    - At $\rho \in \{2, 4\}$ (`6/6` cells), norm errors stay within `1.2%` (`+0.2%, -0.8%, +0.1%` at $\rho=2$; `-1.1%, -0.9%, +0.6%` at $\rho=4$).
    - At $\rho = 1$ (`3/9 = 1/3` cells, not exceeding the `> 1/3` kill threshold), norms miss `seed=1` (`4,000` CRN draws) by `-17.4%` (`0.0461` vs. `0.0558`), `-17.5%` (`0.1846` vs. `0.2236`), and `-10.4%` (`0.3737` vs. `0.4171`), whereas `seed=2` (`norm_seed2`: `0.0466`, `0.1864`, `0.3777`) matches all 3 within `1.1%` (`0/9` norm misses across the whole grid vs. `seed=2`, and `cos` at $\rho=1$ matches `seed=2` to `0.0004`). Thus $\rho = 1 < \mathbb{E}[\max&#95;{2..8} Z] \approx 1.35$ shows substantial `N = 4,000` Monte Carlo sensitivity near the collapse boundary, without refuting `Theorem 4`.
* **`C1b` (`results/checks/c1b.json`, T = 2, $\rho = 1$, $d \in \{100, 200, 400\}$, clean manifest at `50e9ae6`):** fails. $d\,e$ is about 0 at every $d$ (`+0.19 ± 0.30` and `-0.11 ± 0.32` at $d = 400$), not $-2$ and $-1$. Section 2.4's explanation is refuted in this setting; the $-0.5\%$ bias of `RESULTS 5` is unexplained.
* **`C2` (`results/checks/c2.json`, clean manifest at `0efbbc4`):** passes. Local SVM feasible 20/20 at $\rho \in \{0.1, 0.25, 0.5, 1, 2\}$, median final cosine 0.993 to 0.994. Planted-token selection fraction 0.03, 0.04, 0.06, 0.16, 0.55. Inverse-log fits beat inverse-sqrt at every $\rho$ ($R^2$ 0.61 to 0.70), suggestive only.
* **`C3b` (`results/checks/c3b.json`, clean manifest at `0efbbc4`, descriptive):** for $\rho \le 2$ the soft-margin QP returns $p \approx 0$ at every $\tilde C$ while the trained model has norm 1.6 to 4.4 and higher accuracy (0.52 / 0.58 / 0.78 vs 0.53 / 0.57 / 0.65). At $\rho = 4$: cos(ERM, soft) = 0.986 to 0.988, norm ratio 5.3 to 8.6. `Theorem 4` stays scoped to the convex QP.
