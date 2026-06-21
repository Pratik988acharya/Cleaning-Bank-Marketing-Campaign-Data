 Cleaning Bank Marketing Campaign Data

This project focuses on cleaning, transforming, and restructuring a bank marketing dataset using Python and Pandas. The raw dataset is processed to improve data quality, standardize formats, and prepare it for further analysis or machine learning applications.

Key Features

* Loaded and explored the bank marketing dataset using Pandas.
* Split the original dataset into three normalized tables:

  * **Client Data** – customer demographics and financial information.
  * **Campaign Data** – marketing campaign interactions and outcomes.
  * **Economics Data** – economic indicators related to customers.
 Cleaned categorical variables by standardizing text formats and handling missing values.
 Converted relevant columns into boolean data types for efficient storage and analysis.
 Created a new `last_contact_date` feature by combining year, month, and day information and converting it into a datetime format.
 Transformed campaign outcome variables into binary values suitable for predictive modeling.
 Exported the cleaned datasets into separate CSV files for downstream analytics and machine learning workflows.

 Technologies Used

* Python
* Pandas
* NumPy

Outcome

The project produces clean, structured, and analysis-ready datasets that can be used for customer behavior analysis, marketing campaign evaluation, and predictive modeling.
