# A family of connected and uniformly dense graphs with no cyclic base orderings

Author: Yaoping Zhang  
15 December 2026

## About the paper

A cyclic base ordering of a connected graph $G=(V,E)$ is a cyclic permutation of its edges in which every block of $|V|-1$ consecutive edges is a spanning tree. The conjecture of Kajitani, Ueno and Miyano (1988) asserts that such an ordering exists if and only if the graph is uniformly dense. The necessary direction has long been established, but the sufficient direction has been elusive with only partial results under additional constraints. In this work, we present a simple outerplanar graph as a counterexmple to the sufficiency side with $35$ vertices and $42$ edges that is strictly uniformly dense but has no cyclic base orderings. More generally, for integers $h\ge4$, $d\ge2$, $r=hd$ and $K\ge r-d-1$, we construct counterexamples with $m=rK+d$ edges, $m-r+1$ vertices, cycle rank $r$, and girth $K+1$. In particular, size and girth are unbounded even when the cycle rank is eight. A complete proof on why these graphs are uniformly dense yet with no cyclic base orderings is provided, along with its Lean formalization for verification.

[Read the paper](main.pdf)

## The two principal results

The concrete graph has 35 vertices and 42 edges. It consists of a heptagon
with a private five-edge alternate path across every side, retaining the
seven original sides. It is strictly uniformly dense, simple, outerplanar,
and has no cyclic base ordering.

The family uses integers h >= 4, d >= 2, r = hd, K >= r-d-1. Start with a
cycle of length K + d, select any r - 1 of its edges, and add a private K-edge
alternate path across each selected edge. Its edge count is rK + d, vertex
count rK + d - r + 1, cycle rank r, and girth K + 1. Every member is strictly
uniformly dense and has no cyclic base ordering.

## Verification scope and historical notes

The human proof allows arbitrary placement of the selected cycle edges.
The accompanying Lean construction chooses consecutive selected edges; it
proves the full existential parameter family. The planar-dual exposition
and account of earlier work are outside that formalization. The paper spells out
the exact geometric meaning of the formal outerplane-drawing certificate.

The existing Lean archive is preserved unchanged. Its included logs record
the previous build and axiom audit; the archive was not rebuilt as part of
typesetting this paper.

No claim of historical priority or global minimality is made.

## The Lean verification
Lean formalization of the proof is provided under the verification/ directory as a zip file and
successfully passed checking by Lean 4.19.0 compiler with Mathlib 4.19.0. 

## How to cite

If you reference this paper or the Lean formalization, please cite:

**Plain text (AMS / standard):**
> Y. Zhang, *A family of connected and uniformly dense graphs with no cyclic base orderings*, Zenodo (2026). https://doi.org/10.5281/zenodo.25477066

**BibTeX:**
```bibtex
@misc{zhang2026cyclic,
  author       = {Zhang, Yaoping},
  title        = {A family of connected and uniformly dense graphs with no cyclic base orderings},
  year         = {2026},
  month        = dec,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25477066},
  url          = {[https://doi.org/10.5281/zenodo.25477066](https://doi.org/10.5281/zenodo.25477066)}
}
```
