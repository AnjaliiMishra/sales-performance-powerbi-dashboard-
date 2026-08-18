# Sales Performance Dashboard

An interactive Power BI dashboard built to analyze sales performance across time, regions, product categories, and top-performing products.

## Dashboard

- Total Sales
- Total Orders
- Average Order Value (AOV)
- Monthly Sales Trend
- Sales by Region
- Sales by Category
- Top 5 Products by Sales
- Interactive Region slicer

## Data Model

The project uses three related tables:

- **Orders** — transaction-level sales data
- **Customers** — customer, region, and segment information
- **Products** — product and category information

```text
Customers (1) ───── (*) Orders (*) ───── (1) Products
```

## Power BI Skills Demonstrated

### Power Query
- Excel data import
- Data-type validation and correction
- Date conversion
- Data preparation before modelling

### Data Modelling
- One-to-many relationships
- Customer-to-order relationship
- Product-to-order relationship

### DAX

```DAX
Total Sales = SUM(Orders[SalesAmount])

Total Orders = COUNT(Orders[OrderID])

Average Order Value =
DIVIDE([Total Sales], [Total Orders])

Total Units = SUM(Orders[Quantity])
```

### Visual Analytics
- KPI cards
- Line charts
- Bar charts
- Top N filtering
- Interactive slicers
- Cross-filtering

## Key Business Observations

The dashboard can be used to investigate:

- Monthly sales fluctuations and unusually strong/weak periods
- Regional sales performance
- Category-level revenue differences
- Top-performing products
- Differences between revenue and unit volume

The dashboard is designed to answer **what is happening** first; deeper analysis can then investigate **why it is happening**.

## Tools

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel

## Project Files

```text
sales-performance-powerbi-dashboard/
├── Sales_Performance_Dashboard.pbix
├── PowerBI_Sales_Dashboard_Data.xlsx
├── README.md
└── screenshots/
    └── dashboard.png
```

## Future Enhancements

- Year-over-year and month-over-month growth
- Profit and margin analysis
- Advanced DAX measures
- Drill-through pages
- Tooltips and bookmarks
- Dynamic KPI selection
- Advanced time-intelligence analysis
- More polished executive dashboard layout
