# Predicting Bone Marrow Donation Eligibility Using NHANES

## Overview
This project uses NHANES health and demographic data to build a **logistic regression model**
that predicts the probability of being eligible to donate bone marrow.

The goal is to identify **demographic pools with higher or lower eligibility likelihood** in order
to inform donor outreach strategies and strengthen national marrow registries.

This work was completed as a case-study in applied statistical modeling and predictive analytics.

## Background
Bone marrow and stem cell transplants are often life-saving for patients with blood cancers and
other hematologic diseases. While donor–recipient matching depends on HLA markers, **donor
eligibility is constrained by health criteria**, many of which are recorded in NHANES.

Understanding how **non-race-based demographics** correlate with eligibility can help identify
populations more likely to qualify as donors and guide targeted education and recruitment efforts.

## Data
- **Source:** National Health and Nutrition Examination Survey (NHANES, 2010)
- **Sample Size:** 8,292 adults (ages 18–60) after cleaning and eligibility filtering
- **Key Variables:**
  - Demographics: marital status, education level, household size
  - Health exclusions: chronic disease indicators, lab values, vitals, medications

Individuals with **any disqualifying health condition** were labeled ineligible (`elig = 0`);
those with none were labeled eligible (`elig = 1`).

## Methods
- Data cleaning and merging across 20+ NHANES modules
- Construction of a binary eligibility outcome variable
- Univariate analysis:
  - χ² tests for categorical predictors
  - Welch two-sample t-test for household size
- Predictive modeling:
  - Unadjusted logistic regression models
  - Multivariate logistic regression model
- Model comparison using AIC and log-likelihood
- Generation of predicted probabilities for demographic “pools”

All analyses were conducted at a **95% confidence level (α = 0.05)**.

## Results
- All three demographic predictors (marital status, education level, household size)
  were significantly associated with donor eligibility.
- The **multivariate logistic regression model** substantially outperformed unadjusted models
  (lowest AIC).
- Stronger eligibility pools tended to:
  - Live in larger households
  - Be married or living with a partner
  - Have lower formal education levels
- Weaker eligibility pools were more likely to:
  - Live in smaller households
  - Be widowed
  - Varied level of education

## Key Takeaways
- Donor eligibility is **not randomly distributed across demographics**
- Logistic regression can be used as a practical tool to rank eligibility likelihood
- Results suggest community-connected populations may represent stronger donor pools
- Findings support targeted outreach strategies independent of race-based matching

## Files
- `NHANEScasestudies.Rmd` — Reproducible statistical analysis and modeling
- `NHANEScasestudies.html` — Rendered report with tables, figures, and results
- 'bonemarroweligibility.pdf' - Lab report with write up of results

## Tools & Technologies
- **Language:** R
- **Packages:** tidyverse, nhanesA, tibble
- **Methods:** Logistic regression, hypothesis testing, model selection

## Notes
This project is intended as a statistical case study and does not replace clinical eligibility
screening or registry criteria.
