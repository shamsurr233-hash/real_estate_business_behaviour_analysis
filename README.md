🏡 Real Estate Business Performance Analysis
1. Project Overview

This project provides an analytical overview of real estate market trends using a cleaned dataset of 49,980 property listings collected from multiple regions.
The aim is to understand pricing behavior, location-based performance, market demand, and key property features that influence buying decisions.

By analyzing factors such as SqFt, Bedrooms, Bathrooms, Lot Size, Condition, and Days on Market, this project helps investors, real estate agencies, and property sellers make data-driven decisions.

2. Dataset Summary

Rows (after cleaning): 49,980

Columns: 21

Key Features Include:
🔹 Property Details

Bedrooms, Bathrooms, SqFt, Year Built, Lot Size

Property Type, Condition, Heating Type

🔹 Location

Address, City, State

Latitude, Longitude

🔹 Market & Financial Data

Price, Seller Type, HOA Monthly Fees, Has Pool

🔹 Sales Behavior

Days on Market, Sale Date

The cleaned dataset allows better accuracy in identifying pricing patterns, demand trends, and producing reliable insights for real estate decision-making.

3. Exploratory Data Analysis (EDA) Using Python
✔️ Data Preparation & Cleaning

Data Loading: Imported the dataset using pandas

Initial Exploration:

df.info() for structure

df.describe() for summary statistics

Missing Data Handling:

Checked null values and imputed missing values using category-wise median

Column Standardization:

Renamed columns to snake_case for better readability

Column Deletion:

Removed zip column as it was not needed

Fixing Inconsistent Formatting:

Cleaned incorrect or inconsistent values across multiple columns

Outlier Removal:

Used IQR method to remove extreme values

Data Type Correction:

Fixed incorrect data types in several columns

✔️ Special Statistical Checks

Created a Correlation Heatmap for numerical columns

Generated Price Distribution by Heating Type using Matplotlib

4. Database Integration (MySQL)

Connected Python to MySQL

Stored the cleaned DataFrame into SQL database

Used SQL queries for better analysis and cross-validation

5. SQL Queries Performed

Basic data exploration

Price distribution across states

Top expensive cities

Average price by property type

Properties with longest and shortest days on market

Filtering properties based on SqFt, bedrooms, or features

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/shamsurr233-hash/real_estate_business_behaviour_analysis/7232f02a415cbb260b8230fb9736e52bd7ad4ea2/Images/Untitled%20design%20(9).png" width="400"></td>

    <td><img src="https://raw.githubusercontent.com/shamsurr233-hash/real_estate_business_behaviour_analysis/7232f02a415cbb260b8230fb9736e52bd7ad4ea2/Images/Untitled%20design%20(10).png" width="400"></td>
  </tr>
</table>


6. Tools & Technologies Used

Python: Pandas, NumPy, Matplotlib, Seaborn

SQL: MySQL

Data Cleaning & Transformation

GitHub for version control

7. Key Insights (Add Screenshots Here)

📌 Example insights you may include:

Cities with highest property prices

Most common property types

Effect of SqFt and bedrooms on price

Days on market distribution

Correlation between features

(Add your images using <img width="400"> format.)

8. Conclusion

This analysis provides valuable insights into real estate pricing trends, market conditions, and location-based performance.
The cleaned dataset ensures accuracy, and the integration of Python + SQL enables deeper, more reliable analysis for business decisions.



✔️ Project Structure (folders: Images, Data, Notebooks, SQL)
✔️ Installation (Python and MySQ
