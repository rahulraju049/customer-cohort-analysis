# 📊 Customer Cohort Analysis & Retention Analytics using Python

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Project Overview
This project performs **Customer Cohort Analysis** to understand customer retention behavior, identify churn trends, and generate actionable business insights.

Using transactional customer data, customers are grouped into **monthly cohorts** based on their first purchase month, and their retention is tracked over time.

This helps businesses answer:
- How many customers return after their first purchase?
- Which cohorts retain best?
- Where does churn happen most?

---

## 🎯 Objectives
- Analyze customer purchasing behavior over time
- Measure monthly customer retention rates
- Identify early churn patterns
- Detect loyal customer segments
- Provide data-driven business recommendations

---

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| Python | Programming |
| Pandas | Data Cleaning & Analysis |
| NumPy | Numerical Operations |
| Matplotlib | Visualization |
| Seaborn | Heatmap Visualization |
| Jupyter Notebook | Development |

---

## 📂 Dataset Features
Typical fields used:
- **CustomerID** – Unique customer identifier
- **InvoiceDate** – Transaction date
- **InvoiceNo** – Invoice number
- **Quantity** – Items purchased
- **UnitPrice** – Product price
- **Country** – Customer location

---

## ⚙️ Project Workflow

### 1️⃣ Data Cleaning
- Removed null values
- Removed duplicate entries
- Converted dates into datetime format

### 2️⃣ Feature Engineering
- Extracted **Invoice Month**
- Created **Cohort Month**
- Calculated **Cohort Index**

### 3️⃣ Cohort Matrix Creation
Built a retention table using:
- Rows → Cohort Month
- Columns → Months since first purchase
- Values → Retention %

### 4️⃣ Visualization
Generated a **Retention Heatmap** to identify:
- High retention cohorts
- High churn periods
- Customer loyalty trends

---

## 📈 Key Insights
✅ Significant customer drop in the **first 1–3 months**  
✅ Customer retention stabilizes after **6 months**  
✅ Strong loyal customer segment identified  
✅ Useful for improving customer onboarding and engagement

---

## 📷 Output Example
Add your heatmap screenshot here after uploading:

```markdown
![Cohort Heatmap](heatmap.png)
