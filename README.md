# 🏠 House Price Data Analysis & Visualization Dashboard

**End-to-End Data Analytics Project using Python**

## 📌 Project Overview

- This project focuses on analyzing real-estate housing data to identify the key factors influencing house prices.
- It demonstrates an end-to-end Data Analytics workflow, including data understanding, data cleaning, missing value analysis, exploratory data analysis (EDA), and data visualization using Python.
- The project explores relationships between property size, construction quality, location, and sale prices to generate meaningful business insights.
- The analysis helps understand housing market trends and the factors associated with property values.

## 🎯 Project Objectives

- Understand and explore the housing dataset.
- Clean and preprocess raw housing data.
- Identify and handle missing values.
- Perform Exploratory Data Analysis (EDA).
- Analyze relationships between housing features and sale prices.
- Create meaningful visualizations using Matplotlib and Seaborn.
- Identify important factors influencing house prices.
- Generate actionable business insights.

## 🛠️ Skills & Tools Used (ATS Optimized)

- Python
- NumPy
- Pandas
- Data Cleaning & Preprocessing
- Missing Value Analysis
- Missing Value Treatment
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Visualization
- Matplotlib
- Seaborn
- Data Interpretation
- Business Analytics

## 📂 Dataset Information

**Dataset Name:** Ames Housing Dataset

**Rows:** 1,460

**Columns:** 81

**Target Variable:** `SalePrice`

**Key Features:**

- **Property Size:** GrLivArea, LotArea, TotalBsmtSF
- **Structure:** BedroomAbvGr, FullBath, HalfBath, TotRmsAbvGrd
- **Quality:** OverallQual, OverallCond
- **Location:** Neighborhood
- **Construction:** YearBuilt, YearRemodAdd
- **Garage:** GarageCars, GarageArea

## 🔍 Project Workflow

### 1️⃣ Data Loading & Understanding

- Loaded the dataset using Pandas.
- Examined dataset dimensions using shape.
- Checked column names and data types.
- Generated descriptive statistics.
- Identified missing values and unnecessary columns.

### 2️⃣ Data Cleaning & Preprocessing

- Inspected the dataset for missing values.
- Identified relevant numerical and categorical features.
- Removed unnecessary columns where required.
- Prepared the dataset for exploratory analysis.
- Checked data consistency and quality.

### 3️⃣ Missing Value Analysis & Treatment

**Missing values were identified in multiple columns, including:**

1. PoolQC
2. MiscFeature
3. Alley
4. Fence
5. MasVnrType
6. LotFrontage
7. Garage-related features

**Approach Used:**

- Analyzed missing values across dataset columns.
- Examined numerical and categorical features separately.
- Applied appropriate missing value handling methods during preprocessing.
- Considered the meaning of missing values in housing-related features.

### 4️⃣ Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand the dataset and discover meaningful patterns.

**Key Analysis Areas:**

1. Distribution of house sale prices.
2. Relationship between living area and sale prices.
3. Average house prices across different neighborhoods.
4. Correlations between numerical features.
5. Impact of overall quality ratings on house prices.

### 5️⃣ Data Visualization Dashboard

Created five visualizations using Matplotlib and Seaborn to understand housing market trends.

**Visualizations Included:**

**1. House Price Distribution – Histogram**

- Analyzed the distribution of house sale prices.
- Identified the frequency of properties across different price ranges.
- Helped understand the spread and skewness of house prices.

**2. Living Area vs. House Price – Scatter Plot**

- Examined the relationship between living area (`GrLivArea`) and house prices (`SalePrice`).
- Identified how property size influences house prices.
- Observed pricing patterns and potential outliers.

**3. Average House Prices Across Neighborhoods – Bar Plot**

- Compared average house prices across different neighborhoods.
- Identified geographical variations in property values.
- Highlighted neighborhoods with relatively higher and lower average prices.

**4. Correlation Between Numerical Features – Heatmap**

- Analyzed correlations between numerical variables.
- Identified features strongly associated with house prices.
- Helped understand relationships between different housing characteristics.

**5. House Price Distribution by Quality Rating – Box Plot**

- Compared house price distributions across different overall quality ratings (`OverallQual`).
- Analyzed median prices and price variations.
- Identified how construction quality relates to property values.

## 📊 Key Insights

1. Living area (`GrLivArea`) shows a strong positive relationship with house prices.
2. Average house prices vary across different neighborhoods.
3. Numerical features have different levels of correlation with sale prices.
4. Properties with higher overall quality ratings generally have higher sale prices.
5. House prices show variations and potential outliers across different price ranges.

## 📈 Business Recommendations

1. Real-estate businesses should consider living area as an important factor when evaluating property prices.
2. Location-based pricing analysis can help identify high-value and affordable housing markets.
3. Construction quality should be considered when estimating property value.
4. Buyers and sellers should compare properties using multiple features rather than relying on a single factor.
5. Data-driven analysis can support better property valuation and real-estate investment decisions.

## ⚠️ Limitations & Assumptions

**Limitations:**

- No inflation adjustment was performed.
- Location analysis is limited to the available neighborhood information.
- Correlation does not necessarily imply causation.
- No predictive modeling was included in this project.

**Assumptions:**

- The dataset represents housing market conditions during its collection period.
- The available housing features provide a useful basis for exploratory analysis.
- The observed relationships can help understand general housing price patterns.

## 🏁 Conclusion

This project demonstrates the practical application of Python in real-estate data analysis. Through data cleaning, missing value analysis, exploratory data analysis, and visualization, meaningful patterns and relationships influencing house prices were identified.

The analysis highlights the importance of property size, location, and construction quality in understanding housing market trends.

Overall, this project strengthened practical skills in Python, Pandas, NumPy, Matplotlib, Seaborn, and Exploratory Data Analysis.

## 👨‍💻 Author

**Manav Gedam**

B.E. – Information Technology

**Project:** House Price Data Analysis & Visualization Dashboard
