
# Online Shopping Purchase Intention Prediction Using Machine Learning

## Project Overview

Online shopping has become an important part of everyday life, but not every visitor who visits an e-commerce website makes a purchase. Understanding customer browsing behaviour can help businesses improve their websites and increase sales.

This project uses Machine Learning to predict whether an online shopping visitor is likely to make a purchase based on their browsing behaviour and session information.

The project analyses factors such as the number of pages visited, time spent on product pages, bounce rates, exit rates, page values, visitor type and other website-related information.

Three Machine Learning algorithms are implemented and compared to identify the best-performing model. The selected model is then used to predict purchase intention and generate recommendations based on visitor behaviour.

## Project Objectives

- Analyse online shopping visitor behaviour.
- Understand the factors related to purchasing decisions.
- Perform data cleaning and exploratory data analysis.
- Apply feature engineering and data preprocessing.
- Build and compare multiple Machine Learning models.
- Identify the best-performing model.
- Predict whether a visitor is likely to purchase a product.
- Identify important features influencing purchase predictions.
- Generate recommendations based on visitor browsing behaviour.

## Dataset Description

The project uses the Online Shoppers Purchasing Intention dataset, which contains information about visitors' browsing sessions on an e-commerce website.

Each row represents one visitor session, and the dataset includes information about browsing activities, website interactions and visitor characteristics.

The target variable is **Revenue**, which indicates whether a visitor completed a purchase.

- `True` – The visitor made a purchase.
- `False` – The visitor did not make a purchase.

Some important features include Administrative, Informational, ProductRelated, ProductRelated_Duration, BounceRates, ExitRates, PageValues, Month, VisitorType, Weekend and Revenue.

## Technologies Used

- **Python:** Main programming language.
- **NumPy:** Numerical calculations.
- **Pandas:** Data manipulation and analysis.
- **Matplotlib:** Data visualisation.
- **Seaborn:** Statistical visualisation and heatmaps.
- **Scikit-learn:** Data preprocessing, model training and evaluation.
- **Joblib:** Saving and loading trained models.
- **Google Colab / Jupyter Notebook:** Development environment.

## Machine Learning Algorithms

Three classification algorithms are used in this project.

**1. Logistic Regression**

A classification algorithm that predicts the probability of a visitor making a purchase based on their browsing information.

**2. Random Forest Classifier**

An ensemble learning algorithm that combines multiple decision trees to predict whether a visitor will make a purchase.

**3. Extra Trees Classifier**

An ensemble learning algorithm that uses multiple randomized decision trees to make predictions.

All three models are trained and compared using Validation PR-AUC scores. The model with the highest score is selected for final evaluation.

## Project Workflow

**1. Data Collection and Understanding**

The dataset is loaded and examined to understand its structure, features, data types and statistical information.

**2. Data Cleaning**

Duplicate records are identified and removed. Missing values, outliers and invalid numerical values are also examined.

**3. Exploratory Data Analysis (EDA)**

Different graphs and visualisations are created to understand purchase distribution, monthly conversion rates, visitor types, browsing duration and relationships between features.

**4. Feature Engineering**

Two additional features, TotalPages and TotalDuration, are created to represent the visitor's overall browsing activity.

**5. Data Preprocessing**

Missing numerical values are handled using median imputation, and numerical features are standardised. Missing categorical values are handled using the most frequent value, and categorical features are converted into numerical format using OneHotEncoder.

**6. Data Splitting**

The dataset is divided into 80% training data and 20% testing data. The training data is further divided into training and validation portions.

**7. Model Training**

Logistic Regression, Random Forest and Extra Trees models are trained using the preprocessed data.

**8. Model Comparison and Selection**

The models are compared using Validation PR-AUC scores, and the best-performing model is selected.

**9. Model Evaluation**

The selected model is evaluated using Accuracy, Precision, Recall, F1-Score, ROC-AUC and PR-AUC. Confusion Matrix, ROC Curve and Precision-Recall Curve are also generated.

**10. Feature Importance Analysis**

Permutation Importance is used to identify the most important features influencing the model's predictive performance.

**11. Model Saving and Prediction**

The trained model is saved using Joblib, and its decision threshold is stored in a JSON file. Functions are created to predict purchase intention and generate recommendations for visitor sessions.

## Model Evaluation Metrics

The following metrics are used to evaluate the performance of the models:

- **Accuracy:** Measures the overall percentage of correct predictions.
- **Precision:** Measures how many predicted purchases are actually purchases.
- **Recall:** Measures how many actual purchases are correctly identified.
- **F1-Score:** Combines precision and recall into a single performance score.
- **ROC-AUC:** Measures how effectively the model distinguishes between purchasing and non-purchasing visitors.
- **PR-AUC:** Measures the relationship between precision and recall, particularly useful for imbalanced datasets.

## Project Outputs

The project provides:

- Analysis and visualisation of online shopping visitor behaviour.
- Comparison of three Machine Learning classification models.
- Selection of the best-performing model.
- Model evaluation using different performance metrics.
- Confusion Matrix, ROC Curve and Precision-Recall Curve.
- Identification of the top 15 important features.
- A saved Machine Learning model for future predictions.
- Purchase probability for visitor sessions.
- Purchase intention prediction as Purchase Likely or Purchase Unlikely.
- Recommendations based on visitor browsing behaviour.

## Conclusion

This project demonstrates how Machine Learning can be used to analyse online shopping visitor behaviour and predict purchase intention.

By using browsing activities and website session information, the project builds classification models to estimate whether a visitor is likely to make a purchase.

The best-performing model is selected through model comparison and evaluated using different performance metrics. The trained model is also saved for future predictions.

Overall, this project shows how Machine Learning can support e-commerce businesses in understanding customer behaviour, predicting purchase decisions and improving the online shopping experience.
