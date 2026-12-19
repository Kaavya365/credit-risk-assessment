## Goal: 
Building a credit risk assessment application that uses empirical and statistical methods using python and all relevant libraries. 
## Dataset Source:
https://www.kaggle.com/datasets/laotse/credit-risk-dataset
## Detailed Description of the Dataset:
| Feature Name	 | Description |
|-----|-----|
| person_age | Age |
| person_income	| Annual Income |
| person_home_ownership | Home ownership |
| person_emp_length | Employment length (in years) |
| loan_grade |	Loan grade |
| loan_intent |	Loan intent |
| loan_amnt |	Loan amount |
| loan_int_rate |	Interest rate |
| loan_status |	Loan status (0 is non default 1 is default) |
| loan_percent_income |	Percent income |
| cb_person_default_on_file |	Historical default |
| cb_person_cred_hist_length |	Credit history length |
## Setup:
1. Download the data and set up the folder structure
2. The CSV goes in data/raw/credit_risk_dataset.csv
3. `.venv\Scripts\activate` (on Windows)
4. `python -m venv .venv`
5. `pip install -r requirements.txt`
## Steps:
1. run data-audit.ipynb
2. run stats-p1.ipynb