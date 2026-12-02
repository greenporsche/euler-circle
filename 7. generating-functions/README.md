# Generating Functions

My solutions for the [Generating Functions](https://eulercircle.com/classes/generating-functions/) course at Euler Circle (fall 2026). This course treats generating functions as a language for counting: building them directly from combinatorial constructions with the symbolic method, using exponential generating functions for labeled objects, inverting them to count trees, and applying them to probability.

## Problem Sets

| File | Date | Topics |
|------|------|--------|
| Generating Functions 1 | Sep 2026 | Symbolic method for unlabeled classes: sequences, multisets (M(z) = product of P(z^(2^n))), cycles via Burnside's lemma, unimodal permutations (2^(n-1)), compositions into 1s and 2s give Fibonacci numbers, partial sums via A(z)/(1-z), ternary strings where a 2 cannot follow a 0 (1/(1-3z+z^2)) |
| Generating Functions 2 | Oct 2026 | Partitions and compositions: n*p_n = sum sigma(j)*p_(n-j) by log-differentiation, compositions into k parts of size at most r, Euler's pentagonal number theorem and the partition recurrence, the product of (1 - 10^(-n)) has only the digits 0, 1, 8, 9, lattice points of Z^d within squared distance n |
| Generating Functions 3 | Oct 2026 | Lagrange inversion for trees whose nodes have 0, 1 or 2 children, the same trees by substitution into binary trees (M(z) = (1 - z - sqrt(1 - 2z - 3z^2))/(2z)), pointing as differentiation with combinatorial product and chain rules, indecomposable permutations (I(z) = 1 - 1/P(z)), first-return lattice walks in Z^2 |
| Generating Functions 4 | Oct 2026 | Exponential generating functions and labeled constructions: rankings with ties (1/(2 - e^z)), set partitions with no singletons (e^(e^z - 1 - z)), iterated set partitions, recovering an OGF from its EGF with an integral, permutations whose cycle lengths are all divisible by k ((1 - z^k)^(-1/k)), permutations that have a square root |
| Generating Functions 5 | Oct 2026 | Probability with generating functions: words using exactly k of r letters (Stirling numbers of the second kind), E(B) = sum P(B > n), a generalized birthday problem (about 88.74 people until some birthday occurs 3 times), permutations with sigma^m = id, only-even and only-odd cycles, the 100 prisoners problem (success about 0.3118, tending to 1 - log 2) |
| Generating Functions 6 | Oct 2026 | Parking functions: counting them ((n+1)^(n-1)) with a circular argument, bijections with labeled trees and rooted forests (Cayley's theorem), labeled and binary hierarchies (M(z) = 1 - sqrt(1 - 2z)), partial functions via functional graphs ((n+1)^n), a bijection between permutations with k minima and permutations with k cycles |
| Generating Functions 7 | Nov 2026 | Bivariate generating functions: horizontal and vertical generating functions for compositions (C_n(u) = u(1+u)^(n-1)), factorial and power moments, compositions marking parts equal to r, permutations marking fixed points (e^((u-1)z)/(1-z)) and even-length cycles, Lambert series for d(n), mu(n), phi(n) and the Liouville function, the expected number of parts of size r in a partition |
| Generating Functions 8 | Nov 2026 | Parameters with labeled objects: balls in boxes with exactly k empty boxes (Stirling numbers of the second kind) and the expected number of boxes holding s balls, marking blocks in set partitions, which block sizes and cycle lengths appear, expected leaves and one-child nodes of trees by Lagrange inversion (about n/4 and n/2), leaves of Cayley trees, counting r-regular graphs as a coefficient |
| Generating Functions 9 | Nov 2026 | Permutations whose cycles are all longer than b, reduced words in free groups and with commuting letters, Carlitz compositions (1/(1 - sum z^j/(1+z^j))) by iterating a functional equation and through Smirnov words, increasing binary trees of bounded height, functional graphs with bounded cycles or trees |

## Paper

**Limit Laws for Root Degrees in Random Trees** (Dec 2026) -- my expository paper for this course, on how many children the root of a large random tree has. It builds bivariate generating functions that track both size and root degree, counts the trees with a given root degree, and takes the limit. Topics include:

- Plane trees: T(z) = z/(1 - T(z)); by Lagrange inversion, in the limit P(root has k children) = k/2^(k+1)
- Cayley trees (labeled, children unordered): T(z) = z*e^(T(z)); in the limit, P(root has k children) = e^(-1)/(k-1)!
- Simply generated trees T(z) = z*Phi(T(z)), following Flajolet and Sedgewick: the general limit law p_k = k*phi_k*tau^(k-1)/Phi'(tau), which recovers both cases above
- Size biasing: the limit is the tree generator's offspring distribution weighted by k

I also gave a presentation on the paper (Nov 2026, in the `Presentation` folder). The `Paper Summary` folder holds the short preview of the paper I wrote in October.

## Course Info

- **Course page:** https://eulercircle.com/classes/generating-functions/
- **Duration:** Fall 2026 (in progress)
- **Format:** Weekly lectures + problem sessions with written problem sets
