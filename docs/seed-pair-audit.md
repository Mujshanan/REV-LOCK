# n=64 seed-31 / seed-43 exact primal–dual audit

**Status: ABSTAIN — audit artifacts not yet complete.**

## Objective

Establish or refute the strict cross-instance separation

[
L_{43}>U_{31},
]

where each bound is a rationally certified bound for its own, explicitly identified instance.

## Bound ledger

| Quantity | Meaning | Current value | Evidence |
| --- | --- | --- | --- |
| (U_{31}) | Seed-31 primal upper bound | Not computed/verified here | Missing exact primal certificate |
| (L_{31}) | Seed-31 dual lower bound | Not computed/verified here | Missing exact dual certificate |
| (U_{43}) | Seed-43 primal upper bound | Not computed/verified here | Missing exact primal certificate |
| (L_{43}) | Seed-43 dual lower bound | Not computed/verified here | Missing exact dual certificate |
| (L_{43}-U_{31}) | Separation margin | Unknown | Depends on all four verified bounds |

Do not fill this table from floating-point solver output alone.

## Existing n=64 files

The repository contains these seven files:

- `bundle_n64_seed23_cross31_repaired_x.npy`
- `bundle_n64_seed31_cross23_repaired_x.npy`
- `bundle_n64_seed31_repaired_x.npy`
- `bundle_n64_seed37_cross31_repaired_x.npy`
- `bundle_n64_seed37_repaired2_x.npy`
- `bundle_n64_seed43_cross31_repaired_x.npy`
- `bundle_n64_seed43_repaired2_x.npy`

Their internal schemas and mathematical roles are not yet established by repository documentation. Preserve the original bytes. Decode each file with a safe, non-pickle NumPy load and record shape, dtype, finite-value checks, and SHA-256 before interpreting it. Do not infer graph identity or variable ordering from the filename.

## Closure checklist

### Instance identity and provenance

- [ ] Recover the exact seed-31 and seed-43 graph/constraint encodings.
- [ ] Record canonical vertex/constraint ordering and a cryptographic digest for each instance.
- [ ] Decode relevant `.npy` bundles with `allow_pickle=False`; record shape, dtype, byte hash, and mapping to the instance.
- [ ] Explain each `cross31` and `cross23` filename by a documented source-to-target mapping; do not assume it is a valid coordinate map.
- [ ] Record the repair operation and its effect on feasibility/objective.

### Primal upper bounds

- [ ] Recover a feasible candidate for each instance.
- [ ] Check all constraints exactly or with a rigorous rational/interval enclosure.
- [ ] Evaluate the objective in exact rational arithmetic.
- [ ] Record (U_{31}) and (U_{43}), with a standalone verifier.

### Dual lower bounds

- [ ] Recover the exact dual coefficient systems for each instance.
- [ ] Rationalize the proposed dual witnesses without silently perturbing feasibility.
- [ ] Verify every equality, inequality, PSD/Gram condition, and normalization using exact arithmetic.
- [ ] Bound integer/rational bit growth and verifier runtime in the input encoding.
- [ ] Record (L_{31}) and (L_{43}), with a standalone verifier.

### Comparison and reproducibility

- [ ] Check that each bound is attached to the correct instance digest and coordinate map.
- [ ] Compute (L_{43}-U_{31}) exactly.
- [ ] Report PASS for separation only if the exact difference is strictly positive.
- [ ] Otherwise report FAIL if a verified nonpositive difference refutes the target, or ABSTAIN if any certificate or identity check is unresolved.
- [ ] Add tests for malformed arrays, NaN/Inf, wrong dimensions, wrong instance digest, invalid rational recovery, and failed PSD checks.
- [ ] Archive commands, environment, source revision, raw output, and hashes.

## Acceptance rule

[
	exttt{PASS}iff
	ext{all four bounds are independently verified and }L_{43}-U_{31}>0.
]

A timeout, solver success flag, floating-point feasibility, or unsuccessful rational recovery is not a conclusion; it is **ABSTAIN**.
