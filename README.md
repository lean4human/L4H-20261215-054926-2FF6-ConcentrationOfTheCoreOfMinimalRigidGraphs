# Core concentration in minimally rigid graphs

## Original statement

There exists $\alpha\in(0,1)$ such that for every $\varepsilon>0$ there exists $c>0$ with $\Pr(\lvert |V(C)|-\alpha n\rvert>\varepsilon n)\le e^{-cn}$ for all sufficiently large $n$.

## Source or original work

Oren Dubin and Yuval Peled, arXiv 2612.01128v1, Theorem 5.1(2).

## Definitions and assumptions

Fix $d\ge2$. Choose uniformly among labelled simple graphs on $n$ vertices with $dn-\binom{d+1}2$ edges and full generic rigidity row rank. Let $C$ be the largest induced subgraph of minimum degree at least $d+1$, possibly empty.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

On the structure of minimally weakly saturated graphs for cliques

https://arxiv.org/pdf/2612.01128v1

File SHA-256: 51c21ee4707a66bd6eb135613aa00a86d2664fbfb0854def745dc75ebb2b794b

p. 15, Theorem 5.1(2)

2. There exists a constantαd∈ (0, 1) such that, for everyε> 0, there exists a constant
cε > 0 for which the following holds: if G is a uniformly random minimally d-rigid
graph on [n], then the probability that the size of its (d + 1)-core deviates from αdn
by more than εn is at most e−cεn for all sufficiently large n.
