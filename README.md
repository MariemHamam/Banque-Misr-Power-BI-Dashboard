# 🏦 Banque Misr Performance Dashboard

An interactive 5-page Power BI dashboard analyzing banking performance across customers, accounts, branches, transactions, and loans.

> ⚠️ All data is fictional and generated for training purposes.

## 📸 Preview

![Overview]("C:\Users\xmary\Pictures\Screenshots\Screenshot 2026-12-06 165224.png")

## 🎯 Business Questions Answered
- How are transactions distributed across channels and types?
- Which loan types dominate the portfolio, and what is their risk profile?
- Which branches are the most efficient (employees vs transactions)?
- Who are our customers by segment, income, and age?

## 📄 Dashboard Pages
| Page | Focus |
|---|---|
| Welcome | Landing page and navigation |
| Overview | KPIs, channel ranking, balance breakdown |
| Financial Performance | Loans, interest rates, loan status |
| Branch Performance | Map, Top 5 branches, efficiency analysis |
| Customer Insights | Segments, income, age, professions |

## 🧮 Key DAX Measures
```DAX
Transactions MoM % =
DIVIDE([Total Transactions Amount] - [Transactions Amount PM], [Transactions Amount PM])
```

## 🛠 Tools
Power BI Desktop · DAX · Power Query · Data Modeling


## 👤 Author
**Your Name** · [LinkedIn](www.linkedin.com/in/mariem-hamam-144862314)
