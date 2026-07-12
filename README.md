# 🛍️ Vrinda Store — Sales Data Analysis

An end-to-end Excel analysis of ~31K e-commerce order records for **Vrinda Store**, a multi-channel apparel seller (Amazon, Flipkart, Myntra, Ajio, Meesho, Nalli). The workbook cleans raw order-level data and turns it into pivot-table-driven insights on sales trends, customer demographics, order fulfillment, and geography — packaged as an annual report dashboard.

## 📊 Project Overview

Vrinda Store sells kurtas, sets, western dresses, sarees, and more across seven online channels. This project analyzes a full year of order data (Jan–Dec 2022) to answer key business questions:

- Which months and channels drive the most revenue?
- How does spending differ between men and women, and across age groups?
- What share of orders are cancelled, returned, or refunded?
- Which Indian states generate the highest sales?

## 🗂️ Dataset

| Detail | Value |
|---|---|
| Records | 31,047 order line items |
| Unique orders | 28,471 |
| Unique customers | 28,437 |
| Date range | Jan 2022 – Dec 2022 |
| Total sales | ₹2,12,76,377 |
| States covered | 50 |
| Sales channels | Amazon, Flipkart, Myntra, Ajio, Meesho, Nalli, Others |

**Raw data columns:** Order ID, Customer ID, Gender, Age, Age Group, Date, Month, Order Status, Channel, SKU, Category, Size, Qty, Amount, Currency, Shipping City/State/Postal Code/Country, B2B flag.

## 🔧 Workbook Structure

The Excel file (`Vrinda_Store_Data_Analysis_Project.xlsx`) contains:

| Sheet | Purpose |
|---|---|
| `Vrinda Store` | Raw, cleaned order-level transaction data (the source table) |
| `Sales Vs Orders` | Monthly pivot of total sales value vs. order count |
| `Men Vs Women` | Sales split by gender |
| `Age And Gender` | Order share by age group (Teenager / Adult / Senior) crossed with gender |
| `Order Status` | Breakdown of Delivered, Cancelled, Returned, and Refunded orders |
| `States` | Top revenue-generating Indian states |
| `Channels` | Order share by sales channel |
| `Vrinda Store Report 2026` | Consolidated annual report / dashboard view |

## 🔍 Key Insights

- **Order fulfillment:** 92%+ of orders are successfully delivered; cancellations, returns, and refunds together account for a small but trackable slice of volume.
- **Gender split:** Women's apparel drives roughly 60% of revenue over men's.
- **Top states:** Maharashtra, Karnataka, Uttar Pradesh, Tamil Nadu, and Telangana are the leading markets by sales value.
- **Channel mix:** Amazon is the dominant channel by order volume, followed by Myntra and Flipkart.
- **Category demand:** Kurtas and Sets together make up the majority of items sold, ahead of Western Dresses, Tops, and Sarees.

## 🛠️ Tools & Techniques

- **Microsoft Excel** — PivotTables & PivotCharts for aggregation and trend analysis
- Data cleaning: standardizing city/state naming, handling multi-item orders, categorical grouping (age bands)
- Cross-tabulation analysis (gender × age group, channel × order share)

## 📁 Files

```
Vrinda_Store_Data_Analysis_Project.xlsx   # Full workbook with raw data + pivot analysis + report sheet
```

## 🚀 How to Use

1. Download `Vrinda_Store_Data_Analysis_Project.xlsx`
2. Open in Excel (or Google Sheets / LibreOffice Calc)
3. Explore the `Vrinda Store Report 2026` sheet for the summarized dashboard view, or dive into individual pivot sheets for deeper cuts
4. Click into any PivotTable and use "Refresh" or adjust field settings to explore the data further

## 👤 Author

**Ashmit Srivastava**
📧 ashmitsrivastava0208@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/ashmit-srivastava0208) · [GitHub](https://github.com/ashgithub0208)
