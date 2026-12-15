# 📊 Customer Churn Prediction Project
## Customer History Preparation and Data Cleaning

---

## 1. Project Introduction

Customer Churn Prediction is a Data Analytics and Machine Learning project that focuses on identifying customers who are likely to stop using a company's products or services.

Customer churn is one of the major challenges faced by businesses because losing existing customers can affect revenue, customer relationships, and business growth.

The main objective of this project is to analyse customer behaviour, understand customer activity, and prepare structured customer data for future churn prediction.

This project is divided into multiple tasks, with each task focusing on a specific stage of the data analytics workflow.

**Focuses on preparing a clean and structured Customer History Table from the original raw dataset.**

The main goal is to transform multiple records belonging to the same customer into one consolidated customer-level record.

---

## 2. Objective 

The primary objective of this task is to prepare a customer-level dataset by cleaning, organising, and consolidating the original practice data.

The prepared Customer History Table will provide a complete overview of each customer's behaviour and activity.

### Key Objectives

- Understand the structure of the original dataset.
- Identify customer records and their attributes.
- Check for missing values and data quality issues.
- Clean and organise the raw customer data.
- Consolidate multiple records belonging to the same customer.
- Create one row for each unique customer.
- Prepare a structured dataset for further analysis.
- Validate the final customer history table.

---

## 3. Dataset Information

The original dataset used in this task is named `practice-data.csv`.

### Dataset Summary

| Description | Value |
|---|---|
| Dataset Name | practice-data.csv |
| Total Rows | 160 |
| Total Columns | 6 |
| Unique Customers | 8 |
| Records per Customer | 20 |
| Missing Values | 0 |
| Data Type | CSV |

### Dataset Structure

The original dataset contains 160 records representing 8 unique customers. Each customer has 20 records.

The dataset includes customer information related to tenure, monthly charges, contract type, support tickets, and churn status.

---

## 4. Column Description (Data Dictionary)

| Column Name | Description |
|---|---|
| customer_id | Unique identification number assigned to each customer. |
| tenure | Number of months the customer has been associated with the company. |
| monthly_charge | Amount paid by the customer every month. |
| contract_type | Type of subscription contract selected by the customer. |
| support_tickets | Number of support requests or complaints raised by the customer. |
| churn | Indicates whether the customer has left the company or is still active. |

### Explanation of Important Columns

**1. Customer ID**

A unique identifier used to distinguish individual customers.

**2. Tenure**

Represents the number of months a customer has stayed with the company. It helps analyse customer loyalty and retention.

**3. Monthly Charge**

Represents the amount paid by a customer every month. It helps understand customer spending behaviour.

**4. Contract Type**

Describes the subscription plan selected by the customer.

Available contract types:
- Monthly
- Quarterly
- Annual

**5. Support Tickets**

Represents the number of support requests raised by a customer. A higher number of support tickets may indicate customer dissatisfaction.

**6. Churn**

Represents the customer's status.

- `1` – Customer has left the company.
- `0` – Customer is still using the company's services.

---

## 5. Repository File Structure

```text
Customer-Churn-Project/
│
├── practice-data.csv
├── data-dictionary.csv
├── customer_history_cleaned.csv
├── validation-template.csv
└── README.md
```

### File Descriptions

**1. practice-data.csv**

The original raw dataset containing 160 records and 6 columns, representing 8 unique customers.

**2. data-dictionary.csv**

Provides detailed explanations of all dataset columns, including their names, meanings, and purposes.

**3. customer_history_cleaned.csv**

The main output file of Task 1. It contains the cleaned and consolidated customer history information.

The expected structure is one row per unique customer, resulting in 8 customer-level records.

**4. validation-template.csv**

Used to perform validation checks on the cleaned customer history dataset.

**5. README.md**

Explains the project overview, objectives, dataset details, repository structure, workflow, and expected results.

---

## 6. Data Preparation Workflow

### Step 1: Data Loading

Load the original `practice-data.csv` file into the data analysis environment.

Understand the dataset structure, number of records, columns, and data types.

### Step 2: Data Inspection

Inspect the dataset to understand its contents.

Checks include:
- Total number of rows.
- Total number of columns.
- Unique customer IDs.
- Missing values.
- Duplicate records.
- Column data types.

### Step 3: Data Cleaning

Perform the necessary data cleaning operations.

Activities include:
- Checking missing values.
- Identifying duplicate records.
- Checking invalid or inconsistent values.
- Ensuring correct data types.
- Standardising categorical values where required.

### Step 4: Customer-Level Consolidation

Group the records using `customer_id`.

Since each customer has multiple records, consolidate the information into a single customer-level record.

### Possible Aggregation Methods

| Column | Possible Aggregation |
|---|---|
| customer_id | Unique customer ID |
| tenure | Maximum tenure |
| monthly_charge | Average monthly charge |
| contract_type | Latest or most representative contract |
| support_tickets | Total support tickets |
| churn | Latest or appropriately defined churn status |

The aggregation logic should match the business meaning of the original data.

### Step 5: Generate Customer History Table

After cleaning and consolidation, create the final output file:

`customer_history_cleaned.csv`

The expected output contains 8 rows, with one record for each unique customer.

### Step 6: Data Validation

Validate the final output to ensure that the customer history table is accurate and consistent.

---

## 7. Data Validation

The following checks should be performed:

| Validation Check | Expected Result |
|---|---|
| Customer ID | No missing values |
| Unique Customers | 8 |
| Total Output Rows | 8 |
| Duplicate Customer IDs | 0 |
| Missing Values | 0 |
| Tenure | Valid non-negative values |
| Monthly Charge | Valid non-negative values |
| Support Tickets | Valid non-negative values |
| Churn | Only 0 or 1 |
| Contract Type | Monthly, Quarterly, or Annual |

These validation checks help ensure that the final customer history dataset is ready for the next stage of analysis.

---

## 8. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Data processing and cleaning |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical operations |
| Excel | Dataset inspection and validation |
| CSV | Data storage and exchange |
| GitHub | Project version control and documentation |

---

## 9. Expected Output

The main output of this task is:

`customer_history_cleaned.csv`

### Before Data Preparation

- 160 total records.
- 8 unique customers.
- 20 records per customer.
- Multiple records for each customer.

### After Data Preparation

- 8 total customer records expected.
- One row per unique customer.
- Consolidated customer information.
- Clean and structured data.
- Ready for further customer behaviour analysis.

---

## 10. Importance of Customer History

Customer history plays an important role in understanding customer behaviour.

It helps businesses identify:

- How long customers stay with the company.
- How much customers spend monthly.
- Which contract types customers prefer.
- How frequently customers contact customer support.
- Which customers have left the company.
- Possible patterns associated with customer churn.

A well-prepared customer history table provides a strong foundation for business intelligence and predictive analytics.

---

## 11. Future Scope

After completing Task 1, the prepared dataset can be used for the following activities:

1. **Exploratory Data Analysis (EDA):** Analyse customer behaviour and identify important patterns.
2. **Customer Segmentation:** Group customers based on their spending, tenure, and behaviour.
3. **Churn Analysis:** Identify factors associated with customer churn.
4. **Data Visualisation:** Create charts and graphs to understand customer trends.
5. **Machine Learning:** Develop predictive models to identify customers who may leave the company.
6. **Business Insights:** Help businesses improve customer satisfaction and retention strategies.

---

## 12. Conclusion

Task 1 – Customer History Preparation is the initial stage of the Customer Churn Prediction Project.

In this task, the original customer dataset containing 160 records and 6 columns is analysed and prepared for customer-level consolidation.

The main objective is to transform multiple records belonging to the same customer into one structured customer history record.

The final output, `customer_history_cleaned.csv`, is expected to contain 8 unique customer records.

This prepared dataset will serve as the foundation for future exploratory data analysis, customer segmentation, and machine learning-based churn prediction.

**A clean and reliable dataset is the first step towards building an effective Customer Churn Prediction System.**

---

## 13. Project Status

**Customer History Preparation**

- Status: Documentation and data preparation task.
- Main Output: `customer_history_cleaned.csv`
- Expected Records: 8 Customers
- Next Stage: Customer Data Analysis and Exploratory Data Analysis (EDA)

**Note:** This README describes the expected cleaning process. Update the validation results and project status after actually running your Python code and confirming the output.

---

## 👩‍💻 Connect With Me

I'm passionate about learning new technologies, developing practical projects, and continuously improving my skills in Data Science and technology.

- 💼 **LinkedIn Profile:https://www.linkedin.com/in/vinushya-m-80b92b400
- 💻 **GitHub Profile:https://github.com/Vinushya169

### 📂 Project Repository

[Customer Churn Prediction – Customer History Preparation](https://github.com/Vinushya169/Customer-History)

---

⭐ Thank you for visiting my project repository!

**Learning Today, Building Tomorrow** 🚀
