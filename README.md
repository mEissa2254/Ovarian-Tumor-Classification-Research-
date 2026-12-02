[README (2).md](https://github.com/user-attachments/files/35746583/README.2.md)
# Segmentation-Guided Inpainting and Imbalance-Aware Learning for Robust Ovarian Tumor Classification in Ultrasound

Official code for the paper **"Segmentation-Guided Inpainting and Imbalance-Aware Learning for Robust Ovarian Tumor Classification in Ultrasound"**.

**Authors:** Alaa Khaled, Malak Hatem, Malak Eissa, Sara Abozeid, Sahar Selim
**Affiliation:** Center for Informatics Science (CIS), School of Information Technology and Computer Science, Nile University, Giza, Egypt

[Paper](#) · [Dataset (MMOTU)](https://doi.org/10.6084/m9.figshare.25058690) · [Citation](#citation)

<!-- TODO: replace the Paper link with the arXiv / SpringerLink / MICCAI Open Access URL -->

---

## Overview

Ultrasound-based ovarian tumor classification with deep learning is often hurt by two kinds of bias:

1. **Visual bias:** non-biological measurement overlays (calipers, measurement lines, arrows, text) create shortcut correlations that models learn instead of tumor features.
2. **Distributional bias:** severe, long-tailed class imbalance reduces sensitivity to rare but clinically important tumor types.

This project addresses both in one framework:

- **Segmentation-Guided Inpainting (SGI):** a U-Net detects measurement overlays, and a pre-trained LaMa (Large Mask Inpainting) model removes them. Inpainting is restricted to verified artifact regions, so tumor morphology and ultrasound texture are preserved.
- **Imbalance-Aware Learning:** inverse-frequency weighted sampling, Mixup, Random Erasing, and a hybrid loss (label-smoothed cross-entropy + differentiable Soft-F1) to improve minority-class discrimination.

![Pipeline overview](assets/pipeline.png)
<!-- TODO: add Fig. 1 from the paper to assets/pipeline.png -->

## Method in brief

### 1. Segmentation-Guided Fourier Inpainting
- Artifact masks are predicted by **U-Net** (compared against DeepLabV3 with a ResNet-101 backbone; U-Net was selected).
- During dataset preparation, masks are refined with tumor annotations so overlapping pixels are excluded. These annotations are used **offline only** and are not needed at inference.
- The refined masks go to the publicly released **LaMa** model, used **off the shelf without fine-tuning**.

### 2. Imbalance-Aware Representation Learning
- Mini-batches built with inverse-frequency weighted sampling.
- Mixup: `x̃ = λ·x_a + (1 − λ)·x_b`, `λ ~ Beta(0.4, 0.4)`, applied with probability 0.5.
- Random Erasing (Cutout) for robustness to local occlusion.
- Loss: `L = α·L_CE-LS + (1 − α)·L_soft-F1`, with `α = 0.5` and label smoothing `ε = 0.1`.

Two variants are evaluated independently, because they use different backbones:

| Variant | Backbone | Strategy |
|---|---|---|
| Approach I | EfficientNet-B2 | Weighted sampling + Mixup + Random Erasing |
| Approach II | EfficientNet-B0 | Weighted sampling + CE + Soft-F1 loss |

### 3. Final classification
Eight-class ovarian tumor prediction with test-time augmentation (horizontal flips and ±15° rotations) for the imbalance-aware and full-pipeline configurations.

## Dataset

**MMOTU-2D** (Multi-Modality Ovarian Tumor Ultrasound): 2,500 transvaginal ultrasound images across 8 tumor classes with pronounced class imbalance.

- Download: <https://doi.org/10.6084/m9.figshare.25058690>
- Split: patient-wise **70% train / 10% validation / 20% test** (to avoid data leakage)
- Images resized to **224 × 224**

Please obtain the dataset from the original source and follow its license. The dataset is not redistributed in this repository.

Expected layout:

```
data/
└── MMOTU/
    ├── images/
    ├── annotations/
    └── ...
```
<!-- TODO: adjust to match your actual folder structure -->

## Results

### Artifact segmentation (validation, 25 epochs)

| Model | Val mIoU (%) | Val Dice (%) | Val Precision (%) | Val Recall (%) |
|---|---|---|---|---|
| DeepLabV3 | 79.09 | 88.24 | 88.64 | 87.98 |
| **U-Net** | **83.00** | **90.61** | **91.45** | **89.86** |

### Effect of inpainting method (single run, EfficientNet-B2 with class balancing)

| Inpainting | Top-1 (%) | Top-2 (%) | Δ Top-1 |
|---|---|---|---|
| None | 70.15 | 82.73 | – |
| Telea | 72.71 | 86.35 | +2.56 |
| **LaMa (proposed)** | **80.38** | **89.98** | **+10.23** |

> The 80.38% figure is a **single-run** result. For stability, see the five-seed results below.

### Component ablation (mean ± std over 5 seeds: 42, 123, 999, 2025, 3407)

| Configuration | Backbone | Top-1 (%) | Top-2 (%) | Macro-F1 (%) | mAcc (%) |
|---|---|---|---|---|---|
| Baseline (plain CE, no TTA) | B2 | 70.15 ± 1.29 | 82.73 ± 0.52 | – | – |
| Weighted sampling only | B2 | 74.07 ± 1.87 | 87.29 ± 1.44 | 68.62 ± 1.92 | 67.85 ± 1.68 |
| WS + Mixup | B2 | 75.31 ± 1.05 | 86.95 ± 1.29 | 70.24 ± 1.40 | 69.27 ± 1.47 |
| Inpainting only | B2 | 71.43 ± 0.87 | 85.71 ± 1.26 | – | – |
| Rebalancing (Approach I) | B2 | 77.53 ± 0.79 | 88.70 ± 0.39 | – | – |
| Full pipeline (Approach I) | B2 | 75.99 ± 2.21 | 88.40 ± 0.68 | 70.50 ± 2.66 | 69.04 ± 2.73 |
| Rebalancing (Approach II) | B0 | 76.12 ± 0.80 | 89.13 ± 0.62 | – | – |
| Inpainting + Approach II | B0 | 79.40 ± 0.52 | 86.78 ± 0.37 | – | – |

Macro-F1 and mAcc were logged only for Approach I (B2). Approach I (B2) and Approach II (B0) use different backbones and should not be ranked against each other.

### Key takeaways
- Inpainting improves performance under both backbones.
- The components are **not uniformly additive**: with EfficientNet-B2, rebalancing alone (77.53%) outperformed the full pipeline (75.99%), while with EfficientNet-B0, adding inpainting improved over rebalancing alone (79.40% vs. 76.12%). They should be evaluated per backbone.
- Gains were largest for minority classes such as Simple Cyst (+15.78 pp) and Theca Cell Tumor (+12.90 pp).
- High-grade serous cystadenocarcinoma showed no change (40.00%). It has only 15 test images, so this estimate is highly sensitive to individual errors.
- Results are controlled ablations on a fixed setup, not direct comparisons with other MMOTU studies, which use different protocols and splits.

## Installation

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```
<!-- TODO: add requirements.txt (PyTorch, torchvision, timm or efficientnet-pytorch, opencv-python, numpy, scikit-learn, etc.) -->

You will also need the pre-trained **LaMa** weights from the official repository: <https://github.com/advimman/lama> (paper: <https://arxiv.org/abs/2109.07161>).

## Usage

The commands below are a template. Update the script names and arguments to match your code.

```bash
# 1. Train the artifact segmentation model (U-Net)
python train_segmentation.py --data data/MMOTU --model unet --epochs 25

# 2. Generate artifact masks and run LaMa inpainting
python run_inpainting.py --data data/MMOTU --masks outputs/masks --lama-weights path/to/lama

# 3. Train the classifier (Approach I: EfficientNet-B2)
python train_classifier.py --data outputs/cleaned --backbone efficientnet_b2 \
    --approach I --seed 42

# 4. Evaluate (with test-time augmentation)
python evaluate.py --checkpoint outputs/best.pt --tta
```

## Implementation details

| Setting | Value |
|---|---|
| Framework | PyTorch |
| Hardware | Single NVIDIA RTX GPU |
| Batch size | 32 |
| Max epochs / early stopping | 100 / patience 15 |
| Optimizer | AdamW (lr 2e-4, weight decay 1e-5) |
| Scheduler | Cosine annealing |
| Input size | 224 × 224 |
| Seeds | 42, 123, 999, 2025, 3407 |
| Metrics | IoU, DSC (segmentation); Top-1/Top-2 accuracy, mAcc, F1 (classification) |

## Repository structure

```
.
├── assets/                 # figures
├── data/                   # dataset (not included)
├── segmentation/           # U-Net / DeepLabV3 artifact segmentation
├── inpainting/             # mask refinement + LaMa inpainting
├── classification/         # EfficientNet training, losses, sampling, Mixup
├── evaluate.py
├── requirements.txt
└── README.md
```
<!-- TODO: update to match your real repository layout -->

## Limitations

- Evaluated on a single dataset (MMOTU-2D); no external or prospective clinical validation.
- Some classes have very small test sets, so per-class estimates are noisy.
- This is a research prototype and **not a medical device**. It must not be used for clinical diagnosis.

## Citation

If you use this work, please cite:

```bibtex
@inproceedings{khaled2026segmentation,
  title     = {Segmentation-Guided Inpainting and Imbalance-Aware Learning for Robust Ovarian Tumor Classification in Ultrasound},
  author    = {Khaled, Alaa and Hatem, Malak and Eissa, Malak and Abozeid, Sara and Selim, Sahar},
  booktitle = {<venue>},
  year      = {2026}
}
```
<!-- TODO: fill in the venue, year, pages, and DOI from the final published version -->

## Acknowledgments

- [MMOTU dataset](https://doi.org/10.6084/m9.figshare.25058690)
- [LaMa: Resolution-robust Large Mask Inpainting with Fourier Convolutions](https://arxiv.org/abs/2109.07161)
- Center for Informatics Science (CIS), Nile University

## Contact

Corresponding author: Sahar Selim (sselim@nu.edu.eg)
First author: Alaa Khaled (alaa.khaled2277@nu.edu.eg)
