# FrogNet lineage

This repository contains only the **FrogNet** model family.

- Representation: frozen Google Perch 2, 1,536 dimensions.
- Audio contract into Perch: five-second, 32 kHz, mono windows.
- Field role: review selection only; model assertions require human review.
- BirdNET relationship: separate classifier and evidence lane; not the feature source.
- Current public release: `frognet-research-0.2.0-perch2` (selected spring candidate; threshold 0.90; **not deployed**; FrogNet listener inactive).
- Previous release: `frognet-research-0.1.0-perch2` (dev4, threshold 0.95) retained in git tag/history as historical provenance.
- Active public bundle: `frognet-dev5-field-probe`, bundle ID `ba30c573e36de63be1989149f6c16b929ada2c17459f1b8485fa0b8afeaabc28`.
