> Mirrored from [`docs/THEORY_NOTES.md`](https://github.com/Akshith-Gandham/attention-margin/blob/main/docs/THEORY_NOTES.md) by `make wiki`.
> Edit that file (and `HYPOTHESES.md`), not this page.

# Theory Notes: Feasibility Boundaries, Exact Asymptotics, and Empirical Mechanisms

Derivations and proofs accompanying `HYPOTHESES.md` (`AMENDMENT 9`, `11`, `13`, `13a`, `13b`).

*This file is the source of truth. It is mirrored to the repository wiki (the "Theory Notes" tab) by `make wiki`, which overwrites the wiki page — so edit this file, not the wiki.*

**Status labels used throughout:**
* **Proved (paper-level):** Self-contained argument under the Gaussian fixed-query model, checked once by a second reader (not machine-verified and not externally refereed).
* **Heuristic / Open:** Unproved mechanism, $\text{finite-}d$ hypothesis, or conjecture pending further tests.

---

## Summary of Results

| Section | Result | Status | Plain-English Takeaway |
|---|---|---|---|
| 1.1 | Zero-signal threshold $\alpha&#95;c(T) = 1/\delta(C&#95;T^\circ)$ | Proved | Pure noise tokens stay separable by a single query direction up to $n/d = \alpha&#95;c(T)$, reproducing Cover's $\alpha&#95;c(2) = 2$. |
| 1.2 | $\text{Large-}T$ scaling $\delta(C&#95;T^\circ) = 2\ln T - 3\ln(2\ln T) + O(1)$ | Proved | Capacity shrinks only logarithmically with context length $T$, not linearly. |
| 2.1–2.3 | Signal-shifted threshold $\alpha&#95;c(\rho, T) = [\min&#95;{\tau \ge 0} f(\tau)]^{-1}$ | Proved | Adding a key signal $\rho > 0$ raises the feasibility limit strictly above $\alpha&#95;c(0, T)$; the value coordinate drops out under balanced labels. |
| 2.4 | $\text{Finite-}d$ offset of $-2/d = -0.50\%$ at $d=400$ | Heuristic / Open | Separable signal axes reduce the residual noise dimension from $d$ to $d-2$; consistent with `RESULTS 5`, pending check `C1b`. |
| 3 | Exact 2D program for $\|p&#95;{\mathrm{mm}}\|&#95;2$, $\cos(p&#95;{\mathrm{mm}}, e&#95;{\mathrm{key}})$, and $F&#95;{\mathrm{test}}$ | Proved | Below $\alpha&#95;c(\rho, T)$, the Att-SVM norm, key alignment, and fresh-data selection converge to a 2-variable convex program. |
| 4 | Soft-margin Att-SVM CGMT for $\alpha > \alpha&#95;c(\rho, T)$ | Proved (QP only) | Adding sequence-level slack keeps the convex QP finite past $\alpha&#95;c$; does **not** directly cover non-convex softmax ERM. |
| 5 | OVER $\text{low-}\rho$ sparsity, Stage 2B excess feasibility, Stage 2D gate vacuity | Mixed | Single-window ($n&#95;b = 1$) and $d \ge T-1$ gate vacuity are proved; OVER local-SVM and Stage 2B volatility heuristics are untested. |
| 6 | LayerNorm/Heavy-tail/AR(1) Ablation: heavy tails (Pareto $\alpha=2$) drive +0.092 excess; LayerNorm eliminates it | Heuristic / Open | Heavy-tailed norms (CV=2.89) create spurious selectability; QK-Norm projects to sphere, removing excess. |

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

### 1.1 Exact strict feasibility via Farkas polarity (Proved, asymptotic with $\text{finite-}d$ concentration)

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

### 1.2 Fast exact evaluation and $\text{large-}T$ scaling of $\delta(C&#95;T^\circ)$ (Proved)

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

### 2.1 Why the value coordinate drops out under balanced labels (Proved in AO)

For $m \in \{0, 1\}$ (covering both feasibility at $m = 0$ and margin 1 at $m = 1$), define

$$F&#95;m(c&#95;v, c&#95;k, r) := \mathbb{E}&#95;{g,\xi,y}\Big[\big\|\Pi&#95;{C&#95;T^\circ}(r g + c&#95;k \Xi&#95;{1,\mathrm{key}} + c&#95;v \Xi&#95;{1,\mathrm{val}} - m e&#95;1)\big\|&#95;2^2\Big].$$

1. **Convexity:** $v \mapsto \|\Pi&#95;{C&#95;T^\circ}(v)\|&#95;2^2 = \mathrm{dist}^2(v, C&#95;T)$ is convex and its argument is affine in $(c&#95;v, c&#95;k, r)$, so $F&#95;m$ is jointly convex.
2. **Evenness in $c&#95;v$:** When $\mathbb{P}(y = +1) = 1/2$, flipping $c&#95;v \mapsto -c&#95;v$ has the exact same distribution as flipping $(y, \xi&#95;{\cdot,\mathrm{val}}) \mapsto (-y, -\xi&#95;{\cdot,\mathrm{val}})$ (and $-m e&#95;1$ is unchanged), so $F&#95;m(-c&#95;v, c&#95;k, r) = F&#95;m(c&#95;v, c&#95;k, r)$.
3. **Optimum at $c&#95;v = 0$:** By convexity and evenness,

   $$F&#95;m(0, c&#95;k, r) = F&#95;m\!\left(\frac{c&#95;v + (-c&#95;v)}{2}, c&#95;k, r\right) \le \frac{1}{2} F&#95;m(c&#95;v, c&#95;k, r) + \frac{1}{2} F&#95;m(-c&#95;v, c&#95;k, r) = F&#95;m(c&#95;v, c&#95;k, r).$$

Thus $c&#95;v = 0$ simultaneously minimizes $\|p\|&#95;2$ and minimizes the auxiliary constraint for all $a&#95;v \ge 0$. *(If class labels are imbalanced, $\mathbb{P}(y = +1) = \pi \neq 1/2$, symmetry breaks and $c&#95;v^&#42; \neq 0$, raising $\alpha&#95;c$ even at $a&#95;k = 0$.)*

### 2.2 Why any key signal strictly raises the threshold (Proved)

Write $B&#95;\tau := -\tau \Xi&#95;{1,\mathrm{key}}$, so $(B&#95;\tau)&#95;1 = 0$, $(B&#95;\tau)&#95;t = \tau(a&#95;k + \xi&#95;{1,\mathrm{key}} - \xi&#95;{t,\mathrm{key}})$ for $t \ge 2$, and $g - B&#95;\tau = g + \tau \Xi&#95;{1,\mathrm{key}}$. Let

$$f(\tau) := F&#95;0(0, \tau, 1) = \mathbb{E}\big[\|\Pi&#95;{C&#95;T^\circ}(g - B&#95;\tau)\|&#95;2^2\big].$$

By Moreau's theorem, $\nabla&#95;w \big(\frac{1}{2}\|\Pi&#95;{C&#95;T^\circ}(w)\|&#95;2^2\big) = \Pi&#95;{C&#95;T^\circ}(w)$. Because $\xi$ is independent of $g$ with mean zero,

$$f'(0) = -2 a&#95;k\,\mathbb{E}\!\left[\sum&#95;{t=2}^T (\Pi&#95;{C&#95;T^\circ}(g))&#95;t\right] < 0 \qquad (\forall\, a&#95;k > 0),$$

since every $w \in C&#95;T^\circ$ has $w&#95;t \ge 0$ for $t \ge 2$ and $\mathbb{P}(g \notin C&#95;T) = 1 - 1/T > 0$. By convexity of $f$, $f(\tau) \ge f(0) = \delta(C&#95;T^\circ)$ for all $\tau \le 0$, whereas $\min&#95;{\tau \ge 0} f(\tau) < \delta(C&#95;T^\circ)$. Therefore

$$\alpha&#95;c(\rho, T) := \frac{1}{\min&#95;{\tau \ge 0} f(\tau)} > \frac{1}{\delta(C&#95;T^\circ)} = \alpha&#95;c(0, T) \qquad (\forall\, a&#95;k > 0),$$

and any feasible solution above $\alpha&#95;c(0, T)$ must have $p&#95;{\mathrm{key}} > 0$ with probability $1 - e^{-cd}$.

### 2.3 Exact phase transition for $\rho > 0$ (Proved)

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

### 3.2 Proof of convergence for $\alpha \le \alpha&#95;c(\rho, T) - \epsilon$ (Proved)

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

---

## 4. Soft-Margin Att-SVM Past the Boundary ($\alpha > \alpha&#95;c(\rho, T)$)

When $\alpha > \alpha&#95;c(\rho, T)$, the hard-margin Att-SVM is infeasible. Introducing sequence-level slack $\xi&#95;i \ge 0$ with $O(1/d)$ penalty weight ($\tilde{C} > 0$ fixed) keeps the convex QP bounded for all $(\alpha, \rho, T)$:

$$\min&#95;{p \in \mathbb{R}^d,\, \xi \ge 0} \ \frac{1}{2}\|p\|&#95;2^2 + \frac{\tilde{C}}{d}\sum&#95;{i=1}^n \xi&#95;i \quad \text{s.t.} \quad (x&#95;{i,1} - x&#95;{i,t})^\top p \ge 1 - \xi&#95;i \ \forall\, i \in [n],\ t \ge 2.$$

In the dual, each $\lambda&#95;i \ge 0$ is capped by $\mathbf{1}^\top \lambda&#95;i \le \tilde{C}/d$, placing $z&#95;i = B&#95;m \lambda&#95;i$ inside the truncated cone $C^\circ&#95;{\le \tilde{C}/d} := \{z \in C&#95;T^\circ : -z&#95;1 \le \tilde{C}/d\}$. Rescaling $\tilde{z}&#95;i = d\, z&#95;i \in C^\circ&#95;{\le \tilde{C}}$ and using the identity $-\|z\|&#95;2 = -\frac{1}{d}\sqrt{\sum&#95;i \|\tilde{z}&#95;i\|&#95;2^2} = \max&#95;{\beta > 0}\big(-\frac{\beta}{2} - \frac{1}{2\beta d^2}\sum&#95;i \|\tilde{z}&#95;i\|&#95;2^2\big)$ inside CGMT (with $\|h\|&#95;2/\sqrt{d} \to 1$) yields the finite-valued scalar saddle point:

$$\min&#95;{c&#95;k \in \mathbb{R},\, r \ge 0} \max&#95;{\beta > 0} \ \frac{1}{2}(c&#95;k^2 + r^2) - \frac{r \beta}{2} + \alpha\,\mathbb{E}\!\left[\max&#95;{\tilde{z} \in C^\circ&#95;{\le \tilde{C}}} \left( \langle \tilde{z},\, r g + c&#95;k \Xi&#95;{1,\mathrm{key}} - e&#95;1 \rangle - \frac{r}{2\beta}\|\tilde{z}\|&#95;2^2 \right)\right].$$

Sending $\tilde{C} \to \infty$ evaluates the inner max to $\frac{\beta}{2r} \mathrm{dist}^2(rg + c&#95;k\Xi&#95;{1,\mathrm{key}} - e&#95;1, C&#95;T)$, and maximizing over $\beta > 0$ recovers the Section 3 program.

**Scope boundary (important):** This CGMT reduction applies only to the convex soft-margin QP above, **not** directly to the non-convex `softmax`-inside-`softplus` ERM objective trained in `src/attnmargin/model.py`. In the infeasible regime ($\alpha > \alpha&#95;c$), trained softmax ERM must be analyzed via replica/AMP methods (Duranthon et al., `arXiv:2509.21936`) or compared empirically against the soft-margin QP.

---

## 5. Mechanisms Behind Empirical Observations (Stage 1, Stage 2B, Stage 2D)

* **Why OVER sparsifies at low $\rho$ ($\rho \in \{0.1, 0.25\}$, Check `C2`, Heuristic / Open):** Both `plant_feasible` and `score_feasible` are `0/20`, yet GD drives top-token training mass $M \to 0.99999$. In a 24-token sequence, roughly $T/2 = 12$ tokens have positive label-aligned score $y&#95;i v^\top x&#95;{it} > 0$. GD does not need the global argmax token to be separable; it only needs *one* feasible assignment among those $\sim 12^n$ valid choices, converging to a locally optimal $\mathrm{SVM}(\mathrm{opt}^{\mathrm{GD}})$ (Tarzanagh et al., `2306.13596`, Section 2.2).
* **Why Stage 2B real windows look more selectable than Gaussian noise (Heuristic / Open):** Setting `opt = argmax_t (y_i r_t)` picks the largest signed-return day in each 20-day window. Unsigned intraday range (`log(H/L)`) and volume (`volume z-score`) correlate positively with $|r&#95;t|$ regardless of whether $y&#95;i = +1$ or $-1$. Weighting range and volume therefore makes `opt` easier to separate across batches even when labels carry zero signal, matching the near-equality of real (`0.245`) and label-permuted (`0.240`) feasibility over Gaussian (`0.1525`) at $n&#95;b = 4$.
* **Why a single-window ($n&#95;b = 1$) binary feasibility gate is vacuous (Proved):**
  1. When `opt = argmax_t (y_i v^\top x_{it})`, setting $p = y&#95;i v$ separates `opt` on $100\%$ of single windows automatically.
  2. When $d \ge T - 1$ (e.g., Stage 2A `all-MiniLM-L6-v2` with $d = 384, T \le 64$), tokens in general position are affinely independent, so *any* chosen token is a vertex of their convex hull and is feasible on $100\%$ of single windows.
  A non-vacuous Stage 2D test therefore requires normalized margin width $(\|p&#95;{\mathrm{mm}}\| \cdot \overline{\|x\|})^{-1}$, multi-window batches ($n&#95;b > 1$), or soft-margin slack.

---

## 6. LayerNorm / Heavy-tail / AR(1) Universality Ablation (2026-12-15)

**Motivation.** Stage 2B (`RESULTS 4`, `HYPOTHESES.md` AMENDMENT 12) found real return windows have Att-SVM feasibility exceeding the Gaussian null by up to **+0.092 at $n&#95;b = 4$** ($0.245$ vs $0.1525$), with label-permuted data matching real data ($0.240$). This means the excess comes from token geometry (heavy tails, dependence), not label signal. To isolate which geometric factor drives the excess, we ran a controlled ablation on the R2 protocol ($T = 20, D = 5, B = 400$ batches, $n&#95;b \in \{1,2,3,4,6\}$, 5 seeds).

### 6.1 Generator Definitions

| Generator | Description | Key Geometric Property |
|---|---|---|
| `gaussian` | $\mathcal{N}(0, I)$ baseline | Isotropic, norm CV = 0.32 |
| `layernorm_gaussian` | $x&#95;t \leftarrow x&#95;t / \|x&#95;t\|&#95;2$ | Norm CV = 0, tokens on sphere |
| `t_df3` | Student's $t$ with $\nu = 3$ | Norm CV = 0.69, heavy tails |
| `pareto_alpha2` | Pareto $\alpha = 2$, centered/scaled | Norm CV = **2.89**, max norm ~4500 |
| `pareto_alpha3` | Pareto $\alpha = 3$ | Norm CV = 1.11, max norm ~250 |
| `ar1_rho03` | AR(1) with $\rho = 0.3$ | Norm CV = 0.32, weak dependence |
| `ar1_rho06` | AR(1) with $\rho = 0.6$ | Norm CV = 0.32, moderate dependence |
| `ar1_rho09` | AR(1) with $\rho = 0.9$ | Norm CV = 0.32, strong dependence |
| `layernorm_*_*` | LayerNorm + heavy-tail/AR(1) | Norm CV = 0, tests if LN removes excess |

### 6.2 Median Excess over Gaussian (5 seeds, $B = 400$)

| Generator | $n&#95;b = 3$ | $n&#95;b = 4$ | $n&#95;b = 6$ | Matches Stage 2B (+0.07, +0.093, +0.037)? |
|---|---|---|---|---|
| **pareto_alpha2** | **+0.0775** | **+0.0700** | +0.0125 | **Best match** |
| pareto_alpha3 | +0.0750 | +0.0575 | +0.0025 | Good at $n&#95;b=3$ |
| ar1_rho09_t_df3 | +0.0450 | +0.0225 | 0.0000 | Partial |
| t_df3 | -0.0050 | -0.0075 | -0.0025 | No |
| ar1_rho09 | +0.0275 | 0.0000 | 0.0000 | No |
| **layernorm_gaussian** | **-0.0575** | **-0.0100** | **-0.0025** | **Reduces feasibility** |
| layernorm_pareto_alpha2 | -0.0475 | -0.0075 | -0.0025 | **Eliminates heavy-tail excess** |
| layernorm_ar1_rho06_t_df3 | -0.0575 | -0.0100 | +0.0025 | **Eliminates excess** |

### 6.3 Geometric Explanation

| Distribution | Norm CV | Mean Cosine | Max Norm | Excess at $n&#95;b=4$ |
|---|---|---|---|---|
| Gaussian | 0.32 | ~0.0 | ~6.0 | 0 (baseline) |
| **Pareto $\alpha=2$** | **2.89** (9× Gaussian) | **+0.064** (aligned) | **~4500** | **+0.0700** |
| LayerNorm + Pareto | **0** (eliminated) | 0.065 | **1.0** | **-0.0075** |

**Key finding:** The Pareto $\alpha=2$ distribution produces extreme norm heterogeneity (CV = 2.89 vs 0.32 for Gaussian) with **positively aligned outlier directions** (mean cosine = 0.064). This makes the target token (extreme-return day) geometrically easier to separate because it tends to be an outlier in both norm and direction.

**LayerNorm projects all tokens onto the unit sphere**, eliminating norm heterogeneity (CV = 0). This **removes the spurious feasibility excess** from heavy tails: `pareto_alpha2` gives +0.0700, but `layernorm_pareto_alpha2` gives -0.0075.

### 6.4 Why This Matters for Practitioners

**QK-Norm / LayerNorm in attention is not just "normalization" — it geometrically regularizes the token cloud.**

In heavy-tailed data (financial returns, unnormalized text embeddings, medical time series), some tokens have extreme norms. The Att-SVM feasibility test picks the extreme-return day as `opt`. If that day *also* has an extreme norm, a direction $p$ aligned with it easily separates `opt` from other tokens — **even when labels carry no signal**. This is exactly the Stage 2B excess: real returns have heavy-tailed volatility/volume features, and `opt = argmax_t(y_i r_t)` picks the day with largest $|r&#95;t|$, which correlates with large range/volume norms.

**LayerNorm (or QK-Norm on keys) projects $k&#95;t \leftarrow k&#95;t / \|k&#95;t\|&#95;2$.** This forces all keys onto the unit sphere, making the token cloud isotropic in norm. The heavy-tail excess vanishes because outlier norms no longer provide a "free" separation direction. This explains **why QK-Norm helps in practice on heavy-tailed data**: it removes the geometric confound that causes spurious selection of outlier-norm tokens.

### 6.5 AR(1) Dependence Contribution

AR(1) dependence alone ($\rho \le 0.9$) does **not** produce meaningful excess (max +0.0275 at $n&#95;b=3$). The Pareto + AR(1) combination (`ar1_rho09_t_df3`) gives +0.0450 at $n&#95;b=3$ and +0.0225 at $n&#95;b=4$, still below Pareto alone (+0.0750/+0.0575). This suggests the Stage 2B excess is driven primarily by **heavy-tailed norms**, not autoregressive dependence.

---

## 7. Verification Status & Exploratory Spot Checks (2026-12-15)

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

*(Seven of eight entries match within sampling noise; the $T = 8$ norm sits ~10% / ~2 SE below the solves, likely a $\text{finite-}d$ effect at $n = 90$ pending the pre-registered check `C1`.)*