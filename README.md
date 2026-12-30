# End-to-End Retail Analytics with Python

## Project Overview

This project explores the UCI Online Retail transaction dataset to understand sales performance, product demand, customer value, geographic contribution, sales trends, and products frequently purchased together.

The analysis uses Python, Pandas, NumPy, Matplotlib, and Seaborn. It follows an end-to-end workflow: inspect the raw data, assess data quality, create a clearly defined completed-sales dataset, calculate retail KPIs, perform customer and product analysis, and export visualizations and analytical tables.

## Dataset

- **Dataset:** Online Retail
- **Source:** [UCI Machine Learning Repository — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Local file:** `Online Retail.xlsx`
- **Original shape:** 541,909 rows × 8 columns
- **Observed date range:** 1 December 2010 to 9 December 2011
- **Currency:** The source transaction prices are recorded in pounds sterling (GBP).

The eight columns are:

| Column | Description |
|---|---|
| `InvoiceNo` | Invoice identifier; values beginning with `C` identify cancellation/credit-note records in this analysis |
| `StockCode` | Product or service code |
| `Description` | Product or service description |
| `Quantity` | Number of units on the transaction line; negative values can represent returns/credit adjustments |
| `InvoiceDate` | Date and time of the transaction |
| `UnitPrice` | Unit price in GBP |
| `CustomerID` | Customer identifier; missing for some transactions |
| `Country` | Customer country |

## Tools and Libraries

- Python 3.14
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- openpyxl (for reading the Excel workbook)

## Repository Structure

All files are stored directly in the repository root; there are no nested folders.

| File | Purpose |
|---|---|
| `Retail_Analytics_Project.ipynb` | Main notebook with the analysis and executed outputs |
| `Online Retail.xlsx` | Original UCI dataset used in the notebook |
| `Monthly_Sales_Revenue.csv` | Monthly revenue totals |
| `Daily_Sales_Moving_Average.csv` | Daily revenue and seven-day moving average |
| `Top_Products_by_Revenue.csv` | Product/service codes ranked by revenue |
| `Top_Products_by_Quantity.csv` | Product/service codes ranked by quantity sold |
| `Country_Sales_Performance.csv` | Revenue, invoices, identified customers, and units by country |
| `Customer_Spending_Summary.csv` | Customer-level spending and purchasing summary |
| `Customer_Segmentation.csv` | Summary of the four customer-spend segments |
| `Market_Basket_Product_Pairs.csv` | The 20 most frequently co-occurring product pairs, with descriptions |
| `Monthly_Sales_Trend.png` | Monthly revenue line chart |
| `Daily_Sales_7_Day_Moving_Average.png` | Daily revenue and seven-day moving-average chart |
| `Top_10_Product_Performance.png` | Top products/services by revenue and units |
| `Top_10_Countries_by_Revenue.png` | Top ten countries by revenue |
| `Top_10_Customers_by_Spending.png` | Ten highest-spending identified customers |
| `Customer_Segment_Revenue.png` | Revenue by customer spending segment |
| `Top_10_Frequently_Purchased_Product_Pairs.png` | Most frequent product pairs by invoice count |

## Data Quality Assessment and Preparation

The original workbook was retained unchanged. The notebook created separate working DataFrames for deduplication and completed-sales analysis.

### Initial quality checks

| Check | Result |
|---|---:|
| Missing `CustomerID` | 135,080 (24.93%) |
| Missing `Description` | 1,454 (0.27%) |
| Exact duplicate rows identified for removal | 5,268 |
| Negative-quantity rows in the original data | 10,624 |
| Zero-quantity rows | 0 |
| Negative unit-price rows | 2 |
| Zero unit-price rows | 2,515 |
| Cancellation rows identified before deduplication | 9,288 |

The two negative-price entries were described as bad-debt adjustments. Negative quantities were inspected rather than automatically treated as ordinary sales. Cancellation records were identified using invoice numbers beginning with `C`.

### Cleaning rules used for the completed-sales analysis

1. Removed 5,268 exact duplicate rows using `drop_duplicates()`, leaving **536,641 rows**.
2. Identified **9,251 cancellation rows** after deduplication.
3. Identified **1,336 negative-quantity rows** with non-cancelled invoice numbers as return/credit-adjustment records.
4. Identified **2 negative-price adjustment rows** and **2,510 zero-price rows** after deduplication.
5. Defined the completed-sales working DataFrame as rows with a non-cancelled invoice number, positive quantity, and positive unit price. This produced **524,878 transaction lines**.
6. Retained sales lines with missing `CustomerID` for sales and country analysis. Customer-level segmentation excludes transactions without a customer ID.

The completed-sales filter is an analytical definition for this project; it is not a claim that every positive-quantity, positive-price line has been independently reconciled to an external payment or fulfilment record.

## Retail Performance Summary

The completed-sales working data produced the following baseline metrics:

| Metric | Result |
|---|---:|
| Total sales revenue | **£10,642,110.80** |
| Unique invoices | **19,960** |
| Identified customers | **4,338** |
| Unique stock codes | **3,922** |
| Average invoice value | **£533.17** |
| Completed-sales transaction lines | **524,878** |

Revenue was calculated at transaction-line level as:

`TotalSales = Quantity × UnitPrice`

Average invoice value is the mean of invoice-level revenue totals, not the mean unit price.

**Scope note:** The completed-sales filter excludes cancellations, non-positive quantities, and non-positive unit prices. It does not exclude positive-price service/charge codes such as `DOT` (DOTCOM POSTAGE), `POST` (POSTAGE), and `M` (Manual). These entries therefore remain in overall revenue and in the initial StockCode rankings. They should be excluded from a merchandise-only product ranking if the analysis is extended.

## Key Findings

### 1. Monthly sales trend

| Month | Revenue (£) |
|---|---:|
| 2010-12 | 821,452.73 |
| 2011-01 | 689,811.61 |
| 2011-02 | 522,545.56 |
| 2011-03 | 716,215.26 |
| 2011-04 | 536,968.49 |
| 2011-05 | 769,296.61 |
| 2011-06 | 760,547.01 |
| 2011-07 | 718,076.12 |
| 2011-08 | 757,841.38 |
| 2011-09 | 1,056,435.19 |
| 2011-10 | 1,151,263.73 |
| 2011-11 | **1,503,866.78** |
| 2011-12 | 637,790.33 |

November 2011 was the highest-revenue month in the observed period. December 2011 is incomplete because the dataset ends on 9 December 2011, so it should not be compared directly with complete months. The daily seven-day moving average smooths day-to-day variation; calendar days without recorded sales were represented as zero-revenue days.

![Monthly Sales Trend](Monthly_Sales_Trend.png)

![Daily Sales and Seven-Day Moving Average](Daily_Sales_7_Day_Moving_Average.png)

### 2. Product performance

The top StockCodes by revenue included:

| StockCode | Description | Revenue (£) | Invoices |
|---|---|---:|---:|
| DOT | DOTCOM POSTAGE | 206,248.77 | 706 |
| 22423 | REGENCY CAKESTAND 3 TIER | 174,156.54 | 1,988 |
| 23843 | PAPER CRAFT, LITTLE BIRDIE | 168,469.60 | 1 |
| 85123A | WHITE HANGING HEART T-LIGHT HOLDER | 104,462.75 | 2,198 |
| 47566 | PARTY BUNTING | 99,445.23 | 1,685 |

The highest quantity in the product ranking was `23843` (PAPER CRAFT, LITTLE BIRDIE), with **80,995 units** recorded on one invoice. This is a very large single-invoice quantity and should be treated as a bulk transaction rather than evidence of recurring demand across many orders.

The initial top-revenue list includes postage and manual/service codes. A merchandise-only ranking would require filtering these codes and reviewing other non-merchandise entries before making inventory recommendations.

![Top Product Performance](Top_10_Product_Performance.png)

### 3. Country performance

The United Kingdom contributed the largest recorded revenue by a wide margin.

| Country | Revenue (£) |
|---|---:|
| United Kingdom | **9,001,744.09** |
| Netherlands | 285,446.34 |
| EIRE | 283,140.52 |
| Germany | 228,678.40 |
| France | 209,625.37 |
| Australia | 138,453.81 |

![Top Countries by Revenue](Top_10_Countries_by_Revenue.png)

### 4. Customer value and segmentation

Customer-level analysis used only completed-sales transaction lines with a non-missing `CustomerID`, producing **4,338 identified customers**.

The highest-spending customer in the analysis had **£280,206.02** in recorded spend. High-value customer totals were strongly skewed, and some exceptionally large customer invoices/quantities warrant separate review.

Customers were divided into four approximately equal spend groups using ranked customer spend and quartiles:

| Segment | Customers | Segment revenue (£) | Average spend (£) |
|---|---:|---:|---:|
| Low | 1,085 | 193,166.38 | 178.03 |
| Mid-Low | 1,084 | 500,706.78 | 461.91 |
| Mid-High | 1,084 | 1,155,744.35 | 1,066.18 |
| High | 1,085 | **7,037,591.38** | 6,486.26 |

The High segment contributes approximately **79.2% of revenue among customers with an available CustomerID**. This percentage is not a share of all company revenue because transactions with missing customer IDs are excluded from customer segmentation.

![Top Customers by Spending](Top_10_Customers_by_Spending.png)

![Customer Segment Revenue](Customer_Segment_Revenue.png)

### 5. Market basket analysis

A basic invoice-level co-occurrence analysis was performed:

- Excluded the service/charge StockCodes `DOT`, `POST`, and `M` from the basket analysis.
- Represented each invoice as a set of distinct StockCodes, so repeated lines of the same code in one invoice counted once for that invoice.
- Analysed **18,275 invoices** containing at least two distinct products.
- Identified **3,742,611 distinct product pairs** across those invoices.
- Exported the 20 most frequent pairs with product descriptions, invoice counts, and support percentage.

The most frequent pair was **JUMBO BAG PINK POLKADOT + JUMBO BAG RED RETROSPOT**, appearing together in **825 invoices** (support **4.51%** of the eligible invoices).

This is frequency-based co-occurrence analysis. It does not calculate confidence, lift, or causal relationships, and it should not be described as a full association-rule model.

![Frequently Purchased Product Pairs](Top_10_Frequently_Purchased_Product_Pairs.png)

## Limitations and Next Steps

- **Missing customer IDs:** 24.93% of the original rows have no `CustomerID`. Those sales lines are included in sales totals but cannot be assigned to an individual customer for segmentation.
- **Returns and cancellations:** These were separated from the completed-sales analysis. A fuller net-sales analysis could report sales, returns, and cancellations side by side.
- **Service/charge codes:** The initial product rankings include postage and manual codes. A merchandise-only product ranking should exclude these and other non-product entries after careful review.
- **Extreme transactions:** Some product/customer totals are driven by very large orders. Review these before using rankings for stock planning or customer policy.
- **Time coverage:** The data covers approximately one year, with December 2011 incomplete. One annual cycle is not enough to establish recurring year-over-year seasonality.
- **Market basket method:** Pair frequency is exploratory. Confidence, lift, and minimum-support filtering would be useful extensions.
- **Business recommendations:** The dataset contains transaction history, not current inventory, margin, or supply-chain information. Revenue rankings alone cannot establish profitability or optimal stock levels.

The work is intended for learning and exploratory analysis, not as a fully reconciled financial report or production inventory decision system.

## How to Run

1. Download or clone this repository.
2. Keep `Retail_Analytics_Project.ipynb` and `Online Retail.xlsx` in the same folder.
3. Open the folder in VS Code and open the notebook.
4. Select a Python kernel with the required libraries installed.
5. If needed, install dependencies:

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

6. Run the notebook cells in order.

The notebook loads the workbook with `pd.read_excel("Online Retail.xlsx")` and saves CSV/PNG outputs directly to the current project folder.

## Conclusion

This project demonstrates an end-to-end retail analytics workflow using real transaction data: data-quality assessment, completed-sales filtering, revenue and invoice KPIs, monthly and daily trends, product and country analysis, customer spending segmentation, and invoice-level product-pair analysis.

The results show that the United Kingdom dominates recorded revenue, November 2011 is the strongest complete month in the observed period, high-spending identified customers account for a large share of identified-customer revenue, and several product pairs recur across invoices. The documented limitations—especially missing customer IDs, special charge codes, unusual bulk transactions, and incomplete final-month data—should be considered before translating these findings into operational decisions.

---

*Prepared as part of the Thiranex EduTech LLP Data Science internship project work.*
