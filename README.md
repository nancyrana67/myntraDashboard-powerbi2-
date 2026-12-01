# Myntra Sales & Product Analytics Dashboard

An interactive **Power BI business intelligence project** built to explore Myntra-related sales, order, brand, category, customer-city-tier, product and inventory information. The report is organised into two pages: **Sales Overview** and **Product Analysis**.

> **Project file:** `myntraDashboard.pbix`  
> **Tool:** Microsoft Power BI Desktop  
> **Report canvas:** 1920 × 1080 (Fit to Page)

---

## 1. Overview

The Myntra Sales & Product Analytics Dashboard turns order and product-level data into an interactive reporting experience. It brings key sales indicators and product performance views together so a user can explore business performance by category, brand, city tier, order status, season and product size.

The uploaded PBIX contains two report pages:
- **Sales Overview** – sales-oriented KPI visuals, orders by category and brand, a city-tier mix visual, and Category/Brand slicers.
- **Product Analysis** – product distribution, order-status distribution, city-tier revenue, brand performance, size-wise inventory and a product revenue table.

![Myntra logo](assets/myntra-logo.png)

## 2. Problem Statement

Sales and product data can be difficult to interpret when it is spread across multiple tables or viewed only as raw records. Business users need a consolidated view that helps them:

- Monitor headline sales and order indicators.
- Compare order activity across product categories and brands.
- Understand the distribution of orders across city tiers and order statuses.
- Review brand and product revenue performance.
- Examine the available size-wise inventory measures.
- Narrow the report to relevant categories or brands using interactive filters.

**Project objective:** build a clear, interactive Power BI report that makes these patterns easier to explore and supports data-informed business discussions.

## 3. Key Features

- Two-page report: Sales Overview and Product Analysis.
- KPI visuals for **Net Worth** and **Total Orders** on the Sales Overview page.
- Orders by Category clustered column chart.
- Orders by Brand horizontal bar chart.
- City-tier and category distribution visuals.
- Product distribution and order-status distribution donut charts.
- City Tier Analysis, Brand Performance and Size Wise Inventory charts.
- Product revenue detail table.
- Interactive Category and Brand slicers on the Sales Overview page, plus a Category slicer on Product Analysis.
- Page-navigation button from the Sales Overview page to Product Analysis.
- Myntra-themed report branding and custom visual assets.

## 4. Project Structure

The PBIX is a packaged Power BI report, so its internal model and report definitions are stored inside the `.pbix` file rather than as a conventional source-code folder.

A recommended GitHub repository structure is:

```text
myntra-sales-product-analytics/
│
├── myntraDashboard.pbix
├── README.md
├── assets/
│   ├── myntra-logo.png
│   ├── sales-overview-layout.png
│   ├── product-analysis-layout.png
│   ├── calendar-icon.png
│   ├── analytics-icon.png
│   ├── filter-icon.png
│   ├── product-icon.png
│   ├── rupee-icon.png
│   ├── shopping-cart-icon.png
│   ├── supply-chain-icon.png
│   └── diagram-icon.png
│
└── dataset/
    └── (Add source dataset files here if you are permitted to share them)
```

The `assets/` images above are extracted from the uploaded PBIX or generated as report-layout references from its page and visual definitions. The layout references are explanatory illustrations, **not screenshots of live Power BI chart output**.

## 5. Project Workflow

1. **Data input** – load the sales, order and product information into Power BI.
2. **Data preparation** – review data types, field quality, naming and consistency before analysis.
3. **Data model** – use the relevant order, product and seasonal-order tables in the report visuals.
4. **Measures and aggregations** – use the required aggregations for revenue, order counts, quantities and size totals.
5. **Visual development** – build KPI cards, charts, slicers and the product detail table.
6. **Interaction design** – configure slicer interactions and page navigation to make exploration easier.
7. **Validation** – check totals, filter behaviour, sorting, labels and visual readability.
8. **Publishing / sharing** – save the finished report as a `.pbix` file and share it with the intended audience.

## 6. Dataset Details

The report's visual definitions reference the following model tables and fields. This section documents the fields that are visibly used by report visuals; it does **not** assume that this is the complete list of columns in the underlying model.

| Table | Fields referenced in report visuals | How the report uses them |
|---|---|---|
| `FestiveOrders` | `Category`, `Order_ID`, `Brand_Name`, `Quantity`, `Net_Revenue`, `Selling_Price` | Orders by category, orders by brand, Category/Brand slicers and Sales Overview KPI visuals |
| `OrdersMaster` | `City_Tier`, `Quantity`, `Category`, `Order_Status`, `TOTALorders1`, `Net_Revenue` | City-tier/category distribution, order-status distribution, city-tier revenue and brand-performance analysis |
| `ProductCatalog` | `Category`, `Brand_Name`, `Product_Name`, `Season`, `totalXS`, `totalS`, `totalM`, `totalL`, `totalXL` | Product distribution, size-wise inventory and product revenue table |
| `SummerOrders` | `Category`, `Net_Revenue` | Product revenue table and Product Analysis Category slicer |

### Dataset notes

- The model contains four table names evidenced by the report's visual queries: `FestiveOrders`, `OrdersMaster`, `ProductCatalog` and `SummerOrders`.
- The PBIX report definition does not expose the original dataset's public download URL, source organisation, row counts or refresh schedule in a way that can be verified here. Add those details only when you have confirmed them from the original source.
- If the dataset is externally sourced, include its source link, author/owner, date range and usage terms here before publishing the repository.
- Do not upload private, licensed or restricted source data unless redistribution is permitted.

## 7. Executive Dashboard

The report is designed as an executive-style view: headline indicators appear alongside charts and filters, while the second page provides deeper product and order analysis.

### 7.1 Dashboard Architecture

The dashboard has two report pages with different analytical purposes:

| Page | Main purpose | Report elements |
|---|---|---|
| **Sales Overview** | High-level sales and order monitoring | Net Worth KPI, Total Orders KPI, Orders by Category, Orders by Brand, city-tier distribution, Category and Brand slicers |
| **Product Analysis** | Product mix and performance investigation | Product Distribution, Order Status Distribution, City Tier Analysis, Brand Performance, Size Wise Inventory, Product Revenue table and Category slicer |

#### Sales Overview – layout reference

![Sales Overview layout reference](assets/sales-overview-layout.png)

*This reference is based on the visual types, labels and fields stored in the uploaded report. It is a documentation illustration, not a captured Power BI screenshot.*

### 7.2 Core Dashboard KPI Cards

The Sales Overview page includes two KPI visuals:

| KPI visual label | Report field evidence | Purpose |
|---|---|---|
| **Net Worth** | `FestiveOrders.Net_Revenue` is included in the KPI query | Highlights a revenue-related headline measure |
| **Total Orders** | `FestiveOrders.Selling_Price` and `FestiveOrders.Quantity` are included in the KPI query | Provides a headline order/sales indicator |

The report definition also includes `Category` in both KPI visual queries. The exact DAX measure definitions and displayed KPI values are not documented in the report layout metadata, so confirm the underlying calculations in Power BI's model before describing them as a specific formula (for example, `SUM`, `COUNT` or `DISTINCTCOUNT`).

### 7.3 Charts and Analytical Visuals

**Sales Overview**
- **Orders by Category** – clustered column chart using `FestiveOrders.Category` and a count aggregation of `FestiveOrders.Order_ID`.
- **Orders by Brand** – horizontal bar chart using `FestiveOrders.Brand_Name` and the sum of `FestiveOrders.Quantity`.
- **City-tier / category mix** – donut chart using `OrdersMaster.City_Tier` and `OrdersMaster.Quantity`.

**Product Analysis**
- **Product Distribution** – donut chart based on `OrdersMaster.Category`.
- **Order Status Distribution** – donut chart based on `OrdersMaster.Order_Status` and `OrdersMaster.TOTALorders1`.
- **City Tier Analysis** – clustered column chart using `OrdersMaster.City_Tier` and `OrdersMaster.Net_Revenue`.
- **Brand Performance** – clustered bar chart using `ProductCatalog.Brand_Name` and `OrdersMaster.Net_Revenue`.
- **Size Wise Inventory** – clustered column chart using the product size total fields `totalXS`, `totalS`, `totalM`, `totalL` and `totalXL` from `ProductCatalog`.
- **Product Revenue** – table with brand, category, product name, season and summed `SummerOrders.Net_Revenue`.

### 7.4 Interactive Slicers and Navigation

Slicers visible in the PBIX report:
- **Category** – filters the Sales Overview visuals using `FestiveOrders.Category`.
- **Brand** – filters the Sales Overview visuals using `FestiveOrders.Brand_Name`.
- **Category** – filters the Product Analysis page using `SummerOrders.Category`.

The Sales Overview page also contains a page-navigation action button targeting the Product Analysis page. Users can select a relevant filter value and explore the report in a more focused way. Actual cross-filter behaviour should be tested in Power BI Desktop because interactions can be configured individually for each visual.

#### Product Analysis – layout reference

![Product Analysis layout reference](assets/product-analysis-layout.png)

*This reference is a documentation illustration based on the actual visual names and fields in the PBIX, not a live chart screenshot.*

## 8. Technology Stack

| Technology | Role |
|---|---|
| **Microsoft Power BI Desktop** | Report development, data modelling and interactive visualisation |
| **Power Query** | Data import and transformation workflow, where used in the PBIX |
| **DAX** | Measures and analytical calculations, where defined in the model |
| **Power BI Visuals** | KPI, clustered column, bar, donut, slicer and table visuals |
| **PBIX** | Packaged Power BI report and data-model file format |

*Power Query and DAX are listed as standard Power BI capabilities; the exact transformation steps and measure expressions should be confirmed from the model before documenting specific implementations.*

## 9. Results and Insights

The report provides a structured way to investigate:

- Which categories contribute the most order activity.
- How order quantity compares across brands.
- How orders are distributed across city tiers and categories.
- How the order mix is split by status.
- How revenue varies by city tier and brand.
- How the product catalogue is distributed across categories.
- How product sizes compare in the inventory fields.
- Which products, brands, categories and seasons appear in the revenue detail table.

**Important:** the PBIX metadata confirms the available visual analyses and fields, but the numeric chart results are not reproduced in this README. Add quantified findings (top category, leading brand, revenue total, order-status share, etc.) after checking the actual report values and filter context in Power BI.

## 10. Advantages

- Converts multiple data tables into an accessible visual report.
- Provides both high-level KPIs and detailed product analysis.
- Supports interactive exploration through slicers and page navigation.
- Makes category, brand, city-tier and order-status comparisons easier.
- Combines charts and a detail table in one report.
- Can be extended with additional measures, pages, drill-through and refreshed data.

## 11. License

No explicit open-source license is identified in the uploaded PBIX. Unless you add a license file, the project should be treated as **All Rights Reserved** by default. If you intend to make the README and project files reusable by others, choose an appropriate license and add a `LICENSE` file. Also verify the dataset and Myntra brand/logo usage permissions before public distribution.

## 12. Author

**Nancy Rana**  
BCA Student | Data Analytics & Business Intelligence

Project: **Myntra Sales & Product Analytics Dashboard**  
Tool: **Microsoft Power BI**

## 13. Acknowledgements

- Thanks to the creators and providers of the source dataset used in this project. Add the verified dataset name and source link here.
- Microsoft Power BI documentation and learning resources for supporting the report development process.
- Myntra branding assets included in the PBIX are retained here for project documentation; their use does not imply endorsement or affiliation with Myntra.

---

## How to Open the Project

1. Download or clone this repository.
2. Open `myntraDashboard.pbix` using **Microsoft Power BI Desktop**.
3. Wait for the report and model to load.
4. Navigate between **Sales Overview** and **Product Analysis**.
5. Use the slicers to explore the report.

## Future Enhancements

- Add verified dataset provenance, row counts and date coverage.
- Document the model relationships and DAX measures.
- Add year/month/date filtering if a validated date field is available.
- Add drill-through pages and richer tooltip pages.
- Include quantified business insights with screenshots exported directly from Power BI.
- Add a data refresh and publishing guide.
