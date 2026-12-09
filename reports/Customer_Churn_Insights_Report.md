# Customer Churn & Retention Analysis
## Business Insights Report

**Project:** Future Interns – Data Science & Analytics Internship  
**Task:** Task 2 – Customer Retention & Churn Analysis  
**Dataset:** IBM Telco Customer Churn Dataset  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI

---

## 1. Executive Summary

This project analyzes customer churn patterns in a subscription-based telecommunications business.

The objective is to understand customer retention, identify customer segments associated with higher churn, examine customer lifetime trends, and recommend strategies to improve retention.

The analysis covered 7,043 customers. The overall churn rate was 26.54%, indicating that approximately one in four customers had discontinued their services.

The findings highlight contract type, customer tenure, internet service, payment method, and customer support as important areas for further investigation.

## 2. Dataset Overview

The dataset contains 7,043 customer records and 21 original columns.

Important attributes include:

- Customer ID
- Gender
- Senior Citizen
- Tenure
- Contract
- Internet Service
- Online Security
- Tech Support
- Payment Method
- Monthly Charges
- Total Charges
- Churn

## 3. Data Cleaning and Preparation

The following preprocessing activities were performed:

- Loaded the dataset using Pandas.
- Inspected column names and data types.
- Checked missing values and duplicate records.
- Converted TotalCharges into numeric format.
- Identified 11 blank TotalCharges values.
- Confirmed that these customers had zero tenure and had not churned.
- Replaced those missing TotalCharges values with zero.
- Created tenure groups for retention analysis.
- Calculated customer churn and retention metrics.
- Exported cleaned data and analysis summaries.

After cleaning, the dataset contained 7,043 records with no missing values or duplicate rows.

## 4. Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |
| Average Monthly Charges | $64.76 |
| Average Tenure | 32.37 months |
| Average Estimated CLV | $2,279.58 |

## 5. Key Business Findings

### 5.1 Contract Analysis

| Contract Type | Churn Rate |
|---|---:|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

Month-to-month customers have substantially higher churn than customers with longer contracts.

**Recommendation:** Explore suitable long-term contract incentives and loyalty benefits.

### 5.2 Customer Tenure Analysis

| Tenure Group | Churn Rate |
|---|---:|
| 0–12 Months | 47.44% |
| 13–24 Months | 28.71% |
| 25–48 Months | 20.39% |
| 49–72 Months | 9.51% |

Customers in their first year show the highest churn rate.

**Recommendation:** Strengthen onboarding, provide proactive customer support, and introduce early-stage retention campaigns.

### 5.3 Internet Service Analysis

| Internet Service | Churn Rate |
|---|---:|
| DSL | 18.96% |
| Fiber optic | 41.89% |
| No internet service | 7.40% |

Fiber optic customers have the highest churn rate.

**Recommendation:** Investigate pricing, service quality, technical issues, and customer complaints among fiber optic customers.

### 5.4 Payment Method Analysis

| Payment Method | Churn Rate |
|---|---:|
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |
| Electronic check | 45.29% |
| Mailed check | 19.11% |

Electronic check customers have the highest churn rate.

**Recommendation:** Investigate payment-related friction and encourage convenient automatic payment options.

### 5.5 Senior Citizen Analysis

| Customer Group | Churn Rate |
|---|---:|
| Non-Senior | 23.61% |
| Senior | 41.68% |

Senior customers show a higher churn rate.

**Recommendation:** Consider accessible customer support, personalized assistance, and proactive communication.

### 5.6 Customer Support and Security

The analysis also examined:

- Tech Support
- Online Security
- Online Backup
- Device Protection

These service attributes provide additional opportunities to investigate customer retention patterns.

**Recommendation:** Review service adoption, support satisfaction, and complaints before deciding which service improvements will have the greatest retention impact.

## 6. Customer Lifetime Value Analysis

Estimated customer lifetime value was calculated using:

**Estimated CLV = Monthly Charges × Tenure**

| Customer Group | Average Estimated CLV |
|---|---:|
| All Customers | $2,279.58 |
| Retained Customers | $2,549.77 |
| Churned Customers | $1,531.61 |

Retained customers have a higher average historical revenue estimate than churned customers.

**Limitation:** This is a simplified historical revenue estimate, not a predictive customer lifetime value model or profit calculation.

## 7. Business Recommendations

Based on the findings, the following actions are recommended:

1. **Improve early retention:** Focus on customers during their first 12 months.
2. **Encourage long-term contracts:** Explore appropriate incentives for longer subscriptions.
3. **Investigate fiber optic churn:** Examine service quality, pricing, and customer satisfaction.
4. **Improve payment experience:** Investigate electronic check customers' payment-related issues.
5. **Strengthen customer support:** Review support accessibility and service quality.
6. **Monitor high-risk segments:** Develop regular churn monitoring and customer feedback processes.

These recommendations should be tested through customer feedback and controlled retention initiatives.

## 8. Dashboard Overview

An interactive Power BI dashboard was developed with three report pages:

- Executive Overview
- Churn Drivers
- Customer Retention

The dashboard includes KPI cards, churn analysis charts, tenure analysis, customer value metrics, and interactive filters.

## 9. Limitations

- The dataset does not contain explicit customer-reported churn reasons.
- The analysis identifies associations, not causal relationships.
- The dataset does not provide customer signup dates suitable for true calendar-based cohort analysis.
- Estimated CLV is based on historical monthly charges and tenure.
- Further investigation is needed before implementing retention interventions.

## 10. Conclusion

The analysis identified important customer segments associated with higher churn, particularly month-to-month customers, first-year customers, fiber optic customers, and electronic check users.

The findings suggest that early customer engagement, service quality, payment convenience, and contract retention strategies deserve further attention.

The project demonstrates how Python-based data analysis and Power BI visualization can convert customer data into actionable business insights.

---

**Project Status:** Customer Churn & Retention Analysis completed.  
**Prepared for:** Future Interns – Data Science & Analytics Internship