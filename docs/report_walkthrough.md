# Power BI report walkthrough

The supplied PBIX contains four report pages and 60 report visuals in total. The PBIX package exposes visual types and field bindings, but the DAX definitions of its measures were not independently recovered in this review. Treat the measure names below as names visible in report visuals, not as verified formulas.

## Home

A navigation landing page with three buttons leading to Overview, Supplier | Procurement, and Logistics. The supplied image in `assets/home-navigation.png` is the Home page navigation artwork embedded in the PBIX; it is not a screenshot of the analytical pages.

## Overview

**21 visuals**: six KPI cards, two donut charts, a decomposition tree, one clustered bar chart, one clustered column chart, slicers, text and navigation shapes/buttons.

The page exposes the following topics:

- Total PO, Actual Procurement Spend, Average Lead Time, On-Time Delivery %, Delayed Shipments and Rejection Rate %.
- Actual versus target procurement spend by month.
- Purchase-order status distribution.
- Spend variance by product category.
- Supplier distribution by risk level.
- Delivery-delay decomposition by carrier, category, region, transport mode and supplier.

**Audit note:** Rejection Rate % and Actual Procurement Spend need source-definition validation; see `data_quality_and_validation.md`.

## Supplier | Procurement

**17 visuals**: five KPI cards, one supplier table, a purchase-price-variance bar chart, a supplier-performance scatter chart, a monthly variance line chart, slicers, text and navigation elements.

The page surfaces:

- Total Supplier, Average Supplier Rating, Average Quality Score and Average Delivery Score.
- Purchase Price_Var by supplier and month.
- Supplier-level comparisons involving procurement spend, lead time, on-time delivery and risk level.

Supplier quality and delivery scores in the CSV are supplier-master attributes. They are not transaction-level inspection outcomes.

## Logistics

**19 visuals**: five KPI cards, two donut charts, two clustered bar charts, one line chart, one scatter chart, slicers, text and navigation elements.

The page surfaces:

- On-Time Delivery %, Delayed Shipments, Average Transit Time and Total Freight Cost.
- Freight cost by transport mode.
- On-time delivery by region.
- Average transit time by carrier.
- Carrier SLA target versus observed on-time delivery.
- Monthly on-time delivery and freight-cost-versus-transit-time relationships.

## Filters visible in the report

The report definition includes date-range, month, supplier and quarter slicers across the analytical pages. Confirm that all slicers filter the intended visuals and that month names are sorted by a numeric month key.

## What this review did not verify

- Exact DAX formulas behind the KPI and chart measures.
- Actual filter direction / relationship cardinality from the model's semantic relationship metadata.
- Power Query source paths and refresh credentials.
- The rendered analytical page appearance in Power BI Desktop; only the PBIX report definition and embedded Home artwork were inspected.
