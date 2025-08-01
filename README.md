Campaign Performance Dashboard (2025)

This repository contains the code and resources for a Campaign Performance Dashboard covering the year 2025. The dashboard provides a visual representation of campaign data, including total recency, response rates, complaints, sales count, purchase history, and income breakdowns by country and product over time. It utilizes advanced data modeling techniques for insightful analysis.

Overview

Total Recency: 23

Sum of Response: 35 (13 AcceptedCmp1, 7 AcceptedCmp2, 6 AcceptedCmp3, 9 AcceptedCmp4, 0 AcceptedCmp5)  
Sum of Complain: 0 (with additional metrics: 654, 879, 362, 419)  
Total Sales Count: 90K (6K MintFishProducts, 4K MintFruits, 8K MintGoldProds, 23K MintMeatProducts, 5K MintSweetProducts, 44K MintWines)

Visualizations

Sum of Response: Pie chart showing response distribution across campaigns (13 at 37.14%, 7 at 20%, 6 at 17.14%, 9 at 25.71%).  
Sum of Recency: Gauge chart indicating the total recency value.  
Country: Categorical breakdown by country (AUS, CA, GER, IND, ME, SA, SP, US) for geographic analysis.  
Sales Count: Bar chart displaying sales distribution across MintFishProducts, MintFruits, MintGoldProds, MintMeatProducts, MintSweetProducts, and MintWines.  
Purchase History: Multi-line chart tracking purchase trends (NumCatalogPurchases, NumDealsPurchases, NumStorePurchases, NumWebPurchases) over time, segmented by income.

Categories

MintFishProducts  
MintFruits  
MintGoldProds  
MintMeatProducts  
MintSweetProducts  
MintWines

DAX Calculations

The dashboard leverages DAX to enhance data analysis:  

Total Recency Calculation: TOTAL_RECENCY = SUM(Campaign[Recency])  
Total Response Calculation: TOTAL_RESPONSE = SUM(Campaign[AcceptedCmp1]) + SUM(Campaign[AcceptedCmp2]) + SUM(Campaign[AcceptedCmp3]) + SUM(Campaign[AcceptedCmp4]) + SUM(Campaign[AcceptedCmp5])  
Sales Count by Product: SALES_COUNT = SUM(Campaign[MntFishProducts]) + SUM(Campaign[MntFruits]) + SUM(Campaign[MntGoldProds]) + SUM(Campaign[MntMeatProducts]) + SUM(Campaign[MntSweetProducts]) +  UM(Campaign[MntWines])  
Purchase Trend: PURCHASE_TREND = CALCULATE([SALES_COUNT], FILTER(ALL('Date'), 'Date'[Date] <= MAX('Date'[Date])))  
Income Share: INCOME_SHARE = DIVIDE(SUM(Campaign[Income]), CALCULATE(SUM(Campaign[Income]), ALL('Country')), 0)



