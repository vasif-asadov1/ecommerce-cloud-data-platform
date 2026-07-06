
<p align="center">

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS-S3-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-Core-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-FFD500?style=for-the-badge)
![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23?style=for-the-badge)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)

</p>


#  End-to-End Cloud Data Engineering, Analytics & Machine Learning Platform on AWS, Snowflake, dbt, Databricks and Power BI

---



> A complete cloud-native data platform that transforms raw e-commerce data into production-ready analytical datasets, machine learning models, and executive dashboards using modern Data Engineering, Data Science, and Business Intelligence technologies.



<p align="center">

**AWS • Snowflake • dbt • Databricks • MLflow • Machine Learning • Power BI**

*Building a Production-Ready Cloud Data Platform from Raw Data to Business Intelligence and Predictive Analytics*

</p>



## 📖 Project Overview

Modern organizations generate enormous volumes of operational data every day. However, raw data alone provides little business value unless it is transformed into reliable analytical datasets, actionable insights, and predictive intelligence.

This project demonstrates the complete lifecycle of a modern cloud-native data platform using the Brazilian Olist E-Commerce dataset. Rather than focusing solely on analytics or machine learning, the project implements the entire data pipeline—from cloud-based data ingestion to executive reporting and predictive modeling.

The solution follows industry-standard Data Engineering practices by implementing a **Medallion Architecture (Bronze → Silver → Gold)** in Snowflake, automated ELT pipelines with **dbt**, large-scale exploratory data analysis and statistical testing in **Databricks**, experiment tracking with **MLflow**, multiple machine learning models for customer review prediction, and an interactive executive dashboard in **Power BI**.

The project simulates a real-world enterprise analytics platform and demonstrates how modern data teams transform raw operational data into business intelligence and AI-driven decision support.

---

## 🎯 Business Problem

Customer satisfaction is one of the most critical success factors in e-commerce. Delivery delays, shipping costs, logistics performance, and operational efficiency all influence customer experience and ultimately determine whether customers leave positive or negative reviews.

Although the Olist dataset contains detailed information about customers, orders, products, sellers, payments, deliveries, and reviews, the raw transactional data is fragmented across multiple tables and cannot directly answer strategic business questions.

This project addresses that challenge by building a complete cloud analytics platform capable of:

- Ingesting raw operational data into a cloud data warehouse
- Transforming raw data into trusted analytical models
- Performing statistical analysis to identify business drivers
- Discovering the operational factors affecting customer satisfaction
- Predicting customer review sentiment using machine learning
- Delivering executive dashboards for business decision-makers

The final outcome is a production-style analytics solution that supports descriptive, diagnostic, and predictive analytics while following modern Data Engineering best practices.


# ☁️ AWS S3, IAM & Snowflake Integration

The first phase of the project focused on building a secure and scalable cloud data ingestion pipeline. Raw Olist e-commerce datasets were stored in **AWS S3**, while **Snowflake** was configured as the cloud data warehouse. Secure communication between AWS and Snowflake was established using **AWS IAM Roles** and **Snowflake Storage Integrations**, eliminating the need for long-term access keys and following cloud security best practices.

The ingestion pipeline was designed to preserve the raw source data exactly as received, enabling reproducibility, auditability, and future schema evolution.

---

## 🎯 Objectives

- Create a secure cloud-based data lake
- Establish secure authentication between AWS and Snowflake
- Implement the Bronze layer of the Medallion Architecture
- Load raw datasets into Snowflake without modifying the original schema
- Build a scalable ingestion pipeline for downstream analytics

---

## 🏗️ Architecture

```
                Kaggle Olist Dataset
                         │
                         ▼
                 AWS S3 Data Lake
                         │
                         │ IAM Role
                         ▼
          Snowflake Storage Integration
                         │
                         ▼
                External Stage
                         │
                         ▼
               Bronze Layer Tables
```

---

## 🔐 Secure AWS–Snowflake Integration

To establish secure communication between AWS and Snowflake, an **AWS IAM Role** was created using the principle of least privilege. A dedicated read-only IAM policy grants Snowflake permission to access objects stored in the S3 bucket without exposing AWS credentials.

Snowflake Storage Integration was configured using the generated **AWS User ARN** and **External ID**, allowing Snowflake to assume the IAM role securely. This approach follows recommended cloud security practices by avoiding hard-coded access keys and enabling centralized permission management.

After configuring the trust relationship, the integration was validated by listing files directly from the S3 bucket through Snowflake.

---

## 📦 Data Lake (AWS S3)

An Amazon S3 bucket was created as the project's cloud data lake to store the original Olist datasets.

Characteristics of the storage layer include:

- Centralized storage for raw datasets
- Immutable source data
- Separation of storage and compute
- Cost-efficient object storage
- High durability and scalability

The S3 bucket acts as the single source of truth for all incoming data before any transformations are applied.

---

## ❄️ Snowflake Data Warehouse

Snowflake serves as the analytical data warehouse for the project.

A dedicated virtual warehouse was configured with:

- X-Small compute size
- Auto Suspend enabled
- Auto Resume enabled

to minimize cloud costs while providing sufficient compute resources for data ingestion and transformation.

The project database follows the **Medallion Architecture**, consisting of:

- Bronze Layer
- Silver Layer
- Gold Layer

This layered architecture separates raw ingestion, cleaned data, and business-ready analytical models.

---

## 📥 Raw Data Ingestion

After configuring the Storage Integration and External Stage, all Olist datasets were imported into the **Bronze Layer** using Snowflake's `COPY INTO` command.

During ingestion:

- Every source file was validated
- A custom CSV File Format was created
- All Bronze columns were initially stored as `VARCHAR`
- Original data was preserved without transformation
- Row counts were verified after every load

Storing every column as `VARCHAR` ensures schema flexibility and prevents ingestion failures caused by schema evolution or inconsistent source data. Data typing and cleaning are deferred to the transformation layer (dbt), following modern ELT principles.

---

## ✅ Key Deliverables

- AWS S3 Data Lake created
- Least-Privilege IAM Role configured
- Secure Snowflake Storage Integration established
- External Stage connected to S3
- Bronze Layer implemented
- Raw datasets successfully loaded into Snowflake
- Data integrity validated after ingestion


# 🏗️ Snowflake Medallion Architecture & dbt ELT Pipeline

After successfully ingesting the raw datasets into the **Bronze layer**, the next phase focused on building a production-style ELT pipeline using **dbt (Data Build Tool)**. The pipeline transforms raw transactional data into clean, validated, and business-ready analytical models following the **Medallion Architecture**.

The transformation layer was designed to improve data quality, enforce consistency, automate testing, and create reusable datasets for business intelligence and machine learning.

---

## 🎯 Objectives

- Implement a scalable ELT workflow
- Separate raw, cleaned, and business-ready data
- Standardize naming conventions
- Improve data quality and consistency
- Build reusable dimensional and fact models
- Automate transformations with dbt
- Validate data integrity using automated tests
- Generate project documentation and data lineage

---

# 🥉 Bronze Layer

The Bronze layer stores the original source data exactly as it arrives from AWS S3.

Characteristics of the Bronze layer:

- Raw source data
- No business transformations
- Original column names preserved
- All columns initially stored as `VARCHAR`
- Immutable data for auditing and reproducibility

This layer acts as the landing zone and provides a reliable backup of the original datasets.

---

# 🥈 Silver Layer

The Silver layer is responsible for cleaning, standardizing, and preparing the data for downstream analytics.

Using **dbt staging models**, the raw Bronze tables were transformed into structured analytical datasets by:

- Standardizing column names
- Applying appropriate data types
- Removing inconsistencies
- Renaming columns using business-friendly conventions
- Creating derived attributes
- Improving overall data quality

The staging models were materialized as **Views**, ensuring lightweight storage while allowing transformations to be executed dynamically.

The Silver layer serves as the trusted foundation for all analytical and machine learning workloads.

---

# 🥇 Gold Layer

The Gold layer contains business-ready dimensional and fact models optimized for reporting, analytics, and machine learning.

The implemented models include:

### Dimension Tables

- `dim_customers`
- `dim_products`
- `dim_sellers`
- `dim_geolocation`

### Fact Tables

- `fct_orders`
- `fct_order_items`

In addition, a dedicated **Machine Learning dataset** was generated by joining and aggregating multiple business entities into a single feature-rich table suitable for predictive modeling.

The Gold layer acts as the **single source of truth** for both Power BI dashboards and Databricks machine learning workflows.

---

# ⚙️ dbt Orchestration

dbt was used as the project's transformation framework to automate SQL-based ELT workflows.

The project follows a modular architecture where each transformation is implemented as an independent dbt model.

Key dbt capabilities utilized include:

- Modular SQL models
- Dependency management
- Materializations (Views & Tables)
- Incremental-ready architecture
- Automated testing
- Documentation generation
- Data lineage visualization

By leveraging dbt's dependency graph, model execution is automatically orchestrated based on upstream and downstream relationships, making the pipeline scalable and easy to maintain.

---

# ✅ Data Quality Testing

To ensure analytical reliability, dbt tests were implemented across staging and mart models.

Automated tests include:

- `not_null`
- `unique`
- `relationships`

These tests verify:

- Primary key uniqueness
- Foreign key integrity
- Mandatory field completeness
- Referential consistency across models

Executing `dbt test` validates every transformation before the data is consumed by downstream applications.

---

# 📖 Data Lineage & Documentation

One of the major advantages of dbt is its automatic documentation generation.

Using:

```bash
dbt docs generate
dbt docs serve
```

an interactive documentation website was generated, providing:

- Model descriptions
- Column metadata
- Data lineage
- Dependency graph
- Source-to-target relationships

This documentation makes the project easier to understand, maintain, and extend while improving collaboration between data engineers, analysts, and data scientists.

---

# 📈 ELT Workflow

```
AWS S3
   │
   ▼
Bronze Layer
(Raw Tables)
   │
   ▼
dbt Staging Models
(Views)
   │
   ▼
Silver Layer
(Cleaned Data)
   │
   ▼
dbt Mart Models
(Tables)
   │
   ▼
Gold Layer
(Business Models)
   │
   ├────────► Power BI
   │
   └────────► Databricks ML
```

---

## ✅ Key Deliverables

- Medallion Architecture implemented
- Modular dbt project created
- Bronze, Silver, and Gold layers established
- Staging and Mart models developed
- Automated ELT pipeline built
- Data quality tests implemented
- Data lineage automatically generated
- Business-ready analytical datasets produced
- Machine learning feature dataset created


# 📁 Repository Structure

The repository is organized using a modular project structure that separates cloud infrastructure, data engineering, analytics, machine learning, and business intelligence components. This organization improves maintainability, scalability, and collaboration while following industry best practices.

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

The repository separates each stage of the analytics pipeline into dedicated modules, making it easier to understand, maintain, and extend. SQL transformations, machine learning notebooks, dashboard assets, and cloud infrastructure scripts are isolated into their respective directories, following software engineering best practices for data projects.

# 📊 Exploratory Data Analysis (EDA)

After building the Gold layer in Snowflake, the business-ready dataset was imported into **Databricks** for Exploratory Data Analysis (EDA). The objective of this phase was not only to understand the characteristics of the data but also to identify the operational factors that influence customer satisfaction before developing predictive machine learning models.

The analysis was conducted using Python, Pandas, NumPy, Matplotlib, and statistical techniques within a Databricks Serverless environment. The notebook follows a structured analytical workflow that combines data quality assessment, business-driven exploration, statistical analysis, and actionable insights.

---

## 🎯 Objectives

The Exploratory Data Analysis phase was designed to achieve the following objectives:

- Understand the overall structure of the dataset
- Assess data quality and completeness
- Identify missing values and inconsistencies
- Analyze the distribution of key business variables
- Explore relationships between operational metrics and customer satisfaction
- Discover patterns affecting review scores
- Validate business hypotheses through visual analysis
- Generate insights for feature engineering and machine learning

---

## 🔍 EDA Workflow

The notebook follows a structured workflow consisting of the following stages:

### 1. Dataset Overview

- Dataset dimensions
- Column information
- Data types
- Summary statistics
- Feature categorization

### 2. Data Quality Assessment

- Missing value analysis
- Duplicate detection
- Target variable analysis
- Numerical feature exploration
- Categorical feature exploration

### 3. Business-Oriented Exploratory Analysis

A series of business questions were investigated to understand which operational factors most strongly influence customer satisfaction. Each question was supported by visualizations and business interpretations rather than purely statistical summaries.

The analysis focuses on real-world e-commerce problems such as:

- Delivery performance
- Shipping costs
- Order value
- Product characteristics
- Regional customer behavior
- Payment preferences
- Basket size
- Customer sentiment
- Operational efficiency

---

## 💼 Business Questions

The following business questions were investigated during the EDA phase:

1. Do delayed deliveries reduce customer review scores?
2. Does shipping cost affect customer satisfaction?
3. Do expensive orders receive higher ratings?
4. Do heavier products increase shipping costs?
5. Which product categories receive the highest customer ratings?
6. Which customer states report the highest and lowest satisfaction?
7. Does payment method influence customer reviews?
8. Does basket size affect customer satisfaction?
9. Do delayed deliveries generate more negative customer sentiment?
10. Which operational factors appear most strongly associated with customer satisfaction?

Each question is answered through data visualization followed by a business interpretation highlighting its practical implications for e-commerce operations.

---

## 📈 Key Outcomes

The exploratory analysis revealed several important patterns that guided the remainder of the project:

- Delivery performance emerged as the strongest driver of customer satisfaction.
- Shipping-related variables consistently exhibited stronger relationships with review scores than product-related attributes.
- Larger and more complex orders generally received lower ratings.
- Customer satisfaction varied across geographic regions, suggesting differences in logistics performance.
- Shipping cost and delivery efficiency were more influential than payment methods.
- The EDA findings provided the foundation for feature engineering, statistical hypothesis testing, and machine learning model development.

The insights obtained during this phase directly informed the feature selection process and significantly improved the understanding of the factors influencing customer review sentiment.


# 📌 Business Question 1 — Do Delayed Deliveries Reduce Customer Review Scores?

### 🎯 Objective

Investigate whether late deliveries negatively affect customer satisfaction.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/q1_impact_of_delivery_delay.png" width="800">
</p>

### 📖 Interpretation

Customers receiving their orders **on time** reported an average review score of **4.30**, whereas customers whose orders were **delivered late** reported an average score of only **2.57**. This substantial difference demonstrates that delivery punctuality is one of the strongest determinants of customer satisfaction.

To further validate this finding, the distribution of review scores was analyzed for both delivery groups.

<p align="center">
<img src="./databricks/eda_results/4_dist_of_scores_by_delivery_status.png" width="800">
</p>

The distribution clearly shows that late deliveries generate significantly more low ratings, while on-time deliveries are dominated by positive reviews.

> **Business Insight:** Improving delivery reliability is likely to produce the greatest increase in customer satisfaction and review ratings.

---

# 📌 Business Question 2 — Does Shipping Cost Affect Customer Satisfaction?

### 🎯 Objective

Analyze whether higher shipping costs reduce customer satisfaction.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/5_shipping_cost_vs_satisfaction.png" width="800">
</p>

### 📖 Interpretation

Customer satisfaction gradually decreases as shipping costs increase. The sharpest decline is observed within the **Very High Shipping Cost** segment, indicating that customers perceive expensive shipping fees negatively even when products are delivered successfully.

Although shipping cost is not the sole factor influencing customer reviews, the analysis suggests that logistics pricing contributes to the overall purchasing experience.

> **Business Insight:** Optimizing shipping costs and improving shipping value perception may increase customer satisfaction.

---

# 📌 Business Question 3 — Do Expensive Orders Receive Higher Ratings?

### 🎯 Objective

Determine whether customers purchasing expensive products provide better reviews.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/6_expensive_order_vs_ratings.png" width="800">
</p>

### 📖 Interpretation

Contrary to common expectations, customer satisfaction decreases slightly as order value increases. Customers purchasing higher-value orders appear to have greater service expectations and become more sensitive to issues such as delivery delays, packaging quality, and product condition.

> **Business Insight:** Premium customers require exceptional service quality to maintain high satisfaction levels.

---

# 📌 Business Question 4 — Do Heavier Products Increase Shipping Costs?

### 🎯 Objective

Investigate the relationship between product weight and shipping cost.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/7_heavier_prods_vs_shipping_cost.png" width="800">
</p>

### 📖 Interpretation

Shipping cost increases consistently as product weight increases. Very Heavy products incur shipping costs that are more than twice those of Very Light products, demonstrating that weight is one of the primary drivers of logistics expenses.

> **Business Insight:** Packaging optimization and carrier negotiation for heavy products could substantially reduce fulfillment costs.

---

# 📌 Business Question 5 — Which Product Categories Receive the Highest Customer Ratings?

### 🎯 Objective

Compare customer satisfaction across the most popular product categories.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/8_avg_score_by_prod_category.png" width="900">
</p>

### 📖 Interpretation

Average review scores vary only moderately among product categories. Perfumery, Toys, and Sports & Leisure achieve the highest ratings, while Bed, Bath & Table and Telephony receive comparatively lower customer satisfaction scores.

The relatively small variation indicates that operational excellence plays a larger role than product category alone.

> **Business Insight:** Improving logistics and service quality is likely to have a greater impact than focusing exclusively on specific product categories.

---

# 📌 Business Question 6 — Which States Have the Highest Customer Satisfaction?

### 🎯 Objective

Evaluate regional differences in customer review scores.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/9_avg_score_by_customer_state.png" width="900">
</p>

### 📖 Interpretation

Customer satisfaction differs across Brazilian states. Amazonas, São Paulo, and Paraná report the highest average review scores, while Alagoas, Sergipe, and Pará receive comparatively lower ratings.

These regional differences likely reflect variations in delivery performance, logistics infrastructure, and service quality.

> **Business Insight:** Regions with consistently lower customer satisfaction should be prioritized for logistics improvement initiatives.

---

# 📌 Business Question 7 — Does Payment Method Influence Customer Satisfaction?

### 🎯 Objective

Determine whether payment type affects customer review scores.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/10_score_vs_payment_type.png" width="800">
</p>

### 📖 Interpretation

Average review scores remain relatively stable across all payment methods. Debit card transactions achieve the highest average score, while voucher payments receive slightly lower ratings. Overall differences remain minimal.

> **Business Insight:** Payment method has limited influence on customer satisfaction compared with operational variables such as delivery performance.

---

# 📌 Business Question 8 — Does Basket Size Affect Customer Satisfaction?

### 🎯 Objective

Analyze whether larger orders lead to different customer experiences.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/11_basket_size_analysis.png" width="800">
</p>

### 📖 Interpretation

Customer satisfaction gradually declines as basket size increases. Larger orders introduce greater logistical complexity, increasing the likelihood of packaging issues, shipment delays, or incomplete deliveries.

> **Business Insight:** Multi-item orders should receive additional operational attention to maintain customer satisfaction.

---

# 📌 Business Question 9 — Do Delayed Deliveries Generate More Negative Customer Sentiment?

### 🎯 Objective

Evaluate how delivery performance affects customer sentiment.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/12_customer_sentiment_by_delivery_status.png" width="800">
</p>

### 📖 Interpretation

Approximately **83%** of on-time deliveries receive positive reviews, whereas more than half of delayed deliveries receive negative reviews. Delivery reliability clearly dominates customer sentiment.

> **Business Insight:** Reducing late deliveries would significantly improve customer perception and brand reputation.

---

# 📌 Business Question 10 — Which Operational Factors Are Most Associated with Customer Satisfaction?

### 🎯 Objective

Identify the operational variables most strongly related to review scores.

### 📊 Visualization

<p align="center">
<img src="./databricks/eda_results/13_features_associated_with_scores.png" width="800">
</p>

### 📖 Interpretation

Delivery delay is the most influential operational factor affecting customer satisfaction, followed by order value, shipping cost, and product weight. Basket size contributes comparatively little.

The findings consistently indicate that logistics performance is the primary driver of customer experience.

> **Business Insight:** Investments in delivery optimization and logistics efficiency are expected to produce the largest improvements in customer satisfaction.

# 🎯 Feature Selection & Statistical Analysis

Before training the machine learning models, a comprehensive feature selection and statistical analysis phase was conducted to identify the variables that have the greatest influence on customer satisfaction. Rather than relying solely on model-based feature importance, multiple complementary statistical techniques were applied to evaluate both numerical and categorical variables.

Since the original review score is highly imbalanced across five classes, a new categorical target variable (**Review Sentiment**) was created to facilitate statistical hypothesis testing:

- 🔴 **Negative:** Review scores **1–2**
- 🟡 **Neutral:** Review score **3**
- 🟢 **Positive:** Review scores **4–5**

For correlation analysis, the original continuous **Average Review Score** was preserved. For hypothesis testing, the newly created **Review Sentiment** variable was used as the target.

This approach provides a more comprehensive understanding of the relationship between business features and customer satisfaction before model development.

---

## 🎯 Objectives

The Feature Selection phase was designed to:

- Identify the variables most strongly associated with customer satisfaction.
- Measure relationships between numerical features and review scores.
- Evaluate the importance of categorical variables.
- Validate business hypotheses using statistical methods.
- Remove reliance on intuition by supporting feature selection with statistical evidence.
- Build a reliable feature set for machine learning.

---

## 🔬 Applied Statistical Methods

The following statistical techniques were performed:

| Method | Purpose |
|---------|---------|
| Pearson Correlation | Measure linear relationships between numerical variables and review score |
| Spearman Correlation | Measure monotonic relationships independent of linearity |
| Chi-Square Test | Evaluate associations between categorical variables and customer sentiment |
| Cramér's V | Quantify the strength of categorical associations |
| ANOVA | Measure differences between customer sentiment groups |
| Eta Squared (η²) | Estimate effect size for categorical variables |

These complementary methods provide both statistical significance and practical importance, ensuring that selected features are supported by quantitative evidence rather than model assumptions.

---

# 📈 1. Correlation Analysis

### 🎯 Objective

Evaluate the strength of the relationship between numerical features and customer review scores.

### 📊 Visualization

<p align="center">
<img src="./databricks/fs_results/1_correlation_analysis.png" width="950">
</p>

### 📖 Interpretation

Both **Pearson** and **Spearman** correlation coefficients produced highly consistent results, indicating that the observed relationships are stable across different correlation methods.

Among all numerical variables, delivery-related features exhibited the strongest negative correlations with customer satisfaction.

The most influential variables include:

- **IS_LATE_ORDER**
- **ORDER_DELIVERY_EFFICIENCY_DAYS**
- **ORDER_SHIPPING_DAYS**
- **DELIVERY_DELAYED_DAYS**

Conversely, seasonal variables, payment installments, product dimensions, and several product-specific attributes displayed only weak correlations with review scores.

These findings suggest that logistics performance dominates customer satisfaction, while most product characteristics contribute comparatively little.

> **Key Finding:** Delivery efficiency is the strongest numerical predictor of customer satisfaction.

---

# 📊 2. Chi-Square Test

### 🎯 Objective

Measure the association between categorical features and customer review sentiment.

### 📊 Visualization

<p align="center">
<img src="./databricks/fs_results/2_chi_square_test.png" width="850">
</p>

### 📖 Interpretation

The Chi-Square analysis evaluates whether customer sentiment depends on various categorical business attributes.

Although nearly all tested variables are statistically significant, their practical associations remain relatively weak.

Among categorical variables, the strongest relationships are observed for:

- Customer City
- Customer State
- Dominant Product Category
- Most Expensive Product Category
- Order Season

Payment Type and Order Status exhibit almost no practical association with customer sentiment.

> **Key Finding:** Geographic location contributes more to customer sentiment than payment preferences.

---

# 📊 3. ANOVA Analysis

### 🎯 Objective

Measure how much variation in customer sentiment can be explained by categorical variables.

### 📊 Visualization

<p align="center">
<img src="./databricks/fs_results/3_anova_test.png" width="850">
</p>

### 📖 Interpretation

ANOVA evaluates the explanatory power of categorical variables using **Eta Squared (η²)**.

Customer City exhibits the largest effect size, although it still falls within the small-effect category. Customer State, Product Category, and Order Season explain only a small proportion of the overall variation in customer satisfaction.

Overall, categorical variables contribute considerably less than delivery-related operational variables.

> **Key Finding:** Operational performance has a substantially greater impact on customer satisfaction than categorical business attributes.

---

# ✅ Overall Findings

The statistical analysis consistently supports the conclusions obtained during the Exploratory Data Analysis.

Across all statistical methods, delivery-related variables repeatedly emerged as the most influential factors affecting customer satisfaction. Shipping efficiency, delivery delays, and logistics performance demonstrated substantially stronger relationships with review scores than product characteristics, payment methods, or seasonal variables.

These findings provided a statistically validated feature set for the machine learning phase while confirming that operational excellence—particularly reliable delivery—is the primary driver of customer satisfaction within the Olist e-commerce platform.



# 🤖 Machine Learning

After completing the exploratory analysis and statistical feature selection, the final feature dataset was used to develop a multiclass machine learning model capable of predicting customer review sentiment.

The objective was to identify customers likely to leave **Negative**, **Neutral**, or **Positive** reviews based solely on operational, logistical, and transactional information available before or during order fulfillment.

To ensure a fair comparison, multiple machine learning algorithms were trained under identical preprocessing conditions and evaluated using the same validation strategy. All experiments were tracked using **MLflow**, enabling reproducibility, experiment comparison, and model management.

---

## 🎯 Objectives

The machine learning phase was designed to:

- Predict customer review sentiment
- Compare multiple classification algorithms
- Evaluate the effect of class imbalance
- Improve minority-class prediction
- Optimize the best-performing model
- Track every experiment using MLflow
- Interpret model behavior through feature importance analysis

---

## 📊 Target Variable

Customer review scores were transformed into three sentiment categories:

| Review Score | Sentiment |
|--------------|-----------|
| 1–2 | 🔴 Negative |
| 3 | 🟡 Neutral |
| 4–5 | 🟢 Positive |

This transformation simplifies the prediction task while aligning the model with practical business applications such as customer satisfaction monitoring and early complaint detection.

---

## ⚙️ Model Development Workflow

The machine learning pipeline followed the workflow below:

```
Feature Dataset
       │
       ▼
Train/Test Split
       │
       ▼
Baseline Models
       │
       ▼
Performance Comparison
       │
       ▼
Class Imbalance Analysis
       │
       ▼
Balanced Models
       │
       ▼
Hyperparameter Tuning
       │
       ▼
Final CatBoost Model
       │
       ▼
Feature Importance Analysis
```

---

## 🧠 Evaluated Models

Five supervised classification algorithms were trained and evaluated:

- Logistic Regression
- Random Forest
- XGBoost
- LightGBM
- CatBoost

Each model was initially trained using its default configuration to establish baseline performance before applying balancing techniques and hyperparameter optimization.

---

## 📈 Evaluation Metrics

The models were evaluated using several complementary metrics:

- Accuracy
- Precision
- Recall
- Weighted F1 Score
- ROC-AUC
- Gini Coefficient
- Confusion Matrix
- Class-Level Precision, Recall and F1 Score

Using multiple evaluation metrics ensures that performance is assessed beyond overall accuracy, particularly in the presence of class imbalance.

---

# 📊 Baseline Model Comparison

### 📈 Overall Performance

<p align="center">
<img src="./databricks/ml_results/baseline_model_results.png" width="900">
</p>

### 📖 Interpretation

All tree-based algorithms produced remarkably similar overall performance, with **CatBoost** achieving the highest overall results.

CatBoost slightly outperformed the remaining models across Accuracy, Weighted F1 Score, and ROC-AUC, indicating superior ability to model nonlinear relationships within the dataset.

Consequently, CatBoost was selected as the primary candidate for further optimization.

> **Key Finding:** CatBoost achieved the strongest overall baseline performance.

---

# 📊 Class-Level Performance Analysis

Overall accuracy alone does not adequately evaluate models trained on imbalanced datasets.

The original dataset contains a substantial majority of Positive reviews, making it necessary to examine class-level performance.

### 📊 Classification Report

<p align="center">
<img src="./databricks/ml_results/catboost_class_level_performance.png" width="850">
</p>

### 📖 Interpretation

Although the baseline CatBoost model achieved excellent performance for Positive reviews, it struggled to identify Negative and Neutral customers.

The Neutral class received almost no correct predictions, demonstrating severe bias toward the dominant Positive class.

These findings indicated that overall model accuracy masked poor minority-class performance.

> **Key Finding:** High overall accuracy does not necessarily imply balanced customer sentiment prediction.

---

# ⚖️ Addressing Class Imbalance

To improve prediction of minority classes, class weighting was applied to every machine learning algorithm.

Balanced versions of all baseline models were trained using identical evaluation procedures.

---

## 📊 Baseline vs Balanced Models

<p align="center">
<img src="./databricks/ml_results/class_weighted_models_vs_baseline_models.png" width="900">
</p>

### 📖 Interpretation

Introducing class weights reduced the dominance of the Positive class and significantly improved recognition of Negative and Neutral customers.

Although overall Weighted F1 Score decreased, the balanced models demonstrated substantially fairer performance across all sentiment categories.

This represents a common trade-off in imbalanced classification, where improved minority-class detection is achieved at the expense of aggregate accuracy.

> **Key Finding:** Balanced models sacrifice overall performance to improve minority-class recognition.

---

# 📊 Balanced CatBoost Performance

<p align="center">
<img src="./databricks/ml_results/catboost_class_level_performance_weightedclass.png" width="850">
</p>

### 📖 Interpretation

The balanced CatBoost model substantially improved prediction of Negative reviews while also increasing recognition of Neutral customers.

Although Positive-class performance declined slightly, the model produced a considerably more balanced classifier suitable for practical customer satisfaction monitoring.

---

# 🚀 Hyperparameter Optimization

To recover part of the performance lost through class balancing, the balanced CatBoost model was further optimized using **Randomized Search Cross-Validation**.

The optimization process searched multiple combinations of learning rate, tree depth, regularization, and boosting parameters to identify the best-performing configuration.

---

# 📊 Tuned Balanced CatBoost

<p align="center">
<img src="./databricks/ml_results/tuned_balanced_catboost.png" width="900">
</p>

### 📖 Interpretation

Hyperparameter tuning successfully improved the overall predictive capability of the balanced CatBoost model.

Compared with the untuned balanced model:

- Overall accuracy increased.
- Weighted F1 Score improved.
- Positive-class recognition became stronger.
- Negative-class prediction remained stable.
- The Neutral class remained the most challenging category.

The final model therefore represents the best compromise between overall predictive performance and fair treatment of minority classes.

> **Key Finding:** Hyperparameter tuning partially recovered the performance lost during class balancing while preserving improved minority-class detection.

---

# 🏆 Final Model Selection

Among all evaluated models, the **Hyperparameter-Tuned Balanced CatBoost** model was selected as the final production model.

Reasons for selection include:

- Highest practical business value
- Balanced treatment of customer sentiment classes
- Strong overall predictive performance
- Improved minority-class recognition
- Robust nonlinear learning capability
- Stable performance across evaluation metrics

Although several baseline models achieved slightly higher overall accuracy, the tuned balanced CatBoost model provided a more reliable solution for identifying dissatisfied customers, making it the preferred choice for real-world deployment.

---

## ✅ Machine Learning Outcomes

The machine learning phase demonstrated that customer review sentiment can be predicted with high reliability using operational and logistics-related features alone.

The experiments further confirmed that addressing class imbalance is essential when customer dissatisfaction represents the primary business objective. While balancing techniques reduce aggregate performance metrics, they substantially improve the model's ability to detect dissatisfied customers—an outcome that is often more valuable in production environments than maximizing overall accuracy alone.

The selected **Hyperparameter-Tuned Balanced CatBoost** model therefore represents the most suitable balance between predictive performance, fairness across sentiment classes, and practical business applicability.



# ⭐ Feature Importance Analysis

Understanding **why** a machine learning model makes its predictions is just as important as achieving high predictive performance. After selecting the final **Hyperparameter-Tuned Balanced CatBoost** model, feature importance analysis was performed to identify the variables that contribute most to predicting customer review sentiment.

The analysis provides valuable business insights by highlighting which operational, logistical, and transactional factors have the greatest influence on customer satisfaction.

---

## 🎯 Objectives

The Feature Importance analysis was designed to:

- Identify the most influential predictive features.
- Improve model interpretability.
- Validate findings from the EDA and statistical analysis.
- Translate machine learning results into actionable business recommendations.

---

## 📊 Feature Importance

<p align="center">
<img src="./databricks/ml_results/feature_importance_catboost.png" width="950">
</p>

---

## 📖 Interpretation

The feature importance results reveal that **delivery-related variables dominate the prediction of customer satisfaction**, confirming the conclusions reached during both the Exploratory Data Analysis and statistical testing phases.

Among all variables, **DELIVERY_DELAYED_DAYS** is by far the most influential predictor, receiving nearly twice the importance score of the second-ranked feature. This finding demonstrates that delivery delays have the strongest impact on whether customers leave positive, neutral, or negative reviews.

Several additional logistics-related features—including **ORDER_DELIVERY_EFFICIENCY_DAYS**, **ORDER_SHIPPING_DAYS**, and **ORDER_SHIPPING_COST**—also contribute significantly to the model. Together, these variables indicate that delivery performance and operational efficiency are the primary drivers of customer experience.

Geographical attributes such as **CUSTOMER_CITY**, **CUSTOMER_LAT**, and **CUSTOMER_LNG** also appear among the most important predictors. These variables likely capture regional differences in logistics infrastructure, transportation distance, and delivery quality that are not directly represented by other operational features.

Conversely, product-specific and financial variables—including payment installments, product dimensions, total payment value, and product weight—receive considerably lower importance scores, suggesting that they play a secondary role in determining customer satisfaction.

Overall, the feature importance analysis strongly reinforces the findings obtained throughout the project: **customer satisfaction is primarily driven by logistics performance rather than product characteristics or payment behavior.**

---

## 💼 Business Impact

The feature importance analysis suggests that organizations seeking to improve customer satisfaction should prioritize:

- Reducing delivery delays.
- Improving logistics efficiency.
- Optimizing shipping operations.
- Enhancing regional delivery performance.
- Monitoring operational KPIs related to fulfillment.

Investments in these operational areas are expected to produce substantially greater improvements in customer satisfaction than changes to payment options or product attributes.

---

# 📈 MLflow Experiment Tracking

A complete **MLflow** workflow was implemented to ensure reproducible, organized, and comparable machine learning experiments throughout the project. Rather than evaluating models manually, every training run was automatically logged, enabling systematic comparison between baseline models, balanced models, and the final optimized CatBoost classifier.

MLflow significantly improved experiment management by tracking model configurations, evaluation metrics, trained models, and generated artifacts within a unified environment.

---

## 🎯 Objectives

MLflow was integrated into the project to:

- Track every machine learning experiment.
- Compare multiple algorithms objectively.
- Record hyperparameters and evaluation metrics.
- Store trained models and generated artifacts.
- Ensure experiment reproducibility.
- Support future model deployment and maintenance.

---

## 🔄 Experiment Workflow

The MLflow workflow follows the process below:

```text
Dataset
    │
    ▼
Train Model
    │
    ▼
Log Parameters
    │
    ▼
Log Evaluation Metrics
    │
    ▼
Save Model Artifact
    │
    ▼
Compare Experiments
    │
    ▼
Select Best Model
```

---

## 📊 Tracked Information

Each experiment automatically recorded:

### ⚙️ Parameters

- Model type
- Learning rate
- Tree depth
- Number of estimators
- Regularization parameters
- Class weighting configuration
- Hyperparameter tuning results

### 📈 Evaluation Metrics

- Accuracy
- Precision
- Recall
- Weighted F1 Score
- ROC-AUC
- Gini Coefficient

### 📦 Artifacts

- Trained models
- Confusion matrices
- Feature importance plots
- Performance visualizations
- Classification reports

---

## 🖼️ MLflow Experiment Dashboard

<p align="center">
<img src="./databricks/ml_results/mlflow_experiments.png" width="950">
</p>

*Replace the image above with your MLflow Experiments screenshot.*

---

## 🖼️ Model Comparison

<p align="center">
<img src="./databricks/ml_results/mlflow_compare_models.png" width="950">
</p>

*Replace the image above with your MLflow model comparison screenshot.*

---

## 📖 Benefits of MLflow

Using MLflow provides several advantages throughout the machine learning lifecycle:

- Complete experiment reproducibility.
- Automatic tracking of model parameters and metrics.
- Easy comparison of multiple algorithms.
- Centralized storage of trained models and artifacts.
- Simplified model selection for production deployment.
- Improved collaboration and maintainability.

By integrating MLflow into the workflow, the project follows modern **MLOps best practices**, making the machine learning pipeline transparent, reproducible, and scalable for future development.

---

## ✅ Outcome

MLflow enabled efficient management of all machine learning experiments performed during the project. It provided a centralized environment for comparing baseline models, evaluating balanced classifiers, tracking hyperparameter optimization, and selecting the final production model.

The combination of structured experiment tracking and comprehensive model evaluation ensures that every modeling decision is fully reproducible and supported by quantitative evidence, reflecting industry-standard practices for developing and managing machine learning solutions.



# 📊 Power BI Executive Dashboard

The final phase of the project focuses on transforming the curated **Gold Layer** datasets into an interactive executive dashboard using **Power BI**. The dashboard connects directly to Snowflake and provides business stakeholders with real-time insights into sales performance, customer satisfaction, logistics efficiency, and revenue distribution.

Rather than presenting isolated visualizations, the dashboard was designed as an executive decision-support tool that enables users to monitor key business metrics, identify operational bottlenecks, and explore customer behavior through interactive filtering and drill-down capabilities.

---

## 🎯 Objectives

The Power BI dashboard was designed to:

- Monitor overall business performance.
- Track customer satisfaction metrics.
- Analyze logistics and delivery efficiency.
- Identify high-performing product categories.
- Discover regional sales and customer trends.
- Support executive decision-making through interactive analytics.

---

## 🖼️ Executive Dashboard

<p align="center">
<img src="./powerbi/dashboard_images/executive_dashboard.png" width="1000">
</p>

*Executive Dashboard Overview*

---

## 📈 Dashboard KPIs

The dashboard presents six executive-level Key Performance Indicators (KPIs):

- 💰 **Total Revenue**
- 📦 **Total Orders**
- 🛒 **Average Order Value**
- ⭐ **Average Review Score**
- 😊 **Satisfied Customers (%)**
- 🚚 **Average Delivery Time**

Each KPI includes a sparkline to visualize historical trends and provide immediate insight into business performance over time.

---

## 📊 Business Visualizations

The dashboard answers key business questions through interactive visualizations:

| Visualization | Business Purpose |
|---------------|------------------|
| KPI Cards with Sparklines | Monitor overall business performance |
| Revenue vs Review Score Trend | Compare financial performance and customer satisfaction over time |
| Pareto Analysis | Identify product categories contributing the largest share of revenue |
| Scatter Plot | Analyze the relationship between delivery performance and customer satisfaction across states |
| Gauge Chart | Track on-time delivery performance against business targets |
| Treemap | Visualize revenue distribution across customer states |
| Smart Narrative | Automatically summarize key business insights |

---

## 🎛️ Interactive Features

The dashboard supports interactive business exploration through dynamic filters and slicers.

Users can analyze results by:

- Customer State
- Product Category
- Order Date
- Delivery Status
- Payment Type
- Review Sentiment

Selecting any element automatically filters every visualization, allowing business users to perform ad hoc analysis without writing SQL queries.

---

## 📌 Business Questions Answered

The executive dashboard enables stakeholders to quickly answer questions such as:

- Which product categories generate the highest revenue?
- How has customer satisfaction changed over time?
- Which states generate the highest sales?
- How does delivery performance influence customer reviews?
- Is the company meeting its on-time delivery targets?
- What operational metrics require immediate attention?

---

## 🌐 Interactive Dashboard

The complete interactive dashboard is publicly available through Power BI Service.

🔗 **Power BI Dashboard**

**https://app.powerbi.com/view?r=eyJrIjoiNDVjNDk3NDAtOTFlOS00ZDFkLThmNDctZmNmODRjNjBjN2FkIiwidCI6Ijg1NjAyOTA4LWUxNWItNDNiYS05MTQ4LTM4YmM3NzNhODE2ZSIsImMiOjl9**

---

## 💼 Business Value

The dashboard transforms complex transactional data into clear, actionable business insights that can support strategic and operational decision-making.

Key benefits include:

- Executive-level performance monitoring.
- Customer satisfaction tracking.
- Revenue and sales analysis.
- Logistics performance evaluation.
- Regional business comparisons.
- Interactive self-service analytics.
- Data-driven operational decision support.

By combining the curated Gold Layer in Snowflake with interactive Power BI visualizations, the project delivers a complete business intelligence solution that bridges modern data engineering with executive analytics.



# 🎯 Project Outcomes

This project demonstrates the complete lifecycle of a modern cloud-native analytics platform, transforming raw transactional data into actionable business intelligence and predictive machine learning models. By integrating cloud infrastructure, automated data engineering pipelines, statistical analysis, machine learning, and interactive dashboards, the solution follows industry-standard practices used in enterprise data platforms.

The project not only focuses on building accurate predictive models but also emphasizes data quality, reproducibility, scalability, and business interpretability, ensuring that analytical results can support real-world decision-making.

---

## 🏆 Key Achievements

Throughout this project, the following milestones were successfully accomplished:

- ✅ Designed and implemented an end-to-end cloud-native data platform.
- ✅ Built a secure data ingestion pipeline using **AWS S3**, **IAM**, and **Snowflake Storage Integration**.
- ✅ Implemented a **Medallion Architecture (Bronze → Silver → Gold)** in Snowflake.
- ✅ Developed modular ELT pipelines using **dbt**.
- ✅ Automated data quality validation through dbt testing.
- ✅ Generated interactive documentation and data lineage using dbt Docs.
- ✅ Conducted comprehensive Exploratory Data Analysis (EDA).
- ✅ Answered multiple business-driven analytical questions.
- ✅ Applied statistical hypothesis testing for feature selection.
- ✅ Trained and evaluated multiple machine learning models.
- ✅ Addressed class imbalance using weighted learning techniques.
- ✅ Optimized the best-performing model through hyperparameter tuning.
- ✅ Tracked every experiment using **MLflow**.
- ✅ Interpreted model predictions through feature importance analysis.
- ✅ Built an interactive executive dashboard in **Power BI**.
- ✅ Generated business insights and operational recommendations based on data.

---

## 💡 Key Business Findings

The analytical results consistently demonstrate that **operational performance is the primary driver of customer satisfaction**.

The most important insights include:

- 🚚 Delivery delays have the greatest negative impact on customer review scores.
- 📦 Logistics efficiency is more influential than product characteristics or payment methods.
- 💰 High shipping costs are associated with lower customer satisfaction.
- 🛒 Larger and more complex orders tend to receive lower ratings.
- 🌎 Geographic location influences customer experience, indicating regional operational differences.
- 🤖 Delivery-related variables are the strongest predictors of customer review sentiment.

These findings suggest that investments in logistics optimization and delivery reliability are likely to produce the greatest improvements in customer satisfaction.

---

## 🧰 Skills Demonstrated

This project demonstrates practical experience across multiple domains of modern data engineering and analytics.

| Domain | Technologies & Skills |
|---------|-----------------------|
| Cloud Computing | AWS S3, IAM |
| Cloud Data Warehouse | Snowflake |
| Data Engineering | ELT Pipelines, Medallion Architecture, dbt |
| SQL | Snowflake SQL |
| Data Quality | dbt Tests, Data Validation, Documentation |
| Data Analysis | Exploratory Data Analysis (EDA), Statistical Analysis |
| Statistics | Correlation Analysis, Chi-Square, ANOVA |
| Machine Learning | Scikit-learn, CatBoost, XGBoost, LightGBM, Random Forest, Logistic Regression |
| MLOps | MLflow Experiment Tracking |
| Data Visualization | Matplotlib, Power BI |
| Programming | Python |
| Version Control | Git, GitHub |

---

## 🚀 Future Improvements

Potential enhancements for future iterations of the project include:

- Deploy the final machine learning model as a REST API using FastAPI.
- Containerize the solution with Docker.
- Automate pipeline execution using Apache Airflow.
- Implement real-time ingestion with Snowpipe.
- Integrate CI/CD pipelines using GitHub Actions.
- Add SHAP values for advanced model explainability.
- Implement model monitoring and drift detection.
- Extend the architecture with a Feature Store for reusable machine learning features.
- Support incremental dbt models for large-scale production datasets.

---

## 🙏 Acknowledgements

- **Dataset:** Brazilian Olist E-Commerce Public Dataset
- **Cloud Platform:** AWS
- **Data Warehouse:** Snowflake
- **Transformation Framework:** dbt
- **Analytics & Machine Learning:** Databricks
- **Experiment Tracking:** MLflow
- **Business Intelligence:** Power BI

---

## ⭐ Support

If you found this project interesting or useful, consider giving the repository a ⭐ on GitHub.

Feedback, suggestions, and contributions are always welcome.



