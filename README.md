# Belraethra Ltd Sales and Profit Analysis

## 1. Project Overview

This project analyses the sales and profit data of Belraethra Ltd to identify important business trends, evaluate sales performance and understand the factors influencing profitability. It examines sales across regions, product categories, sub-categories and customer segments.

The analysis uses the Orders dataset, which holds information about customer orders, products, sales, profit, regions and shipping. It identifies where the business is performing well and where it may need to improve, so that management can make better decisions.

## 2. Business Objectives

1. Identify the region that generates the highest sales.
2. Calculate total sales and profit for each product category.
3. Identify the most profitable product sub-categories.
4. Determine which product categories generated more than \$10,000 in profit.
5. Calculate average sales per order for each customer segment.
6. Identify orders with sales greater than \$1,000.
7. Understand the company's sales and profit performance.
8. Provide recommendations that can help improve business performance.

## 3. Dataset Description

The Orders dataset contains these columns:

| Group | Columns |
| --- | --- |
| Order and shipping | Row ID, Order ID, Order Date, Ship Date, Ship Mode |
| Customer | Customer ID, Customer Name, Segment |
| Location | Country, City, State, Postal Code, Region |
| Product | Product ID, Category, Sub-Category, Product Name |
| Measures | Sales, Quantity, Discount, Profit |

## 4. Tools Used

- Microsoft SQL Server
- Microsoft Excel (optional, for validation)

## 5. Data Cleaning and Preparation

The dataset should pass these checks before its results are relied on:

- **Missing values:** Sales, Profit, Order ID and Category.
- **Duplicate records:** repeated rows that could inflate totals.
- **Data types:** dates stored as dates, and Sales and Profit as numbers.
- **Numerical values:** unusual Sales or Profit figures.

```sql
-- Missing values (COUNT of a column skips NULLs)
SELECT COUNT(*) - COUNT(Sales)    AS Missing_Sales,
       COUNT(*) - COUNT(Profit)   AS Missing_Profit,
       COUNT(*) - COUNT(Order_ID) AS Missing_Order_ID,
       COUNT(*) - COUNT(Category) AS Missing_Category
FROM Orders;
```

```sql
-- Possible duplicate rows
SELECT Order_ID, Product_ID, Sales, Quantity, COUNT(*) AS Copies
FROM Orders
GROUP BY Order_ID, Product_ID, Sales, Quantity
HAVING COUNT(*) > 1;
```

```sql
-- Data types
SELECT COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'Orders';
```

```sql
-- Range of values
SELECT MIN(Sales) AS Min_Sales, MAX(Sales) AS Max_Sales,
       MIN(Profit) AS Min_Profit, MAX(Profit) AS Max_Profit
FROM Orders;
```

## 6. SQL Analysis and Key Findings

### Dataset structure

```sql
SELECT TOP 10 *
FROM Orders;
```

![First 10 records of the Orders table](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_DATA_OVERVIEW_2026-11-04_135312.png)

*Figure 1: First 10 records of the Orders table*

The preview shows the structure of the dataset: order, customer, location and product details. Ten records cannot confirm that the full dataset is complete.

### Total sales and profit

```sql
SELECT SUM(Sales) AS Total_Sales FROM Orders;
SELECT SUM(Profit) AS Total_Profit FROM Orders;
```

![Total sales and total profit](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_OVERALL_BUSINESS_PERFORMANCE_2026-11-04_135551.png)

*Figure 2: Total sales and total profit*

Total sales are **\$2,297,201.07** and total profit is **\$286,397.79**. This is a profit margin of **12.47%**, or about 12 cents of profit on each dollar of sales.

### Sales by region

```sql
SELECT Region, SUM(Sales) AS Total_Sales
FROM Orders
GROUP BY Region
ORDER BY Total_Sales DESC;
```

![Total sales by region](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_REGIONAL_PERFORMANCE_2026-11-04_222316.png)

*Figure 3: Total sales by region*

The West leads with \$725,457.93 (31.6% of sales), followed closely by the East with \$678,781.36 (29.5%). Central (\$501,239.88, 21.8%) and South (\$391,721.90, 17.1%) are further behind.

### Sales and profit by category

```sql
SELECT Category, SUM(Sales) AS Total_Sales, SUM(Profit) AS Total_Profit
FROM Orders
GROUP BY Category
ORDER BY Total_Sales DESC;
```

![Sales and profit by category](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_PRODUCT_CATEGORY_PERFORMANCE_2026-11-04_231938.png)

*Figure 4: Sales and profit by category*

| Category | Sales | Profit | Profit margin |
| --- | --- | --- | --- |
| Technology | \$836,154.10 | \$145,455.66 | 17.40% |
| Furniture | \$741,999.98 | \$18,451.25 | 2.49% |
| Office Supplies | \$719,046.99 | \$122,490.88 | 17.04% |

Technology has the highest sales and profit. Furniture is second in sales but keeps only 2.49% of them as profit.

### Average sales by customer segment

```sql
SELECT Segment, ROUND(AVG(Sales), 2) AS Average_Sales
FROM Orders
GROUP BY Segment
ORDER BY Average_Sales DESC;
```

![Average sales per order line by segment](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_CUSTOMER_SEGMENT_ANALYSIS_2026-11-04_223624.png)

*Figure 5: Average sales per order line by segment*

Home Office has the highest average (\$240.97), then Corporate (\$233.82) and Consumer (\$223.73). These are averages per order line, since one order can contain several rows.

### Sales above $1,000

```sql
SELECT *
FROM Orders
WHERE Sales > 1000
ORDER BY Sales DESC;
```

![Highest-value order lines (first 13 of 468 rows)](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_HIGH_VALUE_ORDERS_2026-11-04_225142.png)

*Figure 6: Highest-value order lines (first 13 of 468 rows)*

**468 order lines** have sales above \$1,000. They show which customers and products are behind the largest transactions.

### Profit by sub-category

```sql
SELECT Sub_Category, SUM(Profit) AS Total_Profit
FROM Orders
GROUP BY Sub_Category
ORDER BY Total_Profit DESC;
```

![Sub-category profit, ranks 5 to 17](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_PRODUCT_PROFITABILTY_2026-11-04_230412.png)

*Figure 7: Sub-category profit, ranks 5 to 17*

The five most profitable sub-categories are Copiers, Phones, Accessories, Paper and Binders. Three sub-categories make losses: **Tables (-\$17,725.59)**, **Bookcases (-\$3,472.56)** and **Supplies (-\$1,188.99)**.

### Furniture profit by discount level

```sql
SELECT Sub_Category, Discount,
       SUM(Sales) AS Total_Sales,
       SUM(Profit) AS Total_Profit
FROM Orders
WHERE Category = 'Furniture'
GROUP BY Sub_Category, Discount
ORDER BY Sub_Category, Discount;
```

![Furniture sales and profit by discount level](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_SUB_CATEGORY_DISCOUNT.png)

*Figure 8: Furniture sales and profit by discount level*

Every Furniture sub-category makes a loss at discounts of 30% or more. These sales total \$195,150.89 and lose **\$54,477.90**. Tables already make a small loss at a 20% discount (-\$303.58), while undiscounted Tables earn \$13,276.27.

### Categories with more than $10,000 profit

```sql
SELECT Category, SUM(Profit) AS Total_Profit
FROM Orders
GROUP BY Category
HAVING SUM(Profit) > 10000
ORDER BY Total_Profit DESC;
```

![Categories with more than $10,000 profit](IYORES%20SQL%20PROJECT%20IMAGES/Screenshot_IYORES_PROFITABILITY_THRESHOLD_2026-11-04_231612.png)

*Figure 9: Categories with more than \$10,000 profit*

All three categories exceed \$10,000: Technology (\$145,455.66), Office Supplies (\$122,490.88) and Furniture (\$18,451.25).

## 7. Business Insights

Belraethra is profitable overall, with a 12.47% margin, but sales do not translate into profit equally across its products.

1. **Technology drives performance.** It produces about 51% of total profit (\$145,455.66). This strength also makes results sensitive to demand for Technology.
2. **Furniture is the main profitability concern.** Its margin is 2.49%, against about 17% for the other two categories.
3. **High discounts are strongly linked to Furniture losses.** Sales discounted by 30% or more lose \$54,477.90, while the rest of Furniture earns \$72,929.15.
4. **Tables and Bookcases are hit hardest.** Together they lose \$21,198.15, which is more than the whole category earns (\$18,451.25). Chairs and Furnishings stay profitable overall.
5. **Everyday products matter.** Office Supplies earns almost as high a margin as Technology, and Paper and Binders are in the top five for profit.
6. **Sales are concentrated in the West and East.** Together they provide about 61% of sales, while the South provides 17.1%. Regional profit was not measured.
7. **Segments buy at similar levels.** Average sales per order line range only from \$223.73 to \$240.97, so segment alone may not justify very different sales strategies.

## 8. Recommendations

The first priority is to control Furniture discounts, while protecting the products that already make money. Trial discount limits first, because lower discounts may reduce sales.

| Recommendation | Evidence | How to measure it |
| --- | --- | --- |
| Cap Furniture discounts at 20%, and require approval for anything higher | Sales discounted 30% or more lose \$54,477.90 | Furniture profit margin |
| Test discounts below 20% on Tables, and review their pricing and costs | Tables lose money at every discounted level shown | Tables profit |
| Check why Supplies makes a loss | Loss of \$1,188.99 | Supplies profit margin |
| Keep Technology products well stocked and visible, especially Copiers, Phones and Accessories | About 51% of total profit | Technology sales and profit |
| Offer Paper and Binders as add-ons to larger purchases, and test the effect | Both are in the top five for profit | Profit per order |
| Investigate why the South and Central sell less, then trial improvements | 17.1% and 21.8% of sales, against 31.6% for the West | Sales and profit by region |
| Introduce follow-up or loyalty offers for high-value customers | 468 order lines exceed \$1,000 | Repeat purchase rate |
