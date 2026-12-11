# Syntecxhub_Customer_Segmentation_using_RFM_Analysis
Customer segmentation analysis using RFM (Recency, Frequency, Monetary) in Power BI to explore purchasing behaviour, customer value and business insights.

Customer Segmentation Analysis Using RFM | Power BI

1. Project Overview
This project explores customer segmentation using RFM (Recency, Frequency, Monetary) analysis to evaluate purchasing behaviour, identify valuable customer groups and uncover patterns that can support business decision-making.

The analysis was developed in Microsoft Power BI using Power Query and DAX.

Tools & Technologies: Microsoft Power BI, Power Query, DAX, Microsoft Excel.

 2. Data Preparation and Modelling
The dataset was imported from Excel into Power BI and prepared using Power Query.

Data preparation involved:
- Removing unnecessary columns to streamline the dataset.
- Reviewing and adjusting data types to support the required analysis.
- Examining existing table relationships and data model structure.

Additional customer attributes were created using DAX. DATEDIFF was used to calculate customer ages, while SWITCH was used to categorise customers into age groups for demographic analysis.

3. RFM Calculations and Customer Segmentation
A dedicated measures table was created to organise the calculations used throughout the analysis.

Three key RFM metrics were calculated:

-Recency: DATEDIFF was then used to calculate the number of days since their last purchase. MAXX and FILTER were used to identify each customer's most recent transaction date. 
- Frequency: DISTINCTCOUNT was used to calculate the number of unique orders per customer.
- Monetary: SUM and ALLEXCEPT were used to calculate total customer spending while retaining customer-level context.

A separate RFM table was created to calculate individual customer values and scores. SWITCH and PERCENTILE.INC were used to assign scores ranging from 1 to 5.

The scoring approach considered the direction of each metric:
- Recency scores decreased as the number of days since the last purchase increased.
- Frequency scores increased with higher purchase frequency.
- Monetary scores increased with higher customer spending.

The individual scores were concatenated to generate a combined RFM score. This score was then linked to a separate Segments table to assign customers to predefined customer segments.

DAX Functions Used: DATEDIFF, MAXX, FILTER, DISTINCTCOUNT, SUM, ALLEXCEPT, SWITCH, PERCENTILE.INC and SUMMARIZE.

4. Dashboard Structure

The interactive dashboard consists of four pages:
Page 1: Customer Demographics

Provides an overview of the customer base, exploring age groups, gender, marital status, geographical distribution, total sales and customer counts.

Page 2: RFM Customer Segmentation

The main analysis page, examining customer distribution and sales across segments, alongside Recency, Frequency and Monetary comparisons.

Page 3: Customer Details
Provides a customer-level view containing contact information, assigned customer segments and total sales.

Page 4: Understanding RFM Analysis

An additional information page explaining the RFM methodology, its key metrics and business importance. It also includes customer segment descriptions and suggested marketing recommendations.

5. Key Findings and Insights

Customer Demographics
- Age: Customers aged 55–64 recorded the highest total sales among the age groups.
- Gender: Female customers contributed more to total sales than male customers.
- Marital Status: Married customers generated more total sales than unmarried customers.
- Geography: The United States recorded the highest sales across the geographical markets analysed.

Customer Segmentation
- Customer Distribution: New Customers, Cannot Lose Them and Promising had the highest customer counts.
- Sales Contribution: Champions, Loyal and At Risk were the leading segments in terms of total sales.
- New Customers: Despite relatively high Recency and Frequency scores, this segment recorded comparatively low Monetary values, suggesting an opportunity to increase customer spending.
- Potential Loyalists: Displayed relatively average Recency, high Frequency and low Monetary values, highlighting an opportunity to increase purchase value through targeted marketing and cross-selling.

Further Exploration

A drill-down into individual customer records revealed that high-spending customers within the 55–64 age group predominantly belonged to the Champions segment. This highlights the importance of this demographic in the company's customer base and the potential value of customer retention strategies.

6. Conclusion
The analysis demonstrates how RFM segmentation can help businesses understand customer purchasing behaviour, distinguish between customer value segments and identify opportunities for targeted marketing and customer retention.

The project also provided practical experience in data preparation, data modelling, DAX calculations, customer segmentation and interactive dashboard development.

7. Learning Reflection

This project was part of my ongoing journey in learning Power BI and developing my data analytics skills. I used a YouTube tutorial as a reference, particularly for dashboard layout and visual selection, while exploring and implementing the data preparation, DAX calculations and RFM segmentation along the way.

Not every step came easily, and several concepts required independent research and experimentation to understand and apply. This project provided an opportunity to move beyond theoretical knowledge and gain practical experience in data modelling, analytical calculations and interpreting business data.

8. Acknowledgements

The dashboard layout and visual design were inspired by a YouTube tutorial by Chiamaka Igwe, link: https://www.youtube.com/watch?v=pE-zMYRrZCs 

The tutorial served as a reference for dashboard design and visual selection. The data preparation, DAX implementation, RFM calculations and additional analytical exploration were adapted and developed throughout my learning process.
