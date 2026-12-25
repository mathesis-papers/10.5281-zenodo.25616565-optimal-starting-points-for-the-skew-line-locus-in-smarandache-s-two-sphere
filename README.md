# Optimal starting points for the skew-line locus in Smarandache's two-sphere problem

**Authors:** Haobo Ma, Wenlin Zhang

For the skew case of Smarandache's Open Problem 9.2 (arXiv:1003.2153v4, PDF p. 11), a test for tangency and coplanarity gives the locus as a sphere minus its two axial poles. The sphere contains the common circle, and its center divides the segment of centers in the prescribed positive ratio. For attainable targets outside the common section, we characterize every pair of starting points that suffices. In dimension d ≥ 3 the minimum number of fixed starts is two, three or d. We also determine the minimum when the same starts must work for every positive ratio.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25616566](https://doi.org/10.5281/zenodo.25616566)
- Concept DOI: [https://doi.org/10.5281/zenodo.25616565](https://doi.org/10.5281/zenodo.25616565)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [smarandache-skew-sphere-locus](https://mathesis-omega-research.apps.chrono-ai.fun/papers/smarandache-skew-sphere-locus?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Optimal starting points for the skew-line locus in Smarandache's two-sphere problem. Mathesis, version 1. https://doi.org/10.5281/zenodo.25616566

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a1b79e5945107b9deb85cd87ba2923225970d75b/D5/S3/Geometry/Metric/SmarandacheSkewSphereLocus.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/a1b79e5945107b9deb85cd87ba2923225970d75b/D5/S3/Geometry/Metric/SmarandacheSkewSphereLocus.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
