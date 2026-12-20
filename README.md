# Dataco Global Analysis (2015 - 2018)
![Header Image](Dataco%20global.png)

## The Executive Summary
An analysis of 180,519 sales records for Dataco global shows strong overall revenue of $36.78M, 384K units sold and $3.9M in total profit(a ~10.8 % profit margin), with an average delivery time of 3.50 days. The two page interactive Power BI dashboard (Home and More insights) connects a star schema data model(FactSales and dimension tables) to help leadership monitor revenue, profitability, customer segments and late delivery risk in real life.

## Business Context
Dataco is a global retail supply-chain business selling across multiple markets, departments and customer segments. Because order volume is high and shipping on different regions, management needs one clear view that connects sales performance with fulfillment reliability. Without tracking both together, strong revenue in region or category can hide slow deliveries or thin profit margins.

## Objectives
The objectives of this dashboard is to turn Dataco global's raw order and shipping logs into a clear, decision-ready reporting tool that allow stakeholders to:
* Track top-level KPIs(Total Sales Total Quantity Sold, Total Profit, Average Delivery Time) with Year on Year comparison.
* Compare sales performance across markets, products and customer segments.
* Monitor profitability by department an sales trends over time.
* Identify product categories with the highest late delivery risk to improve shipping reliability.
  
## Data Overview 
The data is Dataco global's sales log, exported as a CSV file. It starts from 2015 - 2018 and contains 180,519 rows across 12 columns. It contains two dashboard pages; Page 1- Home and Page 2- More insights(Sales over time, sales by departments and region, profit n=by department and late delivery risk by category).

## Key Findings 
* The business generated $36.78M in total sales, 384K units sold and $3.97M in total profit and averaging 3.50 days er delivery
* Fan shop leads all departments in profit followed by Apparel, golf and footwear-making these the core profit drivers.
* Revenue is broken down clearly by market, product and customer segment o the home page allowing quick filtering to see which segments drive the largest share of revenue.
* The lae delivery risk by category chart sufaes whch product ines face the highest shipping delays, giving operations a targeted list for logistics review

## Data Cleaning And Transformation
Before building the dashboard, the raw dataset 180,519 order records) was cleaned and structured in power query and modeled into star schema in Power BI:
* Standardized datefields for time intelligence analysis and ormatted numerics
* Split the flat raw dataset into central fact table and four lookup dimension tables(DimCustomer, DimDate, DimLocation, DimProduct) linked by unique keys( Customer ID, Product ID, Location key)
* Created and marked dedicated DimDate table to support Year over Year comparisons and time-series trends.
* Grouped all calculated DAX metrics inside dedicated Measures tables to keep model clean and easy to maintain.

## Detailed Findings And Analysis
* Strong top-line revenue and profitability: Dataco global generated $36.78M in totl sales across 384K units sold, producing $3.97M in total profit.
* Core profit drivers: On the more insights page, Fan shop leads all departments in total profit(~$1.05M+) followed by Apparel, Golf and Footwear showing that handful of departments genearate the bulk of the compny's earnings.
* Consistent sales monitoring across time and regions: The sales over time line chart and sales by department and region visual allow leadership to spot seasonal peaks, dips and regional revenue concentration at a glance.
* Customer & market breakdown: Slicrs for customer segment, order region and category name pair with sales by market, sales by product and sales by segment on the home page, making it easy to isolate which customer groups derive the largest revenue shae.

## Recommendations
* Focus inventory and marketing on top profit departments: Protect stock availability and promotional budgets for Fan shop, Apparel, Golf and Footwear as they drive the largest share of profit.
* Use the late delivery risk by category chart to investigate the top 3-5 delayed categories- checking whether carrier selection, warehouse dispatch times or shipping lad-time promises need adjustment.
* Filter Order Profit Per Order for negative-profit rows in FactSales to catch heavy discounting, high shipping costs or unprofitable product/region combinations.
* Continue monitoring Average Delivery Time alongside Total Sales each quarter so revenue growth doesn't come at the cost of slower fulfillment

## Tools Used
* Microsoft Power BI: Data modeling(Star schema), DAX calculations, interactive report designs, slicers and page navigators(Home/More Insights)
* Power Query: Data cleaning, transformation and splitting dataset into fact and dimension tables.
* DAX(Data Analysis Expressions): Building KPI cards, Year over Year variance measures and calculated metrics stored in dedicated Measures table

## Conclusion
The Datac Global Dashboard turns 180519 raw order and shipping records into a clean, interactive two-page reporting solution. By connecting sales, profitability, customer segmentation and delivery performance in a single star-schema a model, it gives business leaders a clea view of what drives revenue($36.78) and profut ($3.97M) while pinpointing where fulfillment risk needs attention.
