# Almost palindromicity of pre-merged determinants

The note contains complete written proofs of Conjectures 9.63 and 9.64 of
arXiv:2003.02112v2 and a self-contained verification of So Okada's argument for
Conjecture 9.66. At width at least three, with unit weights and any positive
integral constant base shift, the almost-palindromic degree shifts between zero
and G are precisely those satisfying 2e=G. The full characterization and the
interior-coefficient argument are credited to So Okada in the note.

The byline is Haobo Ma (ChronoAI Pte Ltd, Singapore), followed by Wenlin Zhang
(National University of Singapore; ChronoAI Pte Ltd, Singapore). The license is
Creative Commons Attribution 4.0 International, CC BY 4.0.

## Build

Compile the source with Tectonic 0.17.0:

    tectonic note.tex

Or compile it twice with pdfLaTeX (the bibliography is included in the source):

    pdflatex -no-shell-escape note.tex
    pdflatex -no-shell-escape note.tex

## Exact computations

Python 3 with the standard library is sufficient:

    python3 verify.py > checked-results.json

The Gaussian polynomials are computed by the q-Pascal recurrence and checked
against subset enumeration for all 66 pairs 0 <= k <= n <= 10. Other checks cover
1,486 higher-width endpoint instances and 4,845 width-two instances, together
with the counts, constant-base-shift and constant-weight formulas and the
width-two family extending Example 9.65.

For the all-shift characterization, the checker enumerates all fitting tuples
at widths 3, 4 and 5, last upper index at most 10, base shifts 1 through 3, and
every degree shift 0 through G: 75,981 cases. A second range at widths 3,4,5,6
uses respective last-upper bounds 10,10,11,12, base shifts 1 through 4 and every
integer shift 1 <= e < G/2: 64,508 cases. The minimum A_e is 2. These two ranges
overlap; their counts are reported separately. All computations use exact
integers. The proofs in the note establish the statements for all admissible
parameters.

Expected SHA256 of the generated checked-results.json:

    8d6c08c7922a9c48510e1cb96fbb8eb8bb3acd26cf82a197505ea2bc18652fa6

The stable note ID is `okada-2020-premerged-determinant-nonpalindromic`;
the scientific revision is 3, as recorded in `metadata.json`.

## Formal theorem

The declaration `result : claim` in the following source proves non-almost-
palindromicity for width at least three, unit weights, unit base shift and
degree shift zero:

https://github.com/the-omega-institute/trureturing/blob/4a7117cee792c7d5598d7f4770577d557fb45137/D5/S3/Combinatorics/GaussianQuotient/OkadaPreMergedNonPalindromic.lean

Its definitions `preMerged` and `IsAlmostPalindromic` are the difference of the
direct and reversed Gaussian products and the palindrome condition on the
ordered nonzero coefficients. Its lemmas `low_end` and `high_end` supply the
endpoint coefficients in that scope. The width-two classification, counting
formulas, constant-base-shift extensions and all-shift characterization have
written proofs in the note and the finite checks described above.

## References

- So Okada, arXiv:2003.02112v1 (March 2020), Proposition 4.9,
  equation (4.1.5), p.102; Lemma 4.51, p.149; Conjectures 4.63,
  4.64 and 4.67 and Example 4.66, pp.155–156. These use the term
  “almost symmetric”; the numbered statements in the note use v2.
  https://arxiv.org/abs/2003.02112v1
- So Okada, arXiv:2003.02112v2, Definitions 1.10, 9.4, 9.48, 9.52;
  Propositions 9.12 and 9.47; Section 9.8.3, pp. 96–97.
  https://arxiv.org/abs/2003.02112v2
- So Okada, author manuscript dated 18 November 2026, Section 11.
  https://so-okada.github.io/research_files/phases.pdf
- Richard P. Stanley, Log-concave and unimodal sequences in algebra,
  combinatorics, and geometry, Ann. New York Acad. Sci. 576 (1989), 500–535,
  p. 501, equations (2)–(3), and p.516, equation (15).
  https://doi.org/10.1111/j.1749-6632.1989.tb16434.x

## Further covered consequences

At fixed final upper index lambda and width mu>=3 there are binomial(lambda+1,2mu-1) fitting tuples, all with non-almost-palindromic zero-shift determinants. At width two the exceptional proportion is 6(lambda-1)/(lambda(lambda+1)), asymptotic to 6/lambda. For constant integral weights w>=2 and width at least two, the zero-shift determinant has first nonzero coefficient w and last coefficient one. Multiplication by q^s (s>=0) and substitution q->q^k (k>=1) preserve almost palindromicity. The explicit family a=(0,1), b=(m,n), 1<=m<n, has P=q^m(1+...+q^(n-m-1)), with a constant unimodal nonzero coefficient sequence.

The Example 9.65 family has width two; it does not contradict the width-at-least-three hypothesis of Conjecture 9.66. The other density, log-concavity and unimodality conjectures listed in the note remain outside its stated coverage.
