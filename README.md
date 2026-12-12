# Customer Churn & Retention Analysis

A Data Analytics project developed as part of the **Future Interns Data Science & Analytics Internship – Task 2**.

## Project Overview

This project analyzes customer churn patterns in a subscription-based telecommunications business. It identifies customer segments associated with higher churn, examines retention trends, and provides actionable business recommendations.

## Objectives

- Calculate customer churn and retention rates.
- Identify customer segments with higher churn.
- Analyze contract, payment method, internet service, and tenure.
- Estimate historical customer lifetime value.
- Build an interactive Power BI dashboard.
- Recommend strategies to improve customer retention.

## Dataset

**IBM Telco Customer Churn Dataset**

- 7,043 customer records
- 21 original columns
- Customer demographics, subscription services, billing information, tenure, and churn status.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI
- Git and GitHub

## Project Structure

```text
FUTURE_DS_02/
│
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── cleaned_customer_churn.csv
│
├── notebooks/
│   └── 01_customer_churn_analysis.ipynb
│
├── images/
│   └── Customer churn visualization charts
│
├── reports/
│   ├── Customer_Churn_Insights_Report.md
│   ├── customer_churn_kpis.csv
│   ├── tenure_retention_summary.csv
│   ├── contract_churn_summary.csv
│   ├── internet_service_churn_summary.csv
│   ├── payment_method_churn_summary.csv
│   ├── senior_citizen_churn_summary.csv
│   ├── monthly_charges_churn_summary.csv
│   └── customer_lifetime_value_summary.csv
│
├── powerbi/
│   └── Customer_Churn_Retention_Dashboard.pbix
│
├── requirements.txt
└── README.md
```

## Key Findings

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retention Rate | 73.46% |
| Churn Rate | 26.54% |
| Average Tenure | 32.37 months |
| Average Estimated CLV | $2,279.58 |

### Important Insights

- Month-to-month contracts have a 42.71% churn rate.
- Customers in their first 12 months have a 47.44% churn rate.
- Fiber optic customers have a 41.89% churn rate.
- Electronic check users have a 45.29% churn rate.
- Senior customers have a 41.68% churn rate.

## Dashboard

The interactive Power BI dashboard contains:

1. Executive Overview
2. Churn Drivers
3. Customer Retention

It includes KPI cards, customer segmentation charts, retention analysis, and interactive slicers.

## Business Recommendations

- Strengthen first-year customer onboarding.
- Investigate customer concerns regarding fiber optic services.
- Encourage suitable long-term subscription plans.
- Improve payment convenience.
- Monitor customer satisfaction and support quality.

## How to Run

Clone the repository:

```bash
git clone https://github.com/Prathibha-M-1815/FUTURE_DS_02.git
```

Navigate into the project:

```bash
cd FUTURE_DS_02
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```text
notebooks/01_customer_churn_analysis.ipynb
```

Open the Power BI file:

```text
powerbi/Customer_Churn_Retention_Dashboard.pbix
```

## Limitations

- The dataset does not provide explicit customer-reported churn reasons.
- Findings describe associations, not causation.
- Estimated CLV is a simplified historical revenue measure, not a predictive model.
- True calendar-based cohort analysis requires customer signup dates.

## Internship

**Organization:** Future Interns  
**Program:** Data Science & Analytics Internship  
**Task:** Task 2 – Customer Retention & Churn Analysis

---

Developed as a data analytics portfolio project.

## Power BI Dashboard Preview

### Executive Overview
![Executive Overview](images/executive_overview.png)

### Churn Drivers
![Churn Drivers](images/churn_drivers.png)

### Download Dashboard
[Download Power BI Dashboard (PDF)](powerbi/Customer_Churn_Retention_Dashboard.pdf)

[Download Interactive Dashboard (PBIX)](powerbi/Customer_Churn_Retention_Dashboard.pbix)
## Python Analysis Visualizations

### Churn Distribution
![Churn Distribution](images/churn_distribution.png)

### Churn by Contract
![Churn by Contract](images/churn_by_contract.png)

### Churn by Tenure Group
![Churn by Tenure Group](images/churn_by_tenure_group.png)

### Churn by Payment Method
![Churn by Payment Method](images/churn_by_payment_method.png)

### Churn by Internet Service
![Churn by Internet Service](images/churn_by_internet_service.png)

### Churn by Senior Citizen
![Churn by Senior Citizen](images/churn_by_senior_citizen.png)

### Churn by Tech Support
![Churn by Tech Support](images/churn_by_tech_support.png)

### Churn by Online Security
![Churn by Online Security](images/churn_by_online_security.png)

### Churn by Online Backup
![Churn by Online Backup](images/churn_by_online_backup.png)

### Churn by Device Protection
![Churn by Device Protection](images/churn_by_device_protection.png)

### Monthly Charges by Churn
![Monthly Charges by Churn](images/monthly_charges_by_churn.png)
