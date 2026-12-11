# C(33, 10, 3) <= 65 — Improved Covering Design & Lean 4 Kernel Certificate

[![DOI](https://zenodo.org/badge/github/1490537949.svg)](https://doi.org/10.5281/zenodo.25034781) <br>
<br> **Author:** Zachary R. Bennett ([ORCID: 0009-0001-2882-5667](https://orcid.org/0009-0001-2882-5667))
<br> <br>
This repository provides a constructive upper bound of 65 blocks for the combinatorial covering design $C(33, 10, 3)$, together with an independent exhaustive Python check and a standalone Lean 4 kernel certificate.

## Summary

A $(v, k, t)$-covering design is a collection of $k$-element subsets (blocks) of $\{1, \dots, v\}$ such that every $t$-element subset of $\{1, \dots, v\}$ is contained in at least one block.

| Parameter | Value |
| :--- | :--- |
| Parameters $(v, k, t)$ | $(33, 10, 3)$ |
| Total 3-subsets $\binom{33}{3}$ | 5,456 |
| Known lower bound | 57 |
| Previous best upper bound | 66 (Jan de Heer & Steve Muir, 13 April 2018; LJCR / CoveringRepository) |
| **New upper bound** | **65** (-1 block improvement) |
| Date verified | 9 December 2026 |

## Repository Contents

- **`C_33_10_3_m65.txt`** — the explicit 1-indexed covering design: 65 lines, each containing 10 strictly sorted integers in `1..33`.
- **`Cover_C_33_10_3.lean`** — standalone Lean 4 formal certificate. It contains the 0-indexed `blocksList`, which corresponds 1-to-1 with the text file by $x \mapsto x - 1$.

## Independent Verification

### Python

Run from the repository root:

```bash
python3 - <<'PY'
import itertools

blocks = [
    list(map(int, line.split()))
    for line in open("C_33_10_3_m65.txt", encoding="utf-8")
    if line.strip()
]

assert len(blocks) == 65
assert all(
    len(block) == 10
    and block == sorted(set(block))
    and 1 <= block[0]
    and block[-1] <= 33
    for block in blocks
)

block_sets = [set(block) for block in blocks]
covered = sum(
    any(set(triple).issubset(block) for block in block_sets)
    for triple in itertools.combinations(range(1, 34), 3)
)
assert covered == 5456, covered
print("verified: 65 blocks cover all 5456 triples")
PY
```

This check takes less than 0.1 seconds on a typical machine.

### Lean 4 Kernel Proof

With Lean 4 installed, run from the repository root:

```bash
lean Cover_C_33_10_3.lean
```

The file checks block validity and triple coverage using `by decide` and is intended as a standalone, no-Mathlib Lean 4 kernel certificate. It prints the exact axiom footprint through:

```lean
#print axioms Cover_C_33_10_3.covering_valid
```

## Method

The design was found with a cache-resident C Breakout-Tabu weighted local-search solver targeting $t = 3$ covering designs, followed by independent exhaustive verification.

## License

Released into the public domain under **CC0 1.0** (free for open mathematical tables, benchmarks, and citation).

## Citation

```bibtex
@misc{covering_c_33_10_3_m65_2026,
  author       = {Zachary Bennett},
  title        = {C(33, 10, 3) <= 65: Improved Covering Design and Standalone Lean 4 Kernel Certificate},
  year         = {2026},
  month        = dec,
  howpublished = {GitHub / Zenodo},
  note         = {ORCID: 0009-0001-2882-5667}
}
```
