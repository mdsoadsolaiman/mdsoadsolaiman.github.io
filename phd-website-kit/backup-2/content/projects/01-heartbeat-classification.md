# ECG Heartbeat Classification
*Comparative Evaluation of Logistic Regression, Random Forest and a 1D CNN*

**TensorFlow/Keras · Scikit-learn · WFDB · SciPy · Pandas · NumPy · Matplotlib**

**Test set performance (Random Forest, macro-averaged over 4 classes)**

| ROC-AUC | Accuracy | Recall | Precision | F1-Score |
|:---:|:---:|:---:|:---:|:---:|
| **0.864** | **89.2%** | **50.0%** | **50.4%** | **0.498** |

### Technical Implementation

| Component | Implementation |
|---|---|
| **Problem** | 4-class classification · Normal (N), supraventricular (S), ventricular (V) and fusion (F) beats |
| **Dataset** | MIT-BIH Arrhythmia Database · 48 ECG recordings · 47 subjects · 101,409 beats |
| **Preprocessing** | 0.5–40 Hz Butterworth filter · 280-sample beat windows · Beat-wise z-score |
| **Features** | 18 rhythm and waveform features (LR, RF) · Filtered, normalised waveform (CNN) |
| **Architecture** | RF: 300 trees, depth 20 · CNN: Conv1D 32 → Conv1D 64 → Dense 64 → 4 |
| **Activation** | CNN: ReLU (hidden) · Softmax (output) |
| **Optimisation** | Class weighting (all models) · CNN: cross-entropy, Adam, LR 0.001 |
| **Training** | CNN: Batch size 256 · Maximum 15 epochs |
| **Regularisation** | LR: L2 (C = 10) · RF: minimum leaf size 5 · CNN: Dropout (0.3), early stopping |
| **Validation** | Patient-independent split by recording · 32 train / 8 validation / 8 test |

### Model Comparison

| Model | Val. Macro F1 | Test Macro F1 | Test Accuracy | Test Macro Recall | Test Macro AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.566 | 0.455 | 69.0% | **61.1%** | 0.806 |
| **Random Forest ✓** | **0.617** | **0.498** | 89.2% | 50.0% | **0.864** |
| 1D CNN | 0.475 | 0.469 | **95.2%** | 45.7% | 0.593 |

### Key Findings

- **Model selection:** Random Forest achieved the highest macro F1 on both validation (0.617) and test (0.498) data.
- **Class imbalance:** The CNN reached 95.2% accuracy but detected no S or F beats (0% recall), so accuracy alone is misleading.
- **Recall trade-off:** Logistic Regression detected 93.1% of S beats, but with only 11.4% precision.
- **Feature importance:** The interval since the previous beat was the most influential Random Forest feature (permutation importance 0.135).
- **Limitation:** No model classified F beats reliably (F1 ≤ 0.003, 26 test beats), and the test set covers only 8 recordings.

**[View on GitHub](https://github.com/mdsoadsolaiman/MIT-BIH-Heartbeat-Classification)**
