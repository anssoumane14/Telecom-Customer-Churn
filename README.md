# Telecom Customer Churn: who leaves, why, and how to retain them

Analysis of the customer base of a California telecom operator (7,043 customers, 38 variables, Q2 2022, [Maven Analytics](https://www.mavenanalytics.io/data-playground?search=Telecom%20Customer%20Churn) dataset). Goal: understand the **26.5 % churn**, and recommend actions to improve retention.

**Stack:** Python (Pandas, Matplotlib, Seaborn, missingno) · PostgreSQL · Power BI

## Project in 3 parts

| Part | Content | Files and article |
|---|---|---|
| **1. Data processing** | Cleaning and preparation in Python | `Churn_Data_Processing-1.ipynb` · [Medium, part 1/2](https://medium.com/@anssoumane.sissokho/understanding-telecom-customer-churn-1-2-data-processing-with-python-746f0557bfbc) |
| **2. Exploratory analysis** | 14 business questions in SQL, then recommendations | `Churn_EDA-2.sql` · [Medium, part 2/2](https://medium.com/@anssoumane.sissokho/increase-retention-2-2-telecom-customer-churn-analysis-c608d9bc9258) |
| **3. Visualization** | Dashboard for decision-makers | `Churn_Visualization-3.pbix` (Power BI) |

## 1. Data processing (Python)
- Checked structure, types and duplicates (none), and analyzed missing values by group (e.g. 73 % missing in churn reason: customers who did not churn).
- Replaced missing values with explicit rules ("No churn", "None", "Unknown", 0) instead of deleting about 22 % of the rows.
- Replaced 120 negative monthly charges with 0.
- Created analysis variables: tenure bands, age groups (quartiles) and monthly revenue.
- Exported the clean table to PostgreSQL.

## 2. Key findings (SQL)

| Question | Finding |
|---|---|
| Customer status | 67 % stayed, 6 % joined, **26.5 % churned** |
| Revenue | Churned customers represent **17.2 %** of total revenue, and paid on average $11.6 more per month than those who stayed |
| Contract | **88.6 %** of churned customers were on a month-to-month contract |
| Tenure | **42 %** of churned customers left within 6 months |
| Cities | San Diego, then Los Angeles, are the most affected |
| Reasons | 45 % left for a competitor; 17.2 % for dissatisfaction; 16.8 % because of staff attitude (11.8 % support agents) |
| Offers | 56 % of churned customers had no offer; Offer E concentrates the most churn (44.9 % before 6 months). Offers A and B are the most recommended |
| Services | 66 % of churned customers had fiber optic; 78.2 % had no online security; 77.4 % no premium tech support |
| Profile | No gender effect; the 61-80 age group is the most affected (32.4 %); 64 % of churned customers are not married |
| Main churn factors | Month-to-month contract (7.35x more likely to churn), internet service (4.30x), no online security (3.63x), no premium tech support (3.51x), fiber optic (2.58x) |

**High-value customers (HVC):** monthly revenue above the median, tenure of 12 months or more, at least one referral. 79.8 % of them stayed, and the cities with the most HVC are again San Diego and Los Angeles. A risk score built from 18 churn factors puts **69.2 % of the HVC who stayed at high risk** of churn.

## 3. Recommendations
- **San Diego and Los Angeles:** targeted retention strategy (most churn and most high-value customers).
- **Fiber optic:** improve service quality.
- **Support:** introduce a satisfaction questionnaire to improve staff attitude.
- **Churned and at-risk customers:** new month-to-month contract including premium tech support and online security for 1 month, then transition to a longer contract.
- **Married stayed customers (54 %):** special offer for couples and families, including a streaming service.
- **New customers:** prioritize Offers A and B.

## Repository content
```
Churn_Data_Processing-1.ipynb   cleaning and feature creation (Python)
Churn_EDA-2.sql                 14 analysis queries (SQL)
Churn_Visualization-3.pbix      dashboard (Power BI)
```
