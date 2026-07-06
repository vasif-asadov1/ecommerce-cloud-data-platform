<div align="center">

# ☁️ End-to-End Cloud Data Platform: From Raw E-Commerce Data to Business Intelligence & Machine Learning

### Building a production-style analytics platform on **AWS → Snowflake → dbt → Databricks → MLflow → Power BI**

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS-S3-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-Core-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge&logoColor=black)
![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge)

*A complete cloud-native data platform that transforms raw e-commerce transactions into governed analytical datasets, predictive machine learning models, and an executive Power BI dashboard.*

[Overview](#-project-overview) •
[Architecture](#-architecture) •
[Tech Stack](#-tech-stack) •
[Results](#-key-results) •
[Repository Structure](#-repository-structure) •
[Setup](#-getting-started)

</div>

---

## 📖 Project Overview

Modern organizations generate enormous volumes of operational data every day — but raw data alone has little business value until it is transformed into reliable, analysis-ready assets. This project builds that transformation layer end-to-end using the **Brazilian Olist E-Commerce dataset**, covering the full lifecycle of a modern data platform rather than a single isolated analysis.

The solution implements:

- **Cloud ingestion** — a secure AWS S3 → Snowflake pipeline authenticated via IAM roles and storage integrations (no long-lived credentials).
- **Medallion Architecture (Bronze → Silver → Gold)** in Snowflake, orchestrated with automated **dbt** ELT models, tests, and documentation.
- **Exploratory & statistical analysis** in **Databricks**, answering ten concrete business questions with quantitative evidence.
- **Machine learning** with five algorithms, class-imbalance handling, hyperparameter tuning, and full experiment tracking in **MLflow**.
- **Business intelligence** — an interactive **Power BI** executive dashboard connected live to the Gold layer.

The goal is to demonstrate the same workflow a data team would follow in production: ingest → transform → validate → analyze → model → report — with every step reproducible and documented.

---

## 🎯 Business Problem

Customer satisfaction is one of the most critical success factors in e-commerce, yet the Olist dataset spreads customer, order, product, seller, payment, and delivery information across more than a dozen raw tables — none of which can answer a strategic question on its own.

This project was built to answer, with data:

1. What operational factors actually drive customer satisfaction?
2. Can we predict — before a review is written — whether a customer will be unhappy?
3. How can that insight be delivered to decision-makers in a form they can act on?

The result is a platform that supports **descriptive, diagnostic, and predictive** analytics, and produces a ranked, statistically validated answer to "what should the business fix first?"

---

## 🏗️ Architecture

```text
 Kaggle Olist Dataset
         │
         ▼
   AWS S3 (Data Lake)
         │  IAM Role + Storage Integration
         ▼
 Snowflake External Stage
         │
         ▼
   🥉 Bronze Layer  (raw, VARCHAR, immutable)
         │  dbt staging models
         ▼
   🥈 Silver Layer  (cleaned, typed, standardized)
         │  dbt mart models
         ▼
   🥇 Gold Layer    (dimensional + fact models, ML feature table)
         │
         ├──────────────▶  Databricks (EDA · Statistics · ML · MLflow)
         │
         └──────────────▶  Power BI (Executive Dashboard)
```

**Design principles applied throughout:**
- Separation of storage and compute
- Schema-on-read at ingestion, schema enforcement at transformation (ELT, not ETL)
- Least-privilege cloud security (IAM roles, no hard-coded keys)
- Every transformation is tested, documented, and version-controlled

---

## 🧰 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Data Lake | **AWS S3**, **IAM** | Immutable raw storage, secure cross-service authentication |
| Data Warehouse | **Snowflake** | Medallion Architecture (Bronze / Silver / Gold), compute-on-demand |
| Transformation | **dbt Core** | Modular ELT models, automated testing, documentation & lineage |
| Analytics / ML | **Databricks**, **Python** (Pandas, NumPy, SciPy, Matplotlib) | EDA, statistical hypothesis testing, feature engineering |
| Machine Learning | **scikit-learn, CatBoost, XGBoost, LightGBM** | Multiclass sentiment classification |
| Experiment Tracking | **MLflow** | Parameter/metric logging, model registry, reproducibility |
| BI / Reporting | **Power BI** | Executive dashboard, live Snowflake connection |
| Orchestration & Versioning | **Git / GitHub** | Source control, CI-ready structure |

---

## ☁️ Phase 1 — Cloud Ingestion: AWS S3, IAM & Snowflake

The first phase focused on a secure, scalable ingestion pipeline. Raw Olist datasets were stored in **AWS S3**; **Snowflake** was configured as the warehouse. Trust between the two was established using an **AWS IAM Role** (least-privilege, read-only policy) and a **Snowflake Storage Integration**, authenticated via the generated AWS User ARN and External ID — eliminating the need for long-term access keys.

**What was delivered:**
- A dedicated S3 bucket acting as the single source of truth for raw data
- A least-privilege IAM role and trust relationship, validated by listing S3 files directly from Snowflake
- An X-Small Snowflake virtual warehouse with auto-suspend / auto-resume for cost efficiency
- A custom CSV file format and external stage
- Bronze-layer ingestion via `COPY INTO`, with every column initially typed as `VARCHAR` to preserve raw fidelity and defer typing/cleaning to the transformation layer (a deliberate ELT design choice)
- Row-count validation after every load

---

## 🏗️ Phase 2 — Medallion Architecture & dbt ELT Pipeline

### 🥉 Bronze Layer
Raw data exactly as received from S3 — original column names, `VARCHAR` typing, no business logic. Serves as an auditable, reproducible landing zone.

### 🥈 Silver Layer
dbt **staging models** (materialized as views) clean and standardize the Bronze data: correct data types, business-friendly naming, derived attributes, and consistency checks. This is the trusted foundation for everything downstream.

### 🥇 Gold Layer
Business-ready dimensional and fact models, materialized as tables:

| Type | Models |
|---|---|
| Dimensions | `dim_customers`, `dim_products`, `dim_sellers`, `dim_geolocation` |
| Facts | `fct_orders`, `fct_order_items` |
| ML Feature Set | A denormalized, feature-rich table joining all business entities for model training |

The Gold layer is the **single source of truth** for both Power BI and the Databricks ML pipeline.

### ⚙️ Orchestration, Testing & Documentation
- Modular, dependency-aware dbt project (automatic execution ordering via the DAG)
- Materializations: views for staging, tables for marts
- Automated tests: `not_null`, `unique`, `relationships` — verifying key integrity and referential consistency on every run
- Auto-generated documentation and lineage graph via `dbt docs generate && dbt docs serve`

```text
AWS S3 → Bronze (raw tables) → dbt staging (views) → Silver (clean data)
      → dbt marts (tables) → Gold (business models) → Power BI + Databricks ML
```

---

## 📊 Phase 3 — Exploratory & Statistical Analysis (Databricks)

The Gold-layer dataset was loaded into Databricks to identify *which* operational factors drive customer satisfaction before any model was trained.

### Business Questions Investigated
1. Do delayed deliveries reduce review scores?
2. Does shipping cost affect satisfaction?
3. Do expensive orders receive higher ratings?
4. Do heavier products cost more to ship?
5. Which product categories rate highest?
6. Which states report the highest / lowest satisfaction?
7. Does payment method influence reviews?
8. Does basket size affect satisfaction?
9. Do delays generate more negative sentiment?
10. Which operational factors are most associated with satisfaction overall?

### Key Findings

| Question | Finding |
|---|---|
| Delivery delay | On-time orders average **4.30★** vs. **2.57★** for late orders — the single strongest driver of satisfaction |
| Shipping cost | Satisfaction declines steadily as cost rises, sharpest drop in the "Very High" cost tier |
| Order value | Higher-value orders trend slightly *lower* in rating — premium customers have higher service expectations |
| Product weight | Very heavy products cost more than **2×** as much to ship as very light ones |
| Product category | Only moderate variation (Perfumery/Toys highest, Bed-Bath-Table/Telephony lowest) — logistics matters more than category |
| Customer state | Amazonas, São Paulo, Paraná rate highest; Alagoas, Sergipe, Pará rate lowest — a regional logistics signal |
| Payment type | Minimal effect; debit cards score marginally highest |
| Basket size | Satisfaction declines as basket size grows — more items, more failure points |
| Sentiment split | **~83%** of on-time deliveries get positive reviews vs. just under half of late ones |
| Overall ranking | Delivery delay > order value > shipping cost > product weight ≫ basket size |

### Statistical Validation

To move beyond visual trends, a categorical **Review Sentiment** target (Negative 1–2 / Neutral 3 / Positive 4–5) was created and tested with complementary methods:

| Method | Used for | Result |
|---|---|---|
| Pearson & Spearman correlation | Numerical features vs. review score | `IS_LATE_ORDER`, `ORDER_DELIVERY_EFFICIENCY_DAYS`, `ORDER_SHIPPING_DAYS`, `DELIVERY_DELAYED_DAYS` show the strongest relationships |
| Chi-Square + Cramér's V | Categorical features vs. sentiment | Nearly all variables are statistically significant, but practical association is weak; geography (city/state) is the strongest categorical signal |
| ANOVA + Eta Squared (η²) | Variance explained by categorical features | Customer City has the largest (still small) effect size; payment type and order status are negligible |

**Conclusion:** every statistical method converges on the same answer — **logistics performance, not product or payment attributes, drives customer satisfaction.**

---

## 🤖 Phase 4 — Machine Learning & Experiment Tracking

### Objective
Predict customer review **sentiment** (Negative / Neutral / Positive) using only operational and transactional data available at or before fulfillment — enabling proactive intervention before a bad review is even written.

### Workflow

```text
Feature Dataset → Train/Test Split → Baseline Models → Class-Imbalance Analysis
   → Class-Weighted Models → Hyperparameter Tuning → Final CatBoost Model
   → Feature Importance Analysis
```

### Models Compared
Logistic Regression · Random Forest · XGBoost · LightGBM · **CatBoost**

### Results Summary

| Stage | Outcome |
|---|---|
| Baseline comparison | All tree-based models performed similarly; **CatBoost** led on Accuracy, Weighted F1, and ROC-AUC |
| Class-level check | Baseline CatBoost strongly favored the majority (Positive) class — Neutral was almost never predicted correctly |
| Class weighting | Balancing traded some aggregate accuracy for materially better Negative/Neutral recall — a deliberate, business-driven trade-off |
| Hyperparameter tuning | Randomized Search CV recovered accuracy and F1 lost to balancing while preserving minority-class gains |
| **Final model** | **Hyperparameter-Tuned, Class-Weighted CatBoost** — best overall balance of accuracy and fairness across sentiment classes |

### Why CatBoost Was Selected
Despite a few baseline models scoring marginally higher on raw accuracy, the tuned, balanced CatBoost model was chosen for production because it:
- Detects dissatisfied (Negative/Neutral) customers far more reliably
- Maintains strong Positive-class performance
- Handles the dataset's categorical and nonlinear structure natively
- Produces stable metrics across cross-validation folds

### Feature Importance
`DELIVERY_DELAYED_DAYS` is the dominant predictor — nearly **2×** the importance of the next-ranked feature — followed by `ORDER_DELIVERY_EFFICIENCY_DAYS`, `ORDER_SHIPPING_DAYS`, and `ORDER_SHIPPING_COST`. Geographic features (customer city/lat/lng) also rank highly, likely proxying regional logistics infrastructure. Product dimensions, weight, and payment installments contribute the least.

> **Business takeaway:** the model confirms, quantitatively, that reducing delivery delays and improving shipping efficiency will move customer satisfaction more than any change to pricing, product mix, or payment options.

### MLflow Experiment Tracking
Every run — baseline, class-weighted, and tuned — was logged to MLflow, capturing:
- **Parameters:** model type, learning rate, tree depth, estimators, regularization, class weights, tuned hyperparameters
- **Metrics:** Accuracy, Precision, Recall, Weighted F1, ROC-AUC, Gini
- **Artifacts:** trained models, confusion matrices, feature-importance plots, classification reports

This gives the project a fully reproducible model-selection trail, in line with standard MLOps practice.

---

## 📈 Phase 5 — Power BI Executive Dashboard

The curated Gold layer feeds a live-connected Power BI dashboard designed as a decision-support tool for business stakeholders — not just a static report.

### KPIs
💰 Total Revenue · 📦 Total Orders · 🛒 Average Order Value · ⭐ Average Review Score · 😊 % Satisfied Customers · 🚚 Average Delivery Time (each with a historical sparkline)

### Visualizations & Their Purpose

| Visualization | Business Purpose |
|---|---|
| KPI cards with sparklines | At-a-glance performance monitoring over time |
| Revenue vs. Review Score trend | Compare financial performance against customer satisfaction |
| Pareto analysis | Identify the product categories driving most revenue |
| Scatter plot | Relationship between delivery performance and satisfaction, by state |
| Gauge chart | On-time delivery performance vs. target |
| Treemap | Revenue distribution across customer states |
| Smart narrative | Auto-generated summary of key insights |

### Interactivity
Every visual responds to slicers on **Customer State, Product Category, Order Date, Delivery Status, Payment Type,** and **Review Sentiment** — enabling ad-hoc exploration without writing SQL.

> **Note:** the dashboard link below points to the live, published Power BI report for this project. If you're viewing this repository as a template, replace it with your own published report URL — publishing a `.pbix` generates a unique link, so this one will not resolve for a different Power BI workspace.

🔗 **[Live Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNDVjNDk3NDAtOTFlOS00ZDFkLThmNDctZmNmODRjNjBjN2FkIiwidCI6Ijg1NjAyOTA4LWUxNWItNDNiYS05MTQ4LTM4YmM3NzNhODE2ZSIsImMiOjl9)**

---

## 🏆 Key Results

- 📉 Delivery delay is the **single strongest driver** of customer dissatisfaction, confirmed independently by EDA, hypothesis testing, and ML feature importance.
- 🤖 A tuned, class-balanced **CatBoost** classifier predicts review sentiment from pre-delivery operational data, with materially improved detection of at-risk (Negative/Neutral) customers versus the unweighted baseline.
- 📊 A fully governed **Medallion Architecture** pipeline (Bronze → Silver → Gold) with automated dbt testing ensures every downstream number is traceable back to its raw source.
- 📈 A live executive Power BI dashboard turns the pipeline's output into a self-service decision-making tool for non-technical stakeholders.

---

## 📁 Repository Structure

```text
olist-cloud-data-platform/
│
├── data/
│   └── raw/                              # Original Olist datasets
│
├── scripts/                              # AWS S3 upload & utility scripts
│
├── snowflake/                            # Snowflake SQL scripts
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── olist_dbt/                            # dbt project
│   ├── models/
│   │   ├── staging/
│   │   └── marts/
│   ├── macros/
│   ├── tests/
│   ├── seeds/
│   ├── snapshots/
│   └── dbt_project.yml
│
├── databricks/
│   ├── 01_EDA.ipynb
│   ├── 02_Feature_Selection.ipynb
│   ├── 03_Machine_Learning.ipynb
│   ├── eda_results/
│   ├── fs_results/
│   └── ml_results/
│
├── powerbi/
│   ├── Executive_Dashboard.pbix
│   └── dashboard_images/
│
├── images/
│   ├── architecture/
│   ├── dbt_lineage/
│   ├── dashboards/
│   └── workflow/
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

## 🚀 Getting Started

### Prerequisites
- An AWS account with permissions to create an S3 bucket and IAM role
- A Snowflake account (trial tier is sufficient)
- Python 3.11+
- A dbt Snowflake adapter (`dbt-snowflake`)
- A Databricks workspace (Community or paid tier)
- Power BI Desktop (for opening/editing the `.pbix`)

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/olist-cloud-data-platform.git
cd olist-cloud-data-platform

# 2. Install Python dependencies
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Configure AWS S3 + IAM (see /scripts for upload helper)
python scripts/upload_to_s3.py

# 4. Run the dbt ELT pipeline
cd olist_dbt
dbt deps
dbt run
dbt test
dbt docs generate && dbt docs serve

# 5. Open the Databricks notebooks under /databricks in your workspace
#    01_EDA.ipynb → 02_Feature_Selection.ipynb → 03_Machine_Learning.ipynb

# 6. Open powerbi/Executive_Dashboard.pbix in Power BI Desktop
#    and point the Snowflake connector at your own Gold-layer schema
```

> Replace `<your-username>` and any credentials/connection strings with your own — no secrets are stored in this repository.

---

## 🔮 Future Improvements

- Deploy the final CatBoost model as a REST API with **FastAPI**, containerized with **Docker**
- Orchestrate the full pipeline with **Apache Airflow**
- Move to real-time ingestion with **Snowpipe**
- Add CI/CD via **GitHub Actions** (automated `dbt test` + model retraining checks)
- Add **SHAP** values for richer, per-prediction model explainability
- Implement model monitoring and data/prediction drift detection
- Introduce a **Feature Store** for reusable ML features across future models
- Migrate large dbt models to incremental materializations for production-scale data volumes

---

## 🧑‍💻 Skills Demonstrated

| Domain | Technologies & Skills |
|---|---|
| Cloud Computing | AWS S3, IAM |
| Cloud Data Warehousing | Snowflake |
| Data Engineering | ELT pipelines, Medallion Architecture, dbt |
| Data Quality | dbt tests, data validation, auto-generated documentation & lineage |
| Data Analysis | Exploratory Data Analysis, statistical hypothesis testing |
| Statistics | Pearson/Spearman correlation, Chi-Square, Cramér's V, ANOVA |
| Machine Learning | scikit-learn, CatBoost, XGBoost, LightGBM, Random Forest, Logistic Regression |
| MLOps | MLflow experiment tracking |
| Data Visualization | Matplotlib, Power BI |
| Programming | Python |
| Version Control | Git, GitHub |

---

## 🙏 Acknowledgements

- **Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)
- **Cloud Platform:** AWS
- **Data Warehouse:** Snowflake
- **Transformation Framework:** dbt
- **Analytics & ML:** Databricks
- **Experiment Tracking:** MLflow
- **Business Intelligence:** Power BI

---

## 📬 Contact

**Vasif** — Data Analyst / Data Scientist
📧 *your-email@example.com* · 💼 [LinkedIn](https://linkedin.com/in/your-profile) · 🐙 [GitHub](https://github.com/your-username)

> Replace the placeholders above with your real email, LinkedIn, and GitHub links before publishing.

---

## ⭐ Support

If you found this project useful or interesting, consider giving the repository a ⭐ on GitHub — feedback, suggestions, and contributions are always welcome.

<p align="center"><sub>Licensed under the <a href="LICENSE">MIT License</a>.</sub></p>