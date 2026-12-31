# REV-LOCK

## Repository status (2026-12-31)

This repository currently stores numerical bundle files for the cap-4 seed experiments. The committed artifacts are not yet self-describing certificates: the `.npy` array schema, variable ordering, graph encoding, and certificate semantics have not been documented or independently decoded here.

### Current artifact inventory

- Two n=52 bundles:
  - `bundle_n52_seed53_repaired2_x.npy`
  - `bundle_n52_seed59_repaired2_x.npy`
- Seven n=64 bundles:
  - `bundle_n64_seed23_cross31_repaired_x.npy`
  - `bundle_n64_seed31_cross23_repaired_x.npy`
  - `bundle_n64_seed31_repaired_x.npy`
  - `bundle_n64_seed37_cross31_repaired_x.npy`
  - `bundle_n64_seed37_repaired2_x.npy`
  - `bundle_n64_seed43_cross31_repaired_x.npy`
  - `bundle_n64_seed43_repaired2_x.npy`
- Two n=80 bundles:
  - `bundle_n80_seed61_repaired_x.npy`
  - `bundle_n80_seed67_repaired_x.npy`

The names are recorded literally. They are not a substitute for a manifest specifying dimensions, dtype, variable ordering, graph identity, seed, repair procedure, and intended mathematical role.

## Priority: exact n=64 seed-pair primal–dual audit

The next target is the seed-31 / seed-43 comparison, not further seed generation. Compute and independently verify four rational bounds:

- `U31`: valid upper bound for the seed-31 instance;
- `L31`: valid lower bound for the seed-31 instance;
- `U43`: valid upper bound for the seed-43 instance;
- `L43`: valid lower bound for the seed-43 instance.

The decisive separation test is `L43 > U31`. No such separation is claimed by this repository snapshot. The values and exact certificates remain to be produced and checked.

### Required audit inputs

1. Exact graph/constraint encodings for both instances.
2. A manifest for every numerical bundle: shape, dtype, variable ordering, seed, repair provenance, and graph/instance digest.
3. Exact primal candidate and objective evaluation.
4. Exact dual certificate, coefficient system, and rational feasibility checks.
5. A solver-independent verifier that checks the primal/dual inequalities and rejects malformed, non-rational, or mismatched-instance artifacts.
6. A comparison report containing `U31`, `L31`, `U43`, `L43`, the exact difference `L43-U31`, and all source hashes.

### Fail-closed status

Until the graph encodings, coordinate maps, exact certificates, and verifier are present and replayed, classify the seed-pair separation as **ABSTAIN**. A floating-point solver status, repaired vector, or unverified numerical objective is not a rational certificate.

See [the seed-pair audit plan](docs/seed-pair-audit.md) for the closure checklist.
