# 🏥 Hospital Emergency Room Dashboard Project

## 📚 Table of Contents
- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [Tools & Technologies](#tools--technologies)
- [ETL Workflow](#etl-workflow)
- [Dashboard Features](#dashboard-features)
- [Skills Demonstrated](#skills-demonstrated)
- [Documentation](#documentation)
- [Use Cases](#use-cases)

## 🔍 Project Overview
This project delivers a multi-page Power BI dashboard that analyzes emergency room operations using patient-level data. It provides insights into admission trends, satisfaction scores, wait times, and departmental performance. The dashboard supports healthcare administrators in making data-driven decisions to improve patient care and operational efficiency.

## 🗂️ Project Structure
- **dashboard/** – Contains Power BI dashboard files with page navigation and interactive visuals  
- **data/** – Includes raw datasets such as `Hospital ER_dataset.csv` and `Hospital Bill Dataset.xlsx`  
- **images/** – Screenshots of dashboards, Power Query steps, and folder structure  
- **Overview.docx** – STAR-method project summary optimized for business analyst and healthcare analytics roles  

## ⚙️ Tools & Technologies
- Power BI (Dashboard development, KPI visualization, page navigation)  
- Power Query (ETL, data transformation, schema standardization)  
- DAX (Calculated measures, logic for KPIs and filters)  
- Excel (Initial data inspection and descriptive analysis)

## 🔄 ETL Workflow
- Promoted headers and defined column types for consistency:
  ```m
  = Table.PromoteHeaders(Source, [PromoteAllScalars=true])
  = Table.TransformColumnTypes(...)
- Converted `Patient Admin Flag` to logical type for binary segmentation  
- Cleaned and standardized fields such as gender, race, department referral, and satisfaction score  
- Created calculated columns for admission status, wait time buckets, and satisfaction score categories  

## 📊 Dashboard Features
- **KPI Tiles** – Total Patients, Avg. Wait Time, Satisfaction Score, Admissions  
- **Line Charts** – Daily and monthly trends for key metrics  
- **Pie Charts** – Staff sufficiency by role and department  
- **Bar Charts** – Patient distribution by department, age group, and visit reason  
- **Matrix & Heatmaps** – Satisfaction scores by department and time of day  
- **Page Navigation** – Tabs for Consolidated View, Monthly View, Details, and Key Takeaways  

## 🧠 Skills Demonstrated
- Data Cleaning & Transformation (ETL)  
- Relational Modeling & DAX Logic  
- KPI Definition & Visualization  
- Page Navigation & UX Design in Power BI  
- Healthcare Operations & Patient Experience Analytics  

## 📄 Documentation
- **Overview.docx** explains the project using the STAR method, with keywords aligned to business analyst and healthcare data analyst job descriptions  
- **Images folder** includes:
  - Power BI dashboard screenshots (Consolidated, Monthly, Details, Key Takeaways)  
  - Power Query Editor steps  
  - Project folder structure  

## 🚀 Use Cases
- Business Analyst Portfolio  
- Healthcare Analytics Case Studies  
- LinkedIn/GitHub Project Showcases  
- Hospital Operations & Patient Experience Strategy
