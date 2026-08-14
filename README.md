# Balaji Fast Food Sales Analysis & Dashboard

## 📌 Project Overview
This project provides a comprehensive data analysis and interactive dashboard for **Balaji Fast Food**. It tracks historical sales transactions to uncover key business insights such as revenue trends, popular menu items, peak ordering times, and preferred payment methods. 

The project consists of a raw dataset (`Balaji Fast Food Sales_2.csv`) and an interactive analytical dashboard.

---

## 📊 Dashboard Highlights
The included dashboard (`Balaji Dashboard.png`) provides a dark-themed, highly visual overview of business performance. 

### Key Performance Indicators (KPIs)
* **Total Sales:** ₹36.1K (▲ 7.2% vs last period)
* **Total Quantity Sold:** 1,063 units (▲ 7.2% vs last period)
* **Average Order Value (AOV):** ₹269.03 (▲ 7.2% vs last period)

### Interactive Visualizations
1. **Sales & Trend by Date:** A combination bar and line chart tracking daily/monthly sales volume and highlighting revenue trends from May 2022 to March 2023.
2. **Total Sales by Item Name (Treemap):** A hierarchical view showing the most popular items. *Frankie, Cold Coffee, Panipuri*, and *Sandwich* take up the largest share of revenue.
3. **Sales by Staff Gender & Payment Type:** A 100% stacked bar chart revealing that **Cash** is the dominant payment method processed by both male ("Mr.") and female ("Mrs.") staff members, followed by Online payments.
4. **Total Sales by Time of Sale:** A pie chart breaking down revenue by time of day:
   * **Evening:** 22.45% (Peak hours)
   * **Morning:** 21.69%
   * **Midnight:** 21.17%
   * **Night:** 20.24%
   * **Afternoon:** 14.45% (Slowest period)
5. **Detailed Matrix:** A tabular breakdown of sales by `item_type` (e.g., Fastfood, Beverages) and specific `item_name`, displaying Average Price, Total Quantity, and Total Sales.

### Slicers & Filters
The dashboard features dynamic filters allowing users to slice the data by **Year** (2022, 2023), **Month**, and **Weekday**.

---

## 📁 Dataset Information
The underlying dataset powering this dashboard contains detailed transaction records.

* **Primary File:** `Balaji Fast Food Sales_2.csv`
* **Features Included:**

| Column Name | Description |
| :--- | :--- |
| `order_id` | Unique ID for each transaction. |
| `date` | Date of the transaction. |
| `item_name` | Name of the food/beverage item sold (e.g., Frankie, Vadapav). |
| `item_type` | Category of the item (Fastfood or Beverages). |
| `item_price` | Cost per single unit. |
| `quantity` | Number of items purchased in the order. |
| `transaction_amount` | Total bill amount for that specific item. |
| `transaction_type` | Payment mode used (Cash, Online). |
| `received_by` | Gender/Title of the staff member processing the order (Mr. / Mrs.). |
| `time_of_sale` | Time segment (Morning, Afternoon, Evening, Night, Midnight). |

---

## 🚀 Key Business Insights
Based on the dashboard analysis, several actionable insights can be observed:
1. **Optimize for Evening & Morning Shifts:** The highest sales volume occurs in the Evening (22.45%) and Morning (21.69%). Staffing and inventory should be optimized for these peak hours.
2. **Push High-Value Items:** "Frankie" generates the highest total revenue (₹8,650) despite having a higher price point (₹50.00). 
3. **Boost Afternoon Sales:** Afternoon sales are lagging at 14.45%. Introducing happy hour discounts or lunch combo meals could help increase midday traffic.
4. **Digital Payment Adoption:** While cash remains king across the board, ensuring robust online/UPI payment systems are available is crucial as a significant portion of sales are still processed digitally.

---
*Developed as a data analytics portfolio project.*
