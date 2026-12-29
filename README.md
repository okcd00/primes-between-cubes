# Primes between consecutive cubes

[![Paperlane Lean: builds](https://pragyaangaur.dev/paperlane/lean/okcd00/primes-between-cubes.svg)](https://pragyaangaur.dev/paperlane/lean/okcd00/primes-between-cubes.html)

For every positive integer `n`, there is a prime `p` such that `n^3 < p < (n+1)^3`.

**Current verified proof release: [v2](https://github.com/okcd00/primes-between-cubes/releases/tag/v2).** The final Lean theorem has no explicit Riemann hypothesis (RH) premise. It uses a Schoenfeld bound derived from a pinned upstream formal proof of RH. The contribution is the Lean formalization and its reproducible, independently checked proof export; the implication from RH is classical.

## arXiv submission

**Public preprint:** [arXiv:2612.13952v1](https://arxiv.org/abs/2612.13952v1) · [PDF](https://arxiv.org/pdf/2612.13952v1). Announced in Number Theory (`math.NT`) on **10 December 2026**.

*Primes Between Consecutive Cubes in Lean* was first submitted to arXiv (`math.NT`) on **3 December 2026**. The [original submission’s LaTeX source](https://github.com/okcd00/primes-between-cubes/blob/3eebee657468589e96abb92ec3f9c79b0b2f23c5/paper/arxiv/first-submission.tex) is preserved in the [`arxiv-submission-v1` archive](https://github.com/okcd00/primes-between-cubes/releases/tag/arxiv-submission-v1). The manuscript documents the verified **v2 proof**; it is distinct from the conditional **v1 proof**. The arXiv posting is a preprint and does not imply peer review.

## arXiv Endorsement

I am sincerely grateful to **yaosenhan20** for kindly providing the arXiv endorsement that lets me submit this work to Number Theory (`math.NT`). Thank you for helping me take this first step.

## Read and reproduce

Start with the [v2 release instructions](https://github.com/okcd00/primes-between-cubes/releases/tag/v2). The release includes the PDF manuscript, a reproducibility bundle, the complete project source (Lean, finite certificates, isolated specification, scripts, and editable TeX), and SHA-256 checksums. The bundle instructions cover dependency and disk preflight, proof build and export, and independent comparison. Large exports are generated during reproduction; the archives are not an offline mirror of external dependencies.

- [Pinned Lean source and build scripts](https://github.com/okcd00/primes-between-cubes/tree/642830bf082e5e6862e79a1b82ee1cd9e8d256e7/research/cryptids/distributed/schoenfeld-435)
- [Reference Lean build and axiom audit](https://github.com/okcd00/primes-between-cubes/blob/0088d0654c62f0aef2fc59b3290aaad78c77b8a2/V2-RUN-REPORT.md#L51-L64)
- [Independent con-leche comparison](https://github.com/okcd00/primes-between-cubes/blob/0088d0654c62f0aef2fc59b3290aaad78c77b8a2/V2-RUN-REPORT.md#L70-L72)

The reference run passed Lean 4.35.0 compilation. The audit for RH, the Schoenfeld bound, and the two final declarations reported only `propext`, `Classical.choice`, and `Quot.sound`. A separate con-leche check verified the proof export against an independently generated exact specification for `CubePrime.primeBetweenCubes` and `CubePrime.primeStrictlyBetweenConsecutiveCubes`, two forms of the same result.

The analytic argument covers `n ≥ 511`. Lean checks finite Pratt certificates for `1 ≤ n ≤ 512`.

## Proof timeline

**[v1](https://github.com/okcd00/primes-between-cubes/releases/tag/v1)** formalizes the full-range result with RH as an explicit hypothesis. **[v2](https://github.com/okcd00/primes-between-cubes/releases/tag/v2)** proves the same result without an RH hypothesis in the final Lean statements, using Schoenfeld’s bound derived from a pinned upstream formal proof of RH. The original full-library integration (Route A) was an attempt at **v2**, not the v1 release.

```mermaid
flowchart TB
    RH["Nov 20 · Upstream Lean RH proof announced"] --> Start["Nov 22 · Start the consecutive-cubes formalization"]
    Start --> V1["Nov 22 · v1: conditional proof checked and written up"]
    V1 --> V2["Nov 22 · v2 goal: discharge the RH hypothesis"]
    V2 --> A["Nov 22–24 · A: configure Linux and build original RH"]
    A -.-> Open["Dec 3 · A closed without final verification"]
    RH -.-> Short["Nov 25 · Upstream compact RH rewrite"]
    A --> C["Nov 28 · C: compact RH via Schoenfeld"]
    Short --> C
    C --> Pass["Dec 1 · v2: native Lean and independent replay pass"]
    Pass --> Paper["Dec 2 · v2 manuscript and GitHub release"]
    Paper --> Submit["Dec 3 · math.NT endorsement received; submitted"]
    Help["Dec 1–3 · Seek endorsement"] -.-> Submit
    classDef done fill:#e6f4ea,stroke:#267447,color:#162b1d
    classDef pending fill:#fff4df,stroke:#946029,color:#35240e
    class V1,Pass,Submit done
    class Open pending
```

All dates are in 2026. Times are UTC; entries without an exact timestamp are recorded at day or date-range resolution. The diagram shows proof routes, not literal Git branches.

| Date (UTC) | Milestone |
| --- | --- |
| **Nov 20–21** | Levent Alpöge announced a Lean formalization of RH and Dirichlet GRH on Nov 20. The Lean FRO and Mathlib Initiative reported their verification of RH on Nov 21. [Joint statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) |
| **Nov 22, 02:13** | Began formalizing the consecutive-cubes result. The first recorded Lean checkpoint reduced it to Dudek’s explicit short-interval bound and checked 62 finite cases; it did not discharge the bound. [First proof commit](https://github.com/okcd00/primes-between-cubes/commit/e7f6a808f97d6e731862ee72f7a73a6b7baedd96) |
| **Nov 22, by 13:21** | **v1 completed:** the full-range, RH-conditional result passed Lean 4.33.1 and independent con-leche replay. The v1 manuscript and LaTeX package were ready by 13:21, and the [release snapshot](https://github.com/okcd00/primes-between-cubes/commit/b7ed3d96bc22323da81c7c64ebdaa81eca696474) was frozen at 14:19. |
| **Nov 22, afternoon and evening** | Set the **v2** goal: prove the identical statements with no RH premise. Prepared a pinned Lean 4.33.1 runner for the original RH library (**Route A**) and configured a Linux host provisioned with 24 cores, 120 GiB RAM and 512 GB disk. [Runner checkpoint](https://github.com/okcd00/primes-between-cubes/commit/b62a2fb90f3736f56d1d2fc5aeef27e4f47ce1c8) |
| **Nov 23–24** | The original build took more than a day even before final composition. To lower the cost of reproduction, the project explored reusing existing checked exports, limiting export to the needed statements, and building the exact specification in isolation rather than requiring a full upstream rebuild for every replay. [Typed bridge and replay work](https://github.com/okcd00/primes-between-cubes/tree/b349053b2678be0f4fdf9ddb5e13bf63ff8f6c3b/research/cryptids/distributed/typed-rh-bridge) |
| **Nov 25** | Luke Sernau and colleagues published the compact RH/GRH rewrite. On MIT’s like-for-like count of nonblank, noncomment lines, the code fell from 15,531,759 to 76,149 lines (**about 99.5% fewer**). This measures source size, not verification time or RAM. [MIT verification and line counts](https://math.mit.edu/~drew/shortgrh/) |
| **Nov 26–28** | Tested the compact export’s interface separately (**Route B**). The same-version control passed, while the old-version comparison failed at a non-RH declaration; that was not a verdict on the cube bridge. On Nov 28 at 13:46, staged **Route C** under Lean 4.35.0: compile against the compact RH-derived Schoenfeld bound, then independently match the exact cube statements. Route A continued separately. [B receipt](https://github.com/okcd00/primes-between-cubes/blob/bec98ee6cf04869c8fa813895a15ac4ed4aada01/B-SUMMARY.txt) · [C route commit](https://github.com/okcd00/primes-between-cubes/commit/642830bf082e5e6862e79a1b82ee1cd9e8d256e7) |
| **Dec 1, 19:35** | **v2 completed via Route C.** Native Lean compilation and axiom audit passed; con-leche matched both final statements against the isolated specification using the same proof export. It was already **Dec 2, 03:35 in China (UTC+8)**. Route A was still building at this checkpoint; the completed conditional v1 was not affected. [Verification receipt](https://github.com/okcd00/primes-between-cubes/blob/0088d0654c62f0aef2fc59b3290aaad78c77b8a2/V2-RUN-REPORT.md#L94-L109) |
| **Dec 2, 00:17** | First completed **v2 manuscript PDF** delivered to the author. The public [v2 release](https://github.com/okcd00/primes-between-cubes/releases/tag/v2) followed later that day, with the paper, source and reproducibility bundle. |
| **Dec 1–3** | Began seeking help on Dec 1 with the `math.NT` endorsement requirement that blocked arXiv submission. The public README request went up on Dec 3. |
| **Dec 3** | Received the `math.NT` endorsement and submitted *Primes Between Consecutive Cubes in Lean* to arXiv. The submitted manuscript documents the v2 proof; the submission date is not the public posting date. [Endorsement acknowledgment](#arxiv-endorsement) |
| **Dec 3** | The verification handoff records that **Route A was deliberately stopped** after its cube-side checks passed; it did not finish the original RH build, final composition or independent replay. Route C remains the verified v2 route. No change to the theorem or its verification evidence. |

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
