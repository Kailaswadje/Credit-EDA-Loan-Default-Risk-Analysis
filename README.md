# Credit EDA — Loan Default Risk Analysis

Exploratory Data Analysis on consumer loan application data to identify the driving factors behind loan default, enabling a consumer finance company to make better-informed loan approval decisions.

## Problem Statement

Loan providers find it difficult to lend to applicants with insufficient or non-existent credit history, and some consumers exploit this by defaulting. When a loan application is received, the company must weigh two risks:

1. **Loss of business** — rejecting an applicant who would have repaid the loan.
2. **Financial loss** — approving an applicant who subsequently defaults.

This project uses EDA to identify patterns that indicate whether a client is likely to have difficulty repaying instalments, which can inform decisions such as denying a loan, reducing the loan amount, or lending to riskier applicants at a higher interest rate.

## Dataset

Three files are used (not included in this repository due to GitHub's 100 MB file size limit):

| File | Description |
|---|---|
| `application_data.csv` | Current loan applications (~307K records) with client, financial and demographic attributes, including the `TARGET` variable (1 = payment difficulties, 0 = all other cases) |
| `previous_application.csv` | Clients' previous loan applications with `NAME_CONTRACT_STATUS` (Approved / Cancelled / Refused / Unused offer) |
| `columns_description.csv` | Data dictionary describing all columns |

**Download:** [Kaggle — Credit EDA Case Study data](https://www.kaggle.com/) *(https://www.kaggle.com/datasets/kailaswadje/dataset)*

## Methodology

1. **Data cleaning**
   - Dropped columns with more than 50% missing values.
   - Imputed categorical columns with the mode.
   - Imputed numerical columns with mean or median depending on the presence of outliers.
2. **Analysis**
   - Univariate analysis of categorical and numerical columns against `TARGET`.
   - Bivariate analysis of categorical and numerical columns against `TARGET`.
   - Univariate and bivariate analysis against `NAME_CONTRACT_STATUS` after merging with previous application data.
   - Binning of continuous variables (`AMT_INCOME_TOTAL`, `AMT_CREDIT`) for clearer segment comparison.

## Key Insights

**Applicant profile**
- Cash loans dominate over revolving loans; female applicants take more loans overall.
- Married applicants, those with secondary/special education, and those owning a house/apartment apply in the highest numbers.
- Working-income applicants receive the highest number of approvals; repeat clients are approved most often.

**Default risk indicators**
- Applicants with lower total income are more likely to default.
- Applicants with higher credit amounts and longer employment histories are less likely to default.
- Older applicants (higher `DAYS_BIRTH`) show lower default rates.
- Applications started on Sundays show a lower default likelihood.

**Operational findings**
- Peak application hours are 9 AM – 2 PM across both current and previous data.
- The bank previously offered consumer, cash and revolving loans; currently only cash and revolving loans.
- Time spent on "Unused offer" applications is disproportionately high — a process-efficiency opportunity for the bank.

## Tech Stack

- **Python 3**
- **NumPy** and **Pandas** — data manipulation and cleaning
- **Matplotlib** and **Seaborn** — visualisation
- **Jupyter Notebook**

## Repository Structure

```
├── EDA_Assignment.ipynb        # Main analysis notebook
├── EDA_Assignment.pdf          # Presentation of findings
├── columns_description.csv     # Data dictionary
├── README.md
└── .gitignore                  # Excludes large CSV data files
```

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/credit-eda-loan-default-analysis.git
   cd credit-eda-loan-default-analysis
   ```
2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```
3. Download `application_data.csv` and `previous_application.csv` from the dataset link above and place them in the project root.
4. Update the file paths in the first cells of the notebook, then launch:
   ```bash
   jupyter notebook EDA_Assignment.ipynb
   ```

## Author

**Kailas Wadje**
MSc Data Science & AI, University of Liverpool
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

## Acknowledgements

Case study completed as part of the upGrad & IIIT Bangalore programme.
