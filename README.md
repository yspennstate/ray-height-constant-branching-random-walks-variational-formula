# A variational formula for the √(n log n) ray-height constant of branching random walks

[Paper (PDF)](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.25627181](https://doi.org/10.5281/zenodo.25627181) (all versions).

Yitzchak Shmalo

In a branching random walk on the line, look at the infinite rays of the tree and ask how low the highest point of a ray can stay. When the
critically tilted step has positive mean and a polynomial left tail, Aïdékon, Hu and Shi ([arXiv:2409.01048](https://arxiv.org/abs/2409.01048),
Theorem 1.2) proved that the infimum over rays of limsup V(ξ_n)/√(n log n) is a positive constant a_1 on survival. Their Open Question 2 asks
for its value.

- Under the same hypotheses, a_1 is expressed through one litter, the displacements of the children of a single particle. For each δ the
  expected tilted mass of drops of size about y, in litters of bounded total weight, defines a one-dimensional variational problem with value
  A_δ. Then A_δ ≤ a_1 ≤ A_δ + Kδ, and a_1 is the limit of A_δ as δ → 0.
- This is a variational formula and not a closed form. Explicit values are given for matched polynomial tails, for exponentially many siblings
  at one site, and for drops restricted to a geometric grid.

Two-sided bounds and the value for matched tails were proved in an earlier paper,
[Explicit bounds for the √(n log n) ray-height constant](https://github.com/yspennstate/branching-random-walk-ray-height-constant).

The paper is `paper/main.pdf`, with source `paper/main.tex`.
