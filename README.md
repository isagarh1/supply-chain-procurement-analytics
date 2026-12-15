# Procurement & Supply Chain Performance Analytics

A Power BI analytics project for reviewing procurement operations, supplier performance, purchase-price control and logistics delivery performance.

![Supply Chain Analytics Home navigation](assets/home-navigation.png)

## Business objective

Provide a consolidated view of procurement activity and operational performance so stakeholders can examine purchasing patterns, supplier scorecards, price variance, shipment delays, freight costs and carrier service levels.

## Report structure

| Report page | What it covers |
|---|---|
| Home | Navigation to the three analytical pages |
| Overview | PO activity, procurement spend indicators, target comparison, category variance, supplier risk and delivery delays |
| Supplier \| Procurement | Supplier rating / quality / delivery scores, purchase-price variance and supplier-level comparisons |
| Logistics | Freight cost, transit time, delivery performance, transport modes and carrier SLA comparison |

The PBIX has four pages and 60 report visuals. See [`docs/report_walkthrough.md`](docs/report_walkthrough.md) for the visual inventory.

## Data included

Eight CSV files are included under `data/raw/`:

| Dataset | Rows | Purpose |
|---|---:|---|
| `Fact_Procurement.csv` | 1,375 | Purchase-order line, pricing, dates, shipment and freight attributes |
| `Fact_Procurement_Target.csv` | 96 | Monthly target by product category |
| `Dim_Supplier.csv` | 48 | Supplier profile, scorecard and risk attributes |
| `Dim_Products.csv` | 96 | Product, category, subcategory and standard-cost attributes |
| `Dim_Warehouse.csv` | 10 | Warehouse geography and capacity |
| `Dim_Buyer.csv` | 15 | Buyer and procurement-team attributes |
| `Dim_Carrier.csv` | 8 | Carrier specialization and on-time SLA target |
| `Dim_Category.csv` | 8 | Product category lookup |

A full field reference is in [`docs/data_dictionary.md`](docs/data_dictionary.md). The PBIX also contains a date table and measure-holder tables that are not supplied as separate CSV files.

## Validation snapshot

The following values were independently calculated from the supplied CSVs; they are not asserted to be the exact Power BI card values:

- **1,375** procurement lines across **480** purchase orders.
- **1,342** dated deliveries; **487** were later than the promised date.
- **63.7%** on-time / early delivery rate among dated deliveries, using actual delivery date ≤ promised date.
- **7.96 days** average dispatch-to-delivery time, before excluding four negative-duration records.
- **₹62,538** net sum of actual-minus-contract unit-price differences, equivalent to **+1.18%** of summed contract unit prices. This is not a quantity-weighted purchase spend variance.

## Important data caveats

This source extract has limitations that affect KPI credibility:

1. The procurement fact has no quantity field. Unit-price totals cannot automatically be presented as total procurement spend.
2. `Fact_Procurement.Product_Category` is blank in all rows. Product category must be obtained through `Product_ID` and `Dim_Products.Category`.
3. No rejected status, rejected quantity or inspection outcome is supplied. A rejection-rate KPI is not supported by the source fields.
4. Four delivered records have actual delivery dates before dispatch dates, and six payment-term values are missing. One row uses the inconsistent label `Net30`.
5. Supplier risk data contains only Low and Medium classifications; no High-risk suppliers are present.
6. The target table has month labels but no year. Its one zero-target row also requires divide-by-zero handling.

Read [`docs/data_quality_and_validation.md`](docs/data_quality_and_validation.md) and [`docs/model_and_kpi_review.md`](docs/model_and_kpi_review.md) before using these results in a portfolio presentation or interview.

## Repository structure

```text
supply-chain-procurement-analytics/
├── README.md
├── assets/
│   └── home-navigation.png
├── data/
│   └── raw/
│       ├── Dim_Buyer.csv
│       ├── Dim_Carrier.csv
│       ├── Dim_Category.csv
│       ├── Dim_Products.csv
│       ├── Dim_Supplier.csv
│       ├── Dim_Warehouse.csv
│       ├── Fact_Procurement.csv
│       └── Fact_Procurement_Target.csv
├── docs/
│   ├── data_dictionary.md
│   ├── data_quality_and_validation.md
│   ├── model_and_kpi_review.md
│   ├── report_walkthrough.md
│   ├── carrier_otd_validation.csv
│   └── source_table_profile.csv
└── powerbi/
    └── Supply_Chain_Analytics.pbix
```

## How to use

1. Download or clone the repository.
2. Open `powerbi/Supply_Chain_Analytics.pbix` in Power BI Desktop.
3. If the report needs a refresh, update Power Query source paths to the CSV files in `data/raw/` and confirm the model relationships.
4. Validate the KPI definitions and data-quality issues documented in `docs/` before using the report's results.

## Scope notes

This repository contains the PBIX and the eight supplied source CSVs, along with documentation and validation outputs. No SQL scripts were supplied with the files for this review, so no SQL implementation is represented as part of this repository. The PBIX's DAX expressions and Power Query source paths should be checked in Power BI Desktop before publishing.
