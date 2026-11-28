# Credit Risk Analysis

## Project Overview

This project analyzes credit risk and loan default patterns using borrower and loan-level data, with **SQL Server and Microsoft Power BI**. The dataset contains information about borrowers' financial circumstances, demographic characteristics, credit history, loan characteristics and repayment outcomes.

SQL Server was used for data storage allowing the dataset to be refreshed whenever needed, while Power BI was used for data preparation, cleaning, transformation, data modeling and visualization. Power Query was utilized to prepare and transform the data, while DAX was used to develop financial KPIs, calculate default rates and create analytical measures.

The project consists of four interactive dashboards, each addressing a different aspect of credit risk. The overall objective is to help financial institutions better understand their loan portfolios, identify borrower segments associated with higher default rates, evaluate lending risks and make more informed credit decisions.

By identifying patterns and relationships between borrower characteristics, financial indicators and loan defaults, the analysis provides insights that can support credit risk assessment, lending policies and risk-based pricing strategies.

## Dashboard 1: Credit Risk Overview

**Business Question/Problem: What is the overall default risk and financial performance of the loan portfolio?**

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/ed9ae47c-ca48-415a-96fc-e76095ba6c61"/>

This dashboard provides an overview of the loan portfolio, focusing on key credit risk indicators, loan distribution and annual lending trends. Its purpose is to assess overall portfolio performance and identify historical default patterns.

The company has 285 000 loans, of which 255 347 (89,60%) are non-defaulted and 29 653 (10,40%) are defaulted. Annual trends show that total, defaulted and non-defaulted loan volumes generally follow similar patterns. 2016 recorded the highest loan volume, while 2014 and 2017 recorded the lowest.

These findings provide insight into historical lending activity over time.

## Dashboard 2: Borrower Risk Analysis

**Business Question/Problem: Which borrower characteristics are associated with higher loan default rates?**

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/36588e3e-f33c-458c-b7c6-0cac8f13cd3f"/>

This dashboard examines historical loan default rates across borrower characteristics, including age, income, employment duration, employment type, dependents, education, marital status and credit score. The objective is to identify borrower groups associated with higher default rates.

The smallest differences in default rates (2,13–4,09%) appear across education, marital status, dependents, employment type and credit scores groups. However, these groups still have small differences showing slightly higher default rates for lower education, divorced and single borrowers, borrowers without dependents, unemployed borrowers and lower credit score groups.

On the other hand, age shows the largest variation, with default rates ranging from 5,27% to 20,25%. Younger borrowers having higher default rates than older borrowers. Income and employment characteristics also show notable differences. Income groups have default rates ranging from 9,08% to 19,03%, while employment duration groups range from 7,39% to 16,52%. Lower income and employment period groups have relatively higher default rates.

Age, income and employment characteristics show the strongest associations with historical loan defaults in this analysis. The findings suggest that younger age, lower income and shorter employment periods may be associated with higher credit risk. Borrowers with these characteristics could therefore be subject to more careful assessment before a loan is approved. For example, the business could consider applying lower loan limits, stricter eligibility requirements, additional verification procedures or risk-adjusted interest rates to help manage potential credit risk. 

However, the findings indicate associations rather than causal relationships and should therefore be considered alongside other credit risk indicators and different group sizes.

## Dashboard 3: Financial & Loan Risk Analysis

**Business Question/Problem: How do loan characteristics and borrowers' financial obligations relate to default risk?**

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/3e8339b2-19b4-461b-897f-1495ae69fc5f"/>

This dashboard investigates the relationship between loan characteristics, borrowers' financial obligations and loan default rates. It examines interest rates, loan amounts, co-signer status, number of credit lines, loan purpose, debt-to-income ratio, mortgage status and loan terms. Most continuous variables have been grouped into intervals to facilitate comparisons between different borrower and loan categories. The aim is to identify which loan characteristics and financial indicators are associated with higher default rates.

The results show that interest rates and loan amounts show the largest differences in default rates, ranging from 6,04% to 17,87% and from 8,06% to 15,79%. Both variables show a positive relationship with default rates, with higher interest rates and larger loan amounts generally associated with higher default rates.

The remaining six characteristics show smaller differences in default rates, ranging from 0,13% to 2,51%. Nevertheless, some patterns can still be identified. Higher default rates are observed among borrowers without a co-signer (guarantor), those with a higher number of credit lines, borrowers with non-home loan purposes, higher debt-to-income ratios and those without a mortgage. Loan term, however, does not show a clear relationship with default rates across the different loan durations, ranging from 12 to 60 months.

Overall, the findings suggest that interest rates and loan amounts are the most significant loan-related indicators associated with default risk in this analysis. However, the relationship between interest rates and default rates should be interpreted carefully, as higher interest rates may also reflect lenders charging riskier borrowers more for credit. Other characteristics, including the absence of a co-signer, a higher number of credit lines, higher debt-to-income ratios and the absence of a mortgage, may also provide additional information when assessing borrower risk.

From a business perspective, these findings could support more informed credit risk assessments and lending decisions. The business could consider these indicators when evaluating loan applications, determining appropriate loan limits and setting lending conditions. However, these relationships indicate associations rather than causal effects and should be considered alongside other credit risk indicators and different group sizes.

## Dashboard 4: Default Trend Analysis

**Business Question: How does loan default risk change over time, and are there periods of increased credit risk?**

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/1fcf8922-059b-473c-b2d1-648a8d33ecc8"/>

This dashboard provides an analysis of loan origination and default trends over time. First, it examines monthly loan origination and monthly default rates. It then analysis loan origination and default rate trends over time from 2013 to 2018. The monthly loan origination chart illustrates changes in the number of loans originated each month, while the default rate chart shows how the proportion of loans classified as default varies across different loan origination periods. In addition, the dashboard includes three slicers that allow users to filter the data by year, month and quarter. The aim is to examine how credit risk evolves over time and identify periods that may require closer attention from financial institutions.

Overall, loan origination and default rates have remained relatively stable between 2013 and 2018. Monthly loan origination show a slight decrease in February each year, accompanied by a decrease in default rates. The monthly default rates also show only minor variations in default risk across different loan origination periods. The highest default rate was recorded in March 2018, at 12,92%, while the lowest was observed in February 2018, at 10,52%.

Overall, the findings suggest that loan origination and default rates remain relatively stable, with no significant periods of increased credit risk identified in this dataset.

## Key Skills & Technologies

- **SQL Server:** Data storage, SQL querying and data management.
- **Microsoft Power BI:** Data modeling, dashboard development and data visualization.
- **Power Query:** Data cleaning, preparation and transformation.
- **DAX:** Calculated measures, financial KPIs and default rate calculations.
- **Data Analysis:** Exploratory data analysis, credit risk assessment, trend analysis and financial performance analysis.

## Key Objectives

- Assess the overall credit quality of the loan portfolio.
- Identify borrower characteristics associated with higher default rates.
- Analyze financial and loan-related risk indicators.
- Monitor loan default trends over time.
- Generate actionable insights to support more informed lending and credit risk management decisions.



