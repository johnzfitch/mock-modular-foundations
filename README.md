# Mock Modular Forms and the Geometry of Forgetting

*Classical foundations for spectral memory*

John Zachary Fitch (zack@internetuniverse.org) · ORCID [0009-0007-7953-1531](https://orcid.org/0009-0007-7953-1531)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25745552.svg)](https://doi.org/10.5281/zenodo.25745552)

**DOI:** [10.5281/zenodo.25745552](https://doi.org/10.5281/zenodo.25745552) (all versions; resolves to the latest). Release `v1.0.0` is archived as [10.5281/zenodo.25745554](https://doi.org/10.5281/zenodo.25745554).

The paper is [`01b-classical-foundations.pdf`](01b-classical-foundations.pdf), 58 pages. This repository also has the LaTeX source.

## Abstract

The companion paper compares self-attention with Eichler integration and derives a spectral fidelity hierarchy for cross-session memory reconstruction. The comparison is an analogy. No theorem says that attention is an Eichler integral, or that a context window is a mock modular form. This paper develops the classical number theory behind the comparison, and it proves the exact statements about the function that the memory algorithm reconstructs. For weight k &gt; 1 this function extends to a holomorphic function on the upper half-plane. Its completion by a prescribed shadow is harmonic, and the completion is never modular unless the function is zero.

A mock modular form is a holomorphic function that in general is not modular, but becomes modular when one adds an integral of a second function, its shadow. The sum is called the Zwegers completion. We prove that the completion is harmonic and that the ξ-operator gives the shadow back up to sign, and we describe in Eichler–Shimura cohomology what the modular transformation law says about the two summands. We derive the formula for the period function, which is the modularity defect at a session boundary, and explain how the defect determines the Petersson norm of the shadow (Haberland’s formula at integer weight, the Knopp–Neururer pairing at real weight).

We prove that the fidelity hierarchy is strict at every history length, by total positivity of the Eichler kernel. We give the full construction of the shadow-first algorithm: the Petersson weights, the reproducing kernel Hilbert space of the Eichler kernel, and the convergence of the discretized session period integral. We also develop the vector-valued cocycle formulation. It includes the bisection space, in which merging two sessions can raise the level. Classical theorems are quoted with references. Familiarity with modular forms at the level of Bringmann–Folsom–Ono–Rolen (2017) is assumed.

## Files

| Path | What it is |
|---|---|
| `01b-classical-foundations.pdf` | the paper |
| `01b-classical-foundations.tex` | its LaTeX source |
| `01b-supplement.pdf` | the supplement |
| `01b-supplement.tex` | its LaTeX source |
| `shadow_series.bib` | the bibliography |

## Lean proofs

Results of this paper are proved in Lean 4 with Mathlib, in [`lean/ClassicalFoundations`](https://github.com/johnzfitch/lean-proofs/tree/main/lean/ClassicalFoundations) of the repository [`lean-proofs`](https://github.com/johnzfitch/lean-proofs). The `README.md` there says which statements are proved, where the formal statement differs from the paper, and what is not formalized.

## The source

The LaTeX source uses Etch & Sketch, my own LaTeX style, which is not public. So the PDF in this repository is the reference copy, and the source is here to be read.

## Use of AI

The paper says in its text what language models did in this work.

## License

The paper and its figures are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE).
