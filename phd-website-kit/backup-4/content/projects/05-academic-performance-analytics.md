# What Explains Student GPA?
*A Three-Stage Statistical Study: Exploration, Inference and Regression*

**R · Quarto · tidyverse (dplyr, ggplot2, readr) · broom · knitr · kableExtra**

> **Main result:** Five factors explain 94.1% of the variation in GPA, and absences alone explain 84.5%. Each additional absence is associated with a GPA about 0.10 points lower.

| Students | Hypothesis Tests | Regression Models | Best Adjusted R² | Residual SE |
|:---:|:---:|:---:|:---:|:---:|
| **2,392** | **4** | **3** | **0.941** | **0.223 GPA points** |

### Study Design

| Component | Approach |
|---|---|
| **Research question** | Which student characteristics are associated with GPA (0–4 scale), and how strongly? |
| **Data** | 2,392 student records · 15 variables · No missing values · Public Kaggle dataset, tagged as synthetic |
| **Stage 1: Exploration** | Distribution of GPA · Normal Q–Q assessment · Normal model compared with observed probabilities |
| **Stage 2: Inference** | One-way ANOVA · Tukey HSD · Pooled t-test · Chi-squared test (α = 0.10) |
| **Stage 3: Regression** | Two simple and one multiple linear regression (α = 0.05) |
| **Assumption checks** | Q–Q, residual, scale–location and leverage plots · Group SD ratios · Expected cell counts |

### Hypothesis Tests

| Question | Test | Result | p-value | Evidence of a Difference or Association |
|---|---|---:|---:|:---:|
| Does mean GPA differ by parental support? | One-way ANOVA | F(4, 2387) = 22.72 | **< 0.001** | **Yes** |
| Does mean GPA differ by ethnicity? | One-way ANOVA | F(3, 2388) = 0.96 | 0.412 | No |
| Does mean GPA differ by gender? | Pooled t-test | t(2390) = 0.65 | 0.514 | No |
| Is parental education associated with grade? | Chi-squared | χ²(16) = 14.88 | 0.533 | No |

### Multiple Regression

| Predictor | Adjusted Change in GPA | 95% CI |
|---|---:|:---:|
| **Each additional absence** | **−0.099** | −0.100 to −0.098 |
| Each additional weekly study hour | +0.029 | 0.028 to 0.031 |
| Tutoring (vs none) | +0.250 | 0.230 to 0.269 |
| Extracurricular activity (vs none) | +0.187 | 0.169 to 0.206 |
| Very high parental support (vs none) | +0.621 | 0.580 to 0.661 |

*Low, moderate and high parental support: +0.160, +0.306 and +0.457. All coefficients p < 0.001.*

| Model | Adjusted R² | Residual SE |
|---|---:|---:|
| Study time only | 0.032 | 0.901 |
| Absences only | 0.845 | 0.360 |
| **All five factors ✓** | **0.941** | **0.223** |

### Key Findings

- **Attendance:** Absences had by far the strongest association with GPA (r = −0.92), compared with r = 0.18 for study time.
- **Parental support:** Mean GPA rose from 1.54 (no support) to 2.19 (very high support), and 8 of 10 Tukey-adjusted pairwise differences were significant.
- **Significance versus size:** Parental support was highly significant but explained only 3.7% of GPA variation on its own (η² = 0.037).
- **Normality:** A Normal model overestimated the share of students with a GPA below 2.5 (74.2% vs 70.5% observed), consistent with the tail departures in the Q–Q plot.
- **Limitation:** The results are associations, not causal effects, and model fit was assessed only on the data used to build the models.

**Full reports:** [1. Exploration](https://mdsoadsolaiman.github.io/Advanced-Analytics/exploratory-analysis/) · [2. Inference](https://mdsoadsolaiman.github.io/Advanced-Analytics/statistical-inference/) · [3. Regression](https://mdsoadsolaiman.github.io/Advanced-Analytics/regression-modelling/)

**[View on GitHub](https://github.com/mdsoadsolaiman/Advanced-Analytics/tree/main/Statistical%20Research%20Analytics/Academic%20Performance%20Analytics)**
