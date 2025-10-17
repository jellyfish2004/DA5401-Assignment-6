# DA5401 Assignment 6
Name: Mahendra Kurup

Roll no.: ME22B227

## Overview
This notebook explores how different strategies for handling missing data affect the performance of a classification model. Using the UCI Credit Card Default Clients Dataset, we introduce missing values artificially in key columns to simulate a real-world scenario. We then apply three imputation methods:

1. **Median Imputation** – a simple, robust method for filling missing values.
2. **Linear Regression Imputation** – predicting missing values using a linear relationship with other features.
3. **Non-Linear Regression Imputation** – predicting missing values using non-linear relationships captured by KNN regression.

After preparing the datasets, we train a **Logistic Regression classifier** on each version and compare their performance. We also create a fourth dataset using **listwise deletion** to observe the impact of removing incomplete rows. The notebook includes data splitting, training, evaluation, and a comparative analysis of the methods, highlighting the trade-offs between simplicity, bias, and dataset retention.


## Download Dataset

```
#!/bin/bash
curl -L -o default-of-credit-card-clients-dataset.zip \
  https://www.kaggle.com/api/v1/datasets/download/uciml/default-of-credit-card-clients-dataset
unzip default-of-credit-card-clients-dataset.zip
```

## Requirements
```
pip install -r requirements.txt
```