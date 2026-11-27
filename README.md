
# mail Campaign A/B Testing & Uplift Modeling
### Marketing Experimentation · Causal Inference · Uplift Modeling
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)

An end-to-end marketing analytics project focused on measuring the incremental impact of email campaigns, understanding customer-level treatment effects, and exploring machine learning approaches for campaign targeting.

## Overview

Using the **Hillstrom Email Marketing Dataset**, this project analyzes three experimental groups:

- Mens E-Mail
- Womens E-Mail
- No E-Mail (Control)

The objective is to move beyond traditional conversion metrics and investigate whether marketing campaigns generate incremental value and how their effectiveness varies across customer segments.

## Campaign Performance

Both email campaigns showed improvements in conversion compared with the control group, with Mens E-Mail achieving the strongest overall performance.

![Campaign Conversion](images/campaign_conversion.png)

## Causal Inference

Average Treatment Effect (ATE) estimates showed positive incremental effects for both campaigns:

| Campaign | Estimated ATE | 95% CI |
|---|---:|---:|
| Mens E-Mail | +0.6805 pp | [0.50, 0.86] |
| Womens E-Mail | +0.3111 pp | [0.15, 0.47] |

Both confidence intervals exclude zero, indicating statistically significant incremental effects for both campaigns.

![Treatment Effects](images/treatment_effects.png)

## Customer-Level Treatment Effects

Conditional Average Treatment Effect (CATE) analysis explored differences in campaign effectiveness across customer segments, using historical purchasing characteristics.

![CATE Analysis](images/cate_segments.png)

## Uplift Modeling

A Two-Models approach using Logistic Regression was implemented to estimate individual-level incremental conversion probabilities.

| Evaluation Metric | Result |
|---|---:|
| Average Predicted Uplift | +0.6760 pp |
| Qini AUC | -0.073559 |
| Uplift AUC | -0.002884 |

The analysis highlights both the potential and limitations of uplift modeling: with rare conversions, ranking metrics become noisy, and a well-calibrated average effect does not guarantee reliable customer-level prioritization.

![Uplift Evaluation](images/uplift_evaluation.png)

## Project Structure

| Notebook | Analysis |
|---|---|
| `01_exploratory_analysis.ipynb` | Exploratory Data Analysis |
| `02_ab_testing.ipynb` | A/B Testing |
| `03_marketing_performance.ipynb` | Marketing Performance Analysis |
| `04_ate_att.ipynb` | Average Treatment Effects |
| `05_cate_analysis.ipynb` | Heterogeneous Treatment Effects |
| `06_uplift_modeling.ipynb` | Uplift Modeling |

## Technologies

**Python** · Pandas · NumPy · Scikit-learn · Scikit-uplift · Matplotlib · Seaborn · Jupyter Notebook

## Key Takeaway

This project demonstrates how statistical experimentation, causal inference, and machine learning can be combined to evaluate marketing interventions.

An important finding is that accurately estimating the average impact of a campaign does not necessarily translate into accurately identifying which individual customers will benefit most from it.

The analysis highlights both the potential and limitations of uplift modeling: with rare conversions, ranking metrics become noisy, and a well-calibrated average effect does not guarantee reliable customer-level prioritization.

## Limitations

- Single train/test split (70/30, `random_state=42`); results were not validated across multiple splits or bootstrap resamples.
- Very low conversion rate (~1%), which makes uplift ranking metrics unstable.
- Only a linear Two-Models approach was tested; more flexible learners and `visit` or `spend` as outcomes remain unexplored.
