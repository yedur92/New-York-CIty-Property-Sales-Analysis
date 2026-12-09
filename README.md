# New-York-CIty-Property-Sales-Analysis
Python data-analysis project exploring NYC property sales to identify how borough, property type, building size, and unit count affect sale prices.
# New York City Property Sales Analysis

This project analyzes recent property-sales data in New York City using Python.  
The goal is to identify patterns in sale prices and understand how **borough, property type, building size, unit count, and time** are associated with property prices.

The project is useful for understanding pricing trends in the NYC real-estate market and can support buyers, sellers, investors, researchers, and city planners.

---

## Project Overview

The analysis uses the **NYC Citywide Rolling Calendar Sales** dataset, published by the New York City Department of Finance through NYC Open Data.

The dataset contains approximately **82,600 property-sale records** and **21 columns**, covering sales from the previous 12-month period.

Main questions explored in this project:

- How are property sale prices distributed across New York City?
- Which boroughs have the highest and lowest property prices?
- Which property types are most common and most expensive?
- How does building size relate to sale price?
- Do sale prices change across different months?
- Which property and location factors are most strongly associated with higher sale prices?

---

## Dataset

| Item | Details |
|---|---|
| **Dataset Name** | NYC Citywide Rolling Calendar Sales |
| **Source** | New York City Department of Finance / NYC Open Data |
| **Format** | CSV |
| **Original Rows** | Approximately 82,600 |
| **Original Columns** | 21 |
| **Data Period** | Previous 12 months of recorded property sales |
| **License** | Public domain |

Dataset link:  
[NYC Citywide Rolling Calendar Sales](https://catalog.data.gov/dataset/nyc-citywide-rolling-calendar-sales)

---

## Tools and Libraries

The project was completed using Python and the following libraries:

- **Pandas** — data loading, cleaning, and analysis  
- **NumPy** — numerical operations  
- **Matplotlib** — static visualizations  
- **Seaborn** — statistical visualizations  
- **Plotly** — interactive visualizations  
- **Jupyter Notebook** — project development and documentation  

---

## Data Cleaning and Preparation

The raw dataset required several cleaning steps before analysis.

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
- `NEIGHBORHOOD`
- `BUILDING CLASS CATEGORY`

Missing values in `ZIP CODE` and `ADDRESS` were replaced with `"Unknown"`.

### Converted Data Types

The following columns were converted to numeric format:

- `RESIDENTIAL UNITS`
- `TOTAL UNITS`
- `LAND SQUARE FEET`
- `GROSS SQUARE FEET`
- `SALE PRICE`

The `SALE DATE` column was converted to datetime format.

### Removed Invalid Records

Records were removed if they had:

- Sale price below `$1,000`
- Gross square footage equal to zero
- Land square footage equal to zero

These records were considered invalid or non-market transactions.

### Outlier Removal

Extreme sale-price outliers were removed using the **1st and 99th percentile** method.

After cleaning and outlier removal, the final dataset contained **22,154 valid property sales**.

---

## New Features Created

Several new columns were created to support the analysis:

| New Column | Description |
|---|---|
| `PROPERTY AGE` | Age of the property, calculated as 2026 minus the year built |
| `PRICE PER SQFT` | Sale price divided by gross square feet |
| `UNIT CATEGORY` | Groups properties into 1–2 units, 3–10 units, more than 10 units, or no units |
| `PROPERTY TYPE` | Classifies properties as family homes, apartments, condominiums, offices, retail, and other types |
| `SALE YEAR` | Year in which the sale occurred |
| `SALE MONTH` | Month in which the sale occurred |

---

## Exploratory Data Analysis

The project includes univariate, bivariate, and multivariate analysis.

### Univariate Analysis

The following variables were analyzed:

- Sale price distribution
- Sales by borough
- Property type distribution
- Price per square foot
- Sales by unit category

### Bivariate Analysis

The following relationships were explored:

- Sale price by borough
- Sale price by property type
- Gross square footage versus sale price
- Price per square foot distribution
- Correlation between numeric variables

### Multivariate Analysis

The following relationships were explored:

- Price bands by borough
- Sales volume by borough and property type
- Relationship between size, borough, and sale price
- Monthly changes in median sale price

---

## Key Findings

- The dataset contained **22,154 valid property sales** after cleaning and outlier removal.
- Sale prices were **strongly right-skewed**, with most properties selling at lower prices and a smaller number of very expensive properties increasing the average.
- The **median sale price was approximately $985,000**, while the **mean was approximately $1.74 million**.
- The median is a better measure of a typical sale price because it is less affected by extremely expensive properties.
- **Manhattan had the highest median sale price**, approximately **$4.80 million**.
- **Brooklyn had the second-highest median sale price**, approximately **$1.35 million**.
- **Staten Island had the lowest median sale price**, approximately **$770,000**.
- **Queens had the highest number of sales**, accounting for approximately **37.9%** of the cleaned dataset.
- **Family homes were the most common property type**, representing approximately **72.6%** of all sales.
- **Cooperative apartments had the highest median sale price**, approximately **$6.41 million**.
- **Family homes had the lowest median sale price**, approximately **$880,000**.
- Larger properties generally sold for higher prices, but the relationship between size and price varied by borough.
- In **Manhattan**, building size explained very little of the variation in sale price, suggesting that location and property type are more important.
- No single numeric variable strongly explained sale price on its own, indicating that price is influenced by multiple factors.

---

## Conclusion

This project successfully analyzed New York City property-sales data and identified the main factors associated with sale prices.

The analysis shows that **borough and property type are the strongest influences on sale price**. Manhattan is the highest-priced borough, while Queens has the highest sales volume. Family homes dominate the market by transaction count, but cooperative apartments and commercial properties tend to have higher median prices.

Building size has a positive relationship with sale price in most boroughs, but its effect is not consistent across the city. In Manhattan, location and property type appear to be more important than building size.

Overall, the project provides useful insights into the NYC property market and demonstrates how Python can be used for data cleaning, exploratory data analysis, visualization, and real-estate market analysis.

---

## Project Files

| File | Description |
|---|---|
| `New-York-CIty-Property-Sales-Analysis.ipynb` | Main Jupyter Notebook containing the complete analysis |
| `README.md` | Project documentation |
| `NYC Citywide Rolling Calendar Sales.csv` | Dataset used for the analysis |

---

## How to Run the Project

1. Download or clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells from top to bottom.

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

Open the notebook using:

```bash
jupyter notebook New-York-CIty-Property-Sales-Analysis.ipynb
```

---

## Future Improvements

Future versions of this project could include:

- Machine-learning models to predict property sale prices
- Neighborhood-level price analysis
- Analysis of property condition and renovation status
- Comparison of sales across multiple years
- Interactive dashboard using Plotly Dash or Streamlit
- Mapping property sales using geographic coordinates

---

## Author

This project was created as part of a data-analysis project focused on real-estate and property-market analytics.
