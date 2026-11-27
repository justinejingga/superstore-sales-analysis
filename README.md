# Superstore Sales Analysis & Dashboard

An end-to-end data analysis project using Excel and Power BI to find what drives sales and profit in a US retail store (2014–2017).

![Dashboard](dashboard.jpeg)

## Business Questions
1. Which category generates the most profit?
2. How do sales change from month to month?
3. Which region performs best and worst?
4. Do high discounts cause products to lose money?
5. Which state has the most customers, and does it also generate the most profit?

## Tools
- **Excel**: Power Query, XLOOKUP, PivotTables, Calculated Fields, DAX measures
- **Power BI**: KPI cards, line/bar/combo charts, slicers, conditional formatting

## Data Cleaning
- Fixed decimal and date parsing issues caused by regional locale settings (Indonesian vs US format)
- Checked for blank cells: none found
- Removed 1 duplicate row (Row ID 3407, identical to Row ID 3406), leaving 9,993 rows
- Added Year, Order Month, and Profit Margin columns
- Added a Regional Manager column using XLOOKUP

## Key Insights
1. **Technology is the most profitable category** (~145K profit, ~17% margin). Furniture has high sales (~742K) but a very low margin (~2.5%), mainly because Tables lose about 17.7K.
2. **Sales grew about 51% from 2014 to 2017**, with a clear seasonal pattern: highest in September, November and December, lowest in January and February.
3. **West performs best** (~108K profit, 14.9% margin). **Central performs worst**: its sales are higher than South's, but it has the lowest profit (~40K) and margin (7.9%).
4. **Every discount of 30% or more results in a loss.** These 1,392 transactions lost about 135K in total; without them, total profit would be ~422K instead of ~286K.
5. **California has the most unique customers (577)**, followed by New York (415) and Texas (370). Texas has the biggest loss of all states (-25.7K), likely because of its high average discount (~37%).

## Recommendation
Limit discounts to below 30%, especially for Tables and in the Central region, to protect profit.

## Files
- `superstore.xlsx`: cleaned data, PivotTables, business questions and cleaning log
- `superstore-dashboard.pbix`: Power BI dashboard
- `dashboard.jpeg`: dashboard screenshot

## Dataset
[Superstore Dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
