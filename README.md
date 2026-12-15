# Unlikely Intersections for Drinfeld Modules in Positive Characteristic

Companion repository for the preprint **Unlikely Intersections for Drinfeld Modules in Positive Characteristic** (Version 1), Zenodo, DOI [10.5281/zenodo.25217074](https://doi.org/10.5281/zenodo.25217074).

We prove three groups of results on unlikely intersections for Drinfeld modules, and one conditional theorem. First, for a Drinfeld modular variety over a global function field, the Zariski closure of any set of CM points is a finite union of special subvarieties, also when the CM fields are inseparable over the base. The separable case is a theorem of Hubschmid; the inseparable case rests on a fixed finite place at which inseparability forces a non-central Hecke displacement of bounded size, whatever the conductor of the CM order. Second, we prove a uniform Bogomolov theorem for Drinfeld $\mathbb{F}_q[T]$-modules in generic characteristic: given $q$, the rank $r$, an ambient dimension $g$ and a degree bound $\Delta$, there are $\varepsilon_0>0$ and $N_0$ such that, for every Drinfeld module $\phi$ of rank $r$ and every irreducible subvariety $X\subseteq\mathbb{G}_a^g$ of degree at most $\Delta$, the Zariski closure of the points of $X$ of canonical height at most $\varepsilon_0H(\phi)$ is a union of translates of connected $\phi$-submodules of total degree at most $N_0$. Here $H(\phi)$ is an explicit coefficient height of $\phi$, and the translating points cannot in general be taken to be torsion points. Third, in special characteristic the standard formulation of the Zilber--Pink conjecture fails for every product of Drinfeld modules with two isotrivial factors, already in the square of the rank-one module $\psi_T=\tau$, and also for a variety with no torsion points. For products with at most one non-isotrivial factor it holds if and only if there is at most one isotrivial factor. Finally, for products of pairwise non-isogenous Drinfeld modules in generic characteristic in which at most four coordinates belong to repeated isogeny classes, we derive the Zilber--Pink finiteness statement from three explicitly stated hypotheses, which are not proved here.  Version 1 (14 December 2026).

## Contents

| Folder | What | Licence |
|---|---|---|
| `paper/` | the posted LaTeX source and PDF, identical to the Zenodo record | CC BY 4.0 |
| `lean/` | the Lean 4 / Mathlib formalization, added as it compiles | Apache-2.0 |

## Formalization status

Honest status, updated as work lands. "Stated" means the statement compiles with `sorry`; "proved" means kernel-checked on the standard axioms; "audited" means the statement has passed an independent blind read-back and statement audit.

| Results in the paper | Stated in Lean | Proved | Audited |
|---|---|---|---|
| all numbered results | in progress | in progress | not yet |

The paper itself makes no claim of formalization; Version 1 is a preprint and has not been peer reviewed.

## Citation

Cite the paper by its DOI, 10.5281/zenodo.25217074. See `CITATION.cff`.

Copyright (c) 2026 Willamette Lab under Supercompensation.
