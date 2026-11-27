<img width="1281" height="710" alt="Screenshot (1826)" src="https://github.com/user-attachments/assets/28a3848d-b084-4f66-b55b-91f2a0c6d50e" />
# BMW Sales & Revenue Performance Dashboard (2010–2024)

An interactive single-page Power BI dashboard analyzing BMW sales performance from 2010 to 2024 across models, regions, colors, transmission types, and sales classifications.

## Dashboard Preview
![BMW Sales Dashboard](dashboard_preview.png)

## Key KPIs
- **Total Revenue:** $19T
- **Total Units:** 253M
- **Top Model:** 7 Series
- **Avg Price:** $75K

## Key Visuals & Insights
- **Revenue Trend (2010–2024):** Line chart tracking annual revenue movement across the 15-year period.
- **Regional Performance:** Column chart comparing total revenue across global regions.
- **Model Volume Ranking:** Horizontal bar chart ranking models by total units sold.
- **Sales Classification Breakdown:** Donut chart showing revenue share across `High` and `Low` classifications.
- **Units by Model & Transmission:** Clustered column chart comparing sales volume across models and transmission types.
- **Interactive Slicers:** Sidebar filters for `Model`, `Color`, and `Region` (plus `Year` if added) for dynamic cross-filtering.

## Tools & DAX
- **Power BI Desktop**
- **DAX Measures:** `Total Revenue` (`SUMX` of `Price_USD` * `Sales_Volume`), `Total Units` (`SUM` of `Sales_Volume`), `Avg Price` (`AVERAGE` of `Price_USD`), and supporting insight measures.
