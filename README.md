# Telco Customer Churn & Retention — Power BI Dashboard

An interactive 3-page Power BI report analyzing subscriber churn, Monthly Recurring Revenue (MRR) loss, customer survival over time, and retention levers across 7,043 telecom customers.

**Author:** Kodjo Godwin BADA  
**Links:** [LinkedIn](https://www.linkedin.com/in/kodjo-godwin-bada-323451321/) | [GitHub](https://github.com/godwinbada) | [Kaggle DataSet Used](https://www.kaggle.com/datasets/mushfiqurtalha/customer-churn-dataset-cleaned-csv)

---

## Project Goal

In subscription businesses, losing a few high-paying accounts hurts revenue far more than losing low-tier plans. I built this report to answer four practical questions for a retention team:
- How much monthly revenue are we losing compared to total customer count?
- Which contracts, internet plans, and payment methods have the highest churn?
- At what point in a customer's lifecycle are they most likely to cancel?
- Which active subscribers should the retention team contact first?

  <img width="981" height="546" alt="Capture d&#39;écran 2026-11-30 104038" src="https://github.com/user-attachments/assets/42740e24-4b3c-4550-995e-44daa0093bfe" />


<img width="978" height="546" alt="Capture d&#39;écran 2026-11-30 104100" src="https://github.com/user-attachments/assets/675adc82-9deb-49ed-b3f8-45f22d5069b2" />


<img width="979" height="543" alt="Capture d&#39;écran 2026-11-30 110436" src="https://github.com/user-attachments/assets/c0729b82-8475-435b-84a0-30a0330ec25f" />





---

## Data Model

Instead of building visuals directly on a flat 21-column CSV, I cleaned the data in Power Query and structured it into a **Star Schema**:

<img width="935" height="549" alt="Capture d&#39;écran 2026-11-30 104444" src="https://github.com/user-attachments/assets/3800f672-57b1-4a7a-83a7-635107f9f424" />

- **`Fact_Customers` (7,043 rows):** Customer ID, tenure, monthly charges, total charges, churn flag, and a calculated `SupportAddonCount` column (counting how many of the 4 security/support add-ons each subscriber uses).
- **`Dim_Contract`:** Contract length (`Month-to-month`, `One year`, `Two year`), payment method, and paperless billing.
- **`Dim_Service`:** Internet tier (`Fiber optic`, `DSL`, `No`) and core service flags.
- **`Dim_Demographics`:** Gender, senior citizen status, partner, and dependents.
- **`Dim_TenureCohort`:** Custom tenure brackets (`0–6 Months`, `6–12 Months`, `12–24 Months`, `24–48 Months`, `48–72 Months`) sorted chronologically.
- **`_Measures`:** Explicit DAX measures for customer churn, MRR churn, ARPU, median tenure, and active survival curves.


<img width="279" height="354" alt="Capture d&#39;écran 2026-11-30 104649" src="https://github.com/user-attachments/assets/b1ff3b0f-7545-44b8-9b9e-c58c2b5517fe" />

---

## Key Findings

- **Revenue churn is higher than customer churn:** Out of 7,043 subscribers, **1,869 churned (26.54%)**. However, those cancellations wiped out **$139,130.85** of **$456,116.60** total MRR—a **30.50% MRR churn rate**.
- **High-ARPU Fiber Optic users leave at high rates:** Overall ARPU is **$64.76/month**, while Fiber Optic subscribers pay **$91.50/month** on average and churn at **41.89%** (compared to **18.96%** for DSL).
- **Month-to-month contracts drive most losses:** Month-to-month plans churn at **42.71%**, versus **11.27%** for 1-year plans and **2.83%** for 2-year plans.
- **Electronic check payers have high attrition:** Customers paying by electronic check churn at **45.29%**, roughly triple the rate of automatic credit card (**15.24%**) and bank transfer (**16.71%**) users.
- **Early tenure is the riskiest window:** Median tenure for churned customers is **10 months** versus **38 months** for retained customers, with **52.94%** of subscribers in the `0–6 Months` cohort churning.
- **Add-ons improve retention:** Churn drops steadily as subscribers adopt security and support features, falling to **5.32%** among customers using all 4 add-ons.

---

## Report Pages

1. **Overview:** Top-line KPIs (`Total Customers`, `Churn Rate`, `Churned Customers`, `Active MRR`, `Churned MRR`, `MRR Churn Rate`), MRR and churn comparison by contract, churn by payment method, ARPU vs. churn by internet tier, and a Tenure vs. Monthly Charges scatter plot.
2. **Cohort & Tenure:** Average and median tenure comparisons, contract survival curves across months `0–72`, cohort churn breakdown, and a Decomposition Tree for drilling into churn drivers.
3. **Retention:** Churn rate by number of add-on services (`0–4`), ARPU breakdown, and a filterable customer outreach table (`customerID`, `Tenure`, `Monthly Charges`, `Total Charges`, `Payment Method`).

---

## Recommendations

- **Focus onboarding on the first 6 months:** Proactively check in with new Fiber Optic and Month-to-month subscribers during their first 180 days before they hit the 10-month median drop-off point.
- **Incentivize 1-year contract upgrades:** Offer a modest discount or rate lock to move high-ARPU Month-to-month customers onto annual agreements.
- **Encourage auto-pay enrollment:** Offer a small billing credit to move Electronic check users onto automatic card or bank payments.
- **Bundle support add-ons early:** Include Online Security or Tech Support trials in Fiber Optic packages to increase product stickiness.

---

## Tools Used

- **Power BI Desktop** (Star Schema modeling, DAX, Decomposition Tree, page navigation)
- **Power Query (M)** (Data cleaning, type conversion, deduplication, surrogate keys)
