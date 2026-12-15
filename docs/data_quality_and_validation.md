# Data quality and validation findings

## Source coverage

| Source file | Rows | Columns |
|---|---:|---:|
| `Dim_Buyer.csv` | 15 | 4 |
| `Dim_Carrier.csv` | 8 | 5 |
| `Dim_Category.csv` | 8 | 1 |
| `Dim_Products.csv` | 96 | 7 |
| `Dim_Supplier.csv` | 48 | 16 |
| `Dim_Warehouse.csv` | 10 | 6 |
| `Fact_Procurement.csv` | 1,375 | 23 |
| `Fact_Procurement_Target.csv` | 96 | 3 |


The procurement fact covers order dates from **2025-01-02** to **2025-12-25**. Recorded actual delivery dates extend to **2026-01-15**.

## Checks that passed

- `PO_Line_ID` is unique across all 1,375 fact rows; there are no exact duplicate fact rows.
- `Shipment_ID` is unique across all 1,375 fact rows.
- All fact foreign keys checked against the supplied supplier, product, warehouse, buyer and carrier dimensions matched successfully.
- The target table contains 96 rows for 8 categories and 12 month labels; the category-month combinations are unique.
- The 1,375 fact rows contain 480 unique purchase orders.

## Issues and interpretation

| Finding | Evidence | Treatment |
|---|---|---|
| Fact category is entirely null | `Fact_Procurement.Product_Category` has 1,375/1,375 nulls. | Derive category through `Product_ID` → `Dim_Products.Category`; do not use the blank fact field for category analysis. |
| Missing payment terms | 6 nulls in `Payment_Terms`. | Preserve as unknown or investigate source; do not silently impute. |
| Inconsistent payment-term label | 1 row uses `Net30`, while `Net 30` is also present. | Standardize labels in Power Query / source cleaning and record the mapping. |
| Missing actual delivery dates | 33 rows have no delivery date: 27 cancelled and 6 in transit. | Expected for non-delivered shipments; exclude from delivered-only OTD and transit-time denominators. |
| Negative transit time | 4 delivered rows have `Actual_Delivery_Date` earlier than `Dispatch_Date`. | Investigate or flag before computing average transit time. |
| No rejected status | `PO_Status` values are Cancelled, Closed, Open; no Rejected value or rejected-quantity field is supplied. | Do not label cancellation as rejection. A true rejection KPI needs an inspection / rejection measure. |
| No quantity field | `Fact_Procurement` contains unit prices but no ordered / received quantity. | Total procurement spend cannot be validated from this fact extract alone. A unit-price sum is not a line amount unless each line represents exactly one unit. |
| No high-risk suppliers | Supplier risk counts: {'Medium': 35, 'Low': 13}. | Describe the observed segmentation accurately; there is no High category in this extract. |
| Target period has no year | `Fact_Procurement_Target` contains month abbreviations but no year. | This can represent a single-year target only unless a year / period key is added. |
| Zero target | One row has a target of ₹0 (`Safety Supplies`, `Aug`). | Protect achievement / variance ratios against division by zero. |
| Duplicate warehouse identifier | `Warehouse_ID` and `Destination_Warehouse_ID` match in all 1,375 fact records. | Confirm whether these are intended as separate role-playing fields or redundant columns. |

## Reproducible calculations from the supplied CSVs

These calculations are validation checks, not confirmation of the Power BI DAX formulas.

| Check | Result | Calculation basis |
|---|---:|---|
| Delivered records | 1,342 | Non-null `Actual_Delivery_Date` |
| Late delivered records | 487 | `Actual_Delivery_Date` > `Promised_Date` |
| On-time / early delivered records | 855 | `Actual_Delivery_Date` ≤ `Promised_Date` |
| On-time delivery rate | 63.7% | On-time / delivered records |
| Late delivery rate | 36.3% | Late / delivered records |
| Average transit time | 7.96 days | Actual delivery date − dispatch date; includes 4 negative records |
| Contract unit-price sum | ₹5,304,129.47 | Sum of `Contract_Unit_Price_INR` |
| Actual unit-price sum | ₹5,366,667.31 | Sum of `Actual_Unit_Price_INR` |
| Net unit-price delta | ₹62,537.84 (+1.18%) | Sum of actual minus contract unit prices; not quantity-weighted |
| Lines above contract unit price | 893 (64.9%) | Row-level actual price > contract price |
| Lines below contract unit price | 482 (35.1%) | Row-level actual price < contract price |
| Freight-cost field sum | ₹24,130,359.32 | Sum of `Freight_Cost_INR` over procurement lines |
| Monthly target sum | ₹1,009,584,731.00 | Sum of `Fact_Procurement_Target.Target INR` |

**Spend-versus-target warning:** the raw sum of unit-price fields is ₹5,366,667.31, while the monthly target total is ₹1,009,584,731.00. These amounts differ by roughly 188×. Because the fact has no quantity and the DAX formula could not be independently verified from the PBIX package, do not present a target achievement percentage until the spend measure and target grain are reconciled.
