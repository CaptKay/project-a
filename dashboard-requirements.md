# Vendor Price Monitoring Dashboard

## 1. Project Overview

A centralized dashboard for monitoring and analyzing product pricing across the supply chain. The system tracks **vendor purchase prices**, **client selling prices**, and **profit margins** over configurable time frames, with regional breakdowns across the Netherlands.

### Goals

- Provide real-time visibility into pricing and margins
- Identify pricing trends and anomalies across vendors and clients
- Enable region-based performance analysis across the Netherlands
- Support data-driven pricing decisions

---

## 2. Key Performance Indicators (KPIs)

| KPI | Description |
|-----|-------------|
| **Total Revenue** | Sum of all client selling prices in the selected period |
| **Total Cost** | Sum of all vendor purchase prices in the selected period |
| **Total Margin** | Revenue minus cost (absolute value) |
| **Average Margin %** | Average margin percentage across all products |
| **Top Performing Products** | Products with the highest margin % |
| **Bottom Performing Products** | Products with the lowest or negative margin % |
| **Active Vendors** | Number of vendors supplying in the selected period |
| **Active Clients** | Number of clients purchasing in the selected period |
| **Margin Trend** | Margin % change compared to the previous period |
| **Regional Leader** | Region with the highest average margin |

---

## 3. Dashboard Views

### 3.1 Overview Dashboard

The landing page providing a high-level snapshot:

- KPI summary cards (total margin, avg margin %, revenue, cost)
- Margin trend line chart (last 12 months by default)
- Top 5 / Bottom 5 products by margin
- Regional performance map of the Netherlands
- Recent price changes alert feed

### 3.2 Price Comparison View

Side-by-side analysis of vendor costs vs. client prices:

- Table: Product | Vendor Price | Client Price | Margin | Margin %
- Line chart: Price trends over time per product
- Ability to compare multiple vendors for the same product
- Historical price change log

### 3.3 Margin Analysis View

Deep dive into profitability:

- Margin breakdown by product category
- Margin breakdown by vendor
- Margin breakdown by client
- Margin over time (line/area chart)
- Margin distribution histogram
- Sortable/filterable margin table

### 3.4 Regional Analysis View

Geographic performance across the Netherlands:

- Interactive map with margin heatmap
- Regional comparison bar charts
- Per-region KPI cards
- Regional trend lines over time
- Drill-down from region to products/vendors/clients in that region

**Regions covered:**

| Region | Province |
|--------|----------|
| Noord-Holland | Including Amsterdam metropolitan area |
| Zuid-Holland | Including Rotterdam, The Hague |
| Utrecht | Central Netherlands |
| Gelderland | Eastern Netherlands |
| Noord-Brabant | Southern Netherlands |
| Limburg | Southeastern Netherlands |
| Overijssel | Eastern Netherlands |
| Friesland | Northern Netherlands |
| Groningen | Northeastern Netherlands |
| Drenthe | Northeastern Netherlands |
| Zeeland | Southwestern Netherlands |
| Flevoland | Central Netherlands |

### 3.5 Product Detail View

Single-product deep dive:

- All vendors supplying this product and their prices
- All clients purchasing this product and their prices
- Margin history over time
- Regional distribution of sales
- Price volatility indicators

---

## 4. Charts & Visualizations

| Chart Type | Usage |
|------------|-------|
| **Line Chart** | Price trends over time, margin trends |
| **Bar Chart** | Regional comparisons, vendor/client comparisons |
| **Heatmap** | Margin intensity by region on a Netherlands map |
| **Pie/Donut Chart** | Market share by vendor, revenue split by region |
| **Area Chart** | Stacked margin composition over time |
| **Table/Data Grid** | Detailed sortable data with inline sparklines |
| **KPI Cards** | Headline metrics with trend indicators |

---

## 5. Filters & Interactions

All views support the following global filters:

- **Date Range**: Predefined (last 7d, 30d, 90d, 1y) and custom range picker
- **Region**: Multi-select across all 12 provinces
- **Product / Product Category**: Searchable dropdown
- **Vendor**: Multi-select vendor filter
- **Client**: Multi-select client filter
- **Margin Range**: Min/max margin % slider

Additional interactions:

- Cross-filtering: clicking a region/vendor/product filters all charts
- Export: CSV/Excel export for any table or chart data
- Drill-down: click through from summary to detail views

---

## 6. Data Model (Conceptual)

### Entities

```
Product
  - id
  - name
  - category
  - unit_of_measure
  - description

Vendor
  - id
  - name
  - region
  - contact_info

Client
  - id
  - name
  - region
  - contact_info

Region
  - id
  - name (province)
  - code

VendorPrice (purchase price record)
  - id
  - product_id
  - vendor_id
  - price
  - currency (EUR)
  - effective_date
  - end_date

ClientPrice (selling price record)
  - id
  - product_id
  - client_id
  - price
  - currency (EUR)
  - effective_date
  - end_date

Transaction
  - id
  - product_id
  - vendor_id
  - client_id
  - region_id
  - quantity
  - vendor_price
  - client_price
  - margin
  - margin_percentage
  - transaction_date
```

### Key Relationships

- A **Product** can have multiple **Vendors** (many-to-many via VendorPrice)
- A **Product** can be sold to multiple **Clients** (many-to-many via ClientPrice)
- A **Transaction** links a product, vendor, client, and region with actual prices
- **Regions** are associated with both vendors and clients
- Price records are time-bound (effective_date / end_date) for historical tracking

---

## 7. Non-Functional Requirements

- **Performance**: Dashboard loads within 2 seconds for up to 100k transactions
- **Responsiveness**: Works on desktop and tablet screen sizes
- **Data Freshness**: Prices updated at minimum daily
- **Access Control**: Role-based access (admin, analyst, viewer)
- **Export**: All data exportable to CSV/Excel
- **Browser Support**: Chrome, Firefox, Edge (latest 2 versions)

---

## 8. Future Considerations

- Automated price alerts when margins drop below threshold
- Vendor price negotiation tracking
- Predictive margin forecasting
- Integration with ERP/accounting systems
- Multi-currency support for cross-border vendors
- API for external data ingestion
