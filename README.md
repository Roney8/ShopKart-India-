# ShopKart India: E-commerce Sales and Customer Analytics

End-to-end data analysis project for a fictional online retailer, **ShopKart India Pvt. Ltd.**
Built with Python, Jupyter Notebook and Power BI.

## Business problem

Order growth slowed over the last six months. The client wanted to know where sales come from, where profit is lost, and why customers leave.

## Key findings

- **Growth slowdown:** Orders in 2024 H2 were 7.3% lower than in 2023 H2.
- **Discounts:** Average profit per order is about ₹2,406 with no discount and turns negative above 20% discount.
- **Delivery:** Customer rating falls from 4.7 (1-day delivery) to 1.5 (11 days). Late deliveries are cancelled 12% of the time, against 2.8% for fast ones.
- **Returns:** Fashion has a 14.2% return rate, against 9.1% overall.
- **Customers:** About 34% of customers are At-Risk or Lost. Only 58.3% of 2023 customers ordered again in 2024.

## Recommendations

1. Cap discounts at 20%.
2. Fix late deliveries in slow states.
3. Reduce Fashion returns with size guides, better photos and quality checks.
4. Run win-back campaigns for At-Risk and Lost customers.
5. Reward Loyal customers and plan stock and campaigns for the Oct to Nov peak.

## Dashboard

![Overview](dashboard/page1_overview.png)
![Customers](dashboard/page2_customers.png)
![Discount and Operations](dashboard/page3_operations.png)

## Project structure

```
ShopKart-Ecommerce-Analysis/
├── README.md
├── data/
│   ├── shopkart_orders.csv        # raw data (simulated)
│   ├── shopkart_cleaned.csv       # cleaned data with feature columns
│   └── shopkart_rfm.csv           # RFM customer segments
├── notebooks/
│   └── ShopKart_Analysis.ipynb    # cleaning, EDA, KPIs, RFM
├── dashboard/
│   ├── ShopKart_Dashboard.pbix    # Power BI file
│   └── page1_overview.png ...     # dashboard screenshots
├── reports/
│   └── ShopKart_Final_Report.pdf
└── scripts/
    └── generate_shopkart_data.py  # creates the dummy dataset
```

## Methods

- **Cleaning:** removed duplicates, standardised city names, handled missing values, and counted only delivered orders as real sales.
- **Feature engineering:** date parts, revenue, profit margin, discount bands, delivery speed, status flags.
- **EDA:** trends, category, state, discount, returns and delivery analysis.
- **RFM segmentation:** Loyal, New, Regular, At-Risk and Lost customers.
- **Dashboard:** three-page Power BI report with KPI cards, filters and charts.

## How to run

1. Install Python 3.9+ and run `pip install notebook pandas numpy matplotlib seaborn`.
2. Open `notebooks/ShopKart_Analysis.ipynb` with `python -m notebook`.
3. Check the data path in the first cell: `pd.read_csv("../data/shopkart_orders.csv")`.
4. Choose **Kernel → Restart & Run All**.

To regenerate the dataset, run `python scripts/generate_shopkart_data.py`.

## Tools

Python (Pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook, Power BI

## Note

The dataset is simulated for portfolio purposes. Findings show patterns in this data, not real company results.

## Author

**[Your Name]** | [LinkedIn link] | [Email]
