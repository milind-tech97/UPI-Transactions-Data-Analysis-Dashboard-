# 📱 UPI Transactions Data Analysis Dashboard

A Power BI dashboard designed to analyze UPI transactions across various cities, banks, devices, and demographics. Featuring interactive bookmarks, synchronized slicers, matrix visuals with conditional formatting, and combined line & column charts for deeper insights.

---

## 📝 Short Description

A comprehensive UPI transaction analysis dashboard showing trends in transaction amounts, remaining balances, user demographics, and city-wise insights. The report includes synced slicers, bookmarks, interactive charts, and conditional formatting for enhanced storytelling.

---

## 📊 Project Overview

The **UPI Transactions Data Analysis Dashboard** presents a detailed and interactive breakdown of digital payment activity. It allows users to explore how transaction behavior differs across:

- Cities  
- Age groups  
- Gender  
- Banks (Sent & Received)  
- Merchant categories  
- Device types  
- Payment methods  
- Transaction purposes  

The dashboard visuals and filtering options are based on the insights displayed in the report pages from the attached PDF.

---

## 🔧 Key Features

### ⭐ 1. Bookmark & Bookmark Navigator  
- Enables smooth page switching and guided navigation.  
- Allows users to view different insights with a single click.  
- Improves report storytelling and user interaction.

### ⭐ 2. Synchronized Slicers  
All slicers—**BankNameSent, BankNameReceived, City, DeviceType, Gender, Age Groups, MerchantName, PaymentMethod, Purpose, TransactionType**—are synced across report pages, ensuring consistent filtering throughout the dashboard.

### ⭐ 3. Line & Column Chart Insights  
Based on the “Balance by Month (Line) & Amounts (Column)” visual:  
- Shows 2024 monthly trends from **January to December**.  
- Line chart = Remaining Balance trend  
- Column chart = Monthly Transaction Amounts  
This helps identify monthly fluctuations and seasonality in UPI usage.

### ⭐ 4. Matrix Visual with Conditional Formatting  
A multi-city comparison table displaying:  
- **Amount**  
- **Remaining Balance**  
- **Currency-wise values** (EUR, USD, GBP, INR)  
Highlighted cells (e.g., February in Delhi, April in Hyderabad) help spot key insights quickly.

---

## 🧹 Data Elements & Slicers

### Slicers Available:
- Bank Name Sent  
- Bank Name Received  
- City  
- Device Type  
- Gender  
- Age Groups  
- Merchant Name  
- Payment Method  
- Purpose  
- Transaction Type  

These slicers offer users complete flexibility to refine insights.

---

## 📈 Visualization Highlights

### 📌 Line Chart  
Displays month-wise Remaining Balance trend for the year 2024.

### 📌 Column Chart  
Shows monthly transaction Amounts alongside the line chart for comparison.

### 📌 Matrix Table  
City-wise insights for Amounts and Remaining Balances, enhanced with conditional formatting to emphasize important data points.

---

## 🧮 DAX Measures Used

### **Age Group Classification**

```DAX
Age Groups =
IF (
    'UPI Transactions'[CustomerAge] <= 25, "A1",
    IF ( 'UPI Transactions'[CustomerAge] <= 35, "A2", "A3" )
)
```
## 📝 Conclusion

The UPI Transactions Data Analysis Dashboard provides a clear, interactive, and visually engaging platform to explore digital payment patterns. With synced slicers, bookmark navigation, conditional formatting, and comparative visual analytics, users can easily identify trends, analyze customer behaviors, compare transaction amounts across cities, and derive meaningful insights for decision-making.
