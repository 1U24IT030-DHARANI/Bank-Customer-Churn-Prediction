# Customer Churn Prediction Using Machine Learning

## 📌 Project Overview

Customer churn is a major challenge for banks because losing customers can reduce revenue and increase the cost of acquiring new customers.

This project develops a **Machine Learning-based Customer Churn Prediction system** that identifies bank customers who are likely to leave. Customer demographics, product usage, credit information, and transaction behavior are analyzed to discover patterns associated with customer churn.

The project compares multiple classification algorithms and selects the model that provides the best balance between performance and generalization.

---

## 🎯 Problem Statement

Banks need to identify customers who are at risk of leaving so that they can take preventive actions.

The objective of this project is to build a machine learning classification model that predicts whether a customer is:

* **Existing Customer**
* **Attrited Customer**

The prediction can help banks proactively target customers with personalized offers, improved customer support, loyalty programs, and other retention strategies.

---

## 🎯 Project Objective

The main objectives of this project are:

* Analyze customer demographic and banking behavior.
* Perform Exploratory Data Analysis (EDA).
* Identify factors associated with customer churn.
* Preprocess and transform the dataset for machine learning.
* Build and compare multiple classification models.
* Evaluate models using Accuracy, Precision, Recall, and F1-score.
* Select the best-performing model.
* Identify the most important features influencing churn.
* Provide actionable business recommendations for customer retention.

---

## 📊 Dataset

The dataset contains **10,127 customer records** with information related to banking behavior, demographics, credit details, and customer engagement.

The target variable is:

**`Attrition_Flag`**

| Value             | Meaning                        |
| ----------------- | ------------------------------ |
| Existing Customer | Customer remains with the bank |
| Attrited Customer | Customer has churned           |

### Important Features

Some of the important customer attributes include:

* Customer Age
* Gender
* Education Level
* Income Category
* Marital Status
* Card Category
* Credit Limit
* Total Transaction Amount
* Total Transaction Count
* Total Revolving Balance
* Months Inactive in the Last 12 Months
* Total Amount Change
* Total Transaction Change
* Average Open to Buy

---

## 🔍 Exploratory Data Analysis

The project performs both **Univariate Analysis** and **Bivariate Analysis**.

### Univariate Analysis

The distribution of categorical and numerical variables was analyzed using:

* Count plots
* Box plots
* Distribution analysis

Some observations include:

* Blue cardholders form the majority of customers.
* A large proportion of customers belong to the less-than-$40K income category.
* Male and female customers are relatively balanced.
* Several numerical variables contain significant outliers.

### Bivariate Analysis

Relationships between customer attributes and churn were analyzed.

Important observations include:

* Female customers showed a higher attrition percentage than male customers.
* Customers with lower transaction amounts showed higher churn risk.
* Customers with higher inactivity levels showed increased churn risk.
* Customers with higher credit limits were more commonly found among existing customers.
* Platinum cardholders showed a relatively higher churn rate.
* Doctorate-level customers showed the highest attrition percentage among education categories.

---

## 🛠️ Data Preprocessing

The following preprocessing steps were performed:

### 1. Remove Customer Identifier

The `CLIENTNUM` column was removed because it is a customer identifier and does not provide useful predictive information.

### 2. Encode Target Variable

The target variable was converted into numerical values:

```text
Existing Customer → 0
Attrited Customer → 1
```

### 3. Encode Education Level

Education categories were converted into numerical representations based on their hierarchy.

### 4. Encode Income Category

Income categories were also converted into numerical values based on their income hierarchy.

### 5. One-Hot Encoding

`Marital_Status` and `Card_Category` were converted using dummy encoding.

### 6. Label Encoding

The `Gender` column was converted into numerical values using `LabelEncoder`.

---

## 📚 Train-Test Split

The dataset was divided into training and testing sets using a **70:30 split**.

Stratified sampling was used to maintain the distribution of the target variable in both datasets.

```python
train_test_split(
    X,
    y,
    test_size=0.3,
    random_state=42,
    stratify=y
)
```

---

## 🤖 Machine Learning Models

Three classification algorithms were developed and compared:

### 1. Decision Tree Classifier

The Decision Tree achieved:

* **Training Accuracy:** 1.00
* **Test Accuracy:** 0.93
* **Test Precision:** 0.78
* **Test Recall:** 0.81

The difference between training and testing performance indicates **overfitting**.

---

### 2. Random Forest Classifier

The Random Forest achieved:

* **Training Accuracy:** 1.00
* **Test Accuracy:** 0.96
* **Test Precision:** 0.92
* **Test Recall:** 0.80
* **Test F1-score:** 0.85

Random Forest performed better than the Decision Tree and generalized well to unseen data, although some overfitting was observed.

---

### 3. Gradient Boosting Classifier

The Gradient Boosting model achieved:

* **Training Accuracy:** 0.98
* **Training Precision:** 0.96
* **Training Recall:** 0.90
* **Training F1-score:** 0.93
* **Test Accuracy:** 0.96
* **Test Precision:** 0.93
* **Test Recall:** 0.81
* **Test F1-score:** 0.86

Gradient Boosting provided the best balance between training and testing performance.

---

## 📈 Model Comparison

| Model                 | Test Accuracy | Test Precision | Test Recall | Test F1 |
| --------------------- | ------------: | -------------: | ----------: | ------: |
| Decision Tree         |           93% |            78% |         81% |       — |
| Random Forest         |           96% |            92% |         80% |     85% |
| **Gradient Boosting** |       **96%** |        **93%** |     **81%** | **86%** |

> **Gradient Boosting was selected as the final model** because it provided the best balance between precision, recall, F1-score, and generalization.

---

## ⭐ Feature Importance

Feature importance analysis was performed using the final Gradient Boosting model.

The top three features influencing customer churn were:

1. **Total Transaction Count**
2. **Total Transaction Amount**
3. **Total Revolving Balance**

These features indicate that customer engagement and financial behavior are important indicators of churn.

---

## 💡 Business Insights & Recommendations

### 1. Increase Customer Engagement

Customers with low transaction counts may be less engaged with the bank.

---

## 🧰 Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **Jupyter Notebook / Google Colab**

### Machine Learning Algorithms

* Decision Tree Classifier
* Random Forest Classifier
* Gradient Boosting Classifier

---

## 🏆 Final Result

The project successfully developed a machine learning solution for predicting bank customer churn.

Among the three evaluated models, **Gradient Boosting achieved 96% test accuracy** and was selected as the final model.

The analysis identified **Total Transaction Count, Total Transaction Amount, and Total Revolving Balance** as the three most influential features associated with customer churn.

The model can help banks identify customers who are at risk of leaving and take proactive measures to improve **customer retention, engagement, and loyalty**.
