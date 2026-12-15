# New York City Property Sales Analysis

This project analyzes recent property-sales data in New York City using Python.  
The goal is to identify patterns in sale prices and understand how **borough, property type, building size, unit count, and time** are associated with property prices.

The project is useful for understanding pricing trends in the NYC real-estate market and can support buyers, sellers, investors, researchers, and city planners.

---

## Project Overview

The analysis uses the **NYC Citywide Rolling Calendar Sales** dataset, published by the New York City Department of Finance through NYC Open Data.

The original dataset contains **82,576 property-sale records** and **21 columns**, covering the previous 12-month period of recorded sales. The project includes data cleaning, feature engineering, exploratory data analysis, and 14 visualizations supported by statistical summaries and interpretations.

Main questions explored in this project:

- How are property sale prices distributed across New York City?
- Which boroughs have the highest sales volumes and median sale prices?
- Which property types are most common and most expensive?
- How is unit count associated with sale price?
- How does building size relate to sale price across different boroughs?
- How do median sale prices vary by month?
- How does the distribution of price bands differ across boroughs?
- Which property and location characteristics are associated with higher sale prices?

---

## Dataset

| Item | Details |
|---|---|
| **Dataset Name** | NYC Citywide Rolling Calendar Sales |
| **Source** | New York City Department of Finance / NYC Open Data |
| **Format** | CSV |
| **Original Rows** | 82,576 |
| **Original Columns** | 21 |
| **Cleaned Rows** | 22,154 |
| **Columns after Feature Engineering and EDA** | 26 |
| **Data Period** | Previous 12 months of recorded property sales |
| **License** | Public domain |

Dataset link:  
[NYC Citywide Rolling Calendar Sales](https://catalog.data.gov/dataset/nyc-citywide-rolling-calendar-sales)

Direct download:  
[Download CSV](https://data.cityofnewyork.us/api/views/usep-8jbt/rows.csv?accessType=DOWNLOAD)

---

## Tools and Libraries

The project was completed using Python and the following libraries:

- **Pandas** — data loading, cleaning, feature engineering, and analysis
- **NumPy** — numerical operations and logarithmic transformations
- **Matplotlib** — static visualizations
- **Seaborn** — statistical visualizations
- **Plotly** — interactive visualizations
- **Jupyter Notebook** — project development and documentation

---

## Data Cleaning and Preparation

The raw dataset required several cleaning and preprocessing steps before analysis.

### Removed Columns

The following columns were removed:

- `EASE-MENT` — contained 100% missing values
- `APARTMENT NUMBER` — had approximately 75% missing values and was not needed for the analysis

### Removed Missing Values

Rows with missing values in important analysis columns were removed, including:

- `SALE PRICE`
- `GROSS SQUARE FEET`
- `LAND SQUARE FEET`
- `YEAR BUILT`
- `BOROUGH`
- `BUILDING CLASS CATEGORY`

Missing values in `ZIP CODE` and `ADDRESS` were replaced with `"Unknown"`.

Missing sale prices and square footage values were not imputed because doing so could introduce artificial values and distort the analysis. Property sizes also vary considerably across boroughs and building types.

### Checked Duplicate Records

Duplicate rows were checked after the initial missing-value treatment. No duplicate rows were found at this stage.

### Standardized Data

- Converted numerical borough codes into borough names: Manhattan, Bronx, Brooklyn, Queens, and Staten Island.
- Removed leading and trailing spaces from column names and selected text columns.
- Removed commas, dollar signs, and extra spaces from selected numeric columns before conversion.

### Converted Data Types

The following columns were converted to numeric format:

- `RESIDENTIAL UNITS`
- `TOTAL UNITS`
- `LAND SQUARE FEET`
- `GROSS SQUARE FEET`
- `SALE PRICE`

Invalid numeric values were converted to missing values using `errors='coerce'`.

The `SALE DATE` column was converted to datetime format using the `%m/%d/%Y` date format.

### Removed Invalid Records

Records were excluded if they had:

- Sale price below `$1,000`
- Gross square footage that was zero, negative, or missing
- Land square footage that was zero, negative, or missing

These filters were applied to exclude nominal-price transactions and records unsuitable for the size-based analysis.

### Outlier Removal

Extreme sale-price values were excluded using the **1st and 99th percentile** method. Only records within these percentile boundaries were retained.

The dataset index was reset after cleaning.

| Cleaning Stage | Number of Records |
|---|---:|
| Original dataset | 82,576 |
| After initial missing-value treatment | 43,256 |
| After sale-price and square-footage filtering | 22,607 |
| After outlier removal | 22,154 |

The final cleaned dataset contained **22,154 property sales**, approximately **26.8%** of the original records.

---

## New Features Created

Several new columns were created to support the analysis:

| New Column | Description |
|---|---|
| `PROPERTY AGE` | Age of the property, calculated as 2026 minus the year built |
| `PRICE PER SQFT` | Sale price divided by gross square feet |
| `UNIT CATEGORY` | Groups properties into no units, 1–2 units, 3–10 units, or more than 10 units |
| `PROPERTY TYPE` | Classifies properties using the prefix of `BUILDING CLASS AT PRESENT` into family homes, residential apartments, cooperative apartments, condominiums, offices, retail, garage/industrial, vacant land, and other types |
| `SALE YEAR` | Year in which the sale occurred |
| `SALE MONTH` | Numerical month in which the sale occurred |
| `PRICE BAND` | Groups sale prices into four ranges using boundaries of $500,000, $1 million, and $2 million; created during EDA |

The dataset contained 25 columns after preprocessing and 26 columns after the creation of `PRICE BAND` during exploratory data analysis.

---

## Exploratory Data Analysis

The project includes **14 visualizations** covering univariate, bivariate, and multivariate analysis. Each visualization is accompanied by an explanation, key values, and insights.

### Univariate Analysis

The following variables were analyzed:

1. Sale Price Distribution — histogram
2. Share of Sales by Borough — donut chart
3. Property Type Sales Distribution — horizontal bar chart
4. Price per Square Foot Distribution — violin chart
5. Sales Count by Unit Category — bar chart

### Bivariate Analysis

The following relationships were explored:

6. Sale Price by Unit Category — median sale-price bar chart
7. Size vs Price with Trendline — log-scale scatter plot
8. Sale Price Over Time — monthly median sale-price line chart
9. Sale Price by Borough — box plot
10. Sale Price by Property Type — median sale-price horizontal bar chart
11. Borough and Property Type Treemap — sales-volume comparison

### Multivariate Analysis

The following relationships were explored:

12. Correlation Heatmap — relationships between numerical variables
13. Size vs Price by Borough — log-scale scatter plot with borough-specific trendlines
14. Share of Sales by Price Band by Borough — 100% stacked bar chart

---

## Key Findings

- The cleaned dataset contained **22,154 property sales** after missing-value treatment, filtering, and outlier removal.
- Sale prices were **strongly right-skewed**, with a median of approximately **$985,000** and a mean of approximately **$1.74 million**. The median is more representative of a typical transaction because it is less affected by high-priced sales.
- **Manhattan had the highest median sale price**, approximately **$4.80 million**, followed by Brooklyn at **$1.35 million**. Staten Island had the lowest median at approximately **$770,000**.
- **Queens had the highest sales volume**, with 8,404 sales, accounting for approximately **37.9%** of the cleaned dataset. Manhattan had the lowest sales volume, at 1,054 sales (approximately 4.8%).
- **Family homes were the most common property type**, with 16,076 sales (72.6%), followed by residential apartments with 3,366 sales (15.2%).
- Under the notebook's property classification, **cooperative apartments had the highest median sale price**, approximately **$6.41 million**, while family homes had the lowest, approximately **$880,000**.
- The **median price per square foot was $525**, compared with a mean of $608. The middle 50% of transactions ranged from approximately $384 to $700 per square foot.
- Properties with **1–2 units accounted for 77.6% of sales**, with a median sale price of $900,000. Properties with more than 10 units had a median sale price of approximately $3.44 million.
- Properties classified as having no units had the highest median price of approximately $3.84 million, but this category contained only 23 transactions and should be interpreted cautiously.
- Building size had a **moderate positive relationship with sale price on a logarithmic scale**, with a correlation of **0.572** and an R² of approximately **32.8%**.
- The size-price relationship varied considerably across boroughs. It was strongest in Queens and weakest in Manhattan.
- September had the highest median sale price by calendar month, at approximately **$1.07 million**, while November had the lowest, at **$950,000**. The difference was approximately $120,000.
- Queens and family homes formed the largest borough-property type combination, with **6,891 sales**.
- In the untransformed numerical correlation heatmap, total units had the highest correlation with sale price (0.17), followed by gross square feet (0.13). These weak correlations indicate that no single numerical variable in the heatmap adequately describes sale price on its own.
- The most common price band was **$500,000–$1 million**, containing 10,216 sales (46.1%).
- **76.9% of Manhattan sales exceeded $2 million**, compared with 2.9% in Staten Island, highlighting substantial differences in the price mix across boroughs.

### Median Sale Price by Borough

| Borough | Median Sale Price |
|---|---:|
| Manhattan | $4,800,000 |
| Brooklyn | $1,350,000 |
| Queens | $953,000 |
| Bronx | $850,000 |
| Staten Island | $770,000 |

### Relationship Between Building Size and Sale Price by Borough

The following correlations and R² values were calculated using log-transformed gross square footage and sale price.

| Borough | Correlation (r) | R² |
|---|---:|---:|
| Queens | 0.64 | 41.31% |
| Staten Island | 0.63 | 39.33% |
| Bronx | 0.58 | 33.62% |
| Brooklyn | 0.50 | 24.73% |
| Manhattan | -0.06 | 0.39% |

Building size explains a greater proportion of the variation in log sale prices in Queens and Staten Island than in Manhattan. These relationships describe statistical associations rather than causal effects.

---

## Conclusion

This project successfully analyzed New York City property-sales data and identified important property and location characteristics associated with sale prices.

The analysis shows that **borough and property type are strongly associated with sale price**. Manhattan has the highest median sale price, while Queens has the highest sales volume. Family homes dominate the cleaned dataset by transaction count, while cooperative apartments and several commercial property categories have higher median prices.

Building size has a positive relationship with sale price in most boroughs, but the strength of this relationship is not consistent across the city. In Manhattan, building size alone provides very little explanatory power, suggesting that other property and location characteristics may be important.

The analysis of unit categories, price per square foot, monthly median prices, and price bands provides further insights into the differences between property transactions across New York City.

Overall, the project demonstrates how Python can be used for data cleaning, preprocessing, feature engineering, exploratory data analysis, statistical interpretation, and real-estate market analysis.

### Limitations

- Approximately 73.2% of the original records were excluded during preprocessing. The findings therefore describe the cleaned dataset and may not represent the entire NYC property market.
- Sale-price percentile filtering may exclude genuine high-value and low-value transactions.
- Property types are based on simplified building-class prefix mappings, which may not capture all official building-class distinctions.
- Property age is calculated using a fixed reference year of 2026 rather than the individual sale year.
- Monthly median prices are grouped by calendar month, not by year and month. They do not establish a continuous chronological trend or long-term seasonality.
- Descriptive comparisons and correlations identify associations, not causation or independently measured effects.

---

## Project Files

| File | Description |
|---|---|
| `New-York-CIty-Property-Sales-Analysis.ipynb` | Main Jupyter Notebook containing the complete analysis |
| `README.md` | Project documentation |
| `NYC Citywide Rolling Calendar Sales.csv` | Dataset used for the analysis |
| `SRS.md` | Software Requirements Specification |

---

## How to Run the Project

1. Download or clone this repository.
2. Ensure that `NYC Citywide Rolling Calendar Sales.csv` is in the same directory as the notebook.
3. Install the required Python libraries.
4. Open the Jupyter Notebook.
5. Run the notebook cells from top to bottom.

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

Open the notebook using:

```bash
jupyter notebook New-York-CIty-Property-Sales-Analysis.ipynb
```

The dataset is updated on a rolling basis. Downloading a newer version may produce different record counts, statistics, and visualizations from those documented in this project.

---

## Future Improvements

Future versions of this project could include:

- Machine-learning models to predict property sale prices
- Neighborhood-level price analysis
- More detailed property classification using official building-class definitions
- Analysis of property condition and renovation status, if suitable data is available
- Comparison of sales across multiple years using chronological monthly trends
- Investigation of the impact of missing-value treatment and outlier filtering
- Interactive dashboard using Plotly Dash or Streamlit
- Mapping property sales using geographic coordinates

---

## Author

This project was created as part of a data-analysis project focused on real-estate and property-market analytics.

## Project Documentation

- [Software Requirements Specification (SRS)](SRS.md)
- [New York City Property Sales Analysis Notebook](New-York-CIty-Property-Sales-Analysis.ipynb)
