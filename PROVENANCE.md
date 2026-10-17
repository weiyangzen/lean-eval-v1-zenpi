# Provenance — annals_unit_conjecture

## Classification

**Replication.** The Lean proof is reused from a public accepted LeanEval
submission. No new mathematical content is claimed.

## Original accepted solution

| Field | Value |
|---|---|
| Credit | `trureturing` |
| Submitter | `AlyciaBHZ` |
| Repository | `the-omega-institute/trureturing-lean-eval` |
| Commit | `92adfe225bb26dfed06f5ba77d9abbb7f680733f` |
| Accepted | 2026-10-03T18:23:11Z |
| Problem | `annals_unit_conjecture`, statement revision 1 |
| Original production | trureturing formalization campaign; Codex CLI implementation; independent review; attributed formalization of Giles Gardam's known counterexample |
| License | Apache-2.0 |

The original submission states explicitly that it is an attributed formalization
of Gardam's known counterexample, not a claim of a new counterexample. It builds
on Gardam, arXiv:2102.11818v2, sections 3.1–3.2, and pinned Mathlib APIs.

## What this package adds

- Independent workspace generation from benchmark commit
  `38361be884302c7edce1908c4aef8296eb2cb27e`.
- Local comparator + nanoda verification and a receipt.
- Packaging and metadata for a v1 submission.

## What this package does not claim

- No new theorem, no new counterexample, no new formalization.
- No official leaderboard acceptance. The official CI runs comparator and
  nanoda independently; the result is pending until recorded.
- The local macOS run used comparator's `fake-landrun.sh` because macOS has no
  Landlock. The official Linux run uses real `landrun`.

## Files reused

`Submission.lean` and all files under `Submission/` are byte-identical to the
original commit `92adfe225bb26dfed06f5ba77d9abbb7f680733f`.

## License and notices

Apache-2.0. The original repository's license is preserved in `LICENSE`.
