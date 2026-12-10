# Borel graphs with an aleph_0-chromatic factor and Hedetniemi gap one

**Claim.** For every finite n >= 3 there are Borel graphs G and H with

    (chi_B(G), chi_B(H), chi_B(G x H)) = (aleph_0, n+1, n),

where chi_B is the Borel chromatic number and G x H is the categorical
(tensor) product. The same graphs also give the triple (n+1, n+1, n).

By Hajnal's theorem, no triple of the form (aleph_0, n+1, n) occurs for
ordinary chromatic numbers, so these examples cannot come from finite or
abstract counterexamples to Hedetniemi's conjecture. For the triple
(n+1, n+1, n), Borel failures of the product inequality already follow from
Tardif's finite counterexamples; the note says exactly what it adds there
(Remark 6.1). The note also proves the upper bound chi_B(H) <= 5 for He's
graph H.

Files: `note.pdf` (10 pages) and its source `note.tex`.

## Relation to He, arXiv:2612.03444

Jialiang He, *A four-color counterexample to Hedetniemi's conjecture for Borel
graphs* (arXiv:2612.03444, 2 Dec 2026), constructs Borel graphs realising
(aleph_0, 4, 3). He asks for which 3 <= m < n <= aleph_0 the triple
(aleph_0, n, m) occurs. This note answers that question for every pair
(m, n) = (n, n+1) with n >= 4; the case n = 3 is He's result.

The note builds directly on He's preprint and uses its results as stated
there: Proposition 2.1, Lemmas 3.2, 3.3 and 4.1, and He's verification of the
hypotheses of Lemma 4.1 in the proof of his Main Theorem. Those statements were
checked against He's text but are not re-proved here, so the note depends on
them. The new ingredient is a short combinatorial lemma (Lemma S). It reduces
Borel n-colourings of the Borel graph K_n^N to He's lemma on 3-colourings of
K_3^N, which lets He's construction be run with n colours.

Open: other gaps, for example whether (aleph_0, 5, 3) occurs, and the exact
value of chi_B(H) for He's graph (4 or 5).

## Referee notes

The note was checked by two independent AI referee reads before release:

1. A hostile read of the argument as first written up (Lemma S, the rigidity lemma for Borel
   n-colourings of K_n^N, the lower and upper bounds): no error found.
2. A second line-by-line read, which also compared every citation of He with
   his text (arXiv v1): no mathematical error found. It asked for minor fixes,
   all of which were made: crediting Tardif's finite counterexamples, Hajnal
   and El-Zahar-Sauer, and narrowing the novelty claim to (aleph_0, n+1, n);
   a corrected title; stating the dependence on He's preprint explicitly;
   citing Godsil-Royle for Lemma 2.1; notation aligned with He's; and several
   small wording and proof-detail fixes.

Neither read is a substitute for peer review. Citations of the item numbers
in Kechris-Solecki-Todorcevic are given as recorded in Kechris-Marks, because
no open copy of the original was available.

## AI use

AI systems (Anthropic's Claude models) were used throughout: to find the
question, to work out the generalisation and its proofs, to draft and revise
the note, to check the literature and citations, and to referee the
argument. The work was directed and checked by Lee Marshall, who is
responsible for it. The byline of the note says this in short form. The note
has not been peer reviewed.

## Licence

The note is licensed under CC BY 4.0 (`LICENSE-note.md`).
