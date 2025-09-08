# financial-performance-analysis-powerbi
financial performance analysis project. KPIs and graph visuals created in the power BI dashboard.

Project Overview
  This project analyzes an organization’s financial performance using Power BI.
  The dashboard provides actionable insights into revenue, expenses, profit, and project/department-level performance.

 Key Features
  KPIs: Total Revenue, Total Expense, Net Profit, Turnover
  Time Intelligence: YTD & MTD Income/Expense, Cumulative Expense
  Department & Project Analysis: Revenue and Expense trends
  Dynamic Insights:
  Top 10 Projects by Revenue
  Average Expense per Transaction
  Repeat Project Count (frequency of projects)

Data Model
  The project follows a Star Schema with one Fact table and multiple Dimensions:
  Fact Table: financial data (Transactions with Amount, Type, Date, Department ID, Project ID, Cost Center ID)

Dimension Tables:
  department (DepartmentID, DepartmentName)
  project (ProjectID, ProjectName, StartDate, EndDate)
  cost center (CostCenterID, Description)
  calendar (Date, Year, Month, Quarter, etc.)

Tools & Technologies
  Power BI Desktop – Data modeling, DAX measures, visualization
  Python (Google Colab) – Synthetic data generation (1000+ rows, 2023–2025)
  Excel/CSV – Data storage and input
