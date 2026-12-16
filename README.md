# Large intrinsic diameter of projective hypersurfaces with a prescribed hyperplane section

**Maxim Cucimacra** · Preprint · 17 December 2026

[Read the paper (PDF)](Cucimacra-Diameter.pdf) · [LaTeX source](main.tex) · [Lean proof](anc/Diameter.lean) · [Verification instructions](anc/README.txt)

Suppose two points lie on a smooth projective hypersurface. A hyperplane through both points cuts out a section, and any path in that section is also a path on the hypersurface. So an upper bound on the diameters of **all** sections gives an upper bound on the diameter of the hypersurface.

What if we know that just **one** section has small diameter? [Korshunov’s first question on MathOverflow](https://mathoverflow.net/q/446395) asks whether this suffices for a uniform bound. The paper gives a counterexample. All distances are measured along paths in the set under consideration, using the Fubini–Study metric.

## Result

Fix a hyperplane $H$ in complex projective space $\mathbb{CP}^n$, with $n\geq 3$. For every sufficiently large degree $d$ and every smooth hypersurface $Y$ of degree $d$ in $H$, there is a smooth degree-$d$ hypersurface $X$ meeting $H$ transversely in $Y$ and a point $p\in X$ such that

$$
\operatorname{dist}_X(p,Y)\geq c_n\sqrt{\log d}.
$$

Here $c_n>0$ depends only on the dimension. Taking $Y$ to be a Fermat hypersurface gives $\operatorname{diam}(Y)\leq 2n+4$ while the diameter of $X$ grows without bound.

## What Lean verifies

The [Lean 4 proof](anc/Diameter.lean) verifies the qualitative counterexample in $\mathbb{CP}^3$. For every $B\geq 0$ it constructs a smooth surface with a plane section made of concurrent lines. The section has intrinsic diameter at most $3\pi$, yet some point on the surface is at intrinsic distance at least $B+1$ from the section.

The formal result is `OMA.S_mo_446395.distant_section`. The theorem `OMA.disproof` deduces the failure of the proposed uniform bound. The quantitative estimate, the prescribed smooth sections and the sharper bounds in the paper are outside the formalization.

## Reproducing the checks

To typeset the paper, run `tectonic main.tex` from the repository root. The figure and bibliography are included in the source.

With Git and Elan installed, run the following from the repository root to build the Lean proof and replay it in the kernel.

```sh
cd anc
lake update
lake exe cache get
lake build Diameter
lake env leanchecker --verbose Diameter
```

The [verification instructions](anc/README.txt) give the pinned Lean and Mathlib versions, the expected axioms and a guide to the declarations. The paper’s acknowledgements describe the use of AI in developing the argument, formalization and manuscript.
