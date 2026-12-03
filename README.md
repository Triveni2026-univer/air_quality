# Air Quality Analysis Using K-Means Clustering and Linear Regression

## Project Overview
This project analyses air quality data using Python, statistical visualisation, and machine learning techniques. It explores pollution patterns, identifies relationships between environmental variables, groups similar observations using K-Means clustering, and examines the relationship between CO2 concentration and temperature using Linear Regression.

## Objectives
- Analyse air quality measurements and pollution patterns.
- Explore relationships between different air quality variables.
- Apply K-Means clustering to group similar observations.
- Determine the optimal number of clusters using the Elbow Method.
- Apply Linear Regression to study the relationship between CO2 and temperature.

## Dataset Description
The dataset contains numerical air quality measurements, including:

- PM2.5
- PM10
- NOx
- NO2
- SO2
- VOCs
- CO
- CO2
- CH4
- Temperature

## Technologies and Libraries
- Python
- Pandas – Data manipulation and preprocessing
- NumPy – Numerical operations
- Matplotlib – Data visualisation
- Seaborn – Statistical visualisation
- Scikit-learn – Machine learning
- StandardScaler – Feature standardisation

## Methods Used

1. **Exploratory Data Analysis (EDA):** Understanding data distributions and patterns.
2. **K-Means Clustering:** Grouping similar air quality observations.
3. **Elbow Method:** Selecting the optimal number of clusters.
4. **Correlation Analysis:** Identifying relationships between variables.
5. **Linear Regression:** Fitting a regression line between CO2 and temperature.
6. **Silhouette Analysis:** Evaluating clustering quality.

## Visualisations

The project includes four main visualisations:

### 1. PM2.5 Distribution
![PM2.5 Histogram](images/plot1_pm25_histogram.png)

### 2. Correlation Heatmap
![Correlation Heatmap](images/plot3_correlation_heatmap.png)

### 3. Elbow Method
![Elbow Method](images/plot4_elbow_method.png)

### 4. Linear Regression
![CO2 vs Temperature Regression](images/plot6_regression_line.png)

## Installation and Execution

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Run the Jupyter Notebook or upload it to Google Colab and execute the cells.

## Key Findings

- PM2.5 concentrations show a positively skewed distribution.
- Strong positive correlations exist between selected air quality variables.
- The Elbow Method suggests three clusters.
- Linear Regression indicates a positive relationship between CO2 and temperature.

## Conclusion

This project demonstrates how Python-based data analysis and machine learning techniques can be applied to environmental datasets. K-Means clustering helps identify groups within air quality observations, while Linear Regression provides insights into relationships between environmental variables.

## Author
**Lakshmi Triveni Meda**

Data Science | Python | Machine Learning | Data Analytics
