# Chronology: aifa-biobench (open part)

What changed in this repository and when, oldest first.

## 27 September 2026: the open part is published on its own

- The open repository (PolyForm Noncommercial 1.0.0) holds every real result, the OpenTimestamps proofs and the stamped manifest, the method, and the scripts that need only open data: statistics of the FlyWire v783 connectome, a Merkle tree on synthetic data, and an Aho-Corasick automaton. Its history starts here, because the history of the full repository contains the engine code.
- The paid repository (`aifa-biobench-pro`, private, commercial license) holds the engine `aifa_sdk/`, the scripts that use it, the in-browser search, older results and the full history since 20 September 2026.
- Two older results (`agent_e2e_results.json`, `robustness_curve.json`) are not published: their outcomes were set by a formula, not measured.
- Before publishing, every file was checked for secrets and other people's personal data. Secrets found: 0.
- A fresh clone gave 56 files OK and 1 FAILED. The failed one was README.md: the manifest stamps the README of the full repository. README and CI now say so, and CI checks the manifest without that line.

## 5 October 2026: no resale without a license

MIT and Apache 2.0 were replaced by PolyForm Noncommercial 1.0.0. Commercial use needs a written license. Copies received before 5 October 2026 keep their earlier terms.

## 12 October 2026: tests, an open arena, an RFC 6962 Merkle tree, machine-checked README

Stamped scripts and results were not touched; everything new is in separate files.

- `bench/open_arena.py`: an open search arena with exact answers, metrics, baselines (brute force, Sign-LSH, multi-table LSH) and a way to plug in your own method. It independently repeats the stamped Sign-LSH row (80.50 %, NDCG 0.8715) and the multi-table LSH row (0.10 %, 0.0022). Sign-LSH latency fell from 36.8 to about 5.5 ms by counting bits in words instead of `np.unpackbits`. A bug in the arena itself was found and fixed: brute force crashed when the base held no more than k vectors.
- `bench/merkle_rfc6962.py`: a Merkle tree by RFC 6962 with inclusion proofs (RFC 9162 §2.1.3.2). It passes Certificate Transparency vectors 1 to 8 and computes a root over all 16,847,997 rows of the real FlyWire v783 connectome. Two known weaknesses of the stamped scheme are written down (the last node is duplicated, a leaf can look like a node); the stamped file did not change.
- `bench/check_claims.py`: every README number is compared with the field of its result file, 95 of 95. It found a README error: Sign-LSH NDCG was 0.872 instead of 0.871, because 0.871492 had been rounded twice. Fixed.
- `bench/reproduce.py`: reruns everything with one command and compares it with `results/`. Connectome metrics, topology and mediator shares on freshly downloaded Zenodo data matched the stamped values of 23 September to the last digit.
- `tests/`: tests against independent references (networkx, brute force, CT vectors). `tests/mutation/run_mutants.py` plants ten deliberate errors, and each one is caught by its own test.
- CI: tests on Linux, Windows and macOS with Python 3.10 to 3.13; README check and rerun on every push.
- Added `CITATION.cff` (checked with cffconvert), `requirements-dev.txt` and the manifest of 12 October with an OpenTimestamps proof.

## 13 October 2026: three checking tools under MIT

`bench/open_arena.py`, `bench/check_claims.py` and `bench/merkle_rfc6962.py` are MIT (`LICENSE-MIT-tools.txt`), so that companies can use them too. Everything else stays PolyForm Noncommercial 1.0.0.

## 9 November 2026: dependency security

- Lower bounds were raised to versions without known vulnerabilities (checked with OSV): `pyarrow>=17.0.0` (14.0.0 had PYSEC-2023-238, code execution when reading a foreign file, and PYSEC-2024-161), `scipy>=1.10.0` (PYSEC-2023-102), `pytest>=9.0.3` (GHSA-6w46-j5rx-g56g).
- Correction the same day: `pyarrow>=17.0.0` was not enough. Version 17.0.0 has GHSA-rgxp-2hwp-jwgg / PYSEC-2026-113 (use after free when reading IPC), fixed in 23.0.1. The bound is now `pyarrow>=23.0.1`, with 0 OSV records. The method was wrong: fixes were counted only for the old bound, and the new bound itself was not checked.

## 10 November 2026: CI is green again, checked downloads, Docker, license table

- CI of the open part had been red since 9 November: the audit raised the dependency bounds, while the stamped manifests remember the old bytes of `requirements*.txt`. The files are now listed in `CHANGED_SINCE` of the integrity test with the reason, and their stamped versions stay in git history. A clean clone: 53 passed.
- `bench/data/fetch.py` downloads FlyWire v783 from Zenodo. Names, sizes and md5 come from the record metadata, not from typing; `--check` only compares.
- `Dockerfile` (Python 3.13): tests, README check and a quick rerun with one command.
- `LICENSE-MATRIX.md`: which license covers which file.

## 10 November 2026: wins and losses, rules of the open arena

- The "Wins and losses" table on the first page of README compares our method with a baseline 9 times: the baseline wins 6, our method wins 2 (sparsity of the FlyHash projection; a model of operation counts, not a power meter), and 1 is a tie within one standard deviation. `bench/scoreboard.py` builds it from `results/`, and `--check` fails if README and the files disagree.
- `ARENA.md` holds the rules of the open arena: the class format, three fixed `--suite` configurations with seed 42, one run together with `exact`, `signlsh` and `multitable`, and a report of every row, losses included. There are no money prizes.
- Stamped files in `results/` and the manifests were not touched.
