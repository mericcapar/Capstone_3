# Capstone 3: EmporiUm East Region Sales Analysis

Power BI report analyzing four years (2022–2025) of in-store and online sales for EmporiUm, a virtual student bookstore. The report covers the **East region** (New York and Connecticut) and was built for the regional sales team.

## Links
- **Power BI report:** [View report]([https://app.powerbi.com/links/nlWBVEMWlN?ctid=bbce5c37-f181-4d0c-9310-7f877336e1cf&pbi_source=linkShare](https://app.powerbi.com/groups/me/reports/8eb301c1-03ad-450e-81c1-1686cd5db3ff/46f2283cc09c970cdb89?ctid=bbce5c37-f181-4d0c-9310-7f877336e1cf&experience=power-bi))
- **Video presentation:** coming soon

## Files
| File | Description |
|---|---|
| `Capar_capstone3.pbix` | Power BI report |
| `Capar_capstone3_report.pdf` | PDF export of the report |
| `data/` | Source data (Excel workbook and book list) |

## Data Cleaning (Power Query)
- Fixed state abbreviations (NY, CT, MA, ME) so no stores were lost.
- Removed the store sales category column (over 53,000 #N/A values) and used the Products table instead.
- Combined the online sales Year, Month and Day columns into one date.
- Appended store and online sales into one Sales table with a Channel column.
- Parsed the book list text file and matched all 90 titles to the Products table (fixed issues with "1984" and asterisks in titles)
- Built a clean Regions table from the Management Team sheet.

## Data Model
Star schema: a **Sales** fact table connected to **Date**, **Products**, **StoreLocations** and **Regions**.

## Report Pages
1. **Sales Overview:** KPI cards, monthly sales trend, sales share by state, annual sales by channel
2. **Categories & Books:** sales by category, top 10 best-selling books with authors, top 10 stores

## Key Insights
- East region sales grew from about $1.56M in 2022 to $4.24M in 2025
- Technology & Accessories is again by far the largest category
- New York makes up about 70% of the region's sales
- The New York City and Rochester stores sell about twice as much as other stores

## Tools
Power BI Desktop, Power Query (M), DAX, GitHub
