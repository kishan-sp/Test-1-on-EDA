# The Scenario
You are a Data Analyst at "Globomart," a mid-sized international e-commerce company. The sales team has provided you with a dataset of transactions from the last fiscal year. However, the data was manually aggregated from multiple sources and is known to be messy.

**Your mission: To clean the dataset, perform a thorough exploratory data analysis (EDA), and present your findings to the Head of Sales. The ultimate goal is to identify key drivers of sales, understand customer behavior, and provide actionable recommendations to boost revenue.**

# The Dataset
You will be working with a single CSV file, globomart_sales_data.csv. I will provide you with the raw data. You need to copy the text below and save it as globomart_sales_data.csv on your local machine.

# Requirements & Tasks
Your submission should consist of two parts: a Jupyter Notebook (or equivalent code file) and a summary report.

## Part 1: Data Wrangling and Cleaning
Your code should systematically address the data quality issues. For each step, you must include comments explaining why you are making a particular choice.

1. Load and Inspect: Load the globomart_sales_data.csv file and perform an initial inspection (e.g., .info(), .describe(), .head()).

2. Handle Missing Data: Identify columns with missing values. For each column, propose and implement a strategy to handle them (e.g., imputation, removal). Justify your chosen strategy. For example, why did you choose mean vs. median imputation, or why did you decide to drop a row?

3. Correct Data Types: The Price and OrderDate columns are not in the correct format. Convert them to appropriate numerical and datetime types, respectively.

4. Identify and Remove Duplicates: There is at least one duplicate record in the dataset. Identify and remove it.

5. Standardize Categorical Data: The Category and Country columns have inconsistencies. Standardize them to have a uniform format.

6. Address Inconsistent or Invalid Data: Identify and handle any rows with illogical or invalid data (e.g., negative Quantity, unrealistic CustomerAge).

7. Feature Engineering: Create at least two new, useful columns from the existing data. For example:

- TotalSale (Price * Quantity)
- OrderMonth or DayOfWeek from the OrderDate.

Deliverable for Part 1: A clean, tidy DataFrame that is ready for analysis.

## Part 2: Exploratory Data Analysis (EDA)
Using the cleaned DataFrame from Part 1, answer the following business questions. Your analysis should be backed by appropriate visualizations (using libraries like Matplotlib or Seaborn). Each visualization must be clearly titled and labeled.

1. Overall Sales Performance:

- What is the total revenue for the period covered in the dataset?

- What are the monthly sales trends? Is there any seasonality? Create a visualization to show this.

2. Product Analysis:

- Which are the top 5 best-selling products by quantity?

- Which product categories generate the most revenue?

3. Customer Insights:

- Who are the top 5 customers by total spending?

- What is the age distribution of the customers? Create a histogram or KDE plot. Does any particular age group stand out?

4. Geographical Analysis:

- How do sales compare across different countries? Create a bar chart to visualize total sales by country.

5. Hypothesis Formulation & Testing:

- Formulate a simple hypothesis. For example: "Customers from the USA spend more per transaction on average than customers from the UK."

- Perform the necessary calculations to test your hypothesis and state your conclusion.
