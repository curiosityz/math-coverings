# C(33, 10, 3) <= 65 — Improved Covering Design & Lean 4 Kernel Certificate

This repository provides a new constructive upper bound for the combinatorial covering design **$C(33, 10, 3)$**, reducing the best-known size from **66** blocks to **65** blocks, together with a standalone, zero-dependency **Lean 4** kernel proof.

## Summary

A $(v, k, t)$-covering design is a collection of $k$-element subsets (*blocks*) of $\{1, \dots, v\}$ such that every $t$-element subset of $\{1, \dots, v\}$ is contained in at least one block.

| Parameter | Value |
| :--- | :--- |
| Parameters $(v, k, t)$ | $(33, 10, 3)$ |
| Total $3$-subsets $\binom{33}{3}$ | $5{,}456$ |
| Known lower bound | $57$ |
| Previous best upper bound | $66$ (Jan de Heer & Steve Muir, 13 April 2018; LJCR / CoveringRepository) |
| **New upper bound** | **$65$** ($-1$ block improvement) |
| Date verified | 9 December 2026 |

## Repository Contents

- **`C_33_10_3_m65.txt`** — The explicit 1-indexed covering design: 65 lines, each containing 10 strictly sorted integers in `1..33`.
- **`C_33_10_3_m65.lean`** — Standalone Lean 4 formal certificate (0-indexed `blocksList`, 1-to-1 with `C_33_10_3_m65.txt` via $x \mapsto x - 1$). Verifies all 65 blocks and all 5,456 triple witnesses exhaustively inside the Lean 4 kernel via pure `decide` (no `sorry`, no `native_decide`, no external library dependencies).

## Independent Verification

### 1. Python (takes < 0.1s)

```bash
python3 -c 'import itertools; B=[list(map(int,l.split())) for l in open("C_33_10_3_m65.txt") if l.strip()]; assert len(B)==65 and all(len(b)==10 and b==sorted(set(b)) and 1<=b[0] and b[-1]<=33 for b in B); assert len({t for b in B for t in itertools.combinations(b,3)})==5456; print("VERIFIED: C(33,10,3) <= 65 (5456/5456 triples)")'
```

### 2. Lean 4 Kernel Proof (standalone, no Mathlib required)

```bash
lean C_33_10_3_m65.lean
```

This checks `Cover_C_33_10_3.covering_valid` purely by kernel reduction (`by decide`) across all 5,456 triples `0 <= a < b < c < 33` and prints its exact axiom footprint.

## Method

Found via a cache-resident C Breakout-Tabu weighted local search solver targeting $t = 3$ covering designs (`cover_t3_search.c`), followed by independent exhaustive triple-coverage verification in Python and constructive Lean 4 certificate generation and replay.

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
