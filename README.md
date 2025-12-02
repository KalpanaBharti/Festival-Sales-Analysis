# 📘 Festival Sales Analysis
**Author: Kalpana Bharti**

A complete **beginner‑to‑advanced** Data Analyst project analyzing festival season sales.  
This project covers **data cleaning**, **EDA**, **feature engineering**, **KPI computation**, **SQL analysis**, **business insights**, **visualization**, and **interview‑oriented explanations**.

This documentation is written in a clean, structured **RAW .md format** (similar to your example).

---

## 📁 Project Structure
```
Festival-Sales-Analysis/
│
├── festival_Sales_Analysis.ipynb      → Full analysis (EDA + KPIs + plots)
├── festival Sales Data.csv            → Dataset
├── data_cleaning.py                   → Script for preprocessing & cleaning
├── analysis_report.py                 → Script for KPI & summary generation
├── sql_queries.sql                    → SQL analysis file
└── README.md                          → Final polished documentation
```
---

## 📊 Dataset Information
The dataset contains festival‑period sales transactions with the following columns:

- **Customer Demographics:** Gender, Age Group, Marital Status
- **Geography:** State, Zone
- **Shopping Details:** Product Category, Orders, Order Value
- **Derived Metrics:** Total Amount = Orders × Order Value (computed)

These fields help understand **who buys**, **what they buy**, and **how much they spend** during festivals.

---

## 🛠️ How to Run the Project

### **1️⃣ Run using Jupyter Notebook**
Open:
```
festival_Sales_Analysis.ipynb
```
This notebook includes:
- Data loading & preprocessing
- Exploratory Data Analysis (EDA)
- Category‑wise & demographic analysis
- KPI calculation (AOV, Total Revenue, Top Categories)
- Visual insights

---

### **2️⃣ Run using Python Scripts**

#### ▶ Data Cleaning
```bash
python data_cleaning.py
```
Cleans raw CSV and exports `clean_festival_sales.csv`.

#### ▶ Generate KPI summary report
```bash
python analysis_report.py
```
Produces:
- Total Revenue
- Revenue by Category
- Top Demographics
- State‑wise performance

---

## 🔍 Workflow Summary
```
1. Load dataset
2. Clean dataset (missing values, formatting, categorical fixes)
3. Create derived metrics (Total Amount, AOV)
4. Perform EDA
5. Analyze demographics (gender, age group, marital status)
6. Analyze geographic distribution (state, zone)
7. Identify top categories
8. Compute KPIs
9. Generate insights
10. Interview preparation from the project
```
---

## 📈 Key Analyses Performed

### ⭐ Gender‑based Analysis
- Females generated **higher total revenue** than males.
- Higher **order frequency** among women.

### ⭐ Age‑group Insights
- **26–35 age group** contributed the highest revenue.
- Strong responsiveness to discounts & festival offers.

### ⭐ State‑wise Performance
Top performing states:
- Uttar Pradesh
- Maharashtra
- Karnataka

These states showed both high **order count** and high **average order value**.

### ⭐ Product Category Insights
Best‑selling categories:
- Clothing & Apparel
- Electronics
- Home & Kitchen

### ⭐ KPI Highlights
- **Total Revenue** during festival
- **AOV (Average Order Value)**
- **Units per Transaction**
- **Revenue by Category**
- **Revenue by Region**

---

## 🧠 Techniques Used

### **EDA Techniques**
- Distribution plots
- Bar charts (sorted)
- Heatmaps
- Cross‑tab comparisons

### **Feature Engineering**
- Created `Total_Amount = Orders × Order_Value`
- Categorized age groups
- Normalized product category names

### **Statistical Insights**
- Trend interpretation
- Festival uplift measurement

### **SQL Analysis**
Included in `sql_queries.sql`:
- Revenue by State
- Top 10 Categories
- Gender-wise Total Spending
- Age Group vs Orders

---

## 📜 Sample SQL Queries

### ▶ Revenue by State
```sql
SELECT State, SUM(Total_Amount) AS Revenue
FROM festival_sales
GROUP BY State
ORDER BY Revenue DESC;
```

### ▶ Top Product Categories
```sql
SELECT Product_Category, SUM(Total_Amount) AS Revenue
FROM festival_sales
GROUP BY Product_Category
ORDER BY Revenue DESC;
```

### ▶ Gender Contribution
```sql
SELECT Gender, SUM(Total_Amount) AS Total_Spend
FROM festival_sales
GROUP BY Gender;
```

---

## 🧩 Files Explained

### ✔ **festival_Sales_Analysis.ipynb**
- Complete EDA
- Demographic analysis
- Visualizations (Matplotlib / Seaborn)
- KPI report

### ✔ **data_cleaning.py**
- Cleans missing values
- Standardizes columns
- Creates derived metrics

### ✔ **analysis_report.py**
- Produces executive‑level KPI summary

### ✔ **sql_queries.sql**
- Contains ready‑to‑run SQL scripts for analyzing the dataset

---

## 🎤 Interview-Focused Insights
Include these when explaining the project:

- "Females and the 26–35 age group were the highest contributors to festival revenue."
- "UP, Maharashtra, and Karnataka dominated sales, showing both high order counts and high spending."
- "Clothing & Apparel was the best‑selling category with strong cross‑demographic performance."
- "Created actionable KPIs like AOV, Revenue Uplift, and Category‑wise Contribution."
- "Visualized trends to expose seasonal spikes and discount effectiveness."

These answers show **business reasoning + data analysis expertise**.

---

## 🎯 Tailored Mock Interview Questions
### (10 Questions Added Earlier)
Included at the end of this file.

---

## 👩‍💻 Author
**Kalpana Bharti**  
Data Analyst & Business Insights Enthusiast

---

## 📌 Additional Notes
- Can be extended with predictive modeling (time series forecasting).
- Dashboard (Tableau/Power BI) can be built using aggregated CSV.
- Perfect for **Data Analyst**, **BI Analyst**, and **Junior Data Scientist** interviews.

---

*End of document.*

