# Healthcare No-Show Project

## Overview
This project analyzes healthcare appointment data to understand patient no-show behavior and predict which patients are more likely to miss appointments.

## Project Components
- Power BI dashboard for appointment and no-show trends
- Python exploratory data analysis in Google Colab
- Predictive modeling using Logistic Regression and Random Forest

## Dataset
- KaggleV2-May-2016.csv

## Tools Used
- Power BI
- Python
- Pandas
- Scikit-learn
- Seaborn
- Google Colab

## Key Findings
- Overall no-show rate was about 20 percent
- Younger age groups had higher no-show rates
- Patients who received SMS reminders still showed notable no-show rates
- No single variable had a strong correlation with no-show behavior

## Modeling Summary
- Initial Logistic Regression achieved high accuracy but failed to identify no-show patients
- Logistic Regression with class balancing improved recall for no-show patients
- Random Forest achieved high accuracy but performed poorly at identifying no-shows
- Logistic Regression with class balancing was the better practical model for the business objective

## Business Value
This project shows how healthcare organizations can use analytics to identify missed appointment patterns and improve scheduling efficiency through targeted interventions.

## Files
- Healthcare_NoShow_Analysis.ipynb
- Healthcare_Dashboard_Project.pbix
- README.md