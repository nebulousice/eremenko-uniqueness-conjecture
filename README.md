# Uniqueness and non-uniqueness of electrostatic skeletons: parallelograms, symmetry, and quadrilaterals

Paper title: *Electrostatic skeletons of convex polygons: uniqueness*.

Sukhraj Sachdeva, 2026-11-30. Zenodo: [10.5281/zenodo.24670755](https://doi.org/10.5281/zenodo.24670755).

Eremenko's uniqueness conjecture states that every convex polygon has exactly one electrostatic skeleton. This paper proves that if the complement of S[w] is connected, then the Riesz measure of w is the only electrostatic skeleton. It verifies the condition for:
- triangles;
- convex kites;
- rectangles;
- regular polygons;
- every parallelogram.

It also proves a structure theorem and a tangent-ray theorem for convex quadrilaterals. Uniqueness for all convex quadrilaterals, and for general convex polygons, remains open.

Companion paper (existence): [10.5281/zenodo.24670761](https://doi.org/10.5281/zenodo.24670761).

## Files

- `paper2_uniqueness.pdf`, `paper2_uniqueness.tex`: the paper (43 pp).
- `archive/`: the unpacked `lean4_and_numerics_archive.zip`.
  - `archive/numerics/` holds the scripts and outputs of the floating-point sanity check of §8, which is uncertified and used by no proof. See `NUMERICS-DETAIL.md`.

Every result is proved by hand; nothing in this paper is formalized in Lean.

Disclosure: Human researcher assisted by AI systems during search, proof drafting, and verification. Internally audited and computationally verified, externally unrefereed.
