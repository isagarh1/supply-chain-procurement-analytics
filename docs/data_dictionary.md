# Data dictionary

This dictionary covers the eight CSV files supplied with the PBIX. Logical types and descriptions are inferred from field names and observed values; confirm them against the original source specification before operational use. Dates in the CSVs use `dd-mm-yyyy` formatting.

## `Dim_Buyer.csv`

**Rows:** 15  |  **Columns:** 4

| Field | Logical type | Description |
|---|---|---|
| `Buyer_ID` | Text / key | Buyer key used to join Dim_Buyer. |
| `Buyer_Name` | Text | Buyer display name. |
| `Team` | Text | Buyer team / procurement function. |
| `Region` | Text | Buyer region. |

## `Dim_Carrier.csv`

**Rows:** 8  |  **Columns:** 5

| Field | Logical type | Description |
|---|---|---|
| `Carrier_ID` | Text / key | Carrier key used to join Dim_Carrier. |
| `Carrier_Name` | Text | Logistics carrier display name. |
| `Mode_Specialization` | Text | Carrier transport-mode specialization. |
| `SLA_On_Time_Target` | Decimal fraction | Carrier on-time-delivery target stored as a decimal fraction. |
| `Contract_Rate_Index` | Decimal | Carrier contract rate index. |

## `Dim_Category.csv`

**Rows:** 8  |  **Columns:** 1

| Field | Logical type | Description |
|---|---|---|
| `Product_Category` | Text / category | Category member used to classify products. |

## `Dim_Products.csv`

**Rows:** 96  |  **Columns:** 7

| Field | Logical type | Description |
|---|---|---|
| `Product_ID` | Text / key | Product key used to join Dim_Products. |
| `Product_Name` | Text | Product display name. |
| `Category` | Text / category | Product category associated with the product. |
| `Subcategory` | Text | Product subcategory. |
| `Unit_Weight_Kg` | Decimal | Product unit weight in kilograms. |
| `Standard_Cost_INR` | Decimal (INR) | Product standard cost in Indian rupees. |
| `Criticality` | Text | Product criticality classification. |

## `Dim_Supplier.csv`

**Rows:** 48  |  **Columns:** 16

| Field | Logical type | Description |
|---|---|---|
| `Supplier_ID` | Text / key | Supplier key used to join Dim_Supplier. |
| `Supplier_Name` | Text | Supplier display name. |
| `Supplier_Tier` | Text | Supplier tier classification. |
| `Primary_Category` | Text | Supplier primary product category. |
| `City` | Text | Supplier city. |
| `State` | Text | Supplier or warehouse state. |
| `Region` | Text | Supplier region. |
| `Country` | Text | Supplier country. |
| `Contract_Start` | Date (dd-mm-yyyy) | Supplier contract start date. |
| `Contract_End` | Date (dd-mm-yyyy) | Supplier contract end date. |
| `Risk_Level` | Text | Supplier risk classification. |
| `Supplier_Rating` | Decimal | Supplier rating value. |
| `Quality_Score` | Integer | Supplier quality score. |
| `Delivery_Score` | Integer | Supplier delivery score. |
| `Financial_Stability_Score` | Integer | Supplier financial stability score. |
| `Last_Assessment_Date` | Date (dd-mm-yyyy) | Date of the supplier’s last recorded assessment. |

## `Dim_Warehouse.csv`

**Rows:** 10  |  **Columns:** 6

| Field | Logical type | Description |
|---|---|---|
| `Warehouse_ID` | Text / key | Warehouse identifier. |
| `Warehouse_Name` | Text | Warehouse display name. |
| `City` | Text | Warehouse city. |
| `State` | Text | Supplier or warehouse state. |
| `Region` | Text | Buyer region or supplier / warehouse region depending on table. |
| `Capacity_Tonnes` | Integer | Warehouse capacity in tonnes. |

## `Fact_Procurement.csv`

**Rows:** 1,375  |  **Columns:** 23

| Field | Logical type | Description |
|---|---|---|
| `PO_Line_ID` | Text / key | Unique purchase-order line identifier. |
| `PO_ID` | Text | Purchase-order identifier shared by one or more line items. |
| `Order_Date` | Date (dd-mm-yyyy) | Date the purchase order was created. |
| `Promised_Date` | Date (dd-mm-yyyy) | Expected delivery date stated for the purchase line. |
| `Supplier_ID` | Text / foreign key | Supplier key used to join Dim_Supplier. |
| `Product_ID` | Text / foreign key | Product key used to join Dim_Products. |
| `Warehouse_ID` | Text / foreign key | Warehouse identifier. |
| `Buyer_ID` | Text / foreign key | Buyer key used to join Dim_Buyer. |
| `Contract_Unit_Price_INR` | Decimal (INR) | Contracted unit price in Indian rupees. |
| `Actual_Unit_Price_INR` | Decimal (INR) | Recorded actual unit price in Indian rupees. |
| `Payment_Terms` | Text | Payment terms label. |
| `PO_Status` | Text | Purchase-order status label. |
| `Shipment_ID` | Text | Shipment identifier. |
| `Dispatch_Date` | Date (dd-mm-yyyy) | Shipment dispatch date. |
| `Actual_Delivery_Date` | Date (dd-mm-yyyy; nullable) | Recorded actual delivery date; blank for non-delivered records in this extract. |
| `Origin_City` | Text | Shipment origin city. |
| `Destination_Warehouse_ID` | Text / foreign key | Destination warehouse identifier. |
| `Transport_Mode` | Text | Transport mode label. |
| `Carrier_ID` | Text / foreign key | Carrier key used to join Dim_Carrier. |
| `Distance_KM` | Integer | Recorded shipment distance in kilometres. |
| `Freight_Cost_INR` | Decimal (INR) | Freight cost recorded in Indian rupees. |
| `Shipment_Status` | Text | Shipment status label. |
| `Product_Category` | Text; all values blank | Fact category column; all 1,375 supplied values are null. |

## `Fact_Procurement_Target.csv`

**Rows:** 96  |  **Columns:** 3

| Field | Logical type | Description |
|---|---|---|
| `Product_Category` | Text / category | Category to which the monthly target applies. |
| `Months` | Text / month abbreviation | Month abbreviation used for the target period. |
| `Target INR` | Decimal (INR) | Monthly procurement target in Indian rupees. |
