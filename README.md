# Customer Churn Exploratory Data Analysis

## Project Overview

This project performs comprehensive exploratory data analysis on customer churn patterns in the banking sector. The analysis examines customer demographics, financial indicators, and behavioral patterns to identify key factors contributing to customer attrition.

## Problem Statement

Customer churn represents a significant challenge for financial institutions, resulting in decreased revenue and elevated customer acquisition costs. This analysis investigates the Churn Modelling dataset to understand patterns and relationships that influence customer retention, providing actionable insights for data-driven business decisions.

## Objectives

- Analyze dataset structure and variable relationships
- Perform data wrangling and quality assessment
- Conduct univariate, bivariate, and multivariate statistical analysis
- Identify churn patterns and risk factors
- Develop actionable recommendations for customer retention

## Dataset

**Source**: Kaggle - Churn Modelling Dataset  
**Size**: 10,000 records with 14 attributes  
**Target Variable**: Binary classification (Exited: 1 = Churned, 0 = Retained)

### Key Features

- **Demographics**: Age, Gender, Geography
- **Financial Metrics**: Credit Score, Balance, Estimated Salary
- **Banking Behavior**: Tenure, Number of Products, Active Membership Status
- **Account Details**: Credit Card Ownership

## Technical Stack

- **Python** 3.x
- **NumPy** - Numerical computations
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical graphics
- **Google Colab** - Cloud-based notebook environment

## Methodology

### 1. Data Preparation
- Removed non-analytical columns (RowNumber, CustomerId, Surname)
- Standardized column naming conventions
- Created derived features (age groups, tenure segments)

### 2. Data Quality Assessment
- Missing value analysis
- Duplicate record detection
- Data type validation

### 3. Exploratory Analysis
- **Univariate Analysis**: Distribution patterns of individual variables
- **Bivariate Analysis**: Relationships between features and churn
- **Multivariate Analysis**: Correlation matrices and multi-dimensional patterns

### 4. Visualization
- Distribution plots (histograms, KDE plots)
- Categorical analysis (count plots)
- Comparative analysis (box plots, violin plots)
- Correlation heatmaps
- Scatter plots for multi-variable relationships

## Key Findings

### Primary Churn Indicators

1. **Age**: Strong positive correlation with churn; older customers exhibit higher exit rates
2. **Geographic Location**: Significant regional variation in churn patterns
3. **Active Membership**: Inactive members demonstrate substantially higher churn rates
4. **Product Portfolio**: Single-product customers show elevated churn risk
5. **Account Balance**: Higher balance customers display increased attrition tendency

### Secondary Factors

- **Credit Score**: Moderate inverse relationship with churn
- **Tenure**: Long-term customers display greater stability
- **Estimated Salary**: Minimal correlation with churn behavior

### Statistical Insights

- Overall churn rate: Approximately 20%
- Churn is multifactorial, driven by combined variable interactions
- Most numerical variables exhibit weak inter-correlation
- Class imbalance present in target variable

## Recommendations

### Strategic Initiatives

1. **Enhance Customer Engagement**
   - Implement targeted communication for inactive members
   - Deploy loyalty programs and periodic engagement campaigns
   - Establish automated activity monitoring systems

2. **Product Diversification Strategy**
   - Design bundled product offerings
   - Implement cross-selling initiatives
   - Create incentives for multi-product adoption

3. **Demographic-Specific Programs**
   - Develop specialized retention programs for senior customers
   - Assign dedicated relationship managers for high-risk segments
   - Create age-appropriate financial products

4. **Geographic Optimization**
   - Deploy region-specific retention strategies
   - Customize marketing approaches based on local patterns
   - Investigate regional factors influencing churn

5. **High-Value Customer Protection**
   - Proactively engage high-balance account holders
   - Implement VIP customer service programs
   - Monitor high-value accounts for churn signals

6. **Onboarding Enhancement**
   - Strengthen new customer onboarding processes
   - Implement early relationship-building initiatives
   - Deploy welcome programs for tenure 0-3 years

## Getting Started

### Prerequisites

No local installation required. The analysis was performed using Google Colab with the following libraries:
- NumPy
- Pandas
- Matplotlib
- Seaborn

### Running the Analysis

1. Open the notebook file `Customer_Churn_EDA.ipynb` in Google Colab
2. Upload the `Churn_Modelling.csv` dataset to the Colab environment
3. Execute cells sequentially to reproduce the analysis

### Dataset Upload in Google Colab

Upload the dataset using the file upload method:
```python
from google.colab import files
uploaded = files.upload()
data = pd.read_csv('Churn_Modelling.csv')
```

## Analysis Workflow

1. Import required libraries
2. Load and inspect the dataset
3. Data dictionary review
4. Preliminary data exploration
5. Data wrangling and feature engineering
6. Data quality checks
7. Univariate analysis with visualizations
8. Bivariate analysis examining churn relationships
9. Multivariate analysis and correlation assessment
10. Insights synthesis and recommendation formulation

## Conclusion

The exploratory analysis reveals that customer churn in banking is a complex phenomenon influenced by multiple interacting factors. Age and customer engagement emerge as critical predictors, while geographic location and product usage significantly impact retention rates. The analysis emphasizes the necessity of holistic retention strategies that address demographic targeting, engagement optimization, and product diversification. Financial institutions can leverage these insights to implement data-driven interventions, reduce churn rates, and enhance long-term customer value.

## Future Work

- Develop predictive machine learning models for churn classification
- Implement feature importance analysis
- Create customer segmentation using clustering algorithms
- Build risk scoring system for proactive intervention
- Conduct time-series analysis if temporal data becomes available
- Deploy real-time churn prediction dashboard

## Author

Data Science Internship Project

## License

This project is developed for educational and analytical purposes.

## Acknowledgments

- Dataset source: Kaggle
- Internship program: Take it Smart
- Analysis conducted as part of data science training program
- Tools and libraries: Python ecosystem (NumPy, Pandas, Matplotlib, Seaborn)
