# Marketing Campaign Response Prediction

**Which customers will respond to a promotion? A model that helps marketing stop emailing people who never reply.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-337AB7) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)

> Synthetic data for a fictional online retailer (BrightCart). No real customer information.

---

## The short version

**The problem.** BrightCart sends promotions to huge customer lists. Most people ignore them, which wastes money and annoys customers.

**What I built.** A model that scores each customer on how likely they are to respond *before* the campaign goes out. I trained and compared three models.

**What I found**

- The best model catches **7 in 10 real responders** (recall 0.70, ROC-AUC 0.785).
- **Behaviour beats demographics.** Email clicks, email opens and how recently someone bought predict response. Age, region and device matter little.
- **The simple model won.** Logistic Regression ranked customers better than Random Forest and XGBoost.

**What I'd recommend**

1. Contact only the top 2-3 deciles of customers by predicted score.
2. Prioritise recently engaged customers. Drop long-inactive ones.
3. Contact people on their preferred channel (it is free and it helps).
4. Don't discount everyone. Save bigger offers for high-value, on-the-fence customers.

---

## Results at a glance

| Model | ROC-AUC | Recall | Precision | Accuracy |
|---|---|---|---|---|
| **Logistic Regression** | **0.785** | **0.70** | 0.36 | 0.73 |
| Random Forest | 0.771 | 0.56 | 0.41 | 0.78 |
| XGBoost | 0.752 | 0.38 | 0.38 | 0.78 |

*Why not pick the most accurate model?* Only 17% of customers respond, so accuracy flatters models that say "no" often. The tree models score higher on accuracy (0.78) but find far fewer responders (56% and 38%, against 70%). ROC-AUC (ranking quality) and recall (responders found) match the business goal better.

On the test set, the model found **76 of 109 real responders**, at the cost of 134 false alarms. That is a good trade when one extra email is cheap and a missed responder is lost revenue.

---

## For technical readers

- **Data:** 2,500 customers, 19 raw features plus 3 engineered ones (`channel_match`, `engagement_score`, `purchases_per_year_tenure`). Target `responded` is imbalanced (17.4% positive).
- **Pipeline:** scikit-learn `Pipeline` + `ColumnTransformer` (imputation, one-hot encoding, scaling), so there is no train/test leakage.
- **Validation:** stratified 75/25 split and 5-fold stratified cross-validation.
- **Imbalance:** `class_weight="balanced"` (LR, RF) and `scale_pos_weight` (XGBoost).
- **Metrics:** ROC-AUC, precision, recall, F1, confusion matrix, feature importance.
- **SQL:** schema and 8 driver-exploration queries.

---

## Explore the project

| What | Where |
|---|---|
| Full analysis notebook | [src/train_models.ipynb](src/train_models.ipynb) |
| Dataset generator | [src/generate_dataset.py](src/generate_dataset.py) |
| SQL exploration | [sql/01_schema_and_eda.sql](sql/01_schema_and_eda.sql) |
| Column definitions | [docs/data_dictionary.md](docs/data_dictionary.md) |
| Deployment plan (batch scoring, API, monitoring) | [docs/deployment_and_recommendations.md](docs/deployment_and_recommendations.md) |
| Results tables | [data/model_results.csv](data/model_results.csv), [data/feature_importance.csv](data/feature_importance.csv) |

## Run it

**No install:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/heryttage/marketing_campaign_prediction/blob/main/src/train_models.ipynb)

**On your machine:**

~~~bash
pip install pandas numpy matplotlib scikit-learn xgboost notebook
python src/generate_dataset.py      # optional: the dataset is already in data/
jupyter notebook src/train_models.ipynb
~~~

---

*Built by Charles Kobina Ofosu. More projects: [Sales Performance Analytics](https://github.com/heryttage/sales_performance_analytics) | [Recruitment Funnel Analytics](https://github.com/heryttage/recruitment_analytics)*
