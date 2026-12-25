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

# FrogNet Research 0.2.0 — Perch 2

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25640378.svg)](https://doi.org/10.5281/zenodo.25640378)

A provenance-locked binary `frog_present` specialist head over frozen 1,536-dimensional Google Perch 2 embeddings.

> **Status: public noncommercial research artifact; selected spring field candidate with review threshold `0.90` locked in the bundle; NOT deployed.** The live FrogNet listener is inactive; the only active listener head remains PigNet V4 (`pignet-v4-field-probe`). This is not a species classifier, a calibrated probability model, or evidence of ecological occurrence without human review. The prior `frognet-research-0.1.0-perch2` release remains an immutable historical artifact.

This repository publishes the exact safe JSON/NPZ candidate bundle with threshold 0.90, sanitized training/evaluation summaries, a dataset-level citation ledger, and checksum inventories. It contains no source audio, coordinates, private observation locations, uploader identities, credentials, private paths, or pickled model objects. The exact private training manifest and source joblib remain in private custody.

## Release identity

```text
Public release:           frognet-research-0.2.0-perch2
Internal model lineage:   FrogNet 0.2.0 Candidate A
Runtime slug:             frognet-dev5-field-probe
Bundle ID:                ba30c573e36de63be1989149f6c16b929ada2c17459f1b8485fa0b8afeaabc28
Selected threshold:       0.90
Source joblib SHA-256:    ca53c5369a31f31bf642fc30a9bf1a450ae9157d4df253b0803b12f685a7318e
Bundle weights SHA-256:   3988dfcf1f7db8b8f68a79a35710951b555549f5c6fea15f7304b9e71a2cc4b1
Logical manifest ID:      frognet-0.2.0-candidate-20261225
Prior release:            frognet-research-0.1.0-perch2 (historical)
Deployment status:        NOT deployed; FrogNet inactive
```

The weights are identical to FrogNet 0.2.0 Candidate A; only the bundle metadata threshold was re-sealed from the candidate’s 0.80 development setting to the selected 0.90 operating point. The bundle ID is recomputed from the new `model.json` and `weights.npz` hashes. No pickle or joblib loader is required. The exact row-level private training manifest was not retained for this candidate; the bundle’s `training_manifest_hash` is the logical candidate identifier `frognet-0.2.0-candidate-20261225`, not a JSONL byte hash.

## Inference contract

| Field | Value |
|---|---|
| Input audio to Perch | 5 seconds, 32 kHz, mono, float32 |
| Input to FrogNet | one 1,536-dimensional Perch 2 embedding |
| Output | uncalibrated ranking score for `frog_present` |
| Selected locked threshold | `0.90` |
| Serialization | checked JSON metadata plus NPZ numeric arrays (`allow_pickle=False`) |
| Perch model-tree SHA-256 | `3fb2d54b3e34534f1130052b25737e54bbb5ebfd340ec040d4510772b64c81ff` |

The Perch weights are not included. FrogNet cannot score raw waveforms by itself. The 0.90 threshold is selected from local and open-lane threshold sweeps, not calibrated on a prospective field block.

## Training sources

This release fits **12,794 training windows**: **3,164 positive** and **9,630 negative**. It adds a 705-clip local frog-absent/insect-present negative family, 2,152 other local frog-absent negatives, and 240 global iNaturalist Anura positives (120 species) to the prior open-data base. It also retains all 4,432 frozen-benchmark local rows (1,575 positive, 705 insect-present/absent negatives, 2,152 other frog-absent negatives) in the final fit; local metrics are date-grouped out-of-fold estimates.

| Source lane | Rows fitted | Positive | Negative | Rights lane |
|---|---:|---:|---:|---|
| ESC-50 | 1,434 | 32 | 1,402 | `research_noncommercial` |
| Regional iNaturalist Anura (2026-07-22) | 73 | 73 | 0 | `core_releasable` |
| Global iNaturalist Anura (2026-12-25) | 240 | 240 | 0 | `core_releasable` |
| InsectSet459 | 1,441 | 0 | 1,441 | `core_releasable` |
| Oxfordshire PAM | 1,656 | 0 | 1,656 | `core_releasable` |
| SmartEars poultry | 2,028 | 0 | 2,028 | `core_releasable` |
| Ross-308 broiler | 150 | 0 | 150 | `core_releasable` |
| Laying-hen control | 96 | 0 | 96 | `core_releasable` |
| Private local development base | 1,244 | 1,244 | 0 | `private_local_research` |
| Private local archive frog-positive | 1,575 | 1,575 | 0 | `private_local_research` |
| Private local insect-present / frog-absent | 705 | 0 | 705 | `private_local_research` |
| Private local other frog-absent | 2,152 | 0 | 2,152 | `private_local_research` |
| **Total** | **12,794** | **3,164** | **9,630** | |

Source-family and provenance-group balancing keeps any one source from dominating. Public negative lanes carry source-taxon, site-annotation, or controlled-recording weak-absence authorities, not expert frog-absence truth. No source audio is redistributed.

## Frozen benchmark evidence at threshold 0.90

### Local date-grouped out-of-fold benchmark (4,432 clips; 5 date folds)

| Metric | FrogNet 0.2.0 A @0.90 | Prior dev4 @0.95 |
|---|---:|---:|
| Precision | **0.9824** | 0.9681 |
| Recall | 0.9556 | **0.9829** |
| FPR | **0.95%** | 1.79% |
| FP / FN | 27 / 70 | 51 / 27 |
| Local insect-only FPR (491 clips) | **1.22% (6/491)** | 3.05% (15/491) |
| Local insect + other FPR (214 clips) | **0%** | 0% |
| Local frog + insect recall (718 clips) | **97.4%** | 96.5% |
| Local frog, no-insect recall (857 clips) | 94.0% | **99.8%** |
| Local other frog-absent FPR (2,152 clips) | **0.98%** | 1.67% |

Local OOF average precision / ROC-AUC: **0.9944 / 0.9970**. Threshold 0.80 reference: precision 0.9795 / recall 0.9721 / FPR 1.12%; 0.95 reference: precision 0.9864 / recall 0.9244 / FPR 0.70%. Higher thresholds reduce false positives but materially reduce local and global frog recall.

### Open and held-out challenge lanes at 0.90

| Lane | Result | Prior dev4 @0.95 |
|---|---:|---:|
| Global species-disjoint held-out frog recall (120 clips / 60 species) | **66.7% (80/120)** | 14.2% (17/120) |
| Regional Anura test recall (47 clips) | **87.2% (41/47)** | 80.9% (38/47) |
| Regional Anura validation recall (8 clips) | **100% (8/8)** | 75.0% (6/8) |
| ESC-50 validation frog recall / FPR | 5/5 / 0.37% (1/272) | 2/5 / 0% |
| ESC-50 test frog recall / FPR | 3/3 / 0% | 3/3 / 0% |
| InsectSet459 FPR (validation 419 / test 236) | 1.0% (4/419) / 0.8% (2/236) | 0% / 0% |
| Oxfordshire locked FPR (591) | 0% | 0% |
| SmartEars validation/test FPR (972) | 0% | 0% |
| Ross-308 validation/test FPR (167) | 0% | 0% |
| New open Insecta validation FPR (60 clips / 30 species; held out) | 0% | 0% |
| FSD50K validation/test FPR (212) | 0% | 0% |

These are aggregate benchmark and challenge observations, not prevalence-adjusted field precision, local absence truth, abundance, species identity, or performance at a new recorder or site. At 0.80 the local overall FPR was 1.12% and recall 97.2%; the 0.90 choice trades some recall for stronger negative-lane specificity.

## What this model is

- A binary review-routing head for whether an exact five-second window contains an audible frog call.
- A frozen Perch 2 specialist trained with broad open frog positives, open negative/confusable lanes, and local human-reviewed frog positives plus insect-present and other frog-absent negatives.
- The locked FrogNet 0.2.0 spring candidate; it is **not deployed** and has no field activation telemetry for this release.

## What it is not

- Not a calibrated probability or prevalence-adjusted detector.
- Not evidence of frog presence, absence, abundance, species identity, or ecological occurrence without human review.
- Not validated across seasons, recorders, sites, or spring field conditions; the selected threshold is provisional.
- Not a public release of local audio, coordinates, private manifests, or the source joblib.

## Known limits and caveats

- **Local labels are candidate-enriched:** the local archive rows come from human review/curation and are not a random field sample; local OOF is date-grouped but not a prospective block.
- **No fresh prospective field validation:** 0.90 was selected from frozen local/OOF and open-lane sweeps; do not treat it as a field-calibrated threshold yet.
- **Local frog-without-insect recall is lower than dev4:** 94.0% at 0.90 vs 99.8% for dev4 at 0.95. The trade improves insect-only FPR (1.22% vs 3.05%) and global species recall.
- **Global holdout is small and weak-label:** 60 species, two clips per species, iNaturalist source-taxon labels; held-out species did not contribute training audio.
- **Open InsectSet459 FPR is nonzero:** 1.0% validation / 0.8% test at 0.90; dev4 at 0.95 was 0%. Higher thresholds remain a recall–specificity tradeoff.
- Perch 2 weights are an external dependency and are not redistributed.
- The live listener remains only `pignet-v4-field-probe`; FrogNet is inactive. This release cannot be assumed to be running in the field.

## Load the checked bundle

```python
import numpy as np
from pathlib import Path

w = np.load("bundle/weights.npz", allow_pickle=False)
z = (embedding.astype(np.float64) - w["scaler_mean"]) / w["scaler_scale"]
logit = float(w["coef"][0] @ z + w["intercept"][0])
score = 1.0 / (1.0 + np.exp(-np.clip(logit, -60, 60)))
assert score >= 0.90  # selected threshold; score is uncalibrated
```

The input must be one finite, 1,536-dimensional Perch 2 embedding. Do not feed raw audio or BirdNET logits directly into this head.

## Verify the package

```bash
sha256sum --check SHA256SUMS
cd bundle && sha256sum --check SHA256SUMS
```

Load `bundle/weights.npz` only with `allow_pickle=False`. The root inventory covers every public payload file except itself, including the nested bundle inventory.

## Included files

- `bundle/model.json` — checked model metadata and inference contract (`event_threshold`: 0.90)
- `bundle/weights.npz` — numeric arrays; load with `allow_pickle=False`
- `bundle/SHA256SUMS` — bundle-member checksums
- `release/training-summary.json` — sanitized training counts, source roles, rights lanes, and caveats
- `release/evaluation-summary.json` — local OOF and open-lane evidence at 0.90
- `release/dataset-citations.json` — dataset-level citation and license ledger
- `release/release-manifest.json` — release identity, custody, and previous-release boundary
- `SHA256SUMS` — complete public payload inventory

## Rights and provenance

This release is distributed under **CC BY-NC-SA 4.0** for noncommercial research because ESC-50-derived material contributed to fitting. It is subject to all upstream terms.

| Component | License / boundary |
|---|---|
| This model release | CC BY-NC-SA 4.0 |
| ESC-50-derived material | CC BY-NC 3.0; research/noncommercial lane |
| InsectSet459 | CC BY 4.0; source items CC0–CC BY |
| Oxfordshire PAM | CC BY 4.0 |
| SmartEars | CC BY 4.0 |
| Ross-308 | CC BY 4.0; attribution Aleix Ibars Minguella and Enric Bonay Giner |
| Laying-hen control | CC BY 4.0 |
| iNaturalist media | per-observation CC0 or CC BY only; no blanket dataset license |
| Private local collection | private local research material; location withheld; no audio or exact manifests redistributed |
| Perch 2 weights | not included; see upstream terms |

No source audio is redistributed. No coordinates, private paths, uploader identities, or private observation locations are included.

## Dataset citations

- **ESC-50** — Piczak, K. J. (2015). ESC: Dataset for Environmental Sound Classification. In Proceedings of the 23rd ACM International Conference on Multimedia (pp. 1015–1018). ACM. https://doi.org/10.1145/2733373.2806390 License: CC BY-NC 3.0.
- **iNaturalist regional Anura benchmark snapshot** — iNaturalist contributors (2026). Research-grade Anura observation sound media accessed through the iNaturalist API; regional benchmark snapshot 2026-07-22. Per-sound-object licenses: CC0 or CC BY only. License: Per-observation CC0 or CC BY; no blanket dataset license.
- **iNaturalist global Anura training tranche (2026-12-25)** — iNaturalist contributors (2026). Research-grade Anura observation sound media accessed through the iNaturalist API; global species-balanced tranche snapshot 2026-12-25. Per-sound-object licenses: CC0 or CC BY only; per-record attribution retained in the private acquisition ledger. License: Per-observation CC0 or CC BY; no blanket dataset license.
- **InsectSet459** — Faiß, M., & Stowell, D. (2026). InsectSet459: A large dataset for automatic acoustic identification of insects (Orthoptera and Cicadidae) (Version 1.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18554693 License: CC BY 4.0; source items CC0–CC BY.
- **Oxfordshire Orthoptera Passive Acoustic Monitoring Dataset** — Isupova, O., Browning, E., Kuzin, D., Mills, T., & Reece, S. (2026). Orthoptera Passive Acoustic Monitoring Dataset: Unlabelled and Active-Learning-Labelled UK Field Recordings [Data set]. Zenodo. https://doi.org/10.5281/zenodo.20625750 License: CC BY 4.0.
- **SmartEars poultry respiratory dataset** — Huang, J. (2025). SmartEars: A Practical Framework for Poultry Respiratory Monitoring via Spectrogram-Based Audio Classification and AI-Assisted Labeling (Version 2) [Data set]. Mendeley Data. https://doi.org/10.17632/dy6gtvt4mk.2 License: CC BY 4.0.
- **Ross-308 broiler vocalization dataset** — Ibars Minguella, A., & Bonay Giner, E. (2026). Vocalization Audio Dataset of Ross-308 Broiler Chickens [Data set]. CORA. https://doi.org/10.34810/DATA3437 License: CC BY 4.0. Attribution: Aleix Ibars Minguella and Enric Bonay Giner, as listed in the CORA record.
- **Vocalization Patterns in Laying Hens** — Neethirajan, S. (2023). Vocalization Patterns in Laying Hens - An Analysis of Stress-Induced Audio Responses [Data set]. Zenodo. https://doi.org/10.5281/zenodo.10433023 License: CC BY 4.0.
- **Private local acoustic research collection; location withheld** — The Vortex Project (2026). Private local acoustic research collection; location withheld. Human-reviewed local acoustic curation decisions; audio and exact local manifests are not redistributed. License: Private local research material; no redistribution.
- **Perch 2.0 frozen feature backbone** — van Merriënboer, B., Dumoulin, V., Hamer, J., Harrell, L., Burns, A., & Denton, T. (2025). Perch 2.0: The Bittern Lesson for Bioacoustics. arXiv:2508.04665. https://arxiv.org/abs/2508.04665 License: Not redistributed; see upstream Google Research model terms.

Machine-readable roles, rights lanes, DOIs, and row counts are in `release/dataset-citations.json`.

## Suggested citation

**Concept DOI:** [10.5281/zenodo.25640378](https://doi.org/10.5281/zenodo.25640378)  
**Version DOI:** [10.5281/zenodo.25640379](https://doi.org/10.5281/zenodo.25640379)  
**Zenodo record:** <https://zenodo.org/record/25640379>

The Vortex Project (2026). *FrogNet Research 0.2.0 — Perch 2: frozen Perch 2 frog-presence specialist head, selected spring candidate* [Model]. Hugging Face. https://huggingface.co/TheVortexProject/frognet-research-0.2.0-perch2

## Source

- Model release, runtime code, and tests: https://github.com/vortexpjeff/frognet
- Public model mirror: https://huggingface.co/TheVortexProject/frognet-research-0.2.0-perch2
- Prior historical release: https://huggingface.co/TheVortexProject/frognet-research-0.1.0-perch2
- Training code repository: https://github.com/vortexpjeff/insectnet

The raw field archive, review ledger, sensor configuration, private exact manifests, and deployment configuration are intentionally not published.
