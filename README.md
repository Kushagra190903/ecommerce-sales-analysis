# E-commerce Sales Analysis

**Personal project** · Beginner-level exploratory data analysis with Python (pandas) · Dec 2026

An analysis of one year of transactions from a UK-based online gift retailer, looking at revenue, monthly trends, countries, products, ordering times and repeat customers.

📓 **Notebook:** [notebooks/ecommerce_sales_analysis.ipynb](notebooks/ecommerce_sales_analysis.ipynb)

---

## Project summary

| | |
|---|---|
| **Questions** | How much did the store sell? How did sales change over the year? Which countries, products and customers matter most? When do people order? |
| **Data** | UCI *Online Retail* dataset: 541,909 transactions, Dec 2010 – Dec 2011 ([details](data/README.md)) |
| **Approach** | Data cleaning → KPIs → grouping and aggregation → charts → written observations |
| **Tools** | Python, pandas, Matplotlib, Seaborn, Jupyter |

## Data cleaning
- Removed rows without a customer ID, cancelled orders, and rows with zero or negative quantity or price
- Removed non-product lines (postage, manual adjustments, bank charges)
- Removed two very large orders that were cancelled in full straight afterwards
- Added a `Revenue` column (quantity × unit price)

541,909 rows → **391,148 rows** after cleaning.

## Key results

| Metric | Value |
|---|---|
| Total revenue | £8.49 million |
| Orders | 18,400 |
| Customers | 4,333 |
| Average order value | £461.50 |
| Share of revenue from the UK | 82.4% |
| Customers who ordered more than once | 65.3% |
| Revenue from repeat customers | 93.5% |
| Revenue from the top 10% of customers | 60.3% |

<p align="center">
  <img src="images/monthly_revenue.png" width="80%">
</p>

<p align="center">
  <img src="images/top_products.png" width="48%">
  <img src="images/top_countries.png" width="48%">
</p>

## Observations
- Revenue is fairly flat in the first half of 2011, then rises from September and peaks in November (£1.14M), in line with the holiday season.
- Outside the UK, the main markets are the Netherlands, Ireland, Germany and France.
- The best sellers are low-priced home décor and party items sold in large quantities.
- Orders are placed from Sunday to Friday (none on Saturday), mostly between 10:00 and 15:00, which suggests many buyers are businesses.
- A small group of loyal customers brings in most of the revenue.

## Repository structure

```
├── notebooks/ecommerce_sales_analysis.ipynb   # full analysis with outputs
├── images/                                    # charts used in this README
├── data/README.md                             # where to download the data
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/ecommerce_sales_analysis.ipynb
```

## Possible next steps
- RFM (recency, frequency, monetary) customer segmentation
- Market basket analysis of products bought together
- A simple monthly sales forecast
