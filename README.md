# 💳 Debit & Credit Banking Transaction Analysis

A comprehensive analysis of banking transaction flows across multiple branches and major Indian banks, covering risk profiling, branch performance, transaction trends, and fraud detection.

---

## 📌 Project Overview

This project analyzes debit and credit transactions across **6 major Indian banks** (Axis, HDFC, ICICI, Kotak Mahindra, Punjab National, State Bank of India) and **5 branches** to uncover transaction patterns, high-risk activity, and operational performance trends.

---

## 📊 Key Metrics

| Metric | Value |
|---|---|
| Total Credit Amount | ₹127.60M |
| Total Debit Amount | ₹127.29M |
| Credit-to-Debit Ratio | 1.00 |
| Net Transaction Amount | ₹0.32M |

---

## 🔑 Key Insights

- **Perfect Transaction Balance** — Credit and debit flows are nearly identical (ratio: 1.00), indicating strong financial equilibrium across all branches
- **High-Risk Transactions** — Axis Bank leads with 16.78% high-risk transactions; all banks hover between 16.39%–16.78%, suggesting a systemic pattern rather than bank-specific issues
- **Transaction Methods** — Perfectly distributed across Bank Transfer (33.35%), Credit Card (33.34%), and Debit Card (33.31%)
- **Branch Performance** — City Center Branch leads with 100.37% activity ratio; all branches maintain ~99–100% consistency
- **Transaction Volume by Bank** — Evenly distributed across all 6 banks (~16–17% each)
- **Seasonal Dip in December** — Suspicious transaction frequency drops sharply to 305 in December vs ~9,000+ monthly average — potential fraud masking pattern
- **Transaction Growth** — Volatile monthly growth; peak in February (+10.67%) and May (+14.15%); sharp decline in November/December

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| **SQL** | Data extraction, fraud flagging, branch & bank aggregations |
| **Power BI** | Interactive KPI dashboards |
| **Tableau** | Trend analysis and geographic visuals |
| **Excel** | Data cleaning, pivot tables, dashboard modeling |

---

## 📁 Repository Structure

```
Debit_Credit_Analysis/
├── data/               # Raw transaction dataset
├── sql/                # SQL queries for analysis
├── dashboards/         # Dashboard screenshots & files
└── README.md
```

---

## 📋 Strategic Recommendations

1. **Fraud Detection** — Investigate the December suspicious transaction drop — likely fraud shifting channels rather than reducing
2. **Risk Calibration** — High-risk % is uniform across all banks (~16–17%) suggesting model recalibration needed rather than bank-specific action
3. **Branch Strategy** — Replicate City Center Branch best practices across North and Suburban branches
4. **Seasonal Monitoring** — Strengthen AML rules in Q4 when suspicious activity appears to decline

---

## 👤 Author

**Sarfaraz Ahmad**  
Data Analyst · SQL · Python · Power BI · Tableau  
[GitHub](https://github.com/iahmadsarfarazz) | [LinkedIn](https://linkedin.com/in/your-profile)
