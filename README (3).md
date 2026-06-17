# 🪔 Diwali Sales Analysis

A Python-based Exploratory Data Analysis (EDA) project that uncovers customer buying patterns during the Diwali festival season — helping businesses identify their most valuable customer segments and top-performing product categories.

---

## 📌 Project Overview

This project analyzes a retail sales dataset from Diwali to answer key business questions:

- **Who** is buying the most? (demographics: gender, age, marital status)
- **Where** are the most sales coming from? (state-wise breakdown)
- **What** are they buying? (product categories and top products)
- **Which professions** drive the highest purchase volumes?

The insights can help businesses tailor marketing campaigns and inventory planning for future festive seasons.

---

## 📂 Project Structure

```
Diwali-Sales-Analysis/
│
├── Diwali_Sales_Data.csv          # Raw dataset (11,251 records)
├── Diwali_Sales_Analysis.ipynb    # Main Jupyter Notebook with EDA
└── README.md                      # Project documentation
```

---

## 📊 Dataset Description

**File:** `Diwali_Sales_Data.csv`  
**Records:** 11,251 rows × 15 columns (13 usable after dropping blank columns)

| Column | Description |
|---|---|
| `User_ID` | Unique customer identifier |
| `Cust_name` | Customer name |
| `Product_ID` | Unique product identifier |
| `Gender` | Customer gender (M/F) |
| `Age Group` | Age bracket (e.g., 26-35) |
| `Age` | Exact age |
| `Marital_Status` | 0 = Single, 1 = Married |
| `State` | Indian state of the customer |
| `Zone` | Geographic zone (North/South/East/West) |
| `Occupation` | Customer's profession |
| `Product_Category` | Category of purchased product |
| `Orders` | Number of orders placed |
| `Amount` | Total purchase amount (INR) |

> **Note:** Columns `Status` and `unnamed1` were dropped as they contained no data.

---

## 🛠️ Technologies Used

| Tool | Purpose |
|---|---|
| Python 3 | Core programming language |
| Pandas | Data loading, cleaning & manipulation |
| NumPy | Numerical operations |
| Matplotlib | Base plotting library |
| Seaborn | Statistical data visualizations |
| Jupyter Notebook | Interactive analysis environment |

---


## 🔍 Analysis Workflow

### 1. Data Loading & Inspection
- Loaded CSV with `unicode_escape` encoding
- Inspected shape, column types, and null values

### 2. Data Cleaning
- Dropped irrelevant/blank columns (`Status`, `unnamed1`)
- Removed 12 rows with null `Amount` values
- Converted `Amount` column to integer type

### 3. Exploratory Data Analysis (EDA)

Six key dimensions were analyzed with bar charts:

**Gender** — Count of buyers and total purchase amount by gender  
**Age Group** — Order volume and spending split by age group and gender  
**State** — Top 10 states by number of orders and total revenue  
**Marital Status** — Purchase behavior segmented by marital status and gender  
**Occupation** — Order counts and spending by profession  
**Product Category** — Top categories by orders and revenue; top 10 best-selling products  

---

## 📈 Key Findings

| Dimension | Insight |
|---|---|
| **Gender** | Female buyers outnumber and outspend male buyers |
| **Age Group** | The 26–35 age group (especially females) accounts for the most orders and spending |
| **Top States** | Uttar Pradesh, Maharashtra, and Karnataka lead in both orders and revenue |
| **Marital Status** | Married women show the highest purchasing power |
| **Occupation** | IT, Healthcare, and Aviation professionals are the top buyers |
| **Product Categories** | Food, Clothing, and Electronics are the best-selling categories |

### 🏆 Conclusion

> *Married women aged 26–35 from Uttar Pradesh, Maharashtra, and Karnataka, working in IT, Healthcare, or Aviation, are the most likely customers — and they primarily purchase Food, Clothing, and Electronics.*

---

## 💡 Business Recommendations

- **Target marketing** toward married women aged 26–35 in UP, Maharashtra, and Karnataka.
- **Stock up** on Food, Clothing, and Electronics well before Diwali.
- **Partner with IT and Healthcare employers** for corporate gifting promotions.
- **Run zone-specific campaigns** for the Central and Western zones which house the top-spending states.

