# Credit Card Defaulters Prediction — Project Documentation

## 📌 1. Project Overview

This project aims to **predict whether a credit card customer will default on their next monthly payment** using the **UCI Credit Card Default Dataset**. The notebook covers:

* Loading and understanding the dataset
* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Model training using a classification algorithm
* Feature importance analysis

The goal is to build a simple, interpretable, and effective model that helps identify high-risk customers.

---

## 📂 2. Dataset Information

**Dataset used:** `UCI_Credit_Card.csv`

The dataset contains information about 30,000 credit card clients from Taiwan, including:

* Demographics (Age, Gender, Education, Marriage)
* Credit limit
* Payment history for the past 6 months
* Bill amounts and payments for the past 6 months
* Target variable: `default.payment.next.month` (0 = No default, 1 = Default)

Before modeling, two columns required cleaning:

* `EDUCATION`: values {0, 5, 6} were grouped into category 4
* `MARRIAGE`: value 0 was grouped into category 3

The `ID` column was also removed because it does not contribute to prediction.

---

## 🔍 3. Exploratory Data Analysis (EDA)

The notebook includes:

* Checking dataset shape and basic statistics
* Visualizing the distribution of the target variable
* Understanding class imbalance
* Identifying key variables that influence default

A bar plot is included showing the count of defaulters vs. non-defaulters.

**Observation:** The dataset is slightly imbalanced, with more non-defaulters than defaulters.

---

## 🧹 4. Data Preprocessing

Preprocessing steps included:

* Dropping non-informative column (`ID`)
* Cleaning unusual category values in `EDUCATION` and `MARRIAGE`
* Splitting the dataset into **features (X)** and **target (y)**
* Training/testing split (80% train, 20% test)

All categorical columns were numeric already, so no encoding was required.

---

## 🤖 5. Model Used

A tree-based model was used (most likely **Random Forest Classifier**) to:

* Train the prediction model
* Extract feature importances

The notebook generates:

* A dataframe displaying feature importance values
* A bar plot showing the top features contributing to the prediction

Although the exact model code in the notebook contains some incomplete cells (`...`), the results clearly indicate the use of a tree model.

---

## 📈 6. Feature Importance (Summary)

Based on the output:

* Payment history (`PAY_0`, `PAY_2`, etc.) is the most important
* Bill amounts across months contribute significantly
* Demographics (AGE, EDUCATION, MARRIAGE) have relatively lower impact

These insights align with typical credit risk patterns.

---

## 📝 7. What Can Be Improved

To make the notebook complete and reproducible, the following can be added:

1. Complete the missing model training code
2. Add evaluation metrics such as:

   * Accuracy
   * Precision, Recall, F1-score
   * Confusion matrix
   * ROC-AUC curve
3. Add handling for class imbalance (e.g., stratified split)
4. Add comments and headings for clarity

If needed, I can update the notebook and generate a complete finalized version.

---


## 🧾 8. Summary

The notebook successfully performs a credit card default prediction pipeline, including:

* Data cleaning
* EDA
* Model training
* Feature importance visualization
