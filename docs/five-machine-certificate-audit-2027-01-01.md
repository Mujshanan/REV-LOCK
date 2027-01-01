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
| `MOTZKIN` | 4,266 | 4,266 / 0 | Yes; 5,026 of 30,506 reported Motzkin proofs cite a Lemma 1 row |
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

- 30,506 exact Motzkin proofs.
- No unresolved multisets.
- No four-machine fallback cases.
- Maximum support: 6.
- Maximum integer coefficient: 1,293.
- Certificate archive size: 879,232 bytes.
- Manifest size: 3,131,280 bytes.

## Evidence boundary and unresolved archive discrepancy

An earlier direct structural audit of the uploaded gzip JSONL found exactly
53,130 records and checked 29,403 extractable Motzkin proof objects using
integer arithmetic. All 29,403 extracted identities passed. The extracted
stage totals were S1 1,116, S2A 25,732, S2B 2,392, and S3 163.

This differs from the reported total of 30,506 proof objects by 1,103.
The per-stage multiset counts agree, but the proof-object count does not.
Possible explanations include a difference between generator-side subproof
counting and serialized proof-object counting, or an incomplete archive.
This discrepancy remains open and must not be silently erased.

The supplied verifier table reports 53,130 passes and zero failures. The
manifest CSV independently establishes row coverage and category counts, but
does not itself contain verifier logs, individual Motzkin row data, or the
semantic interpretation of every inequality. Therefore the pass/fail table
and Lemma 1 usage are recorded as supplied audit results, not as independently
replayed results from the CSV alone.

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
