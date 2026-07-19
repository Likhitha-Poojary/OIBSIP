# Data Cleaning using Python

## Project Overview

This project demonstrates professional data cleaning techniques using Python and Pandas.

The objective of this project is to transform a messy dataset into a clean, analysis-ready dataset by handling missing values, duplicate records, inconsistent formatting, incorrect data types, and outliers.

The cleaned dataset can be used for further data analysis and machine learning applications.

---

# Dataset Description

## Titanic Dataset

The dataset contains passenger information from the Titanic ship.

### Features:

- **PassengerId** - Unique passenger identifier
- **Survived** - Survival status of passenger
- **Pclass** - Passenger class
- **Name** - Passenger name
- **Sex** - Gender of passenger
- **Age** - Passenger age
- **SibSp** - Number of siblings/spouses aboard
- **Parch** - Number of parents/children aboard
- **Ticket** - Ticket number
- **Fare** - Ticket fare
- **Cabin** - Cabin number
- **Embarked** - Port of embarkation

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# Data Cleaning Workflow

## 1. Data Loading and Inspection

Performed initial analysis:

- Checked dataset shape
- Examined column information
- Verified data types
- Generated descriptive statistics

---

# 2. Data Quality Report

Analyzed:

- Missing values
- Duplicate records
- Data types
- Numerical value ranges

Initial dataset contained missing values in:

- Age
- Cabin
- Embarked

---

# 3. Missing Value Handling

Applied appropriate techniques:

### Age Column

Missing values were replaced using the median value because median is less affected by extreme values.

### Embarked Column

Missing categorical values were filled using the mode value.

### Cabin Column

The Cabin column was removed because it contained a large number of missing values.

---

# 4. Duplicate Removal

Duplicate records were checked and removed.

Result:

- Duplicate rows before cleaning: 0
- Duplicate rows after cleaning: 0

---

# 5. Data Standardization

Categorical values were standardized:

- Sex values were converted into consistent format.
- Embarked values were converted into uppercase format.

This improved consistency across categorical features.

---

# 6. Outlier Detection

The IQR (Interquartile Range) method was used to identify numerical outliers.

Outliers were analyzed using boxplots.

The detected outliers were retained because they represented valid passenger information rather than incorrect data entries.

---

# 7. Data Type Correction

Data types were corrected where required.

Example:

- PassengerId was converted into string format because it represents an identifier.

---

# Visualizations Created

The project includes:

- Outlier detection boxplots

---

# Before vs After Cleaning

After cleaning:

- Missing values were handled successfully.
- Duplicate records were checked.
- Data formats were standardized.
- Data types were corrected.
- Dataset quality was improved.

---

# Project Structure

```
DataAnalytics-L1-Task3-CleaningData

│
├── Data_Cleaning.ipynb
│
├── README.md
│
├── messy_dataset.csv
│
└── output
    │
    ├── outlier_boxplots.png
    └── cleaned_titanic_dataset.csv
```

---

# Conclusion

This project demonstrates the importance of data cleaning in the data analytics workflow.

By applying missing value handling, duplicate detection, standardization, outlier analysis, and data type correction, the raw dataset was transformed into a clean and reliable dataset suitable for further analysis.

Clean data improves the accuracy of insights and helps businesses make better data-driven decisions.