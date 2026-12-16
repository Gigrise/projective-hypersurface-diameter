Large intrinsic diameter of projective hypersurfaces with a prescribed hyperplane section
Maxim Cucimacra

The file Diameter.lean contains the definitions and proof in one module.
Its only import is Mathlib. The definitions through Claim are adapted from
the proposed statement by Gigrise at
https://github.com/lefttosolve2/open-math-agents/pull/303030
revision fa7187c1647abaf3ed98078337b5ae5928707177. The file omits the
statement template's placeholder. It proves the negation directly.

Scope
-----
OMA.S_mo_446395.distant_section gives, for any nonnegative B, a smooth
surface in CP^3, a nonempty section at infinity of intrinsic diameter at
most 3 pi, and a point at distance at least B+1 from every point of the
section. The construction uses concurrent lines at infinity.

OMA.disproof refutes the existence of a uniform bound in terms of an
upper bound for the infimum of the section diameters. It addresses
question 1 of https://mathoverflow.net/q/446395.

The degree bound, prescribed smooth section, Fermat estimate and sharper
pi bound are proved in the paper. These refinements are outside the Lean
proof. The file works with paths in the punctured cone. The paper explains
the equivalence with paths in the projective set.

Reproduction
------------
Lean 4.33.1
Mathlib 0df444a360eaa60ab8c11dca51a86af692955474

With Git and Elan installed, download the ancillary files together and
run the following commands in the directory containing lakefile.toml
and lean-toolchain. The first run needs network access and enough space
for Lean and Mathlib.

    lake update
    lake exe cache get
    lake build Diameter
    lake env lean -DautoImplicit=false -DrelaxedAutoImplicit=false -DwarningAsError=true Diameter.lean
    lake env leanchecker --verbose Diameter

Alternatively, in a project with the pinned Mathlib already available,
the fourth command alone checks the source. It prints the axiom lists.
For kernel replay build the module first, as in the third command.

The expected axiom dependencies of each of the two theorems are
propext, Classical.choice and Quot.sound. No project-specific theorem
or admitted statement is imported.

Guide to declarations in OMA.S_mo_446395
-----------------------------------------
fsDist, pathLength, innerDist, innerDiam, minSectionDiam, Claim
    Projective distance, path length and the proposed uniform estimate.
chartStep_le, innerDist_ge_of_chart_partitions
    Lower bounds by affine chord sums.
surface_regular_at_infinity, fan_bound
    Smooth projective closure and control of the section.
layers_exist, detour, barrier, collect_samples, long_polynomial
    Finite tangent balls, polynomial separation and the path bound.
reduce_finite, critical_finite, realize
    Regular affine level and smooth surface.
chart_prefix, lift_partitions, distant_section, unbounded_surfaces
    Passage to arbitrary paths and the counterexamples.
