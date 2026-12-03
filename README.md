# Primes between consecutive cubes

For every positive integer `n`, there is a prime `p` such that `n^3 < p < (n+1)^3`.

**Current verified release: [v2](https://github.com/okcd00/primes-between-cubes/releases/tag/v2).** The final Lean theorem has no explicit Riemann hypothesis (RH) premise. It uses a Schoenfeld bound derived from a pinned upstream formal proof of RH. The contribution is the Lean formalization and its reproducible, independently checked proof export; the implication from RH is classical.

## Call for Help: arXiv Endorsement (math.NT)

Dian Chen is seeking an arXiv endorsement to submit this Lean formalization to Number Theory (`math.NT`). If you are eligible to endorse submissions in `math.NT` and are comfortable endorsing after reviewing the [current arXiv review manuscript (PDF)](https://github.com/okcd00/primes-between-cubes/releases/download/v2/v2.well-formed.pdf), please enter **`9SH89G`** in the [arXiv endorsement form](https://arxiv.org/auth/endorse). Thank you for considering the request.

**Earliest documented v2 milestones (UTC):**

- **1 December 2026, 19:35:** The [reference run receipt](https://github.com/okcd00/primes-between-cubes/blob/0088d0654c62f0aef2fc59b3290aaad78c77b8a2/V2-RUN-REPORT.md#L94-L109) records that Lean compilation and independent con-leche replay had passed, with both formulations matched to the exact specification.
- **2 December 2026, 00:17:** The first completed v2 manuscript PDF was delivered to the author. The [public v2 release](https://github.com/okcd00/primes-between-cubes/releases/tag/v2) followed later that day and contains the release PDF, reproducibility bundle, and full project source.

## Read and reproduce

Start with the [v2 release instructions](https://github.com/okcd00/primes-between-cubes/releases/tag/v2). The release includes the PDF manuscript, a reproducibility bundle, the complete project source (Lean, finite certificates, isolated specification, scripts, and editable TeX), and SHA-256 checksums. The bundle instructions cover dependency and disk preflight, proof build and export, and independent comparison. Large exports are generated during reproduction; the archives are not an offline mirror of external dependencies.

- [Pinned Lean source and build scripts](https://github.com/okcd00/primes-between-cubes/tree/642830bf082e5e6862e79a1b82ee1cd9e8d256e7/research/cryptids/distributed/schoenfeld-435)
- [Reference Lean build and axiom audit](https://github.com/okcd00/primes-between-cubes/blob/0088d0654c62f0aef2fc59b3290aaad78c77b8a2/V2-RUN-REPORT.md#L51-L64)
- [Independent con-leche comparison](https://github.com/okcd00/primes-between-cubes/blob/0088d0654c62f0aef2fc59b3290aaad78c77b8a2/V2-RUN-REPORT.md#L70-L72)

The reference run passed Lean 4.35.0 compilation. The audit for RH, the Schoenfeld bound, and the two final declarations reported only `propext`, `Classical.choice`, and `Quot.sound`. A separate con-leche check verified the proof export against an independently generated exact specification for `CubePrime.primeBetweenCubes` and `CubePrime.primeStrictlyBetweenConsecutiveCubes`, two forms of the same result.

The analytic argument covers `n ≥ 511`. Lean checks finite Pratt certificates for `1 ≤ n ≤ 512`.

## Proof development

| Checkpoint | Verified scope |
| --- | --- |
| [Early Dudek reduction](paper/primes-between-cubes.pdf) | Reduction from an explicit short-interval premise, with 62 Lean-checked finite cases. |
| [v1: conditional proof](https://github.com/okcd00/primes-between-cubes/releases/tag/v1) | Full-range theorem with RH as an explicit premise. Both forms passed Lean and independent con-leche replay; the finite range covers 65,534 checked intervals. |
| [Cryptids route and typed RH bridge](https://github.com/okcd00/primes-between-cubes/tree/b349053b2678be0f4fdf9ddb5e13bf63ff8f6c3b/research/cryptids/distributed/typed-rh-bridge) | The analytic bound and finite certificates were checked with RH as a premise. An isolated statement challenge and a bridge with a temporary RH axiom were exported separately; this checkpoint did not discharge RH. |
| [v2: verified Schoenfeld route](https://github.com/okcd00/primes-between-cubes/releases/tag/v2) | Full-range theorem using formal RH, with no explicit RH premise in the final declarations. Lean compilation, axiom audit, and independent replay passed for this route. |

### Reproduce the early Dudek reduction

The default-branch files below preserve the original checkpoint. Use the [v2 release](https://github.com/okcd00/primes-between-cubes/releases/tag/v2) for the final theorem and replay.

[Early note source](paper/primes-between-cubes.tex) · [Lean reduction](CubeBridge.lean) · [Early verification record](verification/README.md)

With [elan](https://github.com/leanprover/elan) and the pinned toolchain:

```sh
lake exe cache get CubeBridge.lean
lake env lean CubeBridge.lean
python3 verification/check_witnesses.py
```

The expected axiom report for this **implication** is `[propext, Classical.choice, Quot.sound]`. Its short-interval premise remains an explicit argument and does not appear in that report.
