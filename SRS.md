# Software Requirements Specification  
## New York City Property Sales Analysis

**Project Title:** New York City Property Sales Analysis  
**Project Type:** Data Analysis Project  
**Prepared By:** [Your Name]  
**Date:** December 2026  
**Version:** 1.0  

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document describes the requirements for the **New York City Property Sales Analysis** project.

The project analyzes recent property-sales data from New York City using Python. It identifies patterns in sale prices and examines how borough, property type, building size, unit count, and time affect property prices.

The document is intended for project evaluators, instructors, developers, data analysts, and other stakeholders who need to understand the purpose, scope, and requirements of the project.

### 1.2 Project Scope

The project will analyze the NYC Citywide Rolling Calendar Sales dataset using Python.

The system will:

- Load and clean property-sales data
- Remove missing, invalid, and extreme outlier records
- Convert data into suitable formats for analysis
- Create new analytical features
- Perform univariate, bivariate, and multivariate analysis
- Generate visualizations using Matplotlib, Seaborn, and Plotly
- Identify major factors associated with property sale prices
- Present findings through charts, tables, and written insights

The project does **not** include:

- Building a full web application
- Creating a live property-listing platform
- Predicting future property prices using machine learning
- Collecting real-time property data
- Storing user accounts or personal user data

### 1.3 Definitions and Abbreviations

| Term | Meaning |
|---|---|
| SRS | Software Requirements Specification |
| EDA | Exploratory Data Analysis |
| CSV | Comma-Separated Values |
| NYC | New York City |
| API | Application Programming Interface |
| GUI | Graphical User Interface |
| Dataset | Collection of property-sale records |
| Outlier | An unusually high or low value that may distort analysis |
| Median | Middle value in a sorted list of prices |
| Price per Square Foot | Sale price divided by gross square footage |

---

## 2. Overall Description

### 2.1 Product Perspective

The project is a standalone data-analysis notebook developed in Python using Jupyter Notebook.

It uses a publicly available NYC property-sales dataset and performs data cleaning, exploratory data analysis, visualization, and interpretation of results.

The project is intended to provide insights into the New York City real-estate market rather than function as a commercial software product.

### 2.2 Project Objectives

The main objectives of the project are:

- To analyze recent property-sales data in New York City
- To identify patterns in property sale prices
- To examine how borough and neighborhood affect sale price
- To analyze the relationship between property type and sale price
- To study the effect of building size on sale price
- To identify the most common property types in the market
- To calculate and analyze price per square foot
- To remove invalid records and extreme outliers before analysis
- To present findings using clear visualizations and insights

### 2.3 User Classes

| User | Role |
|---|---|
| Student / Analyst | Runs the notebook, cleans the data, and interprets results |
| Project Evaluator | Reviews the analysis, visualizations, and conclusions |
| Property Buyer | May use insights to understand general price trends |
| Property Seller | May use insights to understand borough and property-type price patterns |
| Real-Estate Investor | May use insights to identify high-value and high-volume market areas |
| Researcher | May use the analysis to study real-estate market patterns |

### 2.4 Operating Environment

The project will run in the following environment:

- Operating System: Windows, macOS, or Linux
- Programming Language: Python 3
- Development Environment: Jupyter Notebook or JupyterLab
- Internet Connection: Required only for downloading the dataset, if not already available locally

### 2.5 Assumptions

The project assumes that:

- The NYC Citywide Rolling Calendar Sales dataset is accurate at the time of download
- The dataset represents recorded property sales over the previous 12-month period
- Sale price, borough, property type, and building size are important factors in property-price analysis
- Records with zero or extremely low sale prices may represent non-market transfers rather than genuine sales
- Extreme price values may distort statistical analysis and should be treated as outliers

### 2.6 Constraints

The project has the following constraints:

- The analysis is limited to the data available in the selected NYC property-sales dataset
- The project analyzes historical sales data and does not predict future prices
- Some columns contain missing values, which may reduce the number of usable records
- The dataset covers approximately one year of sales, so long-term market trends cannot be fully analyzed
- The analysis is based on available property characteristics and does not include factors such as property condition, renovation quality, or exact neighborhood amenities

---

## 3. System Features and Requirements

### 3.1 Functional Requirements

| Requirement ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall load the NYC property-sales CSV dataset using Pandas. | High |
| FR-02 | The system shall display the first and last rows of the dataset for initial inspection. | High |
| FR-03 | The system shall display dataset information, including column names, data types, and non-null counts. | High |
| FR-04 | The system shall calculate the number and percentage of missing values in each column. | High |
| FR-05 | The system shall remove columns with excessive missing values, including `EASE-MENT` and `APARTMENT NUMBER`. | High |
| FR-06 | The system shall remove rows with missing values in important analysis columns. | High |
| FR-07 | The system shall replace missing values in `ZIP CODE` and `ADDRESS` with `"Unknown"`. | Medium |
| FR-08 | The system shall identify and remove duplicate rows. | High |
| FR-09 | The system shall convert borough codes into borough names. | High |
| FR-10 | The system shall remove commas and dollar signs from numeric columns before conversion. | High |
| FR-11 | The system shall convert numeric text columns into integer or numeric data types. | High |
| FR-12 | The system shall convert the `SALE DATE` column into datetime format. | High |
| FR-13 | The system shall remove records where sale price is below `$1,000`. | High |
| FR-14 | The system shall remove records where gross square footage or land square footage is zero. | High |
| FR-15 | The system shall calculate property age using the year built. | High |
| FR-16 | The system shall calculate price per square foot using sale price divided by gross square footage. | High |
| FR-17 | The system shall classify properties into unit categories based on total units. | Medium |
| FR-18 | The system shall classify properties into property types using building-class codes. | High |
| FR-19 | The system shall create sale-year and sale-month columns from the sale date. | Medium |
| FR-20 | The system shall identify and remove extreme sale-price outliers using the 1st and 99th percentiles. | High |
| FR-21 | The system shall display summary statistics for sale price and price per square foot. | High |
| FR-22 | The system shall generate a histogram showing the distribution of sale prices. | High |
| FR-23 | The system shall generate a chart showing the share of sales by borough. | High |
| FR-24 | The system shall generate a chart showing the distribution of property types. | High |
| FR-25 | The system shall generate a violin plot showing the distribution of price per square foot. | Medium |
| FR-26 | The system shall generate a box plot comparing sale prices across boroughs. | High |
| FR-27 | The system shall generate a bar chart comparing median sale prices by property type. | High |
| FR-28 | The system shall generate a scatter plot showing the relationship between building size and sale price. | High |
| FR-29 | The system shall generate a correlation heatmap for numeric variables. | Medium |
| FR-30 | The system shall generate a treemap showing sales volume by borough and property type. | Medium |
| FR-31 | The system shall generate a stacked bar chart showing price bands by borough. | Medium |
| FR-32 | The system shall calculate the median sale price for each borough. | High |
| FR-33 | The system shall calculate the median sale price for each property type. | High |
| FR-34 | The system shall calculate correlation values between sale price and numeric variables. | Medium |
| FR-35 | The system shall present insights and conclusions based on the analysis. | High |

### 3.2 Non-Functional Requirements

| Requirement ID | Requirement | Priority |
|---|---|---|
| NFR-01 | The notebook shall use Python 3 and commonly available data-analysis libraries. | High |
| NFR-02 | The notebook shall be readable, organized, and divided into clear sections. | High |
| NFR-03 | The notebook shall include Markdown explanations before major analysis steps. | High |
| NFR-04 | The notebook shall use consistent colors and formatting across visualizations. | Medium |
| NFR-05 | The notebook shall handle missing and invalid values without producing incorrect results. | High |
| NFR-06 | The notebook shall remove extreme outliers to reduce distortion in price analysis. | High |
| NFR-07 | The notebook shall use median values where appropriate because sale prices are right-skewed. | High |
| NFR-08 | The notebook shall produce clear chart titles, axis labels, and legends. | High |
| NFR-09 | The notebook shall be reproducible when the dataset and required libraries are available. | High |
| NFR-10 | The notebook shall not require user login or personal data collection. | High |

---

## 4. External Interface Requirements

### 4.1 User Interface

The project uses a Jupyter Notebook interface.

Users interact with the project by:

- Opening the notebook in Jupyter Notebook or JupyterLab
- Running code cells from top to bottom
- Viewing printed outputs, tables, and charts
- Reading Markdown explanations and insights
- Modifying file paths or dataset names if required

### 4.2 Software Interfaces

The project uses the following Python libraries:

| Library | Purpose |
|---|---|
| Pandas | Data loading, cleaning, manipulation, and analysis |
| NumPy | Numerical calculations and array operations |
| Matplotlib | Static charts and visualizations |
| Seaborn | Statistical visualizations |
| Plotly Express | Interactive visualizations |
| Plotly Graph Objects | Advanced interactive visualizations |
| SciPy | Statistical calculations and regression analysis |

### 4.3 Data Interfaces

The project uses the following dataset:

| Item | Details |
|---|---|
| Dataset Name | NYC Citywide Rolling Calendar Sales |
| Source | New York City Department of Finance / NYC Open Data |
| File Format | CSV |
| Original Rows | Approximately 82,600 |
| Original Columns | 21 |
| Data Period | Previous 12 months of recorded property sales |

Important dataset columns include:

- `BOROUGH`
- `NEIGHBORHOOD`
- `BUILDING CLASS CATEGORY`
- `BUILDING CLASS AT PRESENT`
- `RESIDENTIAL UNITS`
- `COMMERCIAL UNITS`
- `TOTAL UNITS`
- `LAND SQUARE FEET`
- `GROSS SQUARE FEET`
- `YEAR BUILT`
- `SALE PRICE`
- `SALE DATE`

---

## 5. Data Requirements

### 5.1 Data Cleaning Requirements

The system shall perform the following data-cleaning steps:

- Remove the `EASE-MENT` column because it has 100% missing values
- Remove the `APARTMENT NUMBER` column because it has approximately 75% missing values
- Remove rows with missing values in important analysis columns
- Fill missing `ZIP CODE` and `ADDRESS` values with `"Unknown"`
- Remove duplicate records
- Remove records with sale price below `$1,000`
- Remove records with zero gross square footage or zero land square footage
- Remove extreme sale-price outliers using the 1st and 99th percentile method

### 5.2 Data Transformation Requirements

The system shall perform the following transformations:

- Convert borough codes into borough names
- Convert numeric text columns into numeric data types
- Convert sale dates into datetime format
- Create property age
- Create price per square foot
- Create unit category
- Create property type
- Create sale year
- Create sale month
- Create price bands for analysis

### 5.3 Data Quality Requirements

The final dataset used for analysis shall:

- Contain valid sale prices
- Contain valid gross and land square footage
- Contain valid year-built values
- Contain no missing values in major analysis columns
- Contain no duplicate rows
- Exclude extreme sale-price outliers

After cleaning and outlier removal, the project shall use **22,154 valid property-sales records**.

---

## 6. Analysis Requirements

### 6.1 Univariate Analysis

The system shall analyze individual variables, including:

- Sale price
- Borough
- Property type
- Price per square foot
- Unit category

The system shall identify the distribution, central value, spread, and frequency of these variables.

### 6.2 Bivariate Analysis

The system shall analyze relationships between two variables, including:

- Sale price and borough
- Sale price and property type
- Gross square footage and sale price
- Price per square foot and property characteristics
- Sale price and numeric variables

### 6.3 Multivariate Analysis

The system shall analyze relationships among three or more variables, including:

- Borough, property type, and sales volume
- Borough, price band, and sales share
- Borough, building size, and sale price
- Multiple numeric variables using correlation analysis

---

## 7. Use Cases

### Use Case 1: Load and Inspect Dataset

**Actor:** Data Analyst  
**Goal:** Load and inspect the NYC property-sales dataset  

**Main Flow:**

1. The analyst opens the Jupyter Notebook.
2. The analyst runs the library-import cell.
3. The analyst loads the CSV dataset using Pandas.
4. The system displays the first and last rows.
5. The analyst checks dataset shape, column names, data types, and missing values.

**Expected Result:**  
The dataset is successfully loaded and inspected.

### Use Case 2: Clean Property-Sales Data

**Actor:** Data Analyst  
**Goal:** Prepare the dataset for analysis  

**Main Flow:**

1. The analyst identifies missing values and invalid records.
2. The analyst removes unnecessary columns.
3. The analyst removes rows with missing important values.
4. The analyst converts text-based numeric columns into numeric format.
5. The analyst converts sale dates into datetime format.
6. The analyst removes invalid and duplicate records.
7. The analyst removes extreme sale-price outliers.

**Expected Result:**  
A clean dataset with valid property-sales records is created.

### Use Case 3: Analyze Sale Prices by Borough

**Actor:** Data Analyst  
**Goal:** Compare property prices across boroughs  

**Main Flow:**

1. The analyst groups the cleaned dataset by borough.
2. The analyst calculates median sale price for each borough.
3. The analyst creates a box plot of sale price by borough.
4. The analyst compares the price distribution across boroughs.

**Expected Result:**  
The system identifies the boroughs with the highest and lowest median sale prices.

### Use Case 4: Analyze Property Types

**Actor:** Data Analyst  
**Goal:** Understand property-type distribution and pricing  

**Main Flow:**

1. The analyst counts sales for each property type.
2. The analyst calculates the median sale price for each property type.
3. The analyst creates bar charts for sales count and median price.
4. The analyst compares property types.

**Expected Result:**  
The system identifies the most common and most expensive property types.

### Use Case 5: Analyze Building Size and Price

**Actor:** Data Analyst  
**Goal:** Examine the relationship between building size and sale price  

**Main Flow:**

1. The analyst selects gross square footage and sale price.
2. The analyst creates a scatter plot using log scales.
3. The analyst adds trend lines by borough.
4. The analyst calculates slope and R-squared values.

**Expected Result:**  
The system identifies how strongly building size is related to sale price in each borough.

---

## 8. Expected Outputs

The project shall produce the following outputs:

- Cleaned NYC property-sales dataset
- Summary statistics for sale price and price per square foot
- Sale-price distribution chart
- Borough-wise sales chart
- Property-type distribution chart
- Price-per-square-foot distribution chart
- Sale-price box plot by borough
- Median sale-price chart by property type
- Size-versus-price scatter plot
- Correlation heatmap
- Sales treemap by borough and property type
- Price-band chart by borough
- Monthly median sale-price trend chart
- Written insights and final conclusion

---

## 9. Acceptance Criteria

The project will be considered successful if:

- The NYC property-sales dataset is successfully loaded and cleaned.
- Missing, invalid, duplicate, and extreme outlier records are handled correctly.
- The final dataset contains valid sale prices, borough information, property type, and building-size data.
- The notebook produces clear and readable visualizations.
- The analysis identifies major price differences between boroughs.
- The analysis identifies the most common and most expensive property types.
- The analysis explains the relationship between building size and sale price.
- The project presents meaningful insights and a clear final conclusion.
- The notebook can be rerun successfully using the required dataset and libraries.

---

## 10. Future Enhancements

Future versions of the project may include:

- Machine-learning models to predict property sale prices
- Neighborhood-level price analysis
- Interactive dashboards using Streamlit or Plotly Dash
- Geographic maps of property sales
- Multi-year trend analysis
- Comparison of property prices before and after major market events
- Integration with additional real-estate datasets

---

## 11. References

- New York City Department of Finance, NYC Open Data  
- NYC Citywide Rolling Calendar Sales Dataset  
- Pandas Documentation  
- NumPy Documentation  
- Matplotlib Documentation  
- Seaborn Documentation  
- Plotly Documentation  
- IEEE Recommended Practice for Software Requirements Specifications, IEEE Std 830  
