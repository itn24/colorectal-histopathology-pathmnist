# Colorectal Histopathology Tissue Classification — Cross-Center Study (PathMNIST)

Can a model classify tissue type in H&E-stained colorectal histology
patches — and does it still work on patches from a **different clinical
center** than the training data?

Most medical-imaging notebooks split images randomly, so patches from the
same center appear in train and test and accuracy is inflated. Here the
held-out test set (CRC-VAL-HE-7K) comes from a different clinical center
than the training data (NCT-CRC-HE-100K), so the test score measures
generalization across centers — stain, scanner, and preparation
differences included. The validation-to-test gap is the interesting
result, not the headline accuracy.

**Kaggle notebook:** https://www.kaggle.com/code/hamidabedinlou/histopathology-tissue-classification

## Dataset

- **PathMNIST** from MedMNIST v2 (Yang et al., *Scientific Data* 2023),
  built from NCT-CRC-HE-100K (train/validation) and CRC-VAL-HE-7K (test,
  different clinical center), originally by Kather et al.
- **89,996 train / 10,004 validation / 7,180 test** patches at 64×64,
  9 tissue classes: adipose, background, debris, lymphocytes, mucus,
  smooth muscle, normal colon mucosa, cancer-associated stroma,
  colorectal adenocarcinoma epithelium.
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0).
  Official distribution via Zenodo (record 10519652). Not intended for
  clinical use.

## Method

- Augmentation (flips, rotations, zoom) on the training set only — tissue
  patches have no canonical orientation; aggressive color shifts are
  avoided because H&E stain color carries diagnostic signal.
- Class-weighted loss for the imbalanced tissue classes.
- Three models compared: a compact CNN from scratch (95k parameters),
  ImageNet-pretrained EfficientNetB0 with a frozen backbone, and
  EfficientNetB0 fine-tuned (top blocks + head).
- Model selection by **validation macro F1** (same center as training);
  the external-center test set is evaluated **once**, for the selected
  model only.
- Grad-CAM (pre-softmax logit) on correct and incorrect test patches as
  an interpretability sanity check.

## Results

Validation (same center as training):

| Model | Accuracy | Macro F1 | MCC | Macro ROC-AUC |
|---|---|---|---|---|
| CNN from scratch | 0.8618 | 0.8614 | 0.8470 | 0.9946 |
| EfficientNetB0 (frozen) | 0.8760 | 0.8773 | 0.8604 | 0.9896 |
| **EfficientNetB0 (fine-tuned)** | **0.9245** | **0.9252** | **0.9149** | **0.9956** |

External test (CRC-VAL-HE-7K, different clinical center; selected model
only, single evaluation):

| Metric | Validation | Test | Δ |
|---|---|---|---|
| Accuracy | 0.9245 | 0.9021 (95% CI 0.8951–0.9086) | −0.0224 |
| Macro F1 (9 classes) | 0.9252 | 0.8724 (95% CI 0.8636–0.8810) | −0.0528 |
| Balanced accuracy | 0.9257 | 0.8781 | −0.0476 |
| MCC | 0.9149 | 0.8877 | −0.0272 |
| Macro ROC-AUC | 0.9956 | 0.9917 | −0.0039 |
| ECE (calibration) | 0.0066 | 0.0196 | +0.0130 |

703 of 7,180 test patches were misclassified (9.79%). Per-class test F1
was weakest for cancer-associated stroma (0.6226) and smooth muscle
(0.7287) — the classes most sensitive to stain/center shift — and
strongest for background (0.9970), adipose (0.9737), and lymphocytes
(0.9732). Tumor epithelium F1 was 0.8994 and normal mucosa 0.9000.

## Limitations

- **Patch-level, not patient-level.** No patient/slide identifiers are
  available; the cross-center test split mitigates but does not eliminate
  within-center leakage concerns.
- **Center shift is real.** The validation-to-test drop (macro F1 −0.053)
  is reported as-is, not tuned away on the test set.
- **No stain normalization.** Macenko/Vahadane normalization could reduce
  center effects and is a natural next experiment.
- **Resolution.** 64×64 loses fine nuclear detail versus the original
  224×224 patches.
- **Not clinical.** Benchmark data without clinical validation; a methods
  exercise.

## Future work

1. 224×224 input with deeper fine-tuning.
2. Stain normalization and stain-specific augmentation.
3. Test-time augmentation and probability calibration under shift.
4. External validation on an independent histology cohort.

## References

- Yang, J. et al. MedMNIST v2 — A large-scale lightweight benchmark for
  2D and 3D biomedical image classification. *Sci Data* 10, 41 (2023).
  https://doi.org/10.1038/s41597-022-01721-8 — dataset CC BY 4.0.
- Kather, J. N. et al. Predicting survival from colorectal cancer
  histology slides using deep learning. *PLoS Med* 16, e1002730 (2019).
- Selvaraju, R. R. et al. Grad-CAM: Visual explanations from deep
  networks via gradient-based localization. *ICCV* (2017).
