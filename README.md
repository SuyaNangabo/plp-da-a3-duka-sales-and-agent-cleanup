# plp-da-a3-duka-sales-and-agent-cleanup

Two client engagements for a Nairobi analytics consultancy, completed with Python (pandas and NumPy) and Google Sheets.

1. **Duka Electronics:** a half-year sales review for the Head of Sales, focused on answers rather than tables.
2. **Mobile money agent network:** an audit and clean-up of an unreliable transaction extract, followed by county and weekly summaries for the regional manager.

---

## Repository Structure

```
plp-da-a3-duka-sales-and-agent-cleanup/
├── README.md
├── requirements.txt
├── generate_data.py
├── duka_sales_exploration.ipynb
├── agent_cleanup.ipynb
├── cleaning_pipeline.py
├── excel/
│   ├── duka_branch_summary.xlsx
│   └── notes.md
└── outputs/
    ├── premium_online_coast_capital.csv
    └── agent_transactions_clean.csv
```

| File | Purpose |
|---|---|
| `generate_data.py` | Both dataset generators from this week, unchanged (Duka seed 2026, agent network seed 44) |
| `duka_sales_exploration.ipynb` | Engagement 1: Executive Summary, inspection, derived columns, Tasks 3 to 7 and the spreadsheet check |
| `excel/duka_branch_summary.xlsx` | SUMIFS branch revenue table, XLOOKUP region column and PivotTable of revenue by branch and channel |
| `outputs/premium_online_coast_capital.csv` | The 83 Premium online orders from Nairobi and Mombasa |
| `agent_cleanup.ipynb` | Engagement 2: audit table, cleaning, post-merge validation, summary tables and Data Quality Report |
| `cleaning_pipeline.py` | `clean_agent_data(txns, agents)`, which returns the clean DataFrame and a cleaning log |
| `outputs/agent_transactions_clean.csv` | 600 cleaned agent transactions with flag columns and agent county |
| `requirements.txt` | Python libraries used |

The raw generated CSVs (`duka_sales.csv`, `agents.csv` and `agent_transactions.csv`) are not committed. They can be recreated at any time with `generate_data.py`.

---

## How to Regenerate the Data

The data is synthetic and generated with fixed random seeds, so every run produces exactly the same files.

```
pip install -r requirements.txt
python generate_data.py
```

| File created | Rows | Description |
|---|---|---|
| `duka_sales.csv` | 1,000 | Duka Electronics orders, 1 January to 29 June 2026 |
| `agents.csv` | 20 | Agent register with agent ID, county and onboarding date |
| `agent_transactions.csv` | 612 | Agent transactions with deliberately injected data problems |

## How to Run the Notebooks

**On your computer (Jupyter)**

```
git clone https://github.com/SuyaNangabo/plp-da-a3-duka-sales-and-agent-cleanup.git
cd plp-da-a3-duka-sales-and-agent-cleanup
pip install -r requirements.txt
pip install notebook
jupyter notebook
```

Open each notebook and choose **Kernel > Restart & Run All**.

**In Google Colab**

1. Go to colab.research.google.com, choose **File > Open notebook > GitHub** and paste this repository's link.
2. Open `duka_sales_exploration.ipynb`. For the spreadsheet check, create a folder called `excel` in the Colab file panel and upload `duka_branch_summary.xlsx` into it.
3. Choose **Runtime > Restart session and run all**.
4. Repeat steps 1 and 3 for `agent_cleanup.ipynb`.

Each notebook runs `generate_data.py` to create the raw data. In Colab, where the folder starts empty, the notebook first downloads `generate_data.py` (and `cleaning_pipeline.py` for the agent notebook) from this repository. `agent_cleanup.ipynb` imports `clean_agent_data()` from `cleaning_pipeline.py`. Both notebooks save their results to the `outputs/` folder.

---

## Engagement 1: Duka Electronics

### Brief

Duka Electronics' leadership team is preparing its half-year review for January to June 2026. The Head of Sales asked for answers to a set of questions ahead of the meeting.

### Executive Summary

- Total revenue for January to June 2026 was KES 71.8M from 1,000 orders, and Nairobi contributed KES 26.1M, which is 36.4% of the total and almost double Mombasa in second place (KES 14.0M).
- Laptops generated KES 41.5M, more than double the next product (Tablets at KES 19.3M), even though Tablets sold more units (691 against 639).
- Weekend orders are worth the same as weekday orders on average (KES 71,972 against KES 71,724), so there is no case for weekend-only promotions based on basket size.
- April was the strongest month at KES 13.5M, 24.0% above June, the weakest month at KES 10.9M.
- Premium online orders from Nairobi and Mombasa came to 83 orders worth KES 10.2M, which makes them a clear target group for online marketing.

### Method

1. **First-five-minutes inspection:** loaded with `parse_dates=["order_date"]`, then checked shape, column types, missing values, date range and the main categories.
2. **Derived columns:** `revenue` (quantity × unit price), `month`, `weekday`, `is_weekend`, and `price_band` (Premium at KES 28,000 or more, otherwise Value).
3. **Analysis:** `groupby` with named aggregation, `rank`, `nlargest`, boolean filters and `isin`.
4. **Export:** Premium online orders from Nairobi and Mombasa saved with `index=False`.
5. **Spreadsheet check:** SUMIFS totals read back from the Excel file and compared with pandas.

### Inspection Findings

| Check | Result |
|---|---|
| Shape | 1,000 rows and 7 columns |
| Missing values | None |
| Date range | 1 January 2026 to 29 June 2026 |
| Orders by branch | Nairobi 376, Mombasa 186, Nakuru 162, Kisumu 159, Eldoret 117 |
| Orders by channel | In-store 57.9%, Online 32.0%, Phone order 10.1% |

### Task 3: Branch Rankings

| Branch | Total revenue (KES) | Orders | Average order (KES) | Revenue rank | Orders rank |
|---|---|---|---|---|---|
| Nairobi | 26,106,100 | 376 | 69,431 | 1 | 1 |
| Mombasa | 14,003,700 | 186 | 75,289 | 2 | 2 |
| Nakuru | 11,970,400 | 162 | 73,891 | 3 | 3 |
| Kisumu | 10,868,100 | 159 | 68,353 | 4 | 4 |
| Eldoret | 8,844,200 | 117 | 75,591 | 5 | 5 |

The two rankings are the same. Average order values are similar across branches (KES 68,353 to KES 75,591), so order volume decides revenue. Eldoret has the highest average order but the fewest orders, so it still ranks last.

### Task 4: Top Products

| Rank | By revenue (KES) | By units sold |
|---|---|---|
| 1 | Laptop, 41,535,000 | Tablet, 691 |
| 2 | Tablet, 19,348,000 | Laptop, 639 |
| 3 | Phone, 8,880,000 | Phone, 592 |

Tablets sell more units, but a laptop costs KES 65,000 against KES 28,000 for a tablet. That price gap puts Laptops first on revenue.

### Task 5: Weekend vs Weekday

| Period | Orders | Total revenue (KES) | Average order (KES) |
|---|---|---|---|
| Weekday | 723 | 51,856,200 | 71,724 |
| Weekend | 277 | 19,936,300 | 71,972 |

Weekends account for 27.7% of orders, close to the 28.6% expected from 2 days out of 7. The average order value is almost identical.

### Task 6: Best and Worst Month

| Month | Revenue (KES) |
|---|---|
| January | 11,786,600 |
| February | 11,772,000 |
| March | 12,396,800 |
| April | 13,518,300 |
| May | 11,415,400 |
| June | 10,903,400 |

April was the best month and June the worst. April revenue is 24.0% higher than June's. The data ends on 29 June, so June is one day short.

### Task 7: Premium Online Orders from Nairobi and Mombasa

83 orders with a total revenue of KES 10,218,000, exported to `outputs/premium_online_coast_capital.csv`.

### Spreadsheet Task

| Sheet | Contents |
|---|---|
| Sales | The 1,000 orders with a `revenue` column (`=E2*G2`) and a `region` column (`=XLOOKUP(C2, Branches!A:A, Branches!B:B, "Unknown")`) |
| Branches | Each branch and its region: Central, Coast, Western, Rift Valley, North Rift |
| Summary | Branch revenue with `=SUMIFS(Sales!H:H, Sales!C:C, A2)` |
| Pivot Table 1 | Revenue by branch (rows) and channel (columns) |

The notebook reads the Summary sheet and confirms that all five branch totals match pandas exactly.

---

## Engagement 2: Mobile Money Agent Network

### Brief

A mobile money provider operates agents across five counties. The regional manager wants to know which agents and counties handle the most deposits and withdrawals, but the legacy extract is unreliable, so it was audited and cleaned first.

### Data Quality Audit (raw file)

| Issue | Dimension | Column | Rows affected |
|---|---|---|---|
| Duplicate transaction IDs | Uniqueness | txn_id | 12 |
| Inconsistent transaction type spelling or case | Consistency | txn_type | 384 |
| Blank amount | Completeness | amount | 15 |
| Amount typed as N/A | Validity | amount | 7 |
| Repeated KES 250,000 amount | Accuracy | amount | 5 |
| Date uses / instead of - | Validity | txn_date | 5 |
| Agent ID not in agent register | Validity | agent_id | 8 |

### Before and After Row Counts

| Stage | Rows |
|---|---|
| Raw transactions | 612 |
| After removing duplicate transaction IDs | 600 |
| After merging with the agent register | 600 |

The merge did not change the row count, so no transactions were lost or duplicated.

### Cleaning Pipeline

`cleaning_pipeline.py` contains `clean_agent_data(txns, agents)`, which returns `(clean_df, log)` and applies every rule in code with no hard-coded row numbers.

| Rule | Result |
|---|---|
| Drop duplicates by `txn_id`, keeping the first copy | 12 removed |
| Strip spaces and title-case `txn_type` | 376 rows fixed; only Deposit and Withdrawal remain |
| Convert amount with `pd.to_numeric(errors="coerce")` | "N/A" and blanks become missing |
| IQR method, upper fence Q3 + 1.5 × IQR | 40 amounts above KES 6,084 flagged in `is_outlier` |
| Amounts of exactly KES 250,000 | 5 flagged in `suspected_entry_error` |
| Flag in `amount_imputed`, then fill with the median | 20 amounts filled with KES 1,770 |
| Replace "/" with "-" and convert with `pd.to_datetime` | 5 dates fixed; all dates now ISO (YYYY-MM-DD) |
| Left join to the agent register | 7 transactions from AG099 kept with county Unknown |

### Key Decisions

- **Duplicates by transaction ID:** one duplicate, TX00405, had a different agent ID in its second copy (AG014 against AG099). Checking whole rows would have missed it.
- **Missing amounts:** imputed with the median rather than the mean because the amounts are skewed, and every imputed row is flagged so it can be excluded from any analysis. The imputed values add KES 35,400, about 2.5% of the clean total.
- **KES 250,000 values:** five identical round amounts, about 140 times the median and almost 9 times the next largest, spread across five agents and five counties. They are treated as suspected entry errors and left out of the summaries. Included, they would add KES 1.25M to a clean total of KES 1.44M. The recommendation is to check them against the agents' float records before correcting or removing them.
- **Other outliers:** the remaining 35 IQR outliers range from KES 6,084 to KES 28,847. They are consistent with genuine large transactions and are kept.
- **Unknown agents:** a left join keeps the 7 AG099 transactions (KES 27,156) visible as county Unknown. An inner join would have dropped them without warning. IT should confirm whether AG099 is a test account or a real agent missing from the register.

### County Summary (excluding the five suspected entry errors)

| County | Total value (KES) | Transactions | Average value (KES) | Share of value |
|---|---|---|---|---|
| Nairobi | 455,574 | 179 | 2,545 | 31.7% |
| Mombasa | 267,552 | 132 | 2,027 | 18.6% |
| Nakuru | 263,465 | 98 | 2,688 | 18.3% |
| Kisumu | 262,769 | 110 | 2,389 | 18.3% |
| Kiambu | 161,781 | 69 | 2,345 | 11.2% |
| Unknown | 27,156 | 7 | 3,879 | 1.9% |
| **Total** | **1,438,297** | **595** | | **100%** |

Deposits make up KES 923,818 (64.2%) from 370 transactions, and withdrawals make up KES 514,479 (35.8%) from 225 transactions. The notebook splits each county by transaction type and also includes a pivot table of weekly transaction value by county.

### Clean Output

`outputs/agent_transactions_clean.csv` has 600 rows and these columns:

| Column | Description |
|---|---|
| txn_id | Unique transaction ID |
| agent_id | Agent who handled the transaction |
| txn_type | Deposit or Withdrawal |
| amount | Numeric amount in KES |
| txn_date | Date in ISO format (YYYY-MM-DD) |
| is_outlier | True if the amount is above the IQR upper fence |
| suspected_entry_error | True if the amount is exactly KES 250,000 |
| amount_imputed | True if the amount was missing and filled with the median |
| county | Agent county from the register, or Unknown |
| unknown_agent | True if the agent ID is not in the register |

### Data Quality Report

`agent_cleanup.ipynb` ends with a one-page Data Quality Report organised by the six dimensions (completeness, validity, accuracy, consistency, uniqueness and timeliness), followed by a privacy paragraph on the Kenya Data Protection Act 2019.

---

## Data Privacy

Both datasets are synthetic and contain no real personal data. The Data Quality Report explains which fields would count as personal data if customer phone numbers were added, and how they would be protected: data minimisation, salted hashing of phone numbers, masking for display, county-level reporting with small groups suppressed, and keeping raw files out of public repositories.

---

## Requirements

- Python 3.9 or later
- pandas
- numpy
- openpyxl (used by pandas to read the Excel file)

```
pip install -r requirements.txt
```

## Skills Demonstrated

- Loading data with correct date parsing and a structured first-look inspection
- Selecting, filtering and sorting with `[]`, `.loc`, `isin` and boolean masks
- Derived columns with vectorised arithmetic, `np.where` and the `.dt` accessor
- `groupby` with named aggregation, `rank`, `nlargest` and `pivot_table`
- Data quality assessment against the six dimensions
- Removing duplicates, standardising text, fixing types and dates, and median imputation with flag columns
- IQR outlier detection and investigation
- Left joins with `indicator=True` and post-merge row-count validation
- A reusable cleaning function in its own module that returns a cleaning log
- SUMIFS, XLOOKUP and PivotTables in Google Sheets, checked against pandas
- Personal data protection under the Kenya Data Protection Act 2019
