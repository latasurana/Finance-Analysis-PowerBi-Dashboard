# Finance-Analysis-PowerBi-Dashboard 

**Financial Analysis**

**Financial Transactions Analytics Dashboard | Power BI**

**Project Overview**

This project analyses over 50,000 financial transactions across multiple customer segments, transaction channels, and states in India. 

The dashboard provides real-time visibility into transaction performance, customer behaviour, operational efficiency, 

revenue generation, and risk monitoring.

The objective is to transform raw financial transaction data into actionable business insights that help management improve 

customer experience, optimize revenue streams, and monitor operational risk.

**Customers Dataset**

•	Total Customers: 5,000 

**•	Attributes: **

o	Customer ID 

o	Gender 

o	State 

o	Occupation 

o	Customer Segment 

o	Annual Income 

o	Join Date 

**Transactions Dataset**

•	Total Transactions: 50,069 

•	Attributes:

o	Transaction ID 

o	Customer ID 

o	Transaction Type 

o	Transaction Status 

o	Amount 

o	Fee Amount 

o	Tax Amount 

o	Channel 

o	Risk Score 

o	Fraud Indicator

** Tools**
 
•	𝐌𝐢𝐜𝐫𝐨𝐬𝐨𝐟𝐭 𝐄𝐱𝐜𝐞𝐥 - Data Cleaning & Transformation

•	𝐏𝐨𝐰𝐞𝐫 𝐁𝐈 - Power Query, Data Modelling, DAX and measures, Data Visualization, Dashboard creation

<img width="924" height="514" alt="image" src="https://github.com/user-attachments/assets/19b3d84b-6b20-4fc1-8c24-bd144e23ab7a" />


Data Cleaning & Transformation

Before building the dashboard, the following cleaning steps were performed:

Handling Missing Values

•	Found 24 missing values in the Fee Amount column. 

•	Replaced missing values with 0 to ensure accurate revenue calculations. 

Date Standardization

•	Converted transaction dates into proper date format. 

•	Created Calendar Table for: 

o	Year 

o	Quarter 

o	Month 

o	Date Hierarchy 

Data Modeling


Created a Star Schema Model:

                Calendar Table
                
                       |
      
            Customers ----- Transactions



Benefits:

•	Faster report performance 

•	Efficient filtering 

•	Better DAX calculations 
<img width="924" height="514" alt="image" src="https://github.com/user-attachments/assets/264551fe-2ed7-4ccb-bd7b-989891e37462" />

<img width="940" height="487" alt="image" src="https://github.com/user-attachments/assets/9c92631b-cee4-4284-b345-2931e72a8ac5" />

________________________________________

Executive Summary

Total Transaction Amount

₹456.14 Million

This represents the total value processed through the platform.

________________________________________
Total Transactions

50,069 Transactions

Indicates strong transaction activity across the customer base.

________________________________________
Average Transaction Value

₹9,110

Shows the average amount processed per transaction.

________________________________________
Total Fee Revenue

₹727,094

Represents revenue generated through transaction-related fees.
________________________________________
Transaction Success Rate

85.74%

Most transactions are successfully completed.

________________________________________
Failed Transactions

10.19%

Represents operational inefficiencies requiring attention.

________________________________________
Fraud Transactions

1.26%

A relatively low fraud rate but still important for risk monitoring.

________________________________________
Dashboard Pages   

Page 1: Executive Overview

The Executive Dashboard provides a high-level summary of business performance.

Key KPIs

•	Total Transaction Amount 

•	Total Transactions 

•	Average Transaction Value 

•	Total Fee Revenue 

•	Success Rate 

•	Fraud Rate 

Business Value

Allows leadership teams to quickly understand:

•	Business growth 

•	Revenue performance 

•	Transaction trends 

•	Customer engagement 

________________________________________
State-wise Performance Analysis

Top 5 States by Transaction Value
State	Amount

Maharashtra	₹68.33 Million

Karnataka	₹52.90 Million

Gujarat	₹50.09 Million

Tamil Nadu	₹44.94 Million

Uttar Pradesh	₹43.63 Million

Key Insight

Maharashtra generated the highest transaction volume, contributing approximately 15% of total business value.

Recommendation


Focus marketing and customer acquisition strategies on Maharashtra and Karnataka as they represent the strongest markets.
________________________________________
Customer Segment Analysis

Revenue Contribution by Customer Segment

Segment	Transaction Amount

Retail	₹248.35 Million

Premium	₹84.49 Million

SME	₹72.00 Million

Corporate	₹30.86 Million

Wealth	₹20.45 Million

Key Insight

Retail customers contribute over 54% of total transaction value, making them the primary revenue driver.

Recommendation

Develop loyalty programs and personalized offers for Retail customers to improve retention.

________________________________________
Transaction Type Analysis

Top Transaction Types by Amount

Transaction Type	Amount

Loan EMI	₹131.15 Million

Transfer	₹120.85 Million

Deposit	₹68.82 Million

Investment	₹49.19 Million

Card Payment	₹26.87 Million

**Key Insight**


Loan EMI transactions account for the largest share of transaction value.
**
Business Impact
**
This indicates strong lending activity and recurring payment behavior among customers.

________________________________________
**Channel Performance Analysis**

Top Channels by Transaction Value

**Channel	Amount**

UPI	₹66.09 Million

Branch	₹65.66 Million

ATM	₹65.33 Million

POS	₹64.91 Million

Auto Debit	₹64.63 Million
**
Key Insight**

UPI is the most utilized digital channel, highlighting customer preference for instant digital payments.
**
Recommendation**

Invest further in digital payment infrastructure and mobile banking services.

________________________________________
**Year-wise Transaction Trends**

**Year	Amount**

2023	₹137.07 Million

2024	₹135.62 Million

2025	₹137.53 Million

2026*	₹45.38 Million

*2026 contains partial-year data.

**Key Insight**

Transaction volume remained consistently strong between 2023 and 2025, indicating stable customer engagement.

________________________________________
**Risk & Fraud Analysis**

Fraud Monitoring

•	Fraud Transactions: 1.26% 

•	Non-Fraud Transactions: 98.74% 

**Business Value
**
Continuous fraud monitoring helps:

•	Reduce financial losses 

•	Improve customer trust 

•	Enhance regulatory compliance 

________________________________________
**Risk Score Analysis**

The Risk Score column enables:

•	High-risk transaction identification 

•	Fraud detection

•	Compliance monitoring 

Recommendation

Implement automated alerts for transactions exceeding predefined risk thresholds.
________________________________________
**Business Insights**

•	Maharashtra dominates transaction activity with over ₹68 Million in transaction value.

•	Retail customers contribute more than half of the total business volume.

•	Loan EMI and Transfer transactions together account for over 55% of total transaction value.

•	UPI continues to be the preferred transaction channel, reflecting India's growing digital payment adoption.

•	Despite a high success rate of 85.74%, the platform still experiences over 10% failed transactions, presenting  

opportunities for operational improvement.

**
Business Recommendations**

Improve Transaction Success Rate

Reduce failed transactions through:

•	Better system monitoring 

•	Error tracking 

•	Process optimization 
________________________________________
**Focus on High-Value States**

Expand operations and marketing in:

1.	Maharashtra 
2.	Karnataka 
3.	Gujarat 
________________________________________
**Strengthen Retail Customer Programs**

Since Retail customers generate most revenue:

•	Introduce rewards programs 

•	Offer personalized promotions 

•	Improve retention strategies 

________________________________________
**Promote Digital Channels**

Increase adoption of:

•	UPI 

•	Mobile Banking 

•	Auto Debit 

to reduce operational costs.

________________________________________
**Enhance Fraud Monitoring**

Deploy real-time fraud detection models using:

•	Risk Score 

•	Transaction Pattern Analysis 

•	Custoer Behavior Analysis


**Project Outcome**

•	✔ Analyzed 50,069 financial transactions

•	✔ Integrated 5,000 customer records

•	✔ Built a scalable star schema data model

•	✔ Generated insights worth ₹456 Million+ in transaction value

•	✔ Identified key customer segments, states, channels, and transaction types driving business performance

•	✔ Enabled data-driven decision-making through interactive Power BI dashboards


**Key Takeaways**
•	Generated ₹456.14 million in transaction value from 50,069 transactions. 

•	Maintained a strong 85.75% success rate. 

•	Retail customers contributed 54%+ of total transaction value. 

•	Maharashtra emerged as the highest-performing state. 

•	Loan EMI transactions generated the highest revenue. 

•	Fraud rate remained low at 1.26%. 

•	July 2025 recorded the strongest monthly performance.



