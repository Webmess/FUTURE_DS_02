# FUTURE_DS_02 – Customer Retention & Churn Analysis
### Future Interns | Data Science & Analytics Track | Task 2


## 📌 Project Overview
Analysis of 7,032 telecom customers to understand why customers leave, which segments 
are most at risk, and what the business can do to improve retention.

**Tools:** Python, pandas, matplotlib, Google Colab


## 🔍 Key Insights

- **Overall churn rate:** 26.6% (1,869 of 7,032 customers) — well above the healthy 
  benchmark for subscription businesses
- **Contract type:** Month-to-month customers churn at 42.7% vs 11.3% (one year) and 
  2.8% (two year); they make up 55% of customers but about 89% of all churn
- **Tenure:** 47.7% of customers leave within their first 12 months, falling to 9.5% 
  after four years. Churned customers left after a median of 10 months
- **Services:** Customers without tech support (41.6%) or online security (41.8%) churn 
  about 3x more than those with them (15.2% and 14.6%)
- **Internet and payment:** Fiber optic (41.9%) and electronic check (45.3%) customers 
  have the highest churn
- **Revenue impact:** Churned customers represent $139K in monthly revenue (30.5% of the 
  total). They paid more on average ($74.44) than retained customers ($61.31)

*Note: these findings show associations in the data, not proven causes.*


## 💡 Recommendations

1. Offer incentives to move month-to-month customers onto one- or two-year contracts
2. Invest in onboarding and check-ins during the first 12 months
3. Bundle tech support and online security into new plans or free trials
4. Investigate fiber optic pricing and service quality
5. Encourage automatic payment methods over electronic checks


## 📈 Visualizations

### Churn Rate by Contract Type
![Contract Chart](chart1_contract.png)

### Churn Rate by Customer Tenure
![Tenure Chart](chart2_tenure.png)

### Churn Rate: With vs Without Key Services
![Services Chart](chart3_services.png)

### Monthly Revenue: Retained vs Lost to Churn
![Revenue Chart](chart4_revenue.png)

---

## 📁 Repository Structure
- `churn_analysis.ipynb` — Full analysis notebook with code and insights
- `chart1_contract.png` — Churn by contract type
- `chart2_tenure.png` — Churn by tenure
- `chart3_services.png` — Churn by service features
- `chart4_revenue.png` — Revenue retained vs lost

---

## 📊 Dataset
Telco Customer Churn Dataset — [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

*Future Interns Data Science & Analytics Internship*
