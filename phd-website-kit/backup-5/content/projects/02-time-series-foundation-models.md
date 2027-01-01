# Trustworthy Time-Series Foundation Models
*Zero-Shot Forecasting Compared with Statistical and Neural Models in Finance and Energy*

> 🚧 **Work in progress:** the Bitcoin and electricity forecasts are complete. Weather and transport are planned, and the results below are preliminary.

**PyTorch · TensorFlow/Keras · Chronos · TimesFM · Statsmodels · Prophet · Scikit-learn · SciPy · Pandas · NumPy · Matplotlib**

**Test set performance (TimesFM, zero-shot)**

| Forecasting Task | MAE | RMSE | sMAPE | Rank by MAE |
|---|:---:|:---:|:---:|:---:|
| Electricity, day-ahead | **80.7 MW** | **127.0 MW** | **6.45%** | **1st of 13** |
| Electricity, 30 minutes ahead | **16.4 MW** | **26.5 MW** | **1.36%** | **1st of 13** |
| Bitcoin, one day ahead | **1,349.9 USD** | **1,924.2 USD** | **1.82%** | **6th of 10** |

### Technical Implementation

| Component | Implementation |
|---|---|
| **Problem** | Univariate time-series forecasting · When can zero-shot foundation models be trusted over conventional methods? |
| **Dataset** | Bitcoin daily close (5,302 days, 2012–2026) · South Australian electricity demand (230,784 half-hours, 2002–2015) |
| **Preprocessing** | Minute-to-daily aggregation (Bitcoin) · Log returns and Min–Max scaling (Bitcoin neural models) · Standardisation (electricity LSTM) |
| **Foundation models** | Chronos-Bolt-Tiny · TimesFM 2.5 (200M) · No fine-tuning · Context of 128 days (Bitcoin) or 336 half-hours (electricity) |
| **Comparison models** | Naive and seasonal naive · Moving average · Exponential smoothing · ARIMA family · Prophet · LSTM · Transformer (Bitcoin only) |
| **Neural architecture** | LSTM: 32 units (Bitcoin), 64 units → Dense 32 (electricity) · Transformer: 1 encoder block, 4 heads |
| **Optimisation** | Neural models: MSE loss · Adam · LR 0.001 |
| **Training** | Neural models: Batch size 32 (Bitcoin), 256 (electricity) · Maximum 20 epochs |
| **Regularisation** | Early stopping · Dropout 0.1 (Transformer) |
| **Validation** | Chronological splits · Test sets of 1,061 days (Bitcoin) and 46,176 half-hours (electricity) |
| **Statistical testing** | Diebold–Mariano tests on squared error · Holm (Bitcoin) and Benjamini–Hochberg (electricity) correction |

### Model Comparison

| Model | Bitcoin MAE (USD) | Electricity 30-min MAE (MW) | Electricity Day-Ahead MAE (MW) |
|---|---:|---:|---:|
| **TimesFM** | 1,349.9 | **16.4** | **80.7** |
| Chronos-Bolt-Tiny | 1,424.0 | 32.3 | 126.1 |
| SARIMA | – | 17.1 | 122.8 |
| ARIMA | 1,299.9 | 28.9 | 522.0 |
| LSTM | 1,321.4 | 47.0 | 152.9 |
| Naive (last value) | **1,290.4** | 42.3 | 243.8 |
| Daily Seasonal Naive | – | 129.4 | 129.4 |

*Test set results for selected models; lower is better. The full study compares 10 models on Bitcoin and 13 on electricity.*

### Key Findings

- **Day-ahead electricity:** TimesFM reduced MAE by 34.3% relative to SARIMA, the strongest conventional model (80.7 vs 122.8 MW), and its squared error was significantly lower (adjusted p < 0.001).
- **30-minute electricity:** TimesFM had the lowest MAE (16.4 vs 17.1 MW), but SARIMA had the lower RMSE (25.4 vs 26.5 MW; adjusted p < 0.001), so the best model depends on the metric.
- **Bitcoin:** Neither foundation model beat the naive forecast; MAE was 4.6% higher for TimesFM and 10.4% higher for Chronos (adjusted p < 0.001 for squared error).
- **Forecast horizon:** ARIMA fell from 4th to last on electricity when moving from 30-minute to day-ahead forecasts (MAE 28.9 → 522.0 MW).
- **Uncertainty:** Chronos's 80% prediction intervals covered 84.5% (Bitcoin), 91.1% (30-minute) and 67.6% (day-ahead) of outcomes. TimesFM's intervals are being re-checked.
- **Limitation:** Results cover one series and one test period per domain, and overlap with the models' pretraining data cannot be ruled out.

### Project Status

| Stage | Status |
|---|---|
| Bitcoin and electricity forecasts | Complete |
| TimesFM prediction intervals | Under review |
| Weather and transport domains | Planned |
| Final comparison across four domains | Planned |

**[View on GitHub](https://github.com/mdsoadsolaiman/Time-Series-Foundation-Models)**
