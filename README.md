# Customer Behavior Analysis & RFM-Based Customer Segmentation

## Project Overview

This project focuses on analyzing customer purchasing behavior and identifying meaningful customer segments using the RFM (Recency, Frequency, Monetary) analysis technique.

The goal is to understand customer behavior, evaluate retention and churn patterns, identify high-value customer groups, and provide actionable business recommendations.

**Internship:** Alfido Tech – Data Analytics Internship  
**Task:** Customer Behavior Analysis / Customer Segmentation

## Objectives

- Clean and preprocess customer transaction data.
- Perform feature engineering to create useful analytical features.
- Segment customers using RFM analysis.
- Analyze purchasing patterns across customer segments.
- Examine customer churn and retention trends.
- Develop actionable business recommendations.

## Dataset Overview

The dataset contains customer transaction and behavior information.

| Metric | Value |
|---|---:|
| Total transactions | 221,665 |
| Unique customers | 41,307 |
| Dataset start date | January 1, 2020 |
| Dataset end date | September 13, 2023 |

The original dataset contains 13 columns. Additional features were created during preprocessing and feature engineering.

*Note: The original customer dataset is not included in this repository.*

## Tools and Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- RFM Analysis
- Data Visualization

## Project Methodology

### 1. Data Cleaning and Preprocessing
- Checked missing values and duplicate records.
- Converted transaction dates into datetime format.
- Examined negative and zero values.
- Reviewed data quality and potential outliers.
- Preserved missing return values rather than automatically treating them as zero.

### 2. Feature Engineering

Created additional analytical features, including:

- Calculated Amount
- Amount Difference
- Purchase Day
- Purchase Month

### 3. Customer Segmentation

Applied RFM analysis using:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How frequently a customer purchased.
- **Monetary:** How much a customer spent.

Customers were grouped into seven segments:

| Customer Segment | Customers |
|---|---:|
| Hibernating | 13,832 |
| Champions | 10,055 |
| Loyal Customers | 5,807 |
| Potential Loyalists | 3,900 |
| Others | 2,988 |
| New Customers | 2,453 |
| At Risk | 2,272 |

### 4. Customer Behavior and Retention Analysis

Analyzed:
- Revenue contribution by customer segment.
- Monthly transaction trends.
- Product category purchasing patterns.
- Payment method distribution.
- Customer churn distribution.
- Churn rates across customer segments.
- Cohort-based customer retention patterns.

## Key Findings

- The analysis identified 41,307 unique customers.
- Champions represent approximately 24.34% of customers and contribute approximately 35.57% of RFM monetary revenue.
- Hibernating customers form the largest segment, representing approximately 33.49% of customers.
- Loyal Customers contribute approximately 17.22% of RFM monetary revenue.
- Overall customer churn is approximately 20.06%.
- Home, Electronics, Clothing and Books have relatively similar revenue shares.
- The cohort retention analysis provides a view of customer retention behavior over time.

## Business Recommendations

1. **VIP Loyalty Program:** Reward Champions with exclusive offers, loyalty points and early access to products.
2. **Win-Back Campaigns:** Re-engage Hibernating customers through personalized communication and targeted offers.
3. **Customer Retention:** Develop targeted retention campaigns for At Risk customers.
4. **Convert Potential Loyalists:** Encourage repeat purchases through membership benefits, cross-selling and rewards.
5. **New Customer Onboarding:** Introduce welcome offers, personalized recommendations and second-purchase incentives.

## Repository Contents

| File | Description |
|---|---|
| `Customer_Behavior_Analysis.ipynb` | Complete Python analysis notebook |
| `Customer_Segmentation_Report.docx` | Detailed project report |
| `Customer_Segmentation_Report.pdf` | PDF version of the report |
| `customer_distribution.png` | Customer segment distribution |
| `revenue_by_segment.png` | Revenue contribution by segment |
| `cohort_retention_heatmap.png` | Cohort retention visualization |
| Other PNG files | Customer behavior and purchasing visualizations |
| `01_Dataset_Overview.png` to `06_Analysis_Results.png` | Screenshots documenting analysis stages |

## Conclusion

This project demonstrates how data analytics and RFM-based customer segmentation can help businesses understand customer behavior, identify valuable customer groups, and develop effective customer retention strategies.

The findings and recommendations can support data-driven marketing decisions and improved customer relationship management.

---

**Project developed as part of the Alfido Tech Data Analytics Internship.**
