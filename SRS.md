# Software Requirements Specification  
## New York City Property Sales Analysis

**Project Title:** New York City Property Sales Analysis  
**Project Type:** Data Analysis Project  
**Prepared By:** [Your Name]  
**Date:** December 2026  
**Version:** 1.1  

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document describes the requirements for the **New York City Property Sales Analysis** project.

The project analyzes recent property-sales data from New York City using Python. It identifies patterns in sale prices and examines how borough, property type, building size, unit count, and time are associated with property prices.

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
- To examine how borough is associated with sale price
- To analyze the relationship between property type and sale price
- To study the relationship between building size and sale price, overall and by borough
- To compare sales counts and median prices by unit category
- To examine calendar-month median prices and borough-wise price-band shares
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
- Extreme price values may influence descriptive statistics; percentile trimming is used for this analysis, but excluded transactions may be genuine

### 2.6 Constraints

The project has the following constraints:

- The analysis is limited to the data available in the selected NYC property-sales dataset
- The project analyzes historical sales data and does not predict future prices
- Some columns contain missing values, which may reduce the number of usable records
- The dataset covers approximately one year of sales, so long-term market trends cannot be fully analyzed
- The analysis is based on available property characteristics and does not include factors such as property condition, renovation quality, or exact neighborhood amenities

- Only 22,154 of 82,576 original records (26.83%) are retained; exclusions may introduce selection bias.
- Simplified building-class prefixes may misclassify properties.
- Property age uses 2026 as a fixed reference year.
- Monthly aggregation uses month numbers without separating years; it is not a chronological time series.
- Statistical associations do not establish causation.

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
| FR-08 | The system shall check for duplicate rows and remove them if found (none were detected in the analyzed snapshot). | High |
| FR-09 | The system shall convert borough codes into borough names. | High |
| FR-10 | The system shall remove commas and dollar signs from numeric columns before conversion. | High |
| FR-11 | The system shall convert numeric text columns into integer or numeric data types. | High |
| FR-12 | The system shall convert the `SALE DATE` column into datetime format. | High |
| FR-13 | The system shall remove records where sale price is below `$1,000`. | High |
| FR-14 | The system shall retain only records with positive gross and land square footage. | High |
| FR-15 | The system shall calculate property age as 2026 minus the year built. | High |
| FR-16 | The system shall calculate price per square foot using sale price divided by gross square footage. | High |
| FR-17 | The system shall classify properties into unit categories based on total units. | Medium |
| FR-18 | The system shall classify properties into property types using prefixes of `BUILDING CLASS AT PRESENT`. | High |
| FR-19 | The system shall create sale-year and sale-month columns from the sale date. | Medium |
| FR-20 | The system shall identify and remove extreme sale-price outliers using the 1st and 99th percentiles. | High |
| FR-21 | The system shall display summary statistics for sale price and price per square foot. | High |
| FR-22 | The system shall generate a histogram showing the distribution of sale prices. | High |
| FR-23 | The system shall generate a chart showing the share of sales by borough. | High |
| FR-24 | The system shall generate a chart showing the distribution of property types. | High |
| FR-25 | The system shall generate a violin plot showing the distribution of price per square foot. | Medium |
| FR-26 | The system shall generate a box plot comparing sale prices across boroughs. | High |
| FR-27 | The system shall generate a bar chart comparing median sale prices by property type. | High |
| FR-28 | The system shall generate a log-log scatter plot of building size and sale price with an OLS trendline. | High |
| FR-29 | The system shall generate a correlation heatmap for numeric variables. | Medium |
| FR-30 | The system shall generate a treemap showing sales volume by borough and property type. | Medium |
| FR-31 | The system shall generate a 100% stacked bar chart showing price-band shares by borough. | Medium |
| FR-32 | The system shall calculate the median sale price for each borough. | High |
| FR-33 | The system shall calculate the median sale price for each property type. | High |
| FR-34 | The system shall calculate correlation values between sale price and numeric variables. | Medium |
| FR-35 | The system shall present insights and conclusions based on the analysis. | High |
| FR-36 | The system shall trim whitespace from column names and selected text columns. | High |
| FR-37 | The system shall reset the DataFrame index after outlier removal. | Medium |
| FR-38 | The system shall generate a bar chart showing sales count by unit category. | High |
| FR-39 | The system shall calculate and visualize median sale prices by unit category. | High |
| FR-40 | The system shall generate a line chart of median sale prices grouped by calendar month. | High |
| FR-41 | The system shall calculate overall Pearson correlation and R-squared for log-transformed gross square footage and sale price. | High |
| FR-42 | The system shall generate a combined log-log scatter plot with separate OLS trendlines by borough. | High |
| FR-43 | The system shall calculate Pearson correlation and R-squared separately for each borough using log-transformed values. | High |
| FR-44 | The system shall classify sale prices into four predefined price bands. | Medium |
| FR-45 | The system shall calculate the percentage share of each price band within each borough. | Medium |
| FR-46 | The system shall provide written interpretations and supporting statistical summaries where applicable. | High |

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
| Statsmodels | OLS regression trendlines through Plotly Express |

### 4.3 Data Interfaces

The project uses the following dataset:

| Item | Details |
|---|---|
| Dataset Name | NYC Citywide Rolling Calendar Sales |
| Source | New York City Department of Finance / NYC Open Data |
| File Format | CSV |
| Original Rows | 82,576 |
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
- Remove rows with missing values in `SALE PRICE`, `GROSS SQUARE FEET`, `LAND SQUARE FEET`, `YEAR BUILT`, `BOROUGH`, and `BUILDING CLASS CATEGORY`
- Fill missing `ZIP CODE` and `ADDRESS` values with `"Unknown"`
- Check for duplicate records and remove them if found (none were detected)
- Remove records with sale price below `$1,000`
- Retain records with positive gross and land square footage
- Trim whitespace and remove commas and dollar signs from selected numeric fields before conversion
- Reset the index after outlier removal
- Remove extreme sale-price outliers using the 1st and 99th percentile method

### 5.2 Data Transformation Requirements

The system shall perform the following transformations:

- Convert borough codes into borough names
- Convert numeric text columns into numeric data types
- Convert sale dates into datetime format
| Derived Feature | Definition |
|---|---|
| `PROPERTY AGE` | 2026 minus `YEAR BUILT` |
| `PRICE PER SQFT` | Sale price divided by gross square footage |
| `UNIT CATEGORY` | No Units, 1–2 Units, 3–10 Units, More than 10 Units |
| `PROPERTY TYPE` | Simplified classification by building-class prefix |
| `SALE YEAR` | Year extracted from sale date |
| `SALE MONTH` | Month number extracted from sale date |
| `PRICE BAND` | Created during EDA using `pd.cut()` with right-inclusive boundaries: up to $500,000; above $500,000 to $1 million; above $1 million to $2 million; above $2 million |

### 5.3 Data Quality Requirements

The final dataset used for analysis shall:

- Contain valid sale prices
- Contain valid gross and land square footage
- Contain non-missing year-built values (minimum and maximum inspected)
- Contain no missing values in major analysis columns
- Contain no duplicate rows
- Exclude extreme sale-price outliers

For the dataset snapshot used in the notebook, cleaning and outlier removal retained **22,154 property-sales records**. This count may vary for a newer dataset snapshot.

---

## 6. Analysis Requirements

### 6.1 Univariate Analysis

The system shall analyze individual variables using the following visualizations:

1. Sale price distribution — histogram
2. Share of sales by borough — donut chart
3. Property type sales distribution — horizontal bar chart
4. Price per square foot distribution — violin plot
5. Sales count by unit category — interactive bar chart

### 6.2 Bivariate Analysis

The system shall analyze relationships using:

6. Sale price by unit category — median-price bar chart
7. Size vs price with trendline — log-log scatter plot with OLS regression
8. Sale price over time — calendar-month median-price line chart
9. Sale price by borough — box plot
10. Sale price by property type — horizontal median-price bar chart
11. Borough and property type treemap — sales volume

### 6.3 Multivariate Analysis

The system shall analyze multiple variables using:

12. Correlation heatmap — Pearson correlations between selected numeric variables
13. Size vs price by borough — combined log-log scatter plot with borough-specific OLS trendlines
14. Share of sales by price band by borough — 100% stacked bar chart

The system shall report overall and borough-wise correlation and R-squared values for log-transformed size and price. The categorization above follows the notebook's organization.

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
4. The analyst calculates Pearson correlation and R-squared values for log-transformed size and price.

**Expected Result:**  
The system identifies how strongly building size is related to sale price in each borough.

### Use Case 6: Analyze Sales by Unit Category

**Actor:** Data Analyst  
**Goal:** Compare sales volume and pricing by unit count  

**Main Flow:**

1. The analyst group sales by unit category.
2. The analyst calculate transaction counts and median sale prices.
3. The analyst generate and interpret the two bar charts.

**Expected Result:**  
Sales volume and median prices are compared across unit categories.

### Use Case 7: Analyze Monthly Sale Prices

**Actor:** Data Analyst  
**Goal:** Compare calendar-month median prices  

**Main Flow:**

1. The analyst extract month numbers from sale dates.
2. The analyst calculate median sale price for each month number.
3. The analyst generate a line chart and identify the highest and lowest monthly medians.

**Expected Result:**  
Calendar-month price patterns are identified without implying a chronological trend.

### Use Case 8: Analyze Price Bands by Borough

**Actor:** Data Analyst  
**Goal:** Compare price distributions across boroughs  

**Main Flow:**

1. The analyst create four price bands.
2. The analyst count sales by borough and price band.
3. The analyst calculate within-borough percentages and generate a 100% stacked bar chart.

**Expected Result:**  
Price-band shares are compared across boroughs.

### Use Case 9: Analyze Correlation Between Variables

**Actor:** Data Analyst  
**Goal:** Identify numeric associations  

**Main Flow:**

1. The analyst select numeric property characteristics.
2. The analyst calculate the Pearson correlation matrix.
3. The analyst generate and interpret an annotated heatmap.

**Expected Result:**  
Positive, negative and weak associations are identified without causal claims.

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
- Sales count by unit category chart
- Median sale price by unit category chart
- Borough-wise size-versus-price scatter plot with OLS trendlines
- Overall and borough-wise log-scale correlation and R-squared statistics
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
- All seven derived features and 14 visualizations are generated.
- Overall and borough-wise log-scale correlation and R-squared values are calculated.
- Price-band shares total approximately 100% within each borough.
- Unit-category and calendar-month price patterns are analyzed.
- Interpretations acknowledge the limitations of the methodology.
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
- Statsmodels Documentation  
- IEEE Recommended Practice for Software Requirements Specifications, IEEE Std 830  
