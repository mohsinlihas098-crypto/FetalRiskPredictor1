# Multimodal AI-Based Fetal Health Risk Predictor

An offline, browser-based prototype that predicts **congenital heart disease (CHD) / fetal health risk** by combining **ultrasound image analysis** and **12 clinical parameters** using feature-level fusion, with explainable AI (XAI) visualizations and a printable one-page report.

> **Disclaimer:** Research and learning use only. Outputs are decision-support signals, **not a medical diagnosis**. Any clinical decision must be made by a qualified clinician.

## What It Does
1. **Ultrasound Preprocessing & Image Analysis (E1):** Resizes the uploaded image (or built-in synthetic demo image) to `224×224`, converts to grayscale, normalizes intensity, and extracts mean intensity, contrast (std), and edge density (Sobel filter).
2. **Clinical Risk Branch (E2):** Evaluates 12 maternal and fetal risk factors using a logistic-regression model with automatic missing-value imputation (mean for numeric fields, mode for binary fields) and flagging.
3. **Feature-Level Fusion (E3):** Concatenates the image and clinical feature contributions into a single fused risk probability and compares E1, E2, and E3 side by side.
4. **Explainability (XAI):**
   - **Image saliency:** Grad-CAM-style edge-magnitude heatmap highlighting high-structure regions.
   - **Clinical contributions:** Exact linear SHAP values showing which factors raise or lower risk.
5. **Printable Report:** Generates a clean, one-page PDF-ready case summary.
6. **Evaluation Pipeline:** Runs E1, E2, and E3 on a 500-patient synthetic dataset to compute ROC-AUC, Sensitivity, Specificity, Precision, F1, Accuracy, and a confusion matrix.

## How to Run
- **No installation required.** Download `FetalRiskPredictor.html` and double-click it to open in any modern web browser (works 100% offline).
- **Or in VS Code:** Open the folder, install the **Live Server** extension, right-click `FetalRiskPredictor.html`, and select **Open with Live Server**.

## Current Scope vs. Planned Next Phase
- **Implemented:** Complete offline UI, image preprocessing, Sobel feature extraction, clinical logistic-regression model, missing-value imputation, feature fusion, exact linear SHAP, printable report, and live synthetic metrics pipeline.
- **Planned Upgrade:** Replacing classical image features and gradient saliency with a trained transfer-learning CNN (ResNet/DenseNet/EfficientNet) and true Grad-CAM, and training on a real paired clinical + ultrasound dataset instead of literature-informed weights and synthetic evaluation data.
