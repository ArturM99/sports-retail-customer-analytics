# Sports Retail Customer Analytics

**English** | [Русский](README.ru.md)

**End-to-end customer analytics, machine learning, and marketing campaign evaluation**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Project overview

Final course project, accepted after instructor review (December 2026).

This project explores the customer base of a sports retail business to support personalized marketing, customer retention, and data-driven campaign decisions. It combines data preparation, binary classification, RFM customer segmentation, statistical analysis of marketing campaigns, and purchase propensity modeling.

The analysis covers **104,437 customers**, **780,113 purchase records**, and **59 days** of observations after data preparation. A purchase record represents a product entry, not necessarily a separate order.

## Key results

| Area | Result |
|---|---|
| Data preparation | 104,437 customers retained; 780,113 purchase records cleaned |
| Gender classification | 15,651 missing values estimated; test F1-score of **0.8350** |
| Customer segmentation | Four RFM segments; the most valuable segment accounts for **59%** of recorded spending |
| Marketing evaluation | Two campaigns assessed using difference-in-differences (DiD) and Welch's t-tests |
| Purchase propensity | Test Average Precision of **0.1003** vs. a baseline of approximately 0.0078 |
| Audience selection | **919** customers selected from 9,182 eligible customers for a targeted campaign |

## Analytical workflow

### 1. Data preparation

- Loaded customer profiles, personal coefficients, and transaction records from SQLite and CSV files.
- Checked data integrity, unique identifiers, missing values, duplicates, and anomalous prices.
- Normalized product names and colors, filtered the target country, and created customer- and purchase-level datasets in Parquet format.

### 2. Gender classification

Compared Logistic Regression, Decision Tree, and Random Forest against a DummyClassifier baseline using five-fold stratified cross-validation. A personal coefficient with a suspicious relationship to the target was excluded to reduce the risk of data leakage.

The optimized Random Forest achieved the following results on the held-out test set:

| Accuracy | Precision | Recall | F1-score |
|---:|---:|---:|---:|
| 0.8000 | 0.7923 | 0.8825 | **0.8350** |

Predicted gender values were flagged separately from observed values and should not be treated as verified demographic information.

### 3. Customer segmentation

Applied K-Means clustering to RFM features: days since the last purchase, number of purchase records, and total customer spending. Log transformations and standardization were used before clustering. Four clusters were selected for business interpretability (Silhouette Score: 0.3146).

| Segment | Customers | Share of spending |
|---|---:|---:|
| Previously active | 22,532 | 20.04% |
| Most valuable | 25,670 | **59.00%** |
| Low activity | 16,995 | 2.86% |
| Active, lower spending | 39,240 | 18.09% |

### 4. Marketing campaign evaluation

Analyzed personalized discounts and a city-level advertising campaign using changes in average daily customer spending and purchase-record counts relative to comparison groups.

| Campaign / scenario | Estimated spending DiD per customer per day | 95% confidence interval |
|---|---:|---:|
| Personalized discounts — main window | +553.05 | [402.06, 704.03] |
| Personalized discounts — alternative window | -102.34 | [-242.59, 37.92] |
| Personalized discounts — alternative window excluding dt 16 | +567.61 | [429.12, 706.10] |
| City-level promotion — first event | +158.42 | [88.91, 227.93] |
| City-level promotion — second event | +148.03 | [93.81, 202.26] |

Amounts are expressed in the original monetary units. On dt 16, all 4,960 customers in the comparison group purchased an item. The share of discounted records was 31.68%, with no evidence of a mass purchase of a single product. Excluding dt 16 from the alternative window changes spending DiD from −102.34 to +567.61; all three scenarios are retained. The four-day pre-campaign comparison shows different group trends, so the observed increase cannot be attributed to the campaign with certainty. Both city-level windows show positive estimates, but customer-level confidence intervals do not account for city-level dependence.

### 5. Purchase propensity modeling

Developed a Logistic Regression model to rank customers by their propensity to purchase men's Demix trousers within the next 14 days, using 19 features derived from customer profiles and a 28-day purchase history. The positive class represented only 0.78% of the initial modeling sample.

| Metric | Held-out test | Later-period evaluation |
|---|---:|---:|
| Baseline Average Precision | 0.0078 | 0.0070 |
| Average Precision | **0.1003** | **0.0811** |
| ROC-AUC | 0.7405 | 0.7575 |

On the held-out test set, selecting the top 10% of the ranked customers identified **42.48%** of actual buyers, with a precision of **3.30%** and a lift of **4.25** relative to random selection.

A calibration curve on the test set shows that model scores overestimate purchase probabilities. Scores are used for ranking. Six audience sizes were compared:

| Top share | Buyers identified | Precision | Recall | Lift |
|---:|---:|---:|---:|---:|
| 1% | 25 | 12.63% | 16.34% | 16.27 |
| 5% | 55 | 5.58% | 35.95% | 7.19 |
| 10% | 65 | 3.30% | 42.48% | 4.25 |
| 15% | 73 | 2.47% | 47.71% | 3.18 |
| 20% | 80 | 2.03% | 52.29% | 2.61 |
| 30% | 98 | 1.66% | 64.05% | 2.13 |

The final model ranked 9,182 eligible customers with city code 1188 and selected the top 919. The top 10% is a targeting scenario, not an economic optimum. Model quality was evaluated across the overall customer base, not separately for the target city.

## Business recommendations

- Prioritize retention and loyalty programs for the most valuable customer segment.
- Test reactivation offers for previously active customers and cross-selling for active, lower-spending customers.
- Verify campaign dates, group assignment, and current customer locations before scaling advertising or discounts.
- Use the propensity ranking to prioritize customers and compare audience coverage with marketing costs and additional profit.

## Repository structure

```text
sports-retail-customer-analytics/
├── notebooks/
│   ├── en/                 # English notebooks
│   └── ru/                 # Original Russian analysis, sanitized
├── reports/
│   ├── en/                 # English report and presentation
│   └── ru/                 # Russian report and presentation
├── results/
│   ├── cluster_summary.csv
│   └── cluster_summary.ru.csv
├── .gitignore
├── requirements.txt
├── README.md
└── README.ru.md
```

## Notebooks

| Stage | English | Русский |
|---|---|---|
| Data preparation | [Notebook](notebooks/en/01_data_preparation.ipynb) | [Ноутбук](notebooks/ru/01_data_preparation.ipynb) |
| Gender classification | [Notebook](notebooks/en/02_gender_classification.ipynb) | [Ноутбук](notebooks/ru/02_gender_classification.ipynb) |
| RFM customer segmentation | [Notebook](notebooks/en/03_customer_segmentation.ipynb) | [Ноутбук](notebooks/ru/03_customer_segmentation.ipynb) |
| Marketing campaign evaluation | [Notebook](notebooks/en/04_ab_testing.ipynb) | [Ноутбук](notebooks/ru/04_ab_testing.ipynb) |
| Purchase propensity modeling | [Notebook](notebooks/en/05_propensity_modeling.ipynb) | [Ноутбук](notebooks/ru/05_propensity_modeling.ipynb) |

## Reports and results

| Material | English | Русский |
|---|---|---|
| Analytical report (PDF) | [Read](reports/en/analytical_report.pdf) | [Отчёт](reports/ru/analytical_report.pdf) |
| Presentation (PDF) | [View](reports/en/presentation.pdf) | [Презентация](reports/ru/presentation.pdf) |
| Aggregated segment profiles (CSV) | [Download](results/cluster_summary.csv) | [Скачать](results/cluster_summary.ru.csv) |

> **PDF viewing note:** GitHub’s built-in PDF preview may not display all pages. For the complete analytical report (10 pages) and presentation (14 slides), please download the PDF files using the **Download** button (or **Download raw file**) and open them locally.

The two CSV files contain only the four aggregate profiles, reconstructed from the saved segmentation table at its displayed precision. They are not the original unrounded export.

## Technology stack

Python · SQLite · pandas · NumPy · scikit-learn · SciPy · Matplotlib · Seaborn · PyArrow · joblib · Jupyter Notebook

## Reproducibility and data privacy

The original dataset contains confidential customer-level information and is not distributed. Raw and processed records, client identifiers, campaign membership lists, individual scores, target audience lists and serialized models are excluded. Individual-record previews and hidden rich notebook outputs have been removed from the public copies; only reviewed aggregate results and charts are retained. The English notebooks are full translations of the Russian public versions, preserving the cell structure, analytical explanations, conclusions, and computational logic. Russian category and product literals are retained where required for matching the original data.

The saved results document the original analysis; the public copies have not been retrained on the original data. Some visualizations were recreated from saved aggregate results. This repository cannot be executed end to end without authorized access to the original data.

To reproduce the analysis, create a **separate private working directory**, copy one language's five notebooks into it and place the authorized inputs there: `shop_database.db`, `personal_data.csv`, `ids_first_company_positive.txt` and `ids_first_company_negative.txt`. Run notebooks in numerical order from that directory. Intermediate Parquet datasets, model files and individual predictions are generated locally. Do not publish that working directory or new unreviewed notebook outputs. The public repository intentionally does not contain a data directory.

Install dependencies in a local environment:

```bash
pip install -r requirements.txt
```

Dependency versions are not pinned. The project documents an analytical methodology and recorded findings, rather than a deployable production system. The aggregate business results may still require the data owner's publication permission.

## Author

Artur Muradyan — [GitHub](https://github.com/ArturM99)
