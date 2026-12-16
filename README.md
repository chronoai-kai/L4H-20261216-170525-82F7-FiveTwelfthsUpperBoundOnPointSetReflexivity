# The five twelfths upper bound for point set reflexivity

## Original statement

Prove that some absolute integer $C\ge 0$ satisfies $12\rho(n)\le 5n+C$ for every $n\ge 3$.

## Source or original work

Ackerman, Aichholzer and Keszegh obtain this bound by subdivision and computer-assisted order type extension. TOPP reports its leading coefficient.

## Definitions and assumptions

Let $S$ consist of $n\ge 3$ distinct points of the real plane with no three collinear. A polygonalization is a simple closed polygon visiting each point exactly once and no others as vertices. A reflex vertex has interior angle greater than $\pi$. Let $\rho(S)$ minimize the number of reflex vertices over these polygons and $\rho(n)$ maximize this minimum over all such sets.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Reflexivity of Point Sets

https://raw.githubusercontent.com/edemaine/topp/f351b28cdf824f3863ab526ae230303789cee27f/Problems/P.000066

File SHA-256: 1f227b08df7a57963e4fce5ecbbe7fa6c7e090c15fa7e0a58d38db366c5a4aa8

Problem 66, Partial and Related Results, improved upper bound

The upper bound was recently improved
to $\frac{5}{12} n + O(1) \approx 0.4167 n$
in~\cite{aak-iubrp-09}.
