# PANDAS 

## 1. PROJECT OVERVIEW

This project demonstrates the use of Pandas, a powerful Python library used for data manipulation, data cleaning and data analysis.

## 2. PROJECT FILES

- **pandas (1).ipynb** – Jupyter Notebook containing Pandas operations.
- **loan_approved.csv** – Loan Approval Dataset.
- **README.md** – Project Documentation.

## 3. TECHNOLOGIES USED

- Python
- Pandas
- NumPy
- Jupyter Notebook
- CSV Files
- Excel

## 4. CREATING SERIES AND DATAFRAMES

### 4.1 Pandas Series
- Creating Series
- One-dimensional data structure

### 4.2 Pandas DataFrame
- Creating DataFrames using dictionaries
- Creating DataFrames using lists
- Creating DataFrames using NumPy arrays

## 5. PANDAS ATTRIBUTES AND FUNCTIONS

### 5.1 DataFrame Attributes
- `shape`
- `columns`
- `index`
- `dtypes`
- `values`
- `size`

### 5.2 Data Inspection Functions
- `head()`
- `tail()`
- `info()`
- `describe()`
- `memory_usage()`

## 6. DATA SELECTION AND INDEXING

- `loc[]`
- `iloc[]`
- `at[]`
- `iat[]`

## 7. DATA FILTERING

- Conditional Filtering
- Boolean Indexing
- AND (`&`) Condition
- OR (`|`) Condition
- `query()`
- `where()`
- `mask()`

## 8. ADDING, MODIFYING AND DELETING DATA

- Adding New Columns
- Updating Existing Columns
- Renaming Columns
- Dropping Rows and Columns
- Inserting Columns
- `assign()`

## 9. HANDLING MISSING VALUES

- `isnull()`
- `isna()`
- `notna()`
- `dropna()`
- `fillna()`
- `ffill()`
- `bfill()`

## 10. SORTING AND RANKING

- `sort_values()`
- `sort_index()`
- `rank()`
- `nlargest()`
- `nsmallest()`

## 11. STATISTICAL FUNCTIONS

- `sum()`
- `mean()`
- `median()`
- `mode()`
- `min()`
- `max()`
- `std()`
- `var()`
- `count()`
- `corr()`

## 12. GROUPBY OPERATIONS

- `groupby()`
- `size()`
- `agg()`
- `apply()`
- `get_group()`

## 13. IMPORTING AND EXPORTING DATA

- CSV Files
- Excel Files
- JSON Files
- Dictionary Conversion

## 14. LOAN APPROVAL DATASET

The dataset contains 614 records and 13 columns.

### 14.1 Dataset Columns

- Loan_ID
- Gender
- Married
- Dependents
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Property_Area
- Loan_Status (Approved)

### 14.2 Missing Value Analysis

| Column | Missing Values |
|---|---:|
| Gender | 13 |
| Married | 3 |
| Dependents | 15 |
| Self_Employed | 32 |
| LoanAmount | 22 |
| Loan_Amount_Term | 14 |
| Credit_History | 50 |

## 15. HOW TO RUN THE PROJECT

### Step 1: Install Required Libraries

```bash
pip install pandas numpy jupyter openpyxl
```

### Step 2: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 3: Import Pandas

```python
import pandas as pd
```

### Step 4: Load Dataset

```python
df = pd.read_csv("loan_approved.csv")
df.head()
```

## 16. LEARNING OUTCOMES

- Understanding Pandas Series and DataFrames.
- Data selection and filtering.
- Handling missing values.
- Data cleaning and manipulation.
- Performing statistical analysis.
- GroupBy operations.
- Importing and exporting datasets.
- Analysing real-world datasets.

## 17. CONCLUSION

This project provides practical knowledge of the Pandas library in Python. It helps understand how to clean, manipulate, analyse and work with real-world datasets.

