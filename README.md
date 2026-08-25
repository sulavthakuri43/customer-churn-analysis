# Customer Churn Analysis — Telco Subscription Business

Exploratory data analysis identifying **where and why customers churn** in a subscription telecom business, using pandas for cleaning and analysis and matplotlib/seaborn for visualization.

**Type of analysis:** Exploratory / diagnostic — finding and explaining patterns in existing churn, not predicting future churn. That's a separate, model-building follow-on project.

---

## Overview

| | |
|---|---|
| **Dataset** | [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (Kaggle) |
| **Size** | 7,043 customers × 21 attributes |
| **Baseline churn rate** | 26.5% |
| **Tools** | Python, pandas, matplotlib, seaborn, Jupyter Notebook |
| **Skills shown** | data cleaning, groupby analysis, correlation exploration, visualization, insight synthesis |

---

## Key Findings

### 1. Contract type is the dominant driver
![Churn Rate by Contract Type](chart1_contract_type.png)

Month-to-month customers churn at **42.7%** — more than 15x the rate of two-year contract holders (2.8%). This is also the largest customer segment (3,875 of 7,043), making it the single highest-leverage lever in the dataset.

### 2. Churn risk is concentrated in a customer's first year
![Churn Rate by Tenure](chart2_tenure_bucket.png)

Churn falls steadily the longer a customer stays: 47.4% in months 0–12, down to 9.5% after four years. `tenure` has the strongest numeric correlation with churn in the dataset (-0.35).

### 3. Contract + payment method compound into a single high-risk segment
![Compound Risk](chart3_compound_risk.png)

Customers who are **both** month-to-month **and** pay by electronic check churn at **53.7%** — double the company-wide baseline. This segment isn't a small edge case: it's 1,850 customers, over a quarter of the entire customer base.

### 4. Support services retain customers; entertainment add-ons barely do
![Support vs Entertainment Services](chart4_support_vs_entertainment.png)

Tech Support and Online Security roughly triple retention (~42% churn down to ~15%). Streaming TV/Movies move the number by only a few points (34% → 30%). Services that remove friction or risk keep customers; services that just add entertainment value don't carry the same weight.

### Additional findings (not individually charted)
- **Fiber optic customers churn 2x more than DSL** (41.9% vs 19.0%) despite being the premium tier — a flag worth investigating, not something this data alone explains.
- Senior citizens (41.7% vs 23.6%), and customers without a partner (33.0% vs 19.7%) or dependents (31.3% vs 15.5%), churn somewhat more — weaker but consistent signals.
- **Gender has no meaningful relationship with churn** (26.9% vs 26.2%) — ruled out.

---

## My Approach

**1. Data understanding.** Loaded the raw CSV and did a first pass — shape, dtypes, `df.head()` — before touching anything. This step exists to catch structural surprises before cleaning starts.

**2. Data quality check & cleaning.** Checked for nulls, duplicate rows, duplicate IDs, and dtype mismatches. Found `TotalCharges` stored as text; rather than blindly coercing it, I traced *why* — all 11 unconvertible rows had `tenure = 0` (brand-new customers not yet billed), so filling with 0 was the logically correct value, not a guess. Also recoded `SeniorCitizen` from 0/1 to Yes/No for consistency, and deliberately kept "No internet service" as its own category rather than collapsing it, since it carries real information.

**3. Exploratory analysis.** Built a reusable `churn_by()` function returning both churn rate *and* customer count for any column — rate alone is misleading without knowing how many customers are actually in a segment. Ran it across contract type, payment method, internet service, all service add-ons, and demographics, then cross-checked with a numeric correlation matrix. Tested a compound segment (the two strongest single predictors combined) to see whether risk concentrates further — it does.

**4. Visualization.** Out of roughly a dozen patterns explored, selected the 4 with the clearest signal and business relevance rather than charting everything. Used a consistent color language throughout (red = high risk, blue = lower risk) so the charts read as one connected story.

**5. Insight synthesis.** Wrote findings in plain language directly next to the relevant code/chart in the notebook, plus a consolidated summary — including one explicit non-finding (gender) and one flagged-but-unexplained pattern (fiber optic), to keep the analysis honest about what the data can and can't say.

---

## Repository Contents

```
├── Customer_Churn_Analysis.ipynb      # Full notebook: cleaning → EDA → visualization → insights
├── WA_Fn-UseC_-Telco-Customer-Churn.csv  # Raw dataset
├── chart1_contract_type.png
├── chart2_tenure_bucket.png
├── chart3_compound_risk.png
├── chart4_support_vs_entertainment.png
└── README.md                          # This file
```

## How to Run

1. Clone or download this repository (keep all files in the same folder)
2. Install dependencies: `pip install pandas matplotlib seaborn jupyter`
3. Open the notebook: `jupyter notebook Customer_Churn_Analysis.ipynb`
4. Run All to reproduce the full analysis end to end

## Limitations & Possible Extensions

- This is descriptive, not causal. Several variables likely overlap (e.g., month-to-month customers are probably also newer and less likely to have add-ons) — a logistic regression could isolate individual effects.
- No formal statistical significance testing (chi-square, t-tests) was run on the group differences — a natural next step for a more rigorous version.
- A predictive churn model is the logical data-science follow-on to this diagnostic, DA-focused project.
