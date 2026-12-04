# E-Commerce Sales Data Analysis and Visualization

## Project Overview
This project focuses on cleaning, analyzing, and visualizing an e-commerce sales dataset using Python. The objective is to identify data quality issues, calculate important business KPIs, analyze sales trends, understand customer purchasing patterns, and present meaningful insights through visualizations.

## Internship Details
- **Organization:** WeIntern Pvt. Ltd.
- **Program:** Data Science Internship
- **Assignment:** Week 1
- **Project:** E-Commerce Sales Data Analysis

## Project Objectives
- Inspect and understand the raw e-commerce dataset.
- Handle missing values, duplicate records, and invalid data.
- Perform data cleaning and preprocessing.
- Calculate important sales performance indicators.
- Analyze monthly revenue trends.
- Identify top-performing products, categories, and customers.
- Create charts and a sales dashboard.

## Dataset Information
- **Dataset Name:** Messy E-Commerce Sales Data
- **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/kandeeldev/messy-e-commerce-sales-data)
- **Original Records:** 103
- **Cleaned Records:** 97
- **Total Columns:** 11

## Technologies and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
DataScience-Week1/
│
├── data/
│   ├── raw/
│   │   └── messy_dataset.csv
│   └── cleaned/
│       └── cleaned_ecommerce_data.csv
│
├── notebooks/
│   ├── task1_data_cleaning.ipynb
│   └── task2_sales_analysis.ipynb
│
├── outputs/
│   └── sales_dashboard.png
│
├── reports/
│   ├── Data_Science_Week1_Report_Final.pdf
│   └── Data_Science_Week1_Report_Final.docx
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Key Project Results

| Metric | Result |
|---|---:|
| Original Records | 103 |
| Cleaned Records | 97 |
| Total Delivered Revenue | ₹13,006.70 |
| Delivered Orders | 10 |
| Orders with Known Revenue | 9 |
| Average Order Value | ₹1,445.19 |
| Known Units Sold | 20 |
| Top Revenue Category | Sports |
| Top Revenue Product | Shoes |

## Sales Analysis Insights
- Sports is the highest revenue-generating category.
- Clothing is the second-highest revenue-generating category.
- Shoes is the top revenue-generating product.
- November 2024 recorded the highest monthly delivered revenue.
- Customer_112 generated the highest customer revenue.
- The cleaned dataset contains 97 unique customers.

## Visualizations
The project includes:
1. Bar Chart – Revenue by Product Category.
2. Line Chart – Monthly Revenue Trend.
3. Pie Chart – Revenue Share by Category.
4. E-Commerce Sales Analysis Dashboard.

## How to Run the Project

### 1. Clone the Repository
```bash
git clone https://github.com/Atharvakul11/DataScience-Week1.git
```

### 2. Navigate to the Project Folder
```bash
cd DataScience-Week1
```

### 3. Create a Virtual Environment
```bash
python -m venv .venv
```

### 4. Activate the Environment

Windows PowerShell:
```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies
```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook
```bash
jupyter notebook
```

Open the notebooks in the following order:
1. task1_data_cleaning.ipynb
2. task2_sales_analysis.ipynb

## GitHub Repository
**Repository:** [DataScience-Week1](https://github.com/Atharvakul11/DataScience-Week1)

**Clone URL:** https://github.com/Atharvakul11/DataScience-Week1.git

## Analysis Assumptions and Limitations
- Realized revenue is calculated using Delivered orders only.
- Average Order Value is calculated using the 9 delivered orders with known revenue.
- Known units sold may be incomplete because one delivered order has missing quantity.
- Some missing values remain because they could not be reliably inferred.
- The analysis is based on a relatively small dataset.

## Author
**Atharva Kulkarni**

Data Science Intern  
WeIntern Pvt. Ltd.