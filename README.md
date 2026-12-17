# Banking Portfolio Risk Analytics

**Exposure, concentration and data-quality analytics on a 3,000-client retail and commercial banking extract, delivered as a Python EDA, a MySQL-backed Power BI model and a stakeholder pack.**

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

---

## At a Glance

| | |
|---|---|
| **Objective** | Give risk officers and relationship managers a single view of lending exposure, funding (deposits) and client mix, and surface where exposure is concentrated |
| **Data** | 3,000 client records, 25 attributes, plus 3 lookup dimensions (gender, banking relationship, investment advisor) |
| **Stack** | Python (pandas, seaborn, SciPy), MySQL, Power BI (star schema, DAX) |
| **Deliverables** | Two EDA notebooks, a four-page Power BI report plus Q&A page (screenshots below), a 13-page technical document, an 11-slide stakeholder deck |
| **Scope boundary** | Exposure and portfolio-structure analytics. **Not** a default or loss model: the extract has no default, delinquency or charge-off field |
| **Data provenance** | Training-style extract with synthetic characteristics (see [Data Provenance](#data-provenance-and-scope)). Findings describe this dataset only |

**Contents:**
[Business Context](#business-context) ·
[Data Provenance](#data-provenance-and-scope) ·
[Repository Contents](#repository-contents) ·
[Architecture](#architecture-and-data-lineage) ·
[Data Model](#data-model) ·
[Data Quality](#data-quality-assessment) ·
[Methodology](#methodology) ·
[Metric Dictionary](#metric-dictionary-as-implemented-in-power-bi) ·
[Findings](#key-findings) ·
[Dashboard](#dashboard) ·
[Governance](#governance-and-responsible-use) ·
[Limitations](#assumptions-and-limitations) ·
[Reproduce](#reproducing-the-analysis) ·
[Roadmap](#roadmap)

---

## Business Context

A lending portfolio is only as safe as the bank's understanding of **who it has lent to, how much, and how concentrated that exposure is**. This project frames the analysis around the questions a credit-risk or portfolio-management audience asks first:

1. How large is the loan book, and how is it split across loan types (personal, business, card)?
2. Which client segments (banking relationship, income band, advisor, nationality) carry the exposure?
3. How leveraged are clients relative to income, and how concentrated is the book in a small number of names?
4. How is funding (deposits) structured, and are the balance fields internally consistent?
5. Is the supplied `Risk Weighting` field a usable credit-quality signal?

The original brief illustrated lending tiers by income (high-income clients eligible for larger facilities, low-income for smaller ones). That framing motivates the income-band segmentation used throughout.

**Intended audience:** credit-risk and portfolio analysts, relationship managers, and reviewers assessing analytical method.

---

## Data Provenance and Scope

- **Source:** an Excel workbook (`Banking.xlsx`, four sheets) converted to CSV. It is a training-style dataset, not production bank data.
- **Synthetic indicators:** generic names and job titles, and **age is uncorrelated with every financial variable** (maximum absolute correlation 0.03). That is atypical of real retail portfolios, so the data should be treated as synthetic.
- **Currency and snapshot date are not specified in the source.** Amounts are treated as unit-less currency values (the dashboard displays `$`). Income-band thresholds are numeric cut-offs (100,000 and 300,000).
- **No target variable.** Without a default flag, probability-of-default or loss modelling is out of scope. Risk is examined through leverage, concentration, segmentation and data integrity. Extending this to modelled credit risk requires a labelled dataset (see [Roadmap](#roadmap)).

---

## Repository Contents

| File | Purpose | Notes |
|---|---|---|
| `Banking.xlsx` | Source workbook | Sheets: `Clients - Banking`, `Gender`, `Banking Relationship`, `Investment Advisor` |
| `Banking.csv` | **Canonical** flat extract of `Clients - Banking` | 3,000 rows × 25 columns, UTF-8 with BOM (read with `encoding="utf-8-sig"`) |
| `banking-clients.csv` | Copy of `Banking.csv` | Byte-identical; use `Banking.csv` |
| `gender.csv` | `GenderId` → `Gender` lookup | `1 = Male`, `2 = Female` |
| `clients.csv` | Duplicate of `gender.csv` | Same content despite the name |
| `banking-realtionships.csv` | `BRId` → relationship type | 4 rows (file name retains original spelling) |
| `investment-advisiors.csv` | `IAId` → advisor | 22 rows (file name retains original spelling) |
| `BankEDA (Version 1).ipynb` | Categorical EDA | Income banding, univariate and bivariate distributions, numeric histograms, correlation heatmap |
| `BankEDA (Version 2).ipynb` | Typed and numeric EDA | Date parsing, null audit, correlation matrix, pairwise relationship plots |
| `Banking_Analysis_Report_Dashboard_Documentation.pdf` | Technical documentation (13 pp.) | Data model, calculated columns, DAX reference, KPI catalogue |
| `Banking.pptx` | Stakeholder deck (11 slides) | Figures shown are a filtered dashboard view and do not reconcile to the full extract (for example 188 clients) |
| `LICENSE` | MIT | |

The Power BI file (`.pbix`) is not distributed in this repository. The model is documented in the technical PDF and the screenshots below.

---

## Architecture and Data Lineage

```mermaid
flowchart LR
    A["Banking.xlsx<br/>4 sheets"] --> B["CSV extracts<br/>Banking.csv + 3 lookups"]
    B --> C[("MySQL<br/>banking_case.customer")]
    B --> D["Jupyter EDA<br/>Version 1 / Version 2"]
    C --> E["Power BI<br/>semantic model + DAX"]
    E --> F["Report pages<br/>Home · Loan · Deposit · Summary · Q&A"]
    E --> G["Technical PDF + stakeholder deck"]
```

- The committed notebooks read the CSV directly. The MySQL path serves the Power BI model, as designed.
- Data was loaded into MySQL with the Workbench import wizard. DDL and load scripts are **not versioned** here (see [Roadmap](#roadmap)).
- Version 1 contains a Google Colab path (`/content/Banking.csv`). Version 2 reads `Banking.csv` relative to the notebook.

---

## Data Model

Star schema, with one fact table and three source dimensions. The technical PDF additionally describes a `Period` date dimension, which is not in the Excel source and is defined in the Power BI model.

| Table | Grain | Key | Rows |
|---|---|---|---|
| `Clients - Banking` (fact) | One row per client record | `Client ID` (**not unique**, see [Data Quality](#data-quality-assessment)) | 3,000 |
| `Gender` | One row per gender code | `GenderId` | 2 |
| `Banking Relationship` | One row per relationship type | `BRId` | 4 (Retail, Institutional, Private Bank, Commercial) |
| `Investment Advisor` | One row per advisor | `IAId` | 22 |
| `Period` | Date dimension (Power BI) | Date | n/a |

### Column dictionary (fact table, 25 columns)

| Group | Columns |
|---|---|
| Identity and demographics | `Client ID`, `Name`, `Age`, `Location ID`, `Nationality`, `Occupation`, `GenderId` |
| Relationship | `Joined Bank` (`dd-mm-yyyy`), `Banking Contact`, `BRId`, `IAId`, `Fee Structure` (Low / Mid / High), `Loyalty Classification` (Jade / Silver / Gold / Platinum) |
| Assets and capacity | `Estimated Income`, `Superannuation Savings`, `Bank Deposits`, `Checking Accounts`, `Saving Accounts`, `Foreign Currency Account`, `Properties Owned` (count, 0–3) |
| Liabilities and exposure | `Bank Loans`, `Business Lending`, `Amount of Credit Cards` (**count**, 1–3), `Credit Card Balance` |
| Risk | `Risk Weighting` (ordinal 1–5; semantics not documented in the source) |

---

## Data Quality Assessment

A null check alone is not a data audit. The checks below were run on the full extract.

| Check | Result | Impact | Current handling |
|---|---|---|---|
| Missing values | 0 in all 25 columns | None | n/a |
| Key uniqueness (`Client ID`) | 3,000 rows but **2,940 unique IDs** (60 duplicate-ID rows). Duplicated IDs map to *different* people (for example `IND15088`) | `DISTINCTCOUNT` of clients understates the client base by 2%. Joins on `Client ID` are unsafe | Rows retained and flagged; not silently dropped |
| Age plausibility | **39 clients are under 18**, all holding bank loans (mean ≈ 562K) | Implausible for lending; inflates exposure in a minor segment | Retained and flagged |
| Age at joining | If the snapshot is end-2022 (latest join date is Dec 2021), about 590 clients (≈ 20%) joined before turning 18 | Suggests tenure and age were generated independently | Flagged; snapshot date is undocumented |
| Zero balances | `Bank Loans` = 0 for 27 clients, `Business Lending` = 0 for 14, and `Bank Deposits`, `Checking Accounts` and `Saving Accounts` are all 0 for the same 34 clients | Valid but should be treated as "no product", not as missing | Retained |
| Distribution shape | Right-skewed financial fields (skew 0.7 to 2.2) | Means are pulled by large clients. Medians are used for typical-client statements | Both reported where relevant |
| Overlapping aggregates | `Bank Deposits` has correlation 0.94 with `Checking + Saving` | Summing all deposit fields likely **double-counts** | Documented; see [Metric Dictionary](#metric-dictionary-as-implemented-in-power-bi) |
| Currency and snapshot date | Not specified | Limits cross-period or cross-currency interpretation | Stated in [Provenance](#data-provenance-and-scope) |

---

## Methodology

**1. Ingestion and typing.** CSV loaded with pandas. `Joined Bank` parsed as `dd-mm-yyyy` (Version 2). Shape, dtypes and nulls audited before any analysis.

**2. Feature engineering.**
- `Income Band` from `Estimated Income`: **Low** below 100,000, **Mid** 100,000 to 300,000, **High** above 300,000. Version 1 uses left-closed bins and Version 2 uses `include_lowest=True`; both yield identical counts on this data (Low 1,027 / Mid 1,517 / High 456). Version 1 labels the middle band `Med`.
- Power BI calculated columns (per the technical PDF): `Engagement Days` (days since joining), `Engagement Timeframe` (tenure phase), `Processing Fees` (rate derived from `Fee Structure`).
- Trade-off: fixed thresholds keep bands stable across refreshes and easy to explain, whereas quantile bands would balance group sizes but shift with the data.

**3. Exploratory analysis.**
- Univariate: category frequencies, and histograms with KDE for nine numeric fields.
- Bivariate: categorical splits by nationality, and a Pearson correlation matrix with targeted pair plots (deposits vs savings, loans vs card balance, and so on).
- Hypothesis check: a chi-square test of independence for nationality vs card holding.

**4. Supplementary diagnostics** (loan-to-income, concentration, risk-weight profiling). These are reproducible with the script in [Reproducing the Analysis](#reproducing-the-analysis). They are **not yet implemented in the notebooks or dashboard**.

**5. Modelling and presentation.** MySQL as the system of record for the model, a dedicated DAX measures table, page-navigation bookmarks, and a technical document covering every measure.

---

## Metric Dictionary (as implemented in Power BI)

Definitions follow the technical PDF. The caveats column records known limitations of the current release.

| Metric | Definition | Caveat |
|---|---|---|
| Total Clients | `DISTINCTCOUNT('Clients - Banking'[Client ID])` | `Client ID` is not unique, so the count is 2,940 rather than 3,000 |
| Bank Loan | `SUM([Bank Loans])` | n/a |
| Business Lending | `SUM([Business Lending])` | Largest single exposure line (see Findings) |
| Credit Cards Balance | `SUM([Credit Card Balance])` | n/a |
| **Total Loan** | Bank Loan + Business Lending + Credit Cards Balance | Aggregate exposure measure, not a single product |
| Bank Deposit / Checking / Savings / Foreign Currency | `SUM` of the respective column | n/a |
| **Total Deposit** | Bank Deposit + Savings + Foreign Currency + Checking | **Probable double-count.** `Bank Deposits` overlaps `Checking + Saving` (r = 0.94). Validate field semantics with the data owner before reporting |
| Total CC Amount | `SUM([Amount of Credit Cards])` | Column is a **card count** (1–3), not a monetary amount. Label as "Cards Held" |
| **Total Fees** | `SUMX(Total Loan × Processing Fees)` | Fee rates come from an assumed mapping on `Fee Structure` (for example High = 5%), not from the data. Treat as **illustrative revenue** |
| Engagement Days | `DATEDIFF(Joined Bank, TODAY(), DAY)` | Depends on the refresh date because of `TODAY()` |

---

## Key Findings

All figures are computed on the full 3,000-row extract. Because the data is synthetic, they describe this dataset and should not be generalised.

### Portfolio composition

| Finding | Evidence | Implication |
|---|---|---|
| **Business Lending is the dominant exposure** | 2,600M vs 1,774M Bank Loans vs 9.5M card balances, so about 59% of total loan-type exposure | Risk review should prioritise commercial exposure over retail credit |
| **Private Bank is the anchor segment** | 45.1% of clients and 45.9% of Bank Loans (Retail 21.5%, Commercial 16.9%, Institutional 15.7%) | Exposure is proportional to client count, so the segment is large without being disproportionately leveraged |
| **Client base is balanced by gender** | 50.4% Female (1,512) / 49.6% Male (1,488) | Gender is not a differentiating dimension for descriptive reporting |
| **Card penetration is shallow** | 64.1% hold one card, 25.5% two, 10.4% three | Limited multi-card depth |
| **No nationality effect on card holding** | Mean cards per client 1.42 to 1.55 across nationalities, chi-square p = 0.32 | Raw counts differ because group sizes differ, not because behaviour does |

### Balance-sheet structure

| Finding | Evidence | Implication |
|---|---|---|
| Deposit fields are structurally linked | `Bank Deposits` vs `Checking` r = 0.84, vs `Savings` r = 0.75. `Checking` vs `Savings` is only r = 0.46, and Foreign Currency is weak to moderate (0.31 to 0.41) | `Bank Deposits` behaves as an aggregate of other fields, so do not add them together |
| Balances are heavily right-skewed | Skew 1.7 to 2.2 for deposit fields. Median Bank Loans 480K vs mean 591K | A minority of clients drive totals |
| Card balance has only a moderate link to income and loans | r = 0.30 and r = 0.37 | Card utilisation is not simply a function of income |
| Age carries no signal | Maximum absolute correlation with any financial field is 0.03 | Consistent with synthetic generation, and a caution against lifecycle conclusions |

### Exposure diagnostics

| Finding | Evidence | Implication |
|---|---|---|
| **Leverage is high for a third of clients** | Median loan-to-income (Bank Loans ÷ Estimated Income) is **3.34×**. **32.8%** of clients exceed 5× | A natural screening threshold for review queues |
| **Moderate name concentration** | Top 10% of clients hold **27.0%** of Bank Loans | Concentration risk is present but not extreme |
| **`Risk Weighting` is not a credit-quality signal** | Correlation with income is **+0.66**, and with loan-to-income **−0.13**. Median income rises from 74,862 (weight 1) to 311,788 (weight 5). Weights 4–5 hold 24.2% of Bank Loans | The field tracks client size and wealth, not leverage. It should not be read as probability of default without confirmation from the data owner |

---

## Dashboard

Power BI report built on the star schema above. Measures live in a dedicated measures table, navigation uses page-action bookmarks, and the background is a custom design.

| Page | Purpose | Contents |
|---|---|---|
| **Home** | Portfolio snapshot | KPI cards (Total Clients, Total Loans, Total Deposits, Total Fees), gender and date slicers, navigation |
| **Loan Analysis** | Exposure view | Bank Loans, Business Lending and card totals; loans by `BRId`; loans by income band; slicers for gender, relationship and advisor |
| **Deposit Analysis** | Funding view | Total Deposits, Bank Deposits, Savings, Checking; same slicers and chart logic as Loan Analysis |
| **Summary** | One-page comparison | All headline KPIs together |
| **Ask a Question** | Self-service | Power BI Q&A visual for ad hoc exploration |

<details open>
<summary>Home</summary>

<img width="100%" src="https://github.com/user-attachments/assets/79e38ee8-5bf7-40d9-9412-d04778220d60" />

</details>

<details>
<summary>Loan Analysis</summary>

<img width="100%" src="https://github.com/user-attachments/assets/84c4af0f-41a1-4711-80e2-1fbf83900797" />

</details>

<details>
<summary>Deposit Analysis</summary>

<img width="100%" src="https://github.com/user-attachments/assets/3b305c4b-e573-45f7-b433-e33fb3ac8e63" />

</details>

<details>
<summary>Summary</summary>

<img width="100%" src="https://github.com/user-attachments/assets/28c98f24-5415-4b52-9b2b-5efc8308d6b1" />

</details>

Read the dashboard together with the [Metric Dictionary](#metric-dictionary-as-implemented-in-power-bi). `Total Deposit`, `Total CC Amount` and `Total Fees` carry the caveats listed there.

---

## Governance and Responsible Use

- **Protected attributes.** `Gender` and `Nationality` are used as *descriptive* slicers only. They must not be used as eligibility or pricing criteria in any lending decision, which would conflict with fair-lending and anti-discrimination principles.
- **Personal data.** `Name` and `Banking Contact` are present in the extract. They are synthetic here, but any adaptation to real data should drop or pseudonymise direct identifiers before analysis or sharing.
- **Credentials.** No credentials are stored in this repository. Database access should use environment variables or a secrets manager, never hard-coded values (see the example below).
- **Model-risk posture.** `Risk Weighting` is treated as an undocumented input. It is profiled but not relied upon.
- **Interpretation.** Correlations are descriptive. No causal claims are made.

---

## Assumptions and Limitations

1. The dataset appears synthetic. Results are illustrative and not transferable to a real portfolio.
2. There is no default, delinquency or loss label, so credit-loss estimation is not possible.
3. Currency, reporting date and the meaning of `Risk Weighting` are undocumented in the source.
4. `Client ID` is not a valid primary key, and duplicates, minors with loans and overlapping deposit fields are flagged in the current release rather than corrected.
5. `Total Fees` depends on assumed rates, and `Total Deposit` may double-count.
6. Pearson correlation is used on skewed variables. Rank-based measures (Spearman) would be more robust, and reported magnitudes should be read as approximate.
7. The stakeholder deck shows a filtered view that does not reconcile to the full extract.
8. This is a static extract. There is no refresh schedule, no history and no trend analysis.

---

## Reproducing the Analysis

### Environment

```bash
git clone https://github.com/vrushabh-09/Banking-Risk-Analytics-End-To-End-Data-Analysis-Project.git
cd Banking-Risk-Analytics-End-To-End-Data-Analysis-Project

python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install pandas numpy matplotlib seaborn scipy jupyter
# optional, only for the MySQL example below
pip install mysql-connector-python

jupyter notebook
```

Open `BankEDA (Version 2).ipynb` (reads `Banking.csv` locally). `BankEDA (Version 1).ipynb` was authored in Google Colab, so change its read path from `/content/Banking.csv` to `Banking.csv`.

### Verify the figures quoted in this README

Run from the repository root:

```python
import pandas as pd
from scipy.stats import chi2_contingency

df = pd.read_csv("Banking.csv", encoding="utf-8-sig")

# 1) Data-quality checks
print(f"rows={len(df):,} | unique Client IDs={df['Client ID'].nunique():,} | duplicate-ID rows={len(df) - df['Client ID'].nunique()}")
print(f"clients under 18={(df['Age'] < 18).sum()} | zero Bank Loans={(df['Bank Loans'] == 0).sum()} | zero Bank Deposits={(df['Bank Deposits'] == 0).sum()}")

# 2) Exposure diagnostics (Bank Loans only; excludes Business Lending and card balances)
df["LTI"] = df["Bank Loans"] / df["Estimated Income"]
top10 = df["Bank Loans"].nlargest(int(len(df) * 0.10)).sum() / df["Bank Loans"].sum()
hi_rw = df.loc[df["Risk Weighting"] >= 4, "Bank Loans"].sum() / df["Bank Loans"].sum()
print(f"median LTI={df['LTI'].median():.2f}x | share with LTI>5x={(df['LTI'] > 5).mean():.1%}")
print(f"top-10% clients hold {top10:.1%} of Bank Loans | Risk Weighting 4-5 hold {hi_rw:.1%}")

# 3) Is 'Risk Weighting' a credit-quality signal? (it tracks income, not leverage)
print(f"corr(Risk Weighting, Estimated Income)={df['Risk Weighting'].corr(df['Estimated Income']):.2f} | corr(Risk Weighting, LTI)={df['Risk Weighting'].corr(df['LTI']):.2f}")
print(df.groupby("Risk Weighting")["Estimated Income"].median().round(0).to_dict())

# 4) Claim check: do nationalities differ in card holding?
p = chi2_contingency(pd.crosstab(df["Nationality"], df["Amount of Credit Cards"]))[1]
print(f"chi-square p-value (Nationality x Credit Cards)={p:.2f}")
```

Expected output:

```text
rows=3,000 | unique Client IDs=2,940 | duplicate-ID rows=60
clients under 18=39 | zero Bank Loans=27 | zero Bank Deposits=34
median LTI=3.34x | share with LTI>5x=32.8%
top-10% clients hold 27.0% of Bank Loans | Risk Weighting 4-5 hold 24.2%
corr(Risk Weighting, Estimated Income)=0.66 | corr(Risk Weighting, LTI)=-0.13
{1: 74862.0, 2: 151522.0, 3: 256054.0, 4: 289627.0, 5: 311788.0}
chi-square p-value (Nationality x Credit Cards)=0.32
```

### MySQL connection pattern (illustrative)

The committed notebooks read the CSV directly. This is the intended pattern for the database-backed route, with credentials supplied through the environment:

```python
import os
import pandas as pd
import mysql.connector

conn = mysql.connector.connect(
    host=os.getenv("DB_HOST", "localhost"),
    user=os.environ["DB_USER"],
    password=os.environ["DB_PASSWORD"],
    database="banking_case",
)
df = pd.read_sql("SELECT * FROM customer", conn)
```

Google Colab cannot reach a local MySQL instance. Use Jupyter, VS Code or Spyder for this route.

---

## Roadmap

Planned work, ordered by impact. None of it is part of the current release.

| Priority | Item | Why it matters |
|---|---|---|
| High | Resolve data-integrity findings: surrogate key or deduplication rule, treatment of under-18 records, reconcile `Total Deposit` against field definitions | Removes the main sources of misstatement in the KPIs |
| High | Rename `Total CC Amount` to a card count, and label `Total Fees` as illustrative with its rate table documented | Metric definitions match what the data contains |
| High | Version MySQL DDL and load scripts (`/sql`) and port the exposure diagnostics to SQL (CTEs, window functions) | Makes the database layer auditable and the logic portable |
| Medium | Add a data-quality page and loan-to-income, concentration and risk-weight views to the dashboard | Moves the report from descriptive to risk-oriented |
| Medium | Stress test: income shock scenarios and the count of clients crossing a leverage threshold | Label-free way to quantify vulnerability |
| Medium | Spearman correlations, tidy notebook structure (single versioned notebook), pinned `requirements.txt`, automated data tests | Reproducibility and robustness |
| Strategic | Companion project on a **labelled** credit-default dataset: time-aware validation, class-imbalance handling, Gini / KS, calibration, explainability and a model card | Adds modelled credit risk, which this dataset cannot support |

---

## Author

**Vrushabh Patil**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/patilvrushabh/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vrushabh-09)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vrushabhpatil97711@gmail.com)

Released under the [MIT License](LICENSE).
