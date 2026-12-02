<p align="center">
<img width="793" height="266" alt="Screenshot 2026-12-01 at 4 09 30 PM" src="https://github.com/user-attachments/assets/202de919-9bc9-45fa-9468-84aff104546a" />

</p>


# Telco Customer Churn Analysis (Excel)

An end-to-end Excel analysis of 7,043 telecom customers: where churn concentrates, how much monthly revenue it takes with it, how much is still at risk, and whether a retention discount can pay for itself.

Built in Excel for the web with structured Tables, lookup and aggregate formulas, PivotTables, a scenario model, and a dashboard.

## Business question

Which customer segments are churning, how much monthly revenue is at risk, and where should a retention offer go first?

## Dataset

- **Source:** IBM Telco Customer Churn dataset (extended version with churn reasons), via Kaggle: [here](https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset).
- **Size:** 7,043 customers, one row each, with demographics, services, contract, billing, tenure, and a churn label
- **Overall churn:** 1,869 customers (26.5%)
- **Unit of money:** monthly charges (not annualized)

## Original Excel File 

- **Found Here:** [excel_file](https://1drv.ms/x/c/e4ba8883d1c17b2b/IQDPr9NwWp4zQIEVT8rdLSK3AVmKyJHnYa1iGu7yHGYzqrA?e=wtr4ke).

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Churn is concentrated in month-to-month contracts.** | 45.8% churn vs 10.7% (one-year) and 2.6% (two-year); 88.6% of all churners (1,655 of 1,869) |
| 2 | **Churn is front-loaded.** | 47.4% of customers in their first 12 months churned, falling to 9.5% after 4 years; 55% of all churners left in year one |
| 3 | **The contract effect holds within every tenure band,** so it is not just a new-customer effect. | Month-to-month churn runs 30% to 54% across tenure bands vs 0% to 3% for two-year contracts |
| 4 | **Fiber Optic customers drive most of the lost revenue.** | 40.7% churn, 66% of churners, and about 78% of churned monthly charges ($108.8K of $139.1K) because they pay about $91.50 a month |
| 5 | **Churned customers took 30.5% of monthly charges with them.** | $139,131 of $456,117; they paid more than customers who stayed ($74.44 vs $61.27) |
| 6 | **Price alone does not explain churn.** | Churn peaks in the $70 to $90 band (38.0%), not the $90+ band (32.9%); fiber and contract type overlap with price |
| 7 | **Top reasons given by churners:** "Competitor had better devices", "Competitor made better offer", "Attitude of support person", "Don't know". | Churn Reason pivot, churners only (n = 1,869) |

**Revenue at risk:** current customers pay about $317K a month. Weighting each current customer's monthly charge by the historical churn rate of their Contract × Tenure segment gives an estimated **$62,343.21 of monthly charges at risk**, with the largest share in month-to-month contracts that have been held for less than a year.

## Recommendations

1. **Focus first on month-to-month customers in their first year.** This one segment has the highest churn rate (53.5%) and a large share of all churners.
2. **Test contract conversion offers** (month-to-month to one- or two-year) since the contract effect is the strongest and most consistent pattern in the data.
3. **Investigate fiber service and pricing.** Fiber is the largest source of lost revenue. Whether the cause is service quality, price, or competitor offers is not answered by this data; the churn reasons are the best lead.
4. **Size any discount with the break-even model.** For the target segment month-to-month at 0-12 months with an assumed 10.71% relative reduction in churn, the break-even monthly discount is about **18.72%**. Above that, the discount costs more than the saved customers bring in.
5. **Measure before scaling.** Run offers as a randomized test so the real churn reduction can replace the assumption.

## Workbook guide

| Sheet | Purpose |
|---|---|
| `README` | Business question, sheet guide, definitions |
| `Notes` | Running log of decisions and findings, one row per decision |
| `Raw_Data` | Untouched source data |
| `Clean_Data` | Working table `tbl_Customers` with helper columns |
| `Lookups` | Tenure band table used by the approximate-match lookup |
| `Analysis` | KPI baseline, segment grids, two-way matrices (all formula-based) |
| `Pivots` | Five PivotTables that reconcile to the formula grids |
| `Risk` | Revenue at risk by segment, sorted view, top at-risk list |
| `Lookup` | Customer lookup tool |
| `Scenario` | Retention-offer model, break-even discount, sensitivity grid |
| `Dashboard` | KPI tiles, charts, slicers, heat map |

## Method and definitions

- **Churn flag:** `Churn_Flag` = 1 if `Churn Label` is "Yes", else 0. The average of this column is the churn rate.
- **Tenure bands:** 0-12, 13-24, 25-48, and 49+ months, assigned by an approximate-match `VLOOKUP` against a band table.
- **Price bands:** set near the quartiles of monthly charge ($35, $70, $90), so each band holds about a quarter of customers.
- **Reconciliation:** every grid totals 7,043 customers and 1,869 churners, the churn flag matches both `Churn Label` and `Customer Status`, and each pivot matches its formula grid.
- **Revenue at risk:** for current customers only, monthly charge × the historical churn rate of the customer's Contract × Tenure Band segment. It is an estimate that assumes the next period resembles this one, not a forecast.
- **Retention scenario:** a monthly discount given to every current customer in one segment. Net impact = charges saved from avoided churn minus the discount cost. The break-even discount is solved in closed form and shown with a sensitivity grid of discount size vs assumed churn reduction.
- **Excluded from driver analysis:** `Churn Score`, `Customer Status`, `Satisfaction Score`, `CLTV`, `Churn Category`, and `Churn Reason`, because they are outcome-related (leakage). The reason fields are used only to describe churners.

## Excel skills demonstrated

| Skill | Where it is used |
|---|---|
| Excel Tables and structured references | `tbl_Customers` and every formula built on it |
| Data validation checks | Row count, unique IDs, numeric type, flag vs label reconciliation |
| `IF`, `IFS`, approximate-match `VLOOKUP` | Churn flag, price band, tenure band |
| `COUNTIFS`, `SUMIFS`, `AVERAGEIFS` | Segment grids and two-way matrices |
| `SUMPRODUCT` | Multi-condition cross-check of churned monthly charges |
| `INDEX-MATCH` (two-way) and `XLOOKUP` | Segment risk rate per customer, customer lookup tool |
| `FILTER`, `SORT`, `TAKE` | Top at-risk customer list |
| PivotTables | Five pivots reconciled to the formula grids |
| Named ranges and Data Validation | Scenario inputs and dropdowns |
| Conditional formatting | Churn heat map |
| Charts and slicers | Dashboard |
| Scenario modeling | Retention-offer model, break-even discount, sensitivity grid |

## Limitations

- **In-sample estimates.** Segment churn rates and the at-risk estimate use the same data; they were not validated on a holdout.
- **Assumed offer effect.** The churn reduction in the scenario is an assumption.
- **One-month model.** The scenario ignores the ongoing revenue from customers who are saved, so the break-even discount is conservative.
- **"Joined" customers** are new this quarter and understate churn in the shortest tenure band.

## Next steps

- Cross Internet Type with Contract to test whether the fiber effect survives within month-to-month customers
- Validate segment rates out of sample
- Test the retention offer with a randomized pilot and replace the assumed churn reduction with the measured one

## Repository structure

```
telco-churn-excel/
├── README.md
├── Telco_Churn_Analysis.xlsx
└── images/
    ├── dashboard.png
    └── heatmap.png
```

