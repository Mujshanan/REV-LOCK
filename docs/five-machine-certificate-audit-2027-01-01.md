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

## Independent semantic audit — reported complete

The following results were supplied for the clean-room semantic auditor
independent_semantic_audit.py, in addition to verify_5m_package.py. They are
recorded as the latest audit result; the auditor source, raw logs, and artifact
hashes should accompany a reproducibility release.

### Stored Motzkin identities and row orientations

All 29,403 stored Motzkin proof objects across the 4,266 MOTZKIN multisets
reportedly passed exact Fraction verification of
\[
\sum_i y_i a_i+\sum_j z_j b_j=(0,0,0,0,0),
\]
with positive integer multipliers on the supported rows, nonempty strict-row
support, maximum support 6, and maximum integer coefficient 1,293.

Every row orientation was reportedly re-derived from its stated premise:
coalition size at most four, resource conservation, state feasibility,
verified two-machine Lemma 1 sorting witnesses, and exact Abel summation along
the branch preorder.

| Row class | Kind | Count across 29,403 proofs | Semantic justification |
|---|---|---:|---|
| Weak \(A\lambda\ge0\) | \`move_single\` | 39,205 | Other coordinate delta is identically zero on Q |
| Weak \(A\lambda\ge0\) | \`move_coupled_weak\` | 9,015 | All Abel coefficients of the other coordinate are nonnegative |
| Weak \(A\lambda\ge0\) | \`lemma1\` | 4,884 | Explicit feasible two-machine sorting move forces \(\lambda_i\ge\lambda_j\); 4,279 distinct proofs |
| Weak \(A\lambda\ge0\) | \`move_equal\` | 4,297 | \(d_0=d_1\) identically on Q |
| Weak \(A\lambda\ge0\) | \`order\` | 2,117 | i strictly precedes j in the branch \`cls_order\` |
| Strict \(B\lambda>0\) | \`triple_opt\` | 28,307 | Strict hypothesis \(G_T^c>0\) for a verified \(u\in\mathrm{Opt}(M)\) |
| Strict \(B\lambda>0\) | \`pos\` | 6,144 | Strict weight positivity \(\lambda_i>0\) |
| Strict \(B\lambda>0\) | \`move_dom_strict\` | 5,612 | Pointwise dominance \(d_{1-c}\ge d_c\), strict somewhere, and positive weights |
| Strict \(B\lambda>0\) | \`move_coupled_strict\` | 1,204 | Other-coordinate Abel coefficients nonnegative and the \(\lambda_{p_4}\) coefficient strictly positive |

The row counts are incidences across proof objects and need not sum to the
number of unique source rows.

### Strict premises

The audit reportedly rejected zero proofs with empty B, nonpositive strict
multipliers, or weak rows incorrectly promoted into B. Strict move premises
(\`move_dom_strict\`, \`move_coupled_strict\`) use \(\lambda_k>0\) for all five
coordinates. Every \`triple_opt\` row in B is reportedly matched verbatim to
\(H(u)-H(x_c)\) along the branch-sorted triple \(Q_{\rm ord}\).

### Branch mapping and manifest bijection

All 53,130 records in \`certificates_5m.jsonl.gz\` reportedly match
\`manifest_5m.csv\` one-to-one on (idx, ms, cert_type). All 4,465 branches
across the 4,266 MOTZKIN multisets reportedly have schema keys matching their
stage labels: S1 (1,116), S2A (3,092), S2B (246), and S3 (11).

### Equality-preorder coverage and OPT[M] exhaustion

For every MOTZKIN multiset, all 5! = 120 weight permutations were reportedly
checked against the transitive closure of verified Lemma 1 sorting moves,
including all 1,084 multisets with payoff-incomparable equality classes
forcing \(\lambda_a=\lambda_b\). Every permutation not strictly refuted by a
verified Lemma 1 move reportedly maps, up to swapping identical states, to a
covered \`cls_order\` branch.

The OPT[M] weak-majorization table was reportedly rebuilt independently for
\(M=0,\ldots,15\), over all \(6^3=216\) triples per M, and checked by Abel
summation. Every S2A, S2B, and S3 branch reportedly covers 100% of required
OPT[M] candidates with at least one strictly positive Abel coefficient.

### Reconciled archive accounting

The 1,103-proof discrepancy is closed. The 30,506 counter was an attempted
proof count: 1,103 partial Stage 2A proofs (including 142 Lemma 1 rows) were
counted before 246 branches proceeded to Stage 2B and serialized the complete
S2B proof list instead. Stored proof objects are 29,403, with 4,884 Lemma 1
rows. Stage proof-object counts are S1 1,116; S2A 25,732; S2B 2,392; S3 163.

#**Standing research rule:** collapse the labels, verify the witness, abstain
on doubt.
