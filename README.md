# LeanEval v1 submission source

Problem: `annals_unit_conjecture` (v1, statement revision 1)
Benchmark commit: `38361be884302c7edce1908c4aef8296eb2cb27e`

## Submission identity

- Submitter: **Weiyangzen**
- Harness: **B3ehive 2.2.0**
- Runtime: **Zenpi-dev** (`weiyangzen/zenpi@833c50856bdc464316d7d9a746e8c91c81d77b34`, 2026-10-16)
- Model label: **Deepseek-v4.1 Flash-1017**

## Classification

This is a **replication** of a public accepted solution. It is not a new proof and
not a new counterexample. See `PROVENANCE.md`.

## Contents

```text
annals_unit_conjecture/
├── lakefile.toml
├── lean-toolchain
├── Submission.lean
└── Submission/
    ├── Helpers.lean
    ├── NormalForm.lean
    ├── Presentation.lean
    ├── Reconstruction.lean
    ├── Support.lean
    ├── Transport.lean
    └── UnitCertificate.lean
```

LeanEval reads only `Submission.lean` and `Submission/**/*.lean` from the
matched workspace.

## Local verification

`lake test` passed with comparator and nanoda (macOS used comparator's
`fake-landrun.sh`; the official Linux CI uses real `landrun`).

Log: `receipts/lake-test.log`.

## License

**Apache-2.0 + No Claude Exclusion** (`LicenseRef-Apache-2.0-No-Claude`, see [`LICENSE`](LICENSE)). Excludes Anthropic, Claude, and Claude Code. The proof source is derived from the public `trureturing` submission;
upstream notices are preserved in `PROVENANCE.md`.
