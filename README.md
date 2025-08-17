#  Bank Loan Analysis

A comprehensive Exploratory Data Analysis (EDA) on a financial loan dataset to uncover key insights into loan applications, funded amounts, borrower behavior, and repayment patterns.

This project uses Python data science libraries to process, analyze, and visualize the data with a focus on business KPIs and interactive dashboards.

### 📂 Dataset

The dataset contains detailed loan-related information, including:

Loan ID – Unique identifier for each loan

Loan Amount – Amount requested by borrowers

Funded Amount – Amount approved by lenders

Term – Duration of loan repayment (e.g., 36 or 60 months)

Interest Rate – Lending interest charged

Employment Length – Borrower’s job experience

Home Ownership – Ownership status of borrower’s residence

State – Borrower’s state of residence

Loan Status – Current status of loan (fully paid, charged off, etc.)

Total Payment – Repayment received from borrower

### 📌 Key Performance Indicators (KPIs)

The analysis focuses on:

Total Loan Applications

Total Funded Amount

Total Amount Received

Average Interest Rate

Average Debt-to-Income Ratio (DTI)

### 📊 Visualizations & Insights

✔️ Applications by State – States with the highest loan demand
✔️ Funded Amount by State – Geographic funding distribution
✔️ Funded Amount by Term – Preference for 36 vs 60 months
✔️ Applications by Employment Length – Influence of work experience
✔️ Loan Applications by Home Ownership – RENT vs MORTGAGE vs OWN trends
✔️ Funded Amount by Home Ownership – Gradient treemap to highlight volume
✔️ Repayment Analysis – Total payments vs funded amounts

### 🔎 Key Insights

Loan demand is higher in states with larger populations.

Most loans are taken by borrowers who either rent or have a mortgage.

36-month loans dominate, showing shorter repayment preferences.

Longer employment history correlates with larger approved loans.

### 🛠️ Tech Stack

Python 🐍

Pandas, NumPy → Data cleaning & preprocessing

Matplotlib, Seaborn → Static plots

Plotly Express → Interactive dashboards

Jupyter Notebook → End-to-end analysis

### 📷 Sample Visualization

<img width="1182" height="713" alt="Screenshot 2025-08-18 040320" src="https://github.com/user-attachments/assets/6bbb36d6-49cc-4fbc-912b-3f8c4191826a" />


<img width="1325" height="663" alt="Screenshot 2025-08-18 040415" src="https://github.com/user-attachments/assets/7d331988-bb38-4bb9-af03-d3150ae041b9" />


<img width="1097" height="360" alt="newplot (1)" src="https://github.com/user-attachments/assets/28346963-7b6e-44a6-9981-d317989cdedf" />

### 📌 Future Improvements

Build a dashboard using Streamlit or Power BI.

Develop Machine Learning models for:

Loan default prediction

Customer risk profiling
