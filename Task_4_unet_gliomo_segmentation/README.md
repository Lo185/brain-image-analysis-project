# Task 4 — Automatic Glioma Segmentation (U-Net, MONAI, PyTorch)

This project implements an automatic glioma segmentation pipeline using the
BraTS dataset and a U-Net architecture (via MONAI) in PyTorch. The model
segments 4 classes: background, edema, growing region (enhancing tumor), and
necrotic core, from T1-weighted MRI scans.

## Contents

- `src/dataloader.py` — PyTorch/MONAI dataloader with augmentations for T1-weighted images and labels
- `src/create_split.py` — generates patient-level train/validation/test splits
- `src/train.py` — training loop with per-epoch validation and early stopping
- `src/splits/` — split definition files (`train.txt`, `validation.txt`, `test.txt`)

## Sub-tasks

### 1. Data Handling and Preprocessing
- [ ] Load T1-weighted images and matching labels
- [ ] Create a PyTorch/MONAI DataLoader
- [ ] Apply suitable augmentations (with matching transformations applied to labels where needed)

### 2. Data Splitting
- [ ] Define an appropriate train/validation/test split
- [ ] Document why separate train/val/test sets matter for good scientific practice
- [ ] Save patient IDs for each split in `src/splits/`

### 3. Model Selection and Training
- [ ] Implement training pipeline using MONAI's U-Net
- [ ] Run validation at the end of each epoch
- [ ] Implement early stopping based on validation performance
- [ ] Justify choice of loss function
- [ ] Save model weights (best-performing checkpoint)

### 4. Testing and Performance Evaluation
- [ ] Choose and justify evaluation metric(s)
- [ ] Explain which model checkpoint is evaluated and why
- [ ] Implement a test pipeline

### 5. Bonus: Extension to New Modalities (5 pts)
- [ ] Extend model to multiple modalities (e.g., T2, T1ce) and justify the choice
- [ ] Retrain with the same split, evaluate with the same test pipeline
- [ ] Discuss performance change vs. single-modality (T1) baseline
- [ ] Add cross-validation (or similar) to reduce dependency on a single data split

## Dataset

BraTS dataset — registration required via [Synapse](https://www.synapse.org/brats)

## Model

[MONAI](https://monai.io/) U-Net implementation — no need to reimplement the
architecture from scratch.

## How to run

(to be added once code is written)

```bash
python src/create_split.py
python src/train.py
```

## Results

(to be added once training/evaluation is complete — include metric scores here)
