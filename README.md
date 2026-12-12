# 📉 Predicting Customer Churn with RapidMiner

**Academic project** · Introduction to Data Science · Mae Fah Luang University

## Overview

NovaNet Broadband, a fictional internet provider used as the course case study, is losing customers. This project predicts which customers are likely to leave and groups customers into segments with different churn rates.

**Tool:** Altair AI Studio (RapidMiner)

## Data preparation

The raw dataset had 8,000 records and 17 attributes, with duplicates, typos, inconsistent categories, missing values and impossible values.

| Step | Operator | Rows after |
|---|---|---|
| Remove repeated customers | Remove Duplicates | 7,840 |
| Trim spaces and standardise categories | Trim, Map | 7,840 |
| Remove invalid ages and negative data usage | Filter Examples | 7,769 |
| Remove missing labels | Filter Examples | 7,652 |
| Fill missing values (average or "Unknown") | Replace Missing Values | 7,652 |

## Modelling

The data was split 70:30 for training and testing. Cross-validation was run on the training set (10-fold for Decision Tree, 5-fold for Deep Learning).

![Deep Learning process](deep-learning-process.png)

## Results

| Model | Validation accuracy | Test accuracy | Churn precision | Churn recall |
|---|---|---|---|---|
| Decision Tree (default) | 75.00% ± 2.51% | 74.17% | 59.38% | 39.29% |
| Decision Tree (minimum leaf size 5) | 74.72% ± 2.28% | 73.26% | — | 43.28% |
| **Deep Learning** | **78.27% ± 1.48%** | **78.18%** | **67.05%** | **51.11%** |

Deep Learning performed best. For context, 71.6% of customers did not churn, so always predicting "No" would already score about 71.6%. The model still misses almost half of the customers who leave.

## Customer segments (K-Means, k = 3)

| Cluster | Customers | Churn rate |
|---|---|---|
| **0** | 4,184 | **35.56%** |
| 1 | 706 | 16.57% |
| 2 | 2,762 | 20.60% |

![Churn rate by segment](churn-by-segment.png)

Cluster 0 is the first group to investigate for retention.

<details>
<summary>Correlation matrix of numerical attributes</summary>

![Correlation matrix](correlation-matrix.png)

</details>

## Possible improvements

- Use stratified cross-validation
- Handle class imbalance or adjust the decision threshold to improve recall
- Fit preprocessing on training folds only to reduce information leakage
- Tune the Deep Learning model

## Full report

[Project report (PDF)](churn-report.pdf)

The course dataset is not included.

## Team

Wine Lin Kar · Sai Phone Htet · Hein Htet Zaw · Eaint Thet Hmue · Si Thu Phyo
