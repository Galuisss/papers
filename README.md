# Papers by Xuyang Peng

## Low-dimensional topology

- **Chern–Simons rationality and volumes of Galois conjugates**\
  Assuming OpenAI’s [period orbit bound](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Monodromy-and-algebraic-relations-among-periods-December-11-2026/paper.pdf) and [étale realization lemma](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/paper.pdf), the paper answers [K3 Problem 3.64](https://bpb-us-e2.wpmucdn.com/websites.umass.edu/dist/b/22144/files/2026/04/K3-problem-list-watermarked.pdf#page=177) negatively. On the homology sphere obtained by $+1/2$ surgery on the mirror of $5_2$, four irreducible $SU(2)$ classes have rational Chern–Simons values and the other four have algebraically independent values. The paper also proves Nosaka’s reciprocity conjecture for $\mathrm{SL}_2(\mathbb C)$ unconditionally. [PDF, 11 pp.](chern-simons-rationality-and-volumes-of-galois-conjugates.pdf)

## Number theory

- **Zagier’s dilogarithm conjecture and relations among single-valued polylogarithms**\
  Assuming OpenAI’s [period orbit bound](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Monodromy-and-algebraic-relations-among-periods-December-11-2026/paper.pdf) and [étale realization lemma](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/paper.pdf), the five-term relation and oddness under conjugation generate all polynomial relations among Bloch–Wigner dilogarithms at algebraic points, even over the field obtained by adjoining all logarithms of nonzero algebraic numbers to $\overline{\mathbb Q}$. For Zagier’s single-valued polylogarithms in all weights $n\ge2$, the paper gives a terminating algorithm that computes generators of the full ideal. Each generator is a rational linear relation in one weight. [PDF, 15 pp.](zagiers-dilogarithm-conjecture-and-relations-among-single-valued-polylogarithms.pdf)

- **Gamma values at reduced fractions and periods of Fermat curves**\
  A classical identity at denominator $14$ disproves the reduced-fraction prediction of Gun, Murty and Rath. The paper gives an unconditional upper bound for every denominator by counting vanishing Euler factors once per odd character. Assuming OpenAI's [period orbit bound](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Monodromy-and-algebraic-relations-among-periods-December-11-2026/paper.pdf) for Fermat curves, it proves equality and computes the transcendence degree of any finite set of gamma values at positive rational arguments. [PDF, 6 pp.](gamma-values-at-reduced-fractions-and-periods-of-fermat-curves.pdf)

- **The strong Chowla–Milnor conjecture across weights**\
  Assuming the [period orbit bound](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Monodromy-and-algebraic-relations-among-periods-December-11-2026/paper.pdf) and [étale realization lemma](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/paper.pdf) of OpenAI, the paper proves that for each fixed denominator $q>1$, the number $1$ and the Hurwitz zeta values $\zeta(k,a/q)$ at reduced fractions in $(0,1)$ are linearly independent over $\mathbb Q$ across all integer weights $k\ge2$. [PDF, 8 pp.](the-strong-chowla-milnor-conjecture-across-weights.pdf)

## Quantum computation

- **Yield and reliability of exact magic distillation from symmetric states**\
  A half-filled Dicke state of $n$ qubits yields $\Theta(n)$ perfect CCZ states on average. Requiring the failure probability to decay exponentially in the requested count reduces the optimal yield to $\Theta(\log n)$. For symmetric pure states of fixed-size blocks in prime local dimension, the many-copy exact rate is comparable to the relative entropy of magic, while the exponentially reliable yield from a single preparation scales with the second stabilizer Rényi entropy up to an additive constant. [PDF, 55 pp.](yield-and-reliability-of-exact-magic-distillation-from-symmetric-states.pdf)

- **Exponential lower bounds on approximate stabilizer rank**\
  Assuming the planar correlation bound in OpenAI's [Arithmetic tensor geometry](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Arithmetic-tensor-geometry-December-11-2026/paper.pdf), every fixed pure non-stabilizer state on finitely many qubits has exponential approximate stabilizer rank at every fixed Euclidean error below one. [PDF v2, 7 pp.](exponential-lower-bounds-on-approximate-stabilizer-rank.pdf)

## Representation theory

- **Asymptotic Foulkes' conjecture in every fixed dimension**\
  Proves Foulkes' multiplicity comparison in each fixed dimension for all sufficiently large outer degrees $a$ and every $b\ge a$. [PDF, 25 pp.](asymptotic-foulkes-conjecture-in-every-fixed-dimension.pdf) · [Lean 4](https://github.com/Galuisss/foulkes-fixed-dimension-lean)

- **Foulkes' conjecture at the quadratic boundary and for the seventh, eighth and ninth symmetric powers**\
  Proves Foulkes' comparison in orders seven through nine and sharpens the quadratic bound for canonical surjectivity. [PDF v2, 39 pp.](foulkes-conjecture-at-the-quadratic-boundary.pdf) · [Hexagon v1](https://hexagonmath.org/2612.00293v1) · [Lean 4 and programs](https://github.com/Galuisss/foulkes-verification)

## Tensor rank

- **Restricted partition rank of products of diagonal tensors**\
  Gives linear rank bounds and characterizes when at most five allowed partitions force rank $\Omega(n^{1+\varepsilon})$. [PDF, 10 pp.](restricted-partition-rank-of-products-of-diagonal-tensors.pdf) · [Hexagon](https://hexagonmath.org/2611.01470v1) · [Source and certificate](https://hexagonmath.org/src/2611.01470v1)

## Automata theory

- **Generalized star height at most two**\
  Proves that every regular language has generalized star height at most two. [PDF, 34 pp.](generalized-star-height-at-most-two.pdf) · [Lean 4](https://github.com/Galuisss/generalized-star-height-lean)

## Computational complexity

- **Promise-SAT beyond the Five Families: A Sharp Six-Tuple Threshold**\
  Shows that six accepting tuples are the minimum for BLP+AIP to solve a Boolean Promise-SAT example outside the five known families. [PDF, 12 pp.](promise-sat-beyond-the-five-families.pdf) · [Hexagon](https://hexagonmath.org/2612.00373v1) · [Source and verifier](https://hexagonmath.org/src/2612.00373v1)

- **Push and PushPush Puzzles Are PSPACE-Complete**\
  Proves PSPACE-completeness for unbounded-strength Push and PushPush and for their exact-storage versions at every strength. [PDF, 101 pp.](push-and-pushpush-puzzles-are-pspace-complete.pdf) · [Hexagon](https://hexagonmath.org/2611.01244v1) · [Lean 4](https://github.com/Galuisss/push-puzzles-lean)

## Lambda calculus and semantics

- **First-Visit Trees for Contextual Equivalence in the Lambda Calculus**\
  Resolves all five parts of TLCA problem 18 using first-visit trees for finite untyped λ-terms. [PDF, 16 pp.](first-visit-trees-for-contextual-equivalence-in-the-lambda-calculus.pdf) · [Lean 4](https://github.com/Galuisss/first-visit-trees-lean) · [TLCA problem 18](https://tlca.di.unito.it/opltlca/opltlcasu25.html)

- **Double Fixed Points and Uniform Universal Generators**\
  Proves Statman’s two fixed-point equations are incompatible and constructs a recurrent uniform universal generator. [PDF, 25 pp.](double-fixed-points-and-uniform-universal-generators.pdf) · [Lean 4](https://github.com/Galuisss/double-fixed-points-and-uniform-universal-generators)

- **Order completeness of the untyped λ-calculus**\
  Settles Selinger’s order-incompleteness question by representing prescribed posets in every consistent λ-theory. [PDF, 11 pp.](order-completeness-of-the-untyped-lambda-calculus.pdf) · [Lean 4](https://github.com/Galuisss/selinger-lean)

- **Scott Models and the Complexity of the Omega Rule**\
  Proves Π¹₁-completeness of the ω-rule already on numeral instances of a single closed normal form. [PDF, 25 pp.](scott-models-and-the-complexity-of-the-omega-rule.pdf) · [Lean 4](https://github.com/Galuisss/scott-models-and-the-complexity-of-the-omega-rule)

## Type theory

- **Positive Recursive Types and the Limits of System Fω**\
  Separates positive recursive types from System Fω with a closed term using one β-redex, one fold, and one unfold. [PDF, 11 pp.](positive-recursive-types-and-the-limits-of-system-f-omega.pdf) · [Lean 4](https://github.com/Galuisss/positive-recursive-types-lean) · [TLCA problem 5](https://tlca.di.unito.it/opltlca/opltlcasu12.html)

- **Collapse and Separation in the System Fω Typability Hierarchy**\
  Settles Urzyczyn’s conjecture and distinguishes every pair of orders by requiring a type of the form $A\to A$. [PDF, 27 pp.](collapse-and-separation-in-the-system-f-omega-typability-hierarchy.pdf) · [Hexagon](https://hexagonmath.org/2612.01358v1) · [Lean 4](https://github.com/Galuisss/fomega-typability-lean)

- **Conservativity of De Morgan Cubical Type Theory in ZFC**\
  Proves in ZFC that De Morgan cubical type theory with same-level Glue and face-lattice quantification is conservative over axiomatic HoTT. [PDF, 45 pp.](conservativity-of-de-morgan-cubical-type-theory.pdf)

## Fair division

- **Which Goods Must Be Abundant to Guarantee Fair Division?**\
  Characterizes which goods must be abundant for envy-free allocation and proves that a single type suffices for EFX under nonnegative additive valuations. [PDF, 46 pp.](which-goods-must-be-abundant-to-guarantee-fair-division.pdf) · [Hexagon](https://hexagonmath.org/2612.00534v1) · [Lean 4](https://github.com/Galuisss/fair-inventories-lean)
