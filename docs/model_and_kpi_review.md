# Semantic model and KPI review

## Tables evidenced in the PBIX model diagram

- Dimensions: `Dim_Buyer`, `Dim_Carrier`, `Dim_Category`, `Dim_Products`, `Dim_Supplier`, `DIm_Warehouse`, and `Dim_Date`.
- Fact / target tables: `Fact_Procurement` and `Fact_Procurement_Target`.
- Measure-holder tables: `1st page Measures`, `2nd page_Measures`, and `3rd page Measures`.

The supplied CSV package contains the six business dimensions plus the procurement and target facts. `Dim_Date` and the measure-holder tables appear in the PBIX model but are not supplied as separate CSVs. The model diagram lists tables; relationship edges and DAX expressions were not independently extracted in this review.

## Relationship design to validate

A conventional star design would use the following keys:

| Dimension / bridge | Key | Fact-side key or use |
|---|---|---|
| `Dim_Buyer` | `Buyer_ID` | `Fact_Procurement.Buyer_ID` |
| `Dim_Carrier` | `Carrier_ID` | `Fact_Procurement.Carrier_ID` |
| `Dim_Products` | `Product_ID` | `Fact_Procurement.Product_ID` |
| `Dim_Supplier` | `Supplier_ID` | `Fact_Procurement.Supplier_ID` |
| `Dim_Warehouse` | `Warehouse_ID` | `Fact_Procurement.Warehouse_ID` and/or `Destination_Warehouse_ID` after role validation |
| `Dim_Date` | Calendar date | A clearly selected date role such as order date; use inactive relationships / role-playing date dimensions for other event dates as needed |
| `Dim_Category` | `Product_Category` | Prefer a relationship to `Dim_Products.Category`, then filter facts through `Product_ID` |

For targets, validate a category-plus-period key. The target source has `Product_Category` and month abbreviation only, with no year. A month-name-only relationship to a full daily date table can create ambiguous or non-unique joins. Add a year / year-month key if targets are intended to support multiple years.

## KPI audit

| KPI visible in PBIX | Source support | Review position |
|---|---|---|
| `ON-Time Delivery %` | `Actual_Delivery_Date`, `Promised_Date` | Recalculates to 63.7% among 1,342 dated deliveries using actual ≤ promised. Confirm the DAX uses the same denominator and excludes non-delivered rows. |
| `Delayed Shipments` | `Actual_Delivery_Date`, `Promised_Date` | 487 dated records are later than promised. Confirm whether the measure counts lines, POs or shipments. |
| `Avg Transit Time` | `Dispatch_Date`, `Actual_Delivery_Date` | Mean is 7.96 days; four rows are negative. Clean / flag these before interpreting the KPI. |
| `Purchase Price_Var` | Contract and actual unit prices | Raw row-level actual-minus-contract sum is +₹62,537.84. Confirm whether DAX displays absolute delta, percentage, or another aggregation. No quantity is available for weighted value variance. |
| `Total Freight Cost` | `Freight_Cost_INR` | Raw column sum is ₹24,130,359.32. Confirm that the row grain is one cost-bearing shipment and that no duplication enters through model relationships. |
| `Actual Procurement Spend` | Unit prices only; no quantity | Cannot be validated as total spend from the supplied fact. Obtain quantity or a documented line-amount field. |
| `Spend Variance` / `Target Amount` | Monthly target table plus fact prices | Do not treat as valid actual-versus-target until spend basis, currency, period and grain reconcile. |
| `Rejection Rate %` | No rejected status, rejected quantity or inspection outcome | Unsupported by the supplied source columns. Rename to cancellation rate only if that is the intended business definition, or add proper rejection data. |
| `Avg Supplier Rating`, `Avg Quality Score`, `Avg Delivery Score` | Supplier master attributes | Supported as supplier attributes, but decide whether averages should be unweighted, PO-line weighted, or supplier-count weighted. |
| `Delivery SLA GAP` / carrier target | `Dim_Carrier.SLA_On_Time_Target` and delivery dates | Carrier targets exist. On-time performance calculated from delivered lines is below the stored target for all eight carriers; verify sign and units of the displayed gap. |

## Raw supplier and carrier context

The supplier table contains 48 suppliers: 13 Low-risk and 35 Medium-risk. No High-risk supplier appears in this extract. The carrier dimension contains eight carriers with SLA targets from 87% to 94%. Using delivered rows and actual ≤ promised, carrier on-time rates range from approximately 57.9% to 72.3%, all below their respective targets.
