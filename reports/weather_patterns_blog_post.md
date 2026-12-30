# Decoding Weather Patterns & Forecasting Extremes: An End-to-End Supervised and Unsupervised Machine Learning Project

**Author:** Nwabueze Joshua Chibueze

## 1. Introduction

Weather conditions influence transportation, agriculture, aviation, marine operations, public safety, and everyday human activities. Understanding weather patterns and identifying unusual weather conditions can help individuals and organisations make better-informed decisions.



This project applies data science and machine learning techniques to historical weather data obtained from NOAA. The objective is to explore weather patterns, identify distinct weather conditions, detect unusual observations, and develop predictive models for temperature estimation and rainfall classification.



The project combines exploratory data analysis, unsupervised machine learning, supervised learning, and model evaluation to demonstrate an end-to-end data science workflow.

## 2. Project Objectives

The main objectives were to:

- Clean and prepare the weather dataset for analysis.
- Explore relationships between different weather variables.
- Identify weather patterns using clustering techniques.
- Apply Principal Component Analysis (PCA) to reduce dimensionality.
- Detect unusual weather observations using anomaly detection.
- Develop regression models to estimate daily mean temperature.
- Build classification models to identify rain and drizzle conditions.
- Evaluate and compare model performance.
- Investigate whether additional features from unsupervised learning improve predictive performance.

## 3. Dataset and Data Preparation

The dataset contained 1,000 observations and 32 columns, covering different weather measurements and conditions.



Data preparation involved inspecting the dataset, identifying missing values, checking for duplicates, reviewing numerical variables, and preparing the relevant features for machine learning.



A suspected missing-value code of 99.99 was identified in the precipitation column and replaced with a missing value before subsequent analysis.



Numerical features were selected for modelling, and missing values were handled using median imputation within machine learning pipelines.

## 4. Exploratory Data Analysis

Exploratory Data Analysis was conducted to understand the structure and characteristics of the dataset.



Visualisations included:

- Correlation heatmaps.
- Temperature and dew-point scatter plots.
- Monthly average temperature charts.
- Weather-event frequency charts.
- Distribution plots of numerical weather variables.

The analysis helped reveal relationships between weather measurements and provided an initial understanding of the dataset before modelling.

## 5. Unsupervised Machine Learning

### K-Means Clustering

K-Means clustering was applied to identify groups of observations with similar weather characteristics.



The elbow method was used to examine different cluster numbers, and four clusters were selected for the initial analysis.



The resulting clusters showed differences in temperature, wind speed, and other weather characteristics.

### Principal Component Analysis

Principal Component Analysis was applied to reduce the dimensionality of the selected weather variables into two principal components.



This allowed the weather observations to be visualised in a two-dimensional space while examining how observations were distributed.

### Anomaly Detection

Isolation Forest was used to identify potentially unusual weather observations.



With the contamination parameter set to 0.05, the model flagged 50 observations as potential anomalies and classified 950 as normal.



These observations represent model-identified anomalies and would require further investigation before being considered genuine unusual weather events.

## 6. Supervised Machine Learning

### Temperature Regression

The regression task focused on estimating daily mean temperature using other weather measurements.



Two models were developed:

- Ridge Regression.
- Random Forest Regressor.

The data was divided into training and testing sets, and cross-validation and hyperparameter tuning were applied.



After tuning, Ridge Regression achieved:

- Mean Absolute Error (MAE): 1.0155
- Root Mean Squared Error (RMSE): 1.3924
- R-squared: 0.9969

The tuned Random Forest model achieved:

- MAE: 1.2015
- RMSE: 1.7736
- R-squared: 0.9949

Ridge Regression performed better on the reported test metrics.



It is important to clarify that this experiment estimates daily mean temperature from other weather measurements, including same-day maximum and minimum temperatures. It should not be interpreted as a validated future-weather forecasting system.

### Rain and Drizzle Classification

The classification task focused on predicting the presence or absence of rain and drizzle.



Two classification algorithms were evaluated:

- Logistic Regression.
- Random Forest Classifier.

The dataset presented a class imbalance, with substantially fewer positive rain and drizzle observations than negative observations.



Class weighting was therefore applied to help the models learn from the minority class.



The tuned Logistic Regression model achieved an F1-score of 0.3030 and ROC-AUC of 0.7789.



The tuned Random Forest Classifier achieved an F1-score of 0.3846 and ROC-AUC of 0.8319.



Random Forest performed better in terms of F1-score and ROC-AUC, while Logistic Regression achieved higher recall.

## 7. Bonus Integration: Combining Unsupervised and Supervised Learning

An additional experiment investigated whether PCA components and cluster information could improve supervised machine learning performance.



The initial results showed improvements in some models.



For example, the enhanced Ridge Regression model achieved an RMSE of 1.1383, compared with 1.3924 for the original Ridge model.



The enhanced Random Forest Classifier achieved an F1-score of 0.6061, compared with 0.3846 for the original classifier.



However, these bonus results must be treated as exploratory because PCA and clustering were initially fitted using the full dataset before the train-test split. This creates a risk of test-set information leakage.



The improvements should therefore be validated by fitting the unsupervised transformations on training data only before drawing firm conclusions.

## 8. Challenges and Limitations

Some limitations identified during the project include:

- The dataset contains a relatively small number of observations.
- The rain and drizzle classification target is imbalanced.
- Potential missing-value sentinel codes require careful treatment.
- The regression experiment estimates same-day temperature rather than future temperature.
- The initial bonus integration involved data leakage from fitting unsupervised transformations before splitting the dataset.
- Anomaly detection identifies unusual observations statistically, but does not independently establish their meteorological significance.

## 9. Recommendations and Future Improvements

Future improvements could include:

- Using a larger dataset covering multiple years.
- Incorporating additional meteorological variables.
- Applying time-series forecasting methods to predict future weather conditions.
- Using chronological train-test splits for genuine forecasting tasks.
- Applying resampling methods or threshold optimisation to improve minority-class detection.
- Re-running PCA and clustering within a leakage-safe training pipeline.
- Investigating flagged anomalies using meteorological expertise and original observations.

## 10. Conclusion

This project demonstrates how supervised and unsupervised machine learning can be combined to explore historical weather data.



Through exploratory analysis, clustering, dimensionality reduction, anomaly detection, regression, and classification, the project provided insights into weather patterns and demonstrated the application of different machine learning techniques.



Ridge Regression performed best among the evaluated temperature regression models, while Random Forest achieved the strongest F1-score and ROC-AUC among the evaluated rain and drizzle classifiers.



Although the project produced encouraging results, further validation is necessary, particularly for the bonus integration and the treatment of missing-value codes.



Overall, the project strengthened my understanding of the end-to-end data science workflow, from data preparation and exploration to model development, evaluation, interpretation, and documentation.



**Author:** Nwabueze Joshua Chibueze
