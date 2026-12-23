# quantitative-credit-risk-modeling

Quantitative Credit Risk Assessment & Default Prediction Modeling in Consumer Lending





Executive Summary


Financial institutions managing consumer credit portfolios face asymmetric classification losses—where approving a defaulting borrower incurs severe principal write-offs compared to the foregone interest margin of rejecting a creditworthy applicant—while simultaneously navigating Basel III/IV regulatory transparency requirements.


This project builds an end-to-end credit risk analytics pipeline evaluating 209,411 historical LendingClub consumer loans across six core origination predictors (dti, fico_range_low, revol_util, annual_inc, loan_amnt, and emp_length_num). Four classifiers—Logistic Regression, Decision Tree, Random Forest, and XGBoost—were benchmarked on a stratified 70/30 out-of-sample test set (62,824 loans), and predicted default probabilities were integrated into an interactive Power BI Expected Loss (EL = PD × LGD × EAD) dashboard to simulate real-time underwriter risk cutoffs.



Key Empirical Results




1. Out-of-Sample Model Comparison (62,824 Test Loans)

   


Model	Out-of-Sample ROC-AUC	Gain vs. Random Guess (0.5000)	Governance & Operational Role
XGBoost

	0.6685	+0.1685	Production Winner: Peak risk-ranking discrimination for dynamic pricing
Logistic Regression

	0.6583	+0.1583	Regulatory Baseline: High transparency (p-values & odds ratios) for Basel III/IV audits
Decision Tree

	0.6483	+0.1483	Policy Guardrails: Interpretable "if-then" hard-stop eligibility rules
Random Forest

	0.6333	+0.1333	Ensemble Benchmark: 100-tree bagging variance comparison
  

4.2 Empirical Model Comparison MatrixExport to Sheets


2. Core Analytical Takeaways
   

• Threshold Calibration Over Naive Defaults: Because the portfolio exhibits an 80.3% Paid vs. 19.7% Default class imbalance, applying a standard 0.50 probability cutoff yields 80% overall accuracy but misses 99% of defaults (0.01 Recall). Calibrating the approval threshold to PD ≤ 0.20 aligns underwriting sensitivity with baseline portfolio risk.

• Portfolio Expected Loss (EL = PD × 60% LGD × EAD): Across $930.08M in out-of-sample loan exposure, XGBoost projects $120.23M in Expected Loss (20.0% average PD), with total dollar write-offs concentrated heavily in Grades C and D and lower FICO tiers.

• Hybrid Governance Recommendation: Retain Logistic Regression for regulatory reporting and adverse action compliance, enforce Decision Tree splits as front-end eligibility filters, and deploy XGBoost with a calibrated risk cutoff (0.20–0.25 PD) for risk-based loan pricing.


Repository Structure


Show Code

Download diagram SVG

Tech Stack

• Programming & ML: Python (pandas, numpy, scikit-learn, xgboost, matplotlib)

• Business Intelligence & Risk Modeling: Microsoft Power BI (DAX Expected Loss measures, interactive xgb_pd cutoff slicer, FICO-vs-Grade risk matrix)
