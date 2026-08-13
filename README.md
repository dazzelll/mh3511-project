# Medical Insurance Charges Analysis

Statistical analysis of medical insurance charges for 1,337 beneficiaries in the US using R, exploring which demographic and lifestyle factors significantly affect healthcare costs. Completed as a group project for MH3511 Data Analysis with Computer at Nanyang Technological University. Full project can be seen in `project submission.pdf`.

## Overview
Using a Kaggle dataset^1 of individual medical costs, this project investigates:

- Does BMI significantly affect medical insurance charges?
- Is there a significant difference in charges between male and female beneficiaries?
- Is there a significant difference in charges between smokers and non-smokers?
- Does the number of children/dependants covered affect charges?
- Do charges vary significantly across the four US geographic regions?
- Which combination of physical and lifestyle variables best predicts overall charges?


## Methods
- Data cleaning: type conversion, duplicate/missing value checks, standardising categorical entries, validity checks on all variables
- Log transformation of the (right-skewed) charges variable to satisfy normality assumptions
- Hypothesis testing: Pearson correlation, F-tests for variance, Welch two-sample t-tests, one-way ANOVA with pairwise comparisons
- Multiple linear regression with backward elimination (AIC) to identify the best-fitting predictive model


## Key Findings
- Smoking status is the strongest driver of medical charges, with smokers incurring substantially higher costs than non-smokers
- BMI has a statistically significant but weak positive relationship with charges
- No significant difference in charges by sex or geographic region
- Charges differ significantly by number of dependants, most notably between 0-1 children and 2-3 children
- The final regression model (age, BMI, children, sex, smoker, region) explains ~76.8% of the variance in log-transformed charges (R² = 0.768)

## References
Dataset Used: https://www.kaggle.com/datasets/mirichoi0218/insurance

