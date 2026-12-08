# Independent reproduction package — KSR-81R

**Status:** published 2026-12-08 · invitation open · no external result yet.

The public evidence record in this repository proves the sealed record is intact.
It does not let an outsider execute the engine. The standalone kit does:

**https://github.com/cainstudio/cain-43-independent-reproduction**

It contains the frozen engine snapshot (SHA-256 pinned), the complete sealed record
(including all 40 raw seed files), a 14-claim machine-readable specification, an
independent evaluator that imports no CAIN scorer, an 11-case adversarial suite, and
a researcher-signed attestation workflow. It runs offline in 6–12 minutes on four
cores at $0, with no API keys or model weights.

## Post-seal drift fix

A clean clone of this repository previously failed its own verifier
(`14/15`, `mismatch:README.md`) because `README.md` was changed after sealing. It has
been restored to the sealed bytes (`sha256 145df60b…`), and the verifier now passes
`15/15`. The IP notice remains in `IP_NOTICE.md` and `LICENSE`.

## Counters

```
EXTERNAL REVIEWER ATTESTATIONS ........ 1  (scoped; independence unverified)
VERIFIED INDEPENDENT OFFLINE/STAT .... 0
INDEPENDENT LIVE ENGINE REPRODUCTIONS . 0
INDEPENDENT SCIENTIFIC REPLICATIONS ... 0
```

An invitation is not a reproduction. A green verifier is not a live run. A failed
reproduction will be published like a successful one.
