# Butterfly Image Classification
*Comparative Evaluation of Optimiser Configurations for a Compact CNN*

**PyTorch · Torchvision · OpenCV · Pillow · Pandas · NumPy · Matplotlib**

**Performance of the selected model (Adam, LR 0.001)**

| Test Accuracy | Validation Accuracy | Training Accuracy |
|:---:|:---:|:---:|
| **72.2%** (13/18) | **93.8%** (15/16) | **83.5%** (66/79) |

### Technical Implementation

| Component | Implementation |
|---|---|
| **Problem** | 5-class image classification · Atala, gold banded, mourning cloak, sleepy orange, sootywing |
| **Dataset** | 113 labelled images after cleaning (120 before) · 1–38 images per class |
| **Preprocessing** | Removal of unlabelled, black and unreadable images · Resize to 64 × 64 · Scaling to [0, 1] |
| **Augmentation** | Horizontal flip · Rotation (±20°) · Training set only |
| **Architecture** | CNN, trained from scratch · 3 × [3×3 Conv + max pooling] (16, 32, 64 filters) → Dense 128 → 5 |
| **Activation** | ReLU (hidden) · Softmax (output, applied within the loss) |
| **Optimisation** | Cross-entropy · SGD with momentum (0.9) and Adam compared |
| **Training** | Batch size 16 · 5 epochs |
| **Validation** | Random 70/15/15 split · 79 training / 16 validation / 18 test images |

### Optimiser Comparison

| Optimiser | Learning Rate | Train Accuracy | Val. Accuracy | Val. Loss |
|---|---:|---:|---:|---:|
| SGD (momentum 0.9) | 0.01 | 29.1% | 62.5% | 1.076 |
| **Adam ✓** | **0.001** | **83.5%** | **93.8%** | **0.577** |
| Adam | 0.0005 | 70.9% | 68.8% | 0.779 |

*Values after the final epoch.*

### Key Findings

- **Model selection:** Adam with a learning rate of 0.001 achieved the highest validation accuracy (93.8%) and the lowest validation loss (0.577).
- **Learning rate:** Halving Adam's learning rate to 0.0005 gave a final validation accuracy of 68.8%, 25 percentage points lower.
- **Generalisation:** Accuracy fell from 93.8% on validation data to 72.2% on the test set, although each set has fewer than 20 images.
- **Class imbalance:** Three species account for 110 of the 113 images; sootywing has two and gold banded has one, so performance on these two classes cannot be assessed reliably.
- **Limitation:** Results come from one run on a very small dataset and are exploratory; one validation image changes accuracy by 6.3 percentage points.

**[View on GitHub](https://github.com/mdsoadsolaiman/Machine-Learning-and-Deep-Learning-Projects/tree/main/Butterfly-CNN-Classification)**
