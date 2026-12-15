# Independent reproduction package — KSR-81R

**Status:** published 2026-12-08 · updated 2026-12-15 · **1 signed external live frozen-engine reproduction attestation verified (`11/11`)** (raw bundle upload pending on Zenodo) + 1 earlier unsigned reported re-run · **0 Class-E independent scientific replications**.

The public evidence record in this repository proves the sealed record is intact.
It does not let an outsider execute the engine. The standalone kit does:

**https://github.com/cainstudio/cain-43-independent-reproduction**

It contains the frozen engine snapshot (SHA-256 pinned), the complete sealed record
(including all 40 raw seed files), a 14-claim machine-readable specification, an
independent evaluator that imports no CAIN scorer, an 11-case adversarial suite, and
a researcher-signed attestation workflow. It runs offline in 6–12 minutes on four
cores at $0, with no API keys or model weights.

## External reproduction & audit records (as of 2026-12-15)

- **2026-12-15 — Darla Brown (Class D, signed live frozen-engine reproduction attestation):** Executed frozen KSR-81R on Android/Termux `aarch64` (Python `3.14.10`, 4 workers, `775.1 s`), verdict `REPRODUCED` (`14/14` primary, `2/2` structural, `0` determinism mismatches over 40 seeds, `6` disclosed secondary null-control deviations, `11/11` tamper checks with disclosed `os.link` -> `shutil.copy2` Termux patch in `evaluator/adversarial_tests.py`; frozen engine unchanged). Ed25519 attestation (`dIj50sldHD+gXRtz8M6NHG3/z/Fo2ZamemELJPeYX7c=`) passes `11/11` in `attestation/verify_attestation.py` and cryptographically matches `Darla_Brown_DIGEST.sha256` ([Zenodo `10.5281/zenodo.25246277`](https://zenodo.org/records/25246277) · [verification record](https://github.com/cainstudio/cain-43-independent-reproduction/tree/main/external_reproductions/2026-12-15-darla-brown)). **Archival gap:** Zenodo `25246277` currently hosts `ATTESTATION.json` and `Darla_Brown_DIGEST.sha256` only; the zip bundle (`sha256 101c43f0…`), raw seed files, `EVALUATION.json`, logs, and `termux_patch.diff` are pending upload to Zenodo.
- **2026-12-11 — Unidentified reviewer (unsigned reported re-run):** Android/Termux terminal log (`40/40` seeds, `14/14` primary, `2/2` structural, `15/15` deterministic arms bit-identical, `6` secondary null-control deviations) archived in [`reported_runs/2026-12-11/`](https://github.com/cainstudio/cain-43-independent-reproduction/tree/main/reported_runs/2026-12-11); unsigned and not counted as verified independent.
- **2026-12-07 — Amanda (`1amanda-ctrl`, Class A/B/C scoped offline review):** Ed25519 attestation over 47 deterministic offline checks (independence unverified; no live engine execution).
- **Scientific scope & correction:** Reproducing frozen KSR-81R reproduces both its sealed `14/14` contrasts and the control defect documented in [`CORRECTION_2026-12-15.md`](CORRECTION_2026-12-15.md) (`KSR-143R`: `+0.0433` at `1.001x` compute with library kept, below the `0.05` bar). Class-E independent scientific replications remain `0`.

## Post-seal drift fix

A clean clone of this repository previously failed its own verifier
(`14/15`, `mismatch:README.md`) because `README.md` was changed after sealing. It has
been restored to the sealed bytes (`sha256 145df60b…`), and the verifier now passes
`15/15`. The IP notice remains in `IP_NOTICE.md` and `LICENSE`.

## Counters (as of 2026-12-15)

```
EXTERNAL REVIEWER ATTESTATIONS ...................... 1  (Amanda, 2026-12-07; scoped offline; independence unverified)
SIGNED EXTERNAL LIVE ENGINE ATTESTATIONS VERIFIED ... 1  (Darla Brown, 2026-12-15; Zenodo 25246277; 11/11 Ed25519; raw bundle upload pending)
UNSIGNED REPORTED LIVE RE-RUNS ...................... 1  (2026-12-11 Termux log; not counted as verified independent)
INDEPENDENT SCIENTIFIC REPLICATIONS (CLASS E) ....... 0
```

An invitation is not a reproduction. A green verifier is not a live run. A failed
reproduction will be published like a successful one.
