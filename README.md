# Vehicle Insurance Customer Response Analysis

## Project Overview
This project explores customer and vehicle attributes to understand which factors are associated with a customer's response to a vehicle insurance offer. The analysis uses Python-based exploratory data analysis (EDA), data cleaning, descriptive statistics, and visualizations.

The goal is to identify customer segments and patterns that may help an insurance business better understand customer interest and support data-informed marketing decisions.

## Business Questions
The notebook investigates the following questions:

1. What is the overall distribution of customer responses (interested vs. not interested)?
2. What does the customer age distribution look like?
3. How does positive response rate vary across age groups?
4. What is the distribution of annual premiums, and how do median premiums differ by response?
5. Does positive response rate vary by gender?
6. How are vehicle age and vehicle damage associated with customer response?
7. How does previous insurance status relate to response?
8. Does driving-licence status show differences in response?
9. Which regions have the highest positive response rates?
10. Which policy sales channels have the largest customer volumes?
11. Which numeric variables have the strongest correlations with the response variable?
12. Does customer vintage (time associated with the insurer) show a relationship with response?

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Repository Structure
```text
vehicle-insurance-analysis/
├── Vehicle_Insurance_Analysis.ipynb
├── Vehicle_Insurance.csv          # Add the source dataset here
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Dataset
The notebook expects a CSV file named **`Vehicle_Insurance.csv`** in the repository's root directory.

The dataset is not included in this repository package because it was not provided with the notebook. Add the dataset locally before running the notebook. If the dataset is private, licensed, or subject to sharing restrictions, do not upload it publicly; instead, add instructions for obtaining it.

The notebook uses these fields: `id`, `Gender`, `Age`, `Driving_License`, `Region_Code`, `Previously_Insured`, `Vehicle_Age`, `Vehicle_Damage`, `Annual_Premium`, `Policy_Sales_Channel`, `Vintage`, and `Response`.

## How to Run
1. Clone or download this repository.
2. (Optional but recommended) Create and activate a virtual environment.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Place `Vehicle_Insurance.csv` in the repository root.
5. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
6. Open `Vehicle_Insurance_Analysis.ipynb` and run the cells from top to bottom.

## Analysis Workflow
1. Import libraries and load the dataset.
2. Inspect dimensions, data types, descriptive statistics, missing values, duplicates, and unique values.
3. Remove exact duplicate rows from an analysis copy and convert selected fields to categorical data types.
4. Flag numeric outliers using the IQR rule without automatically deleting them.
5. Explore response distribution and response rates across customer and vehicle segments.
6. Summarize regional and policy sales channel patterns.
7. Review numeric correlations and customer vintage patterns.

## Important Notes
- `Response` is the target field: `1` represents a positive response and `0` represents a negative response, as labelled in the notebook.
- IQR outliers are flagged for review rather than removed automatically.
- The analysis is exploratory and describes associations; it does not establish causation or build a predictive model.
- Findings and business recommendations should be added after running the notebook against the actual dataset.

## Author
**Akhil Khan**
