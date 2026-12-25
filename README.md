# Nike Performance Analysis Dashboard

A Power BI dashboard that brings together sales, inventory, marketing and brand ambassador performance to support business and strategy decisions.

**Tech stack:** Power BI, DAX, Power Query, Excel

## Data Model

A star schema with four fact tables (Sales, Inventory, Marketing Performance, Ambassador Impact) and shared dimensions (Date, Product, Store, Customer, Campaign, Celebrity Ambassadors), covering over 100,000 records.

![Data Model](screenshots/Data%20Model.png)

## Dashboard

### Home

![Home](screenshots/Home.png)

Landing page with navigation to each section and four headline measures: revenue, in-stock rate, conversion rate and brand lift.

### Sales Overview

![Sales Overview](screenshots/Sales%20Overview.png)

Revenue, cost, profit, quantity and margin KPIs, with top products, monthly trend, category mix and profit split by region and customer segment.

- Revenue declined 11% from 2022 to 2025 on about 10% fewer transactions, while gross margin held near 53%. The priority is sales volume rather than margin.
- Apparel and Footwear generate 78% of profit.
- Latin America contributes 8% of profit, well behind the other three regions.

### Inventory

![Inventory](screenshots/Inventory.png)

Stock, availability, turnover and days of inventory KPIs, with stock status, product movement, aging and regional efficiency.

- Stock turns about 8 times a year, with 91% of inventory records in stock.
- All 60 products with no sales are discontinued lines, which are candidates for clearance review.

### Marketing

![Marketing](screenshots/Marketing.png)

Spend, revenue, return on ad spend and engagement KPIs, with campaign type comparisons, monthly trend and target region analysis.

- TV Commercial, Email Marketing and Social Media deliver the highest return on ad spend.
- Outdoor Billboard takes the largest share of spend (18%) but returns about 40% less per dollar than TV, making it a candidate for budget reallocation testing.

### Brand Ambassador Impact

![Brand Ambassador Impact](screenshots/Brand%20Ambassador%20Impact.png)

Media value, mentions, engagement and share of voice KPIs, with athlete sentiment, sales attribution by sport and ROI by athlete.

- Attributed sales are spread evenly across athletes, with no single athlete above 12% of the total.

### Channel and Funnel Insights

![Channel and Funnel Insights](screenshots/Channel%20and%20Funnel%20Insights.png)

Revenue and profit by sales channel, the marketing funnel, spend against revenue by campaign type, and monthly units sold against stock.

- Online, Mobile App and In-Store each contribute about one third of revenue, so there is no single-channel dependency.
- About 8% of ad clicks convert.

### Ambassador and Campaign Analysis

![Ambassador and Campaign Analysis](screenshots/Ambassador%20and%20Campaign%20Analysis.png)

Contract value and attributed sales by athlete, the top five athletes by sales and media value, and marketing spend against revenue by campaign type.

- The three largest contracts (LeBron James, Kevin Durant, Cristiano Ronaldo) take about 84% of contract value but deliver about 28% of attributed sales.
- Future ambassador spend should be tested against expected sales return, not contract size or profile alone.

### Additional Pages

An inventory deep dive covers replenishment and regional turnover, and drillthrough pages give product, store and regional detail.

## Getting Started

1. Open the `.pbix` file in Power BI Desktop.
2. To view the map on the regional drillthrough page, enable map visuals under File > Options and settings > Options > Security.
3. To refresh data, update the file paths in Power Query to your local copies.

## Data Notes

- This project uses a sample dataset and neither the athelete' names are actually related to the brand nor quantitative figures represent Nike's actual performance.

## License

This project is released under the [MIT License](LICENSE.txt). 