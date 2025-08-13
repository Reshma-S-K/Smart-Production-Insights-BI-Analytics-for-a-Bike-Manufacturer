# Smart Production Insights: BI & Analytics for a Bike Manufacturer

## 📌 Overview

This project analyzes a fictional bike manufacturer’s **production** and **inventory** operations using **SQL**, **Python**, and **Power BI** to uncover inefficiencies and provide data-driven recommendations.  
The analysis focuses on manufacturing processes, waste management, and inventory performance.  
An **interactive Power BI dashboard** pulls data directly from **SQL Server**, enabling decision-makers to quickly identify trends and optimize operations.

---
## 📂File structre
```
📂 Smart Production Insights: BI & Analytics for a Bike Manufacturer/
├── 📄 Smart_Production_Insights.pbix      # Main Power BI Dashboard file
├── 📄 README.md
│
├── 📁 Dashboard_Screenshots_Features      # 📊 Visuals & KPI snapshots from the BI dashboard
│
├── 📁 Graphs                              # 📈 Visual analysis charts generated from processed data
│
├── 📁 Python_Code                         # 🐍 Python scripts for data processing & visualization
│
└── 📁 SQL_Queries                         # 🗄 SQL scripts for extracting and aggregating data

```
---

## 📂 Data Source

Dataset: [AdventureWorks Sample Database](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms)  
The dataset contains realistic manufacturing, sales, and product information for a fictional company.

---

## 🗂 Data Schema & Modeling

The data model follows a **star schema** for efficient querying and faster dashboard refresh times.  
Key datasets include:

- **Production Location** – Assembly details & location categories  
- **Production Product** – Product specifications & pricing  
- **Production ProductCategory** – Product category definitions  
- **Production ProductSubcategory** – Product subcategory details  
- **Production ProductInventory** – Stock levels of finished products  
- **Production ScrapReason** – Reasons for manufacturing waste  
- **Production WorkOrder** – Production order transactions  
- **Production WorkOrderRouting** – Work order scheduling & steps  
- **Sales SalesOrderDetail** – Detailed sales transactions

**Data Model Diagram:**  
![Data Model](https://raw.githubusercontent.com/ritik8801/Data-Analysis-of-Bicycle-Manufacturing-Company-Using-Python-SQL-and-PowerBI/main/Dashboard%20Screenshots%20and%20Features/DataModel.png)

---

## 🛠 Built With

- [Python](https://www.python.org/) – Data cleaning & transformation  
- [Power BI](https://powerbi.microsoft.com/en-us/) – Data visualization & KPI dashboards  
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) – Data storage & querying

---

## 📊 Analysis & Insights

### **Production Performance Analytics**
- Tracked **multi-year production trends** using time-series charts  
- Applied **Pareto analysis** to identify high-cost components & bottlenecks  
- Monitored **waste cost trends** with KPI tiles for year-over-year comparison  

**Dashboard Example:**  
![Production Overview](https://raw.githubusercontent.com/ritik8801/Data-Analysis-of-Bicycle-Manufacturing-Company-Using-Python-SQL-and-PowerBI/main/Dashboard%20Screenshots%20and%20Features/Production%20Overview%20Page.png)

---

### **Inventory Efficiency Dashboard**
- Measured **inventory value** & **stock levels** by production location  
- Compared **inventory turnover ratios** across multiple years  
- Created **custom KPIs** in Power BI for more accurate tracking  

**Example KPI View:**  
![Production KPI](https://raw.githubusercontent.com/ritik8801/Data-Analysis-of-Bicycle-Manufacturing-Company-Using-Python-SQL-and-PowerBI/main/Dashboard%20Screenshots%20and%20Features/Production%20Overview%20KPI.png)  

**Category Analysis:**  
![Category Analysis](https://raw.githubusercontent.com/ritik8801/Data-Analysis-of-Bicycle-Manufacturing-Company-Using-Python-SQL-and-PowerBI/main/Dashboard%20Screenshots%20and%20Features/Production%20Category%20Analysis.png)

---

## 💡 Key Takeaways
- **Data-driven manufacturing optimization** is achievable through SQL modeling, Python preprocessing, and Power BI dashboards.  
- **Waste reduction opportunities** can be identified via Pareto analysis and cost monitoring.  
- **Inventory management** improves with turnover analysis and custom KPIs.

---

## 🚀 How to Use
1. **Install SQL Server** and load the AdventureWorks sample database.  
2. **Connect Power BI** to the SQL database.  
3. Import the `.pbix` file provided in the repository.  
4. Refresh data and explore the interactive dashboards.

---

## 📜 License
This project is for educational purposes only, using the AdventureWorks sample database.
---
