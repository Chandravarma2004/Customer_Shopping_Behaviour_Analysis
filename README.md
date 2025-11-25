# Customer_Shopping_Behaviour_Analysis
Customer Shopping Behavior Analysis using Python, SQL, and Power BI. Includes data cleaning, feature engineering, MySQL insights, and interactive dashboards to uncover revenue patterns, top products, and customer segments.

# 📊 Customer Shopping Behavior Analysis

A complete data analytics project involving **Python, MySQL/SQL Server, and Power BI**, focused on exploring customer purchase patterns, product performance, and subscription behavior.

---

## 🔍 Overview

This project analyzes **3,900 customer purchases** across multiple product categories to uncover insights that help improve marketing, product strategy, and customer retention.

### Workflow Includes:
- Loading and cleaning data in Python  
- Performing Exploratory Data Analysis (EDA)  
- Running analytical SQL queries  
- Building an interactive Power BI dashboard  
- Creating a business report and final presentation  

---

## 📁 Dataset

- **Rows:** 3,900  
- **Columns:** 18  

### Key Features:
- **Demographics:** Age, Gender, Location, Subscription Status  
- **Purchase Data:** Item Purchased, Category, Amount, Season, Size, Color  
- **Behavior:** Discount Applied, Promo Code, Frequency, Review Rating  

> **Missing Data:**  
> 37 values missing in Review Rating column (handled using category-wise median imputation)

---

## 🛠️ Tools & Technologies

- **Python:** pandas, numpy, matplotlib  
- **SQL:** MySQL / SQL Server for business queries  
- **Power BI:** Interactive dashboard  
- **Gamma App:** PPT creation  
- **Jupyter Notebook / HTML Export:** Analysis documentation  

---

## 🧹 Steps Performed

### 1. Data Loading & Cleaning (Python)
- Loaded dataset into pandas  
- Checked structure using `df.info()` and `df.describe()`  
- Imputed missing ratings using **category-wise median**  
- Standardized column names (snake_case)  
- **Feature Engineering:**  
  - Age groups  
  - Purchase frequency (days)  
- Exported cleaned data to SQL database  

---

### 2. Exploratory Data Analysis (Python)
- Distribution plots for demographics  
- Category-wise purchase patterns  
- Correlation analysis  
- Outlier detection  
- Summary statistics  

---

### 3. SQL Analysis (MySQL/SQL Server)
Executed queries to answer business questions:

- Revenue by gender  
- High-spending discount users  
- Best-rated products  
- Shipping type comparison  
- Subscriber vs. non-subscriber revenue  
- Top 3 products in each category  
- Repeat buyers & subscription dependency  
- Revenue by age group  

---

### 4. Power BI Dashboard
Built a fully interactive dashboard displaying:

- Number of customers  
- Average purchase amount  
- Review ratings  
- Revenue by category & age group  
- Subscription status distribution  
- Sales trends & product insights  

---

### 5. Report & Presentation
- Created a detailed analysis report  
- Designed a business-oriented PPT using **Gamma**

---

## 📈 Key Results

- Young adults generated the **highest revenue**  
- Express shipping users had **higher average spend**  
- Top-rated products: **Gloves, Sandals, Boots, Hat, Skirt**  
- Subscribers contributed significantly to recurring revenue  
- **Accessories** and **Clothing** categories led in total sales  

---
