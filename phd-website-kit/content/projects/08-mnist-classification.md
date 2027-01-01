# Handwritten Digit Classification and Clustering
*Comparative Evaluation of Logistic Regression and an RBF Kernel SVM, with K-Means Analysis of Handwriting Styles*

**Scikit-learn · SciPy · Pandas · NumPy · Matplotlib · Seaborn**

**Five-fold cross-validation performance (100 training images)**

| Logistic Regression Macro F1 | RBF SVM Macro F1 |
|:---:|:---:|
| **1.000** (± 0.000) | **0.970** (± 0.025) |

### Technical Implementation

| Component | Implementation |
|---|---|
| **Problem** | Binary classification · Digit 1 vs digit 7 · Unsupervised clustering of digit 7 |
| **Dataset** | MNIST subset · 28 × 28 greyscale images · 100 training images (50 per class) · 1,000 further images (100 ones, 900 sevens) |
| **Preprocessing** | Flattening to 784 features · Scaling to [0, 1] · StandardScaler (classification only) |
| **Visualisation** | PCA projection to 2 components |
| **Classifiers** | Logistic Regression · Support Vector Machine with RBF kernel |
| **Optimisation** | Grid search on macro F1 · 12 Logistic Regression and 16 SVM configurations |
| **Regularisation** | Logistic Regression: L2, C = 0.1 · SVM: C = 10, gamma = 0.001 |
| **Clustering** | K-Means on 900 images of digit 7 · k = 2 to 99 compared · k = 9 selected |
| **Validation** | Stratified 5-fold cross-validation on the training images |

### Model Comparison

| Model | Best Parameters | Mean CV F1 | CV Std. |
|---|---|---:|---:|
| **Logistic Regression (L2) ✓** | **C = 0.1** | **1.000** | **0.000** |
| Logistic Regression (L1) | C = 1 | 0.970 | 0.040 |
| RBF SVM | C = 10, gamma = 0.001 | 0.970 | 0.025 |

*Best configuration of each model; equal scores were also obtained at higher C values.*

### Key Findings

- **Model selection:** L2-regularised Logistic Regression achieved the highest cross-validated macro F1 (1.000), ahead of the RBF SVM (0.970), so a linear boundary was sufficient on this sample.
- **Hyperparameter sensitivity:** With C = 10, raising the SVM's gamma from 0.001 to 1 reduced macro F1 from 0.970 to 0.412.
- **Handwriting styles:** K-Means with k = 9 produced groups of 71 to 146 images, with centres differing in slant, size and stroke shape.
- **Cluster separation:** The silhouette score was highest at k = 2 (0.122) and only 0.073 at k = 9, so the nine styles overlap; k = 9 was chosen for finer detail.
- **Limitation:** Classification results come from cross-validation on only 100 images; the classifiers were not evaluated on the held-out images.

**[View on GitHub](https://github.com/mdsoadsolaiman/Machine-Learning-and-Deep-Learning-Projects/tree/main/MNIST-Classification)**
