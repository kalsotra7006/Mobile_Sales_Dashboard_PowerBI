# 📱 Mobile Sales Performance Dashboard — Power BI

An interactive Power BI dashboard that analyses mobile phone sales across brands, regions, sales channels and salespersons.

---

## 📊 Dashboard Preview

![Mobile Sales Dashboard](<img width="902" height="502" alt="MOBILE_SALES" src="https://github.com/user-attachments/assets/09353231-0b02-4798-8b9d-ccfffd91c5b0" />
)

---

## 🎯 Business Problem

A mobile retailer wants to understand:
- Which brands bring in the most revenue?
- How do sales change month to month?
- Which sales channels perform best?
- How do salespersons compare on sales, profit and margin?
- How do discounts affect profit?

---

## 📁 Dataset

- Practice dataset: **100 sales records × 30 columns** (Jan – Sep 2026)
- Fields: Brand, Model, OS, Storage, Unit Price, Quantity, Discount, Net Sales, Cost, Profit, Customer Type, City, State, Region, Sales Channel, Payment Method, Salesperson, Customer Rating, Return Status, Promo Code
- Money columns were stored as text (`₹74,999`), so the `₹` and commas were removed and the types were converted to numbers.

---

## 🧮 Key KPIs

| KPI | Value |
|---|---|
| Total Sales | ₹8M (₹8,066,081) |
| Total Cost | ₹7.1M |
| Total Profit | ₹963K (₹962,581) |
| Profit Margin | 11.93% |
| Avg Discount per Sale | 8.45% |
| Units Sold | 200 |

---

## 💡 Key Insights

- **Samsung** (₹1.45M) and **Apple** (₹1.34M) are the top brands by revenue, followed by Google (₹1.00M).
- Sales **peaked in February (₹1.60M)** and **August (₹1.37M)**, and dropped in September.
- **Online Website** is the largest sales channel (29%), followed by Retail Store (26%), Dealer (24%) and Marketplace (21%).
- Customer ratings are similar across brands, ranging from **4.0 to 4.5**. Samsung, Oppo and Google lead at 4.5.
- **Arjun Mehta** has the highest net sales (₹1.56M), while **Neha Verma** has the highest profit margin (15.09%).
- **Rohit** has the lowest profit margin (8.90%) of all salespersons.

---

## 🛠️ Tools Used

- **Power BI Desktop**: dashboard, DAX measures, slicers
- **Power Query**: data cleaning and type conversion
- **MySQL** (basic): practice queries to cross-check the data
- **Microsoft Excel / CSV**: source data

---

## 🧩 DAX Measures

```DAX
Total Sales   = SUM(mobile_sales[Net Sales])
Total Cost    = SUM(mobile_sales[Total Cost])
Total Profit  = SUM(mobile_sales[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
```

> Profit margin is calculated as total profit ÷ total sales, not as an average of row-level margins, so large sales are weighted correctly.

---

## 🗄️ SQL (Supporting)

I used basic MySQL queries (filtering, `GROUP BY`, `SUM`, return rate by brand) to cross-check the dashboard numbers. The main work is in Power BI.

---

## 🎛️ Interactive Features

- Slicers: **Region, Brand, Month**
- Charts update together when a filter is applied
- Visuals: KPI cards, monthly trend, top brands, customer rating, sales channel donut, salesperson table

## 👤 Author

**Bupesh kalsotra**
