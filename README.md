# pituitary-tumor-radiomics-ml
2D radiomic pipeline using PyRadiomics, Wavelet filters, LASSO, and Logistic Regression to classify pituitary tumors.
# 2D Radiomic Model for Pituitary Tumor Classification

Replication and extension of a 2D radiomic pipeline to classify pituitary tumor consistency from CE-T1 MRI scans (Figshare dataset, 30 unique patients).

## Methodology Overview
1. **Data Curation:** Reading `.mat` files, filtering class 3 (pituitary tumors), selecting max-area slices, and exporting to NIfTI (`.nii.gz`).
2. **Feature Extraction:** 1 mm isotropic resampling, Z-score intensity normalization (±3σ), Wavelet decomposition (LL, LH, HL, HH), and extraction of 474 shape/texture features with **PyRadiomics**.
3. **Modeling & Validation:** Standardization, variance/ANOVA filtering, **LASSO** regularization, **Logistic Regression**, and 2D/3D **PCA** visualization. Evaluated using ROC curves (LOOCV & Stratified 5-Fold CV) and Bootstrap calibration.

## Files in this Repository
- `*.ipynb`: Complete Google Colab notebook with code, outputs, and plots.
- `Presentation_Radiomics_ML.pdf`: Project slides detailing the methodology and results.
