# Minimal Mahler measures at degrees 2, 3, 4

For each degree d in {2, 3, 4}, the polynomial `x^d − x − 1` attains the
minimal Mahler measure among monic irreducible integer polynomials of
degree d with measure above one — and the three minima are pinned
exactly: M² = M + 1 (the golden ratio), M³ = M + 1 (the plastic ratio —
the smallest Pisot number, Siegel's constant), and M⁴ = M³ + 1 (by
Siegel 1944 the second-smallest Pisot number, attained by a non-Pisot
polynomial). Nine compared theorems, kernel-checked in Lean 4 +
Mathlib; attainment is theorem-backed (the minimizers' irreducibility
is on the compared surface).

Method: a Graeffe-certificate architecture over Mathlib's
Mahler-measure API — the coefficient bound cuts each degree to a finite
box at a rational threshold, and all 6,339 box certificates
(21 / 147 / 6,171) are kernel-decided with plain `decide`; no
`native_decide` anywhere. Axioms on every compared theorem: `propext`,
`Classical.choice`, `Quot.sound`.

`Challenge.lean` states the nine results with placeholder proofs;
`Solution.lean` proves them all; `comparator.json` is the machine
comparison surface; `formalization.yaml` carries sources,
classification, and disclosure.

Build:

```
lake exe cache get
lake build
```

(pinned toolchain and Mathlib; a green build is the kernel
verification).

This entry is part of a larger kernel-verified development:
[stalex444/pdt-lean](https://github.com/stalex444/pdt-lean)
(Zenodo concept DOI
[10.5281/zenodo.21210683](https://doi.org/10.5281/zenodo.21210683)).
