# RetinaSAGE

![Illustration of a retinal video, sparse frame selection, and a classification readout](docs/assets/readme-banner.svg)

RetinaSAGE is a research implementation for static-anchored, quality-guided classification of retinal videos. The main pipeline pairs a fixed anchor (B1) with a quality-selected multiple-instance learning branch (MIL-4) and fits the final probability calibration on training-fold predictions. The banner is an original schematic.

This repository is an authorized source snapshot of the [original RetinaSAGE repository at `5bb88e8`](https://github.com/taotao9029/RetinaSAGE/tree/5bb88e8e8307fdf42f1a91aac69c618258ae8fb7). It contains implementation files and portable configuration templates. The archived runs additionally require the study configuration, approved data, split and feature manifests, and the corresponding cached features and MIL-4 fold predictions. [Source and release scope](NOTICE.md)

## Data and weights

| Resource | Role | Access |
| --- | --- | --- |
| Study OCTA AVI recordings | Animal-level MCAO vs control experiments | Obtain the approved recordings, labels and fold manifest through the study team. |
| Retinal Video Dataset (RVD) | Spontaneous venous pulsation in fundus video | [Khan et al., official dataset](https://zenodo.org/records/8287928) · CC BY-NC-ND 4.0 |
| Eye Retinal Detachment UltraSound (ERDES) | Retinal detachment in ocular ultrasound video | [Ozkut et al., official dataset](https://zenodo.org/records/18644370) · [project page and license](https://osupcvlab.github.io/ERDES/index.html) |
| DINOv3 ViT-S/16 | Frozen visual feature extractor | [Official checkpoint and access terms](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m) |

Use the dataset providers' released labels and split definitions. For the ERDES Normal-versus-RD protocol, use the Normal and RD subsets and exclude posterior vitreous detachment (PVD). RVD and ERDES are distinct target tasks. Subject or site isolation and matched model comparisons need to be established for each benchmark separately.

## Reproduce the core workflow

The commands below show the current interfaces. Example paths refer to user-supplied files. Obtain the exact archived inputs from the study team when reproducing a reported run. A clean clone alone is sufficient for syntax checks and CLI inspection. Public benchmark-specific runners are not packaged in this snapshot.

### 1. Set up the environment

```bash
git clone https://github.com/shumao469/RetinaSAGE.git
cd RetinaSAGE
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1`. For GPU extraction, select a PyTorch build compatible with the NVIDIA driver, then install the remaining requirements. Record the Python, PyTorch, CUDA and checkpoint versions for a run intended for comparison.

### 2. Configure authorized inputs

Copy `config_v1.yaml` to `config.local.yaml`. Set `data.video_roots` and `data.label_xlsx` to your video collection and label workbook. Choose run-specific locations for `data.manifest_path`, `data.cache_dir` and `data.output_dir`. Set `backbone.model_name` to the local DINOv3 model directory obtained from the provider.

Supply the original animal-level split manifest for an exact rerun. The training entry point reads `animal_id`, `outer_fold` and `role` from that manifest. Check that each animal is held out once, that every input has a single label, and that recordings from the same animal or source family stay grouped. Use the approved sampling rate, preprocessing settings and fold counts. This repository's example YAML is a starting configuration.

### 3. Extract visual features

```bash
python extract_features_v1.py --config config.local.yaml --device cuda --batch-size 8
```

The extractor saves `feature_extraction_manifest.csv` under `data.output_dir`. Retain this manifest with the cache and the input video manifest. Set `--device cpu` if needed. A `--video-root` override is for a single-label directory because it requires `--all-label`.

### 4. Train the anchor baseline

```bash
python train_b1.py \
  --config config.local.yaml \
  --feature-manifest local_runs/feature_extraction_manifest.csv \
  --split-manifest data/split_manifest.csv \
  --device cpu
```

Replace `local_runs` with your configured `data.output_dir` if it differs. This stage uses cached features and writes the B1 outputs under the configured output directory. Keep each fold's `inner_oof.csv` and `test_predictions.csv`. They serve different roles during calibration and evaluation.

### 5. Calibrate and compare

```bash
python train_b1_mil4_final_calibration.py \
  --b1-root local_runs/b1 \
  --output local_runs/b1_final_calibration_matched \
  --b1-only

python train_b1_mil4_final_calibration.py \
  --b1-root local_runs/b1 \
  --mil-root local_runs/quality_mil/mil_4 \
  --output local_runs/b1_mil4_final_calibration
```

The fusion command consumes the MIL-4 branch's fold-specific `inner_oof.csv` and `test_predictions.csv` from a matching run. Check animal IDs, labels and fold assignments before pairing. `--b1-only` applies the matching final-calibration protocol to B1. The script writes `all_outer_test_predictions.csv` and metrics to the requested output directory.

### 6. Verify the comparison

Record source video hashes, selected native frame indices, cache and manifest hashes, and one held-out score per animal. Report pooled and fold-mean estimates with their aggregation and score view. Pair model comparisons on the same evaluation units and distinguish candidate reads, encoded frames and elapsed decode-to-prediction time.

## Repository map

| File | Purpose |
| --- | --- |
| `extract_features_v1.py` | Frozen DINOv3 feature extraction |
| `train_b1.py` and `train_b12345.py` | Anchor and related baseline training |
| `train_b1_mil4_final_calibration.py` | Final calibration and constrained fusion from fold predictions |
| `config_v1.yaml` | Example runtime configuration |
| `train_p1_xr.py`, `train_p2_xr.py`, `train_p3_xr.py` | Archived auxiliary graph and forecasting branches |

## Attribution and usage

The original implementation is credited to Taotao9029 and contributors. Code redistribution and the independent licenses for datasets, weights and dependencies are described in [NOTICE.md](NOTICE.md). Use the original dataset citations when reporting RVD or ERDES experiments.
