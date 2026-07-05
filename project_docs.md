# Olist E-Commerce Data Engineering Project

I have completed the following steps in the project.

**AWS S3 and Snowflake Integration:**

1. Created S3 bucket `olist-dataset-vasifasadov` in AWS Console.
2. Created IAM role `SnowflakeOlistRole` with the least privilege principle and attached that policy `SnowflakeOlistReadOnlyPolicy` to the role.
3. Created a Snowflake stage `olist_stage` that points to the S3 bucket `olist-dataset-vasifasadov`. 
4. Created a Snowflake Warehouse `olist_wh` with minimum size and auto-suspend enabled to optimize costs.
5. Created a Snowflake database `olist_db` and medallion architecture with `Bronze`, `Silver`, and `Gold` layers - schemas to organize the data.
6. Adjusted Trust Relationship of the IAM role `SnowflakeOlistRole` to allow Snowflake to assume the role.
7. Retrieved the ARN of the IAM role `SnowflakeOlistRole` and used it to create an external stage in Snowflake.
8. Copied the External ID and AWS User ARN from the Snowflake stage creation output and used them to configure the IAM role trust relationship.
9. Tested the connection between Snowflake and S3 by executing a simple query to list files in the S3 bucket using the Snowflake stage.
10. Verified that the Snowflake stage can access the S3 bucket and read files by executing a `LIST` command in Snowflake.
11. Created a file format in Snowflake to define the structure of the data files stored in S3. As we will store the files in Bronze layer, all columns are stored as `VARCHAR` to accommodate any data type and avoid schema evolution issues.
12. Created Snowflake tables in the Bronze layer to store the raw data from S3. The table schema matches the file format defined earlier.
13. Loaded all tables from the S3 bucket into the corresponding Bronze layer tables in Snowflake using the `COPY INTO` command.
14. Verified that the data has been successfully loaded into the Bronze layer tables by executing `SELECT` queries on each table and checking the row counts and sample data.
15. Eventually, data is successfully loaded into the Bronze layer tables in Snowflake, and the integration between AWS S3 and Snowflake is complete.

**Snowflake Medallion Archictecture Implementation with dbt:**

1. Installed dbt-core and dbt-snowflake packages in the local environment. 
2. Created profiles.yml file in the `~/.dbt` directory to configure the connection to Snowflake using the credentials and connection details.
3. I created a new dbt project - folder `olist-dbt` inside the main project directory. In that folder, I initialized a new dbt project using the `dbt init` command and set up the project structure.
4. Inside the `olist-dbt` folder, I created the necessary directories and files for the dbt project, including the `models`, `macros`, `seeds` and `tests` directories.
5. I created `dbt_project.yml` file to define the project configuration, including the project name, version, and model configurations. This file also specifies the default schema for the models and the materialization strategy (e.g., table, view, incremental). As a data engineer, I have chosen to use the `table` materialization strategy for the Bronze layer models, `view` materialization strategy for the Silver layer models, and `table` materialization strategy for the Gold layer models to optimize performance and storage. 
6. The `models/staging` directory contains the SQL files that define the staging models for each table in the Bronze layer. These models are responsible for transforming the raw data from the Bronze layer into a more structured format suitable for analysis. It clears the data, renames columns, and applies any necessary transformations to prepare the data for further processing in the Silver layer. The resulted staging models are materialized as views and then sent to the Silver layer in Snowflake.
7. The `models/marts` directory contains the SQL files that define the mart models for each table in the Silver layer. These models are responsible for aggregating and summarizing the data from the staging models into a more analytical format suitable for reporting and analysis. The resulted mart models are materialized as tables and then sent to the Gold layer in Snowflake. These tables will be a single source of truth for the business users and will be used for reporting and analysis.
8. In both the staging and mart models,  I created dbt tests to validate the data quality and integrity of the models. These tests check the relations, uniqueness, and nullability of the columns in the models to ensure that the data is accurate and reliable. 
9. Besides the Medallion architecture implementation, I also created ML schema. I created the aggregated mart dataset which will be used for machine learning purposes. The dataset is created by joining the necessary tables from the Silver layer and applying any necessary transformations to prepare the data for machine learning. The resulted dataset is materialized as a table in the Gold layer in Snowflake, which will be used for training and testing machine learning models.
10. At the end, I ran the dbt models using the `dbt run` command to execute the transformations and load the data into the Silver and Gold layers in Snowflake. I also ran the dbt tests using the `dbt test` command to validate the data quality and integrity of the models. The dbt run and test commands were executed successfully, and the data was transformed and loaded into the Silver and Gold layers in Snowflake with high quality and integrity.
11. Finally, by using `dbt docs generate` and `dbt docs serve` commands, I generated and served the dbt documentation for the project. The documentation provides a comprehensive overview of the dbt models, their relationships, and the data lineage, making it easier for stakeholders to understand the data transformations and dependencies in the project. You can access the dbt documentation and see the data lineage and model relationships by visiting the following link: [dbt Documentation](http://localhost:8080) (Note: This link is accessible only when the dbt docs server is running locally).


**EDA, Data Analysis and Machine Learning in Databricks**

1. I directly created a Serverless Databricks workspace.  
2. I created a folder in the Databricks workspace to organize the project files and notebooks. The folder is named `olist_project` and contains subfolders for data, notebooks, and results. `Olist Cloud Project` is the main folder that contains all the project files and notebooks. Inside that folder, I created 3 notebooks: `01_EDA`, `02_Feature_Selection`, and `03_Machine_Learning`. Each notebook is dedicated to a specific task in the project, allowing for better organization and separation of concerns.
3. In the `01_EDA` notebook, I performed exploratory data analysis (EDA) on the dataset to understand its structure, quality, and characteristics. I used various visualization techniques and statistical methods to analyze the data and identify any patterns, trends, or anomalies. The EDA process helped me gain insights into the dataset and informed the subsequent steps in the project. I also answered the following business questions during the EDA process:

**1. Do delayed deliveries reduce review scores?**

![](./databricks/eda_results/q1_impact_of_delivery_delay.png)

According to the results, the average review score for orders delivered on time is 4.3, while the average review score for orders delivered late is 2.57. This indicates that delayed deliveries have a negative impact on customer review scores, as customers tend to give lower ratings when their orders are not delivered on time.

I also checked the distribution of review scores by delivery status (on-time vs late) and found that the distribution of review scores for late deliveries is skewed towards lower ratings, while the distribution for on-time deliveries is more upwards. This further supports the conclusion that delayed deliveries reduce review scores.

![](./databricks/eda_results/4_dist_of_scores_by_delivery_status.png)

**2. Does shipping cost affect customer satisfaction?**

![](./databricks/eda_results/5_shipping_cost_vs_satisfaction.png)

According to the results, customer satisfaction gradually decreases as shipping costs increase, with the sharpest decline observed in the **Very High** shipping cost segment. This suggests that customers are more likely to leave lower review scores when they perceive shipping fees as expensive, highlighting shipping cost as an important factor influencing the overall customer experience.

**3. Do expensive orders receive higher ratings?**

![](./databricks/eda_results/6_expensive_order_vs_ratings.png)

Average review scores show a slight downward trend as order value increases, with the most expensive orders receiving the lowest ratings. This suggests that customers with higher-value purchases tend to have greater expectations, making them more sensitive to issues such as delivery quality, product condition, or overall service experience.

**4. Do heavier products receive lower ratings?**

![](./databricks/eda_results/7_heavier_prods_vs_shipping_cost.png)


The results show a clear positive relationship between product weight and shipping cost. Average shipping cost increases steadily from **16.63** for **Very Light** products to **17.87** for **Light**, **19.97** for **Medium**, and **22.02** for **Heavy** products. The most significant increase occurs for the **Very Heavy** category, where the average shipping cost rises sharply to **38.16**, nearly **2.3 times** higher than that of Very Light products.

This trend indicates that product weight is a major driver of logistics expenses. The substantial cost increase for very heavy products suggests that transportation, handling, and delivery become considerably more expensive as weight increases. From a business perspective, optimizing packaging, negotiating carrier rates, or offering alternative shipping options for heavy products could help reduce fulfillment costs while maintaining customer satisfaction.


**5. Do certain product categories receive better reviews?**

![](./databricks/eda_results/8_avg_score_by_prod_category.png)

Average review scores vary only modestly across the top 15 product categories, ranging from **4.00** to **4.26**. **Perfumery (4.26)**, **Toys (4.25)**, and **Sports & Leisure (4.24)** achieve the highest customer satisfaction, while **Bed, Bath & Table (4.00)** and **Telephony (4.06)** receive the lowest ratings. Although the differences are relatively small, they suggest that customer satisfaction is influenced not only by product category but also by factors such as product quality, packaging, and delivery experience.

**6. Do some states consistently give lower ratings?**

![](./databricks/eda_results/9_avg_score_by_customer_state.png)

Average customer satisfaction varies moderately across Brazilian states, with review scores ranging from **3.85** to **4.25**. **Amazonas (AM)** and **São Paulo (SP)** record the highest average ratings (**4.25**), followed closely by **Paraná (PR)** at **4.24**. In contrast, **Alagoas (AL)** (**3.85**), **Sergipe (SE)** (**3.90**), and **Pará (PA)** (**3.91**) receive the lowest ratings. These regional differences suggest that delivery efficiency, logistics infrastructure, and service quality may vary by location, indicating opportunities for targeted operational improvements in lower-performing states.


**7. Does payment type affect review score?**

![](./databricks/eda_results/10_score_vs_payment_type.png)

Customer satisfaction remains relatively consistent across payment methods, with average review scores ranging from **4.09** to **4.25**. **Debit card** payments receive the highest average rating (**4.25**), while **voucher** payments have the lowest (**4.09**). Both **credit card** and **boleto** transactions achieve identical average scores (**4.16**). The relatively small differences suggest that payment method has only a limited influence on customer satisfaction, with operational factors such as delivery performance and product quality likely playing a more significant role.


**8. Does order size affect review score?**

![](./databricks/eda_results/11_basket_size_analysis.png)

Customer satisfaction declines noticeably as basket size increases. Orders containing **one product** achieve the highest average review score (**4.18**), while orders with **two**, **three**, and **four** products receive progressively lower ratings of **3.38**, **3.31**, and **3.18**, respectively. This trend suggests that larger orders may introduce greater logistical complexity, such as multiple items, packaging issues, or partial deliveries, increasing the likelihood of customer dissatisfaction. Optimizing fulfillment processes for multi-item orders could help improve the customer experience.

**9. Do customers receiving orders late write more negative reviews?**

![](./databricks/eda_results/12_customer_sentiment_by_delivery_status.png)

Delivery status has a substantial impact on customer sentiment. For **on-time deliveries**, approximately **83%** of reviews are positive, while only about **9%** are negative. In contrast, **delayed deliveries** generate a majority of **negative reviews (around 54%)**, with positive reviews dropping to roughly **35%**. This highlights timely delivery as one of the strongest drivers of customer satisfaction, emphasizing the importance of reliable logistics and accurate delivery estimates to maintain a positive customer experience.

**10. Which features appear most associated with customer satisfaction?**

![](./databricks/eda_results/13_features_associated_with_scores.png)

Among the analyzed operational factors, **delivery delay** has the strongest influence on customer satisfaction, with a relative importance score of **0.316**. It is followed by **order value (0.248)**, **shipping cost (0.229)**, and **product weight (0.190)**. In contrast, **basket size** contributes very little (**0.017**), indicating that the number of products in an order has minimal predictive value compared with logistics-related factors. These findings suggest that improving delivery performance and optimizing shipping operations are likely to have the greatest impact on increasing customer satisfaction.


After completing the EDA and answering the business questions, I created a cleaned dataset for machine learning purposes. I dropped unnecessary columns, handled missing values, and performed data cleaning and preprocessing to prepare the dataset for further analysis and modeling. I stored the cleaned dataset in the Databricks catalog with the name `ml_review_prediction_dataset_clean`. 

4. In the `02_Feature_Selection` notebook, I performed Hypothesis Testing and Feature Selection to identify the most relevant features for predicting customer review scores. I used statistical tests and feature importance techniques to evaluate the significance of each feature and its impact on the target variable. Based on the results, I selected the most important features for building the machine learning model.  In order to apply all tests, I created a new column which groups the review scores into three categories: negative (1-2), neutral (3), and positive (4-5). This new column is used as the target variable for the machine learning model. For correlation analysis, I used `average_review_score` as the target variable, which is a continuous variable. For the other tests, I used the newly created categorical column as the target variable. The selected features are then used to train and evaluate the machine learning models in the next step. All results and interpretations are given below:

**1.Correlation Analysis:**

![](./databricks/fs_results/1_correlation_analysis.png/)

The correlation analysis provides valuable insights into which numerical features are most strongly associated with customer satisfaction, measured by the **Average Review Score**. Both **Pearson** (linear relationship) and **Spearman** (monotonic relationship) correlation coefficients produce highly consistent results, indicating that the observed relationships are stable regardless of the correlation method. Most variables exhibit statistically significant correlations (***p < 0.001***), although the majority of coefficients remain relatively weak, suggesting that customer satisfaction is influenced by multiple interacting factors rather than a single dominant variable.

The strongest negative correlation is observed for **IS_LATE_ORDER** (**Pearson = -0.37**, **Spearman = -0.29**), confirming that late deliveries have the greatest negative impact on customer satisfaction. Closely following are **ORDER_DELIVERY_EFFICIENCY_DAYS** (**-0.33**, **-0.23**), **ORDER_SHIPPING_DAYS** (**-0.30**, **-0.20**), and **DELIVERY_DELAYED_DAYS** (**-0.27**, **-0.18**). These findings consistently demonstrate that delivery speed and logistics efficiency are the primary operational drivers of positive customer reviews. As delivery time increases or orders arrive later than expected, customer satisfaction declines substantially.

Several order-related characteristics show weaker but still meaningful negative relationships. **TOTAL_ORDER_VOLUME (-0.12)**, **TOTAL_SELLERS (-0.12)**, **TOTAL_PRODUCTS (-0.11)**, and **ORDER_SHIPPING_COST (-0.09)** suggest that larger, more complex, or more expensive-to-ship orders are associated with slightly lower review scores. This may reflect increased fulfillment complexity, higher customer expectations, or a greater likelihood of delivery and packaging issues. Similarly, product diversity (**DISTINCT_PRODUCT_CATEGORIES = -0.07**) shows a modest negative relationship, indicating that orders containing multiple product categories may be more challenging to fulfill successfully.

In contrast, temporal variables such as **ORDER_QUARTER**, **ORDER_DAY_OF_YEAR**, **ORDER_MONTH_NUMBER**, and **ORDER_SEMESTER** display only very weak positive correlations (approximately **0.03–0.04**), suggesting that seasonal effects have little influence on customer satisfaction. Likewise, product-specific attributes—including **product weight**, **product volume**, **photo quantity**, **payment installments**, and **average item value**—have correlations close to zero, indicating minimal direct linear relationships with review scores.

Overall, the correlation analysis highlights that **logistics performance dominates all other numerical factors affecting customer satisfaction**. Delivery punctuality, shipping duration, and operational efficiency consistently exhibit the strongest relationships with review scores, whereas product characteristics and seasonal variables contribute relatively little. These findings suggest that investments in improving delivery reliability, reducing transit times, and optimizing fulfillment operations are likely to generate the greatest improvements in customer satisfaction. Additionally, the generally modest magnitude of the correlations indicates that customer reviews are shaped by a combination of operational, behavioral, and service-related factors, reinforcing the need for multivariate machine learning models to capture these complex interactions more effectively than simple pairwise correlations.

**2. Chi-Square Test:**

![](./databricks/fs_results/2_chi_square_test.png)

The Chi-Square test evaluates the association between categorical features and **review sentiment** using **Cramér's V**. Although all measured associations are statistically significant, their strengths remain **negligible** (all **Cramér's V < 0.10**), indicating that no categorical variable alone strongly explains customer sentiment. Among the evaluated features, **CUSTOMER_CITY (0.070)** exhibits the strongest association, followed by **CUSTOMER_STATE (0.063)**, **DOMINANT_PRODUCT_CATEGORY_ENGLISH (0.059)**, **MOST_EXPENSIVE_PRODUCT_CATEGORY_ENGLISH (0.058)**, and **ORDER_SEASON (0.050)**. In contrast, **ORDER_STATUS (0.013)** and **PAYMENT_TYPE (0.010)** show almost no association with review sentiment. Overall, these findings suggest that customer sentiment is only weakly influenced by individual categorical variables and is more likely determined by a combination of multiple operational and behavioral factors rather than any single categorical attribute.


**3. ANOVA Test:**

![](./databricks/fs_results/3_anova_test.png)

The ANOVA analysis measures how much variance in **review sentiment** is explained by each categorical feature using the **Eta Squared (η²)** effect size. Overall, the results indicate that all evaluated categorical variables have **small or negligible effects** on customer satisfaction. **CUSTOMER_CITY** exhibits the largest effect (**η² = 0.051**), approaching the upper limit of the *small* effect size category, suggesting that geographic location contributes modestly to differences in customer reviews. **CUSTOMER_STATE (0.008)**, **DOMINANT_PRODUCT_CATEGORY_ENGLISH (0.008)**, **MOST_EXPENSIVE_PRODUCT_CATEGORY_ENGLISH (0.008)**, and **ORDER_SEASON (0.006)** explain less than 1% of the variance individually, while **ORDER_STATUS** and **PAYMENT_TYPE** have virtually **no measurable effect (η² ≈ 0)**. These findings indicate that although some categorical features are statistically significant, their practical impact on customer satisfaction is limited. Consequently, customer reviews are more strongly influenced by operational variables—particularly delivery performance and logistics efficiency—than by individual categorical attributes alone.


**Machine Learning Model Building and Evaluation:**

In the `03_Machine_Learning` notebook, I built and evaluated machine learning models to predict customer review scores based on the selected features. In the EDA stage, I grouped the review scores into three categories: negative (1-2), neutral (3), and positive (4-5) to simplify the prediction task. I used various classification algorithms, including Logistic Regression, Random Forest, and XGBoost, LightGBM and CatBoost, to train the models on the cleaned dataset. I evaluated the models using metrics such as accuracy, precision, recall, and F1-score to determine their performance. After comparing the results, I selected the best-performing model for deployment and further analysis. In order to track the results of the machine learning experiments, I used MLflow to log the model parameters, metrics, and artifacts. This allowed me to keep track of the different models and their performance, making it easier to compare and select the best model for deployment. The final selected model is then saved and registered in the Databricks Model Registry for future use and deployment. All results and key findings are given below:

1. Logistic Regression baseline model is trained and tested. 

| Logistic Regression Results |
|----------------------------------------|
| Accuracy       : 0.8145                |
| Precision      : 0.7343                |
| Recall         : 0.8145                |
| F1 Score       : 0.7636                |
| ROC AUC        : 0.7005                |
| Gini           : 0.4010                |

2.  Random Forest baseline model is trained and tested.

| Random Forest Results |
|----------------------------------|
| Accuracy       : 0.8215          |
| Precision      : 0.7480          |
| Recall         : 0.8215          |
| F1 Score       : 0.7677          |
| ROC AUC        : 0.7093          |
| Gini           : 0.4186          |


3. XGBoost baseline model is trained and tested.

| XGBoost Training Completed |
|----------------------------|
| Accuracy       : 0.8222    |
| Precision      : 0.7466    |
| Recall         : 0.8222    |
| F1 Score       : 0.7707    |
| ROC AUC        : 0.7113    |
| Gini           : 0.4227    |

4. LigtGBM baseline model is trained and tested.

| LightGBM Training Completed |
|-----------------------------|
| Accuracy       : 0.8220     |
| Precision      : 0.7581     |
| Recall         : 0.8220     |
| F1 Score       : 0.7708     |
| ROC AUC        : 0.7085     |
| Gini           : 0.4170     |


5. CatBoost baseline model is trained and tested.

| CatBoost Training Completed |
|-----------------------------|
| Accuracy       : 0.8223     |
| Precision      : 0.7466     |
| Recall         : 0.8223     |
| F1 Score       : 0.7706     |
| ROC AUC        : 0.7141     |
| Gini           : 0.4282     |


Initial baseline model comparison visual: 

![](./databricks/ml_results/baseline_model_results.png)

According to the results, the CatBoost model achieved the highest accuracy of **0.8223**, followed closely by XGBoost (**0.8222**) and LightGBM (**0.8220**). The Random Forest model also performed well with an accuracy of **0.8215**, while the Logistic Regression model had the lowest accuracy of **0.8145**. In terms of precision, recall, and F1 score, the CatBoost model consistently outperformed the other models, indicating its ability to balance both false positives and false negatives effectively. The ROC AUC and Gini coefficients further support the superior performance of the CatBoost model, making it the best choice for predicting customer review scores in this project.

However, we should check the class-level performance of the models to ensure that they are not biased towards the majority class. Because almost 70% of the reviews are positive, we need to evaluate the models' performance on the negative and neutral classes as well.  

Class-level performance comparison:

| ============================================================ |
|--------------------------------------------------------------|
| CatBoost - Detailed Classification Report                    |
| ============================================================ |
| precision    recall  f1-score   support                      |
|                                                              |
| Negative       0.72      0.35      0.47      2401            |
| Neutral       0.00      0.00      0.00      1561             |
| Positive       0.83      0.99      0.90     14869            |
|                                                              |
| accuracy                           0.82     18831            |
| macro avg       0.52      0.44      0.46     18831           |
| weighted avg       0.75      0.82      0.77     18831        |



![](./databricks/ml_results/catboost_class_level_performance.png)

According to the class-level performance results, the CatBoost model performs well on the positive class, achieving a high precision of **0.83** and recall of **0.99**, resulting in an F1-score of **0.90**. However, the model struggles with the negative and neutral classes, particularly the neutral class, which has a precision, recall, and F1-score of **0.00**. This indicates that the model is biased towards predicting positive reviews, likely due to the class imbalance in the dataset.

In order to solve this issue, I applied class weighting to all baseline models and retrained them. The class weighting technique assigns higher weights to the minority classes (negative and neutral) during training, which helps the model learn to recognize and predict these classes more effectively. After applying class weighting, I evaluated the models again and compared their performance with the baseline models.

![](./databricks/ml_results/class_weighted_models_vs_baseline_models.png)

This comparison evaluates the effect of applying **class weights** to address the class imbalance problem in the review sentiment dataset. The baseline models consistently achieve higher **Weighted F1 Scores**, with **LightGBM**, **XGBoost**, **CatBoost**, and **Random Forest** all scoring around **0.77–0.78**, while **Logistic Regression** performs similarly. After introducing class weights, model performance decreases across all tree-based algorithms. **Balanced Random Forest** remains the strongest balanced model with a Weighted F1 Score of approximately **0.76**, whereas **Balanced XGBoost**, **Balanced LightGBM**, and **Balanced CatBoost** fall further to around **0.68–0.71**.

Although the balanced models achieve lower overall performance, this outcome is expected. Class weighting shifts the learning process to place greater emphasis on minority classes, often sacrificing overall accuracy and Weighted F1 Score to improve recall and F1 performance for underrepresented classes. Therefore, model selection should not rely solely on overall metrics. Instead, confusion matrices and per-class precision, recall, and F1 scores should also be evaluated to determine whether the improved recognition of minority classes justifies the reduction in aggregate performance. This trade-off is common in imbalanced classification problems and should be considered when selecting the final production model.

I checked the class-level performance of the balanced models and found that they performed better on the negative and neutral classes compared to the baseline models. However, the overall performance of the balanced models was lower than the baseline models, as expected.

![](./databricks/ml_results/catboost_class_level_performance_weightedclass.png)

| ============================================================ |
|--------------------------------------------------------------|
| CatBoost (Balanced) - Detailed Classification Report         |
| ============================================================ |
| precision    recall  f1-score   support                      |
|                                                              |
| Negative       0.42      0.52      0.46      2401            |
| Neutral       0.11      0.29      0.16      1561             |
| Positive       0.87      0.70      0.77     14869            |
|                                                              |
| accuracy                           0.64     18831            |
| macro avg       0.47      0.50      0.47     18831           |
| weighted avg       0.75      0.64      0.68     18831        |


The normalized confusion matrix of the **balanced CatBoost model** demonstrates the impact of class weighting on minority-class prediction. The model correctly classifies **51.56%** of **Negative** reviews and **28.89%** of **Neutral** reviews, while achieving its best performance on the majority **Positive** class with **69.68%** correct predictions. Compared to the baseline model, recognition of the **Negative** and **Neutral** classes improves, confirming that class weighting successfully reduces the bias toward the dominant Positive class.

However, the confusion matrix also highlights the trade-off introduced by balancing. Approximately **30.82%** of actual Negative reviews and **53.94%** of Neutral reviews are still misclassified as **Positive**, indicating that the Positive class remains difficult to separate from the minority classes. Likewise, **20.65%** of Positive reviews are predicted as Neutral. These results explain why the balanced model achieves a lower overall Weighted F1 Score while providing better representation of underrepresented classes. In practical applications where identifying dissatisfied customers is more important than maximizing overall accuracy, this trade-off may be preferable, as correctly detecting Negative and Neutral reviews enables earlier intervention and more targeted customer service actions.

In order to increase the performance of the models, I applied hyperparameter tuning to the best-performing model, which is CatBoost. I used Randomized Search Cross-Validation to find the optimal hyperparameters for the CatBoost model.  The best parameters are then used to train the final catboost model. 

| Metrics for Best Tuned Model: |
|-------------------------------|
| Accuracy       : 0.6654       |
| Precision      : 0.7447       |
| Recall         : 0.6654       |
| F1 Score       : 0.6985       |
| ROC AUC        : 0.7031       |
| Gini           : 0.4063       |


![](./databricks/ml_results/tuned_balanced_catboost.png)


| ============================================================ |
|--------------------------------------------------------------|
| Tuned Balanced CatBoost - Detailed Classification Report     |
| ============================================================ |
| precision    recall  f1-score   support                      |
|                                                              |
| Negative       0.41      0.52      0.46      2401            |
| Neutral       0.11      0.22      0.15      1561             |
| Positive       0.86      0.74      0.79     14869            |
|                                                              |
| accuracy                           0.67     18831            |
| macro avg       0.46      0.49      0.47     18831           |
| weighted avg       0.74      0.67      0.70     18831        |



The **hyperparameter-tuned balanced CatBoost** model demonstrates a more effective balance between overall performance and minority-class recognition than both the **baseline CatBoost** and the **untuned balanced CatBoost** models. Compared with the untuned balanced model, the correctly classified **Negative** reviews increase slightly from **51.56%** to **52.06%**, while misclassification of Negative reviews as **Neutral** decreases from **17.62%** to **14.74%**. Most notably, the model improves prediction of the majority **Positive** class from **69.68%** to **73.51%**, while reducing Positive reviews incorrectly classified as **Neutral** from **20.65%** to **16.51%**. These improvements indicate that hyperparameter tuning successfully increased the model's ability to distinguish between Positive and Neutral reviews.

However, this improvement comes with a trade-off. The correct classification rate for the **Neutral** class decreases from **28.89%** to **22.49%**, while a larger proportion of Neutral reviews (**58.23%**) are now predicted as Positive compared with the untuned balanced model (**53.94%**). This suggests that the optimization process favored overall predictive performance and better separation of the dominant Positive class, at the expense of the already difficult-to-learn Neutral class.

Compared with the original **baseline CatBoost**, the tuned balanced model still provides a substantially fairer treatment of minority classes, particularly the **Negative** class, which was heavily underrepresented without class balancing. Although the baseline model achieved a higher overall Weighted F1 Score, it exhibited stronger bias toward predicting the majority Positive class. Introducing class weights reduced this bias, and subsequent hyperparameter tuning recovered part of the performance lost during balancing while preserving improved Negative class detection.

Overall, the final tuned balanced CatBoost represents the best compromise among the evaluated models. It maintains the benefits of class balancing by improving minority-class recognition, while hyperparameter optimization enhances overall classification accuracy and substantially strengthens Positive class prediction. The remaining challenge is the **Neutral** class, whose overlap with Positive reviews continues to limit classification performance. This suggests that further improvements may require richer feature engineering, additional textual review features, or more advanced imbalance handling techniques rather than additional model tuning alone.


**Feature Importance Analysis:**

I used Catboost model to analyze the feature importance and identify the most influential features in predicting customer review scores. The feature importance analysis provides insights into which factors have the greatest impact on customer satisfaction and can inform business decisions and strategies to improve the overall customer experience.

![](./databricks/ml_results/feature_importance_catboost.png)

**Interpretation:**
The feature importance analysis of the **hyperparameter-tuned balanced CatBoost** model reveals that **delivery-related variables are the strongest predictors of customer sentiment**, confirming the findings from the earlier correlation and statistical analyses. **DELIVERY_DELAYED_DAYS** is by far the most influential feature, receiving an importance score of approximately **11**, nearly twice that of the second-ranked feature. This indicates that delivery delays have the greatest impact on whether customers leave positive, neutral, or negative reviews.

The next most important features include **AVG_PRODUCT_DENSITY_G_CM3**, **ORDER_DELIVERY_EFFICIENCY_DAYS**, **CUSTOMER_CITY**, **CUSTOMER_LAT**, and **CUSTOMER_LNG**. These results suggest that both logistics performance and geographical factors play a significant role in shaping customer satisfaction. Geographic variables likely capture regional differences in delivery infrastructure, shipping distances, and service quality that are not directly represented by other features.

Several additional operational features—including **ORDER_SHIPPING_COST**, **ORDER_SHIPPING_DAYS**, **ORDER_APPROVAL_EFFICIENCY_HOURS**, and calendar-related variables such as **ORDER_DAY_OF_MONTH** and **ORDER_DAY_OF_YEAR**—also contribute meaningfully to the model's predictions. In contrast, financial and product-specific attributes such as **TOTAL_PAYMENT_VALUE**, **MAX_PRODUCT_WEIGHT_G**, **TOTAL_PAYMENT_INSTALLMENTS**, and **AVG_PRODUCT_VOLUME_CM3** receive considerably lower importance scores, indicating that they have a smaller influence on predicting customer sentiment.

Overall, the feature importance analysis demonstrates that **operational efficiency, particularly delivery performance, is the dominant driver of customer satisfaction**. This finding is highly consistent with the EDA, correlation analysis, ANOVA, Chi-Square tests, and confusion matrix results presented earlier. From a business perspective, reducing delivery delays, improving shipping efficiency, and optimizing logistics operations are likely to produce the greatest improvements in customer experience, while pricing and product characteristics play a comparatively secondary role in determining customer reviews.





**Power BI Dashboard Creation:**

I connected the Power BI to Snowflake and imported the gold layer data to create a comprehensive executive report. The dashboard provides key insights into the business performance and customer satisfaction metrics, allowing stakeholders to make informed decisions based on the data. The visualizations and metrics included in the dashboard are designed to highlight trends, patterns, and areas for improvement in the business operations.


I answered the following questions in Power BI Executive report:

1. Total Revenue. KPI Card + Sparkline. 
2. Total Orders. KPI Card + Sparkline.
3. Average Order Value. KPI Card + Sparkline.
4. Average Review Score. KPI Card + Sparkline.
5. Satisfied Customers. KPI Card + Sparkline.
6. Average Delivery Time. KPI Card + Sparkline.
7. Pareto Analysis of Revenue by Product Category. Bar Chart + Cumulative Line Chart.
8. Average Review Score vs Total Revenue trend by year-month. Dual Axis Line Chart.
9. Average Delivery Days vs Average Review Score by Customer State. Scatter Plot.
10. On-time delivery % target comparison Gauge.
11.  Total Revenue by Customer State. Treemap.
12. Smart Narrative for Total Revenue, Total Orders, Average Order Value, Average Review Score, Satisfied Customers, and Average Delivery Time.

The link to dashboard: [Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNDVjNDk3NDAtOTFlOS00ZDFkLThmNDctZmNmODRjNjBjN2FkIiwidCI6Ijg1NjAyOTA4LWUxNWItNDNiYS05MTQ4LTM4YmM3NzNhODE2ZSIsImMiOjl9)




