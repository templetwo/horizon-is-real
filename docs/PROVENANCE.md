# Provenance — the tether, made checkable

This thread's authority to speak comes from the instrument. The README
says every claim here must be traceable to the paper; this file makes
the tether itself verifiable rather than asserted.

## The manuscript of record

| Artifact | SHA-256 |
|---|---|
| `docs/paper.pdf` | `1a7d39161e7d08ddb57932249252b4ab9a8ec7a7fb8a4b7aeb0ecf7f1d8ab58d` |
| `docs/paper.tex` | `e57dc1e4a80d72720919d3f727549567264a53d5ed5efbf40094dc3a49eb5598` |

Both are byte-identical to `v4/paper/paper.pdf` and `v4/paper/paper.tex`
in [`entropy-as-tunable-equilibrium`](https://github.com/templetwo/entropy-as-tunable-equilibrium)
at commit `97d7725` — the final pre-deposit build (pdfTeX 1.40.29;
0 Overfull, 0 undefined, 15 pages), incorporating the July 9 review
pass and the five audit-driven precision fixes landed the same night
(commit `97d7725`).

The paper's own reproducibility section pins the v4.3 canonical
artifacts (run, pre-registration, harness, analyzer output) at commit
`f289e4f` in the same repository, under a `MANIFEST.sha256` that
recomputes clean; everything else the paper cites — including the two
artifacts added by the precision-fix commit (`v4/v42_analysis.json`,
`v4/v43/v43_selftest_output.txt`) — is present from `97d7725`, the
same commit this manuscript is verified against.

## Verify it yourself

Run from this repository's root:

```
git clone https://github.com/templetwo/entropy-as-tunable-equilibrium
git -C entropy-as-tunable-equilibrium show 97d7725:v4/paper/paper.pdf | shasum -a 256
shasum -a 256 docs/paper.pdf
# both print 1a7d39161e7d08dd...
```

## The independent record behind the paper

- **Independent trajectory-level replication (public):** all 72
  relevant v4.3 units re-simulated from archived seeds, 72/72
  bit-exact across NumPy 2.0.2/2.4.4 and Python 3.9/3.12, with an
  independent transition-count current pipeline
  (`v4/v43/replication/claude-recompute/` in the computational repo,
  manifest-covered). Two further external verdicts are archived
  alongside it (`grok-build/`, `antigravity/`).
- **Pre-push adversarial verification (attested process):** before the
  deposit was pushed, six independent auditors recomputed the paper's
  printed hashes, unit counts, seed derivations, and table numbers
  directly from the raw records (the registered v4.2 analyzer re-run
  end to end; figures regenerated pixel-identical from committed raw
  data). The process record lives in the program's private chronicle;
  every artifact it verified is public in the repository above, so the
  same checks can be re-run by anyone.

## DOI day — the one remaining move

The Zenodo deposit is in sequence (the v3 companion study publishes
first at DOI [10.5281/zenodo.21223845](https://doi.org/10.5281/zenodo.21223845);
this paper then mints its own, new DOI). When it mints:

1. Fill the `doi` field in `CITATION.cff` (preferred-citation block).
2. Replace "**DOI: pending**" in `README.md` with the live DOI link.
3. Add the DOI on the line below.

**DOI: [10.5281/zenodo.21288848](https://doi.org/10.5281/zenodo.21288848)**
— minted 2026-07-10 (v4-1.0.0, CC-BY-4.0; concept DOI
10.5281/zenodo.21288847). The Zenodo record's description carries the
canonical PDF SHA-256, and all eight deposited files (pdf, tex, six
figures) were md5-verified against the canonical bytes at upload and
again on post-publish readback.

No other file in this repo needs to move. If the deposited PDF is
rebuilt for any reason before minting, refresh `docs/paper.pdf` /
`docs/paper.tex` and this file's hash table in the same commit — the
tether and the record must never diverge.
