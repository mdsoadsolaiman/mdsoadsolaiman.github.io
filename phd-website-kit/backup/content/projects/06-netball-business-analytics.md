# Building a Professional Netball Club with Data
*A Three-Stage Business Analytics Case Study: Market, Player and Stadium Decisions*

**R · R Markdown · tidyverse · tidymodels · caret · rpart · yardstick · car · vip · kableExtra**

> **Main result:** A proposed French club was predicted to miss a first-season profit with its planned kiosk (41.8% probability). Replacing the kiosk with a bar raised the predicted probability to 54.4%, the best of the three options tested.

| Stage | Business Question | Data | Method | Answer |
|---|---|---|---|---|
| **1. Market** | What drives venue income? | 8 teams · 112 team-match records | Data cleaning · Exploratory analysis | **Winning, not crowd size** |
| **2. Players** | Does a higher salary buy better shooting? | 13,996 player-seasons | Box–Cox · Linear regression | **Strong link for Goal Shooters** |
| **3. Stadium** | Will the club's stadium be profitable? | 25,000 club-seasons | Logistic regression · Classification tree | **Not with a kiosk; more likely with a bar** |

### Stage 1: What Drives Venue Income?

*Australia's professional league, used as a model for a French competition.*

| Relationship (8 teams) | Correlation (r) |
|---|---:|
| **Competition points and income per spectator** | **0.94** |
| Home attendance and venue income | 0.03 |
| Home attendance and competition points | 0.01 |

- **Performance:** The two top teams (46 points each) earned about $100 per spectator, compared with $18 for the bottom team (4 points).
- **Home advantage:** There was little evidence of one, with 28 home wins and 26 away wins (p = 0.89).

### Stage 2: Which Players Are Worth Paying For?

*Salary, crowd and shooting accuracy, with detailed modelling of 1,350 Goal Shooters.*

| Goal Shooter Salary (AUD) | Predicted Shooting Accuracy |
|---:|---:|
| 120,000 (standard budget) | 76.6% |
| 240,000 | 92.1% |

- **Model fit:** Salary explained 99.6% of the variation in Box–Cox-transformed accuracy (R² = 0.996).
- **Position:** Salary rose with average crowd only for Goal Shooters (r = 0.98); for every other position, r was between −0.03 and 0.04.
- **Experience:** Salary was unrelated to years of experience (r = 0.01).

### Stage 3: Will the Stadium Make a Profit?

*Trained on 18,000 records and tested on 7,000 held-out records.*

| ROC-AUC | Accuracy | Sensitivity | Specificity | Precision |
|:---:|:---:|:---:|:---:|:---:|
| **0.753** | **69.0%** | **78.4%** | **55.3%** | **71.9%** |

| Café Option | Probability of Profit (Logistic) | Probability of Profit (Tree) | Both Models Predict |
|---|---:|---:|:---:|
| Vending machine | 31.7% | 35.5% | Loss |
| Kiosk (current plan) | 41.8% | 35.5% | Loss |
| **Bar ✓** | **54.4%** | **55.8%** | **Profit** |

- **Main drivers:** Recent premierships, membership and café type were the most important predictors.
- **Stadium condition:** It had no detectable effect on profitability (p = 0.47), so it was dropped from the final model.

### Recommendations and Limits

- **Recommendation:** Prioritise team performance, focus higher salaries on proven Goal Shooters, and cost the bar option before committing.
- **Limits:** The results are associations, not causal effects. Stage 1 covers only eight teams and includes some synthetic data, Stage 2 has no revenue data, and Stage 3 excludes the cost of converting the café.

**Full reports:** [1. Market](https://mdsoadsolaiman.github.io/Advanced-Analytics/venue-performance/) · [2. Players](https://mdsoadsolaiman.github.io/Advanced-Analytics/player-analysis/) · [3. Stadium](https://mdsoadsolaiman.github.io/Advanced-Analytics/stadium-profitability/)

**[View on GitHub](https://github.com/mdsoadsolaiman/Advanced-Analytics/tree/main/Business%20Analytics)**
