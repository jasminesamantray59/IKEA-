# IKEA Gifting: Customer Analytics and RFM Segmentation
An end to end data analytics project covering SQL, Python, and Power BI: customer segmentation (RFM) and churn analysis for a gifting ecommerce business. Includes data cleaning, RFM scoring, and a 3 page interactive dashboard

#**Business Problem**

The business wants to identify its most valuable customers and reduce churn among customers who are at risk of leaving. Leadership currently has no structured view of customer value, so retention efforts are reactive instead of targeted.

#**Business Questions Answered**

Who are our most valuable customers, and how much revenue do they actually contribute?
Which customers have gone quiet and are at risk of churning?
How does customer value and retention trend across time, by month, quarter, and year?
How does customer value and churn differ across geographic markets?
What specific, concrete actions should the business take for each customer segment?

#**Key Findings**

Champions represent roughly 22% of the customer base but generate close to 68% of total revenue — a clear 80/20 concentration.
Overall churn sits at 50.86% (90 day inactivity threshold), indicating retention is a significant, not marginal, business risk.
Average customer value varies sharply by segment, from a few hundred for Lost customers to several thousand for Champions.
Revenue shows clear seasonal spikes in Q4, consistent with a gifting focused product category

#**Tools and Tech Stack**

Tool	Purpose in this project
SQL Server / SSMS	- Data import, cleaning, deduplication, and exploratory querying on the full 1M+ row dataset

Python (pandas) -	RFM calculation, customer scoring, segmentation logic, and churn flagging

JupyterNotebook - Interactive development environment for the Python analysis

Power BI Desktop - Three page interactive dashboard: executive summary and RFM deep dive

DAX - Measures for customer counts, revenue totals, and average customer value

#**Concepts**

RFM Analysis — scoring customers on Recency, Frequency, and Monetary value to quantify customer worth on a comparable scale

Customer Segmentation — translating raw RFM scores into business meaningful groups (Champions, Loyal, At Risk, New, Needs Attention, Lost)

Churn Definition and Flagging — applying a fixed inactivity threshold to identify customers at risk of lapsing

Data Quality Handling — resolving mixed date formats, invalid type conversions, and duplicate detection using SQL window functions

Dimensional Modeling for BI — structuring a single unified table so multiple report pages can share one clean source without manual relationships

Interactive BI Design — slicers, bookmark based toggles, and a multi page navigation structure inside Power BI

#**Project Workflow**

Step 1 — Business Requirements Document. Defined scope, business questions, key definitions, and success criteria before any data work began.

Step 2 — SQL, Data Cleaning and Exploration. Imported both raw sheets into SQL Server, corrected data types, resolved a mixed date format issue affecting over half the dataset, removed 32,907 exact duplicate rows, and validated row counts at every step against the published UCI total.

Step 3 — Python, RFM Segmentation. Loaded the cleaned data into pandas, calculated Recency, Frequency, and Monetary value per customer, scored each customer on a 1 to 5 scale per dimension, and assigned each of the 5,881 customers to one of six segments. Added a 90 day churn flag.

Step 4 — Power BI, Dashboard Build. Merged the segmentation results back onto transaction level data to create a single analysis ready table, then built a three page report.

#**Dashboard Structure**

Page 1 — Home: project title, navigation to the two report pages, and a glossary defining Recency, Frequency, Monetary, and Churned %.

Page 2 — Business Overview: total customers, total revenue, churn %, and average customer value as headline KPIs, with a revenue/customer toggle, segment breakdowns, and month/quarter/year trend views. Filterable by month, quarter, year, country, segment, and churn status.

Page 3 — RFM Analysis: a segment performance summary table showing customer count, revenue, and average R/F/M score per segment, average customer value by segment, and churn % trended over time.
