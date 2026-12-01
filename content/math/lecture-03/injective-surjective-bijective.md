---
title: Injective, Surjective and Bijective
tags:
  - math
---

# Injective, Surjective and Bijective

(book section 2.2, pages 24-27)

These three properties classify how a [[functions|function]] $f: A \to B$ maps elements from its domain $A$ to its codomain $B$.

## Injective

A function is **injective** (or one-to-one) if different inputs always give different outputs:

$$
a_1\neq a_2\implies f(a_1)\neq f(a_2)
$$

Equivalently (by contraposition, Theorem 1.3.4, Equation (1.21)):

$$
f(a_1)=f(a_2)\implies a_1=a_2
$$

Every [[monotone-functions|strictly monotone function]] is injective (Lemma 2.3.1, page 28).

## Surjective

A function is **surjective** (or onto) if every element of the codomain is reached:

$$
\forall b\in B,\ \exists a\in A:f(a)=b
$$

Equivalently, the image set equals the whole codomain:

$$
f(A)=B
$$

## Bijective

A function is **bijective** if it is both injective and surjective:

$$
f\text{ bijective}
\iff
f\text{ injective}\land f\text{ surjective}
$$

A function has a well-defined [[inverse-functions|inverse function]] if and only if it is bijective (Lemma 2.2.2, page 26). For concrete examples, see [[example-functions|Example Functions]] (such as restricted $x^2$), [[math/lecture-06/exponential-and-logarithm|Exponential and Logarithm Functions]], and [[math/lecture-06/inverse-trigonometric-functions|Inverse Trigonometric Functions]].