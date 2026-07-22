# FDNY Alarm Escalation Prediction

**APSTA-GE 2011 · Supervised and Unsupervised Machine Learning · NYU**

**Team:** Xiaoxi Yuan · Jiaqi Wang · Xiaoning Hu

## Overview

This project analyzes over 670,000 FDNY (New York City Fire Department) emergency incident records from 2023 to explore whether incidents form meaningful spatiotemporal clusters, and whether basic dispatch-time features can predict alarm escalation. The analysis combines unsupervised learning (k-means, hierarchical clustering with PCA) and supervised learning (logistic regression, classification trees), with a geographic diagnostic layer examining false negative rates across NYC ZIP codes.

## Key Findings

- K-means and hierarchical clustering converge on a stable 4-cluster structure based on temporal and geographic features
- Both logistic regression and classification trees fail to detect escalation events under standard thresholds, due to extreme class imbalance (escalations are rare)
- Geographic diagnostics reveal that prediction errors (false negatives) cluster in specific ZIP codes rather than being randomly distributed, pointing to unobserved local factors driving escalation risk

## Data Sources

- [NYC Fire Incident Dispatch Data](https://data.cityofnewyork.us/Public-Safety/Fire-Incident-Dispatch-Data/8m42-w767/about_data)
- [NYC Demographic Stats by ZIP Code](https://data.cityofnewyork.us/City-Government/Demographic-Stat-by-zip-code-1/b4z8-8rju)

Data files are not included in this repository due to size; download directly from the links above.

## Files

- `fdny_escalation_analysis.Rmd` — full analysis code (clustering, classification, geographic diagnostics)
- `FDNY_Alarm_Escalation_Report.pdf` — final written report
