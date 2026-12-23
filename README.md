# PowerBI-UPI-Transactions-Analysis

## Project Overview
An interactive **Power BI** dashboard analyzing **UPI transactions (Year 2024)**. It tracks monthly transaction amounts and remaining balances using dynamic bookmarks, button navigation, and a detailed matrix breakdown across currencies and cities.

## Tools & Technologies
- **Power BI Desktop** (Data Modeling, Bookmarks, Buttons, Data Visualization)
- **Power Query** (Data Cleaning & Transformation)
- **UPI Transactions Dataset** (CSV/Excel)

## Key Features & Visuals
- **Page 1 – Monthly Trends (Interactive Bookmarks):**
  - *Transaction By Month (Line & Column Chart):* Switch between line and column views using buttons to analyze monthly transaction amounts.
  - *Balance By Month (Area & Column Chart):* Track remaining balances across all 12 months with interactive chart-switching buttons.
- **Page 2 – Detailed Matrix View:**
  - Monthly breakdown of **Amount** and **Remaining Balance** grouped by **Currency** (`EUR`, `GBP`, `INR`, `USD`) and **City** (`Bangalore`, `Hyderabad`, `Mumbai`, `Delhi`) with conditional formatting/data bars.
- **Extensive Slicers (Filters):**
  - Filter by `BankNameSent`, `BankNameReceived`, `City`, `DeviceType`, `Gender`, `Age Groups`, `MerchantName`, `PaymentMethod`, `Purpose`, `TransactionType`, `PaymentMode`, `Currency`, `Status`, and `MerchantAccountNumber`.

## Dashboard Screenshots
*(Note: Upload your `.png` screenshots to this repository and replace the filenames below with your exact screenshot names)*

![Transaction by Month Line Chart](Screenshot 2026-12-21 214338.png)
![Transaction by Month Column Chart](Screenshot 2026-12-21 214319.png)
![Balance by Month Line Chart](Screenshot 2026-12-21 214349.png)
![Balance by Month Column Chart](Screenshot 2026-12-21 214403.png)
![Matrix Summary View](Screenshot 2026-12-21 214420.png)

## Files Included
- `UPI_Transactions_Analysis.pbix` – Main Power BI report file
- Dashboard screenshots (`.png`)

## How to Use
1. Download the `UPI_Transactions_Analysis.pbix` file from this repository.
2. Open it in **Power BI Desktop** to test the bookmark buttons, slicers, and matrix table.
