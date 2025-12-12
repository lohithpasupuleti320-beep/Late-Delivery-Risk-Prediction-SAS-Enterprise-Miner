# Late Delivery Risk Prediction – SAS Enterprise Miner

## Overview
This project uses SAS Enterprise Miner to build predictive models for identifying late delivery risk in supply chain operations. The goal is to support proactive logistics decision-making and risk mitigation.

## Business Problem
Late deliveries increase operational costs, reduce customer satisfaction, and disrupt supply chains. This project predicts whether an order is at risk of late delivery using historical order and shipping data.

## Dataset
- Source: DataCo Supply Chain Dataset
- Target Variable: `Late_delivery_risk` (Binary: 0 = On-time, 1 = Late)

## Methodology
- Data Import & Exploration
- Missing Value Imputation
- Data Partitioning (Train 60% / Validation 20% / Test 20%)
- Predictive Models:
  - Logistic Regression
  - Decision Trees (Multiple configurations)
  - Auto Neural Network
- Model Comparison using Misclassification Rate and ASE

## Tools & Technologies
- SAS Enterprise Miner
- Predictive Modeling
- Classification Techniques
- Supply Chain Analytics

## Key Outcomes
- Compared multiple models to identify the optimal classifier
- Decision Tree (ASE-based) selected as best-performing model
- Framework can be used to flag high-risk deliveries early

## Files
- `DSCI_5240_Final_Project_Group_7.xml` – SAS Enterprise Miner process flow

## Author
**Lohith Pasupuleti**  
MS Business Analytics – University of North Texas  
