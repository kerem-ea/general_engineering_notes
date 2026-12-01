---
title: "05. Polynomials, Binomial Equations & Factorization"
tags:
  - trimmed_down_math
---

# 05. Polynomials, Binomial Equations & Factorization

(book section 5.1-5.6, pages 72-91; full notes: [[math/lecture-07/index|Lecture 7]], [[math/lecture-08/index|Lecture 8]], [[math/lecture-09/index|Lecture 9]])

## Polynomial Basics & Quadratics (Sections 5.1-5.2, pages 72-76)

- **Polynomial, degree, leading coeff (Definition 5.1.1, page 72):** $p(Z) = \sum_{k=0}^n a_k Z^k \in \mathbb{C}[Z]$ (or $\mathbb{R}[Z]$); $\deg(0) = -\infty$; $\operatorname{lc}(p) = a_{\deg p}$.
- **Product degree (Eq (5.1), page 74):** $\deg(p_1 p_2) = \deg(p_1) + \deg(p_2)$ for $p_1, p_2 \neq 0$.
- **Root (Definition 5.1.2, page 74):** $\lambda \in \mathbb{C}$ is a root of $p(Z)$ iff $p(\lambda) = 0$.
- **Real quadratic $aZ^2 + bZ + c \in \mathbb{R}[Z]$ ($a \neq 0$) (Eqs (5.2)-(5.3), Definition 5.2.1, Theorem 5.2.1, pages 74-76):**
  Let $D = b^2 - 4ac$ and $\sqrt{D} = i\sqrt{-D}$ if $D < 0$ (Definition 5.2.1). By **Theorem 5.2.1**:
  $$z = \frac{-b \pm \sqrt{D}}{2a}$$
  - $D > 0$: 2 distinct real roots (multiplicity 1 each).
  - $D = 0$: 1 real double root $-b/(2a)$ (multiplicity 2).
  - $D < 0$: 2 non-real complex conjugate roots $\frac{-b \pm i\sqrt{-D}}{2a}$.

## Conjugation & Conjugate Root Theorem (Section 5.3, pages 77-80)

- **Conjugation laws (Lemma 5.3.1, page 77):** $\overline{\bar{z}} = z$, $\overline{z_1 + z_2} = \bar{z}_1 + \bar{z}_2$, $\overline{z_1 z_2} = \bar{z}_1 \bar{z}_2$, $\overline{1/z} = 1/\bar{z}$, $\overline{z^n} = \bar{z}^n$. Also $z \in \mathbb{R} \iff \bar{z} = z$.
- **Polar conjugation (Lemma 5.3.2, page 78):** $\overline{e^z} = e^{\bar{z}}$ and $\bar{z} = |z|e^{-i\arg z}$.
- **Conjugate Root Theorem (Lemma 5.3.3, page 79):** If $p(Z) \in \mathbb{R}[Z]$ (real coefficients!) and $p(\lambda) = 0$, then $p(\bar{\lambda}) = 0$.
  - **MC Trap:** Fails if $p(Z)$ has non-real complex coefficients!
- **Conjugate linear product $\to$ irreducible real quadratic (Eq (5.6), page 90):**
  $$(Z - \lambda)(Z - \bar{\lambda}) = Z^2 - 2\operatorname{Re}(\lambda)Z + |\lambda|^2 \in \mathbb{R}[Z], \qquad D = -4(\operatorname{Im}\lambda)^2 < 0$$

## Binomial Equations & Complex Quadratics (Section 5.4, pages 80-82)

### Binomial Equations $z^n = w$ (Theorem 5.4.1, Example 5.4.1, pages 80-81)
Write $w \in \mathbb{C} \setminus \{0\}$ as $w = |w|e^{i\alpha}$ with $\alpha = \operatorname{Arg}(w) \in (-\pi, \pi]$. By **Theorem 5.4.1**, $z^n = w$ ($n \in \mathbb{N}$) has **exactly $n$ distinct solutions**:
$$z_p = \sqrt[n]{|w|}\exp\!\left(i\frac{\alpha + 2\pi p}{n}\right), \qquad p \in \{0, 1, \dots, n-1\}$$
Geometrically: vertices of a regular $n$-gon on the circle $|z| = \sqrt[n]{|w|}$, spaced by $2\pi/n$. *(See Example 5.4.1 for $Z^4 + 8 - i8\sqrt{3} = 0$.)*

### Complex Quadratic $aZ^2 + bZ + c \in \mathbb{C}[Z]$ (Theorem 5.4.2, page 82)
By **Theorem 5.4.2**, find one solution $s \in \mathbb{C}$ to the binomial equation $s^2 = b^2 - 4ac$ (via Theorem 5.4.1 with $n=2$); then the roots are:
$$z = \frac{-b \pm s}{2a}$$

## Division, Roots, Multiplicity & Complete Factorization (Sections 5.5-5.6, pages 82-91)

- **Product roots (Lemma 5.5.1, page 82):** $\lambda$ is a root of $p_1(Z)p_2(Z)$ iff $p_1(\lambda) = 0$ or $p_2(\lambda) = 0$.
- **Division algorithm (Section 5.5, Example 5.5.1, Eq (5.4), pages 82-85):** For $d(Z) \neq 0$, unique $q(Z), r(Z)$ exist with $p(Z) = d(Z)q(Z) + r(Z)$ and either $r(Z) = 0$ or $\deg(r) < \deg(d)$. Divisible iff $r(Z) = 0$.
- **Fundamental Theorem of Algebra (Theorem 5.6.1, page 87):** Every $p(Z) \in \mathbb{C}[Z]$ with $\deg(p) \ge 1$ has at least one root $\lambda \in \mathbb{C}$.
- **Factor Theorem (Lemma 5.6.2, Eq (5.5), page 87):** $p(\lambda) = 0 \iff (Z - \lambda) \mid p(Z)$ (evaluating at $Z=\lambda$ gives $r = p(\lambda)$).
- **Multiplicity (Definition 5.6.1, page 88):** $m(\lambda) = \max\{k \in \mathbb{N} \mid (Z - \lambda)^k \mid p(Z)\}$, so $p(Z) = (Z - \lambda)^m q(Z)$ with $q(\lambda) \neq 0$.
- **Factorization in $\mathbb{C}[Z]$ (Theorem 5.6.3, page 89):** For $\deg(p) = n \ge 1$ with leading coefficient $a_n$:
  $$p(Z) = a_n \prod_{j=1}^n (Z - \lambda_j) = a_n \prod_{j=1}^k (Z - \mu_j)^{m_j}, \qquad \sum_{j=1}^k m_j = n$$
- **Factorization in $\mathbb{R}[Z]$ (Corollary 5.6.4, Eq (5.6), page 90):** Every $p(Z) \in \mathbb{R}[Z]$ ($\deg \ge 1$) factors over $\mathbb{R}$ as leading coeff $a_n$ times real linear factors $(Z - r_j)$ and irreducible real quadratics $(Z^2 + b_s Z + c_s)$ (from conjugate non-real pairs via Lemma 5.3.3, with $b_s^2 - 4c_s < 0$).

**Open-ended factorization recipe:** (1) find obvious roots by inspection/binomial formula (Theorem 5.4.1); (2) factor out $(Z - \lambda)$ by polynomial long division (Lemma 5.6.2, Example 5.5.1); (3) repeat until degree $\le 2$, solve quadratic (Theorem 5.2.1/5.4.2); (4) over $\mathbb{R}[Z]$, pair conjugate roots $(Z-\lambda)(Z-\bar{\lambda}) = Z^2 - 2\operatorname{Re}(\lambda)Z + |\lambda|^2$ (Corollary 5.6.4).
