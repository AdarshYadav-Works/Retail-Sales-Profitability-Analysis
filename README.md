# Retail Sales & Profitability Analysis | Power BI

**Data Analyst Internship — Task 2: Data Visualization and Storytelling**

## Project overview

This project explores retail sales and profitability using the Sample Superstore dataset for 2014–2017. A three-page interactive Power BI report communicates business performance, identifies opportunities and risks, and presents strategic recommendations.

## Business objectives

- Evaluate revenue, profit, order volume and customer performance.
- Identify annual sales trends and category profitability.
- Compare regional sales and customer segment contributions.
- Examine the association between discount levels and profitability.
- Translate analytical findings into actionable business recommendations.

## Tools and dataset

- Microsoft Power BI Desktop
- Power Query for data preparation and profiling
- DAX for business measures
- Sample Superstore: 9,994 transaction lines, 21 columns, 2014–2017

## Data preparation and validation

The CSV was imported into Power Query, the query was renamed `Superstore`, data types were reviewed, and Postal Code was converted to Text because it is a geographical identifier. Converting an already numeric postal code to text does not restore lost leading zeros.

Full-dataset profiling was used to validate Row ID and the four numerical columns.

| Column | Count | Errors | Empty | Minimum | Maximum |
|---|---:|---:|---:|---:|---:|
| Row ID | 9,994 | 0 | 0 | 1 | 9,994 |
| Sales | 9,994 | 0 | 0 | 0.444 | 22,638.48 |
| Quantity | 9,994 | 0 | 0 | 1 | 14 |
| Discount | 9,994 | 0 | 0 | 0% | 80% |
| Profit | 9,994 | 0 | 0 | -6,599.978 | 8,399.976 |

Row ID had 9,994 distinct and 9,994 unique values. Repeated Order IDs were retained because one order can contain multiple transaction lines. Negative profits and zero discounts were preserved as meaningful business observations. No numerical records needed removal based on these checks.

## DAX measures

```dax
Total Sales = SUM('Superstore'[Sales])
Total Profit = SUM('Superstore'[Profit])
Total Orders = DISTINCTCOUNT('Superstore'[Order ID])
Total Quantity = SUM('Superstore'[Quantity])
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
Total Customers = DISTINCTCOUNT('Superstore'[Customer ID])
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
Average Discount = AVERAGE('Superstore'[Discount])
```

Each expression is created as a separate measure. Average Discount is an unweighted transaction-line average.

## Executive KPIs

| Metric | Result |
|---|---:|
| Total Sales | $2.30M |
| Total Profit | $286.40K |
| Profit Margin | 12.47% |
| Total Quantity | 37,873 |
| Total Orders | 5,009 |
| Total Customers | 793 |

Sales and profit are rounded as displayed on the dashboard.

## Dashboard pages

### 1. Executive Overview

Six KPI cards summarize overall performance. Year, Region and Category slicers enable interactive exploration.

![Executive Overview](Exceutive%20Overview.png)

### 2. Sales & Profit Analysis

- Annual sales trend — line chart
- Category profitability — column chart
- Sub-category profitability — horizontal bar chart
- Regional sales performance — horizontal bar chart
- Sales by customer segment — donut chart
- Profit by discount level — column chart with rule-based conditional formatting

The report uses a dark navy theme with teal highlights and coral red for negative profits in the discount chart.

![Sales Profit Analysis](Sales%20Profit%20Analysis.png)

### 3. Business Insights & Strategic Recommendations

A management briefing translates the analytical results into six business insights and recommended actions.

![Business Insights](Business%20Insights.png)

## Key findings and recommendations

| Finding | Recommended action |
|---|---|
| Annual sales recovered after 2015 and peaked in 2017. | Investigate the drivers of growth and replicate successful strategies. |
| Overall profit was approximately $286.40K with a 12.47% margin. | Review pricing and operational costs to improve margins. |
| Technology leads category profitability; Furniture contributes the least profit. | Prioritize profitable products and investigate Furniture margins. |
| West leads regional sales; South has the lowest revenue. | Assess growth opportunities and market conditions in the South. |
| Consumer accounts for approximately 50.56% of sales. | Test retention and loyalty initiatives. |
| Several higher discount levels are associated with negative total profit. | Evaluate promotions and consider margin-based discount controls. |

## Limitations

- The dataset covers historical retail transactions from 2014–2017 and does not establish current market performance.
- Discount analysis demonstrates an association, not causation. Product mix, sales volume and costs may also influence profitability.
- The sub-category chart may require scrolling to reveal all categories.
- The Business Insights page summarizes the full dataset using static text; it does not dynamically update with slicer selections.

## Repository structure

```text
Retail-Sales-Profitability-Analysis/
├── 01_Dataset/
│   └── Sample - Superstore.csv
├── 02_Power_BI/
│   └── Retail_Sales_and_Profitability_Analysis.pbix
├── 03_Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Sales_Profit_Analysis.png
│   └── 03_Business_Insights.png
├── 04_Report/
│   └── Retail_Sales_and_Profitability_Dashboard.pdf
└── README.md
```

## How to use

1. Download the PBIX file and open it in Power BI Desktop.
2. If refreshing the data, update the CSV source path in Power Query as needed.
3. Explore the report using the Year, Region and Category slicers.
4. Clear all filters to return to the full-dataset view.
5. Refer to the PDF for a static version of the report.

## Conclusion

The analysis highlights the importance of profitable growth rather than revenue growth alone. Product profitability, effective discount policies, regional opportunities and customer retention should be considered together when making retail business decisions.


## Project Files

- [Download Power BI Dashboard (.pbix)](Retail_Sales_and_Profitability_Analysis.pbix)
- [Download Dashboard Report (.pdf)](Retail_Sales_and_Profitability_Analysis.pdf)
