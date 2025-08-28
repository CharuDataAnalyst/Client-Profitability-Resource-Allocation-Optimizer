# 📊 Client-Profitability-Resource-Allocation-Optimizer  

⚡An interactive Power BI dashboard that analyzes **client profitability, project efficiency, and resource allocation** to help businesses maximize ROI.  

---

## 🚀 Project Overview
Companies often struggle to identify:
1. Which clients and projects are truly profitable?  
2. How resources (hours, people, costs) should be allocated for efficiency?  

This project provides **data-driven answers** with KPIs, trends, and drillthrough dashboards for executive decision-making.  

---

## 🛠️ Tools & Technologies
- **Power BI** → Dashboard, DAX, Drillthrough, KPI Cards  
- **SQL (PostgreSQL)** → Data Cleaning & Transformation  
- **Excel** → Validation and calculations  
- **Python (Pandas, Matplotlib)** → Exploratory Data Analysis  

---

## 📂 Dataset Schema
- Client_ID, Client_Name, Industry, Region  
- Project_Name, Project_Start_Date, Project_End_Date, Project_Type  
- Allocated_Hours, Utilized_Hours, Hourly_Rate, Total_Billed  
- Cost_to_Company, Net_Profit, Employee_Count  
- Project_Status, Client_Satisfaction_Score  
- Project_Duration, Utilization_Rate, Revenue_per_Day  

*(Data is anonymized & simulated for demonstration purposes.)*  

---

## 📊 Dashboard Features
✅ **KPI Cards** → Revenue, Net Profit, Avg. Profit Margin, Utilization Rate  
✅ **Profitability Analysis** → Revenue vs. Cost vs. Net Profit by client & project  
✅ **Resource Utilization** → Allocated vs. Utilized Hours  
✅ **Revenue per Day** → Identify the most efficient projects  
✅ **Client Satisfaction** → Financial performance + relationship health  
✅ **Drillthrough Pages** → Client/project-level deep dive  

---

## 🧮 KPI Reference (Formulas)
- **Utilization Rate** = (Utilized Hours ÷ Allocated Hours) × 100  
- **Net Profit** = Total_Billed – Cost_to_Company  
- **Revenue per Day** = Total_Billed ÷ Project_Duration  

---

## 🧩 Key Insights
- 📈 Projects with **utilization >80%** generated higher net profits  
- ⏳ Underutilized hours revealed **cost-saving opportunities**  
- 🌍 Certain regions consistently delivered **higher revenue per day**  
- 🤝 High **Client Satisfaction Scores** aligned with stronger profitability  

---

## 📊 Dashboard Preview  

![Client Profitability Dashboard](https://raw.githubusercontent.com/CharuDataAnalyst/Client-Profitability-Resource-Allocation-Optimizer/main/client%20dashboard.png)

