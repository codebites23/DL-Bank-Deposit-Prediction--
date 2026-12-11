# 🏦 Deep Learning Bank Deposit Prediction

**Project:** Development of an Enhanced Deep Learning Model to Predict Client's Intention to Subscribe to the Bank's Term Deposit

---

## 📊 Dataset Overview

| No | Dataset      | Information                                                                                                                                      |
| -- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1  | URL          | [Kaggle - Banking Dataset: Marketing Targets](https://www.kaggle.com/datasets/prakharrathi25/banking-dataset-marketing-targets?select=train.csv) |
| 2  | Dataset Name | Portuguese Bank Direct Marketing                                                                                                                 |
| 3  | File Type    | CSV                                                                                                                                              |
| 4  | Observations | 45,211                                                                                                                                           |
| 5  | Features     | 17                                                                                                                                               |
| 6  | Target Label | `Yes` → client subscribed to term deposit, `No` → client did not subscribe                                                                       |

---

## 📌 Introduction

### Project Domain

* Marketing plays a central role in the banking sector.
* Retail banks frequently use direct marketing (telemarketing) to reach potential customers.
* Ensuring campaigns target groups with high subscription likelihood is critical to marketing efficiency.

### Motivation

* Analyze customer behavior and preferences.
* Use **deep learning techniques** to enhance predictive accuracy and marketing decisions.

### Problem Statement

* Retail banks require a **reliable and accurate model** to predict customer intention for subscribing to term deposits.
* Bank offerings are often similar across institutions, making it crucial to **identify likely customers effectively**.

---

## 🌟 Aims & Objectives

### Aim

* Improve marketing effectiveness and reduce costs by building a **robust deep learning model** to predict bank clients’ subscription likelihood.

### Objectives

* Identify key features influencing a client’s subscription decision.
* Develop and evaluate **deep learning models** (ANN, RNN, LSTM).
* Benchmark model performance against past studies and highlight the most effective approaches.

---

## 🔎 Initial Data Exploration & EDA

* Assess data shape and missing values.
* Identify categorical and numerical variables.
* Analyze target variable distribution and check for class imbalance.
* Perform **Univariate and Bivariate Analysis** to understand relationships.

---

## 🛠️ Data Pre-Processing

Steps:

* Correlation Analysis
* Label Encoding & One-Hot Encoding

  * [Explanation of Label vs One-Hot Encoding](https://www.kaggle.com/getting-started/187540)
* Data Partitioning (Train/Test Split)
* Class Re-Sampling (SMOTE to resolve class imbalance)
* Data Normalization
* Feature Selection

---

## 🧠 Modelling

### Models Developed

* 1 Baseline Model
* 4 ANN Models
* 2 RNN Models
* 1 LSTM Model

### Proposed Deep Learning Model Flowchart

### Hyperparameters

* Learning Rate ✅
* Epochs ✅
* Dropout ✅
* Batch Size ✅

---

## 📈 Performance Evaluation


### Critical Analysis

* **Highest accuracy (90.29%)** achieved by ANN Model 4 ✅
* Class imbalance handled using **SMOTE technique**

  * Banks prioritize correctly identifying clients likely to subscribe.
  * Missing potential subscribers results in **lost revenue opportunities**.
  * False positives (predicting unlikely clients as likely) are less costly.

---

## 🔗 References

* Kaggle Dataset: [Bank Marketing Data](https://www.kaggle.com/datasets/prakharrathi25/banking-dataset-marketing-targets?select=train.csv)
* SMOTE Technique: [Towards Data Science Article](https://towardsdatascience.com/smote-fdce2f605729)
* Label vs One-Hot Encoding: [Kaggle Guide](https://www.kaggle.com/getting-started/187540)
