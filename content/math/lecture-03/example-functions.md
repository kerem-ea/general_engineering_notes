---
title: Example Functions
tags:
  - math
---

# Example Functions

(book section 2.3, pages 28-35)

## Square function (Example 2.3.1, page 29)

Consider:

$$
f:\mathbb R\to\mathbb R,\qquad f(x)=x^2
$$

It is not injective because:

$$
f(-1)=f(1)=1
$$

It is not surjective because:

$$
f(\mathbb R)=\mathbb R_{\ge0}\neq\mathbb R
$$

Restricting the domain gives:

$$
h:\mathbb R_{\ge0}\to\mathbb R_{\ge0},
\qquad h(x)=x^2
$$

Then $h$ is strictly increasing (hence injective by Lemma 2.3.1) and surjective, so $h$ is bijective and has an inverse (Lemma 2.2.2):

$$
h^{-1}(x)=\sqrt{x}
$$

## Exponential function (Example 2.3.2, pages 29-30)

The exponential function $\exp(x) = e^x$ is strictly increasing (hence injective by Lemma 2.3.1), surjective onto $\mathbb{R}_{>0}$, and therefore bijective with inverse $\ln(x)$ (Lemma 2.2.2).

For the full treatment, domain and codomain analysis, and inverse properties, see [[math/lecture-06/exponential-and-logarithm|Exponential and Logarithm Functions]].