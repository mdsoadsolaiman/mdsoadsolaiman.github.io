# Blood Cell Image Classification
*Comparative Evaluation of a Compact Residual Network (MiniResNet), a CNN and an MLP*

**PyTorch · Torchvision · Scikit-learn · OpenCV · Pillow · NumPy · Matplotlib**

**Validation set performance (MiniResNet, macro-averaged over 8 classes)**

| ROC-AUC | Accuracy | Recall | Precision | F1-Score |
|:---:|:---:|:---:|:---:|:---:|
| **0.998** | **96.9%** | **96.9%** | **96.8%** | **0.969** |

### Technical Implementation

| Component | Implementation |
|---|---|
| **Problem** | 8-class image classification · Basophil, eosinophil, erythroblast, immature granulocyte, lymphocyte, monocyte, neutrophil, platelet |
| **Dataset** | 3,200 labelled microscopy images · 400 per class · 1,000 further images without labels |
| **Preprocessing** | Resize to 224 × 224 · Channel-wise normalisation using training-set statistics |
| **Augmentation** | Flips · Rotation (±20°) · Colour jitter · Gaussian noise · Random erasing |
| **Architecture** | MiniResNet, trained from scratch · 7×7 Conv (32) → 4 residual stages (32, 64, 128, 256; 2 blocks each) → Global average pooling → 8 |
| **Activation** | ReLU (hidden) · Softmax (output) |
| **Optimisation** | Class-weighted cross-entropy · AdamW · LR 0.001 with cosine annealing |
| **Training** | Batch size 32 · 60 epochs (baselines: 20) |
| **Regularisation** | Label smoothing (0.1) · Weight decay (0.0001) · Batch normalisation |
| **Validation** | Random 80/20 split · 2,560 training / 640 validation images |

### Model Comparison

| Model | Peak Val. Accuracy |
|---|---:|
| MLP baseline | 43.9% |
| Simple CNN baseline | 88.1% |
| **MiniResNet ✓** | **97.7%** |
| MiniResNet, no class weighting | 97.5% |
| MiniResNet, no label smoothing | 97.3% |
| MiniResNet, Adam without cosine schedule | 96.6% |

### Key Findings

- **Model selection:** MiniResNet achieved the highest peak validation accuracy (97.7%), ahead of the simple CNN (88.1%) and the MLP (43.9%).
- **Ablation study:** Removing class weighting or label smoothing changed peak accuracy by only 0.2–0.3 percentage points (1–2 of 640 images).
- **Class performance:** F1 exceeded 0.95 for seven of the eight classes, with erythroblasts highest (0.995).
- **Hardest class:** Immature granulocytes had the lowest recall (88.1%) and were most often mistaken for monocytes (5 of 84 images).
- **Limitation:** The supplied test images have no labels, so all results come from the validation set, which was also used for model selection.

**[View on GitHub](https://github.com/mdsoadsolaiman/Machine-Learning-and-Deep-Learning-Projects/tree/main/Blood-Cell-Classification)**
