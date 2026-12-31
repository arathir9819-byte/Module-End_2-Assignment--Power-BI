# Module-End_2-Assignment-Power-BI
Dataset: SalesData_1000Rows_WithIssues_copy.csv

Data Cleaning and Loading:   Import the sales dataset into Power Query, Check the columns and data types and handle missing values based on the column.[ Only 2 order dates are missing so removed those rows ,in the column "Customer Name" ,null is replaced with 'unknown customer', filled blank region by taking mode,filled blank product values with the top product of its respective category using a conditional column ,since the other columns "Quantity", "UnitPrice" , "Sales" ,"Cost","Profit" are connected missing values are calculated using formula.]
 Removed duplicate rows and Standardized the OrderDate column to a consistent date format.
 Load the cleaned dataset.

 Visualizations and Insights :   Create three charts to understand the distribution of orders across regions, popular products and profit trends.

 DAX Calculations :  *Created a calculated table containing only orders from the East region (EastRegionOrders =FILTER(SalesData,SalesData[Region] = "East").
                    *Created a Calculated Column to find the difference between Profit and Cost (ProfitCostDifference =SalesData[Cost]-SalesData[Profit] ).
                    *Created a Calculated Measure to find the total profit earned from all orders (TotalProfit =SUM(SalesData[Profit]) ).
