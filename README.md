---
license: cc-by-nc-sa-4.0
pipeline_tag: audio-classification
tags:
  - audio-classification
  - bioacoustics
  - perch
  - frogs
  - amphibians
  - edge-ai
  - research
  - non-commercial
---

# FrogNet Research 0.1.0 — Perch 2

A provenance-locked binary `frog_present` specialist head over frozen 1,536-dimensional Google Perch 2 embeddings.

This repository contains only the FrogNet model family. It shares the frozen Perch 2 feature contract with other field heads and does not use BirdNET logits.

> **Status: public noncommercial research artifact; this exact checked bundle is privately deployed as a review-only field head.** This is not a species classifier, a calibrated probability model, or evidence of ecological occurrence without human review.

This repository is the canonical FrogNet research-family source for the checked model bundle and evidence summaries. The historical `frognet-field-probe-v0.1.0` tag and internal model slug are retained as provenance from the archived combined registry. The package contains no source audio, coordinates, private observation locations, uploader identities, private manifests, credentials, private paths, or arbitrary Python serialization. Public dataset identifiers and regional benchmark names are retained where needed for provenance.

## Release identity

```text
Upstream release: frognet-field-probe-v0.1.0
Model slug:      frognet-dev4-field-probe
Bundle ID:       db54359b42526010a2e7782837d2ff8a5e7d98beeebba9214211a2ee83572fa8
Source commit:   55d42a8c96584e09504b9b61127b0dd9e069cdfc
Source archive:  bc82746ca83b305591073d1aeba8a4598e9860953d9a451d087695ac927d29e1
```

The Hub package exposes the exact checked JSON/NPZ bundle from that release rather than republishing its outer archive. The runtime verifies the bundle-member checksums and recomputes the bundle ID before scoring. No pickle or joblib loader is required. Renaming the Hub repository does not alter the model bytes, bundle ID, threshold, or deployed inference contract.

## Inference contract

| Field | Value |
|---|---|
| Input audio to Perch | 5 seconds, 32 kHz, mono |
| Input to FrogNet | one 1,536-dimensional Perch 2 embedding |
| Output | uncalibrated ranking score for `frog_present` |
| Locked field threshold | `0.95` |
| Serialization | checked JSON metadata plus NPZ numeric arrays |
| Perch model-tree SHA-256 | `3fb2d54b3e34534f1130052b25737e54bbb5ebfd340ec040d4510772b64c81ff` |

The Perch weights are not included. FrogNet cannot score raw waveforms by itself.

## Training sources

The retained dev4 training corpus has 7,505 five-second windows across 5,238 recordings and 1,999 groups. No group or recording crosses the train/validation/test partitions.

| Source lane | Rows | Frog present | Declared negative | Unknown | Recordings | Groups | Rights lane |
|---|---:|---:|---:|---:|---:|---:|---|
| esc50 | 2,000 | 40 | 1,960 | 0 | 2,000 | 1,524 | `research_noncommercial`: 2,000 |
| regional-inat | 128 | 128 | 0 | 0 | 128 | 28 | `core_releasable`: 128 |
| insectset-negatives | 2,096 | 0 | 2,096 | 0 | 2,096 | 334 | `core_releasable`: 2,096 |
| oxfordshire-negatives | 1,656 | 0 | 1,656 | 0 | 552 | 76 | `core_releasable`: 1,656 |
| ross308-negatives | 317 | 0 | 317 | 0 | 26 | 14 | `core_releasable`: 317 |
| local-frog | 1,308 | 1,257 | 0 | 51 | 436 | 23 | `private_diagnostic_only`: 1,308 |

`local-frog` rows are private diagnostic windows screened with Perch; the 51 unknown-label windows are not counted as negatives. Public negative lanes carry source-taxon, site-annotation, or controlled-recording weak-absence authorities, not expert frog-absence truth. Train/validation/test totals are 6,020 / 815 / 670 windows; rights lanes total 4,197 core-releasable, 1,308 private-diagnostic-only, and 2,000 research-noncommercial windows.

The exact private training manifest is not redistributed. Its file-level byte hash is `training_manifest_jsonl_sha256 = b65fc499de40c58b8f85e9274a620a9e8e446ad501a7eaacd024d1e77024c90e`; the logical dataset hash is `9e086599c55dd698f60bb43ac18944ef602b8ebd5decc091e48dea5588bba245`; the source artifact SHA-256 is `7d4b706163addae41008d7685945678082562c213f02e0f3bee289a9fcbd2a39`. The bundle's historical `training_manifest_hash` key contains the logical dataset hash. The dev4 training run recorded a dirty Git worktree at commit `6b4dd53d5bf1d9810f5c824cd333ad7c6c111f40` with three untracked corpus files; exact artifact and manifest hashes survive, but that commit alone does not reconstruct the trainer source state.

## Locked field-probe evidence

At threshold `0.95`:

| Challenge lane | Activations | Boundary |
|---|---:|---|
| Private local frog windows | 1,253 / 1,308 | narrow fixed-recorder and seasonal coverage |
| Permissively licensed regional iNaturalist frog recordings | 106 / 128 | broader taxa and observers, still incomplete |
| Locked insect, chicken, cat, dog, SmartEars, and laying-hen controls | 0 / 3,781 | challenge result, not a general field false-positive rate |

The highest tested confound score was `0.9216794407` on one dog recording, below the locked threshold. Candidate-training grouped test average precision was `0.9645`.

These are challenge-set observations. They do not establish prevalence-adjusted precision, field recall, abundance, species identity, or performance at a new recorder or site.

## Operational relationship

In the private field system, each 15-second recording is divided into three non-overlapping five-second windows. Perch produces one embedding per window. InsectNet, ChickenNet, and FrogNet score the same embedding independently, while BirdNET remains a separate whole-recording evidence lane. Every output is retained as a model assertion for review rather than a confirmed biological observation.

The operational repository, raw field audio, sensor details, and private review records are intentionally not published here.

## Verify the Hub package

```bash
sha256sum --check SHA256SUMS
cd bundle && sha256sum --check SHA256SUMS
```

The root inventory covers every public payload file except itself, including the nested inventory. The nested inventory is the original runtime bundle inventory from the tagged prerelease.

## Included files

- `bundle/model.json` — checked model metadata and inference contract
- `bundle/weights.npz` — numeric arrays; load with `allow_pickle=False`
- `bundle/SHA256SUMS` — original bundle-member checksums
- `release/frognet-field-probe-v0.1.0.manifest.json` — release identity and rights lanes
- `release/field_smoke_report.json` — frozen challenge summaries and embedding hashes
- `release/source-release.json` — upstream tag, commit, and asset identities
- `SHA256SUMS` — complete Hub payload inventory

## Known limits

- Most private local positives came from one late-May chorus at one stationary recorder.
- A strict threshold can miss faint, distant, or mixed frog calls.
- Regional taxa, observers, devices, weather, and seasons remain incompletely represented.
- Existing recordings were not automatically backfilled when the field probe was installed.
- The score is suitable for ranking and review triage, not unattended ecological counts.

## Training source attribution

Ross-308 source attribution: Aleix Ibars Minguella and Enric Bonay Giner, as listed in the CORA record; DOI `10.34810/DATA3437`.

## Rights and provenance

The training matrix used three rights lanes: private diagnostic material, permissively licensed public material, and research/noncommercial material derived from ESC-50. Because noncommercial source material contributed to training, this prerelease is distributed under CC BY-NC-SA 4.0 for noncommercial research and field evaluation, subject to upstream terms.

No upstream audio is redistributed. This release does not represent the full training corpus as permissively licensed. See the release manifest for the retained hashes and exact public/private boundary.

## Source

- Source and tests: [github.com/vortexpjeff/frognet](https://github.com/vortexpjeff/frognet)
- Tagged source: [frognet-field-probe-v0.1.0](https://github.com/vortexpjeff/frognet/tree/frognet-field-probe-v0.1.0)
## Load the checked deployed bundle

```python
from pathlib import Path
from frognet.bundle import load_bundle, score_embedding

bundle = load_bundle(Path('bundle'))
raw_score, review_score = score_embedding(bundle, perch2_embedding)
```

The input is one finite 1,536-dimensional Perch 2 embedding. Do not feed BirdNET logits or waveforms directly into this head.

## Continuous field activation telemetry (aggregate)

Snapshot generated `2026-12-16T04:48:44.870214+00:00`; machine-readable excerpt: `release/continuous-activation-report.json`; cross-model report: https://huggingface.co/datasets/TheVortexProject/bioacoustics-public-benchmark
- **frognet-dev4-field-probe** — field ledger: 969.517 h observed, 12.794 threshold-crossing windows/h (threshold 0.95), 1.389 merged events/h; 1-in-240 random controls: 907 controls/3.7792 h, 64 crossing windows (16.935 /h); decision-form absent candidates: 1.6583 h, 30.754 crossing items/h (archive decision-form items with this head marked absent (certainty confirmed) and this head's evidence attached; non-target/pre-filled absences may not be independently adjudicated; reviewed-candidate convenience sample, NOT random continuous FPR).

Field-ledger activation load is unlabelled operational workload, not a false-positive rate. Random controls are an unbiased 1-in-240 activation sample, not confirmed false positives. Decision-form absent candidates are a candidate-enriched convenience sample; non-target/pre-filled absences may not be independently adjudicated, and this is not continuous-soundscape FPR. Scores are uncalibrated ranking evidence, not probabilities or occurrence claims.
