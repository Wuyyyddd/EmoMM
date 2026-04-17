# EmoMM

EmoMM is a benchmark for multimodal emotion recognition under modality alignment, conflict, and missingness.

## What this repository contains
This repository releases:
- EmoMM annotations
- split files
- metadata for reconstruction
- documentation of the build pipeline

## What this repository does NOT contain
This repository does **not** redistribute:
- raw videos
- raw audio
- raw text transcripts
- source datasets in packaged form

Users must obtain the original source datasets from the official providers and reconstruct EmoMM locally.

## Repository structure
- `annotations/`: labels and bucket assignments
- `splits/`: train/valid/test splits
- `metadata/`: sample-level mapping and reconstruction metadata
- `docs/`: build instructions and dataset description

## Build EmoMM from source datasets
See [`docs/build_pipeline.md`](docs/build_pipeline.md).

## Data schema
See [`docs/emomm_structure.md`](docs/emomm_structure.md).

## License
Annotations and metadata in this repository are released under [your chosen license].
The original source datasets remain subject to their own licenses and terms.

## Citation
See [`CITATION.cff`](CITATION.cff).
