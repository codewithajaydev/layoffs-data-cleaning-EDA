# Layoffs Data Cleaning & EDA (SQL Portfolio Project)

## 📊 Overview
This project focuses on **data cleaning and exploratory data analysis (EDA)** of the Global Layoffs 2022 dataset using **MySQL Workbench**.  
The goal is to clean raw data, handle missing values, remove duplicates, and analyze layoff trends across companies, industries, and time periods.

---

## 📁 Files in This Repository
| File Name | Description |
|------------|--------------|
| `layoffs.csv` | Dataset used for analysis |
| `Portfolio Project - Data Cleaning.sql` | SQL queries for cleaning the dataset |
| `Portfolio Project - EDA.sql` | SQL queries for exploratory data analysis |

---

## 🧹 Data Cleaning Steps
- Removed duplicate records  
- Standardized column values and date formats  
- Handled missing values using self-joins  
- Converted text-based date to proper DATE type  
- Ensured data consistency for analysis  

---

## 📈 Exploratory Data Analysis
- Total layoffs by **company**, **industry**, and **country**  
- Top 3 companies with highest layoffs per year  
- Rolling total layoffs per month  
- Yearly and monthly layoff trends  

---

## 🛠️ Tools Used
- **MySQL Workbench** — for SQL queries and analysis  
- **Kaggle** — dataset source  
- **VS Code** — for organizing files and documentation  

---

## 🚀 How to Use
1. Clone this repository  
2. Import `layoffs.csv` into **MySQL Workbench**  
3. Run queries in this order:  
   - `Portfolio Project - Data Cleaning.sql`  
   - `Portfolio Project - EDA.sql`  
4. Review results and insights from the output  

---

## 📚 Source
Dataset: [Kaggle - Global Layoffs 2022](https://www.kaggle.com/datasets/swaptr/layoffs-2022)
