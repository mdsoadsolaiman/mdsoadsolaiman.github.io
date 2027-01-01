# Diabetes Prediction with a Neural Network
*Comparative Evaluation of Multilayer Perceptron Architectures*

**PyTorch · Scikit-learn · Pandas · NumPy · Matplotlib**

**Test set performance**

| ROC-AUC | Accuracy | Recall | Precision | F1-Score |
|:---:|:---:|:---:|:---:|:---:|
| **0.843** | **72.6%** | **71.9%** | **61.2%** | **0.661** |

### Technical Implementation

| Component | Implementation |
|---|---|
| **Problem** | Binary classification · Diabetes prediction |
| **Dataset** | 768 records · 8 clinical features · Binary target |
| **Preprocessing** | Invalid zero removal · Mean imputation · Class-wise IQR filtering · StandardScaler |
| **Architecture** | MLP · 8 → 128 → 64 → 1 |
| **Activation** | ReLU (hidden) · Sigmoid (output) |
| **Optimisation** | Weighted BCE · Adam · LR 0.0005 |
| **Training** | Batch size 32 · Maximum 80 epochs |
| **Regularisation** | Dropout (0.3) · Early stopping |
| **Validation** | Stratified 80/20 train–validation split · Independent test set |

### Architecture Comparison

| Hidden Layers | Val. Accuracy | Val. F1 | Val. AUC |
|---|---:|---:|---:|
| 32 → 16 | 77.6% | 0.723 | **0.864** |
| 64 → 32 | 75.9% | 0.696 | **0.864** |
| **128 → 64 ✓** | **78.4%** | **0.731** | 0.861 |

### Key Findings

- **Model complexity:** Increasing network width did not improve discrimination (validation AUC 0.861–0.864).
- **Feature association:** Glucose exhibited the strongest correlation with diabetes status (Pearson r = 0.48).
- **Model selection:** The 128 → 64 architecture achieved the highest validation accuracy and F1-score.

**[View on GitHub](https://github.com/mdsoadsolaiman/Machine-Learning-and-Deep-Learning-Projects/tree/main/Diabetes-MLP-Classification)**
