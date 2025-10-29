# 🍕 Pizza Sales Analysis

## 📘 Overview

This project analyzes pizza sales data to uncover key insights into customer preferences, top-selling items, and overall sales performance. The goal is to understand which products drive revenue, identify trends across time periods, and support data-driven decision-making for marketing and inventory planning.

---

## 🧾 Dataset

* **File:** `pizza_sales_excel_file.xlsx`
* **Records:** Each row represents an individual order or sale transaction.
* **Key Columns:**

  * `order_id`, `order_date`, `pizza_name`, `category`, `size`, `quantity`, `total_price`
* **Data Source:** Internal business dataset (fictional for analysis purpose).

---

## 🧰 Tools & Technologies

* **Python (Pandas, NumPy, Matplotlib, Seaborn)** – Data loading, cleaning, and exploratory data analysis (EDA)
* **Jupyter Notebook** – Code development and documentation (`Pizza sales Analysis.ipynb`)
* **Gamma App** – For creating the final presentation/report

---

## ⚙️ Project Steps

### 1. Data Loading

* Imported the Excel dataset using `pandas.read_excel()`
* Performed initial inspection with `.info()` and `.describe()`

### 2. Data Cleaning

* Handled missing values and removed duplicates
* Standardized column names and ensured correct data types (e.g., `order_date` as datetime)
* Derived additional columns such as `month` and `day_of_week` for time-based analysis

### 3. Exploratory Data Analysis (EDA)

* Examined overall sales performance
* Identified best-selling pizzas by quantity and revenue
* Compared category and size performance
* Analyzed daily and monthly sales trends
* Visualized results using bar plots, pie charts, and line graphs

### 4. Reporting & Presentation

* Summarized findings into a professional presentation using **Gamma App**
* Highlighted actionable business recommendations and visual insights

---

## 📊 Key Results & Insights

* **Top-Selling Pizza:** [Insert pizza name or placeholder here]
* **Peak Sales Day:** [Insert result here]
* **Best-Performing Category:** [Insert result here]
* **Revenue Drivers:** Large and family-size pizzas contributed the most to total sales
* **Recommendation:** Focus promotions on best-selling items and optimize low-performing categories

---

## 🚀 How to Run

1. **Clone the repository:**

   ```bash
   git clone https://github.com/yourusername/pizza-sales-analysis.git
   cd pizza-sales-analysis
   ```
2. **Open the Jupyter Notebook:**

   ```bash
   jupyter notebook "Pizza sales Analysis.ipynb"
   ```
3. **Run all cells:**

   * Ensure `pizza_sales_excel_file.xlsx` is in the same directory
   * Follow the analysis step-by-step
4. **View Presentation:**

   * Open the Gamma presentation link : https://gamma.app/docs/Pizza-Sales-Analysis-2015-6y92f0r77q2q6ff?mode=present#card-1pkv58esuwxnblc

---

## 👤 Author

**Abubakar Nurudeen**
Data Analyst | Python | SQL | Power BI
📧 nurudeena225@gmail.com | 🌐 https://www.linkedin.com/in/abu-nurudeen-776b4835b/

---
