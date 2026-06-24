# NVST-Advanced-Extensions: Specialized Neural Architectures, Robust Baselines, and Visual Attribution Extensions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch 2.0+](https://img.shields.io/badge/pytorch-2.0+-red.svg)](https://pytorch.org/)

This repository serves as a specialized collection of advanced model extensions, high-accuracy target editions, and sub-pixel visual interpretability modules within the **Neuro-Vascular Symbiotic Transformer (NVST)** framework. 

These notebooks represent research-grade optimizations designed to enhance feature extraction stability, visual attention dynamics, and classification margins.

---

## 🔬 Model Architectures & Specialized Innovations

### 1. NVST-Apex (Research Edition)
* **Filename**: `NVST_Apex_Research_Edition.ipynb`
* **Age-Group Z-Scoring**: Enhances input data processing by normalizing clinical metabolic markers against age-decade cohorts rather than global datasets.
* **SE-Attention Vision Blocks**: Implements Squeeze-and-Excitation (SE) blocks in the convolutional pre-stages to adaptively recalibrate channel-wise feature responses.
* **Symmetry Mirror Loss**: Incorporates a regularizer matching left-to-right visual features during training, penalizing non-symmetrical representations in healthy profiles.
* **Vascular Age Estimation**: Extends classification layers to output a continuous estimate of a patient's vascular age.

### 2. NVST-Zenith (97% Target Edition)
* **Filename**: `NVST_Zenith_97_Percent_Accuracy.ipynb`
* **Coordinate Attention (CoordAttention)**: Embeds direction-aware and position-sensitive information into vision channels, allowing the model to locate structural vessel boundary anomalies.
* **Test-Time Augmentation (TTA)**: Employs image flips and multi-scale resizing during the inference loop to construct robust prediction ensembles.
* **Focal Loss**: Replaces cross-entropy to handle highly imbalanced health-vs-pathological datasets.
* **Hyper-Features**: Aggregates output features across intermediate block resolutions of the vision backbone.

### 3. NVST-Zenith (Bilateral Holographic Edition)
* **Filename**: `NVST_Zenith_Bilateral_Holographic.ipynb`
* **Diagonal Regularization**: Resolves the "Singular Matrix" problem in covariance baseline modeling by adding a small regularizing term ($\lambda = 10^{-6}$) to the covariance matrix diagonal.
* **Pseudo-Inverse (pinv) Stability**: Replaces traditional inversion with Moore-Penrose pseudo-inversion for robust Mahalanobis distance calculation.
* **NaN Feature Protection**: Employs mathematical filters to secure inputs against empty or low-contrast TIFF signals.

### 4. NVST-Zenith (Hexagonal Correlation Edition)
* **Filename**: `NVST_Zenith_Hexagonal_Correlation_Robust.ipynb`
* Implements robust multi-dimensional feature alignment utilizing hexagonal spatial grids and advanced covariance estimators.

### 5. NVST-Sharp (Guided Grad-CAM Edition)
* **Filename**: `NVST_Sharp_Guided_GradCAM.ipynb`
* **Guided Backpropagation**: Combines Guided Backpropagation with Grad-CAM overlays to construct high-resolution, sub-pixel feature attributions, mapping local endothelial and calcification epicenters.

---

## 📁 Repository Structure

```
.
├── LICENSE
├── README.md
├── requirements.txt
├── NVST_Apex_Research_Edition.ipynb
├── NVST_Zenith_97_Percent_Accuracy.ipynb
├── NVST_Zenith_Bilateral_Holographic.ipynb
├── NVST_Zenith_Hexagonal_Correlation_Robust.ipynb
└── NVST_Sharp_Guided_GradCAM.ipynb
```

---

## 🛠️ Setup & Requirements

Install all necessary PyTorch and image processing libraries:
```bash
pip install -r requirements.txt
```

### Dataset Structure
The scripts expect a standard database layout:
```
.
├── ClinicalDatabase-CUBS.csv
└── IMAGES/
    ├── clin_0001_L.tiff
    └── ...
```

---

## ⚖️ License
This repository is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
