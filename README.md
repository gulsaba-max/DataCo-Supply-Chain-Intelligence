# DataCo Supply Chain Intelligence
### Sales, Profitability & Logistics Risk Analysis

An end-to-end Business Intelligence project built in **Microsoft Power BI** using the DataCo SMART Supply Chain dataset. The project brings commercial and logistics performance into one interactive executive report so users can explore sales, profitability, customer demand and delivery reliability.

## Repository contents

| File | Description |
|---|---|
| [`dashboard.pbix`](dashboard.pbix) | Power BI report file containing the **Executive Overview** dashboard. Open it with Power BI Desktop. |
| [`DataCo_Final_Assignment (1).pdf`](%22DataCo_Final_Assignment%20(1).pdf) | 20-page project report documenting the workflow, data model, DAX measures, dashboard design, findings and recommendations. |

## Project objectives

- Prepare and profile the source data using Power Query.
- Build a star-schema data model for analytical reporting.
- Create DAX measures for sales, profitability, customers, orders and delivery performance.
- Develop an interactive executive dashboard with KPI cards, charts and slicers.
- Identify evidence-based commercial opportunities and logistics risks.

## Dataset

**DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS**  
Authors: Fabian Constante, Fernando Silva and António Pereira (2019), Mendeley Data, Version 4.

- [Dataset and documentation](https://data.mendeley.com/datasets/8gx2fvg2k6/4)
- Main source file: `DataCoSupplyChainDataset.csv`
- Records: **180,519** order-item rows
- Original columns: **53**
- Distinct orders: **65,752**
- Distinct customers: **20,652**
- Distinct products: **118**
- Date range: **1 January 2015 – 31 January 2018**

The fact-table grain is one order item. Repeated order IDs are valid and are counted distinctly for order-level measures.

## Tools and workflow

- **Microsoft Power BI Desktop** — data modeling, DAX and report development
- **Power Query** — data profiling, cleaning, transformations and dimension preparation
- **DAX** — calculated columns, KPIs and time-intelligence measures

Workflow: source data → Power Query transformation → dimension tables → relationships → DAX measures → interactive dashboard → findings and recommendations.

## Data model

The model uses `Fact_SupplyChain` as the central fact table, with active one-to-many relationships from:

- `Dim_Customer` → customer attributes
- `Dim_Product` → product and category attributes
- `Dim_Shipping` → shipping mode
- `Dim_Date` → calendar and time intelligence

The fact table retains its order-item grain; it is not deduplicated by Order ID.

## Dashboard contents

The **Executive Overview** report page includes:

- KPI cards: Net Sales, Total Orders, Total Profit, Profit Margin, Total Customers and Late Delivery Rate
- Monthly net-sales trend
- Net sales by market
- Order delivery-status breakdown
- Profit by department
- Late delivery rate by shipping mode
- Top five product categories by net sales
- Slicers for Year, Market and Customer Segment

## Selected findings — 2015 filter

The following figures apply specifically to **2015**, with Market and Customer Segment set to All. They are recorded transaction measures, not audited realized revenue.

| KPI | 2015 result |
|---|---:|
| Net Sales | **$11.09 million** |
| Total Profit | **$1.32 million** |
| Total Orders | **20,904** |
| Profit Margin | **11.89%** |
| Total Customers | **10,131** |
| Late Delivery Rate | **57.17%** |

Additional observations from the 2015 analysis:

- LATAM led recorded net sales at approximately **$4.56 million**, followed by Europe at **$4.41 million**.
- Fan Shop generated the highest recorded department profit, approximately **$653,753**.
- Fishing was the highest net-sales product category, at approximately **$2.24 million**.
- First Class shipments showed a **100% late-delivery rate** in the 2015 analysis; this is a signal to investigate service commitments and shipment records, not proof of a cause.

### Important KPI definition

The 2015 late-delivery KPI is **11,431 late orders / 19,995 eligible non-canceled orders = 57.17%**. The delivery-status donut includes all 20,904 orders, including 909 canceled-shipping orders, so its late share uses a different denominator.

## How to open the dashboard

1. Download [`dashboard.pbix`](dashboard.pbix) from this repository.
2. Open the file in **Microsoft Power BI Desktop**.
3. Use the Year, Market and Customer Segment slicers to explore the report.
4. Clear slicer selections to return to the overall report context.

The report file is provided as a Power BI artifact; a Power BI Desktop installation is required to interact with it.

## Recommendations

- Investigate First Class and Second Class delivery performance using actual versus scheduled shipping durations and regional patterns.
- Review demand and inventory availability for Fishing and other leading categories.
- Assess profit margin alongside sales before making product or market expansion decisions.
- Compare equivalent time periods and keep canceled orders separate when monitoring delivery KPIs.

## Limitations

- The dataset is historical and ends in January 2018.
- Recorded sales and profit include transaction records across order statuses; they are not proof of cash receipts.
- Shipping-duration averages are order-item weighted, while delivery rates use distinct orders.
- The data shows associations and does not establish the causes of late delivery.
- The findings above are specific to the stated 2015 filter and should not be generalized to the full dataset.

## Author

**Saba Gul**  
BS Data Science — City University of Science & Information Technology, Peshawar  
Section F | Roll No. 15277

---

*Academic project for Data Warehousing and Business Intelligence.*