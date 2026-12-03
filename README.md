# DataCo Supply Chain Intelligence
### Sales, Profitability & Logistics Risk Analysis

An end-to-end Business Intelligence project built in **Microsoft Power BI** using the DataCo SMART Supply Chain dataset. The project brings commercial and logistics performance into one interactive executive report so users can explore sales, profitability, customer demand and delivery reliability.

## Dashboard Preview

![DataCo Power BI dashboard](screenshots/Screenshot%202026-12-03%20195710.png)

[Open the full-size dashboard screenshot](screenshots/Screenshot%202026-12-03%20195710.png)

## Repository Contents

| File or folder | Description |
|---|---|
| [Project report (PDF)](DataCo_REPORT.pdf) | Written project report. |
| [Dataset archive (ZIP)](Datasets.zip) | Uploaded dataset files used for the analysis. |
| [Dashboard file](Dashboard.pbix) | Power BI report file. **Note:** the current uploaded file is only 2 bytes and is not a usable Power BI report yet. Please download/re-upload the original `.pbix` file. |
| [Screenshots](screenshots/) | Dashboard screenshot previews. |

## Project Objectives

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

## Tools and Workflow

- **Microsoft Power BI Desktop** — data modeling, DAX and report development
- **Power Query** — data profiling, cleaning, transformations and dimension preparation
- **DAX** — calculated columns, KPIs and time-intelligence measures

Workflow: source data → Power Query transformation → dimension tables → relationships → DAX measures → dashboard → findings and recommendations.

## Data Model

The model uses `Fact_SupplyChain` as the central fact table, with active one-to-many relationships from:

- `Dim_Customer` → customer attributes
- `Dim_Product` → product and category attributes
- `Dim_Shipping` → shipping mode
- `Dim_Date` → calendar and time intelligence

The fact table retains its order-item grain; it is not deduplicated by Order ID.

## Dashboard Contents

The **Executive Overview** report page includes:

- KPI cards: Net Sales, Total Orders, Total Profit, Profit Margin, Total Customers and Late Delivery Rate
- Monthly net-sales trend
- Net sales by market
- Order delivery-status breakdown
- Profit by department
- Late delivery rate by shipping mode
- Top five product categories by net sales
- Slicers for Year, Market and Customer Segment

## Selected Findings — 2015 Filter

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

### Important KPI Definition

The 2015 late-delivery KPI is **11,431 late orders / 19,995 eligible non-canceled orders = 57.17%**. The delivery-status donut includes all 20,904 orders, including 909 canceled-shipping orders, so its late share uses a different denominator.

## How to Use the Project

1. Read [the project report](DataCo_REPORT.pdf) for the workflow, model, measures, findings and recommendations.
2. Download [the dataset archive](Datasets.zip) if you want to inspect the source files.
3. Open the dashboard screenshot in the [screenshots folder](screenshots/).

**Power BI file note:** replace `Dashboard.pbix` with the original exported Power BI report. The file currently in the repository is only 2 bytes, so it cannot be opened as a valid dashboard.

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
