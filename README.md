# EDA and Feature Engineering: Online Retail II

**Name:** `<Your Name>` | **USN:** `<USN>` | **Section:** `<SECTION>`

## 1. Overview
Exploratory Data Analysis (EDA) and Feature Engineering on the **Online Retail II** dataset: all transactions of a UK-based
online giftware retailer between 01 Dec 2009 and 09 Dec 2011. Many customers are wholesalers.

## 2. Dataset
* **Source:** UCI Machine Learning Repository, CSV copy at
  <https://huggingface.co/datasets/attik/Online-Retail-II-UCI/blob/main/online_retail_II.csv>
* **File in this repo:** `data/online_retail_II.csv` (original, unmodified)
* **Columns:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer ID`, `Country`
* **Size:** `<rows>` rows x 8 columns (fill from notebook, Task 1)

## 3. Objectives
1. Understand the data and assess its quality (missing values, duplicates, invalid values, outliers).
2. Clean it with justified decisions.
3. Explore patterns with univariate, bivariate and multivariate analysis.
4. Engineer meaningful, validated, leakage-safe features.
5. Document findings, assumptions and limitations.

## 4. Methodology
| Step | What was done |
|---|---|
| Load and inspect | Shape, dtypes, memory usage, samples |
| Quality checks | Missing values, exact duplicates, dtype fixes, text/country standardisation, invalid price/quantity, IQR outliers |
| Cleaning | Dropped duplicates; moved cancellations (`C` invoices) to a separate returns table; removed price/quantity <= 0 and non-product codes; **kept** guest rows (flagged) and outliers (flagged) |
| EDA | Descriptive stats, histograms (log scale), bar charts, monthly/weekday/hour trends, scatter, box plots, heatmaps, 13 computed observations |
| Feature engineering | 20+ transaction-level features and 18 customer-level RFM-style features built with a cut-off date to avoid leakage |
| Validation | dtype, missing and range checks with assertions; redundancy (correlation) check; signal check against a repurchase target |

## 5. Engineered features
**Transaction level:** `InvoiceYear`, `InvoiceMonth`, `InvoiceWeekday`, `InvoiceHour`, `IsWeekend`, `DayPart`,
`IsHolidaySeason`, `Revenue`, `LogRevenue`, `PriceRatioToProductMedian`, `InvoiceRevenue`, `InvoiceQuantity`,
`InvoiceDistinctItems`, `BasketSizeBand`, `ItemShareOfInvoice`, `ProductPopularity`, `Region`, `ProductCategory`,
`PriceBand`, `IsBulkOrder`, `HasCustomerID`. The full logic and usefulness table is in notebook section 4.2.

**Customer level (`data/customer_features.csv`):** `Recency`, `Tenure`, `Frequency`, `Monetary`, `TotalItems`,
`DistinctProducts`, `DistinctCategories`, `HolidayShare`, `MainRegion`, `AvgOrderValue`, `AvgBasketItems`,
`OrdersPerMonth`, `ReturnRate`, `R/F/M_score`, `RFM_total`, `Segment`, and the target `BuysNext90d`.
All use data up to the cut-off date only; the target uses data after it (no leakage).

## 6. Key findings
*(Paste the 13 observations printed by notebook section 3.5 and add your interpretation.)*

## 7. Results summary
| | Rows | Columns |
|---|---|---|
| Original | `<fill>` | 8 |
| Cleaned + engineered (transactions) | `<fill>` | `<fill>` |
| Customer-level table | `<fill>` | `<fill>` |

## 8. Assumptions and limitations
* Cancellations identified by the `C` prefix; they cannot be matched to the original sale.
* Non-product codes identified by "does not start with 5 digits".
* Missing `CustomerID` rows are kept for general analysis but excluded from customer-level features.
* `ProductCategory` is keyword-based and approximate.
* December 2011 is incomplete (data ends 9 Dec).
* Full-dataset aggregates (e.g. `InvoiceRevenue`) must be recomputed per time window before predictive use.

## 9. Repository structure
```
USN_SECTION/
├── EDA_Feature_Engineering_Online_Retail_II.ipynb
├── README.md
├── requirements.txt
└── data/
    ├── online_retail_II.csv                    # original dataset
    ├── online_retail_II_processed.csv.gz       # cleaned + engineered (transaction level)
    └── customer_features.csv                   # customer-level features
```

## 10. How to run
```bash
git clone https://github.com/<username>/<USN_SECTION>.git
cd <USN_SECTION>
pip install -r requirements.txt
jupyter notebook EDA_Feature_Engineering_Online_Retail_II.ipynb   # Restart & Run All
```
The notebook reads `data/online_retail_II.csv` and regenerates both processed files.
