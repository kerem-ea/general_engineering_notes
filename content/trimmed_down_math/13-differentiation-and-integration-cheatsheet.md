---
title: "13. Differentiation & Integration Rules"
tags:
  - trimmed_down_math
---

# 13. Differentiation & Integration Rules

(book appendix A.1, A.2 & section 4.5, 13.1, pages 65, 248, 268-269; full notes: [[unit-circle|Unit Circle Appendix]], [[differentiation-and-integration-rules|Differentiation and Integration Rules Appendix]])

## Differentiation Rules (Appendix A.2, page 269)

**General rules** (for differentiable $f, g$ and constant $c$):
- $(cf)' = cf'$, $(f \pm g)' = f' \pm g'$
- **Product rule:** $(f \cdot g)' = f'g + fg'$
- **Quotient rule:** $\left(\frac{f}{g}\right)' = \frac{f'g - fg'}{g^2}$ ($g \neq 0$)
- **Chain rule:** $(f(g(t)))' = f'(g(t))\cdot g'(t)$
- **Complex exponential (Lemma 13.1.3, page 248):** $(e^{\lambda t})' = \lambda e^{\lambda t}$ ($\forall \lambda \in \mathbb{C}$)

| $f(t)$ | $f'(t)$ | Notes |
|---|---|---|
| $c$ | $0$ | constant |
| $t^a$ | $a t^{a-1}$ | $a \in \mathbb{R}$ ($t > 0$ if non-integer $a$) |
| $e^t$, $e^{kt}$ | $e^t$, $k e^{kt}$ | also $a^t \mapsto a^t\ln a$ ($a > 0$) |
| $\ln\lvert t\rvert$ | $1/t$ | $t \neq 0$ |
| $\sin t$, $\cos t$ | $\cos t$, $-\sin t$ | $\tan t \mapsto \frac{1}{\cos^2 t} = 1 + \tan^2 t$ |
| $\arcsin t$ | $\frac{1}{\sqrt{1-t^2}}$ | $t \in (-1, 1)$ |
| $\arccos t$ | $-\frac{1}{\sqrt{1-t^2}}$ | $t \in (-1, 1)$ |
| $\arctan t$ | $\frac{1}{1+t^2}$ | $t \in \mathbb{R}$ |

## Standard Antiderivatives $\int f(t)\,dt$

*(For indefinite integrals, omit $+C$ inside the particular-solution integral of Theorem 13.1.1 / Corollary 13.1.2.)*

| $f(t)$ | Antiderivative $F(t)$ |
|---|---|
| $t^a$ ($a \neq -1$) | $\frac{t^{a+1}}{a+1}$ |
| $1/t$ | $\ln\lvert t\rvert$ |
| $e^{\lambda t}$ ($\lambda \neq 0$) | $\frac{1}{\lambda}e^{\lambda t}$ (valid for $\lambda \in \mathbb{R}$ or $\mathbb{C}$) |
| $\sin(kt)$, $\cos(kt)$ ($k \neq 0$) | $-\frac{\cos(kt)}{k}$, $\frac{\sin(kt)}{k}$ |
| $\frac{1}{\cos^2 t}$, $\frac{1}{1+t^2}$, $\frac{1}{\sqrt{1-t^2}}$ | $\tan t$, $\arctan t$, $\arcsin t$ |
| $\frac{g'(t)}{g(t)}$ | $\ln\lvert g(t)\rvert$ |

## Integration Techniques (When to Use What)

1. **Substitution ($u = g(t),\ du = g'(t)\,dt$):** Use when you see a composite function $f(g(t))$ alongside $g'(t)$ (e.g., $\int t e^{-t^2}\,dt$, $\int \tan t\,dt = -\ln|\cos t|$). Definite limits change to $g(a), g(b)$.
2. **Integration by parts ($\int u\,v'\,dt = uv - \int u'\,v\,dt$):** Use for products like $t^n e^{kt}$, $t^n \sin(kt)$, $t^n \cos(kt)$, $\ln t = 1\cdot\ln t$, $\arctan t = 1\cdot\arctan t$. Choose $u$ via **LIATE** (Logarithms, Inverse trig, Algebraic $t^n$, Trig, Exponential).
3. **Complex exponential / Euler method (useful in ODE Theorem 13.1.1):** To integrate $e^{at}\cos(\omega t)$ or $e^{at}\sin(\omega t)$ without double parts:
   $$\int e^{at}\cos(\omega t)\,dt = \operatorname{Re}\!\left(\int e^{(a+i\omega)t}\,dt\right) = \operatorname{Re}\!\left(\frac{e^{(a+i\omega)t}}{a+i\omega}\right)$$
   Multiply numerator and denominator by $a - i\omega$ (Eq (4.2)) and take $\operatorname{Re}$ (or $\operatorname{Im}$ for $\sin$).
4. **Trig linearization (Equations (4.8)-(4.9), page 65):** Rewrite $\sin A \cos B$, $\cos^2 t = \frac{1+\cos(2t)}{2}$, $\sin^2 t = \frac{1-\cos(2t)}{2}$ via $e^{\pm it}$ before integrating.
5. **Partial fractions:** If $\deg P \ge \deg Q$, long-divide first (Section 5.5). Factor $Q(t)$ over $\mathbb{R}$ (Corollary 5.6.4) into $(t-r)^m$ and irreducible quadratics $(t^2 + bt + c)$, decompose $\frac{A_k}{(t-r)^k}$ and $\frac{Bt+C}{t^2+bt+c}$, then integrate to $\ln$, power, or $\arctan$ terms.

## The Unit Circle (Appendix A.1, page 268)

Coordinates $(x, y) = (\cos t, \sin t)$, with $\tan t = \frac{\sin t}{\cos t}$ ($\cos t \neq 0$):

![[unit-circle.png]]
