# Errata for v1.0.0

*Spectral stability of viscous ideal-gas shocks of arbitrary strength*  
[Original release](https://github.com/areink/ideal-gas-shock-stability/releases/tag/v1.0.0) · [Manuscript at the original commit](https://github.com/areink/ideal-gas-shock-stability/blob/e3e5d383e13dd4700854999e52c8c0b471596992/manuscript.pdf)

**Please do not use the two sufficiency tests in Proposition 20.3 as printed.** Both admit counterexamples with positive endstates and finite shock strength. The proofs of the upper bounds in Theorems 20.1 and 20.2 also require revision. The candidate spectral stability proof in §17 does not use those bounds.

[Download the note and all seven scripts](errata-v1.0.0.zip) · [Run the checks](CHECKS.md)

## The error and its consequences

At a crossing $M=aqh$, equation (20.4) gives

$$
-a\frac{q'}q=a(1-q)M=a^2 q(1-q)h.
$$

The display immediately before (20.8) on p. 123 omits the factor $q$. Inequality (20.8) can fail. On the limiting curve the exact discrepancy in (20.15) is

$$
R'-(hA_R+tB_R)=-hR^2(1-q)^2.
$$

The check in §H.2 starts from the incorrect expression in `audit/profile.py`. It checks algebra downstream of that input, so passing it does not validate the differentiation. The same discrepancy affects the differential equation used in §20.7.

## Two finite counterexamples

Use $\nu=1$ and the notation of §20. Each row gives a wave on which the stated upper bound $R\le a$ fails. The last column is a strict lower bound for $R-a$ at the indicated value of $\eta$.

| Test in v1.0.0 | $g$ | $a$ | $t_-$ | $\eta$ | $R-a$ exceeds |
|---|---:|---:|---:|---:|---:|
| Nonnegative polynomial | $6/17$ | $197/1000$ | $10^{-5}$ | $3/10$ | $1/90000$ |
| Reverse implication of (20.14) | $14/47$ | $3473/20000$ | $10^{-6}$ | $57/250$ | $27/10100000$ |

In the first case, the printed polynomial is strictly positive throughout $[0,1/3]$. In the second, it has two interior roots and the limiting profile passes the test at the smaller root. See [the exact comparisons](Proposition-20.3.pdf) on pp. 1–3 and 7.

## Replacement arguments and scope

The accompanying note gives separate proofs of the statements of Theorems 20.1 and 20.2 and a proposed replacement for Proposition 20.3 on pp. 4–6. Its polynomial is

$$
\widetilde P_a(\eta)=P_a(\eta)-a^2\eta^2\Gamma(\eta).
$$

The proof must also change, including the choice of root in (20.14). In §§14–15 the comparison arguments discard the entire nonnegative contribution from $-a q'/q$, so the weaker estimates used there survive this correction.

## Other corrections and clarifications

- **§2, Lemma B.3, (B6).** Require $J_{\min}\ge0$ or replace the lower bound by $\max(0,J_{\min})$ before evaluating the formula. For $g=1/2$, $\nu=4$, $z_0=1/10$, $x_1=1/4$, $x_2=1/2$ and $J_{\min}=-3$, the printed hypotheses allow $c_0=0$ and $n_0=-65/144$, yielding $0/0$. The bounds used in the spectral calculations are nonnegative.
- **§17.7, before (17.19).** Bound the pairing involving $V'$ by $\delta\|X'\|_2^2+C_\delta\|(a,X)\|_2^2$ and absorb the first term for small $\delta>0$. This suffices for (17.19).
- **§18.5, (18.11).** For the bounded-margin version impose Lipschitz regularity on the trial weight. Piecewise $C^1$ regularity on open pieces alone does not ensure bounded margin. This clarification concerns the error estimate and leaves the trial class in Theorem 18.1 unchanged.

The manuscript remains a candidate proof open to mathematical review. The attached calculations were prepared with AI assistance. [Reproduction instructions](CHECKS.md) distinguish the counterexamples from the proposed replacements.
