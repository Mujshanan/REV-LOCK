# Five-machine local-to-global theorem: certificate audit

**Date:** 2027-01-01  
**Branch:** `audit/five-machine-certificates-2027-01-01`  
**Scope:** Five-machine state multisets for the payoff
`H = (0, 0, 3, 4, 6, 7)`.

## Main finite universe

Each machine state is an integer pair ((r_i,s_i)) with
(0 \le r_i \le s_i \le 5). There are 21 possible machine states and
[
\binom{21+5-1}{5}=\binom{25}{5}=53,130
]
unordered five-machine multisets.

The supplied manifest partitions this universe as follows:

| Certificate type | Count | Verifier pass / fail | Lemma 1 ordering used? |
|---|---:|---:|---|
| `UNCOND_2` | 39,371 | 39,371 / 0 | No; reported valid for all positive weight vectors |
| `LEMMA1_2` | 5,421 | 5,421 / 0 | Yes; explicit two-machine sorting move checked per case |
| `UNIV_3` | 2,636 | 2,636 / 0 | Yes; every Lemma 1-compatible triple ordering checked |
| `NO_OPPOSING_MARGINAL` | 1,436 | 1,436 / 0 | Yes; checked against the `OPT[M]` table for (M=0,\ldots,15) |
| `MOTZKIN` | 4,266 | 4,266 / 0 | Yes; 4,884 stored Motzkin proof rows cite Lemma 1 |
| **Total** | **53,130** | **53,130 / 0** | — |

The counts sum exactly to 53,130. The uploaded manifest CSV was independently
inspected: it has 53,130 rows, 53,130 unique indices, 53,130 unique canonical
multisets, and the five category counts above.

## Motzkin stage summary

| Stage | Multisets |
|---|---:|
| S1: direct positivity/order/stability refutation | 1,075 |
| S2A: no positive coordinate-0 optimal triple | 2,964 |
| S2B: no positive coordinate-1 optimal triple | 216 |
| S3: all remaining opposing candidate pairs refuted | 11 |
| **Total** | **4,266** |

Reported additional statistics:

- 29,403 stored exact Motzkin proof objects (30,506 attempted, including 1,103 discarded partial Stage 2A proofs).
- No unresolved multisets.
- No four-machine fallback cases.
- Maximum support: 6.
- Maximum integer coefficient: 1,293.
- Certificate archive size: 879,232 bytes.
- Manifest size: 3,131,280 bytes.

## Motzkin stage accounting and reconciliation

Keep three quantities distinct:

- **Terminal manifest category:** 4,266 multisets are classified as MOTZKIN.
- **Stage branches:** S1 = 1,116; S2A = 3,092; S2B = 246; S3 = 11; total = 4,465.
- **Stored proof objects:** S1 = 1,116; S2A = 25,732; S2B = 2,392; S3 = 163; total = 29,403.

| Stage | Branches | Stored and verified proof objects |
|---|---:|---:|
| S1 | 1,116 | 1,116 |
| S2A | 3,092 | 25,732 |
| S2B | 246 | 2,392 |
| S3 | 11 | 163 |
| **Total** | **4,465** | **29,403** |

### Reconciliation of the former 1,103-proof discrepancy

The generator explanation identifies the exact cause. In generate_5m_package.py, solve_preorder called track_proof on each partial Stage 2A proof as soon as it was found. For the 246 branches where Stage 2A did not eliminate every coordinate-0 candidate, generation proceeded to Stage 2B and emitted {"stage": "S2B", "proofs": proofs_2b}. That saved S2B record replaced the partial Stage 2A proof list for that branch. The partial proofs remained in running statistics but were not serialized.

Exactly 1,103 partial Stage 2A proofs were counted but not stored. They contained 142 Lemma 1 rows. They are not needed for the final proof package: the complete Stage 2B refutation independently establishes that no coordinate-1 triple improvement exists for the relevant preorder.

Corrected accounting:
- Earlier attempted-proof counter: 30,506.
- Discarded partial Stage 2A attempts: 1,103.
- Stored proof objects: 30,506 - 1,103 = **29,403**.
- Lemma 1 rows in stored proofs: **4,884**.
- Earlier Lemma 1 counter: 5,026; difference **142**, exactly the discarded partial rows.
- Maximum support: 6; maximum integer coefficient: 1,293; denominator: 1.

The archive certificates_5m.jsonl.gz and manifest manifest_5m.csv are reported unchanged. The supplied verify_5m_package.py result is 53,130 passes and zero failures. The previous direct structural audit extracted 29,403 Motzkin proof objects from the gzip archive and checked all 29,403 exact integer identities successfully. The count is reconciled; it is not an unresolved missing-proof discrepancy.

## Archive and verifier evidence boundary

The manifest independently establishes 53,130 rows, unique indices, unique canonical multisets, and the five category counts. The archive audit establishes 29,403 extractable Motzkin proof objects and exact integer identity checks for all of them. The supplied full-package verifier result is 53,130 passes and zero failures.

The remaining evidence boundary is semantic rather than numerical: the manifest does not itself encode every verifier output or prove that each encoded inequality has the intended interpretation and branch premises. Independent reconstruction of all branch premises and exhaustive candidate coverage remains a separate obligation.

## Controls

Reported exact positive controls:

- Coordinate-0 witness gain: ((1/4,-1/4)).
- Coordinate-1 witness gain: ((31/72,-2/9)).

Reported negative controls rejected:

- `broken_zero_identity`
- `zero_z_vector`
- `negative_y_coeff`
- `infeasible_state_r_gt_s`
- `missing_manifest_row`

These controls should be replayed from their standalone harness as part of the
final reproducibility package.

## Current disposition

| Obligation | Status |
|---|---|
| Five-machine universe cardinality | Checked |
| Manifest row uniqueness and full multiset coverage | Checked against uploaded CSV |
| Five-category partition arithmetic | Checked |
| 29,403 extracted Motzkin integer identities | Checked in prior archive audit |
| All 30,506 reported proofs present in the uploaded archive | Discrepancy; abstain |
| Verifier pass/fail table | Reported 53,130 / 0; logs not embedded in manifest CSV |
| Lemma 1 ordering and equality-preorder branch completeness | Not independently reconstructed |
| OPT triple-candidate exhaustion | Not independently reconstructed |
| Semantic validity of every certificate row against its branch premises | Not independently completed |
| Main five-machine theorem | Conditional; retain ABSTAIN pending the remaining audits |

## Closure checklist

- [ ] Reconcile the 1,103-proof difference using generator counting logic and
      archive serialization rules.
- [ ] Publish verifier source, version/commit, invocation, and raw pass/fail
      logs for all five certificate types.
- [ ] Independently check every Motzkin row's orientation and premise mapping,
      including strict positivity of all five weights and strict improvement
      rows.
- [ ] Verify all Lemma 1-compatible preorders, including exact equality cases
      for payoff-incomparable pairs.
- [ ] Verify exhaustive enumeration of opposing `OPT[M]` triple candidates.
- [ ] Replay both positive controls and all five corruption controls with the
      standalone exact checker.
- [ ] Record hashes for the exact manifest, certificate archive, verifier, and
      logs used for the final proof claim.

**Disposition rule:** the finite theorem is not promoted to PROVED until the
certificate semantics and branch-coverage obligations are independently
closed. Exact identities and complete manifest coverage are necessary but do
not alone establish that the encoded inequalities imply the theorem.

**Standing research rule:** collapse the labels, verify the witness, abstain
on doubt.
