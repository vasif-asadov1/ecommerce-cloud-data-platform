# End-to-End E-Commerce Cloud Data Platform

**Cloud Data Engineering | Analytics Engineering | Applied Machine Learning | Business Intelligence**

A batch-oriented cloud data platform that transforms relational e-commerce data into dimensional analytical models, customer satisfaction analyses, sentiment classification experiments, and an executive dashboard. The project brings together AWS S3, Snowflake, dbt, Databricks, MLflow, and Power BI within a single analytical workflow.

[Interactive Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiNDVjNDk3NDAtOTFlOS00ZDFkLThmNDctZmNmODRjNjBjN2FkIiwidCI6Ijg1NjAyOTA4LWUxNWItNDNiYS05MTQ4LTM4YmM3NzNhODE2ZSIsImMiOjl9) · [Implementation notes](project_docs.md) · [dbt models](olist_dbt/models/) · [Databricks notebooks](databricks/scripts/) · [Source dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Contents

- [Project overview](#project-overview)
- [System architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Data source and scope](#data-source-and-scope)
- [Cloud ingestion and storage](#cloud-ingestion-and-storage)
- [Data transformation and modeling](#data-transformation-and-modeling)
- [Exploratory analysis](#exploratory-analysis)
- [Statistical feature analysis](#statistical-feature-analysis)
- [Machine learning and evaluation](#machine-learning-and-evaluation)
- [Experiment tracking](#experiment-tracking)
- [Business intelligence](#business-intelligence)
- [Repository structure](#repository-structure)
- [Reproducing the workflow](#reproducing-the-workflow)
- [Limitations and next steps](#limitations-and-next-steps)

## Project overview

E-commerce operations generate data across orders, payments, products, sellers, delivery events, and customer reviews. Analyzing these records independently makes it difficult to connect commercial performance with the customer experience.

I developed this project to explore how a shared analytical data model can support both business reporting and machine learning. The engineering work focuses on ingesting source data into cloud storage, loading it into Snowflake, and transforming it into reusable analytical tables with dbt. The analytical work examines customer satisfaction in relation to delivery performance, shipping costs, order characteristics, and geography.

The project has four main components:

| Component | Implementation |
|---|---|
| Data engineering | Python ingestion, AWS S3, Snowflake external stage and batch loading |
| Analytics engineering | dbt staging models, dimensional marts, schema tests and model lineage |
| Applied data science | Databricks notebooks, exploratory analysis, statistical tests and multiclass classification |
| Business intelligence | Power BI reporting on sales, fulfillment and customer satisfaction |

## System architecture

```mermaid
flowchart TD
    A[Olist source CSV files] --> B[Python: KaggleHub and Boto3]
    B --> C[AWS S3 raw storage]
    C --> D[Snowflake external stage]
    subgraph SF[Snowflake]
        D --> E[Bronze: raw tables]
        E --> F[Silver: dbt staging views]
        F --> G[Gold: dbt dimensional tables]
    end
    G --> H[Power BI reporting]
    G -. workspace dataset preparation .-> I[Databricks analytical tables]
    I --> J[Exploratory and statistical analysis]
    I --> K[Classification experiments]
    K --> L[MLflow tracking]
```

The solid paths represent the ingestion, transformation, reporting and analytical components described in the repository. The dotted path highlights a workspace preparation step: the SQL and transfer logic required to recreate the complete Databricks feature dataset is not fully included in the repository.

## Technology stack

| Layer | Tools | Application |
|---|---|---|
| Ingestion | Python, KaggleHub, Boto3 | Dataset download and CSV upload |
| Cloud storage | AWS S3, IAM | Object storage and role-based Snowflake access |
| Data warehouse | Snowflake, SQL | External stage, raw loading and analytical storage |
| Transformation | dbt Core, dbt-snowflake, Jinja | SQL transformations, tests and dependencies |
| Analytical environment | Databricks, Spark, Pandas, NumPy | Workspace table access and exploratory analysis |
| Statistics | SciPy, Plotly | Correlation, association tests, effect sizes and visualization |
| Machine learning | scikit-learn, category_encoders, XGBoost, LightGBM, CatBoost | Preprocessing, classification and evaluation |
| Experiment tracking | MLflow | Parameters, metrics, models and experiment artifacts |
| Reporting | Power BI | Interactive business reporting |

## Data source and scope

The project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), a historical marketplace dataset containing approximately 100,000 orders and related transactional records.

Nine source entities cover customers, geolocation, orders, order items, payments, reviews, products, sellers, and product category translations. Their different levels of granularity are particularly relevant when combining sales, payment and review measures.

The analysis is retrospective and uses review ratings as a proxy for customer satisfaction. It does not represent live marketplace activity or a deployed operational prediction service.

## Cloud ingestion and storage

The ingestion process downloads the public dataset with KaggleHub, copies CSV files to a local raw-data directory, and uploads them to S3 using Boto3. Snowflake accesses the bucket through a storage integration and external stage rather than embedding AWS access keys in the loading statements.

| Step | Source |
|---|---|
| Create the S3 bucket | [`create_s3_bucket.py`](scripts/create_s3_bucket.py) |
| Download and upload source data | [`import_data.py`](scripts/import_data.py) |
| Configure warehouse, storage integration, stage and file format | [`aws_snowflake_integration.sql`](snowflake/bronze/aws_snowflake_integration.sql) |
| Define raw tables | [`create_bronze_tables.sql`](snowflake/bronze/create_bronze_tables.sql) |
| Load staged files with `COPY INTO` | [`load_bronze_tables.sql`](snowflake/bronze/load_bronze_tables.sql) |

The Snowflake warehouse configuration uses an X-Small warehouse with automatic suspension and resumption. This is a resource management choice, not a measured cost-saving claim.

## Data transformation and modeling

The warehouse follows a three-layer medallion design. Raw records are retained separately from typed staging views and reporting tables, making the transformation logic easier to inspect and maintain.

| Layer | Materialization | Purpose |
|---|---|---|
| Bronze | Snowflake tables | Store raw CSV records, primarily as text fields |
| Silver | dbt views | Cast data types, standardize columns and prepare source entities |
| Gold | dbt tables | Provide reusable fact and dimension models |

The [dbt project configuration](olist_dbt/dbt_project.yml) defines the materialization strategy. The [Silver layer design notes](docs/silver_layer_design.md) describe the staging transformations.

### Dimensional models

| Model | Grain / purpose |
|---|---|
| [`dim_customers`](olist_dbt/models/marts/dim_customers.sql) | Customer attributes keyed by customer ID |
| [`dim_products`](olist_dbt/models/marts/dim_products.sql) | Product attributes and categories |
| [`dim_sellers`](olist_dbt/models/marts/dim_sellers.sql) | Seller attributes |
| [`dim_date`](olist_dbt/models/marts/dim_date.sql) | Calendar dates for time-based reporting |
| [`fct_order_items`](olist_dbt/models/marts/fct_order_items.sql) | Order-item-level commercial measures |
| [`fct_orders`](olist_dbt/models/marts/fct_orders.sql) | Order-level delivery, payment, item and review measures |

A key modeling decision is to aggregate order items, payments and reviews separately by `order_id` before joining them to the order table. Joining these one-to-many relationships directly can multiply rows and overstate sums. The separate aggregations preserve the intended order grain and reduce this risk.

### Data quality and lineage

The [staging tests](olist_dbt/models/staging/staging.yml) and [mart tests](olist_dbt/models/marts/marts.yml) define checks for selected key constraints, nullability and referential relationships. For example, `fct_orders.order_id` is tested for uniqueness and non-null values; its customer key is checked against `dim_customers`.

Model dependencies use dbt's `source()` and `ref()` functions. The resulting lineage and model documentation can be generated locally with `dbt docs generate`.

These tests cover selected structural constraints; they do not constitute comprehensive business reconciliation or continuous production monitoring.

## Exploratory analysis

The [EDA notebook](databricks/scripts/1%20-%20EDA.py) examines data quality, review distributions and operational patterns. The analysis loads a Spark workspace table and converts it to Pandas for exploration and visualization.

### Delivery reliability and customer reviews

The recorded analysis reports an average review score of **4.30 for on-time orders** and **2.57 for late orders**, a descriptive difference of 1.73 points on the five-point rating scale.

![Average review scores by delivery status](databricks/eda_results/q1_impact_of_delivery_delay.png)

![Distribution of review scores by delivery status](databricks/eda_results/4_dist_of_scores_by_delivery_status.png)

The distribution provides additional context: late orders have a greater concentration of low ratings. This makes delivery reliability a useful area for further operational investigation, although the comparison alone does not establish a causal effect.

### Shipping costs and product weight

![Shipping cost and review scores](databricks/eda_results/5_shipping_cost_vs_satisfaction.png)

![Product weight and shipping costs](databricks/eda_results/7_heavier_prods_vs_shipping_cost.png)

Higher shipping-cost groups tend to have lower average ratings in the recorded analysis. Shipping costs also increase across product-weight groups. These findings motivate a closer review of fulfillment costs and service quality, with product category, location and delivery distance considered as potential confounders.

### Basket size and customer satisfaction

![Basket size and review scores](databricks/eda_results/11_basket_size_analysis.png)

The reported average score declines from 4.18 for one-product orders to 3.18 for four-product orders. Larger baskets may warrant a closer examination of fulfillment processes, but the available comparison does not identify why the ratings differ.

### Additional analytical views

| Business question | Recorded visualization |
|---|---|
| How complete is the analytical dataset? | [Missing values](databricks/eda_results/1_missing_value_vis.png) |
| How are observations distributed across categories? | [Category distribution](databricks/eda_results/2_distribution_of_categories.png) |
| How do ratings vary by order value? | [Order value analysis](databricks/eda_results/6_expensive_order_vs_ratings.png) |
| Which product categories receive higher ratings? | [Product category analysis](databricks/eda_results/8_avg_score_by_prod_category.png) |
| How do ratings vary geographically? | [Customer state analysis](databricks/eda_results/9_avg_score_by_customer_state.png) |
| How do ratings vary by payment method? | [Payment type analysis](databricks/eda_results/10_score_vs_payment_type.png) |
| How does sentiment distribution differ by delivery status? | [Delivery and sentiment](databricks/eda_results/12_customer_sentiment_by_delivery_status.png) |
| Which selected operational variables are informative in a fitted model? | [Exploratory feature importance](databricks/eda_results/13_features_associated_with_scores.png) |

The numeric findings above are historical results recorded in the project documentation, not independently reproduced estimates or measured business improvements.

## Statistical feature analysis

The [feature selection notebook](databricks/scripts/2%20-%20Feature%20Selection.py) uses complementary statistical methods to examine relationships between candidate predictors and customer ratings.

| Method | Purpose |
|---|---|
| Pearson and Spearman correlation | Examine linear and monotonic relationships between numerical variables and ratings |
| Chi-square test and corrected Cramér's V | Assess categorical association with review sentiment and its magnitude |
| ANOVA and eta squared | Compare group means and estimate effect size |

![Pearson and Spearman correlation analysis](databricks/fs_results/1_correlation_analysis.png)

![Categorical association and Cramer's V](databricks/fs_results/2_chi_square_test.png)

![ANOVA and effect sizes](databricks/fs_results/3_anova_test.png)

Effect sizes complement significance tests: a low p-value does not necessarily indicate a practically meaningful relationship. These analyses are exploratory; association and feature importance should not be interpreted as causal evidence or as independently validated feature selection.

## Machine learning and evaluation

The [machine learning notebook](databricks/scripts/3%20-%20Machine%20Learning.py) investigates whether order-related features can classify rating-derived customer sentiment. The task is a multiclass tabular classification problem, not natural language sentiment analysis of review text.

### Target definition

| Rating group | Class |
|---|---|
| 1–2 | Negative |
| 3 | Neutral |
| 4–5 | Positive |

The EDA notebook converts average ratings to integers before mapping them to classes. A more explicit policy for fractional averages is needed to ensure that orders with multiple reviews are classified consistently.

### Experimental workflow

1. Load the prepared Databricks feature table and remove identifiers, raw timestamps and the average-rating target proxy.
2. Split the observations into stratified training and test sets (80/20, random seed 42).
3. Encode the target labels; fit one-hot encoding for low-cardinality categorical variables and CatBoost encoding for customer city on training data.
4. Train Logistic Regression, Random Forest, XGBoost, LightGBM and CatBoost classifiers.
5. Compare baseline performance and class-level errors.
6. Evaluate class-weighted variants to examine the trade-off between aggregate performance and minority-class recognition.

### Baseline model comparison

![Baseline classification model comparison](databricks/ml_results/baseline_model_results.png)

The saved baseline comparison shows closely grouped tree-based models, with CatBoost identified in the project notes as a promising candidate. The baseline metrics include accuracy, weighted precision, recall, F1, ROC-AUC and Gini.

### Class imbalance

![Baseline CatBoost class-level performance](databricks/ml_results/catboost_class_level_performance.png)

Positive ratings dominate the dataset. The recorded class-level results show that aggregate performance can conceal weak recognition of negative and especially neutral observations.

![Baseline versus class-weighted model comparison](databricks/ml_results/class_weighted_models_vs_baseline_models.png)

![Class-weighted CatBoost performance](databricks/ml_results/catboost_class_level_performance_weightedclass.png)

Class weighting improves minority-class recognition in the recorded experiments at the cost of some aggregate performance. The choice of classifier therefore depends on the relative cost of missed dissatisfied customers and false alerts. A separate validation strategy and explicit business cost function would be needed before selecting a model for operational use.

### Model interpretation

![Recorded CatBoost feature importance](databricks/ml_results/feature_importance_catboost.png)

The saved feature importance visualization provides a diagnostic view of model behavior. It does not quantify causal effects, and the availability of each feature at the intended prediction time must be established before operational use.

A [tuned CatBoost result image](databricks/ml_results/tuned_balanced_catboost.png) is also retained in the repository, but the corresponding complete hyperparameter search is not included in the exported training notebook. It is not treated here as a reproducible final model result.

## Experiment tracking

The Databricks training notebook uses MLflow to organize model runs, record parameters and evaluation metrics, and log model objects. The notebook also contains code to generate confusion matrices, classification reports and feature importance artifacts.

The comparison of baseline and weighted runs illustrates how experiment tracking supports model investigation beyond a single notebook output. The repository does not include a deployed inference endpoint or an operational model registry workflow.

## Business intelligence

[Open the interactive Power BI report](https://app.powerbi.com/view?r=eyJrIjoiNDVjNDk3NDAtOTFlOS00ZDFkLThmNDctZmNmODRjNjBjN2FkIiwidCI6Ijg1NjAyOTA4LWUxNWItNDNiYS05MTQ4LTM4YmM3NzNhODE2ZSIsImMiOjl9)

The executive report described in the project documentation brings sales, order fulfillment and customer satisfaction into a common reporting view.

| Reporting area | Measures and analytical views |
|---|---|
| Commercial performance | Revenue, order volume, average order value, product category contribution |
| Customer satisfaction | Average review score, satisfied customer share, rating trends |
| Fulfillment | Average delivery time, on-time delivery, delivery performance by region |
| Geography | Revenue distribution and regional customer experience |

The report is intended to support questions such as whether low-rating regions also have weak delivery performance, or which categories account for the largest share of revenue. The Power BI source file and dashboard screenshot are not included in the repository export; the published report link is provided instead.

## Repository structure

```text
.
├── scripts/                      # S3 provisioning and data ingestion
├── snowflake/
│   └── bronze/                   # External stage, raw tables and COPY statements
├── olist_dbt/
│   ├── models/
│   │   ├── staging/              # Silver models, sources and tests
│   │   └── marts/                # Gold facts, dimensions and tests
│   ├── macros/                   # Custom schema naming
│   └── dbt_project.yml
├── databricks/
│   ├── scripts/                  # Exported EDA, statistics and ML notebooks
│   ├── eda_results/              # Exploratory visualizations
│   ├── fs_results/               # Statistical analysis visualizations
│   └── ml_results/               # Recorded model evaluation charts
├── docs/                        # Silver layer design notes
├── databricks.yml                # Workspace bundle configuration
├── project_docs.md              # Implementation notes
├── requirements.txt             # Local Python dependency snapshot
└── README.md
```

## Reproducing the workflow

The following steps outline the execution order for the available components. AWS, Snowflake and Databricks accounts are required. The repository is not a one-command deployment package.

### 1. Prepare the local environment

Clone the repository and work from its root directory. Create a Python virtual environment and install the [recorded dependencies](requirements.txt):

```bash
python -m venv .venv
# Activate the environment using the command appropriate for your OS.
python -m pip install -r requirements.txt
```

Configure AWS and Kaggle credentials using their supported authentication mechanisms. Keep credentials outside source control.

### 2. Stage data in AWS S3

Replace the original account-specific bucket name and region in the ingestion scripts with your own configuration. Use a globally unique bucket name and an appropriately scoped IAM identity.

```bash
python scripts/create_s3_bucket.py
python scripts/import_data.py
```

### 3. Configure Snowflake and load the Bronze layer

Create or select the target database and configure an IAM role with the necessary S3 permissions and Snowflake trust relationship. Update the account-specific storage role ARN and bucket locations in the integration SQL before execution.

Run the SQL files in this order:

1. [`aws_snowflake_integration.sql`](snowflake/bronze/aws_snowflake_integration.sql) — warehouse, integration, external stage and file format. Complete the IAM trust setup before validating the stage.
2. [`create_bronze_tables.sql`](snowflake/bronze/create_bronze_tables.sql) — raw table definitions.
3. [`load_bronze_tables.sql`](snowflake/bronze/load_bronze_tables.sql) — CSV loading.

Check the stage listing, loaded row counts and sample records before running downstream transformations.

### 4. Build the Silver and Gold models

Create a local dbt `profiles.yml` with a Snowflake connection profile named `olist_dbt`. Ensure its database, warehouse, role and schema settings correspond to the source definitions and account configuration.

```bash
cd olist_dbt
dbt debug
dbt build
dbt docs generate
dbt docs serve
```

The generated documentation can be viewed locally while the documentation server is running. Inspect test results rather than assuming that a successful model build validates all business measures.

### 5. Prepare and run Databricks notebooks

Import the exported Python notebook files into a Databricks workspace. Adjust the workspace configuration in [`databricks.yml`](databricks.yml) if using the bundle configuration.

The notebooks expect tables named `ml_review_prediction_dataset` and `ml_review_prediction_dataset_clean` (the ML notebook uses a fully qualified table name). Create or transfer these datasets to your own workspace and update the references as necessary. The complete Snowflake-to-Databricks feature preparation workflow is not included, so this step requires additional implementation.

Run [EDA](databricks/scripts/1%20-%20EDA.py), [statistical feature analysis](databricks/scripts/2%20-%20Feature%20Selection.py), and [machine learning](databricks/scripts/3%20-%20Machine%20Learning.py) in that order. The training notebook includes workspace-specific package installation and MLflow configuration; adjust these settings for your environment.

### 6. Explore the reporting layer

Use the linked Power BI report to explore the documented business measures if the published report remains accessible. Recreating the report requires a new Power BI model connected to the curated Snowflake tables, as the original editable report file is not included.

Cloud resources may incur charges. Review service permissions and suspend or remove unused resources after experimentation.

## Limitations and next steps

The repository represents a portfolio-scale batch analytics implementation. Its strongest evidence is the warehouse transformation code, dimensional models, statistical notebooks and recorded classification experiments. The following improvements would be necessary for a more reliable and reproducible system.

| Area | Next step |
|---|---|
| Prediction-time validity | Define an explicit prediction timestamp and remove features unavailable at that point, including any review-derived attributes that remain in the feature table |
| Model evaluation | Use independent validation and a final untouched test set; consider chronological splits and macro F1 alongside class-specific metrics |
| Feature dataset | Version the complete feature creation and Snowflake-to-Databricks transfer logic; define fractional-rating and missing-value policies |
| Preprocessing and inference | Package encoders and classifier together in a reproducible inference pipeline |
| Data quality | Add grain checks, payment and item reconciliation, business-rule validation and freshness checks |
| Orchestration | Introduce a scheduled workflow with dependency handling, retries and logging |
| Infrastructure | Parameterize cloud resources, externalize environment-specific configuration and add infrastructure-as-code definitions |
| Continuous integration | Automate SQL and Python checks and dbt validation |
| Reporting | Include the editable report or reproducible semantic model and measure definitions |

In particular, this is a retrospective classification experiment, not a validated early-warning system. Predictive performance must be reassessed after enforcing feature availability and preventing leakage.

## Data attribution

Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). The project uses public historical data for analytical and educational purposes. Refer to the source dataset page for its usage terms.
