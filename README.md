# NVST-Advanced-Extensions: Architectural Innovations & Specialized Domain Engines

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Track: Extensions & Specializations](https://img.shields.io/badge/Track-Extensions%20%26%20Specializations-103A66.svg)](docs/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)

> **Project Architecture vs. Domain Mapping**: This repository houses the **Architectural Extensions** (`SEBlock`, `CoordAtt`, `SymmetryMirrorLoss`, `GELUGuidedBackprop`, corrected `FocalLoss`) alongside **Specialized Domain Engines** (`Age-Decade Z-Scoring`, `Vascular Age Head`, `Bilateral Holographic`, and `6-Axis Hexagonal Allostatic Radar`).

---

## Notebooks Included
1. **`NVST_Apex_Research_Edition.ipynb`**: Age-Decade Z-Scoring, Squeeze-and-Excitation (`SEBlock`), normotensive-gated `symmetry_mirror_loss`, non-leaked visual Vascular Age estimation, and target-logit saliency.
2. **`NVST_Zenith_97_Percent_Accuracy.ipynb`**: Coordinate Attention (`CoordAtt`), clinical hyper-features (`Lipid_Ratio`, `Apo_Ratio`, `TyG_Index`), corrected `FocalLoss`, epoch-stepped `CosineAnnealingWarmRestarts`, and 4-view TTA across Stratified K-Fold CV.
3. **`NVST_Zenith_Bilateral_Holographic.ipynb`**: Normotensive-calibrated 20-D bilateral morphological/texture asymmetry and Mahalanobis anomaly detector.
4. **`NVST_Zenith_Hexagonal_Correlation_Robust.ipynb`**: True 6-axis hexagonal physiological topology (`HexagonalZenithSystem`) and polar radar generator (`hexagonal_radar_*.png`).
5. **`NVST_Sharp_Guided_GradCAM.ipynb`**: GELU-aware Guided Backpropagation (`GELUGuidedBackprop`) fused with repaired 2D Grad-CAM, true topological skeleton node counting, and 2D FFT spectral analysis.

---

## Key Code Rectifications Applied
- **Fixed `CosineAnnealingWarmRestarts` & `FocalLoss` (`NVST-Zenith`)**: Moved `sched.step()` from inner batch loop to epoch level; fixed `FocalLoss` `p_t` calculation to use unsmoothed softmax probabilities; aligned 4-view TTA and removed random fallback labels + leakage.
- **Fixed Singleton Age-Decade `NaN` & Age Leakage (`NVST-Apex Research`)**: Added `.fillna(1.0)` on decade stds, fit decade stats on `train_df` only, excluded chronological `age` from input clinical features, and Z-normalized age regression targets.
- **Implemented Missing 6-Axis Hexagonal Radar (`HexagonalZenithSystem`)**: Added true 6-domain aggregation and polar radar plotting alongside BGR->RGB and Frangi `[0, 1]` normalization fixes.
- **Fixed GELU Guided Backprop & Skeleton Nodes (`NVST-Sharp Pro`)**: Hooked `nn.GELU` (not just `nn.ReLU`) for SwinV2 guided gradients and replaced `np.sum(skel)//255//3` with 3x3 8-connected branch-junction/endpoint counting.

---

## Stage-by-Stage Technical Documentation (`docs/`)

| Stage | PDF Document | Scope |
|---|---|---|
| **Stage 01** | [Stage_01_NVST_Apex_Research_AgeZScore_SE_SymmetryLoss_VascularAge.pdf](docs/Stage_01_NVST_Apex_Research_AgeZScore_SE_SymmetryLoss_VascularAge.pdf) | Singleton decade fix, SE-Blocks, Symmetry Mirror Loss, Vascular Age |
| **Stage 02** | [Stage_02_NVST_Zenith_CoordAtt_HyperFeatures_FocalLoss_and_TTA.pdf](docs/Stage_02_NVST_Zenith_CoordAtt_HyperFeatures_FocalLoss_and_TTA.pdf) | CoordAtt, TyG/Lipid ratios, FocalLoss `p_t` fix, epoch scheduler, 4x TTA |
| **Stage 03** | [Stage_03_Bilateral_Holographic_and_True_6Axis_Hexagonal_Allostasis.pdf](docs/Stage_03_Bilateral_Holographic_and_True_6Axis_Hexagonal_Allostasis.pdf) | Normotensive Mahalanobis math & 6-Axis Polar Radar implementation |
| **Stage 04** | [Stage_04_NVST_Sharp_Guided_GradCAM_Skeleton_and_FFT_Spectral_Analysis.pdf](docs/Stage_04_NVST_Sharp_Guided_GradCAM_Skeleton_and_FFT_Spectral_Analysis.pdf) | GELU Guided Backprop, 3x3 topological branch nodes, 2D FFT |

---

## Installation & License
```bash
pip install -r requirements.txt
```
Licensed under the **MIT License** — see [LICENSE](LICENSE) and [SECURITY.md](SECURITY.md).
