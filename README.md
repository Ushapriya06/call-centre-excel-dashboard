# 📞 Call Centre Report Dashboard (Excel)

An interactive Excel dashboard analyzing **1,000 customer calls handled by 5 representatives across 3 cities in 2023**, tracking call volume, revenue, call duration, and customer satisfaction.

![Dashboard](screenshots/call_centre_report.png)

---

## 🎯 Problem Statement

Call centre managers need to know **how each representative performs, which customers and cities bring the most revenue, and how satisfied customers are**. This project turns raw call records into a one-page report that answers these questions quickly.

---

## 📁 Dataset

| Detail | Description |
|---|---|
| Calls | 1,000 call records |
| Period | 1 Jan 2023 to 31 Dec 2023 |
| Representatives | 5 (R01 to R05) |
| Customers | 15 customers in Cleveland, Columbus, and Cincinnati |

**Files:**

- `call_data.csv`: Call number, Customer ID, Duration, Representative, Date of Call, Purchase Amount, Satisfaction Rating
- `customer_data.csv`: Customer ID, Gender, Age, City

**Calculated columns (in Excel):** Fiscal Year (FY), Day of week, Duration Bucket, Rating rounded

---

## 🛠️ Tools & Techniques

- **Microsoft Excel**
- **Excel Tables** (`calls` and `customers`) for structured data
- **Formulas:** `IF`, `YEAR`, `MONTH`, `TEXT`, `ROUND`, and `IFS` to create fiscal year, day of week, duration buckets, and rounded ratings
- **Pivot Tables (9):** summary, representative, weekly trend, monthly trend, revenue analysis, and satisfaction analysis
- **Charts (9):** bar, column, line, and area charts
- **Slicer:** filter the whole report by **Representative**
- **Dashboard design:** KPI cards (calls, amount, average rating, duration, happy callers) and representative photos

---

## 🔄 Project Workflow

1. Organized the call and customer data into Excel Tables
2. Added calculated columns (fiscal year, day of week, duration bucket, rounded rating)
3. Built pivot tables for summary, representative, trend, revenue, and satisfaction analysis
4. Created charts from the pivot tables
5. Added a Representative slicer so the report updates for each rep
6. Designed a single dashboard sheet with KPI cards and charts

---

## 🔍 Key Insights

- **1,000 calls** generated **$96,623** in purchases, an average of about **$96.60 per call**
- **Average satisfaction rating is 3.89 out of 5**, with **307 "happy callers"** giving a 5-star rating
- **145 calls** were rated below 3
- **R03** earned the highest revenue ($20,872), and **R02** handled the most calls (218)
- **R01** has the best average rating (3.92) but handled the fewest calls among the top reps (189)
- **R04** has the lowest revenue ($16,651) and the longest average call (95.7 minutes)
- **Cleveland** brings the most revenue ($37,849), while **Cincinnati** has the highest satisfaction (4.03) but the lowest revenue
- **March and April** were the strongest months for revenue, and **August** the weakest
- **Saturday** is the busiest day (161 calls), and **Thursday** the quietest (128)
- More than half of calls (**524**) last between 1 and 2 hours

---

## 💡 Recommendations

- Train R04 on shorter, more efficient calls, since they have the longest average call and the lowest revenue
- Share the satisfaction practices of R01 with the rest of the team
- Plan extra staff on Saturdays and during March and April
- Look into why Cincinnati customers are the happiest but spend the least, and target them with offers

---

## 📂 Repository Structure

```
call-centre-excel-dashboard/
├── datasets/
│   ├── call_data.csv
│   └── customer_data.csv
├── excel-file/
│   └── call_centre_dashboard.xlsx
├── screenshots/
│   └── call_centre_report.png
└── README.md
```

> **Note:** GitHub's preview can't fully show slicers, images, or conditional formatting. Download the workbook and open it in Excel for the full interactive experience.

---

## 🚀 How to Use

1. Download `call_centre_dashboard.xlsx` from the `excel-file` folder
2. Open it in Microsoft Excel
3. Go to the **Customer Centre Report** sheet and use the **Representative slicer** to filter results

---

## 📬 Connect

- **LinkedIn:** [G Ushapriya](https://www.linkedin.com/in/g-ushapriya-3830072a9/)
- **GitHub:** [Ushapriya06](https://github.com/Ushapriya06)
- **Email:** ushapriya006@gmail.com
