# Vendor Performance Analysis

An end-to-end Python and SQL analysis of vendor and brand performance for a liquor retail and wholesale business. The project combines six raw tables (over 15 million rows) into a single vendor-level summary, then uses it to find pricing gaps, procurement risk, slow-moving stock and capital tied up in unsold inventory.

## Project Overview

Retail and wholesale businesses lose money through inefficient pricing, slow inventory turnover and over-reliance on a few suppliers. This project answers the following business questions:

- Which brands have low sales but high profit margins and need promotion or pricing changes?
- Which vendors and brands drive the most sales?
- How much of total procurement depends on the top vendors?
- Does bulk purchasing reduce the unit price?
- Which vendors have low inventory turnover (excess or slow-moving stock)?
- How much capital is locked in unsold inventory, and which vendors contribute most?

## Tools and Technologies

- **Python:** pandas, NumPy, Matplotlib, Seaborn, SciPy
- **SQL / SQLite:** data ingestion, CTE-based joins and aggregation (SQLAlchemy, sqlite3)
- **Power BI:** dashboard built from the final summary table
- **Jupyter Notebook:** main analysis workflow

## Dataset

Six CSV files were loaded into a SQLite database (`inventory.db`) in chunks of 100,000 rows.

| Table | Records | Description |
|---|---|---|
| begin_inventory | 206,529 | Inventory on hand at the start of the period |
| end_inventory | 224,489 | Inventory on hand at the end of the period |
| purchases | 2,372,474 | Purchase order lines with vendor, price, quantity and dollars |
| purchase_prices | 12,261 | Retail and purchase price per brand and vendor |
| sales | 12,825,363 | Sales transactions with quantity, dollars and excise tax |
| vendor_invoice | 5,543 | Invoice-level quantity, dollars and freight per PO |

## Methodology

1. **Data ingestion:** loaded the CSV files into SQLite in chunks to handle the large sales and purchases tables.
2. **Exploring the tables:** traced a single vendor across purchases, prices and invoices to understand how the tables relate.
3. **Building the summary table:** one SQL query with three CTEs (freight, purchases, sales), left-joined on vendor and brand. Result: `vendor_sales_summary` with 10,692 rows.
4. **Cleaning:** converted Volume to numeric, filled 178 missing sales values with 0 (purchased but never sold), and stripped whitespace from vendor names.
5. **Feature engineering:** added Gross Profit, Profit Margin, Stock Turnover and Sales-to-Purchase Ratio.
6. **Exploratory data analysis:** summary statistics, distributions, box plots and a correlation heatmap. Rows with non-positive gross profit, profit margin or sales quantity were removed, leaving 8,564 rows.
7. **Analysis and visualization:** answered each business question with Python, then exported the final table for Power BI.

## Key Insights

- The top 10 vendors account for **65.69%** of all purchase dollars. Diageo North America alone contributes 16.30%.
- Large orders have an average unit price of **$10.78**, against **$39.07** for small orders, about **72% lower**.
- **198 brands** sit below the 15th percentile of sales but above the 85th percentile of profit margin, making them candidates for promotions or price changes.
- Purchase quantity and sales quantity are almost perfectly correlated (0.999), but faster stock turnover does not mean higher profit (correlation with profit margin: -0.055).
- The ten slowest vendors have an average stock turnover between 0.62 and 0.82, which points to excess stock. Alisa Carr Beverages is the lowest.
- Diageo North America holds the most capital in unsold inventory (about **$984K**), followed by Jim Beam Brands ($761K) and Pernod Ricard USA ($647K).

## Recommendations

- Run targeted promotions or small price reductions on the low-sales, high-margin brands.
- Diversify the vendor base to reduce dependence on the top 10 vendors.
- Use bulk purchasing where demand supports it, while keeping inventory under control.
- Cut order quantities or clear stock for low-turnover vendors.
- Improve demand forecasting for the largest vendors to free up working capital.
- Investigate loss-making products and unusually high freight costs found during EDA.

## Project Structure

```
Vendor-Performance-Analysis/
├── data/                                      # raw CSV files
├── Vendor_performance_analysis_EDA.ipynb      # ingestion, SQL exploration, summary table
├── Vendor_Perfomance_Analysis_Python.ipynb    # EDA and business analysis
├── Vendor Performance Analysis Report.docx    # full project report
└── README.md
```

Adjust the names to match your repository.

## How to Run

1. Install Python 3 and the required libraries:
   ```
   pip install pandas numpy matplotlib seaborn scipy sqlalchemy jupyter
   ```
2. Place the raw CSV files in the `data` folder.
3. Run `Vendor_performance_analysis_EDA.ipynb` to build `inventory.db` and the `vendor_sales_summary` table.
4. Run `Vendor_Perfomance_Analysis_Python.ipynb` to reproduce the analysis and charts.

## Author

**Dibas Basnet**
Computer Engineering student and aspiring data analyst
GitHub: [github.com/dibas-basnet](https://github.com/dibas-basnet)
