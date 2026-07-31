# 💳 Credit EDA — Loan Default Risk Analysis

Exploratory Data Analysis on **307K+ consumer loan applications** to identify the driving factors behind loan default — helping a consumer finance company approve the right applicants, minimise financial loss, and price risk more intelligently.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Computation-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

---

## 📌 Problem Statement

Loan providers struggle to lend to applicants with insufficient or non-existent credit history — and some consumers exploit this by defaulting. Every loan application forces the company to balance two risks:

| Risk | Consequence |
|---|---|
| ❌ **Rejecting a good applicant** | Loss of business — the applicant would have repaid |
| ❌ **Approving a risky applicant** | Financial loss — the applicant defaults |

This project uses EDA to surface the patterns that indicate whether a client is likely to have difficulty repaying instalments. These insights can drive smarter decisions: deny the loan, reduce the loan amount, or lend to riskier applicants at a higher interest rate.

---

## 📊 Dataset

Three files are used *(large CSVs not included in this repo due to GitHub's 100 MB limit)*:

| File | Description |
|---|---|
| `application_data.csv` | ~307K current loan applications with client, financial & demographic attributes, including the `TARGET` variable (1 = payment difficulties, 0 = all other cases) |
| `previous_application.csv` | Clients' previous loan applications with `NAME_CONTRACT_STATUS` (Approved / Cancelled / Refused / Unused offer) |
| `columns_description.csv` | Data dictionary describing all columns *(included in repo)* |

📥 **Download:** [Kaggle — Credit EDA Case Study dataset](https://www.kaggle.com/datasets/kailaswadje/dataset)

---

## 🔬 Methodology

### 1️⃣ Data Cleaning
- Dropped columns with **>50% missing values**
- Imputed categorical columns with the **mode**
- Imputed numerical columns with **mean or median**, depending on the presence of outliers
- Handled anomalies and standardised value formats

### 2️⃣ Analysis
- **Univariate analysis** — categorical & numerical columns vs `TARGET`
- **Bivariate analysis** — categorical & numerical columns vs `TARGET`
- **Merged analysis** — univariate & bivariate patterns against `NAME_CONTRACT_STATUS` after joining with previous application data
- **Binning** of continuous variables (`AMT_INCOME_TOTAL`, `AMT_CREDIT`) for clearer segment comparison

---

## 💡 Key Insights

### 👥 Applicant Profile
- Cash loans dominate over revolving loans; female applicants take more loans overall
- Married applicants, those with secondary/special education, and house/apartment owners apply in the highest numbers
- Working-income applicants receive the most approvals; repeat clients are approved most often

### ⚠️ Default Risk Indicators
- Applicants with **lower total income** are more likely to default
- Applicants with **higher credit amounts** and **longer employment histories** are less likely to default
- **Older applicants** show consistently lower default rates
- Applications started on **Sundays** show lower default likelihood

### 🏦 Operational Findings
- Peak application hours are **9 AM – 2 PM** across both current and previous data
- The bank previously offered consumer, cash and revolving loans; currently only cash and revolving
- Time spent on **"Unused offer"** applications is disproportionately high — a clear process-efficiency opportunity

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python 3** | Core language |
| **Pandas / NumPy** | Data cleaning & manipulation |
| **Matplotlib / Seaborn** | Visualisation & statistical plots |
| **Jupyter Notebook** | Interactive analysis environment |

---

## 📂 Repository Structure

```
Credit-EDA-Loan-Default-Risk-Analysis/
├── EDA Assignment.ipynb        # Main analysis notebook
├── EDA Assignment.pdf          # Presentation of findings
├── columns_description.csv     # Data dictionary
└── README.md                   # Project documentation
```

---

## 🚀 How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/Kailaswadje/Credit-EDA-Loan-Default-Risk-Analysis.git
   cd Credit-EDA-Loan-Default-Risk-Analysis
   ```

2. **Install dependencies**

   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

3. **Download the data** — grab `application_data.csv` and `previous_application.csv` from the Kaggle link above and place them in the project root.

4. **Launch the notebook**

   ```bash
   jupyter notebook "EDA Assignment.ipynb"
   ```

   *(Update the file paths in the first cells if your data lives elsewhere.)*

---

## 👤 Author

**Kailas Wadje**
MSc Data Science & AI, University of Liverpool

- GitHub: [@Kailaswadje](https://github.com/Kailaswadje)
- LinkedIn: [linkedin.com/in/kwadaje](https://www.linkedin.com/in/kwadaje/)

---

## 🙏 Acknowledgements

Case study completed as part of the **upGrad & IIIT Bangalore Advanced Certificate Programme**.

---

⭐ If you found this analysis useful, consider giving the repo a star!
