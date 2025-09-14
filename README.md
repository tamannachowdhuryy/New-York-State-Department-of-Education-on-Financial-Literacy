# Financial Literacy Analysis – NY State High Schools

## Overview
This project analyzes financial literacy survey data from **NY State high school students and their parents**.  
The goal is to assess financial behaviors (credit card use, repayment patterns, and income differences) and highlight insights that can inform financial literacy initiatives.  

The assignment involved:
- Cleaning the raw survey datasets (`parents.csv`, `students.csv`)
- Performing exploratory data analysis (EDA) to answer key business questions
- Creating visualizations with Matplotlib
- Exporting cleaned datasets for reproducibility

---

## Data Cleaning
The following steps were applied to both datasets:

1. **Standardized capitalization**  
   - Converted `school_location` and `highest_education` to title case (e.g., `BROOKLYN` → `Brooklyn`).

2. **Converted categorical responses**  
   - Changed `Yes/No` responses to Boolean (`True/False`).

3. **Removed duplicates**  
   - Ensured unique records for both parents and students.

4. **Validated data**  
   - Students must have grade levels **9–12**.  
   - Parents must be **18 years or older**.  
   - Flagged invalid rows but did not delete them.

5. **Exported cleaned data**  
   - Saved as `parents_clean.csv` and `students_clean.csv` inside `Clean_Dataset/`.

---

## Exploratory Data Analysis (EDA)

### Business Questions Answered

1. **Average salary for parents by education level**  
   - Grouped by `highest_education` and computed mean salaries.  
   - Insight: Salaries generally increase with education level, peaking at Doctorate.

2. **Percentage of parents paying credit cards in full**  
   - Calculated ratio of `pay_full_balance = True`.  
   - Insight: Shows what portion of parents practice responsible repayment.

3. **Percentage of students who already have credit cards**  
   - Counted students with `credit_cards > 0`.  
   - Insight: Highlights early exposure to credit among high schoolers.

4. **Average credit limits: working vs non-working students**  
   - Compared mean `credit_limit` grouped by `working`.  
   - Insight: Working students tend to have higher credit limits.

5. **Comparison of financial behaviors (parents vs students)**  
   - Compared average number of credit cards for those paying only the minimum balance.  
   - Insight: Parents hold more credit cards overall, but students show similar repayment patterns.

---

## Visualizations
Matplotlib `.png` charts included:
- **Average Salary by Education Level** (bar chart)
- **Credit Card Repayment Patterns** (optional visualization)

---

## How to Run
- Requirements: `pandas`, `matplotlib`
- Run the Jupyter notebook or Python script (`analysis.py` / `analysis.ipynb`)
- Outputs:
  - Cleaned CSVs in `Clean_Dataset/`
  - Charts in `Visualizations/`
  - Printed answers to business questions in notebook/script output

---

## Deliverables
- `parents_clean.csv`
- `students_clean.csv`
- Python scripts / Jupyter Notebook
- Matplotlib `.png` charts
- This README
