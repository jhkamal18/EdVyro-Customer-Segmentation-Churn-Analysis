# Customer Segmentation & Churn Risk Analysis

### AirLoop Broadband | EdVyro Task 3

A practical Data Analytics project focused on customer segmentation, churn analysis, and building a transparent points-based churn risk scoring model for AirLoop Broadband.

## Project Objectives

- Analyse customer behaviour and historical churn patterns.
- Identify high-risk customer segments.
- Develop an evidence-based churn risk scoring system.
- Validate the scoring system using 10 edge cases.
- Recommend actionable customer retention strategies.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Microsoft Excel

## Customer Segmentation Results

| Segment | Customers | Churn Rate |
|---|---:|---:|
| New & Vulnerable | 1,023 | 48.78% |
| Payment Risk | 128 | 31.25% |
| Service Concerned | 267 | 30.34% |
| Stable Customers | 1,582 | 15.42% |

## Churn Risk Scoring

Six behavioural indicators were used to calculate customer risk scores.

| Risk Band | Score | Historical Churn Rate |
|---|---:|---:|
| Low Risk | 0–2 | 13.54% |
| Medium Risk | 3–5 | 32.26% |
| High Risk | 6–11 | 68.04% |

## Key Recommendation

Prioritise the 300 highest-scoring customers in the High Risk segment for monthly retention outreach.

## Project Deliverables

1. `EdVyro_Task_3_Segmentation_.ipynb` – Analysis notebook.
2. `EdVyro_Task_3_Risk_Score_Builder_Completed.xlsx` – Risk scoring workbook.
3. `AirLoop_Broadband_Recommendation_Memo.pdf` – Business recommendation memo.

## Validation

Ten supplied edge cases were tested to assess scoring behaviour, missing data handling, invalid values, and model limitations.

## Important Limitation

The risk score reflects historical associations and is not a guarantee of future churn. Further validation on future or holdout data is recommended before deployment.

## Author

**Junaid Hasan Kamal**  
BCA – Data Analytics  
Galgotias University
