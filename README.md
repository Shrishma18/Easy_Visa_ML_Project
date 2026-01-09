# Visa Approval Prediction using Machine Learning (EasyVisa Project)

This project explores how machine learning can help predict the outcome
of U.S. employment-based visa applications. The goal is to support
decision-making by identifying patterns that influence whether an
application is approved or denied.

------------------------------------------------------------------------

## 📂 Project Objectives

-   Understand key factors affecting visa approval\
-   Clean and preprocess real-world data\
-   Perform Exploratory Data Analysis (EDA)\
-   Build and compare multiple machine learning models\
-   Recommend the most suitable model for deployment

------------------------------------------------------------------------

## 📊 Dataset Overview

The dataset contains records of visa applications processed by the
**Office of Foreign Labor Certification (OFLC)**.

**Target variable:**

-   `case_status` → Certified (1) / Denied (0)

------------------------------------------------------------------------

## 🧹 Data Preprocessing

-   Handling missing & invalid values\
-   Encoding categorical variables\
-   Removing incorrect values (ex: negative employees)

**Encoding used:**

-   Binary encoding (Y/N columns)\
-   Ordinal encoding for education levels\
-   One‑hot encoding for nominal features

------------------------------------------------------------------------

## 🤖 Models Evaluated

-   Decision Tree\
-   Random Forest\
-   Gradient Boosting\
-   AdaBoost\
-   Bagging Classifier

Evaluated using Accuracy, Recall, Precision, and F1‑Score.

------------------------------------------------------------------------

## 🏆 Final Recommendation

### ✅ Gradient Boosting (After Tuning)

Provides the best balance between:

-   Identifying eligible applications\
-   Detecting likely denials\
-   Maintaining fairness and reliability

------------------------------------------------------------------------

## 🚀 How to Run

``` bash
git clone <repository-url>
cd <repository>
pip install -r requirements.txt
jupyter notebook
```

------------------------------------------------------------------------

## 🙌 Acknowledgement

This project is intended for learning and demonstration purposes.
